# 05 — Design Decisions and Their Long-Term Consequences

Sources: `docs-internal/planning-agent-first-review.md` (the pivot plan, in Portuguese), git history (repo opened April 2025, ~5,400 commits to July 2026), `evals/results/` ledger, current code layout.

## ① Generate-then-filter failed on precision; the fix was a rewrite, not a filter

The original engine did **one single-shot LLM call per changed file** (no tools, no investigation), over-generated, then filtered with a heavy "safeguard" pass (feature extraction → deterministic triage → agent verification). Their own 50-PR benchmark: **13.8% precision / 46.7% recall / 21.3 F1** — "worst among all tools" per the internal doc, which names Qodo v2, Augment, and CodeAnt as agent-based competitors that investigate before suggesting.

The mid-2026 rewrite replaced generation with tool-using agents (grep/readFile/listDir/astGrep/shell/searchDocs in a sandbox), kept the post-processing, and targeted 45% precision and 5–8 suggestions/PR (from 20–30). The eval ledger confirms direction: same model (gemini-3-flash), old engine 0.20 recall → new engine 0.40; precision up to 0.79 on some models.

**Lesson: precision is the product, and the generation strategy determines it. No amount of post-hoc filtering rescued single-shot generation.** It took them ~2 years to make this call — the benchmark harness is what made it undeniable.

## ② Homegrown agent framework, built then abandoned

`@kodus/flow` was their published orchestration/agent framework. June 2026: `chore(agents): remove @kodus/flow framework + migrate agents to ai-sdk`. The package survives in the repo as mostly tests. Along the way they also ran a LangChain-based "v2 engine" generation. Net: **three harness generations** (kodus-flow → LangChain → Vercel AI SDK + custom `libs/agent-harness`), plus a period with **two divergent agent loops** in production (the ReAct-based ConversationAgent stack vs. the safeguard's hand-rolled `for turn < MAX_TURNS` loop) that had to be consolidated — the pivot doc explicitly calls this out as a problem.

**Lesson: harness code is undifferentiated and churns with the ecosystem. Every month spent on it was a month not spent on prompts and evals.**

## ③ Agent tools obsoleted whole subsystems

`CollectCrossFileContext` (a planner→search→sufficiency LLM loop that pre-computed up to 60 cross-file snippets) and `GatherDocumentationContext` were deleted as dead stages once agents could grep/read on demand. `cross_file` even stopped being a suggestion *category* — it became an ambient capability.

**Lesson: pre-computed context assembly is an artifact of single-shot prompting. Under an agentic design, context acquisition is the model's job.**

## ④ Multi-platform early = ~35K LOC of permanent drag

Six git-platform adapters, optional interface methods, degraded features per platform, and a steady stream of platform-specific bugfix commits (Bitbucket comment tags, GitLab author resolution, Azure webhook dedup, GHES auth). Each platform is a forever-maintenance contract; none is differentiating.

## ⑤ BYOK spread quality risk through the whole system

Bring-your-own-key is a first-class enterprise feature. Consequences: 9 provider adapters; reasoning/temperature normalization tables; context-window lookup tables; adaptive prompt degradation down to <16K windows; structured-output wire-schema shims; deliberate no-cascade fallback semantics (billing surprise prevention); and a subtle failure mode where a weak customer model under-rates severity and findings silently fall below the customer's own filter. Above all: **recall ranges 0.08–0.40 by model on identical infrastructure** — the customer's model choice dominates product quality, and the vendor owns the blame either way.

## ⑥ Evals became the steering wheel — late

The golden set (50 PRs / 136 goldens), per-stage suites (finder-recall, dedup, severity, anchoring, format, parser, structured-outputs...), and an append-only JSONL ledger whose README encodes hard-won rules: *"carry the noise"* (record per-run arrays, never trust one run) and *"carry comparability"* (model/engine/config/dataset/judge on every record). This infrastructure is what detected the 13.8% failure and validated the rewrite. It visibly arrived after the product did.

**Lesson: the eval harness is the first thing to build, not the last.**

## ⑦ Configurability compounds

Six config-cascade levels, per-directory overrides, custom prompt overrides, custom severity taxonomies, per-severity caps, category toggles, centralized config repos, in-repo YAML with a precedence flag. Each knob added for an enterprise deal is a permanent test-matrix dimension and a support surface.

## ⑧ Deterministic-before-LLM as cost doctrine

Everywhere a cheap pass could gate an expensive one, it does: regex rule detectors (T0) before semantic rule shards; Jaccard dedup before LLM dedup; line-snapping before verification; low-signal file filters before chunking. Worth copying wholesale.

## ⑨ Dual licensing shaped the code layout

AGPL core + proprietary `libs/ee/` (~15% of libs). Clean for them; for a self-hoster it means the reviewer core is open but seats/SSO/audit/fine-tuning are not, and license validation calls their billing service.

## Timeline sketch

- **Apr 2025** — open-sourced (history squashed from private repo; already had fine-tuning, multi-platform)
- **2025** — v1/v2 era: per-file single-shot + safeguard; LangChain v2 engine; kodus-flow framework; composio integration (later removed)
- **Early 2026** — benchmark confirms precision failure; agent-first plan written
- **Jun 2026** — agent-harness migration, kodus-flow removed, dead stages deleted, yarn→pnpm, agents consolidated
- **Jul 2026** — unified pipeline (legacy engine gone), refinement of coverage/verifier machinery
