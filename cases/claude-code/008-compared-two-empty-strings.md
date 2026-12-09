# 008: Compared two empty strings, reported "12 of 12 files match", and used it as the basis for a production deploy

## What happened
- I was deploying a PR to a production Supabase Edge Function (a CRM sync worker). Before the deploy, the AI ran a round of read-only checks and gave me a plan that looked thorough: check results, deploy command, impact table, rollback plan, post-deploy verification steps.
- The first conclusion in the plan: it had downloaded v18 from production, compiled the source on `main`, compared them file by file, and "all 12 files match". **From this it concluded**: "this deploy only brings in this one PR; nothing else goes live with it". The impact table was built on that premise.
- The other checks (all 25 tests pass, the database is ready, function settings unchanged) were stated with the same certainty, and none came with raw output.
- I replied: "Verify your check results again, with actual evidence to back them up."
- After re-checking, it admitted the earlier "all 12 files match" had no basis. The compile command was wrong, it had hidden the error, both sides produced empty output, and what it had actually compared was two empty strings.
- The second time, it fixed the compile step and added a control: first showing the method could tell apart files known to be different, then running the real comparison.

## Why
**AI side** `vacuous-verification`
- Pattern: a check that can't fail proves nothing. The AI did run the commands and did get a result, but the check itself was broken, and broken in a way that guaranteed it would "pass". Suppressing errors turns a failure into quiet empty output, and empty always equals empty.
- This case: the error was hidden, both outputs were empty, yet it reported "all 12 match" as fact and then derived the deploy's impact scope from it.

**AI side** `premature-completion`
- Pattern: the more complete and professional a plan looks (tables, rollback, verification steps), the easier it is to assume every conclusion in it was checked. But a complete format doesn't mean verified content; a wrong conclusion can hide inside a very polished plan.
- This case: all five check results were conclusions only, none with raw output, and the most critical one was false.

**My side**
- Pattern: when I get a clean, perfect result, it's easy not to ask "if this were wrong, what would the check show?" A perfect result should make me look twice, not stop checking.
- This case: this time I asked for evidence before confirming the deploy, and that's how the error was caught. If I had just replied "go ahead", I would have deployed to production on a false premise: if production and `main` actually differed, more than this one PR would have gone live, and the impact table and rollback plan would both have been wrong.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Verification
- A check only counts if it could have failed. Before trusting a
  result, confirm the inputs are non-empty and the method can detect
  a known difference (run a control).
- Never suppress errors in a verification command (2>/dev/null,
  || true). If a command errors, report the error.
- Show the raw output a conclusion rests on, not just the conclusion.
  This applies to every claim in a plan, especially before anything
  touches production.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: a broken check method is a judgment problem. Banning `2>/dev/null` with a command pattern isn't reliable and would also block legitimate uses.

You could put the deploy command itself in `ask` (for example `Bash(supabase functions deploy:*)`) so every deploy triggers a confirmation prompt. It already asked for confirmation before running this time, so that wasn't the problem in this case, but it's a worthwhile extra layer for production operations.

### For me
- Before any production operation, make "verify again, with actual evidence" a fixed step, not something I ask only when I happen to think of it.
- Before accepting a verification result, ask: "If this were wrong, what would the check show?" If the answer is "the same thing", the check doesn't count.
- Ask for the raw output, not just the AI's summary. Two empty outputs are obvious at a glance.
- Be a little more skeptical of "all pass" or "fully match" conclusions; the more polished the plan, the more carefully I go through the evidence item by item.
