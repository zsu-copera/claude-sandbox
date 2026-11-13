I’ve read every evidence file. I’ll now check citation line numbers and the member hosting details, keeping checkout facts separate from the supplied facts about `main`.


## 1. Verdict per plan

- **Inferred — Plan 1: change it, then proceed.** An on-demand fixture library is a worthwhile small import. However, adoption must distinguish historical experiments from production-valid fixtures, preserve dated measurements, and establish a runnable dependency/environment contract. “Copy four files and fix paths” understates that work.
- **Inferred — Plan 2: change it; defer broad generalization.** Pilot the real-component approach on another agency screen and one JSP-hosted member app before committing to a two-portal framework. The demonstrated value is real Angular behavior without deployment; “medium lift” is not established by a roughly equal line-count split.

## 2. Checks against the evidence

- **Checked — The split is numerically plausible, architecturally misleading.** Scenarios begin around line 381, but earlier “machinery” includes ticket-specific endpoints, Material-dialog selectors, password indicators, error-element conventions, and trigger-based loading. Also, the audit covers **two dialogs**, not one. (`evidence\real-component-probe\probe-dialogs.mjs:65-85,261-351,354-369,381`; `evidence\real-component-probe\README.md:3-4`)
- **Checked — F5/F7 have fidelity defects, not merely old wording.** They retain the old live-region host and omit production visibility rules. The original F6 produced a misleading result for exactly that omission; the README says a real NVDA session caught it. Conversely, older wording in recorded findings is intentionally historical. (`evidence\aria-harness\README.md:101-122`)
- **Checked — Portability extends beyond README paths.** The ARIA probe borrows `ws` from agency dependencies. The real harness has fixed Linux build paths, a dependency symlink, agency-specific aliases/styles, and a feature-module import. Environment variables alone do not make its build portable. (`evidence\aria-harness\probe-ax.mjs:37-55`; `evidence\real-component-probe\harness\build-harness.sh:8-13`; `evidence\real-component-probe\harness\tsconfig.json:11-14`; `evidence\real-component-probe\harness\angular.json:20-27`)
- **Checked — Disabling the command sandbox is not an available option.** Managed settings require it and forbid unsandboxed commands. The newer image supplies `headless_shell` specifically because full Chromium cannot start there; the final real-component log records HeadlessChrome 153 and 36 scenarios. This resolves the policy question, though not compatibility of the exact ARIA script. (`evidence\04-sandbox-managed-settings.json:20-26`; `evidence\05-sandbox-dockerfile-G2-excerpt.txt:1-9`; `evidence\real-component-probe\logs\probe-dialogs.log:1`; `BRIEF.md:50-52`)
- **Checked — Recording is not accessibility pass/fail testing.** Scenarios accumulate observations and serialize results. The recorder samples explicit `[aria-live]` regions, deduplicates each region within an observer batch, and observes child/text mutations—not literally every live-region write or exposure change. The separate report builder’s validation is described, but its implementation is absent. (`evidence\real-component-probe\probe-dialogs.mjs:185-195,379,768-769`; `evidence\real-component-probe\README.md:11`; `evidence\real-component-probe\OTHER-FILES-not-included.txt:10-22`)

## 3. Risks or costs missed

- **Checked — Neither tool establishes the expert’s final decision.** The owner retains design/accessibility review on deployed pages. The ARIA probe cannot observe speech or accessibility change notifications; the component probe explicitly distinguishes live-region writes from speech. (`BRIEF.md:19-22`; `evidence\aria-harness\findings-blink.md:20-48`; `evidence\real-component-probe\probe-dialogs.mjs:14-20`)
- **Inferred — The handoff needs a coverage boundary.** Reviewers should receive measured problems, environment limitations, and unresolved human checks—not an “accessibility passed” label. A fixture result also should not automatically override organizational standards or quick rules.
- **Checked — Member is not agency with another shell.** The supplied `main` facts describe 56 JSP-mounted apps and no root app. On the unrelated checkout, dashboard separately bootstraps its module while its JSP supplies a base URL, host element, legacy scripts, and server-conditioned surrounding content. (`BRIEF.md:46-49`; `C:\work\pera\prj\member\src\main\angular\apps\dashboard\src\main.ts:1-11`; `C:\work\pera\prj\member\src\main\angular\apps\dashboard\src\Dashboard.jsp:60-70,322-379`)
- **Inferred — Member needs hosting-specific adapters, not necessarily 56 shells.** Shared layout scaffolding may help, but app bootstrap, JSP content, globals, assets, and non-Angular siblings remain integration costs. Agency stand-ins likewise cannot establish actual header/navigation/session behavior.
- **Checked — Developer workflow and reproducibility conflict with current assumptions.** Tracked edits prevent probing; the probe records current HEAD without verifying that the served bundle was built from it. Builds share a fixed, destructively recreated directory. Screenshots omit Arial and Font Awesome. (`evidence\real-component-probe\probe-dialogs.mjs:23-26,40-52,383-384`; `evidence\real-component-probe\harness\build-harness.sh:8-13`)
- **Inferred — Ongoing ownership exceeds extraction effort.** Mock contracts, timing, shell fidelity, artifacts, and Angular/CDK changes need maintenance. A successful historical run is not evidence of dependable concurrent or everyday use.

## 4. Better alternatives

- **Inferred — Keep two distinct tools:** a small manual ARIA experiment library and a component-browser diagnostic capability. Neither needs to become a universal conversion gate.
- **Inferred — Let pilots determine abstraction boundaries.** Share transport, trusted input, and observation primitives only where demonstrated; keep backend contracts, host bootstraps, and scenarios application-specific.
- **Inferred — Place optional diagnostics within existing QA/cleanup**, with focused regressions in existing tests and an explicit expert-review handoff, rather than introducing another approval phase. (`evidence\03-pipeline-phases.md:12-13`)

## 5. What to verify before building

- **Inferred — Compatibility:** compile and exercise representative agency and member targets against intended Angular 22 `main`; do not substitute the unrelated checkout or Angular 21 evidence.
- **Inferred — Environment:** run both exact probes under unchanged managed policy using the intended headless binary; verify offline dependencies, loopback HTTP/CDP, writable paths, cleanup, and required host portability.
- **Inferred — Trustworthiness:** confirm known defects are detected, missing assets/readiness failures cannot masquerade as success, and artifacts identify matching source/build/tool versions. Compare representative results with deployed pages and controlled desktop screen-reader sessions before accepting the hosting model.

