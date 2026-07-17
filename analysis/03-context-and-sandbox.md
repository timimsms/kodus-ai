# 03 — Context Building, Sandbox, and Agent Infrastructure

How the system gives the model more than a raw diff.

## Context sources feeding a review

| Source | Mechanism | Infra required |
| ------ | --------- | -------------- |
| Diffs | Platform API → line-numbered unified format (`libs/common/utils/patch.ts`) | Platform auth; 30-concurrent fetch cap; PR+SHA cache |
| Whole repo (on demand) | Agent tools grep/readFile/listDir over a clone | Sandbox (E2B or local) |
| AST call graph | `kodus-graph` CLI: persistent per-repo baseline in Postgres (`ast_nodes`/`ast_edges`), PR-time subgraph export as XML | Separate AST_GRAPH_BUILD worker jobs, Bun runtime in sandbox |
| External docs | `searchDocs` tool via Exa API | `API_EXA_KEY` (optional) |
| @file references | Config-declared docs (ARCHITECTURE.md etc.) loaded into context layers | none |
| PR metadata | Title/body/commits | none |
| Team conventions | Memory rules inlined into system prompt | none |

## Sandbox

- `libs/sandbox/`, `e2b-sandbox/` template, `create-sandbox.stage.ts`
- E2B microVM: clones repo (PR branch, or base + applied diff for CLI mode), preinstalled git/ripgrep/node/bun, transparent egress proxy + iptables isolation
- **Lease manager**: pause/resume across reviews (hot start for re-reviews), 30s idle timeout, 3 acquire retries with backoff, force-push invalidates the lease
- Fallbacks: `LocalSandboxService` (self-hosted without E2B) → self-contained mode (no sandbox, diff-only review). Self-hosted compatibility was an explicit requirement in the rewrite plan.

## Agent runtime

- `libs/agent-harness/`: `AiSdkAgentRunner` (Vercel AI SDK native tool calling — not text-based ReAct), policies (budget / compression / completion-gate / force-finalize), tool registry, verifier ("HV2"), telemetry, BYOK integration
- `libs/code-review/infrastructure/agents/`: review-specific providers on top — orchestrator dispatches specialists (deep mode: bug + security + performance in parallel) or a generalist (fast/normal), plus the deterministic-first Kody Rules agent
- Step budgets per mode: fast ≈ 3–4 steps, normal ≈ 12–20, deep ≈ 100
- Multi-pass structure inside a review: finder → coverage recovery (untouched high-risk files) → second-chance → synthesis rescue → optional verify pass → optional heavy critic pass

## The notable historical fact

Two pipeline stages that pre-computed context — `CollectCrossFileContext` (planner → grep → sufficiency-check loop producing ≤60 snippets/200KB) and `GatherDocumentationContext` — were **deleted as dead code in June 2026** (`refactor(code-review): remove dead pipeline stages`). Agent tools subsumed them: an agent with grep/readFile fetches exactly the context it needs, when it needs it. Pre-computed context pipelines are an artifact of single-shot prompting.

`packages/kodus-flow` (the homegrown workflow/agent framework) is likewise a husk — mostly tests; orchestration is an imperative stage pipeline and the agent loop moved to the ai-sdk-based harness.

## Infra footprint summary

Required: Postgres, MongoDB (telemetry/suggestions), RabbitMQ (+delayed-message plugin), LLM provider key(s).
Optional: E2B account (cloud sandboxing), Exa (docs search), Langfuse/OTel (observability), billing service (license validation).
