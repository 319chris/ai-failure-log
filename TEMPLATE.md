# NNN: One-line summary of what the AI did

> Optional: related cases, e.g. "Happened in the same PR as 002–006."

## What happened
- What I asked the AI to do, and the constraints I gave.
- What the AI actually did. Be specific: names, files, commands, numbers.
- How it was discovered (review, CI, production, by me later).

## Why
- **AI side** `error-tag`: the behavior pattern behind it.
- **My side**: what I left out of the instructions or didn't check.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Section name
- The rule, stated as what to do.
- Reason: why the rule exists. The AI applies a rule better when it
  knows the reason.
```

#### settings.json
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

```json
{
  "permissions": {
    "deny": ["Bash(example-command:*)"]
  }
}
```

Or, if it doesn't apply: "Not needed for this case: <why it can't be matched by a command pattern>."

### For me
- What I'll put in the task instructions next time.
- What I'll check while the AI is working or before accepting the result.
