# peravibes campaign: tasks

Context and blockers are in the [README](README.md). Shared scaffold work is tracked in
`BACKLOG.md` or `design/`, and only linked from here.

## Before the pilot

- [ ] **P1. Agree on the pilot with the peravibes maintainers.** It answers option G in
      their `docs/ISOLATION-OPTIONS.md`, whose decision is pending.
- [ ] **P2. Find the legacy `valence-codemaint` repository.** Decide whether running it in
      the container for side-by-side comparison is in scope, or a later step.
- [ ] **P3. Spike in a disposable container:** Vitest and Playwright/axe under Claude's
      inner sandbox, using the system Chromium; and a dev server plus screenshot across two
      sandboxed commands. Same method as the Phase 3 spec: no workspace or credential
      mounts.
- [ ] **P4. Design how the plugin reaches the agent under the managed policy.** Options
      include baking the plugin into the image as managed hooks and MCP servers, or running
      without them and writing down what is lost. This is an isolation change and needs
      owner review.
- [ ] **P5. Scaffold: a repository list instead of the fixed `prj` and `Documentation`
      pair.** Design §5, step 2; add it to `BACKLOG.md` when work starts. The member
      campaign needs it too once the conversion pipeline has its own repository (member
      task M8).
- [ ] **P6. Scaffold: an npm warm recipe** (`npm ci` through the Nexus npm proxy, the
      Playwright browser decision from P3) with an offline self-check. Design §5, step 3.

## Pilot

- [ ] **P7. Run the CodeMaint pilot** and record the three measures in the README.
- [ ] **P8. Write the findings** and record a go or no-go decision in the README.

## Later, only if the pilot says go

- [ ] JDK 21 in the image, for screens backed by a Spring Boot BFF.
- [ ] Behavioral comparison against the running legacy app, if P2 deferred it.
