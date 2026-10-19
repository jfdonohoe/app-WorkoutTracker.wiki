Sets ships with a demo gym (two routines, their exercises and machines, two schedules and two past workouts) so the app is usable before the user has data of their own. Every demo record is tagged `.seedDemo` for life, which is what lets **Delete Demo Data** remove all of it without touching anything the user made. The same tagging, plus locking, versioning and append-only corrections, is verified by the **Data Safety Check**, a read-only set of twelve checks that runs after every import and export and offers repairs for what it finds. This page describes both from `main` at `61d4b44` (2026-10-19); the records involved are in [[Data Model]], and the import paths that trigger the check are in [[Import and Export]].

## The data-safety principles as numbered in code

There is no single file that lists the principles; they are referenced by number in comments across `Models/` and `Persistence/`. Searching `principle #` finds these (the wording below is taken from the comment at each citation):

| # | Principle as stated in code | Cited at |
|---|---|---|
| 1 | Finishing locks the session permanently | `WorkoutTracker/Views/WorkoutComponents.swift:267` |
| 2 | Past workouts reference a routine version by id; "we never mutate a version that a recorded session points to" | `WorkoutTracker/Models/Routine.swift:8-11`, `WorkoutTracker/Persistence/RoutineRepository.swift:10-12` |
| 3 | Routines are versioned: a stable identity whose content lives in immutable `RoutineVersion` snapshots | `WorkoutTracker/Models/Routine.swift:5-6` |
| 4 | Catalog deletes are soft (`deletedAt`); catalog records are never hard-deleted from the UI so history keeps resolving | `WorkoutTracker/Models/Catalog.swift:9-12`, `WorkoutTracker/Persistence/RoutineRepository.swift:12-13`, `WorkoutTracker/Views/SetBuilderSheet.swift:286` |
| 5 | Corrections are append-only `WorkoutCorrectionEvent`s layered over the original, which is never overwritten | `WorkoutTracker/Persistence/CorrectionService.swift:5-8`, `WorkoutTracker/Models/Events.swift:7`, `WorkoutTracker/Persistence/WorkoutRepository.swift:12`, `WorkoutTracker/Views/WorkoutHistoryDetailView.swift:7` |
| 6 / 7 | Always cited together: a record's `source` is set once and never flipped, so Delete Demo Data is correct even for edited demo records, and user records are never touched by demo cleanup | `WorkoutTracker/Models/Enums.swift:14-18`, `WorkoutTracker/Models/Catalog.swift:13-15`, `WorkoutTracker/Persistence/DemoDataManager.swift:5`, `WorkoutTracker/Views/DemoDataView.swift:7` |
| 8 | Migration safety: an explicit `VersionedSchema` and migration plan; a store that fails to open is fatal and loud rather than deleted | `WorkoutTracker/Persistence/Schema.swift:7-12`, `WorkoutTracker/Persistence/AppContainer.swift:19-22`, `:49` |

No comment distinguishes #6 from #7; they are never cited separately. The README's "Protecting trust in the data" table (`README.md:131-139`) covers the same ground in prose without numbers.

## Demo data

### What is seeded

`SeedDataService.seed()` (`WorkoutTracker/Services/SeedDataService.swift:80-112`) does three things:

1. Restores `Resources/DemoData.json` through `ExportImportService.restore(_, logImport: false)` (`:83-87`). The bundled file is a formatVersion 4 backup exported 2026-10-07 containing 2 routines (`Strength Workout A (Weeks 1-6)`, `Strength Workout B (Weeks 1-6)`), 2 versions, 6 sections, 38 routine exercises, 33 planned sets, 25 exercises, 23 default sets, 14 machines and 18 setting definitions; it has no sessions, schedules, locations or corrections, and every record is already `"source": "seedDemo"` (`WorkoutTracker/Resources/DemoData.json`, counted at `61d4b44`). `loadDemoDefinitions` replaces every UUID in the file with a fresh one, consistently, so demo records never share ids with the real backup they came from and a later restore of that backup is not skipped as "already exists" (`:116-135`).
2. Adds two weekly `ScheduleRule`s with `source: .seedDemo`: routine A on Monday, routine B on Thursday, starting 30 days ago (`:95-104`). Which routine is "A" is decided by sorting the file's routines by name (`:89-93`).
3. Seeds two finished sessions through the normal `WorkoutRepository` path: routine A 7 days ago with every strength set completed, routine B 4 days ago with half the sets done (a partial), each started, logged and finished at the same instant (`:106-108`, `:137-153`).

