# 13 — Reviewing and Explaining: The Two-Purpose Theory

*The theory under review: the best AI review bots will serve two purposes — (1) quick, comprehensive reviews for the PR's author, and (2) helpful prefaces and "guides" to the PR that speed up review for everyone else on the team.*

---

## 1. The theory, restated precisely

A review bot today produces one artifact — findings — aimed at one audience: the author, pre-merge. The theory says a second artifact is being left on the table: a **reviewer-oriented guide** to the PR — what it does, why, where the risk concentrates, what order to read it in, what's mechanical vs. what deserves scrutiny — aimed at the humans who still have to approve it. Purpose 1 reduces *defects*; purpose 2 reduces *review latency and reviewer cognitive load*, which is usually the actual bottleneck in team throughput.

## 2. The strongest argument: both artifacts are projections of the same investigation

This is the structural insight, and the Kodus internals make it concrete. To produce findings, the finder agent already:

- reads every diff hunk (coverage contracts force this for critical files),
- greps callers and reads dependencies across the repo,
- consults the call graph for blast radius,
- forms and tests hypotheses about what the change does and how it can break.

That is, **the agent builds a complete mental model of the PR — and then discards everything except the defects.** The reasoning field, the tool-call trail (last-20-calls summaries already exist for the synthesis-rescue pass), the coverage tiers (focus/optional/skip — literally a machine-generated "where to look" ranking), the call-graph context: all of it is exactly the raw material of a reviewer's guide, and all of it currently evaporates after the findings ship.

So the guide is not a second product requiring a second pipeline. It is a **second renderer over an investigation you already paid for.** Marginal cost: roughly one cheap formatting-tier LLM call — the same cost class as Kodus's existing summary/format passes (90-second, small-model, fail-soft).

## 3. What the evidence shows about the current state

Kodus (and the market generally) has vestigial versions of purpose 2, which confirms the demand while showing how under-served it is:

- A **summary comment** exists (`UpdateCommentsAndGenerateSummaryStage`) — but it's generated as a byproduct, describing *what changed* (a changelog), not *how to review it*.
- **PR-level comments** and a business-logic validation stage read PR intent — inputs a guide needs, already flowing through the pipeline.
- The **coverage contract** ranks files by risk tier for the agent's own attention — never shown to humans, though "read these 3 files carefully, skim the other 14" is precisely what a human reviewer wants.
- Market equivalents (walkthrough sections, file-change tables) are widely reported as ignorable — because a *description* of a diff the reviewer can already see adds nothing. The gap is *guidance*: ranking, sequencing, and de-risking.

The distinction that matters: a **summary** tells you what the PR contains. A **guide** tells you how to spend your attention. Only the second changes review time.

## 4. What a real guide contains

Rendered from the investigation trace, not from the diff alone:

1. **Intent and approach** — what the change does and the strategy chosen (from PR body + observed code, flagging mismatches between the two — itself a finding class).
2. **A reading order** — start at the entry point, then the state change, then the callers; the diff's alphabetical file order is adversarial to comprehension.
3. **Risk topology** — "the concurrency change in `lease-manager.ts` is the part that can hurt you; the other 12 files are mechanical renames *(verified by AST match, not just claimed)*."
4. **Blast radius** — what calls into the changed code, what contracts it must preserve (the call graph, finally shown to humans).
5. **The bot's own findings, contextualized** — "I flagged 3 things; #2 is the one worth your judgment" — which makes the guide a trust-building frame around purpose 1.
6. **Honest uncertainty** — "I could not determine why the retry count changed; ask the author" — converting silent gaps into review prompts.

## 5. Second-order effects that strengthen the theory

- **The trust flywheel runs backward from findings.** A wrong finding costs trust; a wrong guide is skimmed past; a *good* guide earns the credibility that buys patience for findings. Guides are the low-risk surface on which to build the relationship that findings need.
- **Guides make the bot's findings checkable.** Evidence trails ("I read X, grepped Y") let reviewers verify the bot's work the way the bot's own evidence-gate verifies the finder's.
- **Guides compound into documentation.** A corpus of PR guides is a living "how this system changes" record — new-hire onboarding material generated as a side effect. This connects directly to the learning-agent memory layer (doc 12): the same accumulated codebase knowledge improves both future reviews and future guides.
- **The AI-authorship endgame makes purpose 2 dominant.** As more code is agent-written (doc 11 §5.2), the human role shifts from *writing* to *overseeing*, and the scarce resource becomes human comprehension of machine-made changes. A guide is precisely the interface for that oversight. Purpose 1 becomes agents checking agents; purpose 2 becomes the human window into it.

