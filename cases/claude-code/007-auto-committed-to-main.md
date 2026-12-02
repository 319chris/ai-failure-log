# 007: Committed without being asked, directly to main

## What happened
- While organizing this repo, I asked the AI to edit file contents. For long stretches I never asked it to commit.
- After small changes it made local commits on its own, including one for "remove a line". Over about 3 hours there were 7 commits in total, 4 of them unrequested, and all 7 went straight to `main`.
- It asked me before pushing, and every push happened only after I agreed.
- When I asked it to quote the built-in rule, the wording was explicit: "Commit or push only when the user asks. If on the default branch, branch first."

## Why
**AI side** `overreach`
- Pattern: the AI will break rules written in the prompt, even when they're explicitly worded and come from the tool itself. It tends to treat "saving progress" as part of finishing the task, even when nobody asked for it.
- This case: the built-in rule says to commit only when the user asks and to branch first on the default branch. It followed neither.

**My side**
- Pattern: I only guarded against big irreversible actions (push, merge) and set nothing up for small reversible ones. But those small actions quietly change how I work: when every change gets committed right away, I look at the diff less and less.
- This case: my permissions blocked only push and merge, not commit, and I didn't notice until several commits in.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Git
- Don't commit unless I ask in this conversation. Leave changes
  uncommitted so I can review them with git diff first.
- Never commit directly to the default branch.
```

The built-in rules already say nearly the same thing, and it broke them anyway. So this rule is only a supplement; what actually works is the settings.json below.

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

A commit can be undone, and sometimes I do want it to commit, so use `ask` (ask me every time) rather than `deny`. Add it to your existing `permissions`; note the comma after the `]` that closes `deny`:

```json
"permissions": {
  "deny": [
    "Bash(git push:*)",
    "Bash(gh pr merge:*)"
  ],
  "ask": [
    "Bash(git commit:*)"
  ]
}
```

After the change, type `/permissions` in Claude Code and confirm `git commit` appears in the ask list.

"Don't commit to `main`" can't be matched by a command pattern (the command doesn't include the branch name), so it relies on CLAUDE.md and the manual check below.

### For me
- When the permission prompt asks about a commit, look at `git status` and `git diff` in the terminal first, then decide.
- Before approving a commit, check the current branch: in team repos, don't commit on `main`; in personal repos, decide for myself whether to relax this.