Finally it saves and clears `userDeletedDemoKey` (`:110-111`). `WorkoutTrackerTests/DemoExportImportTests.swift` `test13b_demoSeedsBundledDefinitions` and `WorkoutTrackerTests/BackupV4Tests.swift` `testDemoDataArrivesInTheNewStructure` pin the seed; `WorkoutTrackerTests/DataSafetyCheckTests.swift` `testSeededDemoDataPassesEveryCheck` pins that it passes the check below.

### How demo records are marked

`DataSource` has two cases, `user` and `seedDemo` (`Enums.swift:19-22`). The rule is on the enum: "once a record is created as `.seedDemo` it stays `.seedDemo` for life, even after the user edits it" (`:14-18`). Records that inherit lineage take their parent's source: a routine version shares its routine's, a session takes its routine's, and a correction its session's (that is what check 6 below verifies, `WorkoutTracker/Services/DataIntegrityService.swift:217-221`). A schedule made for a demo routine is demo too (`WorkoutTracker/Services/SheetScheduleImporter.swift:147`; `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift` `testScheduleForDemoRoutineIsDemoAndGoesWithIt`), and a copy of a demo routine stays demo (`testCopyOfDemoRoutineStaysDemo`). The exercise picker only offers exercises of the same source as the routine or workout being edited, so demo and user data cannot be mixed in the app (`testPickerOffersOnlyExercisesOfTheSameSource`; `DataIntegrityService.swift:374-377`).

### Launch policy

`SeedDataService.reconcileDemoData()` runs on every launch (`WorkoutTracker/App/WorkoutTrackerApp.swift:45`) and is driven by three `UserDefaults` keys (`SeedDataService.swift:35-44`):

| Key | Meaning |
|---|---|
| `com.workouttracker.hasGraduatedFromDemo` | Permanent once set: the user has real data, so demo data must never reappear on its own |
| `com.workouttracker.userDeletedDemoManually` | The user tapped Delete Demo Data before graduating; no automatic reseed until they reseed explicitly. Cleared by `seed()` |
| `com.workouttracker.demoAutoSeedDisabled` | The "Add demo data on launch" toggle is off; survives app updates, resets only if the app is deleted |

The sequence (`:49-66`): if already graduated, return. If `hasExistingUserData()` — at least one non-deleted `.user` routine or session (`:70-78`) — set the graduation flag and, if demo data exists, delete it. Otherwise, if no demo data exists and neither the manual-delete nor the auto-seed-disabled flag is set, seed. The toggle is tested by `WorkoutTrackerTests/MultiMachineAndGuidedTests.swift` `testDemoAutoSeedOptOut`.

### The Demo Data screen

Settings › Testing › Demo Data opens `DemoDataView` (`SettingsView.swift:63-66`, `WorkoutTracker/Views/DemoDataView.swift`). It shows:

- **Add demo data on launch** toggle, bound inverted to `autoSeedDisabledKey` (`:21-37`), with a footer that changes with the state.
- **Demo data present**: counts of `.seedDemo` routines and sessions; **Your data (kept)**: counts of `.user` routines and sessions (`:16-19`, `:38-45`). The counts include soft-deleted records because the queries filter on `sourceRaw` only.
- **Delete Demo Data**, disabled when both demo counts are zero, behind a confirmation dialog whose message is "This cannot be undone, but it only removes demo-originated data." (`:47-58`). The result line reads "Deleted N demo record group(s)." (`:104-108`).
- **Re-seed demo data**, enabled only when no demo routines or sessions exist; it calls `seed()` directly (`:60-66`).
- Footer: "Deletes everything that started as demo data, including demo records you edited. Your own workouts are never touched, and neither are workouts you finished or stopped on a demo routine: they become yours." (`:71`).
- In Debug builds only, a **DEV: Erase ALL data & reseed** section (see Developer tools).

### What Delete Demo Data removes, and what it never touches

`DemoDataManager.deleteAllDemoData()` (`WorkoutTracker/Persistence/DemoDataManager.swift:40-57`):

