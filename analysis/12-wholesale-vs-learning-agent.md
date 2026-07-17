# 12 — Wholesale Review Agent vs. Small Learning Agent

*The question: a one-size-fits-all, fully-formed review agent versus a minimal, configurable agent that grows and learns inside the team — under the constraint that, like a new hire, it must be useful within the first few days.*

---

## 1. Defining the poles

**Pole A — the wholesale agent.** Arrives with fully-formed opinions: pretrained review taxonomy, generic severity model, hundreds of implicit rules. Works on any repo at minute zero. Customization is *subtractive* — filters, toggles, caps that suppress parts of a fixed behavior. This is Kodus's core, and it's Copilot code review, CodeRabbit, etc.

**Pole B — the seed agent.** A minimal generalist core plus an initially-empty, team-owned knowledge layer. It starts by reading the team's onboarding material and gets better by accumulating team-specific judgment: conventions, past decisions, what this team considers a blocker vs. a nit. Customization is *additive* — the agent's opinions grow where the team feeds it.

## 2. The new-hire constraint changes the framing

The constraint — "useful within days, like a normal employee" — is the key insight, because it exposes what makes new hires useful early. A good senior hire is productive in week one not because they know the codebase, but because they bring **general engineering skill** plus the ability to **read the onboarding docs** and **calibrate fast from feedback**.

Mapped to agents: general skill = the frontier model; the onboarding docs = in-repo rules/context files; fast calibration = the learning layer. So Pole B done right is **not** "an agent that knows nothing." It's a strong generalist with an empty team-memory — exactly a senior hire on day one. The 2026 reality is that the frontier model gives Pole B roughly Pole A's day-one competence *for free*, which collapses most of the historical argument for Pole A.

That reframes the question from *"generic vs. learned"* to: **where does the adaptation live, and who curates it?**

## 3. What the Kodus evidence says

Kodus is instructive because it is secretly a hybrid, and its history grades both strategies:

- **The wholesale core failed on fit before it failed on skill.** The 20–30 generic suggestions/PR problem is Pole A's signature failure: every team pays the union of every other team's preferences. The rewrite's headline goal (5–8 suggestions) was a fit goal, not a skill goal.
- **Its customization surface is a cautionary tale about knobs.** Six config levels, prompt overrides, custom severity taxonomies, per-directory settings — Pole A vendors approximate learning with configuration, and every knob is a permanent test-matrix dimension and support surface. **Configuration is not learning**; it's the vendor outsourcing the adaptation work to the customer's admin.
- **Its learning loop learned what NOT to say.** The fine-tuning system (embedding clusters over 👍/👎/implemented feedback, >60% negative → suppress) is pure noise-suppression learning. Notably, this is the *only* learning Kodus automated — and it's the right first choice, because suppression has bounded downside (a missed nit) while learned *assertions* have unbounded downside (confidently wrong team-specific claims).
- **Its "memory rules" are the legible alternative.** Team conventions written as text, inlined into the system prompt — a rules file. Boring, inspectable, git-diffable. The embedding clusters, by contrast, are opaque: no one can review what the bot has "decided" about the team.

## 4. The dimensions that actually decide it

### Time-to-value curves
Pole A: flat — day 1 ≈ day 400. Pole B: starts marginally lower (generalist without conventions), compounds if learning works. With frontier models, the day-1 gap is small; the question is whether B's slope is real. Evidence that it is: Kodus's own data shows a single convention-level prompt line moved rule recall 37%→82% — team-specific knowledge injected as text has enormous leverage. The crossover, if B's memory layer functions, is weeks, not quarters.

### What "learning" can mean today (no weight updates)
1. **Self-amending rules files** — the agent proposes edits to its own onboarding doc based on feedback and merged-PR outcomes; humans approve the edits **as PRs**. Learning becomes a reviewable artifact.
2. **Feedback-driven suppression** — Kodus's cluster mechanism, or simpler: per-pattern mute lists with decay.
3. **Retrieval over team history** — past review decisions, incident postmortems, "we tried that in #482."
4. **Severity calibration** — what this team actually blocks merges on, learned from what they actually block merges on.
5. **Codebase memory** — accumulated architectural knowledge (see doc 11 §5.4), shared with the guides concept (doc 13).

### Failure modes, honestly

| | Pole A (wholesale) | Pole B (learning) |
|---|---|---|
| Signature failure | Mute-button death; knob explosion | Overfitting to the loudest engineer; drift; stale memory |
| Wrongness mode | Generic irrelevance | Confident team-specific wrongness |
| Auditability | Vendor-opaque but stable | Depends entirely on memory design |
| Vendor economics | Amortizes beautifully | Per-team state = support burden |

Pole B's risks are real and mostly governance-shaped: whose feedback counts, how memory decays, how a bad learned rule gets un-learned. All three are solved by one design decision — **make the memory legible and team-owned**: plain text, in-repo, versioned, changed only by reviewed PRs (whether human- or agent-authored). An embedding store can't be code-reviewed; a rules file can. This is the difference between an employee whose growth you can mentor and one whose beliefs you can't inspect.

### The "within reason" schedule
- **Day 1–3**: generalist review at frontier-model quality, reading whatever onboarding docs exist (CLAUDE.md, CONTRIBUTING, ADRs). Useful immediately — this is table stakes, supplied by the model, not the product.
- **Week 1–2**: first learned suppressions land ("this team doesn't care about X"); the agent's proposed rules-file edits start appearing as small PRs.
- **Month 1–3**: calibrated severity, team-vocabulary findings, codebase memory reducing per-PR investigation cost. This is where B pulls away and A has nothing left to offer but more knobs.

## 5. Verdict

The binary is false, but not symmetric. **The generalist core should be wholesale** — it's commoditized, frontier-supplied, and covers the new-hire constraint. **The adaptation layer should be learned, legible, and team-owned** — not a vendor knob panel, and not an opaque embedding store. The winning design:

1. Frontier generalist finder (buy this capability; never build it).
2. A small, plain-text, in-repo memory: conventions, suppressions, severity calibration, architectural notes.
3. The agent proposes its own memory edits; the team approves them as PRs. The bot's growth has a diff history.
4. Suppression learning automated first (bounded downside); assertion learning gated by humans (unbounded downside).
5. Evals per team, not just per product: the golden set gradually becomes *this team's* definition of a good review.

In the hiring metaphor: don't choose between a consultant with a binder of generic best practices and a promising junior. Hire the strong senior generalist — and make sure their accumulating knowledge of your team lands in a document you can read, correct, and keep if they leave. That last clause is also the vendor-lock-in question: in Pole B done right, **the team owns the bot's education**, and can take it to any model that can read.
