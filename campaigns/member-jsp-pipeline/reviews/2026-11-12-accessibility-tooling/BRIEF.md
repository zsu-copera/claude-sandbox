# Review request: two plans for accessibility test tooling in a JSP to Angular conversion pipeline

You are an independent reviewer. Two plans follow. Another agent wrote them; treat them as
claims to test, not as settled. Disagreement is useful, including "don't do this", if the
evidence supports it.

You have **read-only** tools. The tools under review are in `evidence/`. You may also read the
application repository at `C:\work\pera\prj`. That checkout is on an **unrelated branch**
(`uat-imember`), not `main`; facts about `main` are stated below.

## Background

- Colorado PERA's public-pension website is a Java/JSP application being converted page by page to
  Angular. Two portals matter: **agency** (employers) and **member** (pension members).
- A documented **conversion pipeline** guides that work (phases in `evidence/03-pipeline-phases.md`).
  It is being moved into its own repository. It now carries its own copy of the organization's
  accessibility standards and a short "quick rules" digest that agents read before any template
  work.
- **How accessibility is decided today (the owner's words):** the standards are what the team
  builds to, but *the final check goes through design and an accessibility expert*. Pages are
  pushed to a UAT or dev environment and those reviewers go through the work there themselves.
  The tools below are not meant to replace that review.
- Much of the work is done by AI coding agents (Claude Code, GitHub Copilot CLI), sometimes inside
  an isolated **sandbox container**. It has no network beyond the model provider, no backend
  databases, and unit tests only. Every agent shell command runs inside a bubblewrap sandbox with
  no unsandboxed fallback (`evidence/04-sandbox-managed-settings.json`). Its Chromium setup is in
  `evidence/05-sandbox-dockerfile-G2-excerpt.txt`.
- Both tools came out of one ticket (EEP-24, a password-requirement announcement in two agency
  dialogs) and live only on that ticket's documentation branch, not on `main`.

### The two tools

1. **ARIA harness** (`evidence/aria-harness/`): a self-contained HTML page of isolated fixtures
   for settling "does this ARIA pattern actually work" by manual screen-reader testing, plus
   `probe-ax.mjs`, which records what headless Chromium computes for each fixture.
2. **Real-component probe** (`evidence/real-component-probe/`): a minimal Angular workspace that
   compiles a **real** feature module from `prj` with a stand-in page shell, and `probe-dialogs.mjs`,
   which serves it with a mock backend and drives headless Chromium over CDP. It records the
   accessibility tree, focus, live-region writes and screenshots. It ran inside the sandbox
   (`logs/`). A separate report builder is listed in `OTHER-FILES-not-included.txt`.

### Facts the evidence may not show

- The probe was built and run against `prj` commit `a1eb1a075`, where agency and member used
  **Angular 21**. On `prj` `main` today both are on **Angular 22** (`^22.2.2`).
- **Agency** has a root Angular app (`agency-root`) that lazy-loads features; the probe's shell
  mirrors its secure layout. **Member** has 56 separate Angular apps on `main`, each mounted inside
  its own JSP page (for example `member/src/main/angular/apps/dashboard/src/Dashboard.jsp` beside
  `main.ts`); there is no member root app.
- The ARIA harness README says the sandbox's command sandbox must be **disabled** for its probe.
  That note predates the sandbox change in evidence file 05; the real-component probe ran in the
  sandbox later.

## The plans under review

> **Plan 1 — ARIA harness (light lift).** Copy its four files into the pipeline's `accessibility/`
> folder, noting the source branch and commit; fix README paths; mark the fixtures its own notes call
> out of date (F5, F7). Copy rather than merge, because merging would drag in the whole ticket
> branch; history stays on that branch. Its role: a tool to reach for when an ARIA question comes
> up, not a step every conversion goes through.
>
> **Plan 2 — Real-component probe (medium lift).** About half of the 769-line probe is general
> machinery (mock server, Chrome driver, keyboard input, live-region recorder, accessibility-tree
> dumps, duplicate-id / focus / contrast checks); the other half is scenarios for the one dialog
> audited. Split it into a reusable driver plus one scenario file per screen, and a page shell per
> portal (agency's exists; member would need one). Make it an **optional pipeline step before
> deployment to UAT/dev**, so the person or agent building the page catches avoidable problems
> before the expert's review. Leave the report builder behind as an example. Unknowns: the Angular
> 22 upgrade, and whether the "disable the command sandbox" note still applies.

## What to return

Write to standard output, in Markdown, **at most about 1,000 words**, with these sections:

1. **Verdict per plan.** Do it as proposed, change it, defer it, or drop it, with the deciding
   reason.
2. **Checks against the evidence.** Claims in either plan that the evidence contradicts,
   overstates or understates, such as the lift sizes, the generic/specific split, or the shell
   approach. Cite the file and line.
3. **Risks or costs missed,** especially in how the tools relate to the expert review, to member's
   JSP-hosted apps, and to the sandbox.
4. **Better alternatives,** if you have them.
5. **What to verify before building.**

Label every point **checked** (with a citation) or **inferred**. If a section has nothing worth
saying, write "none". Do not propose file edits; this is a review only.
