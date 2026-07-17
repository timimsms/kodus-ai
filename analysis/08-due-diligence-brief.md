# 08 — Due-Diligence Brief: Evaluating AI Code Review Tools

A standalone checklist for vendor evaluation (partner/buy) and for holding an internal build to the same bar. Every question below maps to a failure mode observed in the Kodus codebase or its history.

## 1. Generation architecture

- **Is finding generation agentic (tool-using, investigates the repo) or single-shot over the diff?**
  Single-shot generate-then-filter benchmarked at 13.8% precision here and forced a rewrite. If a vendor says "we filter heavily," that's the failed architecture.
- **Does the reviewer have repo access beyond the diff** (clone + grep/read), and how is it isolated (sandbox? customer CI? vendor cloud?)? Where does customer code physically go?
- **What happens on very large PRs?** (Chunking loses cross-file bugs; ask how they handle 100+ files.)

## 2. Measured quality — the load-bearing section

- **Show precision/recall on a named, versioned golden dataset.** Which repos, how many PRs, how were goldens curated, who judges matches, what's the judge-agreement number?
- **How many runs per reported number?** These metrics are noise-dominated; Kodus's internal rule is N≥4 with per-run arrays. A vendor quoting single-run numbers doesn't know their own variance.
- **Per-model numbers, not blended.** Same infrastructure here spanned 0.08–0.40 recall across models. Ask: which model will *my* tenancy run, and what are the numbers for exactly that configuration?
- **How do they detect quality regressions on model upgrades?** (Ledger + CI gates, or vibes?)

## 3. Noise management (the adoption killer)

- Average and max **comments per PR**? (Kodus targets 5–8; their old engine's 20–30 was cited as the product failure.)
- Deterministic **output caps, severity floors, per-category toggles**?
- **Dedup approach** — and its over-merge guard? (Over-merging silently drops real bugs; ask for their `goldens_lost` equivalent.)
- **Out-of-diff findings: dropped or re-anchored?** Re-anchoring (clamping) ships false positives on unchanged code. The correct answer is "dropped."
- Does anything **learn from feedback** (👍/👎, implemented), and can it be inspected/reset?

## 4. Delivery UX and comment lifecycle

- On new commits: **delta review or full re-review?** Are stale suggestions marked outdated? Are old summaries collapsed/replaced?
- **Force-push handling?**
- Re-review commands (`@bot review`), steerable focus directives, dry-run mode?
- Check-run/approval integration; can it block merge, and on what policy?

## 5. Failure semantics

- When an internal LLM pass fails (dedup, severity, formatting), does the review **degrade gracefully or fail**? What's the fail-open/fail-closed map?
- When verification infrastructure fails, are findings **kept** (fail-open) or silently dropped?
- Rate-limit behavior on shared GitHub App quotas — retry with provider reset awareness, or blind backoff?
- Is partial failure visible to the user (e.g., "rules pass failed, core review succeeded")?

## 6. Model strategy / BYOK

- If BYOK: **who owns quality when the customer picks a weak model?** Ask specifically about silent failure chains (e.g., weak model under-rates severity → finding falls below the customer's own filter → invisible recall loss).
- Are secondary passes (severity, dedup) certified per model, with fail-soft fallbacks — or does every model get treated as the platform baseline?
- Provider fallback semantics: can a BYOK org silently spill onto vendor-billed models?

## 7. Customization surface

- Custom rules: deterministic tier (regex/pattern, free) vs semantic tier (LLM)? Are rules versionable in-repo?
- Config precedence when both a repo file and a web UI exist?
- Prompt/severity-taxonomy overrides — and are those overrides covered by the vendor's own evals, or do they void the quality warranty?

## 8. Platform & operational fit

- Which git platforms are first-class vs degraded? (Feature variance is real: threading, batch APIs, check runs differ per platform.)
- Self-host: what's the true footprint (Kodus: Postgres + MongoDB + RabbitMQ + 4 apps + optional sandbox service)? What phones home (license validation)? What's excluded from the open core (here: SSO, audit, learning loop)?
- License: open core (AGPL here) vs proprietary; what does that mean for your deployment model?

## 9. Cost & latency

- Cost per review at your PR size distribution — and the LLM call count behind it (Kodus: 1 long agent call + 3–4 cheap passes + optional verification).
- P50/P95 review latency; behavior under provider rate limits.

## Scoring shortcut

Three questions separate serious vendors fastest:
1. "Show me your golden dataset and per-model precision/recall, with run counts." (Tests eval maturity.)
2. "What exactly happens to a finding on a line outside the diff?" (Tests noise discipline — one implementation detail that reveals the whole culture.)
3. "Walk me through a re-review after a force-push." (Tests delivery-UX depth.)
