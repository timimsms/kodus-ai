# 07 — Greenfield 2026: How Would This Be Built Today?

The question: given the AI landscape as of mid-2026, how much of Kodus would you still build? Which layers are now shipped wholesale by frontier model companies? And how much of the remaining complexity exists only to unify performance across LLM providers?

## The punchline

**Kodus's own trajectory answers the question.** Their v3 rewrite converged, piece by piece, on what frontier labs now ship as products: a tool-using agent loop over a repo checkout, with grep/read/list tools, budget policies, context compaction, prompt caching, and structured outputs. `libs/agent-harness` is, functionally, a homegrown Claude Agent SDK — built at consumer expense, three times (`@kodus/flow` → LangChain → ai-sdk + harness). Every subsystem they deleted along the way (`CollectCrossFileContext`, `GatherDocumentationContext`, the multi-pass coverage-recovery machinery) was a hand-built approximation of something the model+harness now does natively.

A 2026 greenfield build starts where Kodus ended, and skips the two years of convergence.

## Layer-by-layer disposition

### Shipped wholesale by frontier labs — don't build

| Kodus subsystem | What ships it today | Evidence from this repo |
| --------------- | ------------------- | ----------------------- |
| Agent loop, tool registry, ReAct orchestration (`libs/agent-harness`, `core-agent-loop.adapter.ts`) | Claude Agent SDK / OpenAI Agents SDK: the loop, native tool calling, retries, hooks | Built 3×; two divergent loops had to be consolidated; the pivot doc's tool list (grep, readFile, listDir, shell) *is* the built-in toolset of Claude Code |
| Context compaction & budget policies (CompressionPolicy, BudgetPolicy bands, force-finalize) | Harness-level auto-compaction; models that manage long-horizon budgets natively | These policies exist to keep mid-tier models from wandering or stalling — scaffolding for model weakness, not product features |
| Cross-file context pre-computation (planner → grep → sufficiency LLM loop) | The agent's own tool use | **Kodus deleted this themselves** (June 2026) once agents had tools |
| Documentation gathering stage | Agent web/doc search tools | Also deleted; became a `searchDocs` tool |
| Prompt caching economics | Provider-native prompt caching | They wired Anthropic cache-control manually into the harness; SDKs do this by default |
| Structured-output plumbing (zod→strict-wire shims, JSON repair, prose-recovery LLM, parser evals) | Native structured outputs on every frontier API | An entire eval suite (`parser`) + a capability matrix (`structured-outputs`) exists because *non-frontier* providers handle this inconsistently |
| Sandboxed execution management (E2B leases, renewal, invalidation) | Hosted agent runtimes (Codex cloud tasks, Claude Code in CI runners/GitHub Actions, agent sandboxes) | Still needed if you host multi-tenant reviews yourself; not needed if the review runs in the customer's CI |
| Conversation memory / learning loop (embedding clusters over feedback) | In-repo instruction files (CLAUDE.md-pattern), provider memory features | Kodus's "memory rules" already work this way — inlined text; the embedding-cluster suppression is the expensive version of "edit the rules file" |

### Built to unify LLM providers — the BYOK tax

This is the layer the question asks about directly, and it's larger than it looks:

- `packages/kodus-common/src/llm/` — 9 provider adapters, auth-field zoo (Vertex service accounts, Bedrock SigV4, OpenAI-compatible proxies)
- `libs/llm/` — reasoning normalization (one knob → `budget_tokens` / `reasoningEffort` / `thinking_budget_tokens`), context-window lookup tables, hard-timeout wrappers for proxies that ignore AbortSignal, temperature clamp tables (Moonshot forces temp=1)
- **Adaptive-fit profiles** (full/light/compact/minimal/unviable) — exists *entirely* because BYOK allows <64K-window models; no frontier model has shipped a window that small in years
- Model fallback chains with billing-aware no-cascade semantics
- Structured-output capability gating + retry wrappers (DeepSeek/Grok/Mistral reject `json_schema`)
- Secondary-pass model routing + per-model certification (`evals/secondary/BYOK-READINESS.md`: every BYOK model must pass full-dataset headlines at N≥4 or be fail-soft)
- The eval matrix multiplied by 8 tier-0 models, plus CI secrets for five providers