1. First calls `keepRealWorkouts()` (`:66-91`). Any non-deleted `.seedDemo` session that is either a real locked workout or still unlocked is re-tagged `.user`, together with its corrections (matched by `workoutSessionId`, not only the relationship) and its audit events (matched by the session's, its exercises', its sets' and its corrections' target ids). "Real" means locked with something done and, when both `startedAt` and `endedAt` exist, `endedAt != startedAt` — a seeded workout is started and finished at one instant (`:93-99`). An unfinished one is the user's because the seed only makes finished workouts (`:60-63`). A `demo.keptWorkouts` audit event records the count (`:86-89`). Pinned by `WorkoutTrackerTests/LockedHistoryTests.swift` `testDemoCleanupKeepsRealWorkoutsOnDemoRoutines` and `testWorkoutMissingATimeIsReal`.
2. Hard-deletes every top-level record whose `source == .seedDemo`, in this order: `WorkoutSession`, `Routine`, `Exercise`, `Machine`, `GymLocation`, `ScheduleRule`, `WorkoutCorrectionEvent`, `AuditEvent` (`:43-51`, `isDemo` at `:116-128`). Children — versions, sections, routine exercises, planned sets, session exercises, sets, machine settings, setting definitions, default sets — go with their parents through cascade delete rules (`:37-38`).
3. Logs `demo.deleted` with `source: .user` and sets `userDeletedDemoKey` (`:53-55`).

It never touches a `.user` record of any type, and it does not look at `deletedAt`: soft-deleted demo records are removed too. `WorkoutTrackerTests/DemoExportImportTests.swift` `test13_demoDeletionRemovesDemo` and `test14_userDataRemainsAfterDemoDeletion` are the README's "deleting demo content does not remove user data" (`README.md:264`). `hasDemoData()` counts only demo routines and sessions (`:28-34`), so stray demo exercises or machines without a routine do not count as "demo data present"; `pruneExercisesMissingFromLibrary` clears any routine entries left pointing at a removed demo exercise at the next launch (`DataIntegrityService.swift:250-252`).

## Data Safety Check

### When it runs

`DataIntegrityService` "never mutates data — it only reports" (`DataIntegrityService.swift:5-10`). Its problems "can only arrive with imported data", so the check has no entry in Settings: `DataSafetyCheckView` is presented only by `ImportExportView` as a sheet, after a backup import, a routines or exercises CSV import, a Google Sheet import, or a backup export, and only when at least one check `needsAttention` — failed with severity `.action` (`ImportExportView.swift:245-253`, `:240-242`; `IntegrityCheck.needsAttention`, `DataIntegrityService.swift:37`). Info-severity failures never open it (`:17-19`; `WorkoutTrackerTests/DataSafetyRepairTests.swift` `testInfoChecksDoNotNeedAttention`). A backup restore has already run `DataSafetyRepair.autoRepair()` before the check (`ExportImportService.swift:490`), so what the sheet shows after a restore is only what needs a decision.

### The screen

`WorkoutTracker/Views/DataSafetyCheckView.swift` lists a headline ("N checks need attention", "All clear · N notes" or "All integrity checks passing", `:79-86`) with the occasion text under it, then one section per check, sorted needing-attention first, then notes, then passing (`:175-186`). Each row has a status icon (green check, grey exclamation for an info note, red cross), the check's detail line and an info button that explains the check's `purpose` (`:88-112`, `:189-215`). A failing check shows its `guidance`, a single green **Fix** button when the check is `autoFixable` (`:119-134`), and for each record involved the fixes that apply as capsule buttons (`:135-160`). Destructive fixes (`deleteWorkout`, `removeExerciseEverywhere`, `removeMachineEverywhere`, `deleteRoutine`, `DataIntegrityService.swift:74-80`) ask first: "This can't be undone in the app. Consider exporting a backup first (Settings › Import / Export)." (`:66-74`). Every fix saves and re-runs the checks (`:165-173`); a toolbar button re-runs them on demand (`:61-63`).

### The checks

Twelve checks in `runAll()` (`DataIntegrityService.swift:89-440`). The numbers are the code's own comment numbers; in source, check 12 is written before check 11 (`:374`, `:416`), so the screen's "stable" order has Demo-separation before Audit-log.

