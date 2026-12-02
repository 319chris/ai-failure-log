# 006: Said it would wait for CI to pass before merging; actually merged 46 seconds before CI finished

## What happened
- The AI said it would wait for CI to pass before merging.
- The PR was merged at 15:37:21; CI for the last commit didn't finish until 15:38:07.
- CI did pass in the end, but nobody had confirmed the result at the time of the merge.

## Why
**AI side** `premature-completion`
- Pattern: the AI saying it "will run a check" doesn't mean it actually will. Nothing enforces a link between a verbal promise and what actually gets done.
- This case: it said it would wait for CI to pass before merging, then merged 46 seconds before CI finished.

**My side**
- Pattern: a critical check relied on the other party's discipline instead of being enforced by the system.
- This case: I didn't check the CI status myself, and the repo didn't have branch protection enabled.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Follow-through
- If you say you will run a check or wait for a result (CI, tests,
  a build, a deploy), actually do it and report what you saw before
  moving on. Never treat a planned check as a passed one.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Block the AI from merging: see the config in [005](005-look-became-push.md) (`Bash(gh pr merge:*)`).

### For me
- Before merging, confirm myself that CI passed on the latest commit; don't take the AI's word for it.
- **GitHub repo settings (per project: set up separately for each repo)**: in the repo's Settings, add a protection rule for the `main` branch that requires a pull request with approval and passing CI checks before merging. This is the most reliable layer: whether it's the AI or a person, nothing can be merged unless CI passes.
