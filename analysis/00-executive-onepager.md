# AI Code Review: Build / Partner / Buy — Executive One-Pager

*Basis: full-codebase analysis of Kodus AI (open-core review platform, ~354K LOC, 2 years of history including one documented architecture failure and rewrite). Details: docs 01–14 in this folder.*

## Five facts that frame the decision

1. **The AI is ~2% of the system.** The mass is delivery plumbing, git-platform adapters (~35K LOC for 6 platforms), a dashboard (~105K), and enterprise surface. The reviewer itself — prompts + agent orchestration + filters — is a few thousand lines.
2. **Architecture is settled.** Single-shot "generate then filter" fails (Kodus measured 13.8% precision and rewrote). The working pattern — a tool-using agent investigating a repo clone — is now shipped as commodity SDKs by frontier labs. Building the intelligence layer in 2026 means assembling, not inventing.
3. **Model choice dominates quality.** Same infrastructure, different models: 0.08–0.40 recall on Kodus's own ledger. Any option where the model is weak, or where quality accountability is split (customer-supplied keys), inherits this lottery.
4. **Noise, not misses, kills adoption.** The winning target is 5–8 high-precision comments per PR with disciplined re-review behavior. This is product tuning, not architecture — and it requires an eval harness (golden PR set + measurement discipline), which is the single most valuable, least visible asset in this category.
5. **The category is being absorbed.** Frontier labs and GitHub now ship review agents natively. Standalone vendors differentiate on noise management, team fit, and enterprise checkboxes — a shrinking middle.

## The options

| | **Build (minimal)** | **Buy / Partner** | **Self-host OSS (e.g., Kodus)** |
|---|---|---|---|
| Shape | GitHub App + agent SDK + deterministic filters + evals; ~3–8K LOC | Managed vendor product | AGPL core: Postgres+Mongo+RabbitMQ+4 apps |
| Time to value | Weeks to useful; a quarter to tuned | Days | Weeks (ops-heavy) |
| Ongoing cost | ~0.5–1 eng for tuning/evals + inference | Per-seat/usage fees | Ops burden + inference; EE features (SSO, audit) excluded |
| Quality control | Full (you pick model, prompts, caps) | Vendor-dependent; verify their evals | Full but you inherit their BYOK complexity |
| Best when | One platform, opinionated needs, want team-adaptive learning (doc 12) & PR guides (docs 13–14); data control | Multi-platform, enterprise checkboxes, no eng appetite for tuning | Hard data-residency need + real platform-ops capacity |
| Main risk | Underestimating tuning/eval commitment | Muted-bot shelfware; model-quality opacity | Operating a SaaS stack to get a bot |

## Recommendation frame

- **Default: buy for breadth, build for fit.** If the need is "review coverage across many teams/platforms now," buy — and use the due-diligence brief (doc 08). If the need is a reviewer that fits one org deeply — learned team rules, PR guides, controlled model — a minimal build is now a small-team-quarter, not a multi-year platform (blueprint: doc 06; spec: doc 14).
- **Don't build**: multi-provider LLM support, the agent harness, or a dashboard. All three are commodity or liability (doc 07).
- **Whatever the path, own a golden set** (~20–50 PRs with known-good findings). It's how you evaluate vendors, catch regressions, and keep leverage — and it's portable across all four options.

## Three questions that sort vendors fastest (from doc 08)

1. "Show your golden dataset and per-model precision/recall, with run counts." *(eval maturity)*
2. "What happens to a finding on a line outside the diff?" *(the right answer is: dropped, never re-anchored)*
3. "Walk me through a re-review after a force-push." *(delivery-UX depth)*
