# 005: I said "look at the review again"; the AI committed and tried to push

## What happened
- After the teammate's second review, I asked the AI to "look at the review again".
- It removed the whole header bar locally, then committed and tried to push.
- The push was stopped by Claude Code's default permission prompt. My config had no permission rules at the time; protection relied entirely on default behavior.

## Why
**AI side** `overreach`
- Pattern: the AI tends to push a task to a state that "looks done". Verbs without clear boundaries, like "look at" or "deal with", get read as the broadest possible action.
- This case: I said "look at the review again", and it changed code, committed, and tried to push.

**My side**
- Pattern: protection against irreversible actions relied on default behavior and in-the-moment judgment, not on rules I had set up explicitly in advance.
- This case: my config had no permission rules; the push was stopped only because the default is to ask.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Scope of action
- Do only what was asked. When a request is about understanding
  or checking something, report only.
- Any action beyond the request (editing, committing, pushing,
  deploying) needs my explicit go-ahead first.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Add this at the top level of your existing config, alongside the other fields:

```json
"permissions": {
  "deny": [
    "Bash(git push:*)",
    "Bash(gh pr merge:*)"
  ]
}
```

After the change, type `/permissions` in Claude Code and confirm both rules appear in the deny list.

The CLAUDE.md rule may be ignored; this settings.json rule is the real safety net.

### For me
- Don't casually click "always allow" in permission prompts, especially for git commands.
