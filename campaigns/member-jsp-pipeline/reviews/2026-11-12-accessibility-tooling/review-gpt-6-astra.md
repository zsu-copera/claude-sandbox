The evidence supports keeping the ARIA harness, but not treating the real-component probe as a straightforward reusable framework. I’m checking the citations for its app-specific assumptions, sandbox requirements, and limits on what its results establish.


Citation keys: **AH** = `evidence\aria-harness`; **RP** = `evidence\real-component-probe`.

## 1. Verdict per plan

- **inferred — Plan 1: change slightly, then adopt.** A provenance-pinned, on-demand reference is worthwhile; copying avoids unnecessary ticket integration. “Light lift” fits the manual HTML, not automatically its portable automation. Treat F5/F7 as historical experiments, not current-production examples.
- **inferred — Plan 2: change to a bounded pilot; defer framework extraction.** Running real components is valuable, but the proposed reusable-driver/per-portal-shell boundary is premature. Pilot another agency screen and a representative JSP-hosted member app before estimating generalization. Keep it optional pre-deployment diagnostics, not an accessibility approval gate.

## 2. Checks against the evidence

- **checked — The half-and-half claim describes layout, not reusable code.** Scenarios begin at line 381, but preceding “machinery” includes agency/Okta endpoints, Material-dialog selectors, password-checklist selectors and dialog-specific readiness logic. It exercises **two dialogs**, not one. (`RP\probe-dialogs.mjs:54–88,256–350,354–369,381–393`.)
- **checked — Plan 1’s portability work exceeds README paths.** The automated probe borrows `ws` through checkout-specific paths and overwrites `findings-blink.md`. That file deliberately preserves older measurements, while F5/F7 retain inaccurate production CSS/structure. These are separate provenance and fidelity concerns. (`AH\probe-ax.mjs:37–61,320`; `AH\findings-blink.md:3–18`.)
- **checked — Agency’s shell is explicitly partial; member is structurally different.** The agency harness replaces header/navigation/footer and omits a guard. Main’s member portal has 56 JSP-mounted apps and no root app; that fact comes from the brief, not the unrelated checkout. (`RP\harness\src\main.ts:8–14,24–30`; `BRIEF.md:44–49`.)
- **checked — Disabling the command sandbox is not an available option.** Managed settings forbid unsandboxed commands. The later image provides `headless_shell` specifically for this restriction, and the final log records 36 scenarios on HeadlessChrome 153. This establishes feasibility for that probe/environment, not automatic compatibility of both scripts everywhere. (`evidence\04-sandbox-managed-settings.json:20–26`; `evidence\05-sandbox-dockerfile-G2-excerpt.txt:1–9`; `RP\logs\probe-dialogs.log:1`; `BRIEF.md:50–52`.)
- **checked — The measurements have narrower contracts than their descriptions imply.** The recorder captures explicit `[aria-live]` regions and collapses mutations per observer callback; it does not record every intermediate write or implicit live-region role. Contrast calculations composite background layers but not foreground alpha. Neither is yet a general accessibility checker. (`RP\probe-dialogs.mjs:185–194,334–350`.)

## 3. Risks or costs missed

- **checked — Completion is not an accessibility pass.** The probe stores observations and writes JSON; the README places verdicts and standards traceability in the separate report sources. Those sources and detailed outputs are excluded here, so their correctness cannot be independently established. The owner’s final check remains deployed-page design/expert review. (`RP\probe-dialogs.mjs:379,761–769`; `RP\README.md:10–11`; `RP\OTHER-FILES-not-included.txt:1–22`; `BRIEF.md:19–22`.)
- **checked — The current workflow conflicts with testing unfinished work and has weak build attribution.** Tracked edits cause refusal, untracked files are excluded from that check, and run metadata records checkout HEAD plus a bundle path—not a verified source-to-bundle identity. The build also uses a fixed shared directory that it deletes on each invocation. (`RP\probe-dialogs.mjs:40–52,383–384`; `RP\harness\build-harness.sh:4–13`.)
- **checked — Fidelity already caused a false reassurance.** The original F6 omitted production visibility rules and missed first-error silence subsequently found with NVDA. The real-component probe improves fidelity, but lacks Arial and Font Awesome. Its screenshots and geometry are therefore not Windows visual-parity evidence. (`AH\README.md:101–110`; `RP\probe-dialogs.mjs:23–26`.)
- **inferred — Member integration needs per-app host contracts, not merely a generic member wrapper.** JSP-generated siblings, landmarks, globals, base URLs, styles and legacy scripts can change tab order, duplicate IDs and overlay exposure. A shared shell may be reusable eventually, but cannot establish full-page correctness without representative host validation.

## 4. Better alternatives

- **inferred — Reuse only what a second implementation proves reusable.** Keep app bootstrap, host structure, providers, styles, endpoint fixtures and scenarios app-specific initially. Extract browser/input/AX utilities only where duplication actually appears. Place the optional exercise within existing QA rather than inventing another mandatory phase (`evidence\03-pipeline-phases.md:12–13`).
- **inferred — Prefer a small diagnostic handoff over the ticket report system.** Preserve run provenance, observed failures, limitations and unresolved manual questions; experts should still review the deployed page themselves. Evaluate maintained browser automation and accessibility checks before maintaining bespoke CDP synchronization or generic contrast logic, provided dependencies can be provisioned offline.
- **inferred — Keep experiments subordinate to standards ownership.** Harness results can expose questionable assumptions and inform expert decisions; they should not automatically override the standards or quick rules. Even “no description” is channel-specific: F8 instead exposes an `errormessage` relation (`AH\findings-blink.md:76–81`).

## 5. What to verify before building

- **inferred — Establish current compatibility:** reproduce on an identified Angular 22 main revision, checking builder, Material/CDK, providers, styles and both app bootstrap models. Do not extrapolate compatibility from the Angular 21 run or `uat-imember` checkout (`BRIEF.md:8–9,44–49`).
- **inferred — Establish sandbox reproducibility:** smoke-test both probes under unchanged managed restrictions using the intended `CHROME_BIN`; verify offline dependency availability, loopback HTTP/CDP, writable artifact locations and cleanup. No unsandboxed fallback.
- **inferred — Establish trustworthy results and worthwhile cost:** require demonstrable source/bundle identity, explicit handling of dirty/new files, isolated concurrent runs, and clear separation of execution failure, detected issue and untested behavior. Compare representative deployed-page/desktop-AT results with harness observations, then measure maintenance effort and avoidable defects caught before expanding adoption.

