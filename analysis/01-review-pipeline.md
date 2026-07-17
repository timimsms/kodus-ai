# 01 — End-to-End Review Pipeline

How a webhook becomes PR comments. Traced July 2026.

## Flow overview

```
Git platform webhook
  → apps/webhooks controller (respond 200 immediately, enqueue via setImmediate)
  → WorkflowJob + OutboxMessage saved in ONE Postgres transaction
  → OutboxRelay polls (adaptive 100ms–3s), claims batches of 50, publishes to RabbitMQ
  → Worker consumer (inbox pattern dedup) → WebhookProcessingJobProcessor
  → platform handler (e.g. githubPullRequest.handler.ts) → enqueue CODE_REVIEW job (outbox again)
  → CodeReviewJobProcessor: rate-limit check, BYOK concurrency gate, per-PR distributed lock
  → RunCodeReviewAutomationUseCase → CodeReviewPipeline (16 stages)
  → comments posted, check run set, AutomationExecution persisted
```

Key files:
- Ingestion: `apps/webhooks/src/controllers/github.controller.ts` (+ gitlab, bitbucket, azureRepos, forgejo)
- Outbox: `libs/core/workflow/infrastructure/workflow-job-queue.service.ts`, `outbox-relay.service.ts`
- Consumers: `apps/worker/src/main.ts`, `libs/code-review/workflow/code-review-job-processor.service.ts`
- Entry use case: `libs/ee/automation/runCodeReview.use-case.ts`
- Lock: `libs/automation/infrastructure/adapters/services/processAutomation/strategies/automationCodeReview.ts`

## Pipeline stages (current, agent engine — legacy engine removed)

Defined in `libs/code-review/pipeline/strategy/code-review-pipeline.strategy.ts`:

1. **ValidatePrerequisitesStage** — license check, permissions; SKIPPED if unlicensed
2. **ValidateNewCommitsStage** — re-review detection; force-push → `orphanedBaseCommit` → full rerun
3. **ResolveConfigStage** — merge default → org → repo → directory config (+ in-repo YAML)
4. **ValidateConfigStage** — abort on malformed config
5. **FetchChangedFilesStage** — diffs from platform API, converted to line-numbered unified format
6. **LoadExternalContextStage** — @file references, docs, prompt override packs
7. **InitialCommentStage** — "review starting" comment; collapses prior review on re-review
8. **BusinessLogicValidationStage** — PR description / business rules agent
9. **CreateSandboxStage** — E2B lease (or local fallback); shared by all agents
10. **AgentReviewStage** — the AI core (see 02, 10)
11. **CreatePrLevelCommentsStage** — PR-scope comments
12. **ValidateSuggestionsStage** — line-bound validation, dedup
13. **CreateFileCommentsStage** — inline comments; suggestion→comment ID mapping persisted
14. **AggregateResultsStage** — stats
15. **UpdateCommentsAndGenerateSummaryStage** — LLM summary; REPLACE or APPEND on re-review
16. **RequestChangesOrApproveStage** — check run PASS/FAIL/NEUTRAL; optional auto-approve

Shared mutable `CodeReviewPipelineContext` flows through all stages (`libs/code-review/pipeline/context/`), carrying config, changed files, suggestions, errors, and an AbortSignal.

## Reliability engineering

- **Transactional outbox**: job + message in one transaction; relay guarantees eventual publish. Adaptive polling: 100ms when busy → 3s idle. Max 10 publish attempts, exponential backoff to 1h.
- **Inbox pattern**: consumer records outbox message ID; duplicates skipped. Reaper cron reclaims stale PROCESSING messages (crash recovery).
- **Delayed exchange** (RabbitMQ delayed-message plugin): retry backoff via `x-delay` header. Rate-limited errors requeue with delay = GitHub bucket reset time + 5min buffer, capped at 1h.
- **Error classification**: RETRYABLE / NON_RETRYABLE / PERMANENT / CIRCUIT_OPEN / RATE_LIMITED (`libs/core/workflow/domain/enums/error-classification.enum.ts`); dead-letter queue after max retries.
- **Per-PR distributed lock** (`CODE_REVIEW:{org}:{repo}:{pr}`, TTL 60s, fail-open) prevents concurrent duplicate reviews.
- **AbortSignal racing** (`libs/core/workflow/infrastructure/abort-signal-race.ts`): pipeline bounded (~1h45m); guarantees worker slot release even when an LLM call or octokit retry hangs.
- Job state machine: `PENDING → PROCESSING → COMPLETED | FAILED | WAITING_FOR_EVENT | CANCELLED`.
- Automation outcome precedence: SKIPPED > ERROR (critical) > PARTIAL_ERROR (auxiliary failure, e.g. one agent failed) > SUCCESS. Auto-approve requires SUCCESS.

## Triggers

- Webhooks: `opened`, `synchronize`, `ready_for_review`, `reopened` (not `closed`)
- Commands in comments: `@kody review`, `--force` (ignore dedup), `--heavy` (extra critic pass), or a free-text directive (`@kody review focus on performance`) steered into the agent prompt
- Manual: REST endpoint, CLI (`kodus review`) via team API keys

## Comment lifecycle

- Suggestion delivery status: `DRAFT → IN_TRANSIT → DELIVERED → RESOLVED | OUTDATED`
- `lastAnalyzedCommit` stored per execution; synchronize events analyze only newer commits
- Force-push: last analyzed commit unreachable → full rerun + sandbox lease invalidation (via outbox message)
- New commits move/delete lines → affected suggestions marked OUTDATED, not reposted
- Re-review summary behavior configurable: REPLACE vs APPEND
- Status reactions on the PR (🚀 start, 🎉 success, 😕 error, 👀 skipped) as glanceable state

## Observations

- The durability stack (outbox/inbox/delayed exchange/locks) is textbook and genuinely needed at multi-tenant SaaS scale — and almost entirely unnecessary below it. A single-tenant bot gets equivalent behavior from a Postgres job table with `SELECT ... FOR UPDATE SKIP LOCKED` or a hosted queue.
- Rate-limit-aware requeueing (delay = provider reset time) is a detail worth copying anywhere GitHub App quotas are shared across tenants.
- Comment lifecycle is where user trust lives: delta re-reviews, collapsing stale summaries, and not re-posting known suggestions are all invisible when right and infuriating when wrong.
