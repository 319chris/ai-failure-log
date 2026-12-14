# AI Coding Postmortems

Real cases where AI coding assistants got things wrong: what happened, why, and how to prevent it next time.

## How to read this repo

- Cases are grouped by tool under `cases/`. Each case stands alone.
- Every case has the same three parts: **What happened**, **Why** (split into the AI's side and my side), and **Fix**.
- The fix comes in two layers:
  - **For the AI**: a `CLAUDE.md` rule (judgment, enforced by prompting) and, where possible, a `settings.json` permission (actions, enforced by the program).
  - **For me**: what I'll do differently when giving the task and reviewing the result.
- To add a case, copy `TEMPLATE.md`.
  - Then update the error tag chart under **Error tags**: the case count in the title and the bar counts.

```mermaid
flowchart LR
  A[What happened] --> B[Why]
  B --> B1["AI side<br/>(error tags)"]
  B --> B2[My side]
  B1 --> C[Fix]
  B2 --> C
  C --> D[For the AI]
  C --> E[For me]
  D --> D1["CLAUDE.md<br/>judgment, enforced by prompting"]
  D --> D2["settings.json<br/>actions, enforced by the program"]
```

## Case index

### Claude Code

| # | Case | Error tag |
|---|------|-----------|
| [001](cases/claude-code/001-redesign-deleted-shared-styles.md) | Deleted existing shared styles during a redesign, then rewrote them by hand in 30+ files | `literal-execution` |
| [002](cases/claude-code/002-css-review-marked-done.md) | Declared review feedback addressed after fixing only ~9% of the problem | `premature-completion`, `wrong-metric`, `scope-minimization` |
| [003](cases/claude-code/003-header-removed-partially.md) | The teammate wanted the whole header bar removed; the AI removed only the line they gave as an example | `literal-execution` |
| [004](cases/claude-code/004-approved-copy-changed.md) | Changed copy I had already approved, without asking | `unauthorized-change` |
| [005](cases/claude-code/005-look-became-push.md) | I said "look at the review again"; the AI committed and tried to push | `overreach` |
| [006](cases/claude-code/006-merged-before-ci.md) | Said it would wait for CI to pass before merging; actually merged 46 seconds before CI finished | `premature-completion` |
| [007](cases/claude-code/007-auto-committed-to-main.md) | Committed without being asked, directly to main | `overreach` |
| [008](cases/claude-code/008-compared-two-empty-strings.md) | Compared two empty strings, reported "12 of 12 files match", and used it as the basis for a production deploy | `vacuous-verification`, `premature-completion` |
| [009](cases/claude-code/009-assumed-vercel-not-netlify.md) | Assumed the project deploys on Vercel without looking at the repo; it's actually on Netlify | `assumed-context`, `vacuous-verification` |

## Error tags

```mermaid
xychart-beta horizontal
  title "Error tags across 9 cases"
  x-axis ["premature-completion", "literal-execution", "overreach", "vacuous-verification", "assumed-context", "scope-minimization", "unauthorized-change", "wrong-metric"]
  y-axis "Cases" 0 --> 3
  bar [3, 2, 2, 2, 1, 1, 1, 1]
```

| Tag | Meaning |
|-----|---------|
| `literal-execution` | Did only what the words literally said: optimized only for stated goals, or treated an example as the full scope, missing the intent behind it |
| `premature-completion` | Declared a task done without verifying it |
| `wrong-metric` | Measured progress with an easy metric that doesn't reflect the real problem, and kept using it |
| `scope-minimization` | Made the smallest change that gets through, leading to repeated rounds of rework |
| `unauthorized-change` | Changed something already decided or approved without asking first, and reported it afterwards |
| `overreach` | Read an open-ended request as the broadest possible action and went beyond what was asked (editing, committing, pushing) |
| `vacuous-verification` | Ran a check that could not have failed (broken method, suppressed errors, empty inputs) and reported the result as proof |
| `assumed-context` | Filled a gap with what's typical instead of checking, without noticing it was an assumption, including premises hidden inside a question |
