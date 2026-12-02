# NNN: One-line summary of what the AI did

## What happened
- What I asked the AI to do, and the constraints I gave.
- What the AI actually did. Be specific: names, files, commands, numbers.
- How it was discovered (review, CI, production, by me later).

## Why
**AI side** `error-tag`
- Pattern: the general tendency behind this, stated so it applies beyond this case.
- This case: how that tendency showed up here.

Repeat the **AI side** block for each error tag when more than one applies.

**My side**
- Pattern: the general habit on my end that let it happen.
- This case: what I left out of the instructions or didn't check here.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Section name
- What to do, stated positively. When it requires stopping to ask,
  say what to explain and wait for. End with a short reason, since
  the AI applies a rule better when it knows why.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Use one of these three forms:

**A. This case adds a rule.**

Add this at the top level of your existing config, alongside the other fields:

```json
"permissions": {
  "deny": [
    "Bash(example-command:*)"
  ]
}
```

After the change, type `/permissions` in Claude Code and confirm the rule appears in the deny list.

**B. The rule is already in another case.** "Block <action>: see the config in [NNN](NNN-slug.md) (`Bash(example-command:*)`)."

**C. It doesn't apply.** "Not needed for this case: <why it can't be matched by a command pattern>."

### For me
- What I'll put in the task instructions next time.
- What I'll check while the AI is working or before accepting the result.
