# 02 — AI Engine: LLM Layer, Prompts, Post-Processing

## Provider abstraction & BYOK

Two layers:
- `packages/kodus-common/src/llm/` — provider adapters (Anthropic, OpenAI, Gemini, Vertex AI incl. Claude-on-Vertex, Bedrock, Novita, OpenRouter, OpenAI-compatible proxies like Moonshot/Z.ai), `getAdapter(providerId)` router, `byokProvider.service.ts` (BYOK config: main + fallback, per-provider auth fields, reasoning/temperature overrides, concurrency caps)
- `libs/llm/` — Vercel AI SDK integration (`byok-to-vercel.ts`), context-window lookup (`model-context-window.ts`: manual overrides → LiteLLM data → substring match → 128K default), reasoning normalization (`reasoning-options.ts`: one `reasoningEffort` knob mapped to Anthropic `budget_tokens` / OpenAI `reasoningEffort` / Gemini `thinking_budget_tokens`), hard-timeout wrappers (`llm-call.ts`: Promise.race for providers that ignore AbortSignal; 10min/call, 30min/agent)

Model resolution cascade: **BYOK main → BYOK fallback → (self-hosted: env-configured model) → (cloud: strategy table) → trial fallback (Groq `openai/gpt-oss-120b`)**. Deliberate: BYOK orgs never silently cascade onto platform-billed models (`libs/code-review/infrastructure/agents/collaborators/model-fallback.ts`).

Temperature override precedence: operator env var > per-model clamps (e.g. Moonshot forces temp=1) > caller.

## LLM calls per review

| # | Call | Model | Budget | Fallback behavior |
| - | ---- | ----- | ------ | ----------------- |
| 1 | **Finder agent** (tool loop) | BYOK main / trial | 30min agent, 10min per call | BYOK fallback or trial Groq |
| 2 | Dedup (single-shot) | BYOK or platform `gpt-5.4-mini` | 90s | skip → keep duplicates |
| 3 | Severity reclassification | same | 90s | default all to medium |
| 4 | Formatting (WHAT/WHY/HOW → prose) | same | 90s | skip → keep structured form |
| 5+ | Kody Rules semantic shards (per file + PR-level) | BYOK main | 10min | fail rules pass (partial error) |
| opt | Verifier (per finding, heavy mode) | BYOK main | — | finding kept unverified or dropped per policy |

## Review prompts (agent engine)

`libs/code-review/infrastructure/agents/prompts/review-prompt-blocks.ts`, `prompt-builder.ts`:

- **System**: agent identity (bug/security/perf specialist or generalist), a high-recall mindset ("assume the change is broken until proven safe"), a three-phase workflow — INVESTIGATE (read diffs, grep callers) → CHALLENGE (adversarial: null/concurrency/type/contract/race) → RESPOND (findings with evidence). Root cause must be in changed lines; cross-file findings anchor to the triggering changed line. Custom org overrides (`v2PromptOverrides`: category descriptions, severity flags, generation style) and memory rules are injected here.
- **User**: optional `@kody review <directive>`, PR title/body (truncated), line-numbered diffs, optional call graph, coverage contract (file tiers: focus/optional/skip + hunks), reporting rules (1–10 confidence), JSON output schema.
- Category prompts define mission / focus / do-not-report / reasoning policy (execution-trace thinking, not pattern-matching) / writing policy (WHAT/WHY/HOW).

Finder output schema: `{ reasoning, suggestions: [{ label, relevantFile, language, suggestionContent, existingCode, improvedCode, oneSentenceSummary, relevantLinesStart/End, severity, confidence }] }`.

## Post-processing chain (noise management)

1. **Line snapping** — drop findings anchored outside diff hunks (deterministic)
2. **Cheap dedup** — `collapseNearDuplicates()` word-overlap Jaccard ≥ 0.3 (free, before anything expensive)
3. **LLM dedup** — group by content similarity, keep the most detailed representative
4. **Verifier** (optional/heavy) — judge finding against frozen evidence, keep/drop
5. **Severity reclassification** — org-custom severity definitions honored
6. **Client filters** — severity floor, per-severity quantity caps, category toggles (`suggestion.service.ts`: `filterSuggestionsBySeverityLevel`, `prioritizeSuggestionsBySeverityLimits`, `filterCodeSuggestionsByReviewOptions`)
7. **Fine-tuning suppression** (EE) — embedding clustering vs. historical feedback

Target output: **5–8 suggestions/PR** (down from 20–30 in the old engine — that reduction was an explicit goal of the rewrite).

## Kody Rules (custom rules)

`libs/kodyRules/`, `libs/code-review/infrastructure/agents/providers/kody-rules-agent.provider.ts`:
- Rule model: title/description/scope (FILE | PULL_REQUEST)/pathPatterns/severity/optional `detector` regex/type (STANDARD | MEMORY)
- **Tiered execution**: T0 compiled regex detectors over added lines (zero LLM cost) → T1/T2 semantic rules via sharded single-shot judge calls (one per changed file + one PR-level; `kody-rules-sharded.judge.ts`). MEMORY rules are inlined into the finder system prompt instead.
- Rules can be managed in-repo (`.kody-rules/*.yml`) or via a centralized config repo.

## Fine-tuning / learning loop (EE)

`libs/kodyFineTuning/`: user feedback (thumbs, implemented-status) → suggestion embeddings → K-means clusters (≤50 per org/language/repo) → new suggestions matched by cosine similarity (threshold 0.6) → suppressed if the matched cluster is >60% negative. No actual model fine-tuning — it's retrieval-based feedback suppression.

## Token & cost management

`context-fit-planner.ts`, `adaptive-fit.ts`, `batch-runner.ts`:
- Estimation: 4 chars/token; 55% of window budgeted for prompt; ~62K chars static overhead (48K compact)
- Adaptive profiles by window: **full ≥64K / light ≥32K (drop call graph, skip secondary passes) / compact ≥16K (compress system prompt, trim rules) / minimal <16K (hunk-headers only, 4K chars/file) / unviable <8K (error)**
- Large PRs: low-signal file filter (tests/docs/css) → token-budget chunking → per-batch agent runs, merge; recursion depth cap 2
- File ceilings: 2000 files (agent engine) vs 350 (legacy)

## Cautionary notes found

- BYOK silently degrades quality end-to-end: a weak customer model under-rates severity in call #3, dropping findings below the customer's own severity floor — silent recall loss (they track `filter_false_drop@high` in evals)
- OpenAI strict-mode structured outputs required a custom zod→wire-schema converter (optionals produce invalid `required: []`)
- Chunked large PRs lose cross-batch patterns
- Every secondary pass has a graceful-degradation fallback — reviews rarely hard-fail on auxiliary LLM errors
