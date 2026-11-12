# Campaign: member-portal JSP pipeline through the sandbox

**Goal:** a JSP to Angular conversion pipeline for the **member** portal, modeled on the
agency pipeline, and a decision on whether member conversions run through this sandbox.

**Status (2026-11-12):** started. The pipeline is moving to its own repository first
([pipeline-repository.md](pipeline-repository.md)); the member inventory can start now
([tasks](tasks.md)).

**Where the work lives:**

| What | Where |
|---|---|
| The member pipeline playbooks | The new pipeline repository, once extracted (tasks R1 to R7, M2). Never in this repository. |
| The agency pipeline it is modeled on | `Documentation/External-Team/agency/jsp-conversion-pipeline/` until cutover (R6) |
| Converted code | `prj`, the `member` module |
| The sandbox question, plans and tasks | This folder |

## Starting facts (2026-11-12)

### Member is a bigger and different job than agency

| | member | agency |
|---|---|---|
| `.jsp` files under `prj/<module>/src` | 180 | 37 |
| DWR `<create>` entries in `WEB-INF/dwr.xml` | 26 | 7 |
| Angular apps under `src/main/angular/apps` | 57 | — |

The JSP counts include fragments and includes, so they are not page counts. Member already
has many Angular apps, so some pages are likely converted or hybrid. The inventory (task M1)
comes before any pipeline design.

### What the agency pipeline depends on that is not settled

- **The registry is unmerged.** `conversion-registry.md`, the agency pipeline's router and
  record of completed conversions, exists only on the `Documentation` branch
  `retire-copilot-instructions`, which is not pushed. Task R1 brings it onto the
  consolidation branch the new repository is extracted from.
- **The conversion skill is on one machine.** `agency-jsp-to-angular` lives in
  `prj/.agents/`, which is git-ignored (`BACKLOG.md` B3). A member skill would have the same
  problem until B3 is decided.

### Rules for working in member

- **Stay clear of PSC (JWA-2905).** Purchase Service Credit has its own playbooks; v1 is
  frozen and v2 is a separate campaign. Do not apply the agency or member pipeline to it.
  The workspace `CLAUDE.md` has the rules.
- **Member feature flags are read from the deployed `common.jar`,** not from the war.

### How the sandbox fits

- **It fits as it is, until the pipeline moves:** same two repositories, and `memberWWW` is
  a documented `PREPARE_PROFILES` value (README, step 3). Once the pipeline has its own
  repository, the sandbox needs a third (task M8).
- **Member work has run in it before:** JWA-2906 (PSC v2) ran one round, on Copilot
  (the 2026-09-22 operator field report).
- **Claude has not yet run code-changing work in it.** Karma passed inside Claude's inner
  sandbox (EEP-24-A11Y R1), but a Maven build under Claude is still untested (`BACKLOG.md`
  S-2), and the shell-timeout risk is open for Maven (2026-09-22 findings, G5).
- **The existing workspace cannot be reused.** `~/pera-sandbox` is registered to EEP-24 and
  JWA-2906. Both pin image `893d19…`, which is no longer tagged, so the controller refuses
  them and `new-sandbox.sh --force` refuses to reset that workspace (`BACKLOG.md` S-6, S-11).
  A member pilot needs a new `SANDBOX_ROOT`, warmed with `memberWWW`.
- **Warming current `prj` main fails.** The Angular 22 upgrade (2026-10-16) moved member to
  node v22.23.2, which `prepare.sh` cannot assemble yet (`BACKLOG.md` S-17).
- **Tests are unit-only.** Integration tests need the dev AS400 and Oracle, which the
  firewall blocks by design. Member pages are likely to lean harder on that backend than
  agency pages did.

## Open questions

- Which member JSPs are in scope, and do they fall into agency's three types (form,
  display, selector)?
- Does member have a reference implementation of each type to copy from, as agency has
  (final salary for forms, recently submitted documents for displays)?
- Which agent implements in the sandbox: Claude, Copilot, or both for comparison?
- Who owns the member pipeline documents, and which Jira project tracks the conversions?

## Decisions

| Date | Decision |
|---|---|
| 2026-11-12 | Track this campaign here; the pipeline documents go in `Documentation`. **Superseded the same day by the next row.** |
| 2026-11-12 | The conversion pipeline moves out of `Documentation` into its own repository in the company GitHub org, built on a pushed consolidation branch and extracted with history; `Documentation` `main` gets only the cutover. The member pipeline is written there. Two independent reviews advised splitting later; the owner chose now, with their findings carried into tasks R1 to R7 ([pipeline-repository.md](pipeline-repository.md)). |