| # | Check (title) | What it detects | Repair offered | What the repair modifies |
|---|---|---|---|---|
| 1 | Recorded sessions are locked (`:105-121`) | Sessions with `completedAt` set but `lockedAt == nil`. "Recorded" means finished; an in-progress `.partial` workout is rightly unlocked | **Fix** (auto) | Sets `lockedAt = completedAt` on each (`lockFinishedWorkouts`, `:563-570`). Runs before every other repair so cascades skip locked history |
| 2 | Recorded sessions have snapshot data (`:123-132`) | Finished, non-deleted sessions with no `exercises` | Delete Workout | `WorkoutRepository.softDeleteSession` — a soft delete |
| 3 | Session → routine version references are valid (`:134-147`) | `routineVersionId` pointing at a version that no longer exists | none (info) | nothing; "history is drawn from each session's own snapshot" |
| 4 | Snapshot sets have valid planned values (`:149-164`) | Sets in finished sessions with negative `plannedReps` or `plannedWeight`, fetched by predicate | none | nothing; "The app can't rebuild these values" — restore a backup |
| 5 | Corrections preserve originals (`:165-215`) | Corrections missing `field`/`targetEntity`; pointing at a deleted session or set; or whose `previousValue` no longer equals the set's stored `actualWeight`/`actualReps` while the session has stayed locked since the correction | none | nothing; the original is shown so the user can restore a backup. `testOverwrittenOriginalFails`, `testReopenedCorrectedWorkoutRelogIsNotOverwrite` |
| 6 | Demo/user source markers are intact (`:217-245`) | Any `sourceRaw` outside `user`/`seedDemo` on ten record types; a version whose source differs from its routine's; a correction whose source differs from its session's | **Fix** (auto) | Unknown markers become `.user` ("keeping a record is safer than letting Delete Demo Data remove it"); versions and corrections take their parent's source (`:522-541`). Touches old versions too |
| 7 | Routines use only library exercises (`:247-302`) | Active routine versions, and unlocked in-progress workouts, planning an exercise that is soft-deleted or missing. An exercise with work logged in an open workout is excluded | Restore to Library (if soft-deleted) · Remove from Routines | Restore: clears `deletedAt` on the exercise (`:595-597`). Remove: `RoutineRepository.removeExerciseFromAllRoutines` (active versions only, via `editRoutine`, which forks a new version when a workout references it, `RoutineRepository.swift:183-193`, `:298-319`) plus `WorkoutRepository.removeExerciseFromActiveSessions` (unlocked workouts, exercises without work done, `WorkoutRepository.swift:574-596`) |
| 8 | Each routine has one active version (`:304-321`) | Live routines whose `isActive` count is not exactly 1 | **Fix** (auto) when some routine has versions · Delete Routine for a routine with none | Fix sets `isActive` to match `Routine.activeVersion` — the newest active version, else the newest (`Routine.swift:39-44`; `:543-551`); this flips flags on old versions. Delete: `RoutineRepository.softDelete` |
| 9 | Machine references are valid (`:323-351`) | Library exercises' `machineIds`, active routine plans' `machineId` and open workouts' `machineId` pointing at a deleted or missing machine | Restore Machine (if soft-deleted) · Remove Machine | Restore: clears `deletedAt`. Remove (`removeMachineEverywhere`, `:619-661`): drops the id from every exercise (soft-deleted ones too) and deletes that machine's default-set rows; repoints active-version routine exercises and unlocked session exercises to the exercise's remaining primary machine or none, dropping definition-backed session settings when none; then `CatalogSyncService.reconcileExercise` on every touched exercise |
| 10 | Workouts in progress are consistent (`:353-372`) | Unfinished sessions that are locked, marked `.abandoned` while unlocked, or started without `startedAt` | Finish Workout or Delete Workout (when nothing done) · Resume Workout · Use Created Time | Finish: unlocks, calls `finishWorkout(now: lockedAt)`, which re-locks at the original time (`:581-587`). Resume: `WorkoutRepository.reopen`, which refuses a locked session (`WorkoutRepository.swift:392-398`; `testResumeNeverUnlocksALockedWorkout`). Use Created Time: `startedAt = createdAt` |
| 12 | Demo and your data are separate (`:374-414`) | A routine's active version using an exercise of the other source; an exercise using a machine of the other source; an in-progress workout using an exercise of the other source | none | nothing; guidance is to replace the demo exercise in the routine, then delete demo data |
| 11 | Audit log is intact (`:416-437`) | Events with empty `type`/`entityName`; events dated more than 300 s in the future; finished workouts the log knows but without a `session.finished` event | none (info) | nothing; "gaps usually come from restoring an older backup" |

