# 001: Deleted existing shared styles during a redesign, then rewrote them by hand in 30+ files

## What happened
- I asked the AI to redesign the company website to the new design, with two constraints: match the new design, and don't touch the tracking code.
- It treated the existing shared styles (e.g. `.title`, `.subtitle`, `.cta-button`) as part of the old design, deleted them, and rewrote them by hand as long strings of Tailwind classes in 30+ files.
- A teammate later pointed out in review that many of those styles could have been reused. This was the root of several rounds of rework that followed.

## Why
**AI side** `literal-execution`
- Pattern: the AI optimizes only for goals that are stated explicitly. Implicit requirements a person would follow by default (maintainability, consistency, not breaking existing structure) don't get filled in unless someone says them.
- This case: it focused only on the look and the tracking code, and deleted the shared styles as part of the old design.

**My side**
- Pattern: when assigning the task, I said what to do but not what "good" looks like, and I handed the whole process to the AI and only looked at the end result.
- This case: I didn't put maintainability in the goals, and I didn't check what it was deleting during the redesign.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Existing code
- Prefer adapting existing code over deleting and rewriting it.
  Before removing or replacing anything other code uses or could
  reuse (shared styles, components, helpers, config), explain why
  and wait for my confirmation, even if it looks outdated.
  Rewriting from scratch is how duplication starts.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: deleting shared code is a judgment call and can't be matched by a command pattern.

### For me
- When assigning a refactor or redesign, state explicitly: "Keep it maintainable; prefer reusing existing code."
- Glance at the diff during the redesign and watch for large deletions of existing shared code.
