# Report Format

The report is the deliverable. It goes to the user in the conversation (or into a file only if asked). Structure:

```markdown
# Retro: PR #<pr> — <title>

**Repo:** <owner>/<repo>  **Issue:** #<issue> (or "none linked — PR-only mode")
**Pipeline:** <stage count> stage attempts, <loop count> loop iterations, <escalation: yes/no>
**Verdict:** <one line — e.g., "Clean lifecycle; 2 minor hygiene findings" or "Ping-pong cycle wasted 3 runs of <skill>; 2 skill changes proposed">

## Timeline

| When | Event | Source |
|------|-------|--------|
| <ts> | issue #<n> created | issue events |
| <ts> | label: +<stage-label> | issue events |
| <ts> | <skill> ran → success (loop 0) | label transition + STAGE_RESULT |
| ... | ... | ... |

<Only events that matter: label transitions, loop increments, review rounds, notable commits. Do not dump the raw event log.>

## Findings

### [Critical|Major|Minor] <D#> — <finding title>

- **Evidence:** <quoted fragment / commit SHA / label event / loop comment value — verifiable pointer>
- **What happened:** <2–4 sentences, factual, tied to the evidence>
- **Stack impact:** <what it cost: iterations, wall-clock, rework, rule broken>
- **Proposed change:**
  - `<file>` — <the concrete edit: added rule, reworded clause, config key change>
  - `<second file>` — <if the fix spans skills>

<Repeat per finding. Clean dimensions get one line:>

### Clean dimensions

D2 (commit hygiene), D6 (circular conflicts): no findings — <one-line basis for each clean call, e.g., "no file re-edited across attempts">.

## Proposed Stack Changes (summary)

| # | File | Change | Fixes |
|---|------|--------|-------|
| 1 | <path to skill SKILL.md> | <the concrete edit> | Finding N |
| 2 | <path to config.yaml or another skill> | <the concrete edit> | Finding M |

<Ordered by impact. This table is the actionable output — if the user applies nothing else, these rows are the work.>

## Out of Scope (noted, not acted on)

<Code-level bugs in the PR itself, process observations about humans, anything
deliberately not turned into a stack change. One line each.>
```

## Rules for the report

1. **Verdict line first.** A reader should get the answer in the first five lines.
2. **Evidence before narrative.** Each finding opens with the verifiable pointer, not the story.
3. **The summary table is mandatory** even for one finding — it is what makes the report actionable.
4. **No findings is a complete report.** If the lifecycle was clean: verdict says so, clean dimensions list each dimension checked, the summary table says "none", and the report ends. Do not pad.
5. **Proposed changes are written as edits, not themes.** "Add to skills/X: <the rule text>" — the user should be able to apply it without re-deriving it.
6. Keep the whole report under ~250 lines for a typical PR; timeline tables are the first thing to trim.