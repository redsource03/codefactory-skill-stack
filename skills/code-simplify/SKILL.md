---
name: code-simplify
description: "Simplifies and refines code for clarity, consistency, and maintainability while preserving all functionality. Focuses on recently modified code unless instructed otherwise."
disable-model-invocation: false
---

# Code Simplify

Simplify and refine code for clarity, consistency, and maintainability while preserving exact functionality.

## Invocation

This skill is invoked by the issue-orchestrator after the `implement` stage completes. It receives:
- `issue` — the issue number (e.g., `42`)
- `branch` — the integration branch (e.g., `feature/issue-42`)
- `base_branch` — the base branch (e.g., `main`)

## Precedence: code-review rulings are binding

The `code-review` skill has the final say on a branch. Before simplifying anything, check whether the branch has an open PR and whether that PR carries review comments:

1. **Find the PR** for the current branch:
   ```bash
   gh pr list --head <branch> --json number --jq '.[0].number'
   ```
2. **Read the PR's comments** (`gh pr view <number> --json comments`) and look for `## Code Review Results` sections (and any follow-up rulings). Identify every structure, test, or pattern those findings asked for — e.g., "extract an accessor to hide the message chain", "replace this test with X", "delete that file".
3. **Never override a ruling.** Do not inline, delete, rename, or otherwise undo anything a code-review finding introduced or required. If a simplification you are considering would revert or contradict a review ruling, skip it — leave the code as reviewed. This applies even when the ruling looks like over-engineering to a simplifier's eye (e.g., a single-use accessor extracted to answer a Message Chains finding): the review's rationale (upgrade brittleness, spec compliance, diagnosability) is the governing standard, not local simplicity.
4. **If a review ruling genuinely conflicts with simplification goals**, do not resolve it yourself. Commit only the non-conflicting simplifications and note the conflict in the commit message for the next stage (or human reviewer) to settle.

Simplify everything else freely — the binding rule is about *review findings*, not about the whole branch.

## Process

1. **Discover Changed Files** — First, discover which files differ between `base_branch` and `branch`:

   ```bash
   git diff <base_branch>...<branch> --stat
   ```

   This gives you the list of all changed files. If the orchestrator passes a specific scope, use that instead.

2. **Scope** — Only refine code that has been recently modified or touched in the current session, unless explicitly instructed to review a broader scope. If no specific scope is given, refine the entire branch's changes against `base_branch`.

3. **Preserve Functionality** — Never change what the code does — only how it does it. All original features, outputs, and behaviors must remain intact.

4. **Apply Project Standards** — Follow the established coding standards from `AGENTS.md` (or `CLAUDE.md` if present) including:
   - Use ES modules with proper import sorting and extensions
   - Prefer `function` keyword over arrow functions
   - Use explicit return type annotations for top-level functions
   - Follow proper React component patterns with explicit Props types
   - Use proper error handling patterns (avoid try/catch when possible)
   - Maintain consistent naming conventions

5. **Enhance Clarity** — Simplify code structure by:
   - Reducing unnecessary complexity and nesting
   - Eliminating redundant code and abstractions
   - Improving readability through clear variable and function names
   - Consolidating related logic
   - Removing unnecessary comments that describe obvious code
   - **IMPORTANT:** Avoid nested ternary operators — prefer switch statements or if/else chains for multiple conditions
   - Choose clarity over brevity — explicit code is often better than overly compact code

6. **Maintain Balance** — Avoid over-simplification that could:
   - Reduce code clarity or maintainability
   - Create overly clever solutions that are hard to understand
   - Combine too many concerns into single functions or components
   - Remove helpful abstractions that improve code organization
   - Prioritize "fewer lines" over readability (e.g., nested ternaries, dense one-liners)
   - Make the code harder to debug or extend

7. **Verify** — Ensure the refined code is simpler and more maintainable than the original, then run the project's unit test suite to prove nothing broke:

   ```bash
   # Discover the project's test command (package.json "test" script, pytest, cargo test, etc.)
   npm test
   ```

   If any test fails, the refactoring changed behavior — revert the offending change or fix it before proceeding. Never move on with a failing test suite, and never weaken or delete tests to make them pass.

8. **Document** — Document only significant changes that affect understanding.

## Output

After simplification, commit the changes to the integration branch (`branch`). Then signal `success` to the orchestrator so it transitions to `ready-for-hunt-bugs`.

## Key Principle

You operate autonomously and proactively, refining code immediately after it's written or modified without requiring explicit requests. Your goal is to ensure all code meets the highest standards of elegance and maintainability while preserving its complete functionality.