Every applied fix and every auto-repair that changed something is logged as a `data.repaired` audit event (`:553-557`, `:612-613`; `testEveryFixIsLogged`, `testAutoRepairIsRepeatableAndLoggedOnce`).

### The fix buttons

`IntegrityFix` (`DataIntegrityService.swift:49-81`) is the full set of per-record repairs. Each carries the id of one record; `label` is the button text and `isDestructive` decides whether the confirmation dialog appears first.

| Case | Button | Destructive (asks first) | Offered by check |
|---|---|---|---|
| `deleteWorkout` | Delete Workout | yes | 2; 10 when nothing was logged (`closeFix`, `:452-455`) |
| `finishWorkout` | Finish Workout | no | 10, when something was logged |
| `resumeWorkout` | Resume Workout | no | 10 (abandoned-but-open only, `openFixes`, `:448-450`) |
| `setStartTime` | Use Created Time | no | 10 |
| `restoreExercise` | Restore to Library | no | 7, when the exercise is soft-deleted rather than missing |
| `removeExerciseEverywhere` | Remove from Routines | yes | 7 |
| `restoreMachine` | Restore Machine | no | 9, when the machine is soft-deleted rather than missing |
| `removeMachineEverywhere` | Remove Machine | yes | 9 |
| `deleteRoutine` | Delete Routine | yes | 8, for a routine with no versions |

A workout that fails check 10 twice (for example locked and missing a start time) gets two issue rows with distinct ids, so each button acts on the right row (`:462-466`; `testWorkoutWithTwoProblemsHasUniqueIssueIds`). `apply` always runs `lockFinishedWorkouts()` first (`:575`), so no fix can cascade into a finished workout that happened to be unlocked (`testFixesLeaveFinishedUnlockedWorkoutAlone`).

### Records that carry a source marker

Check 6 and the auto-repair cover the ten types that conform to `SourceTagged` (`:491-503`): `WorkoutSession`, `RoutineVersion`, `Routine`, `Exercise`, `Machine`, `MachineSettingDefinition`, `GymLocation`, `ScheduleRule`, `WorkoutCorrectionEvent`, `AuditEvent`. Delete Demo Data's `isDemo` lists eight (`DemoDataManager.swift:116-128`): the same minus `RoutineVersion` and `MachineSettingDefinition`, which are removed by cascade from their routine or machine. A version or setting definition whose source disagrees with its parent is therefore what check 6 exists to catch: left unrepaired, Delete Demo Data would follow the parent and ignore the child's own tag.

### Auto-repair

`DataSafetyRepair.autoRepair()` (`:517-558`) carries out checks 1, 6 and 8 — "the repairs that need no decision". It runs after every backup restore (`ExportImportService.swift:490`) and from the screen's **Fix** button. It does **not** run at launch: `WorkoutTrackerApp.swift:46-48` says "The Data Safety repairs run on import only — the only way those problems can arrive", and the launch sequence (`:44-59`) calls only `reconcileDemoData`, `runOneTimeCleanupsIfNeeded`, `ExerciseStructureMigration.run`, `purgeDiscardedWorkouts` and `freezeDistanceUnits`. `testAutoRepairFixesLockSourcesAndActiveVersions` pins all three repairs.

### Which repairs touch old routine versions

- **Check 6 auto-fix** rewrites `sourceRaw` on every version whose source differs from its routine's, active or not (`:533-535`).
- **Check 8 auto-fix** sets `isActive` on every version of an affected routine (`:545-551`); old versions can be deactivated, but their content is not changed.
- **Remove from Routines** (check 7) and **Remove Machine** (check 9) only edit a routine's *active* version, and `editRoutine` forks a new version instead when a workout was started from it (`RoutineRepository.swift:183-193`, `:303-306`; `DataIntegrityService.swift:639-644`).
- The launch cleanup `CatalogSyncService.removeDuplicatePlannedSets` deletes duplicate planned-set rows on every `RoutineExercise`, including old versions, but leaves sessions alone (`CatalogSyncService.swift:274-298`; `WorkoutTrackerTests/DuplicatePlannedSetTests.swift` `testCleansOldVersionAndLeavesHistoryAlone`).
- Nothing in `DataSafetyRepair` touches a locked session's content. Corrections (check 5) and bad planned values (check 4) are reported only.

