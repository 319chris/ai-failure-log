# 001: Deleted existing shared styles during a redesign, then rewrote them by hand in 30+ files

> Happened in the same PR as 002–006.

## What happened
- I asked the AI to redesign the company website to the new design, with two constraints: match the new design, and don't touch the tracking code.
- It treated the existing shared styles (e.g. `.title`, `.subtitle`, `.cta-button`) as part of the old design, deleted them, and rewrote them by hand as long strings of Tailwind classes in 30+ files.
- A teammate later pointed out in review that many of those styles could have been reused. This was the root of several rounds of rework that followed.

## Why
- **AI side** `literal-execution`: it optimized only for the goals I listed (look, tracking code) and didn't treat maintainability as a default requirement.
- **My side**: I didn't put maintainability in the task goals, and I didn't glance at what it was deleting during the redesign.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Shared code
- Before deleting or replacing existing shared code (CSS classes,
  components, utility functions, config), explain why and wait for
  my confirmation. This applies even if it looks like it belongs to
  an old design.
- Reason: shared code is usually reusable with small changes.
  Deleting it and rewriting inline makes the codebase harder to
  maintain.
```

#### settings.json
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: deleting shared code is a judgment call and can't be matched by a command pattern.

### For me
- When assigning a refactor or redesign, state explicitly: "Keep it maintainable; prefer reusing existing code."
- Glance at the diff during the redesign and watch for large deletions of existing shared code.
