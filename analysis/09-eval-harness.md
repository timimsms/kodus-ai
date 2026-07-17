# 09 — Deep Dive: The Eval Harness

How this team measures review quality. Arguably the most transferable asset in the repo.

## Architecture

Deterministic eval harness: replays production tool outputs against committed benchmark PR diffs, runs the **real** review engine (no sandbox, no GitHub), judges findings against golden comments.

```
evals/
├── run-suite.js            # orchestrator: 7 sub-evals per model
├── engine-gate.js          # CI preflight (wiring + dataset presence, no LLM)
├── results/                # append-only JSONL ledger (record/aggregate/backfill)
├── shared/tier0-models.js  # 8-model registry; routing mirrors production
├── investigation/          # finder tool-use + recall (50+ replay datasets from real Langfuse traces)
├── promotion/  severity/  parser/  kody-rules/  format/  anchoring/  dedup/
├── secondary/              # shared smoke sets + BYOK readiness matrix
└── structured-outputs/     # provider JSON-schema capability matrix
```

## Golden dataset: `golden-50pr-136g`

`scripts/benchmark/prs-benchmark.json` — 50 PRs across Sentry (12), Grafana (12), Cal.com (12), Discourse (7), Keycloak (7); 136 hand-curated golden comments with severities (sourced from the `withmartian/code-review-benchmark` repos). Frozen once committed.

**Matching:** N×M pairwise LLM judge ("does the candidate identify the SAME underlying issue?"), `claude-haiku-4-5` default (switched from Sonnet after validating κ=0.93 agreement), confidence threshold 0.5, greedy 1:1 assignment, match matrix persisted for post-hoc analysis. Results computed at four severity thresholds from the same matrix.

## Suites and what each protects

| Suite | Protects against | Ground truth |
| ----- | ---------------- | ------------ |
| finder-recall | missing real bugs / drowning in noise | golden set + LLM judge; also *fair-recall* (excludes goldens absent from the replay corpus) and *loop-fidelity* (% of tool calls the replay could serve) |
| dedup | over-merge = silently dropped real bugs (`goldens_lost` must be 0) | judge-assigned goldenIds |
| severity | under-severity = silent recall loss (`filter_false_drop@high` must be 0) | heuristic in CI, LLM judge live |
| anchoring | line-snap drops before posting | 25 PRs; near-miss vs far-off split |
| kody-rules | rules flagged once instead of every occurrence | **hand-enumerated violating lines** (mechanical, no judge) — 14 frozen real PRs, 43 sites |
| format | BYOK formatter stripping identifiers / leaving scaffold | automated token checks |
| parser | findings written as prose instead of JSON | captured real payloads |
| structured-outputs | providers rejecting `json_schema` | capability matrix probe |
| promotion | keep/drop boundary drift | labeled decisions (report-only) |

## Ledger discipline (`evals/results/README.md`)

Append-only JSONL, one line per run. Two rules "learned the hard way":
1. **Carry the noise** — per-run arrays, never just means; these metrics are noise-dominated, one run decides nothing (N≥4 for any decision).
2. **Carry comparability** — model/engine/config/dataset/judge on every record; never compare across drift.

## End-to-end benchmark pipeline

`scripts/benchmark/benchmark-create.sh` (reset pipeline, close stale PRs, create N PRs across the 5 repos, write run manifest) → real reviews run through the full product → `benchmark-evaluate.sh` extracts findings **from MongoDB** (not the GitHub API), judges N×M, emits precision/recall/F1 at each severity threshold. `docker-compose.bench.yml` provides the isolated stack.

## CI integration

`.github/workflows/code-review-evals.yml`: PRs run harness preflight + 2 fast models; main-branch pushes on engine paths run the full tier-0 matrix. Exit codes: 0 pass / 1 quality-gate fail (blocks only with `--enforce`) / 2 infra error (always blocks) — separating "model got worse" from "harness is broken."

## Documented experiment: dedup guard evolution (`evals/dedup/EXPERIMENTS.md`)

Baseline: 3.0 goldens lost per run (range 1–6, stochastic). Iterations: temp=0 (2.0, free win) → same-file guard (1.25) → content-similarity guard @0.3 (0.5, temp- and model-independent, shipped). Every config measured at N≥4 runs. A model-quality problem solved with **deterministic post-processing**, not more LLM.

Similar: kody-rules occurrence recall 37% → 82% from a one-line prompt change ("report EVERY occurrence"), validated against hand-enumerated ground truth. BYOK models are certified per-pass with an explicit ship rule: pass full-dataset headlines at N≥4 **or** be fail-soft — never silently treated as the platform baseline.

## What to copy for any review bot (priority order)

1. Hand-curated golden set (even 20 PRs), committed, frozen
2. Deterministic runner over the real engine (tool replay beats fabricated fixtures)
3. Pairwise LLM judge + greedy matching + persisted match matrix; validate judge agreement before switching judges
4. Append-only ledger with noise + comparability discipline
5. N≥4 replication before believing any number
6. Two-tier CI: cheap smoke gate per-PR, full matrix post-merge
7. Add specialized suites as failures teach you (dedup, anchoring, severity) — each encodes a real shipped bug