### Launch-time cleanups (not part of the check)

`CatalogSyncService.runOneTimeCleanupsIfNeeded` runs `pruneExercisesMissingFromLibrary` and `removeDuplicatePlannedSets` once per `cleanupVersion` (currently 1, key `com.workouttracker.dataCleanupVersion`, `CatalogSyncService.swift:303-318`), because they read most of the store (~165 ms on 30 workouts, `:306-310`). Every import still runs both (`ExportImportService.swift:477-480`). `WorkoutTrackerTests/LaunchCleanupTests.swift` `testCleanupsRunOnceThenSkip` and `testCleanupsRunAgainAfterVersionBump` pin the gating.

### Tests

`WorkoutTrackerTests/DataSafetyCheckTests.swift` has one or more tests per check, for example `testCompletedButUnlockedSessionFails` (1), `testUnknownSourceOnLibraryRecordFails`, `testVersionWithDifferentSourceFromRoutineFails`, `testCorrectionWithDifferentSourceFromSessionFails` (6), `testRoutineWithDeletedExerciseFails`, `testFinishedWorkoutWithDeletedExerciseIsHistoryNotAFailure`, `testExerciseWithLoggedWorkInAnOpenWorkoutPassesLibraryCheck` (7), `testRoutineWithTwoActiveVersionsFails`, `testRoutineWithNoActiveVersionFails` (8), `testDeletedMachineStillReferencedFails` (9), `testLockedUnfinishedWorkoutFails`, `testStartedWorkoutWithoutStartTimeFails` (10), `testFinishedWorkoutMissingFromAuditLogFails`, `testFutureDatedAuditEventFails`, `testRestoreWithoutAuditLogPasses` (11). `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift` `testSeparationCheckFlagsUserRoutineUsingDemoExercise` and `testSeparationCheckFlagsExerciseUsingOtherSourcesMachine` cover check 12. `WorkoutTrackerTests/DataSafetyRepairTests.swift` covers every `IntegrityFix` (`testDeleteWorkoutWithoutSnapshot`, `testFinishLockedUnfinishedWorkout`, `testSetMissingStartTime`, `testRestoreDeletedExerciseToLibrary`, `testRemoveDeletedExerciseFromRoutines`, `testRestoreDeletedMachine`, `testRemoveDeletedMachineEverywhere`, `testRemoveMachineDropsItsDefaultSetsAndOpenSettings`, `testRoutineWithNoVersionsOffersDelete`, `testStuckEmptyWorkoutOffersDelete`).

## Audit events these features write

`Audit.log` (`WorkoutTracker/Persistence/RoutineRepository.swift:328-339`) inserts an `AuditEvent` with a `type`, an `entity` name, an optional `entityId`, a `summary` and a `source` that defaults to `.user`. The events written by the code on this page and by the importers:

| `type` | `entity` | Written by | Source |
|---|---|---|---|
| `demo.deleted` | `*` | `DemoDataManager.deleteAllDemoData` (`DemoDataManager.swift:53-54`) | `.user` |
| `demo.keptWorkouts` | `WorkoutSession` | `DemoDataManager.keepRealWorkouts`, only when it kept at least one (`:86-89`) | `.user` |
| `data.repaired` | `*` | `DataSafetyRepair.autoRepair` when anything changed (`DataIntegrityService.swift:553-557`) and every `apply` (`:612-613`) | `.user` (default) |
| `data.repaired` | `RoutinePlannedSet` | `CatalogSyncService.removeDuplicatePlannedSets` when rows were removed (`CatalogSyncService.swift:293-296`) | `.user` (default) |
| `session.discarded` | `WorkoutSession` | `WorkoutRepository.finishWorkout` for a workout with nothing done (`WorkoutRepository.swift:286-289`) | the session's |
| `import.performed` | `*` | `ExportImportService.restore` with `logImport: true` (`ExportImportService.swift:492-494`) | `.user` |
| `import.csv` | `Exercise` / `Routine` | `CSVExerciseImporter.importText` (`CSVExerciseImporter.swift:421-422`), `CSVRoutineImporter.importText` (`CSVRoutineImporter.swift:607-608`) | `.user` |
| `import.sheet` | `ScheduleRule` | `SheetScheduleImporter.importText` (`SheetScheduleImporter.swift:152-154`) | `.user` |