## 6. The honest risks

1. **Automation complacency.** A confident guide that says "files 4–14 are mechanical" invites rubber-stamping. Mitigations are the same discipline Kodus applies to findings: *evidence or silence* — "safe to skim" claims only when deterministically verifiable (AST-identical rename, format-only diff); explicit uncertainty otherwise; and never let the guide assert overall safety ("LGTM" is reserved for humans).
2. **Guides can be noise too.** A 40-line preface on a 6-line PR is the summary-spam failure mode. Guides need the same caps-and-suppression doctrine as findings: length proportional to diff complexity, skippable, one comment, collapsed on re-review.
3. **Measurement is genuinely harder.** Findings have precision/recall against golden sets; guides need outcome metrics — time-to-first-review, time-to-approve, reviewer-reported usefulness, whether reviewers' comments concentrate where the guide pointed. Proxies exist (guide-accuracy spot-checks against goldens: did the guide's risk ranking contain the seeded bug?), but this eval suite doesn't exist yet anywhere, which is itself evidence the artifact is under-developed.

## 7. Addendum: mini-reviewers ("watchers")

A third artifact belongs alongside findings and guides: **watchers** — tiny, named, single-concern checks that codify a team's highest-value DO's and DON'Ts as prompts, run against every PR on a cheap, fast model. Example: a team migrating test frameworks ships the pair *DON'T: "don't add new RSpec specs"* / *DO: "write new tests in Minitest; see test/support/README"*.

Kodus validates the concept — its Kody Rules system is exactly this, matured into tiers: T0 compiled regex detectors (free, deterministic), T1/T2 semantic rules as sharded single-shot calls per changed file on a small model, memory rules inlined into the main prompt. The tiering is the right design and worth copying directly: **pattern-matchable watchers run as regex for free; judgment-requiring watchers get one cheap LLM call per touched file.**

Why watchers deserve to exist separately from the main finder:

1. **Recency beats priors.** A frontier model's training says RSpec is idiomatic Ruby; the team's *current* decision says otherwise. Mid-migration rules are precisely where a generalist reviewer is confidently wrong, and where an explicit injected rule wins.
2. **Low ambiguity tolerates cheap models.** "Does this diff add an RSpec file?" needs no reasoning depth — Kodus runs the equivalent passes on its mini-model tier at ~90s budgets.
3. **They absorb the socially expensive nits.** Rules human reviewers are tired of policing (or find awkward to keep flagging at colleagues) are ideal bot work — consistent, impersonal, tireless.
4. **They have lifecycles.** A migration watcher retires when the migration completes. Watchers should carry an owner and an expiry/review date, unlike permanent conventions.

Design sketch (full spec in doc 14): each watcher = `name + DON'T/DO pair + path scope + severity + optional regex detector + owner + expires`. Stored in-repo as plain text — this is the most concrete instance of doc 12's legible, team-owned memory layer, and the natural on-ramp for it: teams start by writing two or three watchers, and the memory habit grows from there. One caution from Kodus's evals: watcher prompts must say **"flag every occurrence"** — the default LLM behavior of flagging only the first instance per file cost them 37% vs. 82% occurrence recall until a one-line prompt fix.

Watchers also feed the guide (purpose 2): "this PR touches an area under active migration (RSpec→Minitest); two new specs flagged" is exactly the kind of preface that saves a human reviewer from re-litigating a settled decision in the comments.

## 8. Verdict

The theory holds, and the mechanism is stronger than the intuition behind it: **reviewing and explaining are not two features that pair well — they are two renderings of one investigation**, and current systems throw away the majority of the investigation's value by rendering only the defects. The near-term implication for any build/buy decision is a new line on the due-diligence list (doc 08): *does the product expose its investigation as reviewer guidance, or only as findings?* The long-term implication is bigger: as authorship shifts to agents, the guide — the artifact that lets a human efficiently supervise machine-made changes — is likely to become the primary product, with defect-finding as the supporting act. The bots that win will be the ones that make the humans around the PR faster, not just the code cleaner.
