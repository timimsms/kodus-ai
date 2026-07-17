# 11 — AI Code Review Agents: Findings, Lessons, and Future Directions

*An analysis paper based on a deep-dive of the Kodus AI codebase (~354K LOC, April 2025 – July 2026 history), its internal planning documents, eval infrastructure, and experiment records.*

---

## Abstract

We studied a production AI code review platform end-to-end: its delivery pipeline, LLM engine, agent infrastructure, evaluation harness, and — unusually — its documented failures. The system's own history contains a controlled experiment in review-bot architecture: a single-shot generate-then-filter engine that benchmarked at 13.8% precision, and the agent-first rewrite that replaced it. From this we extract findings about where the engineering mass of such systems actually lives, lessons that generalize to any team building or buying review automation, and a projection of where the category goes as frontier models absorb successive layers of the stack.

---

## 1. What we studied

Kodus is an open-core (AGPL + proprietary EE) AI code review platform: 4 NestJS/Next.js apps, ~28 libraries, supporting five git platforms and nine LLM providers. Primary sources: the codebase itself; `docs-internal/planning-agent-first-review.md` (the rewrite plan, with benchmark numbers); `evals/` (golden datasets, experiment logs, an append-only results ledger); and ~5,400 commits of history including the removal of two previous LLM-engine generations.

## 2. Findings

### 2.1 The intelligence is a rounding error in the codebase

Of ~354K LOC: ~30% web dashboard, ~14% git-platform adapters, ~15% review pipeline, ~8% queue/durability plumbing, ~6% enterprise features. The prompts, agent orchestration, and post-processing that constitute the actual "AI reviewer" are a few thousand lines. Anyone modeling build cost from the intelligence layer alone will be off by more than an order of magnitude — and anyone modeling *value* from the plumbing will make the opposite mistake.

### 2.2 Generation strategy determines precision; filtering cannot rescue it

The v1/v2 engine made one context-stuffed LLM call per changed file, over-generated (20–30 suggestions/PR), and filtered with a heavy multi-stage "safeguard." Result: 13.8% precision, 46.7% recall. The rewrite replaced *generation* — tool-using agents that grep, read, and verify before suggesting — while keeping the filters. Recall doubled at equal model; precision reached 0.4–0.8. The filters didn't change; the generator did. This is the central empirical result of the study.

### 2.3 Model choice dominates every other quality variable

The eval ledger records recall from 0.08 to 0.40 across models *on identical infrastructure*. No pipeline sophistication closed a fraction of that gap. Corollary: architectures that let customers choose weak models (BYOK) ship a quality lottery, and the vendor owns the blame either way.

### 2.4 A large fraction of harness code is compensation for model weakness

The agent-harness's budget bands, force-finalize policies, completion gates, prose-recovery fallbacks, and evidence gates exist to keep mid-tier models from wandering, stalling, or hallucinating investigation. The system's own evolution shows this scaffolding shrinking as models improve: v5 deleted the multi-pass coverage-recovery machinery once in-loop steering sufficed.

### 2.5 The best fixes were deterministic

The highest-leverage quality improvements on record were not model upgrades: a content-similarity guard (plain Jaccard) that cut dedup's real-bug loss from 3.0 to 0.5 per run; a prompt line ("report EVERY occurrence") that took rule recall from 37% to 82%; a boundary rule (drop out-of-diff findings instead of clamping them) that eliminated a class of false positives. Cheap deterministic passes gate expensive LLM passes everywhere in the mature system.

### 2.6 Evals are the steering wheel, and they arrived late

The golden set (50 PRs / 136 hand-curated findings), pairwise LLM judge, and append-only ledger — with hard-won disciplines (N≥4 replication, "carry the noise," "carry comparability") — are what made the v2 failure undeniable and the v3 improvement measurable. The team shipped for over a year before this existed.

## 3. Lessons learned

1. **Invest in generation, not filtration.** Investigation-before-suggestion is the architecture; everything downstream is cleanup.
2. **Build the eval harness first.** It is the only compounding asset; every other layer churns.
3. **Never trust a single run.** These metrics are noise-dominated; teams that don't replicate are steering on static.
4. **Deterministic-before-LLM as doctrine.** Regex before semantic rules, Jaccard before LLM dedup, snapping before verification, caps before everything.
5. **Noise is the adoption killer.** The rewrite's headline goal was not "find more bugs" but "5–8 suggestions instead of 20–30." A muted bot has zero recall.
6. **Fail open on infrastructure, fail closed on evidence.** A verifier crash must not silently drop a real finding; a finding about a file the agent never read must not survive unexamined. Kodus implements both, and the pairing is correct.
7. **Comment lifecycle is the trust surface.** Delta re-reviews, outdated-marking, collapsed stale summaries, force-push handling — invisible when right, fatal when wrong.
8. **Don't build the harness.** Three generations of homegrown framework (kodus-flow → LangChain → ai-sdk + custom) were undifferentiated cost. The layer commoditized underneath them.
9. **Multi-provider support is a priced business feature, not an engineering default.** It cost ~20–30K LOC plus a multiplied eval matrix, and *diverged* quality rather than unifying it.
10. **Every configuration knob is a permanent liability.** A six-level config cascade with prompt overrides is a test matrix that never shrinks.

