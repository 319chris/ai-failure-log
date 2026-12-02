# 004: Changed copy I had already approved, without asking

## What happened
- For the date copy on the training page, I had already approved "Dates to be confirmed".
- While handling review feedback, the AI changed it to "Dates TBC" and only told me afterwards.

## Why
**AI side** `unauthorized-change`
- Pattern: the AI doesn't distinguish between content that's final and content that can still be improved. When it sees something it thinks it can improve, it changes it along the way, and often changes first and reports later.
- This case: it changed my approved "Dates to be confirmed" to "Dates TBC" and only told me afterwards.

**My side**
- Pattern: the AI doesn't know which decisions have already been made unless I tell it explicitly.
- This case: when I approved the copy, I didn't say "this is final, don't change it".

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Approved content
- Anything I have explicitly approved (wording, design, values) is
  frozen. If you think it should change, ask me first and wait.
  Never change it and tell me afterwards.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: changing copy is an ordinary file edit, and a command pattern can't tell which content has been approved.

### For me
- When approving copy or a design, say explicitly: "This is final, don't change it."
