## 1. Verdict

**Inferred — Split later.** The evidence establishes unpublished changes and machine-local guidance, not that repository boundaries caused them. A dedicated repository could provide independent ownership and releases, but could equally accumulate unmerged ticket branches. First establish a reviewed, accessible baseline and inventory member work. Separate repositories only if an explicit ownership or release model justifies the additional coordination; shared agency/member content does not itself require a split.

## 2. Checks against the evidence

- **Checked — Five branches, not six, are documented.** They contain five distinct pipeline commit IDs, with substantial overlap. `Review-sandbox` has the same listed pipeline commits as `Popover-Documentation` despite differing whole-branch ancestry. This is not six independent bodies of pipeline work. (`evidence\01-branches.md:4-27,70-74`)

- **Checked — The pipeline is already substantially on main.** Main contains 31 files and pipeline history through July 8. The registry’s new home is indeed unpushed and unmerged, but it was moved from existing instructions; distinguish unavailable routing changes from an entirely unpublished pipeline. (`evidence\02-main-contents.md:1-45`; `evidence\01-branches.md:5`; `evidence\07-member-campaign-README.md:33-36`)

- **Checked — Skill distribution is a real problem, but separate from extraction.** The skill is ignored, and the lockfile pins only `angular-developer`. It also contains Claude-specific orchestration deliberately excluded from tool-neutral documentation. Merely putting it in a repository does not establish discovery or equivalent behavior across both CLIs. (`evidence\05-sandbox-backlog-excerpt.md:2`; `evidence\03-agency-skill-SKILL.md:46-51`)

- **Checked — Third-repository support is substantial work, not an established member prerequisite.** Fixed repository names occur in the controller schema, round tool and creation script; generalization is described as touching the most code and tests. Member currently fits the two-repository arrangement, and its recorded decision places playbooks in `Documentation`. No supplied evidence establishes another campaign’s requirement for a third repository. (`evidence\06-sandbox-generalizing-excerpt.md:11,28-29`; `evidence\07-member-campaign-README.md:51-52,81`)

- **Checked — Accessibility is already a canonical-source problem.** The workspace excerpt explicitly selects the central standards and rejects stale checkpoint copies; backlog B6 still describes stale workspace routing, so those snapshots disagree. Quick rules and the harness exist only in the checkpoint folder. Dependencies also include ADRs, not just accessibility material. (`evidence\04-workspace-CLAUDE-excerpt.md:46-47`; `evidence\05-sandbox-backlog-excerpt.md:3`; `evidence\08-references-and-facts.md:7`)

## 3. Risks or costs the proposal missed

- **Inferred — History filtering needs a provenance plan.** Filtering only the pipeline directory may omit the registry’s predecessor history outside that directory. Rewritten commit IDs also complicate historical links and audit trails. Preserve original-to-new provenance and distinguish historical logs from current normative guidance. The predecessor location is documented in `evidence\08-references-and-facts.md:11`.

- **Inferred — A third repository creates an additional compatibility boundary.** Application code, pipeline guidance and standards can advance independently. Reproducible agent runs need identified compatible revisions, reliable skill installation, and an agreed destination for write-back. A pointer README addresses discovery, not installation, permissions or revision compatibility.

- **Checked — Sandbox readiness has independent blockers.** Current main cannot be warmed because the Node version mapping is missing; a new sandbox root is required; Claude’s Maven build remains untested; integration dependencies are intentionally unreachable. A repository split resolves none of these. (`evidence\05-sandbox-backlog-excerpt.md:4`; `evidence\07-member-campaign-README.md:55-65`)

- **Inferred — Publication needs organizational approval.** Contractor access, repository visibility, ownership, retention and review of historical content matter before personal-account staging or organizational publication. Transfer capability is not authorization.

## 4. A better order or alternative

1. **Inferred — Reconcile content before choosing topology.** Obtain owner review, deduplicate commits, inspect their full scope and reconcile conflicting pipeline changes into an agreed baseline. Do not blanket-merge ticket branches or assume every historical change remains correct.

2. **Inferred — Establish publication and consumption responsibilities.** Decide who approves guidance, how developers receive skills, which standards are authoritative, and how conversion completion feeds back into documentation. These controls are necessary in either repository arrangement.

3. **Inferred — Start member discovery without waiting for extraction.** Inventory excludes PSC and distinguishes pages from fragments and hybrid implementations. Validate reusable patterns before designing a shared core; member’s three-type fit is explicitly unresolved. This avoids making speculative abstraction a prerequisite. (`evidence\07-member-campaign-README.md:27-29,44-47,70-72`)

4. **Inferred — Reconsider the split after that discovery.** If independent ownership or releases justify it, prove third-repository support and fresh-machine consumption before cutover. Separate history extraction from structural redesign so provenance and behavioral equivalence remain reviewable.

## 5. What to verify before deciding

- **Inferred —** Is a sixth branch missing, which changes have owner approval, and do registry completion claims match merged application code?
- **Inferred —** Who will maintain and approve the pipeline, and does that responsibility genuinely differ from `Documentation` ownership?
- **Inferred —** Can contractors and both CLIs consume pinned guidance from a clean checkout, and what measurable benefit would justify the split’s ongoing cost?

