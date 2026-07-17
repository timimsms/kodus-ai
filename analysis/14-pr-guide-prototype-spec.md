# 14 — Prototype Spec: PR Review Guide (+ Watchers)

*A concrete, implementable spec for the two-purpose reviewer from doc 13: findings for the author, a guide for the reviewing team, and a watcher layer for codified team rules. Written to be buildable standalone or as an extension to a Kodus-like pipeline.*

---

## 1. Goal & non-goals

**Goal:** every non-trivial PR gets one machine-generated **guide comment** that reduces time-to-first-review and reviewer cognitive load, produced from the same investigation that generates findings — plus a **watcher layer** enforcing team DO/DON'Ts at near-zero cost.

**Non-goals (v1):** auto-fix application; approval decisions ("LGTM" is reserved for humans); guide personalization per reviewer; multi-platform (GitHub only); learning/memory automation (watchers are hand-edited in v1).

## 2. Architecture

```
                      ┌────────────────────────────┐
 PR event ──► finder agent (tool loop over clone)  │  existing / doc 06 blueprint
                      │  emits: findings[]          │
                      │  emits: InvestigationTrace  │  ◄── the new requirement
                      └──────────┬─────────────────┘
                                 │
              ┌──────────────────┼──────────────────────┐
              ▼                  ▼                       ▼
        findings path      GuideRenderer          WatcherRunner
        (snap/dedup/cap)   (1 cheap LLM call)     (regex tier free;
              │                  │                 1 mini-model call
              ▼                  ▼                 per touched file)
        inline comments    guide comment ◄──────── watcher hits feed
                           (first, pinned)         both paths
```

The one structural change to a standard pipeline: **the finder must persist its investigation instead of discarding it.** Everything else is additive.

## 3. The InvestigationTrace contract

Emitted by the finder alongside findings. All fields already exist transiently in a Kodus-style loop (coverage ledger, tool-call history, call graph); this contract just stops throwing them away.

```jsonc
{
  "intent": { "stated": "…from PR body…", "observed": "…from code…", "mismatch": false },
  "files": [
    {
      "path": "src/lease-manager.ts",
      "tier": "critical | warm | optional",        // from coverage contract
      "role": "entry-point | core-logic | config | test | generated | mechanical",
      "investigated": true,                          // readFile-level, not just grep
      "mechanicalVerdict": null                      // or {kind: "rename"|"format-only"|"codemod", verifiedBy: "ast-diff"|"char-diff"}
    }
  ],
  "readingOrder": ["src/api/route.ts", "src/lease-manager.ts", "…"],
  "blastRadius": [ { "symbol": "acquireLease", "inboundCallers": 7, "files": ["…"] } ],
  "hypothesesTested": [ { "q": "can the retry loop double-acquire?", "answer": "no — guarded by :take", "evidence": "src/lease-manager.ts:88-104" } ],
  "openQuestions": [ "why did maxRetries change 3→5? not explained in PR body" ],
  "toolCallSummary": { "reads": 14, "greps": 9, "filesTouched": 11 }
}
```

**Hard rule:** `mechanicalVerdict` may only be set by **deterministic** checks (AST-identical rename, whitespace/format-only diff, codemod pattern match) — never by model judgment. This is the guardrail against automation complacency (doc 13 §6).

## 4. The guide artifact

One markdown comment, posted **before** inline findings, pinned/first. Template:

```markdown
## 🧭 Review guide  *(generated · 14 files · ~12 min review)*

**What this does:** Moves sandbox lease renewal from per-request to a background
heartbeat. Stated intent matches the code. ⚠️ One unexplained change: `maxRetries` 3→5.

**Suggested reading order** (why: follow the state, not the alphabet)
1. `src/api/route.ts` — new entry point wiring (small)
2. `src/lease-manager.ts` — ⚠️ the core change; concurrency-sensitive (lines 88–140)
3. `src/heartbeat.ts` — new file, self-contained

**Where the risk is**
| Area | Files | Why |
|---|---|---|
| 🔴 Scrutinize | lease-manager.ts | lock ordering changed; 7 inbound callers |
| 🟡 Worth a look | heartbeat.ts, route.ts | new code, low blast radius |
| ⚪ Mechanical | 11 files | import-path rename — verified AST-identical |

**Watchers:** 🟠 `no-new-rspec` — 2 new RSpec specs added (team is migrating to Minitest → test/support/README)

**My findings:** 3 posted inline; #2 (possible double-release on abort) is the one that needs your judgment.

**Ask the author:** why `maxRetries` 3→5? Not covered by PR description or tests.
```

