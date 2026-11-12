# Campaigns

A campaign is a body of work that might run through this sandbox. Each folder here tracks
**one question: should this work run through the sandbox, and what has to change for it
to?** The work itself lives elsewhere.

| Campaign | Question | Status |
|---|---|---|
| [`peravibes/`](peravibes/README.md) | Run the peravibes Angular generator, especially whole-app ExtJS conversions, inside the sandbox | Assessed 2026-11-11; nothing built |
| [`member-jsp-pipeline/`](member-jsp-pipeline/README.md) | Build a member-portal JSP to Angular pipeline modeled on the agency one, and decide whether its conversions run through the sandbox | Started 2026-11-12 |

## What belongs here, and what does not

- **Here:** the campaign's plan, task list, decisions and findings about using the sandbox.
- **In the campaign's home repo:** the deliverables. Pipeline playbooks go in `Documentation`,
  plugin changes in `peravibes`, application code in `prj`.
- **In `BACKLOG.md`, `SECURITY-REVIEW.md` or `design/`:** scaffold changes. When several
  campaigns need the same scaffold change, it is tracked there once and each campaign
  links to it.
- **Never:** credentials, run evidence or transcripts. Evidence stays in the private
  operator state described in `OPERATOR.md`.

Each campaign starts with a `README.md` (goal, where it stands, dated decisions) and a
`tasks.md` (the work list). Add files only when those two stop being enough.

This folder ships with the scaffold, because consumers clone `main`. Keep its contents fit
for everyone who has access to this repository.
