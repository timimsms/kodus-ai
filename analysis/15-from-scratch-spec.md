# 15 — From-Scratch Spec: A Two-Purpose Code Review Agent

*Self-contained build specification. Defines the complete system — agentic finder, post-processing, PR guide, watchers, delivery, and evals — from zero. No prior context required; design rules distilled from the study of a production review platform's two-year history are stated inline as requirements. Target: 1–2 engineers, one quarter to tuned production use on one team.*

---

## 1. Product definition

The system reviews GitHub pull requests and produces exactly three artifacts:

| Artifact | Audience | Purpose |
| --- | --- | --- |
| **Inline findings** (≤5–8/PR) | The PR author | Catch real defects before humans review |
| **Guide comment** (1/PR) | The reviewing team | Cut time-to-first-review: intent, reading order, risk map, open questions |
| **Watcher flags** | Both | Enforce codified team DO/DON'Ts (migrations, conventions) at near-zero cost |

**Design principles (non-negotiable, each learned from a documented production failure):**

- **P1 — Investigate before suggesting.** Findings come from an agent that reads the repo, never from a single-shot call over the diff. (Single-shot generate-then-filter measured 13.8% precision in production and required a rewrite.)
- **P2 — Noise is the failure mode.** Hard cap of 5–8 findings/PR. A muted bot has zero recall.
- **P3 — Deterministic before LLM.** Regex before semantic checks, word-overlap dedup before any LLM dedup, line-snapping before posting.
- **P4 — Evidence or silence.** Every claim carries file:line evidence. "Safe to skim" labels require deterministic verification, never model judgment.
- **P5 — Fail open on infrastructure, fail closed on evidence.** An internal crash must not silently drop a real finding; an unverified claim must not ship as verified.
- **P6 — One model vendor, minimal config.** Multi-provider support and config knobs are priced feature requests, not defaults. (Quality varies up to 5× by model; every knob is a permanent test dimension.)
- **P7 — Measure before believing.** The eval harness is built in week 1, not last. All quality numbers require N≥4 runs.

**v1 non-goals:** multi-platform (GitHub only), BYOK/multi-provider, auto-fix application, approval decisions, web dashboard, multi-tenancy, automated learning (watchers are hand-edited).

## 2. System overview

```
GitHub App webhook (pull_request: opened|synchronize|ready_for_review|reopened;
                    issue_comment: "@bot review [directive]")
        │  verify HMAC signature; respond 200 immediately
        ▼
Postgres jobs table  ──  claim via SELECT ... FOR UPDATE SKIP LOCKED
        │                one review per PR at a time (unique partial index)
        ▼
Runner (worker process)
  1. resolve installation token; fetch PR metadata + diff
  2. shallow-clone repo @ head SHA into workdir        (see §5 for isolation)
  3. WatcherRunner  — T0 regex (free) + T1 mini-model calls
  4. FinderAgent    — tool loop over the clone → RawFindings + InvestigationTrace
  5. Post-process   — snap→dedup→floor→cap → Findings
  6. GuideRenderer  — one cheap-model call over the trace → guide markdown
  7. Deliver        — guide comment first, then inline findings, then check run
  8. persist state  — lastAnalyzedCommit, suggestion→comment map
```

## 3. Stack

| Choice | Pick | Rationale |
| --- | --- | --- |
| Language/runtime | TypeScript / Node 22 | Ecosystem for GitHub Apps + agent SDKs |
| Agent loop | Claude Agent SDK (or Vercel AI SDK if loop control needed) | Never hand-build the loop; it commoditized |
| Main model | Current frontier tier (e.g. `claude-opus` class) | Quality is model-dominated; don't cheap out on the finder |
| Cheap tier | Current fast tier (e.g. `haiku` class) | Guide rendering, watcher T1, dedup assist |
| Store | Postgres only | Jobs, review state, eval ledger. No queue broker, no second DB |
| GitHub | GitHub App (installation tokens, webhooks, check runs) | Org-installable; fine-grained perms |
| Deploy | One stateless web process (webhooks) + N workers, or a single process at low volume | |

## 4. Component specs

### 4.1 Ingestion

