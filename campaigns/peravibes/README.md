# Campaign: peravibes through the sandbox

**Question:** should peravibes, the Angular screen generator, run inside this sandbox,
especially for refactoring large legacy apps (ExtJS today) where many screens need the same
functionality rebuilt? If so, what has to change?

**Status (2026-11-12):** assessed, nothing built. Next step is to agree on a pilot with the
peravibes maintainers ([tasks](tasks.md)).

**Where the work lives:** the plugin, its standards and its fixture app are in the
`coloradopera/peravibes` repository. This folder holds only the sandbox question.

## Assessment (2026-11-11)

### Where the sandbox helps

| Phase | Sandbox? | Why |
|---|---|---|
| Planning (`/plan-extjs-app`, `/plan-extjs-screen`) | No | Read-only and interactive. It stops for human ratification of the app and of every screen, and nothing executes. |
| Building many screens (`/new-screen` for each) | **Yes** | Unit and Playwright/axe tests could run in the container on every iteration, and the agent could work through the build order with no permission prompts. |
| One page or a few screens | No | Assemble, warm, collect and review cost more than they save. |
| Re-generating a reference app after a standards change | **Yes** | Disposable and repeatable. |
| Testing the plugin's permission prompts | No | Bypass mode hides prompts, and Linux hides the Windows problems. |

The build-phase gain comes from a peravibes rule: tests run only in GitHub Actions, to keep
generated code off the developer's machine (`docs/ISOLATION-OPTIONS.md`, `CLAUDE.md` hard
rule 7). Every red-to-green loop therefore goes through push, PR and CI. That document's
option G, a firewalled dev container for unattended loops, is what this scaffold already
provides, on rootless podman and with the Zscaler and Nexus problems solved. Its decision is
still pending.

### Same functionality is a separate problem

`standards/extjs.md` ("The gate") says there is no conformance harness: human ratification
is the only check that a converted screen behaves like the legacy one. A faster build loop
produces such screens faster, but does not check them.

The sandbox adds something here only if the legacy ExtJS app can also run in the container,
against the stateful mock that already speaks Valence `vvcall.pgm`
(`examples/fixture-app/mock/server.mjs`). Playwright could then drive the old and new apps
and compare requests and visible state. This is unchecked: the legacy repository
(`valence-codemaint`) is not on the assessing machine.

### What blocks it today

| Blocker | Detail | Kind |
|---|---|---|
| The managed policy shuts the plugin out | `container/claude-managed-settings.json` sets `allowManagedHooksOnly`, `allowManagedMcpServersOnly` and an empty `allowedMcpServers` and `strictKnownMarketplaces`. The `peravibes` CLI bundle would still run, but the guard hooks and the Angular and chrome-devtools MCP servers would not load. Losing `guard-write` matters most: it stops the agent from editing lint and test config to get a green result. | **Isolation invariant**: owner review |
| The scaffold is fixed to `prj` and `Documentation` | `new-sandbox.sh`, the task controller and the round tool all assume that pair. | Scaffold ([design §5](../../design/operating-model-and-portability.md#5-generalizing-for-other-teams), step 2) |
| Warming is Maven-only | `prepare.sh` warms Maven profiles. peravibes needs `npm ci` for a workspace and Playwright's browser. | Scaffold (design §5, step 3) |
| Playwright is untested | The image has Chromium and the headless shell, which Karma uses. Playwright normally downloads its own browser, which Zscaler may block; pointing it at the system Chromium is an option. Untested either way. | Spike |
| The visual review loop may break | `/new-screen` step 6 starts a dev server, then screenshots it from another command. Sandboxed commands probably do not share a network, so this is expected to fail. Unverified. | Spike |
| No Figma, no GitHub | Only ExtJS-sourced screens fit. `/ship-screen` would run on the host after harvest. | Accepted limit |
| JDK 17 in the image; a peravibes BFF targets Java 21 | It does not block the CodeMaint pilot, which uses direct RPC with no BFF (peravibes `docs/EXTJS-FIDELITY-REMEDIATION.md`, decision 2026-10-07). | Later |
| No sign-off for unattended runs | `BACKLOG.md` S-8 (C5). | Owner |

## Proposed pilot: CodeMaint (`cmx-`)

The CodeMaint conversion has everything a measured pilot needs:

- **Ratified inputs:** `examples/fixture-app/plans/cmx-codemaint.app-plan.md` and the
  `cmx-*` screen plans and briefs.
- **A reference result:** the hand-corrected `cmx-*` features in the fixture app.
- **An answer key:** the 12 defects in `docs/EXTJS-FIDELITY-REMEDIATION.md`, found when the
  generated app was compared against the legacy one.

Run `/new-screen` over the plans in the sandbox, then measure:

1. Did the run finish without human help?
2. How many of the 12 defects came back?
3. How long did it take, against a host run with CI?

This also completes that document's step 8 (re-generate from scratch on the corrected
standard).

## Decisions

| Date | Decision |
|---|---|
| 2026-11-12 | Track this campaign here, separate from the plugin repository. |
