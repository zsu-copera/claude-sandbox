# member JSP pipeline campaign: tasks

Context is in the [README](README.md). Shared scaffold work is tracked in `BACKLOG.md` or
`design/`, and only linked from here.

## The pipeline

- [ ] **M1. Inventory the member JSPs.** Which are live pages and which are fragments or
      includes; which already have an Angular replacement among the member apps; which DWR
      handlers each uses. Classify the rest against agency's form, display and selector
      types, and list any that fit none of them. Exclude PSC.
- [ ] **M2. Decide where the pipeline documents go** under
      `Documentation/External-Team/member/`, and start them from `main`, not from a ticket
      branch.
- [ ] **M3. Settle the registry dependency.** Either land `retire-copilot-instructions`
      first, or give member its own registry from the start.
- [ ] **M4. Compare agency with member.** Which parts of the agency guide, pitfalls and type
      folders carry over unchanged, which need a member version, and what member needs that
      agency never had.
- [ ] **M5. Pick a member reference implementation for each type,** or decide which first
      conversion becomes it.
- [ ] **M6. Draft the member pipeline documents.**
- [ ] **M7. Decide how the member conversion skill is versioned** (`BACKLOG.md` B3) before
      writing it.

## The sandbox question

- [ ] **M8. Assemble a new sandbox workspace** under its own `SANDBOX_ROOT`, warmed with
      `memberWWW`, and register a pilot task against it. Blocked by `BACKLOG.md` S-17
      (node v22.23.2 has no warm recipe).
- [ ] **M9. Pilot one small conversion through the sandbox,** with Claude as the
      implementer. This also covers `BACKLOG.md` S-2's missing pieces: a round that changes
      code and a Maven build under Claude.
- [ ] **M10. Write the findings** and record whether member conversions should run through
      the sandbox by default, case by case, or not at all.
