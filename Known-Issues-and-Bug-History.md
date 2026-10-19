This page is the bug ledger for Sets (target `WorkoutTracker`). It is read out of `_reports/regression-registry.md` at `main` @ `61d4b44` (2026-10-19), which records every fixed bug, the shape its fix must keep and the test that pins it, plus the bugs that are still open, the behaviours that were accepted on purpose, and the fixes that were later superseded. The second half lists every report in `_reports/` and summarises the three audits that shaped the current code. The data-safety policy those audits protect is quoted from `README.md`.

How rows get into the registry, and how `regression-reviewer` checks them, is on [[Testing and Verification]]. The product rules themselves are explained on [[Routine Versioning and Immutability]] and [[Demo Data and Data Safety]].

## Open bugs

Known, not fixed. The registry says: "Don't report these as regressions. When one is fixed, move it to **Fixed** with its pinning test." (`_reports/regression-registry.md`, Open section.)

| ID | Bug | Location | Source |
|---|---|---|---|
| O-010 | Locked history shows weights in the current unit setting, so switching units relabels old workouts | `WorkoutTracker/Views/WorkoutHistoryDetailView.swift:206, :212`; `WorkoutTracker/Models/WorkoutSession.swift:71` | registry seed 2026-10-18 |
| O-016 | Delete Demo Data hard-deletes demo machines, and doesn't prune exercises until the next launch | `WorkoutTracker/Persistence/DemoDataManager.swift` | `2026-10-16-data-safety-check` (#3, #4) |
| O-017 | `removeMachineEverywhere` and the migration's `repoint` edit routine rows in versions that workouts used | `WorkoutTracker/Services/DataIntegrityService.swift`; `WorkoutTracker/Persistence/ExerciseStructureMigration.swift` | `2026-10-16-locked-workout-immutability` |

O-010 is related to fixed row R-139 ("every weight label follows the weight-unit setting"), whose status note reads "fixed (locked history: see O-010)". The distance unit, by contrast, *is* frozen at lock time (R-099, R-100, R-101). The 2026-10-18 split-vs-broad audit listed "weight unit not frozen" as reported in all three rounds but unverified.

## Accepted behaviours

Deliberate, not bugs. Reviewers are told not to report them.

