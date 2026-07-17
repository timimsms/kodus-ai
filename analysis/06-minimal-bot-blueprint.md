# 06 — Minimal Code Review Bot Blueprint & Build/Partner/Buy Implications

## The essential loop

Strip Kodus to the value path its own pivot doc identifies:

```
GitHub webhook (opened / synchronize / "@bot review")
  → fetch PR diff, convert to line-numbered unified format
  → shallow-clone repo at head SHA into a workdir
  → ONE tool-using finder agent (grep / readFile / listDir),
    prompt: investigate → challenge → respond-with-evidence,
    output: JSON findings {file, lines, severity, confidence, what/why/how}
  → snap findings to diff hunks (DROP anything outside the diff — never clamp)
  → cheap dedup (word-overlap Jaccard), severity floor, hard cap ~5–8
  → post inline comments + one summary comment
  → store lastAnalyzedCommit; on synchronize, review only the delta
```

Plausibly **3–8K LOC** given 2026 agent SDKs provide the loop. (Kodus: ~354K.)

## Keep (Kodus's scar tissue — non-negotiable)

1. **Agentic finder, not single-shot.** Their single-shot engine scored 13.8% precision; no filter stack fixed it.
2. **Repo access for the agent.** A plain workdir clone suffices single-tenant; microVMs (E2B) matter only for untrusted code / multi-tenant isolation.
3. **Aggressive output limiting.** Dedup → severity floor → hard caps. Noise kills adoption faster than misses. Target 5–8 comments/PR.
4. **Diff-boundary discipline.** Drop out-of-diff findings (Kodus initially clamped them onto the nearest hunk — shipping false positives on unchanged code — and had to fix it).
5. **Comment lifecycle basics.** Delta re-reviews, collapse stale summaries, mark outdated, never re-post.
6. **A golden set + eval loop from day one.** Even 20 PRs with hand-curated known-good findings, an LLM judge, and an append-only ledger with N≥4 replication (see 09).
7. **Deterministic-before-LLM everywhere.** Regex before semantic rules; Jaccard before LLM dedup; snapping before verification.
8. **Fail-open verification.** Infra failure must never silently drop a finding.

## Defer (where the other ~330K LOC lives)

| Deferred | Kodus cost | Cheap substitute |
| -------- | ---------- | ---------------- |
| Multi-platform (6 adapters) | ~35K LOC | GitHub App only |
| BYOK / provider matrix | ~25K+ LOC + eval matrix | One strong model |
| RabbitMQ + outbox/inbox | ~30K LOC (core/workflow) | Postgres job table (`FOR UPDATE SKIP LOCKED`) |
| Web dashboard | ~105K LOC | In-repo YAML config |
| Custom rules engine | ~10K LOC | A rules markdown file the agent reads |
| Fine-tuning feedback loop | EE feature | 👍/👎 logging now, act later |
| AST call-graph baseline service | separate worker + Bun | Agent grep covers most of it |
| Config cascade (6 levels) | permanent test matrix | One config file, few knobs |
| Multi-tenancy/SSO/audit | ~26K LOC | Single-tenant |

## Build / Partner / Buy / Self-host

**Where the moat actually is.** Not pipeline plumbing (textbook patterns) and not the agent loop (commoditized by SDKs). The defensible work: (a) prompt/agent quality iterated against a golden set, (b) the noise-management layer, (c) the platform-adapter grind, (d) enterprise config/SSO/audit surface. Vendors amortize (c)+(d) across customers; (a)+(b) is where they differ from each other.

**Build** — more viable than when Kodus started: their v3 is roughly what you'd naturally build today on an agent SDK, and it took them two years and a rewrite to arrive there. Right if you want one platform, opinionated defaults, and control over model/prompts — and can commit to eval discipline. Budget the ongoing tuning, not the initial build.

**Partner/Buy** — use the due-diligence brief (08). Key questions: agentic or generate-then-filter? Measured precision/recall on a stated golden set, per model? Output caps and dedup? Comment lifecycle on force-push? If BYOK: who owns quality when the customer picks the model?

**Self-host Kodus** — AGPL core is real and designed for it (local sandbox fallback, env model config), but the footprint is Postgres + MongoDB + RabbitMQ (+plugin) + 4 Node apps; license checks call their billing service; SSO/audit/fine-tuning are proprietary EE. You'd operate an enterprise SaaS stack to get a review bot.

**Cross-cutting fact:** review quality is dominated by model choice (recall 0.08–0.40 across models on identical Kodus infrastructure). Whoever controls model selection controls the experience — an argument for building (you control it) or buying managed (vendor accountable), and against arrangements where quality risk lands on you without control.
