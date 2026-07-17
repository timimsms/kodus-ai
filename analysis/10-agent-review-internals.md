# 10 — Deep Dive: AgentReviewStage Internals

The heart of the review engine: `libs/code-review/pipeline/stages/agent-review.stage.ts` + `libs/code-review/infrastructure/agents/` + `libs/agent-harness/`.

## Control flow

1. **Input assembly** — `buildOrchestratorInput()` (`build-orchestrator-input.ts`), a pure function that is the *single* wiring point from pipeline context → orchestrator input. Extracted after a merge conflict silently dropped the `reviewDirective` field from an inline builder. Resolves sandbox commands (or undefined → self-contained mode), review mode, heavy flag (resolved once, written back to the frozen Immer context via `updateContext()` — direct assignment threw and was silently swallowed, bug #1522, now spec-protected), adaptive-fit profile, call graph.
2. **Dispatch** (`review-orchestrator.service.ts`) — deep mode: bug/security/performance specialists in parallel; fast/normal: one generalist with requested categories; kody-rules agent added when rules exist. File contents stripped before dispatch (agents read on demand). `Promise.allSettled` — partial failure survives.
3. **Merging & failure classification** — critical agents (generalist/bug/security/perf) failing → red; kody-rules failing → partial/neutral. Warnings deduped by (kind, model, window).

**Step budgets:** fast 4/4/3/3 (generalist/bug/security/perf), normal 20/20/12/12 plus adaptive scaling (+0.5 step per file beyond 8, capped 100), deep 100. Verifier: 5 steps (light) / 10 (full).

## The agent loop (`libs/agent-harness/`)

Thin `generateText` loop over Vercel AI SDK with four composable policies:

- **BudgetPolicy** — steering notes injected only at band transitions (`free → encourage → urgent`) to stay prompt-cache-friendly; fail-open below 6 steps.
- **CompletionGatePolicy** — vetoes the `submitResult` tool call while critical-tier coverage debt exists; injects the pending-hunk list as a note each step so the model steers itself. `stepCountIs(maxSteps)` is the hard fail-open so an agent can't be jailed.
- **CompressionPolicy** — conversation compression when it saves tokens; no-op if no compressor.
- **ForceFinalizePolicy** — last 2 steps restrict `activeTools` to the done tool only: finalize instead of burning budget investigating (unsubmitted findings are lost).

Anthropic prompt caching is applied to the big static system prompt via cache-control provider options — amortized across every step and every verifier run.

## Coverage machinery

Coverage contract tiers per file: **critical** (every hunk must be readFile-covered before finalization), **warm** (counts toward a 70% total), **optional** (hunk-headers only; read on hypothesis). The v2 engine had separate coverage-recovery and second/third-chance passes; **v5 deleted them** — the completion gate's debt-notes steer investigation in-loop instead, plus:
- **Synthesis rescue** (always, except fast/trial): one extra finder run given the files already inspected, last 20 tool calls, and current findings; instructed to synthesize missed bugs only — no variants, no speculation. Exploits stochastic variance without a second model.
- **Heavy resample** (opt-in `--heavy`): 2 extra base-prompt runs. Each parallel pass gets a *fresh* coverage ledger (shared ledger = race; enforced by a hard throw).

## Verifier ("HV2") — refute-to-drop

- Per-finding verification agent, default **KEEP**; drops only on explicit `keep: false`. Verifier infra failure → keep (fail-open: "verification is a gate, not an oracle").
- Finder confidence controls depth: ≥5 → light (5 steps); <5 → full (10 steps).
- **Evidence gate**: a finding about a file the finder never actually opened (readFile/checkTypes; grep doesn't count) is re-verified at forced full depth; that verdict supersedes. Kills the "confident about a file it never read" failure mode.
- Verifier bar is decoupled from finder budget/model (the HV2 experiment) — verification never starves because the finder ran long.
- Heavy mode collapses near-duplicates (Jaccard) *before* verify — ~50% verify-cost reduction.

## Diff-boundary invariant (spec-protected)

`snapLinesToDiff()`: findings overlapping a hunk are clamped to the largest overlap; findings overlapping **no** hunk return null and are **dropped**, not clamped to the nearest hunk. The previous clamping behavior silently re-anchored comments about unchanged code into the diff — false positives on code the PR never touched. `agent-review.stage.diff-boundary.spec.ts` locks this in.

## Failure & degradation ladder

| Failure | Outcome |
| ------- | ------- |
| Main model throws / finishReason error | one retry on fallback model; else error surfaces to review comment |
| Verifier throws | finding kept (fail-open) |
| Prose recovery throws | artifact findings kept; recovery is optional (gated by a cheap "looks like findings" heuristic before spending the recovery LLM call) |
| Coverage unsatisfied at budget end | force-finalize wins; findings submitted anyway |
| Budget exhausted without submitResult | empty artifacts — the true worst case |
| Sandbox unavailable | self-contained mode: diff inlined, no tools, no recall passes — degraded but completes |
| Dedup/severity/format model fails | keep all / default medium / keep raw format |
| Kody-rules agent fails | partial error (neutral check); specialist fails → critical (red) |

## Judgments

**Clever:** debt-note steering instead of forced re-runs; confidence-scaled verification depth; the evidence gate; cache-aware policy notes; deterministic content guard over LLM dedup output; deleting the multi-pass recovery machinery once in-loop steering worked.

**Fragile:** the whole edifice of policies/gates/rescues exists to make *mid-tier* models behave — budget bands, force-finalize, prose recovery, evidence gates are compensations for models that wander, stall, or hallucinate investigation. A stronger model needs less of this scaffolding; a weaker one defeats it. This is quantified in their own eval ledger (recall 0.08–0.40 by model, same infra) — see 07 for the implication.
