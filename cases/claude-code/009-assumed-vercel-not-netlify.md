# 009: Assumed the project deploys on Vercel without looking at the repo; it's actually on Netlify

## What happened
- Before merging a PR into `main`, the AI listed what it hadn't verified yet: "After merging to main, I haven't checked whether Vercel will auto-deploy, or whether Supabase will automatically run migrations or deploy functions because of the merge."
- Our frontend is hosted on Netlify; we have never used Vercel. I asked: "Isn't our project deployed on Netlify? Where does Vercel come from?"
- Only then did it look at the repo for the first time, and admitted there was no Vercel config anywhere in it; it should be Netlify.
- It then looked at the GitHub Actions workflows (`ci.yml`, `release.yml`, `backmerge.yml`) and concluded: "none of them deploy Supabase, and none of them deploy Netlify".
- But Netlify usually auto-deploys through its own connection to the GitHub repo, watching a branch, and Supabase can also have a GitHub integration turned on in its dashboard. Neither shows up in workflow files, so "no deploy step in the workflows" does not mean "the merge won't trigger a deploy".

## Why
**AI side** `assumed-context`
- Pattern: when the AI doesn't know something, it fills the gap with what's typical, and does it so naturally that it doesn't realize it's an assumption. The most dangerous kind is a premise hidden inside a question: it can mark a question as "unverified" without noticing that the question's own premise was never verified either.
- This case: "Next.js + Supabase" is closely tied to "Vercel" in typical projects, so without looking at the repo it took Vercel to be our deploy platform.

**AI side** `vacuous-verification`
- Pattern: searching in a place where the answer can't be will of course find nothing. "Didn't find it" doesn't mean "it doesn't exist".
- This case: it used the workflow files to judge whether Netlify and Supabase would auto-deploy, when auto-deploy for both is usually configured in their own dashboards, not in the repo.

**My side**
- Pattern: the project's basic facts (where it deploys, how it deploys, which environments are separate) aren't written anywhere the AI can read, so it has to infer them every time.
- This case: the project had no project-level CLAUDE.md, so the AI could only guess from the repo structure and "common practice". This time I happened to notice that the word Vercel was wrong.

## Fix

### For the AI

#### CLAUDE.md (recommended global: `~/.claude/CLAUDE.md`)
> Governs judgment: behavior that can't be matched by a command pattern. Enforced by prompting only; the AI follows it most of the time, but there's no guarantee.

```markdown
## Sources
- Every factual claim about this project (platforms, config,
  versions, what runs where) must come from something you
  actually looked at. Be ready to say where.
- If you haven't looked, label it as an assumption, including
  premises hidden inside a question.
- When checking whether something will happen, name the places
  it could be configured that you can't see from the repo
  (hosting dashboards, third-party integrations).
```

#### CLAUDE.md (project-specific: `CLAUDE.md` in the project root)
> The project's own facts go here, so the AI doesn't have to guess. Fill these in from the project's actual configuration.

```markdown
## Project facts
- Frontend: hosted on Netlify, auto-deploys from <branch>.
- Supabase: dev and production are separate projects.
  Migrations and function deploys are <manual / automatic via ...>.
- CI: GitHub Actions (ci.yml, release.yml, backmerge.yml) run
  checks, releases and back-merges only; none of them deploy.
```

#### settings.json (recommended global: `~/.claude/settings.json`)
> Governs actions: things that can be written as a concrete command pattern and must never happen. Enforced by the program; the AI can't get around it.

Not needed for this case: filling in facts with what's typical is a judgment problem and can't be matched by a command pattern.

### For me
- Check the Netlify dashboard for the production branch and auto-deploy settings, check the Supabase dashboard for whether the GitHub integration is on, and write the results into the project-level CLAUDE.md.
- When the AI mentions a tool, platform or file name we've never used, immediately ask "where did you see that?" It is almost always filling in, not looking.
- For any "didn't find it, so it doesn't exist" conclusion, first ask "was that the right place to look?"
