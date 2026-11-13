# member JSP pipeline campaign: tasks

Context is in the [README](README.md). Shared scaffold work is tracked in `BACKLOG.md` or
`design/`, and only linked from here.

## Moving the pipeline to its own repository

Decided 2026-11-12; the reasoning and the second opinions are in
[pipeline-repository.md](pipeline-repository.md).

- [x] **R1. Consolidate on a branch.** Done 2026-11-12, owners agreed. `Documentation`
      branch `pipeline-consolidation` (pushed, head `1a405e86c`) is `origin/main`
      (`9168f5ce4`) plus three commits:
      - `b261c5192` merges `retire-copilot-instructions`. Its only conflict was
        `ADRs/README.md`, resolved as main's index plus the ADR-2026-004 row.
      - `f2f05ad5a` merges `EPD-625-stars-intra-submit-block-docs`, cleanly. The four shared
        `form-jsps` files did not conflict, and their merged outlines read in order.
      - `1a405e86c` updates the registry's EPD-625 entry for the 2026-07-22 follow-up, which
        the registry's branch never had.

      Checked afterwards: no local or remote branch has a pipeline or
      `copilot-instructions.md` commit missing from it, and every relative link in the
      pipeline resolves except the `{TICKET}` template placeholder. The branch also carries
      the EPD-673 popover documents and ADR-2026-004, which the extraction leaves behind and
      which still need their own route to `main`.
- [ ] **R2. Decide where the accessibility material lives.** Partly done 2026-11-12.
      - **Standards: done.** Owner's decision: the pipeline carries its own copy, updated when
        the accessibility owners announce a change (expected to be rare);
        `Documentation/Accessibility/` stays canonical. Commit `94c61612d` on
        `pipeline-consolidation` adds `jsp-conversion-pipeline/accessibility/`: the three
        standards files plus the four screen-reader guides they link to, byte-identical to
        `main` `9168f5ce4` (standards last changed `0c254926e`, 2026-09-28), in a layout that
        mirrors the source so their links work. Its `README.md` lists the source blobs and the
        update steps, and the registry now points at the copy. The copy sits inside the
        pipeline folder, so R5's extraction takes it automatically.
      - **Quick rules: done.** They came in with the pipeline's first commit, so they are
        pipeline material and moved (`git mv`, `10fb3c606`) to
        `jsp-conversion-pipeline/accessibility/a11y-quick-rules.md`, linked to the standards
        copy. `506fdff1a` then aligned them with the current standards: no `role="alert"` on
        the error summary (the standard now forbids it), named error and page lists, no
        `disabled` submit buttons, focus moves to a self-replacing control's replacement.
      - **ARIA harness: done 2026-11-13.** Copied from `3ddbde961` on
        `EEP-24-password-requirement-announcement-docs` (the harness is identical on the
        pushed and local copies of that branch) to `jsp-conversion-pipeline/accessibility/aria-harness/`:
        `dde05504c` is the byte-identical copy, `1382a9890` the adaptation. The probe now
        writes a new dated file per run instead of overwriting `findings-blink.md`, and finds
        `ws` through `WS_MODULE`. The README gives its role (on demand, not a step or a
        sign-off) and replaces the impossible "disable the command sandbox" note. F5 and F7
        are marked not production-faithful. `678a29e13` then fixed two cold-start races
        found by A2. Works on the Windows host (Chrome 157) and in the sandbox image (A2).
      - **Real-component probe: becomes a pilot (A1 to A4), not a framework.** Decided
        2026-11-13 after the second opinions in
        [reviews/2026-11-12-accessibility-tooling/](reviews/2026-11-12-accessibility-tooling/).
- [ ] **R3. Settle ownership and access before creating the repository:** an owner, a rule
      that pipeline changes reach `main` by pull request, visibility in the org, and access
      for the external team.