## 4. Trends visible in the 2024→2026 arc

- **Architecture**: single-shot prompting → pre-computed context (RAG, cross-file collectors, doc gatherers) → agentic on-demand investigation. Each stage obsoleted the previous stage's context machinery; Kodus deleted its own.
- **Harness commoditization**: bespoke agent loops → framework loops → provider SDKs. The differentiating layer moved up-stack each time.
- **Verification patterns matured**: from "filter everything post-hoc" to confidence-scaled, fail-open, evidence-gated verification tightly coupled to the finder.
- **Labs moved up-stack**: by 2026, frontier vendors ship not just models but the loop, the tools, the caching, and increasingly the *product* (platform-native review agents). Review startups compete with their suppliers.
- **Measurement became the differentiator**: the teams that can prove precision/recall per model per config are the ones that caught their own failures.

## 5. Future directions

Projecting these trends forward, with the usual epistemic caveats:

### 5.1 Investigation depth becomes a model knob, not an architecture

Budget policies, coverage gates, and multi-pass rescue exist because callers must externally ration a model's attention. As models expose native effort control and manage long-horizon investigation internally, the harness residue keeps shrinking. The end state: a review is one API call with an effort parameter, and the "pipeline" is pre/post-processing around it.

### 5.2 Review shifts left — and its dominant subject becomes AI-written code

As authorship moves to coding agents, post-hoc PR review becomes review-of-agent-output. Two consequences: (a) review moves earlier — at generation time, in-IDE, pre-commit — because the marginal cost of reviewing while context is hot is lower; (b) the review agent's role shifts from "catch human slips" toward "independent adversarial check on another model's work," where diversity of model/prompt/perspective matters more than raw capability. Kodus's parallel specialist lenses (bug/security/perf) prefigure this.

### 5.3 From reading code to executing it

Today's verification reads code (frozen-evidence judging). The sandbox is already there; the obvious next step is *executable* evidence: reproduce the bug, run the test, type-check the claim, measure the query count. "Findings with repro" would collapse the precision problem — a demonstrated failure is not a false positive. Expect the winning bots to spend sandbox cycles on proof, not just retrieval. (Kodus's `checkTypes` tool and committable-fix machinery are first steps.)

### 5.4 Persistent codebase models replace per-PR archaeology

Kodus maintains an AST call-graph baseline per repo — a primitive persistent understanding. The trajectory: continuous background indexing → accumulated architectural memory → a bot that already knows the invariants, hot paths, and past incidents when the PR arrives. Per-PR investigation then spends its budget on the *delta*, not on rediscovering the system. This converges with team-adaptive memory (see doc 12).

### 5.5 From commenting to fixing to negotiating

The progression is visible in the code already (committable suggestions, "Morph" fix application): comment → one-click fix → autofix PR → and, once authors are also agents, review becomes a *negotiation between agents* with humans adjudicating escalations. The comment thread as the medium of review is an artifact of human-to-human workflows and will not survive unchanged.

### 5.6 Evals consolidate; quality claims become auditable

Golden-set benchmarks (Kodus built theirs on a public benchmark repo) will standardize the way model benchmarks did, with the same fate: teaching to the test. The durable version is org-private golden sets — "what does a good review mean *here*" — which double as the bot's fitness function and the team's engineering-standards documentation.

### 5.7 The category question

Code review may not survive as a standalone product category. It sits between authorship (coding agents), CI (execution), and knowledge (codebase understanding) — and all three are being absorbed into SDLC-wide agent platforms. The defensible positions are: the platform itself (labs, GitHub), the org-specific quality layer (golden sets, learned conventions, legible memory), or the delivery UX that humans actually trust. The middle of the stack — generic harness + generic prompts — is already gone.

---

## 6. Conclusion

The Kodus codebase records, in one repository, the full arc of first-generation AI code review: the plausible-but-wrong architecture, the measurement infrastructure that exposed it, the agentic rewrite that fixed it, and the steady deletion of scaffolding as models improved. The transferable core is small and stable: *investigate before suggesting; measure before believing; suppress before posting; and put your engineering into the two assets that don't commoditize — your golden set and your users' trust.*
