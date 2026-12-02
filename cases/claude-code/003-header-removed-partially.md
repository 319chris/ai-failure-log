# 003: The teammate wanted the whole header bar removed; the AI removed only the line they gave as an example

## What happened
- A teammate asked in review to remove "Based in [location]" from the header bar.
- The AI removed only that line and kept the phone number and other information in the header bar.
- The teammate raised it again in the second review and asked for the whole header bar to be removed.

## Why
**AI side** `literal-execution`
- Pattern: the AI treats a specific example someone gives as the entire scope. It fixes exactly what the words say and doesn't infer the intent behind them.
- This case: the teammate used "Based in [location]" as an example and wanted the whole header bar gone; the AI removed only that one line.

**My side**
- Pattern: when I hand vague feedback to the AI without clarifying it first, the AI carries out the narrowest reading, and I didn't check the actual result after the change.
- This case: I didn't confirm the scope with the teammate, and I didn't open the page to see the result after the change.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Understanding requests
- Before acting on any request (from me, a reviewer, a client,
  an issue), do one round of clarification first:
  1. Restate the goal behind it in one sentence.
  2. Say what you plan to do, and what you will leave untouched.
  3. Ask anything that is unclear, including whether a specific
     item is just an example of a wider concern.
  Then wait for my reply before starting.
- Skip this only when I explicitly say to go ahead without confirming.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: judging the scope of feedback is a judgment call and can't be matched by a command pattern.

### For me
- When the scope of feedback is unclear, ask the reviewer first, then hand it to the AI.
- After the change, open the page and look at the actual result, not just the AI's description.