Rendering rules:
- **Size budget** proportional to complexity: ≤6 lines for <50-line PRs; skip entirely below a triviality threshold (config, default: <10 changed lines, no critical-tier files, no watcher hits).
- **"Mechanical/skim" labels only from `mechanicalVerdict`.** If unverified, the honest label is 🟡, never ⚪.
- Every risk claim carries evidence (file:line or caller count) — same evidence-or-silence doctrine as findings.
- On re-review: regenerate, **replace** the old guide (collapse it), highlight the delta ("since last review: lease-manager.ts reworked; mechanical files unchanged").
- Generation: **one call, cheap/fast model tier** (the 90s/fail-soft class). Fallback on failure: post nothing (a missing guide is better than a degraded one — unlike findings, there is no fail-open here).

## 5. Watchers

In-repo file, plain text, PR-reviewable (the doc 12 legible-memory layer):

```yaml
# .review/watchers.yml
- name: no-new-rspec
  dont: "Add new RSpec spec files or examples"
  do:   "Write new tests in Minitest — see test/support/README.md"
  scope: ["spec/**", "test/**"]
  severity: warning          # info | warning | blocker
  detector: "^\\s*(RSpec\\.describe|describe .* do)"   # optional; free tier
  owner: "@tim"
  expires: 2026-10-01        # forces periodic re-justification
```

Execution (copied from Kodus's proven tiering):
1. **T0** — if `detector` present: regex over **added lines only** in scoped files. Free, deterministic, no model.
2. **T1** — otherwise (or to confirm T0 hits when `severity: blocker`): one structured call per touched in-scope file on the mini-model tier, batching all applicable watchers per file. Prompt MUST include *"report every occurrence with line numbers"* (the 37%→82% recall lesson).
3. Hits render in both surfaces: as inline comments (through the normal snap/dedup/cap path, so watcher noise is also capped) and as the guide's **Watchers** line.
4. Expired watchers: skipped + a weekly nag comment to `owner`. Dead rules must not accumulate silently.

## 6. Configuration (deliberately minimal)

```yaml
# .review/config.yml
guide:
  enabled: true
  min_changed_lines: 10
  language: en
watchers:
  enabled: true
```

No severity taxonomies, no prompt overrides, no cascade. Doc 05 lesson: every knob is permanent.

## 7. Evaluation plan

| Metric | Method | Target |
|---|---|---|
| Risk-ranking accuracy | Golden set (doc 09): does the guide's 🔴 tier contain the file with the seeded bug? | top-tier hit ≥80% |
| Mechanical-label safety | Zero ⚪ labels on files containing seeded bugs (this must be structurally impossible if §3's hard rule holds — eval verifies the rule) | 0, always |
| Reading-order sanity | LLM-judge rubric vs. human-authored orders on 20 PRs | ≥70% agreement |
| Watcher recall/precision | Hand-enumerated occurrences (mechanical ground truth, no judge — the kody-rules method) | recall ≥80%, precision ≥90% |
| Outcome telemetry | time-to-first-review, time-to-approve, per-guide 👍/👎, before/after per repo | directional in 4 weeks |

Ledger discipline per doc 09: append-only JSONL, N≥4 runs, record model/config/dataset.

## 8. Build plan & effort

| Phase | Work | Size |
|---|---|---|
| 1. Trace | Finder emits InvestigationTrace (stop discarding what exists) | ~3–5 days on an agent-SDK finder |
| 2. Renderer | Deterministic mechanical-verdict checks (AST/format diff) + one-call guide generation + posting rules | ~1 week |
| 3. Watchers | YAML loader, T0 regex runner, T1 sharded runner, guide integration | ~3–4 days |
| 4. Evals | Golden-set risk-ranking suite + watcher ground-truth suite + telemetry | ~1 week |
| Rollout | Shadow mode (log, don't post) → one volunteer repo → team opt-in | 2 weeks calendar |

Total: roughly **one engineer-month** on top of an existing agentic finder, of which the durable asset — as always — is the eval suite.

## 9. Open questions for v2

- Should guides accumulate into a browsable "how this system changes" corpus (doc 13 §5), and where does it live?
- Watcher auto-proposal: when the bot notices a repeated human review comment, draft a watcher PR (doc 12's agent-proposed memory, applied here first).
- Guide personalization: reading order per reviewer familiarity (needs per-person history — privacy and creepiness review first).
- Author-side pre-PR mode: run the guide before opening the PR ("explain my change back to me") as a self-review step.
