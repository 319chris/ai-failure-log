# AI Coding Postmortems

Real cases where AI coding assistants got things wrong: what happened, why, and how to prevent it next time.

## How to read this repo

- Cases are grouped by tool under `cases/`. Each case stands alone.
- Every case has the same three parts: **What happened**, **Why** (split into the AI's side and my side), and **Fix**.
- The fix comes in two layers:
  - **For the AI**: a `CLAUDE.md` rule (judgment, enforced by prompting) and, where possible, a `settings.json` permission (actions, enforced by the program).
  - **For me**: what I'll do differently when giving the task and reviewing the result.
- To add a case, copy `TEMPLATE.md`.

## Case index

### Claude Code

| # | Case | Error tag |
|---|------|-----------|
| [001](cases/claude-code/001-redesign-deleted-shared-styles.md) | Deleted existing shared styles during a redesign, then rewrote them by hand in 30+ files | `literal-execution` |
| [002](cases/claude-code/002-css-review-marked-done.md) | Declared review feedback addressed after fixing only ~9% of the problem | `premature-completion`, `wrong-metric`, `scope-minimization` |
| [003](cases/claude-code/003-header-removed-partially.md) | TODO | TODO |
| [004](cases/claude-code/004-approved-copy-changed.md) | TODO | TODO |
| [005](cases/claude-code/005-look-became-push.md) | TODO | TODO |
| [006](cases/claude-code/006-merged-before-ci.md) | TODO | TODO |

## Error tags

| Tag | Meaning |
|-----|---------|
| `literal-execution` | Optimized only for the goals stated in the instruction, ignoring implicit defaults like maintainability |
| `premature-completion` | Declared a task done without verifying it |
| `wrong-metric` | Measured progress with an easy metric that doesn't reflect the real problem, and kept using it |
| `scope-minimization` | Made the smallest change that gets through, leading to repeated rounds of rework |
