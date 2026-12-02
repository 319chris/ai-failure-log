# 002: Declared review feedback addressed after fixing only ~9% of the problem

## What happened
- A teammate said in review: "there are a lot of reusable styling components".
- The AI extracted only about 7 duplicated styles, declared the feedback addressed, and drafted an "All addressed" reply for me.
- I asked it to "take another look at CSS reuse". It kept the same measure (counting duplicates), found 5 more, and concluded it was "basically fine now".
- Only after the teammate raised it a second time did it switch to measuring by share: 91% of styles were still written inline in the pages. It then created 82 shared styles, and the PR was approved.

## Why
**AI side** `premature-completion`
- Pattern: "done" is the fastest way to end a task, so the AI tends to declare completion without verifying, and says it with confidence.
- This case: it said "All addressed" without checking the reviewer's original words and without any data.

**AI side** `wrong-metric`
- Pattern: the AI picks a metric that's easy to measure and keeps using it, without checking whether it reflects the real problem. Measuring with the same ruler again only gives the same answer.
- This case: two rounds in a row it measured by duplicate count and concluded it was "almost there"; switching to share revealed that 91% wasn't reused.

**AI side** `scope-minimization`
- Pattern: the AI leans toward the smallest change that gets through. Each round looks cheap, but several back-and-forth rounds cost more in total than doing it right once.
- This case: each time it consolidated only a few of the safest duplicates, and it took three rounds.

**My side**
- Pattern: details get lost when information passes through me, and I took the AI's "done" as a fact instead of a claim to verify.
- This case: I paraphrased the teammate's feedback instead of pasting the original. When it said the feedback was addressed, I didn't ask for numbers or look at the diff myself.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Code-quality review feedback
- Before editing, audit the whole codebase for the issue and report
  the current state with numbers. Wait for me to confirm the scope,
  then fix it in one pass.

## Definition of done
- Whenever you say or imply that something is done, fixed or
  resolved, in any wording, back it with verifiable evidence
  (a test result, a count, a diff) checked against the original
  request. If the request came from someone else, quote it.
- Say what you measured and why it reflects the real goal,
  not just what was easy to check.
- If you haven't verified something, say so plainly.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: declaring completion and picking the wrong metric are judgment calls and can't be matched by a command pattern.

### For me
- Paste the review comment to the AI verbatim; don't paraphrase.
- When the AI says something is addressed, first ask for a number that proves it, then read the diff myself, and only then reply to the reviewer.
