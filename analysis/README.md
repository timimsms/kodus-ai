# Kodus AI — Architecture Analysis (Session Appendix)

A complete deep-dive of this codebase conducted July 2026, produced across one working session with Claude Code on branch `analysis/ai-code-review-architecture`. Three original goals, plus the synthesis work they led to:

1. Understand the architecture of an AI-powered code review workflow.
2. Identify design decisions that shaped long-term development and end-state.
3. Inform a build / partner / buy / self-host discussion around AI code review tools.

**Method:** parallel read-only investigations of the four major subsystems; git-history and internal-planning-doc archaeology (the repo documents its own architecture failure and rewrite); two focused deep-dives (eval harness, agent internals); then synthesis papers and a prototype spec. All claims cite file paths in-repo; benchmark numbers come from the team's own eval ledger (`evals/results/`) and planning docs (`docs-internal/`).

---

## Start here

| If you are… | Read |
| --- | --- |
| Deciding build/partner/buy | **[00-executive-onepager.md](00-executive-onepager.md)** → [06](06-minimal-bot-blueprint.md) → [08](08-due-diligence-brief.md) |
| An engineer studying the system | [01](01-review-pipeline.md) → [02](02-ai-engine.md) → [03](03-context-and-sandbox.md) → [10](10-agent-review-internals.md) |
| Interested in the strategy/trends story | [05](05-design-decisions.md) → [07](07-greenfield-2026.md) → [11](11-analysis-paper.md) |
| Ready to prototype | [13](13-review-and-explain.md) → [14](14-pr-guide-prototype-spec.md) → **[15-from-scratch-spec.md](15-from-scratch-spec.md)** |

## Document map

### Executive
- **[00-executive-onepager.md](00-executive-onepager.md)** — the build/partner/buy decision on one page: five framing facts, options table, three fastest vendor-sorting questions.

### Investigations (what the system is)
- **[01-review-pipeline.md](01-review-pipeline.md)** — webhook → transactional outbox → RabbitMQ → worker → 16-stage pipeline → comments; reliability engineering; comment lifecycle and re-review mechanics.
- **[02-ai-engine.md](02-ai-engine.md)** — provider abstraction and BYOK, the 4–5 LLM calls per review, prompt structure, the noise-management chain, Kody Rules tiers, the feedback-suppression learning loop, token/cost management.
- **[03-context-and-sandbox.md](03-context-and-sandbox.md)** — E2B sandbox and lease management, agent tools, the AST call-graph baseline, and the context sources that feed a review.
- **[04-platform-config-licensing.md](04-platform-config-licensing.md)** — six git-platform adapters (~35K LOC), the 6-level config cascade, AGPL+EE licensing split, and the LOC breakdown of all ~354K lines.

### Archaeology (how it got this way)
- **[05-design-decisions.md](05-design-decisions.md)** — nine decisions with long-term consequences, centered on the documented 13.8%-precision failure of generate-then-filter and the agent-first rewrite; three generations of homegrown LLM harness; the BYOK tax; evals arriving late.

### Synthesis (what to do about it)
- **[06-minimal-bot-blueprint.md](06-minimal-bot-blueprint.md)** — the essential ~3–8K-LOC review loop; what to keep from Kodus's scar tissue vs. defer; build/partner/buy/self-host implications.
- **[07-greenfield-2026.md](07-greenfield-2026.md)** — how this would be built today: which layers frontier labs now ship wholesale; the layer-by-layer disposition table; quantifying the provider-unification tax; what big context windows do *not* make obsolete.
- **[08-due-diligence-brief.md](08-due-diligence-brief.md)** — standalone vendor-evaluation checklist (9 sections); every question maps to a failure mode observed in this repo.

### Deep dives (load-bearing subsystems)
- **[09-eval-harness.md](09-eval-harness.md)** — the golden set (50 PRs / 136 findings), pairwise LLM judge, append-only ledger with replication discipline, per-suite protections, and the documented dedup-guard experiment. The most transferable asset in the repo.
- **[10-agent-review-internals.md](10-agent-review-internals.md)** — `agent-review.stage.ts` control flow, the policy-driven agent loop, the fail-open verifier and evidence gate, coverage machinery, the diff-boundary invariant, and the full degradation ladder.

### Papers (where this is going)
- **[11-analysis-paper.md](11-analysis-paper.md)** — consolidated findings, ten lessons, and seven future directions (investigation depth as a model knob; review-of-agent-output; executable verification; persistent codebase models; comment → fix → negotiation; the category question).
- **[12-wholesale-vs-learning-agent.md](12-wholesale-vs-learning-agent.md)** — one-size-fits-all vs. a small team-learning agent under the "useful in days, like a new hire" constraint. Verdict: wholesale generalist core + a legible, in-repo, PR-reviewable memory layer; automate suppression learning first.
- **[13-review-and-explain.md](13-review-and-explain.md)** — the two-purpose theory: findings for authors, guides for reviewers — both renderings of one investigation that current systems mostly discard. Includes the **watchers** addendum: cheap prompt-injectable DO/DON'T mini-reviewers for high-value, recent, or socially-awkward team rules.

### Specs (make it real)
- **[14-pr-guide-prototype-spec.md](14-pr-guide-prototype-spec.md)** — extension spec for the PR guide + watchers on top of an existing agentic finder: the InvestigationTrace contract, guide template and rendering rules, watcher YAML format and tiered execution, eval plan, and a ~one-engineer-month build plan.
- **[15-from-scratch-spec.md](15-from-scratch-spec.md)** — fully self-contained build spec for the complete two-purpose reviewer from zero: finder agent (tools, prompt skeleton, budgets, schemas), deterministic post-processing, guide, watchers, delivery/lifecycle, failure semantics, eval harness, cost budget, and a ~9-week build plan for 1–2 engineers. Design principles stated inline; no other doc required.

---

## Headline findings

- **The intelligence is a rounding error in the codebase.** Of ~354K LOC: ~30% dashboard, ~14% platform adapters, ~15% pipeline, ~8% durability plumbing, ~6% enterprise. The reviewer itself is a few thousand lines of prompts and orchestration.
- **Generation strategy determines precision; filtering cannot rescue it.** Single-shot generate-then-filter measured 13.8% precision and forced a mid-life agent-first rewrite; recall doubled at equal model, precision reached 0.4–0.8.
- **Model choice dominates every other variable**: 0.08–0.40 recall across models on identical infrastructure. Provider unification (BYOK, ~20–30K LOC plus a multiplied eval matrix) unifies interface while quality diverges 5×.
- **The harness commoditized underneath them.** Three homegrown LLM-engine generations converged on what frontier labs now ship as SDKs; the scaffolding (budget bands, rescue passes) exists to manage mid-tier models and shrinks as models improve — Kodus deleted whole recovery subsystems themselves.
- **The best fixes were deterministic**: a Jaccard dedup guard, a one-line prompt change (37%→82% rule recall), drop-don't-clamp diff boundaries. Deterministic-before-LLM everywhere.
- **Evals are the steering wheel** — golden set, pairwise judge, append-only ledger, N≥4 replication. Built late; should be built first. It's the one asset that compounds.
- **Noise is the adoption killer.** The rewrite's headline goal was 5–8 suggestions/PR instead of 20–30. A muted bot has zero recall.

## Provenance

Produced 2026-07-17 with Claude Code (Fable 5). Investigation subagents read the repo read-only; no product code was modified. Everything in this folder is analysis output. Two commits: `bb5e24c8a` (docs 01–10 + README), `40a19daaf` (papers 11–13), plus this appendix revision (00, 13-addendum, 14).
