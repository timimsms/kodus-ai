# 04 — Platform Adapters, Configuration, Licensing, Scale

## Git platform abstraction

One interface: `ICodeManagementService` (~70 methods) — `libs/platform/domain/platformIntegrations/interfaces/code-management.interface.ts`. Map-based factory registers adapters at bootstrap (`platformIntegration.factory.ts`).

| Adapter | LOC |
| ------- | --- |
| GitHub (`github/github.service.ts`) | 7,448 |
| Bitbucket Cloud | 5,682 |
| Azure Repos (+1,367 request helper) | 5,257 |
| GitLab | 5,014 |
| Forgejo | 4,253 |
| Bitbucket Data Center | 3,255 |
| **Total platform services** | **~35,500** |

Visible platform pain, worked around in code:
- Optional interface methods + graceful degradation (issues unsupported on Azure/Bitbucket; `minimizeComment` GitHub-only; GitLab implements `Omit<ICodeManagementService, ...>`)
- Batch fetching only on GitHub (GraphQL aliasing for file content and users); everyone else falls back to sequential calls
- GitLab webhook actor ≠ MR author → dedicated `resolveMrAuthorFromWebhookPayload`
- Azure webhook duplicate detection via payload-hash cache; others rely on inbox/DB uniqueness
- GitHub Enterprise Server via octokit plugin; aggressive RSA key format normalization for App auth
- Comment threading/anchoring semantics differ per platform and leak into comment posting logic

Auth: GitHub App (installation tokens) / OAuth / PAT / basic, modeled as `AuthMode`. Webhook validation is a custom AES-256-CBC token scheme (`libs/common/utils/webhooks/webhookTokenCrypto.ts`) used as a query param on platforms like Azure — notably *not* per-provider HMAC signature verification everywhere.

## Configuration system

Cascade (later overrides earlier): **hardcoded defaults → global/org parameters → team parameters (`CODE_REVIEW_CONFIG` JSON blob) → per-repository → per-directory → in-repo `kodus-config.yml`** — merged via `deepMerge` in `libs/ee/codeBase/codeBaseConfig.service.ts`. A flag (`kodusConfigFileOverridesWebPreferences`) decides whether repo file or web UI wins.

Configurable surface includes: review categories on/off, severity floor, per-severity quantity caps, custom severity definitions, custom category descriptions, generation style prompt overrides (`v2PromptOverrides`), result language, ignore paths, re-review summary behavior, auto-approve, dry-run.

Plus **centralized config** (EE-ish, `libs/centralized-config/`, 5.7K LOC): one "config repo" holding `kodus-config.yml` and `.kody-rules/*.yml` for many repos, with discover/sync/stale-removal operations.

## Licensing

- Core: **AGPL-3.0** (`license.md`) — everything outside `libs/ee/` / `.ee.` files
- EE: proprietary "Kodus Enterprise License" (`license_ee.md`) — `libs/ee/` = 110 files / ~20K LOC: license & seat management (validates against their billing service), SAML SSO, audit logs, analytics warehouse (BigQuery), fine-tuning stage, resource limits per tier
- Self-host implication: core reviewer genuinely open; license checks phone home; SSO/audit/fine-tuning excluded

## Multi-tenancy

`OrganizationAndTeamData { organizationId, teamId }` threaded through 235+ files. Hierarchy: Organization → Team → repositories; parameters scoped per level. Identity: JWT + refresh, OAuth (GitHub/GitLab), SAML (EE), team CLI keys (`kodus_*`).

## Scale (LOC, excluding tests/node_modules)

| Area | LOC |
| ---- | --- |
| apps/web (Next.js dashboard) | ~105,000 |
| libs/code-review | ~53,800 |
| libs/platform (adapters + webhooks) | ~49,000 |
| libs/core (workflow, cache, observability) | ~28,900 |
| libs/ee | ~20,200 |
| apps/cli | ~18,900 |
| apps/api | ~18,200 |
| libs/organization | ~11,000 |
| apps/mcp-manager | ~7,100 |
| libs/identity | ~6,100 |
| libs/centralized-config | ~5,700 |
| libs/platformData | ~5,500 |
| everything else (agents, llm, sandbox, analytics, worker, webhooks, …) | ~25,000+ |
| **Monorepo total** | **~354,000** |

The intelligence — prompts, agent orchestration, post-processing — is on the order of a few thousand lines inside libs/code-review. Roughly: **~30% UI, ~14% platform adapters, ~15% review pipeline, ~8% durability plumbing, ~6% enterprise, and the remainder auth/config/CLI/observability.**
