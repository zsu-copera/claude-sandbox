# Review request: should the JSP conversion pipeline move to its own repository?

You are an independent reviewer. A proposal follows. It was written by another agent; treat
it as a claim to test, not as settled. Disagreement is useful. "Don't do this" is an
acceptable answer if the evidence supports it.

You have **read-only** tools. Everything you need is in this folder (`evidence/`). You may
also read the live `Documentation` repository working tree at `C:\work\pera\Documentation`.
That working tree is checked out on an **unrelated ticket branch**, so do not treat what you
see there as `main`; branch facts are captured in `evidence/01-branches.md` and
`evidence/02-main-contents.md`.

## Background

- The organization (Colorado PERA) has a public-pension member website built in Java/JSP,
  being migrated page by page to Angular. Two portals matter here: **agency** (employers) and
  **member** (pension members).
- A documented **JSP to Angular conversion pipeline** exists for agency: a migration guide,
  common pitfalls, folders per JSP type (form, display, selector), templates, unit-testing
  and error-handling guides, per-ticket implementation logs, and a registry of completed
  conversions. It lives in the `Documentation` repository at
  `External-Team/agency/jsp-conversion-pipeline/`. An external contractor team and in-house
  developers both follow it, using GitHub Copilot CLI and Claude Code.
- A Claude Code **skill** routes agents into those docs (`evidence/03-agency-skill-SKILL.md`).
  It lives in the application repo `prj` under a git-ignored folder, so it exists on one
  developer's machine only.
- The team now wants a **member** pipeline modeled on the agency one
  (`evidence/07-member-campaign-README.md`), and is evaluating whether conversions should run
  inside an isolated container sandbox for autonomous agents. That sandbox currently clones
  exactly two repositories, `prj` and `Documentation` (`evidence/06-...`).
- The organization is moving all repositories to GitHub over time. The user can create
  repositories under their own account and transfer them into the company GitHub org.

## The proposal under review

> Move the conversion pipeline out of `Documentation` into its own repository.
>
> **Why:** pipeline changes get stranded on whatever ticket branch `Documentation` is on (six
> branches carry pipeline commits that never reached `main`; the registry exists only on an
> unpushed branch). A separate repository would version the skills (today git-ignored), and
> could hold a shared core plus agency and member parts instead of member copying agency.
>
> **Costs named:** accessibility standards stay in `Documentation`, so references cross
> repositories; the sandbox would need a third repository (the same "repository list"
> scaffold change another campaign needs); references must be updated in the workspace
> `CLAUDE.md`, the skill and the sandbox files; leave a pointer README at the old path for the
> external team; move per-ticket implementation logs with their history.
>
> **Order:**
> 1. Consolidate the six branches' pipeline commits onto one line, registry included. Some
>    branches belong to other owners.
> 2. Decide where the accessibility material lives.
> 3. Split with history (`git filter-repo` on the consolidated branch) and publish to the org.
> 4. Restructure into a shared core plus agency, member and skills folders; update references.
> 5. Start the member pipeline in the new repository.

## What to return

Write your review to standard output, in Markdown, **at most about 900 words**. Use these
sections:

1. **Verdict** — split, don't split, or split later; one paragraph with the deciding reason.
2. **Checks against the evidence** — any claim in the proposal that the evidence contradicts,
   overstates or understates. Cite the evidence file and line or the repository path.
3. **Risks or costs the proposal missed.**
4. **A better order or alternative**, if you have one. Say what it changes and why.
5. **What to verify before deciding** — questions the evidence cannot answer.

Label every point as **checked** (you read the evidence for it, with a citation) or
**inferred** (your judgement). Do not pad: if a section has nothing worth saying, say "none".
Do not propose edits to files; this is a review only.
