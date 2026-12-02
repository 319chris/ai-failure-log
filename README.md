# AI Coding Postmortems

Real cases where AI coding assistants got things wrong: what happened, why, and how to prevent it next time.

## How to read this repo

- **Want to see what went wrong in a specific case** → `cases/`. Each case stands alone: the problem plus the fix.
- **Want rules you can use right away** → `tools/`. Rules and permission configs grouped by tool, each rule tagged with its source case.
- **Want tool-agnostic review steps** → `checklists/`.
- **Want to add a case** → copy `TEMPLATE.md`.

## Case index

| # | Title | Tool | Error tags | Date |
|---|-------|------|------------|------|
| [001](cases/2026/001-css-reuse-review.md) | CSS reuse review | Claude Code | TODO | 2026-12 |

## Error tags

| Tag | Meaning |
|-----|---------|
| `unverified-claim` | Claimed something was done or correct without verifying it |
| `scope-creep` | Made changes nobody asked for |
| `review-misread` | Misread review feedback or applied it too broadly |
| `premature-action` | Pushed, merged, or ran an irreversible action without confirmation |
| `duplication` | Reinvented something instead of reusing existing code |