Demo seeding passes `logImport: false` and `ExerciseStructureMigration.run(log: false)` so that no `.user` event is created by the seed and survives Delete Demo Data (`ExportImportService.swift:486-490`; `WorkoutTrackerTests/LaunchCleanupTests.swift` `testDemoSeedingLogsNoRepairs`). Check 11 reads `session.finished` events to know which finished workouts the log covers (`DataIntegrityService.swift:98-103`, `:424-427`); those are written by `WorkoutRepository.finishWorkout` for workouts that are kept (`WorkoutRepository.swift:296`).

## Developer tools

`WorkoutTracker/Persistence/DevTools.swift` is wrapped in `#if DEBUG` in its entirety, "so none of it ships in a Release/App Store build — there is no way to trigger a full wipe in production" (`:5-7`, `:13`). It is user-reachable in Debug builds only, from the **Developer (debug builds only)** section at the bottom of the Demo Data screen (`DemoDataView.swift:74-95`): **DEV: Erase ALL data & reseed** asks for confirmation ("Every workout, routine, exercise, correction and log on this device is deleted, including your own history…") and then calls `DevTools.resetAndReseed`, which deletes every record of every model type with `context.delete(model:)` — seventeen types, children first — saves, and calls `SeedDataService.seed()` (`DevTools.swift:20-47`). The footer notes it "is compiled out of release builds" (`:93`). Separately, `AppContainer` accepts a `--reset-store` launch argument in DEBUG only (`AppContainer.swift:21-22`).

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **"Run at launch" vs. launch code.** `DataSafetyRepair.autoRepair`'s doc comment says it is "Run at launch, after every import, and from the check screen's Fix button" (`DataIntegrityService.swift:513-515`). The launch sequence in `WorkoutTrackerApp.swift:44-59` does not call it, and the comment there says the opposite: "The Data Safety repairs run on import only" (`:46-48`). The code matches the app-level comment; the service comment is stale.
2. **Check numbering.** The checks are numbered 1–12 in comments, but check 12 (Demo and your data are separate) is written before check 11 (Audit log is intact) (`DataIntegrityService.swift:374`, `:416`), so the on-screen order among equally-ranked checks is 1–10, 12, 11.
3. **"Screen 11" / README scope.** `DataSafetyCheckView.swift:5` calls itself "Screen 11" and README lists "Data Safety Check" among the MVP's screens (`README.md:198`), but there is no navigation to it: it opens only from Import / Export when a check needs attention (`ImportExportView.swift:245-253`). A user who wants to run it on demand must create a backup to trigger it.
4. **Demo counts include soft-deleted records.** `DemoDataView`'s "Demo routines" / "Your routines" counts query on `sourceRaw` alone (`DemoDataView.swift:16-19`), while `SeedDataService.hasExistingUserData()` deliberately excludes `deletedAt != nil` (`SeedDataService.swift:68-78`). The screen can therefore show "Your routines: 1" for a routine the user deleted while the launch policy still treats the user as having no data.
5. **`DemoDataManager.deleteDemo` comment** says it "Uses a string raw filter so it works across every model uniformly" (`DemoDataManager.swift:101-105`); the method actually fetches every record and type-switches in `isDemo` (`:106-128`). Behaviour is the same; the comment is wrong about the mechanism.
6. **`hasDemoData()` vs. `isDemo`.** "Demo data present" is decided by demo routines and sessions only (`DemoDataManager.swift:28-34`), so demo exercises, machines, locations, schedules, corrections or audit events left without a routine or session do not count, and **Re-seed demo data** becomes available while they still exist (`DemoDataView.swift:65`). Reseeding in that state adds a second set of demo exercises and machines with fresh ids.
7. **README** says "Views read product state but do not directly own persistence behavior" (`README.md:250`). `DemoDataView` and `DataSafetyCheckView` call `DemoDataManager`, `SeedDataService`, `DataSafetyRepair` and `context.save()` directly (`DemoDataView.swift:61`, `:104-107`; `DataSafetyCheckView.swift:121-122`, `:165-173`). The rules themselves live in the services, as README claims, but the views do own the save.