Direct code: roughly **20–30K LOC**. Indirect and larger: the eval-matrix multiplication, the per-model certification process, silent quality failure modes (a weak BYOK model under-rating severity drops findings below the customer's own filter — they track `filter_false_drop@high` because this shipped), and the support burden of "review quality is bad" tickets that are actually "customer chose a weak model" tickets.

**And the payoff is negative on quality:** the ledger shows recall 0.08–0.40 across models on identical infrastructure. Provider unification doesn't unify performance — it unifies *interface* while quality diverges 5×. The layer exists for commercial reasons (enterprise procurement, data governance, self-host) — legitimate reasons, but they are business requirements purchased at heavy engineering cost, not engineering necessities. A greenfield build should treat multi-provider as a priced feature request, never a default.

### Still yours to build — the actual product

1. **Platform delivery**: webhook handling, diff fetching, inline comment posting, comment lifecycle (delta re-review, outdated marking, force-push handling), check runs. Labs don't ship this; it's also where GitHub-native competitors (Copilot code review) have structural advantage.
2. **Noise management**: line-snap-and-drop, deterministic dedup guards, severity floors, hard caps, category filters. Deterministic, cheap, and *the* determinant of whether developers mute the bot. Note that Kodus's best dedup fix was deterministic post-processing, not more LLM.
3. **The prompts and taxonomy**: investigate→challenge→respond, do-not-report lists, severity definitions, writing policy. This is tuned judgment, accumulated via evals.
4. **The eval harness** (see 09): golden set, judge, ledger, replication discipline. Nothing ships this for your product; it is the compounding asset.
5. **Tenancy/config/enterprise** — only if selling to enterprises.

## What the 2026 build actually looks like

```
GitHub App (webhook + installation tokens)
  → Postgres job table (SKIP LOCKED), or run in the customer's CI entirely
  → runner: checkout at head SHA
  → Claude Agent SDK session: review prompt + in-repo rules file,
    built-in tools (grep/read/glob), structured findings output
  → deterministic post-processing: snap-to-diff, Jaccard dedup guard,
    severity floor, cap at 5–8
  → post inline comments + summary; track lastAnalyzedCommit
  → eval harness from day one (20+ golden PRs, judge, JSONL ledger)
```

- **~3–8K LOC.** One model vendor (add a second only when a customer contract demands it — and price it).
- The even-thinner variant — a GitHub Action wrapping a coding agent CLI with a review prompt — is nearly free and is the right spike/prototype, at the cost of multi-tenant control, latency, and centralized eval data.
- Engineering effort goes ~80% to prompts, noise controls, and evals; ~20% to plumbing. Kodus's ratio, forced by its era and its BYOK commitment, was closer to the inverse.

## What big context windows do NOT make obsolete

To keep the analysis honest — "just stuff the repo in 1M context" is not the answer either:

- **Cost & latency at scale**: per-review economics still favor an agent reading 20 files over ingesting 2,000 (caching narrows but doesn't erase this).
- **The diff-boundary and caps layer**: models will still comment on unchanged code and over-report; deterministic snapping/capping stays.
- **Comment lifecycle state**: inherently a database problem, not a context problem.
- **Verification as a pattern**: Kodus's confidence-scaled, fail-open verifier survives contact with 2026 — the *heavy* version (multi-pass rescue, evidence gates) was compensation for weaker finders and shrinks as models improve. Their v5 already deleted the coverage-recovery passes; expect the residue to keep shrinking.
- **Evals**: more capable models make measurement *more* important, not less — model upgrades silently shift precision/recall and only a ledger catches it.

## The strategic frame

The 2024–25 moat in this category was harness engineering — whoever could make mid-tier models investigate reliably won benchmarks. Frontier labs absorbed that layer. The 2026 moat is **eval-driven tuning + delivery UX + distribution**, and the labs are also now direct competitors at the product layer (Copilot code review, Codex review, Claude Code in CI). Anything you build should assume the intelligence layer keeps commoditizing, and invest in the two things that don't: your golden dataset of what a *good review means for your org*, and the delivery polish that keeps developers from muting the bot.
