# Kodus AI — Architecture Analysis

Working notes from a deep-dive into this codebase, conducted July 2026. Three goals:

1. Understand the architecture of an AI-powered code review workflow.
2. Identify design decisions that shaped long-term development and end-state.
3. Inform a build / partner / buy / self-host discussion around AI code review tools.

## Contents

| Doc | Subject |
| --- | --- |
| [01-review-pipeline.md](01-review-pipeline.md) | End-to-end flow: webhook → outbox → RabbitMQ → worker → 16-stage pipeline → PR comments, plus comment lifecycle and re-review mechanics |
| [02-ai-engine.md](02-ai-engine.md) | LLM layer: provider abstraction, BYOK, review prompts, the finder agent, secondary passes (dedup/severity/format), Kody Rules, fine-tuning loop |
| [03-context-and-sandbox.md](03-context-and-sandbox.md) | Context building: E2B sandbox, agent tools, AST call-graph baseline, cross-file context, token budgeting |
| [04-platform-config-licensing.md](04-platform-config-licensing.md) | Git platform adapters, config cascade, EE licensing model, LOC breakdown |
| [05-design-decisions.md](05-design-decisions.md) | Archaeology: the 13.8%-precision pivot, framework churn, and other decisions with long-term consequences |
| [06-minimal-bot-blueprint.md](06-minimal-bot-blueprint.md) | What a minimal code review bot looks like; build/partner/buy/self-host implications |
| [07-greenfield-2026.md](07-greenfield-2026.md) | **Final analysis**: how this would be built today; which layers frontier labs now ship wholesale; how much of the stack exists to unify LLM providers |
| [08-due-diligence-brief.md](08-due-diligence-brief.md) | Standalone vendor due-diligence checklist for evaluating AI code review tools |
| [09-eval-harness.md](09-eval-harness.md) | Deep dive: how quality is measured (golden sets, ledger, benchmark pipeline) |
| [10-agent-review-internals.md](10-agent-review-internals.md) | Deep dive: `agent-review.stage.ts`, agent-harness policies, verifier, coverage machinery |
| [11-analysis-paper.md](11-analysis-paper.md) | **Paper**: consolidated findings, lessons learned, and future directions for AI review agents |
| [12-wholesale-vs-learning-agent.md](12-wholesale-vs-learning-agent.md) | **Paper**: one-size-fits-all wholesale agent vs. a small, legible, team-learning agent |
| [13-review-and-explain.md](13-review-and-explain.md) | **Paper**: the two-purpose theory — reviews for authors + PR guides for the reviewing team |

## Headline findings

- **The AI is a small fraction of the system.** Of ~354K LOC, the review intelligence is a few thousand lines of prompts and orchestration. The mass is delivery plumbing (~30K), platform adapters (~35K), the web dashboard (~105K), and enterprise surface (~20K EE).
- **The original architecture failed on precision and forced a rewrite.** Single-shot generate-then-filter scored 13.8% precision on their own benchmark; the mid-2026 agent-first rewrite (tool-using finder agents in a sandbox) roughly doubled recall at equal model and pushed precision to 0.4–0.8 depending on model.
- **They rebuilt the LLM harness three times** (homegrown `@kodus/flow` → LangChain → Vercel AI SDK + custom agent-harness), converging on the shape frontier labs now ship as SDKs.
- **A large share of the LLM-layer complexity exists solely to unify providers** (BYOK across 9 providers): reasoning-config normalization, context-window tables, adaptive prompt degradation, structured-output shims, fallback chains. Quality is dominated by model choice regardless (recall 0.08–0.40 across models on identical infrastructure).
- **Review quality is steered by evals, not architecture.** The golden set (50 PRs / 136 goldens), per-stage eval suites, and an append-only results ledger are what let the team detect failure and validate the rewrite.