- Webhook endpoint: verify `X-Hub-Signature-256` HMAC; insert `jobs` row; return 200 in <1s. No processing inline.
- Triggers: PR `opened`, `synchronize`, `ready_for_review`, `reopened`; comment `@bot review` with optional free-text directive (passed into the finder prompt) and `--force` (ignore delta logic, full re-review).
- Debounce: a new job for a PR supersedes a queued (not yet claimed) one. A running review is cancelled via abort signal if a newer head SHA arrives.
- Rate limits: on GitHub 403/429, reschedule the job at the reset time from response headers + 60s.

```sql
CREATE TABLE jobs (
  id bigserial PRIMARY KEY,
  repo text NOT NULL, pr int NOT NULL, head_sha text NOT NULL,
  directive text, force bool DEFAULT false,
  status text NOT NULL DEFAULT 'pending',  -- pending|running|done|failed|superseded
  attempts int DEFAULT 0, not_before timestamptz DEFAULT now(),
  created_at timestamptz DEFAULT now()
);
CREATE UNIQUE INDEX one_active_per_pr ON jobs(repo, pr) WHERE status IN ('pending','running');
```

Retry: max 3 attempts, exponential backoff; classify errors (auth/permanent → fail now; network/rate → retry).

### 4.2 Workspace

- `git clone --filter=blob:none --depth=50 <repo> && git checkout <head_sha>`; also fetch the base branch head (enables `git diff base...head` and merge-base checks).
- Workdir per job under a scratch root; deleted on completion.
- **Isolation:** v1 is single-tenant (your own repos) — a plain workdir is acceptable **only if** the agent has no shell/exec tool (see 4.3). If a shell tool or multi-tenant use is ever added, move execution into a container/microVM first. This is a hard gate, not a preference.

### 4.3 FinderAgent

**Tools (read-only, no shell in v1):** `grep` (ripgrep), `readFile` (path + line range), `listDir`, `glob`. That's the complete set; resist additions until evals demand them.

**Input assembly:**
- Diff converted to line-numbered unified format (hunk headers rewritten so the model sees real right-side line numbers — this is what makes line anchoring reliable).
- PR title + body (truncated ~500 chars), directive if present.
- Watcher file contents (so the finder knows active team rules as context — enforcement still happens in WatcherRunner).
- File list with additions/deletions counts; files matching ignore globs (lockfiles, generated, vendored) excluded.

**System prompt skeleton (the tuned asset — expect to iterate against evals):**

```
You are a senior engineer reviewing a pull request. Your job is to find real
defects introduced by THIS change, and to understand the change well enough
to guide human reviewers.

WORKFLOW — three phases, in order:
1. INVESTIGATE. Read every diff hunk. For anything non-trivial, read the
   surrounding file and grep for callers/usages of changed symbols. Do not
   speculate about code you have not read.
2. CHALLENGE. For each hypothesis, actively try to break the change:
   null/undefined paths, error handling, concurrency, contract changes,
   resource lifecycle, off-by-one/boundary, security (injection, authz).
3. RESPOND. Report only findings whose root cause is in the changed lines,
   with evidence. If you verified something is safe, do not report it.

DO NOT REPORT: style, naming, formatting, missing tests, speculative
"consider..." advice, pre-existing issues not touched by this PR.

CONFIDENCE: score each finding 1–10. Report at ≥6. Prefer 3 strong findings
over 10 weak ones.

While investigating, also maintain the review-guide record defined in the
output schema: file roles and risk tiers, a suggested reading order, tested
hypotheses, and open questions for the author.
```

**Budgets:** max 30 turns; 20-minute wall clock (abort signal); per-LLM-call timeout 5 min. Final 2 turns: restrict to the submit tool only (findings not submitted are findings lost).

**Output — one structured submission, two sections:**

```jsonc
{
  "findings": [{
    "file": "src/lease.ts", "startLine": 88, "endLine": 104,
    "category": "bug | security | performance",
    "severity": "critical | high | medium | low",
    "confidence": 7,                       // 1–10
    "title": "Double-release on abort path",
    "body": "WHAT/WHY/HOW, with evidence references",
    "evidence": ["src/lease.ts:88-104", "src/caller.ts:31"],
    "suggestedFix": "optional replacement snippet"
  }],
  "trace": {                                // the guide's raw material
    "intent": { "stated": "…", "observed": "…", "mismatch": false },
    "files": [{ "path": "…", "tier": "critical|warm|optional",
                "role": "entry-point|core-logic|config|test|generated|mechanical",
                "investigated": true }],
    "readingOrder": ["…"],
    "blastRadius": [{ "symbol": "…", "inboundCallers": 7 }],
    "hypothesesTested": [{ "q": "…", "answer": "…", "evidence": "file:line" }],
    "openQuestions": ["…"]
  }
}
```

