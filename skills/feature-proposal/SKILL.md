---
name: feature-proposal
description: "Propose, challenge, and adjudicate the top 2 small-to-medium feature candidates for a project against its goal and roadmap: generate proposals with external evidence, run a sceptic sub-agent against each, have a judge sub-agent verify claims and render verdicts, then write a summary document. Use when the user asks what features to build next, for feature proposals or ideas, or wants proposals stress-tested before committing."
disable-model-invocation: false
---

# Feature Proposal

Produce the top 2 feature candidates for a project, each scrutinized by a sceptic and adjudicated by a judge, so the user gets a small set of increments they can defend — not a wish list. The process is check-and-balance by design: the agent that proposes is never the agent that judges.

## Invocation

The user asks for feature ideas, "what should we build next", top-N proposals, or asks to evaluate candidate features. Optional arguments:

- **N** — number of features to propose (default: 2).
- **Constraints** — the user's own sizing rules (e.g. "small to medium only", "no rewrites"). If not given, apply the defaults in Phase 1.

## Phase 0 — Ground in the project (never skip)

Before proposing anything:

1. Read the project's goal/roadmap document if one exists (e.g. PROJECT.md). If it does not, read README.md and infer the goal from the code; say so.
2. Inspect the actual code: module layout, the feature(s) the proposals will extend, existing tests, and any architecture decision records. Proposals must reference real symbols, real files, and real gaps — not imagined ones.
3. Ask the user which sources are off-limits as evidence. A common constraint (the default if unstated): do NOT use in-project research documents or a project-local knowledge base (e.g. RAG) as reference — proposals must stand on external, citable evidence and verified code facts.

## Phase 1 — Generate the proposals

For each of the N features:

- **Small to medium only.** Incremental changes that extend existing modules. If the user gave sizing constraints, they win. A proposal that requires a rewrite or a new subsystem is rejected before it ever reaches the sceptic.
- **On-mission.** Each proposal names which roadmap area or success criterion it serves. An idea that expands scope instead of deepening the stated direction is cut.
- **Justified with external evidence.** Research it with fresh web searches: benchmarks, peer-reviewed papers, and first-party library documentation. Cite them precisely (title, venue, year, key number). Evidence must be *applicable to this project's scale and domain* — a paper about web-scale systems does not automatically justify a change to a personal-scale tool; note the applicability gap yourself rather than letting the sceptic find it.
- **Grounded in verified code facts.** Each proposal states the current behavior it changes, with file and line references you verified by reading the code.

Present the N proposals to the user with justification and evidence before spawning any sub-agents.

## Phase 2 — The sceptic

Spawn ONE sceptic sub-agent (background; a fresh context window) that reviews ALL proposals (the top 2 by default). Give it:

- The full project context: goal, success criteria, roadmap, out-of-scope list, and the verified code facts.
- Each proposal with its justification and evidence.

Instruct it to be ruthless but fair, and to demand for each feature:

1. The strongest case AGAINST building it (is the problem real for THIS project's users and scale?).
2. Questions the proposal fails to answer.
3. Risks, hidden costs, and maintenance burden introduced.
4. Cheaper alternatives (do nothing? fix a known defect? smaller change?).
5. A verdict: BUILD / BUILD SMALLER / DEFER / DROP, with the single most important reason.

Plus an overall ranking and the one feature it would kill. The sceptic may verify code claims itself — encourage it to read the source rather than take the proposal's word.

## Phase 3 — The judge

Spawn ONE judge sub-agent (background) after the sceptic reports. Give it:

- The same project context and proposals.
- The sceptic's full analysis.

Instruct the judge to:

1. **Re-verify the load-bearing factual claims** against the repo and any installed library before ruling — do not take either side's word.
2. Weigh each side point by point; accept or reject the sceptic's key arguments explicitly.
3. Render a final verdict per feature: IMPLEMENT / IMPLEMENT REDUCED (exact reduced scope: what stays, what is cut) / DEFER (revival trigger spelled out) / DROP. If the sceptic proposed a replacement feature and it is genuinely better, the judge may promote it into the slot — say so explicitly.
4. For surviving features: concrete first step, and how it fits the project's existing test strategy.
5. A recommended implementation order (smallest/safest first) and a closing summary paragraph.

Do not run the phases concurrently: the judge needs the sceptic's output, and the sceptic needs the proposals.

## Phase 4 — The summary document

Write one document into the project's docs folder (follow the repo's existing naming convention, e.g. a date-stamped filename). It records the whole process, not just the outcome:

- Date, process description, and the evidence-sourcing constraints.
- An outcome-at-a-glance table: feature, proposal verdict, sceptic verdict, judge verdict.
- Per feature: the proposal with justification and evidence citations; the sceptic's key scrutiny points; the judge's verdict with what stays, what is cut, and any revival trigger.
- The recommended implementation order with one-line reasons.
- A closing summary paragraph.

Report the final verdicts and the document path to the user. Do not start implementing — the output of this skill is an adjudicated, prioritized proposal set. Implementation is a separate decision for the user (and typically flows into a spec via the to-spec skill).

## Failure modes to avoid

- **Proposing without reading the code.** Every proposal must cite verified current behavior. A proposal about a gap that does not exist is worse than no proposal.
- **Evidence laundering.** Do not stack five citations to paper over an applicability gap. One honest citation plus an honest scale assessment beats five borrowed ones.
- **Sceptic and judge in the same session or context.** They must be independent sub-agents with fresh contexts, or the check-and-balance is theater.
- **Judge rubber-stamping.** The judge's job includes rejecting good arguments from both sides; a verdict identical to the proposal is suspicious unless the sceptic found nothing real.
- **Scope explosion in the summary.** Record verdicts and scope; do not re-litigate the adjudication in the document.