- [x] **R4. Check the historical implementation logs** for material that should not move to a
      repository with different access. Done 2026-11-13: nothing to remove. Scanned every
      version that R5 would carry (125 blobs of 50 paths over 25 commits, as of
      `pipeline-consolidation` `1382a9890`), not just the current files:
      - **None found:** credentials, keys, tokens, connection strings, internal host names,
        Atlassian or Okta URLs, local user paths, or confidentiality markings.
      - **Example values only:** the IPs are loopback or version numbers. The one SSN-shaped
        and one phone-shaped string are format examples, and the e-mail addresses are
        `example.com`.
      - **Security wording is engineering detail:** reviewer checklists and error-handling
        notes, not a write-up of an open weakness. There is no SQL or schema detail.

      This was a pattern scan plus a check of each hit's context, not a line-by-line read. The
      logs do describe Java services, Angular components and endpoints, as any code
      documentation does. Rerun it if R5 picks up commits after `1382a9890`.
- [ ] **R5. Extract with history.** Run `git filter-repo` on the consolidation branch, keeping
      `External-Team/agency/jsp-conversion-pipeline/` and
      `External-Team/agency/copilot-instructions.md` (the registry's predecessor) and
      `External-Team/agency/accessibility-checkpoint/a11y-quick-rules.md` (the quick rules'
      path before `10fb3c606`). Keep the old-to-new commit map. Publish to the org.
- [ ] **R6. Cut over.** One pull request to `Documentation` `main` removes the folder and adds a
      pointer README. Update every reference: the workspace `CLAUDE.md`, the skill,
      this repository's `overlay/CLAUDE.md`, `AGENTS.md` and `BACKLOG.md`, and links into
      `Documentation` such as the ADRs. Decide how both CLIs install the skills
      (`BACKLOG.md` B3).
- [ ] **R7. Restructure into a shared core plus portal folders,** as a separate change after
      R5 and after M1 shows what is actually shared.

## Accessibility checks before UAT

The design and accessibility review in UAT or dev stays the final check. These tasks are about
whoever builds a page catching avoidable problems before that review, and a result is always
framed as found, couldn't test, or still needs the expert, never as a pass. The source is EEP-24's
real-component probe (`a11y-audit-evidence/` on `EEP-24-password-requirement-announcement-docs`):
a minimal Angular workspace compiling a real feature module, driven over CDP. It audited two
dialogs.

- [ ] **A1. Pilot on one more agency screen,** on Angular 22 `main`, inside the sandbox under
      the unchanged policy (headless shell). **Blocked by `BACKLOG.md` S-17:** the sandbox
      cannot yet warm `main`. Keep its scenarios, mock backend and shell
      app-specific; share only what a second use proves shared. Fix the two blockers first: it
      refuses to run with uncommitted `prj` changes (pre-deploy work is uncommitted), and it
      records HEAD without proving the bundle came from it. Build into a per-run directory, not
      the fixed one it deletes each run.
- [ ] **A2. Run the ARIA harness probe in the sandbox** with `CHROME_BIN` on the headless
      shell, and record the result in the harness README. **Image half done 2026-11-13:**
      it works in fresh `localhost/pera-sandbox` containers (headless shell, Chromium 153, no
      network) after `678a29e13` fixed two cold-start races. Its verdicts match the Chromium 150
      record. **Still open:** a run inside a live agent session, under Claude Code's command
      sandbox. Do it in A1's session rather than starting one for this alone.
- [ ] **A3. Compare with axe-core and Playwright** on the same screen (peravibes already uses
      `@axe-core/playwright`). Prefer them for whatever they cover equally well. **Install half
      done 2026-11-13:** `@axe-core/playwright` 4.14.0, `axe-core` 4.14.0 and
      `playwright-core` 1.65.0 all download intact through Nexus `java-npm-group-public`.
      `playwright-core` fetches no browser of its own, so it would be pointed at the headless
      shell. **Still open:** the comparison itself, which needs A1's screen.
- [ ] **A4. Pilot on one JSP-hosted member app,** with M9. It needs a host per app (the JSP
      supplies the base URL, host element, legacy scripts and surrounding content), not one
      member shell. After A1 to A4, decide what to extract and whether it becomes an optional
      part of the guide's Phase 8 (QA & Cleanup), not a new phase.

Known limits to carry into any write-up: no Arial or Font Awesome in the sandbox, so screenshots
are not visual evidence; the live-region recorder sees only explicit `aria-live` regions; the
contrast check ignores foreground transparency.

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