**Large PRs:** if estimated prompt tokens (chars/4) exceed 60% of the context window: drop low-signal files (tests/docs/lockfiles) from the diff payload (agent can still read them via tools), then if still over, split into ≤2 batches by directory affinity and merge outputs. >2 batches → post a "PR too large for quality review; consider splitting" comment instead of degrading silently.

### 4.4 Post-processing (all deterministic; order matters)

1. **Snap to diff.** Parse hunk ranges from the diff; a finding overlapping a hunk is clamped to the overlap; a finding overlapping **no** hunk is **dropped** (never re-anchored to the nearest hunk — re-anchoring ships false positives on unchanged code). Count drops for telemetry.
2. **Dedup.** Group by (file, overlapping range); within a group, and across groups whose text similarity (word-set Jaccard on title+body) ≥ 0.5, keep the highest-severity/most-detailed finding. No LLM dedup in v1.
3. **Severity floor.** Drop below configured minimum (default: `low` dropped).
4. **Cap.** Sort by (severity, confidence); keep top **N=6** (config 5–8). If cap trims anything, the guide notes "N additional lower-priority findings suppressed" — silent truncation reads as full coverage.

### 4.5 GuideRenderer

One cheap-tier LLM call: `trace` + final findings + watcher hits → guide markdown per this template:

```markdown
## 🧭 Review guide  *(generated · {files} files · ~{est} min review)*
**What this does:** {intent; flag stated-vs-observed mismatch}
**Suggested reading order** {3–6 items, each with a why}
**Where the risk is** {🔴 scrutinize / 🟡 worth a look / ⚪ mechanical table, with evidence}
**Watchers:** {hits or omit line}
**My findings:** {count} inline; {the one that most needs human judgment}
**Ask the author:** {openQuestions, or omit}
```

Rules:
- ⚪ "mechanical" labels **only** from deterministic verification (v1 implements two: whitespace/format-only diff; pure rename with identical content). Everything else is 🟡 at best. The renderer schema makes ⚪ impossible without a `verifiedBy` field.
- Size ∝ complexity: ≤6 lines under 50 changed lines; **skip** the guide under 10 changed lines with no critical-tier files and no watcher hits.
- Failure: post nothing (a missing guide beats a degraded one). Findings are unaffected.

### 4.6 WatcherRunner

In-repo `.review/watchers.yml`, plain text, PR-reviewable:

```yaml
- name: no-new-rspec
  dont: "Add new RSpec spec files or examples"
  do:   "Write new tests in Minitest — see test/support/README.md"
  scope: ["spec/**", "test/**"]
  severity: warning            # info | warning | blocker
  detector: '^\s*(RSpec\.describe|describe .* do)'   # optional regex → free tier
  owner: "@tim"
  expires: 2026-10-01
```

- **T0:** if `detector`: regex over **added lines** of in-scope files. Free.
- **T1:** otherwise: one structured cheap-tier call per in-scope changed file, batching all applicable watchers; prompt must demand *every occurrence with line numbers* (models default to flagging only the first — measured 37% vs 82% occurrence recall).
- Hits flow through the same snap/dedup/cap pipe as findings (watcher noise is also noise) and into the guide's Watchers line. `blocker` hits set the check run to failure.
- Expired watchers are skipped and the owner is nagged weekly. Dead rules must not accumulate silently.

### 4.7 Delivery & comment lifecycle