| ID | Behavior | Source |
|---|---|---|
| A-001 | `removeDuplicatePlannedSets` edits old routine versions that past workouts point to | `2026-10-16-data-safety-repairs` |
| A-002 | Sheet import overwrites routine sets that a workout recorded differently (the workout keeps its own record) | `2026-10-17-google-sheet-one-tap-import` (#7) |
| A-003 | Google Sheet import relies on the undocumented htmlview page and needs "Anyone with the link" sharing | `2026-10-16-google-sheet-import` |
| A-004 | A routine CSV's `setK` for an exercise already in the library lasts only until the next library sync, when a Routines/Workout/Calendar tab appears (`CatalogSyncService.isStale` compares count, reps and weight). `set_cooldown` is stored on the routine's exercise row but no timer reads it: rest between sets is the routine's Rest – Strength setting (TypeRests). The importer header and the Import footer say so | `2026-10-18-split-vs-broad-audit` (O-012), decided 2026-10-18; rest wording revised 2026-10-19 |

A-004 was split-audit finding O-012. The decision ("library sync wins") is recorded in `_reports/2026-10-18-split-audit-fixes.md` under "Not fixed: needs a decision", and in the commit message of `727c3ae`.

## Superseded fixes

Removed or replaced on purpose, so they are not regressions.

| ID | Fix | Why |
|---|---|---|
| R-035 | The safety badge doesn't re-run every check on each tab change | the badges were removed (R-055) |
| R-041 | The Settings badge refreshes after Import or Delete Demo Data | the badges were removed |
| R-048 | Calendar "Yes, stop" discards a workout with nothing logged | removed with ActiveWorkoutView |
| R-061 | A background run's countdown shows only on an exercise in the run | the peek sheet no longer shows countdowns; the guard lives at `Views/SessionExerciseSheet.swift:406, :409` |

## Fixed bugs, by theme

The Fixed table holds **158 rows** (IDs R-001 to R-169; R-031, R-148 and R-152 to R-156 were never used, and R-035, R-041, R-048 and R-061 moved to Superseded). Each row names the fix, the file and line where it lives (relative to `WorkoutTracker/`), the pinning test in `WorkoutTrackerTests/`, or `none` when the fix is in view code no unit test reaches. Rows are not reproduced here; the registry is the source. The counts below were taken from the Source column.

| Theme | Source report | Rows | Count |
|---|---|---|---|
| Export and backup | `2026-09-08-export-data-loss` | R-001 to R-004 | 4 |
| Guided timers and multi-machine exercises | `2026-10-07-guided-timers` | R-005 to R-012 | 8 |
| Workout tab (inline live workout) | `2026-10-08-workout-tab` | R-013 to R-016 | 4 |
| CSV kind import | `2026-10-16-csv-kind-import` | R-017 to R-024 | 8 |
| Data Safety Check | `2026-10-16-data-safety-check` | R-025 to R-030 | 6 |
| Data Safety repairs | `2026-10-16-data-safety-repairs` | R-032 to R-045 (less R-035, R-041) | 12 |
| Discarded workouts and demo separation | `2026-10-16-discard-and-demo` | R-046 to R-055 (less R-048) | 9 |
| Exercise structure (kinds, per side, migration) | `2026-10-16-exercise-structure` | R-056 to R-069 (less R-061) | 13 |
| Routine CSV order and sections | `2026-10-16-routine-order-import` | R-070 to R-074 | 5 |
| Vary by set | `2026-10-16-vary-by-set` | R-075 to R-081 | 7 |
| Google Sheet import | `2026-10-16-google-sheet-import` | R-082 to R-089 | 8 |
| Locked-workout immutability | `2026-10-16-locked-workout-immutability` | R-090 to R-108 | 19 |
| Multi-machine sheet import (`^` rows) | `2026-10-16-multi-machine-sheet-import` | R-109 to R-111 | 3 |
| One-tap Google Sheet import | `2026-10-17-google-sheet-one-tap-import` | R-112 to R-124 | 13 |
| Codebase audit fixes | `2026-10-17-codebase-audit` | R-125 to R-151 (less R-148) | 26 |
| Split audit fixes | `2026-10-18 split audit (O-001 to O-015)` | R-157 to R-169 | 13 |
| **Total** | | | **158** |

Grouped more coarsely: import in all its forms (CSV kinds, routine order, Google Sheet, multi-machine rows, one-tap run) accounts for 37 rows; data safety (check plus repairs) for 18; locked history for 19; the two audits for 39.

### What each theme fixed, in one line

- **Export and backup (R-001 to R-004).** Backups keep cardio and stretching results and the audit log; a v1 backup still imports; re-import doesn't duplicate audit events. Pinned by `ExportCompletenessTests`.
- **Guided timers (R-005 to R-012).** The guided timer only advances the sheet it finished; steppers lock during a run; a deleted machine can't be switched to (R-012, the only pinned row in the group).
- **Workout tab (R-013 to R-016).** A deleted workout isn't auto-started again; timers stop when the live workout disappears; a workout running past midnight stays live. All view code, no pins.
- **CSV kind import (R-017 to R-024).** Stretch rows reject set columns; a routine row's kind must match the library; effort and intensity together is an error.
- **Data Safety Check and repairs (R-025 to R-045).** Restores without an audit log pass; "Finish Workout" on a locked workout gives it its real status at the original lock time; fixes lock finished-but-unlocked workouts first; launch cleanups run once per cleanup version (R-043); the crash-prone Data Hub screen stays deleted (R-044).
- **Discarded workouts and demo separation (R-046 to R-055).** Empty unfinished workouts from an earlier day are purged at launch, today's are kept; the purge never deletes a workout with anything done; the Data Safety Check runs only around imports and backups (R-055).
- **Exercise structure and vary by set (R-056 to R-069, R-075 to R-081).** Exercises sharing one machine each get a copy; Edit Workout doesn't double per-side sets; a workout that did different sets turns Vary by set on so the next save doesn't flatten them.
- **Routine order and Google Sheet imports (R-070 to R-074, R-082 to R-089, R-109 to R-124).** Tabs download by gid; errors name tab and row; a sheet run with any problem changes nothing (dry run in a scratch context, R-118); routine re-import compares structure only so unchanged routines aren't forked (R-112).
- **Locked-workout immutability (R-090 to R-108).** A locked workout can never be reopened (R-090); restore adds child rows only under workouts it created (R-093); a real workout on a demo routine survives demo cleanup (R-095); the distance unit is frozen at lock (R-099); no build wipes the store on open failure, only `--reset-store` in Debug does (R-102); library sync forks a new routine version when a workout used the current one (R-103).
- **Codebase audit fixes (R-125 to R-151).** See the 2026-10-17 summary below.
- **Split audit fixes (R-157 to R-169).** See the 2026-10-18 summary below.

### Known gaps the registry records

- **Unpinned guards.** "The locked-session guards in `WorkoutRepository` `completeSet`, `uncompleteSet`, `editActual`, `markExerciseComplete` and `unmarkExerciseComplete` have no test. They call `assertionFailure`, which stops a Debug test run, so they can't be tested as written."
- **R-125** (the current build opens a store made by commit `1624f8f`) has no on-disk fixture test; it was hand-checked on 2026-10-18 on a throwaway simulator.
- Rows with `none (view code)` in the Pinning test column (R-159, R-160, R-162, part of R-166) were read but not driven in the simulator.

## Audit history

Every file in `_reports/`, by date. Descriptions are each report's own first heading, with its first line where the heading isn't self-explanatory.

| Date | File | What it is |
|---|---|---|
| 2026-09-08 | `2026-09-08-export-data-loss.md` | "Backup export drops cardio/stretching results and the audit log" (scope: `ExportImportService.swift`) |
| 2026-10-07 | `2026-10-07-guided-timers-multi-machine-review.md` | "Review: guided timers, multi-machine exercises, Today/Settings changes" by the `swift-reviewer` subagent |
| 2026-10-07 | `2026-10-07-progress-analysis-brief.md` | "Brief: Progress & analysis": a proposed Progress tab answering four questions from workout history (not built) |
| 2026-10-08 | `2026-10-08-workout-tab-review.md` | "Workout tab (inline workout) – code review": the Today tab becoming the Workout tab |
| 2026-10-16 | `2026-10-16-csv-kind-import-review.md` | "CSV kind import: review findings" |
| 2026-10-16 | `2026-10-16-data-safety-check-review.md` | "Data Safety Check review": checks 1, 5, 6 revised, 7 to 11 added; `runAll()` confirmed read-only |
| 2026-10-16 | `2026-10-16-data-safety-repairs-review.md` | "Data Safety repairs review": badges, action/info split, auto-repair, per-record fixes; 119/119 tests after fixes |
| 2026-10-16 | `2026-10-16-discard-and-demo-separation-review.md` | "Discard abandoned workouts + demo/user separation review"; 135/135 tests after fixes |
| 2026-10-16 | `2026-10-16-exercise-structure-review.md` | "Exercise structure (stages 1–5) review"; 175/175 tests after fixes |
| 2026-10-16 | `2026-10-16-google-sheet-import-review.md` | "Google Sheet import: review and fixes" |
| 2026-10-16 | `2026-10-16-locked-workout-immutability-audit.md` | "Locked-workout immutability audit" by `ios-codebase-auditor` |
| 2026-10-16 | `2026-10-16-multi-machine-sheet-import-review.md` | "Multi-machine sheet import (^ rows) – review"; verdict PASS with items |
| 2026-10-16 | `2026-10-16-routine-order-import-review.md` | "Routine CSV order and sections: review findings" |
| 2026-10-16 | `2026-10-16-vary-by-set-review.md` | "Vary by set – review"; 187/187 tests after fixes |
| 2026-10-17 | `2026-10-17-agent-benchmarks.md` | "Agent benchmarks: swift-reviewer, plus making dead-code-finder the only dead-code owner"; 66 runs, $8.09 |
| 2026-10-17 | `2026-10-17-agent-drift-review.md` | "Agent drift and consistency review": the agent definitions checked against the code and 14 reports |
| 2026-10-17 | `2026-10-17-audit-consistency-3runs.md` | "Three-run audit consistency check": auditor and dead-code-finder each run 3 times |
| 2026-10-17 | `2026-10-17-codebase-audit.md` | "Codebase audit": the whole working tree, summarised below |
| 2026-10-17 | `2026-10-17-figma-component-audit.md` | "Figma component audit: Sets – App Screens": 53 local components and their instances per page |
| 2026-10-17 | `2026-10-17-google-sheet-one-tap-import-review.md` | "One-tap Google Sheet import – review" |
| 2026-10-17 | `2026-10-17-split-audit-interim.md` | "Split vs. broad audit: interim results"; superseded by the 2026-10-18 report |
| 2026-10-18 | `2026-10-18-agent-evaluation.md` | "Agent evaluation: ios-codebase-auditor and ios-codebase-refactorer"; validity, routing and later benchmark runs |
| 2026-10-18 | `2026-10-18-regression-check.md` | "Regression check (after the split-audit fixes)": 305/305 tests, NEEDS-WORK because R-151 was incomplete |
| 2026-10-18 | `2026-10-18-regression-reviewer.md` | "Regression reviewer: built, benchmarked, first run" |
| 2026-10-18 | `2026-10-18-split-audit-fixes.md` | "Split audit: fixes", summarised below |
| 2026-10-18 | `2026-10-18-split-vs-broad-audit.md` | "Split vs. broad audit, three rounds", summarised below |
| (living) | `regression-registry.md` | "Regression registry": the source of the tables above |

### 2026-10-17 codebase audit

`_reports/2026-10-17-codebase-audit.md`. Two read-only agents (`ios-codebase-auditor` and `dead-code-finder`) audited the uncommitted working tree after `1624f8f` (about 110 files) with 288 tests passing. Health verdict: "needs targeted cleanup"; the core design (versioned routines, snapshot sessions, lock guards, append-only corrections) was judged sound. Five high-priority findings: whether the build opens a store from `1624f8f` (H1), a one-tap debug erase (H2), stranded unfinished workouts that reconcile kept rewriting (H3), set reconcile assuming completed sets are a leading prefix (H4), and demo cleanup hard-deleting unfinished real workouts on demo routines (H5). Six medium items were mostly hot-path performance (timer observation in tab roots, photo fetches in `body`, O(N²) restore). The same day the user asked to "fix all": H1 was verified on a fresh simulator (no V2 schema needed), everything else was fixed, dead views removed, and the suite grew to 294. Two `swift-reviewer` passes caught six and then three problems in the fixes, including one edit that had silently not been applied. Nothing was committed until `727c3ae` on 2026-10-18.

### 2026-10-18 split-vs-broad audit

`_reports/2026-10-18-split-vs-broad-audit.md`. The same working tree was audited two ways, three times each: one broad `ios-codebase-auditor` run, versus four area runs (history and data integrity; user flows and state; performance; config and build) followed by a boundary run. Broad runs confirmed 25 / 26 / 29 findings at about 400k tokens and 15 minutes; a split round confirmed about 85 to 90 at about 1.2M tokens and 22 minutes. Every serious finding was found in all three split rounds, while the broad runs found most of them in 0 or 1 round; nothing P0 to P2 was found only by broad runs. The combined verified list had one P0 (a distance-only workout locked as "In Progress"), six P1s (restore re-attaching deleted sections, Calendar ▸ Edit routine soft-deleting other recurring rules, "delete this and future" ending every rule, no delete confirmation, demo cleanup erasing kept workouts' audit events, `project.yml` drift) and five P2s. Recommendation: use split plus boundary for a full audit, one round for routine audits, two or three before risky work. This became the `splitaudit` rule described on [[Testing and Verification]].

### 2026-10-18 split-audit fixes

`_reports/2026-10-18-split-audit-fixes.md`. Twelve of the verified items (O-001 to O-009, O-011, O-013, O-015) were fixed and became registry rows R-157 to R-168; each tested fix was undone in turn to confirm its test failed. `swift-reviewer` found four problems in the first pass, including a P0 where the Schedule sheet's discard was attached to the Form and would have deleted a routine while it was being edited; all four were fixed. The full suite ran 305/305 and `regression-reviewer` passed, also opening a `1624f8f` store in the current build. Two items needed a decision: O-012 (CSV `setK` overwritten by library sync) was accepted as A-004, and O-014 (Dark Mode) was resolved by locking the app to Light appearance (R-169, `INFOPLIST_KEY_UIUserInterfaceStyle: Light` in `project.yml`). O-010, O-016 and O-017 were left open. The later run recorded in the registry's "Last full run" line is 307/307.

## Data-safety policy

The rules every audit above protects, as `README.md` states them in "Protecting trust in the data":

| Product principle | System behavior |
|---|---|
| Completed sessions should not change | Completed sessions are locked |
| Routine edits should affect the future | Edits create new routine versions |
| History should reflect what was planned then | Sessions retain independent snapshots |
| Corrections should be transparent | Corrections are append-only |
| Removing something should not destroy history | User-facing deletion is soft deletion |
| App upgrades should not erase activity | Persistence uses explicit versioned migrations |
| Demo content should never contaminate real history | Demo-origin data remains identifiable |

`README.md` adds: "The point is not simply data integrity. It is product trust." `regression-reviewer` checks each of these rules on every run (Phase 3 of `.claude/agents/regression-reviewer.md`). Where they live in the code is covered on [[Routine Versioning and Immutability]], [[Persistence and Migrations]] and [[Demo Data and Data Safety]].

## Related pages

- [[Testing and Verification]]: the registry process, the agents, and `splitaudit`.
- [[Change History]]: the commits that carried these fixes.
- [[Import and Export]]: the import and backup behaviours many rows pin.


## 2026-10-19 close-out

Commit dcc1f53 closed the documentation-vs-code discrepancies the first version of this wiki surfaced (see [[Wiki Maintenance]]). Two rows were added to the registry:

- **R-170** — library sync neither compares nor rewrites a routine row's legacy rest and never forks a version for it; workout snapshots copy the row's rest and ignore `Exercise.defaultRest`. Pinned by `ImmutabilityAndVersioningTests › test18b_syncLeavesRoutineRowRestAlone` and `› test18_perSetPlannedSnapshot`.
- **R-171** — the exercise editor's setting pick list is the same 0…15 range as the in-workout pickers and the CSV importers. Pinned by `MultiMachineAndGuidedTests › testSettingValuesStartAtZero`.

A-004 was reworded (above). O-010, O-016 and O-017 are unchanged.