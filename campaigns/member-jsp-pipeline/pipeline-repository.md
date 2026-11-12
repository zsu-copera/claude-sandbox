# Moving the conversion pipeline to its own repository

**Decided 2026-11-12 (owner):** the JSP to Angular conversion pipeline moves out of
`Documentation` into its own repository in the company GitHub org, and the member pipeline
is written there rather than in `Documentation/External-Team/member/`.

**Approach (agreed 2026-11-12):** build the final version on a consolidation branch and
extract from it. Nothing merges into `Documentation` `main` before the move; `main` gets one
cutover change at the end. The steps are tasks R1 to R7 in [tasks.md](tasks.md).

## Why a consolidation branch, not a merge into `main` first

A merge into `main` would only matter if the pipeline were staying. It is leaving, so:

- **Extraction can run on any branch.** `git filter-repo` keeps the commits that touch the
  selected paths, wherever the branch points. Merging (not cherry-picking) the source
  branches keeps their original commit IDs in the extracted history's ancestry, which keeps
  provenance traceable.
- **`main` stays as it is until cutover.** The external team keeps reading the July version on
  `main`, which is the status quo. At cutover one pull request removes the folder and adds a
  pointer README, so `main` never sits half-moved.
- **The branch must be pushed.** An unpushed consolidation branch is exactly how the registry
  got stranded. Push it to `Documentation`'s origin as soon as it exists.

Two cautions:

- **The source branches carry other work.** `retire-copilot-instructions` also retires
  `copilot-instructions.md` and its deploy script and carries the EPD-673 popover planning
  documents. Merging it onto the consolidation branch is harmless for the extraction, which
  keeps only the selected paths. But pushing the branch publishes commits that have never
  been on the remote, so their owners should agree first. Those other changes still need
  their own route to `main`; this move does not deliver them.
- **The extraction must include the registry's predecessor.** Commit `702554a90` created
  `conversion-registry.md` by removing 391 lines from
  `External-Team/agency/copilot-instructions.md`, which is outside the pipeline folder.
  Select that file as well, or the registry's history starts on 2026-09-29.

## Second opinions (2026-11-12)

The proposal was reviewed independently by `gpt-6-astra` and `gpt-6.1-sol` (Copilot CLI
1.0.108, long context, high reasoning effort, read-only tools, run outside the workspace so
neither loaded its `CLAUDE.md`). Neither saw the proposing agent's reasoning or the other's
review. The brief and both reviews are in
[`reviews/2026-11-12-pipeline-repository/`](reviews/2026-11-12-pipeline-repository/). The
evidence packet they read was assembled from the repositories that day and was not retained.

**Both said "split later".** The owner chose to split now. Their findings still apply, and
each is handled as follows:

| Finding | Source | Verified? | Handled by |
|---|---|---|---|
| Five branches carry pipeline commits, not six; only `EPD-625-stars-intra-submit-block-docs` diverges from `retire-copilot-instructions` | both | Yes | R1 is one merge of two branches |
| 31 pipeline files are already on `main`; only the registry and some form-JSP updates are unpublished | both | Yes | — |
| Stranding comes from committing on ticket branches with no owner, not from the repository; a new repository would strand work the same way | both | Judgement, agreed | R3: an owner and a pull-request rule from the first day |
| A `skills/` folder is not distribution; neither CLI discovers it, and the pipeline keeps tool-neutral guidance apart from tool-specific orchestration | both | Yes (`USERS-GUIDE.md`) | R6 and `BACKLOG.md` B3 |
| Filtering the folder alone drops the registry's history | both | Yes, `702554a90` | R5 includes `copilot-instructions.md` |
| Rewritten commit IDs break historical links | astra | Judgement | R5 keeps an old-to-new commit map |
| Member fits the sandbox's two repositories today; a third repository adds the repository-list change to this campaign | both | Yes | M8 now depends on it, shared with peravibes P5 |
| A third repository needs compatible revisions of code, pipeline and standards pinned per sandbox round | astra | Judgement | M8 |
| The pipeline also links to ADRs (`ADR-2026-003`), not only accessibility documents | sol | Yes | R6 reference sweep |
| The migration guide holds agency-specific validators, services and guards; a shared core is presumed, not shown | sol | Judgement, agreed | R7 waits for the member inventory (M1) |
| Visibility, contractor access and ownership need approval; historical logs need checking for restricted material | both | Judgement | R3, R4 |
