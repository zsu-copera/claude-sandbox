# member JSP pipeline campaign: tasks

Context is in the [README](README.md). Shared scaffold work is tracked in `BACKLOG.md` or
`design/`, and only linked from here.

## Moving the pipeline to its own repository

Decided 2026-11-12; the reasoning and the second opinions are in
[pipeline-repository.md](pipeline-repository.md).

- [ ] **R1. Consolidate on a branch.** From `Documentation` `origin/main`, create one
      consolidation branch and merge `retire-copilot-instructions` and
      `EPD-625-stars-intra-submit-block-docs` into it. Resolve the conflicts in the four
      shared `form-jsps` files (`EPD-625-implementation-log.md`, `README.md`,
      `phase8-cleanup-backlog.md`, `variations-and-decisions.md`). Agree with the owners of
      the popover and EPD-625 commits before pushing, then push it.
- [ ] **R2. Decide where the accessibility material lives.** The canonical standards stay in
      `Documentation/Accessibility/`. Decide whether `a11y-quick-rules.md` and `aria-harness/`
      move with the pipeline or stay in `accessibility-checkpoint/` (see `BACKLOG.md` B6).
- [ ] **R3. Settle ownership and access before creating the repository:** an owner, a rule
      that pipeline changes reach `main` by pull request, visibility in the org, and access
      for the external team.
- [ ] **R4. Check the historical implementation logs** for material that should not move to a
      repository with different access.
- [ ] **R5. Extract with history.** Run `git filter-repo` on the consolidation branch, keeping
      `External-Team/agency/jsp-conversion-pipeline/` and
      `External-Team/agency/copilot-instructions.md` (the registry's predecessor). Keep the
      old-to-new commit map. Publish to the org.
- [ ] **R6. Cut over.** One pull request to `Documentation` `main` removes the folder and adds a
      pointer README. Update every reference: the workspace `CLAUDE.md`, the skill,
      this repository's `overlay/CLAUDE.md`, `AGENTS.md` and `BACKLOG.md`, and links into
      `Documentation` such as the ADRs. Decide how both CLIs install the skills
      (`BACKLOG.md` B3).
- [ ] **R7. Restructure into a shared core plus portal folders,** as a separate change after
      R5 and after M1 shows what is actually shared.

## The pipeline

- [ ] **M1. Inventory the member JSPs.** Which are live pages and which are fragments or
      includes; which already have an Angular replacement among the member apps; which DWR
      handlers each uses. Classify the rest against agency's form, display and selector
      types, and list any that fit none of them. Exclude PSC. Not blocked by R1 to R7.
- [ ] **M2. Write the member pipeline in the new repository** (after R5), not in
      `Documentation/External-Team/member/`.
- [ ] **M3. ~~Settle the registry dependency.~~** Superseded 2026-11-12: R1 brings the
      registry onto the consolidation branch.
- [ ] **M4. Compare agency with member.** Which parts of the agency guide, pitfalls and type
      folders carry over unchanged, which need a member version, and what member needs that
      agency never had. Feeds R7.
- [ ] **M5. Pick a member reference implementation for each type,** or decide which first
      conversion becomes it.
- [ ] **M6. Draft the member pipeline documents.**
- [ ] **M7. Decide how the member conversion skill is versioned and installed** (R6,
      `BACKLOG.md` B3) before writing it.

## The sandbox question

- [ ] **M8. Assemble a new sandbox workspace** under its own `SANDBOX_ROOT`, warmed with
      `memberWWW`, and register a pilot task against it. Blocked by `BACKLOG.md` S-17
      (node v22.23.2 has no warm recipe). Once the pipeline has its own repository, the
      sandbox must clone three repositories, which needs the repository-list change (design
      §5, step 2, shared with peravibes P5) and a way to pin compatible revisions of all three
      per round.
- [ ] **M9. Pilot one small conversion through the sandbox,** with Claude as the
      implementer. This also covers `BACKLOG.md` S-2's missing pieces: a round that changes
      code and a Maven build under Claude.
- [ ] **M10. Write the findings** and record whether member conversions should run through
      the sandbox by default, case by case, or not at all.