- Post order: guide (issue comment, first) → inline findings (review comments) → check run (neutral summary; failure only on `blocker` watcher hits).
- Persist per finding: content hash, comment ID, status `posted → resolved | outdated`.
- **Re-review (synchronize):** diff against `lastAnalyzedCommit`; run the finder on the full PR but **suppress findings whose content hash was already posted**; mark posted findings whose lines no longer exist as `outdated`; **replace** the guide (collapse/minimize the old one) with a delta note ("since last review: …").
- **Force-push:** `lastAnalyzedCommit` unreachable from new head → full re-review; outdate all prior findings.
- Never repeat a finding the author has resolved or reacted 👎 to (store the reaction; it's also future training/eval data).

### 4.8 Configuration — complete v1 surface

```yaml
# .review/config.yml
enabled: true
max_findings: 6            # 5–8
min_severity: medium
ignore: ["**/*.lock", "dist/**", "**/generated/**"]
guide: { enabled: true, min_changed_lines: 10 }
watchers: { enabled: true }
```

Nothing else. No prompt overrides, no severity taxonomies, no per-directory cascade.

## 5. Failure semantics

| Failure | Behavior | Principle |
| --- | --- | --- |
| Finder model error/timeout | Retry once; then check run "review failed" — loud, never silent | |
| Finder returns prose, no JSON | One re-ask with schema reminder; then fail loud | |
| Guide render fails | Skip guide; findings unaffected | missing > degraded |
| Watcher T1 fails | Skip that watcher this run; log | fail-soft |
| Snap drops every finding | Post guide only; telemetry counter | P2 |
| GitHub rate limit | Requeue at reset time | |
| Worker crash mid-review | Job reclaimed by timeout → retried; comment posting is idempotent via content hash | |

## 6. Eval harness (built in week 1 — P7)

1. **Golden set:** 20–30 real merged PRs from your own repos where a defect was later found (or seed known bugs into realistic branches). Hand-write the golden findings (one line + severity each). Commit as `evals/golden.json`, frozen; version any change.
2. **Runner:** execute the full pipeline against each golden PR's diff+clone, headless (post to a mock).
3. **Judge:** pairwise LLM judge, "does candidate X identify the same underlying issue as golden Y?", cheap-tier model, confidence ≥0.5, greedy 1:1 matching. Persist the match matrix.
4. **Metrics:** recall (goldens matched), precision (findings matching any golden), findings/PR, guide risk-ranking hit rate (does 🔴 contain the seeded bug's file — target ≥80%), watcher occurrence recall vs. hand-enumerated lines (no judge needed).
5. **Ledger:** append-only JSONL, one line per run: `{eval, model, config, dataset, judge, runs, metrics:{…, per_run_arrays}, ts}`. **N≥4 runs before believing any delta** — these metrics are noise-dominated.
6. **CI:** smoke gate (3 PRs) on every PR to the bot's repo; full set on main. Exit codes distinguish quality-fail from infra-fail.

## 7. Cost & latency budget (targets, verify against ledger)

- Finder: one agent session, ~50–200K input tokens with prompt caching, ≤20 min wall clock (typical PR: 2–6 min).
- Guide + watchers T1: cheap tier, <$0.05/PR class.
- Order-of-magnitude total: cents-to-low-dollars per PR depending on model tier and PR size — measure per-repo from day one and put it on the ledger next to quality.

## 8. Build plan

| Week | Milestone | Exit criterion |
| --- | --- | --- |
| 1 | Eval harness + golden set (≥20 PRs) + skeleton app (webhook→job→clone) | eval runner produces P/R numbers for a trivial baseline |
| 2–3 | FinderAgent + post-processing | recall/precision on golden set beats the single-shot baseline you also measure (keep the baseline as the control) |
| 4 | Delivery + lifecycle (post, re-review, outdated, force-push) | dogfood on the bot's own repo |
| 5 | Guide (trace → renderer → posting rules) | guide risk-ranking ≥80% on golden set |
| 6 | Watchers (T0+T1) + config file | watcher recall ≥80% on hand-enumerated set |
| 7–8 | Shadow mode on one volunteer repo (log, don't post) → tune prompts/caps against ledger | noise ≤8/PR, precision ≥ your bar |
| 9+ | Opt-in rollout; weekly ledger review; begin 👍/👎 collection | time-to-first-review telemetry trending down |

## 9. v2 roadmap (explicitly out of v1)

- **Learning layer:** bot proposes edits to watchers/rules files as PRs from repeated human review comments and 👎 patterns; suppression automation first (bounded downside), assertion learning human-gated.
- **Executable evidence:** sandboxed type-check/test-run to upgrade findings from "read" to "reproduced" (requires the container isolation gate from §4.2).
- **Guide corpus:** persist guides as a browsable "how this system changes" record; onboarding asset.
- **Second platform / multi-tenant / BYOK:** each is a priced decision with known costs — adapter grind, isolation work, and a multiplied eval matrix respectively.
