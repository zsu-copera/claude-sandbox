I’ve read all eight evidence files. I’ll check the live guides for dependencies and agency-specific assumptions, without treating the ticket working tree as `main`.


## 1. Verdict

**Inferred — Split later.** The evidence establishes an unpublished-source and distribution problem, not that `Documentation` is the wrong repository. A separate repository would still strand changes without ownership and a reliable review/publishing workflow. First establish an authoritative pipeline and reproducible agent entry points, then inventory member work. Split only if independent ownership or release cadence justifies the additional boundary; shared-core organization and skill versioning do not require one.

## 2. Checks against the evidence

- **Checked — The branch count is overstated.** The capture lists **five**, not six, branches and five distinct pipeline commit hashes, with substantial overlap. Two branches are contained in `retire-copilot-instructions`; two are not. It establishes divergence, but neither the claimed cause nor ownership of those branches. (`evidence/01-branches.md:4–27,70–74`)

- **Checked — The pipeline is not wholly stranded.** `origin/main` already contains 31 pipeline files and maintenance history through July 8. The standalone registry is unpublished, but its September commit **moves an existing registry**, rather than establishing that completed-conversion knowledge never reached a shared source. (`evidence/02-main-contents.md`, heading and history; `evidence/01-branches.md:5`; `evidence/08-references-and-facts.md:11`)

- **Checked — Member does not currently require repository-list generalization.** Its campaign explicitly fits the existing two-repository sandbox. Generalization is proposed for other teams, and the design says it touches the most code and tests—not merely a clone-list adjustment. (`evidence/07-member-campaign-README.md:51–54`; `evidence/06-sandbox-generalizing-excerpt.md:11,28–29`)

- **Checked — Accessibility’s canonical location is already identified.** The supplied workspace excerpt names the canonical standards and warns against checkpoint copies. The backlog’s claim that workspace guidance still routes incorrectly therefore conflicts with that excerpt; the git-ignored accessibility instruction remains a separate distribution concern. Quick rules and the harness exist only in the checkpoint folder. (`evidence/04-workspace-CLAUDE-excerpt.md:46–47`; `evidence/05-sandbox-backlog-excerpt.md:3`)

- **Checked — Dependencies extend beyond accessibility and the named routers.** Frontend testing links to `ADR-2026-003`; the old Copilot instructions have 29 pipeline-path mentions, and sandbox `AGENTS.md` also names the path. The proposal’s reference inventory is incomplete. (`evidence/08-references-and-facts.md:7,10–14`)

- **Checked — The proposal supersedes an existing decision.** The member campaign explicitly places its playbooks in `Documentation` and requires inventory before design. Its JSP counts include fragments, and it excludes PSC from this pipeline. (`evidence/07-member-campaign-README.md:9–14,26–29,44–46,81`)

## 3. Risks or costs the proposal missed

- **Inferred — Governance is the central missing control.** Someone must own the default branch, review pipeline changes, and ensure conversion write-back is published. Otherwise extraction recreates today’s problem. A new repository also needs approved visibility, contractor access, org ownership, and transfer arrangements; historical logs should be reviewed for restricted material before publication.

- **Inferred — Versioning skills is not distribution.** A `skills` directory does not establish discovery or installation in either CLI. The Claude workspace router is unversioned, and the knowledge base deliberately separates tool-neutral guidance from tool-specific orchestration. Both entry paths need reproducible onboarding, not merely storage. (`evidence/04-workspace-CLAUDE-excerpt.md:1,43,69`; live `Documentation\External-Team\agency\jsp-conversion-pipeline\USERS-GUIDE.md`, “Entry Points”)

- **Inferred — Extraction can lose provenance and increase version skew.** Filtering only the pipeline directory excludes the registry’s earlier history outside that directory. Separate code, standards, playbooks, and conversion logs also need linked revisions so an audit or sandbox round can reconstruct which guidance applied. Preserve historical records as records, rather than rewriting them into apparently current guidance. (`evidence/01-branches.md:5`; `evidence/08-references-and-facts.md:4–7,11`)

## 4. A better order or alternative

1. **Inferred — Establish the authoritative agency baseline first.** Reconcile unique, approved deltas with their owners rather than merging whole ticket branches indiscriminately. Publish the registry and settle maintainership and entry-point distribution within the existing repository arrangement.

2. **Inferred — Inventory member before designing a shared core.** Establish standalone/hybrid scope, exclusions, and member reference implementations. The live migration guide contains agency-specific validators, services, and maintenance guards; folder restructuring does not make those portable. Reuse demonstrated common process, not presumed common implementation. (Live `Documentation\External-Team\agency\jsp-conversion-pipeline\JSP-to-Angular-migration-guide.md`, “Check for Existing Angular Patterns” and “Step 2”)

3. **Inferred — Separate the pilot from repository extraction.** A pilot can retain two repositories, but requires a new workspace and working preparation; Claude code-changing/Maven behavior and backend validation remain unresolved. After member requirements clarify the boundary, decide whether to split. If justified, separate history-preserving relocation from shared-core redesign so failures remain attributable. (`evidence/07-member-campaign-README.md:55–66`)

## 5. What to verify before deciding

- **Inferred — Ownership and value:** Which unpublished changes are approved, abandoned, or owned elsewhere? Who will maintain the pipeline, and what independent release/access requirement would extraction satisfy?

- **Inferred — Operational readiness:** Can both CLIs discover the authoritative guidance on a clean machine? Can a three-repository sandbox preserve pinned revisions, collection, and approval boundaries? Where will member’s backend-dependent integration checks run?

- **Inferred — Scope and migration safety:** Which member patterns genuinely match agency, and does the proposed history export retain earlier registry provenance, logs, and resolvable references?

