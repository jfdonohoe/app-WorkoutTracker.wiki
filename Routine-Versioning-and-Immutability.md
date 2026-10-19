Sets separates *plans*, which may change freely, from *history*, which must not. A routine's content lives in numbered `RoutineVersion` snapshots; editing a routine that a workout has already been started from forks a new version instead of touching the old one. Starting a workout copies the active version, and the machine settings in force at that moment, into the session's own child records, and finishing the workout locks the session: from then on repositories refuse to mutate it, and the only sanctioned change is an append-only `WorkoutCorrectionEvent`. Deletion of anything the user can see is a soft delete. This page states each rule and names the line that enforces it; the entities themselves are described in [[Data Model]].

Everything below was read from `main` @ 61d4b44 (2026-10-19). All three repositories are `@MainActor` structs wrapping a `ModelContext`; views are expected to go through them rather than mutate models directly (`README.md:250`).

## Rule 1: Routine content is versioned, and a referenced version is never edited

### Where versions come from (`WorkoutTracker/Persistence/RoutineRepository.swift`)

| Step | Line | What happens |
|---|---|---|
| A new routine gets version 1, active | `RoutineRepository.swift:29-42` | `createRoutine` inserts the `Routine` and a `RoutineVersion(versionNumber: 1, isActive: true)` with the same `source`, and logs `routine.created`. |
| "Is this version referenced?" | `RoutineRepository.swift:128-138` | `isReferencedBySession` counts `WorkoutSession`s whose `routineVersionId == version.id` **and** `deletedAt == nil`. Discarded and soft-deleted workouts do not pin a version ("each keeps its own snapshot anyway"). |
| Fork a new version | `RoutineRepository.swift:144-177` | `makeNewVersion` sets `current.isActive = false`, creates a version numbered `routine.nextVersionNumber` with `isActive: true`, copies the strength rests through `init` and all six rests through `newVersion.rests = current.rests`, inherits the routine's `source`, deep-copies sections/exercises/planned sets with **fresh ids** (`copySections`, `:198-223`), bumps `routine.updatedAt`, and logs `routine.versioned`. |
| Edit safely | `RoutineRepository.swift:183-193` | `editRoutine(_:note:apply:)` mutates the active version in place **only** if `isReferencedBySession` is false; otherwise it calls `makeNewVersion` first and applies the closure to the fork. |

The routine editor uses the same test directly: `RoutineEditorView.ensureEditableVersion` (`WorkoutTracker/Views/RoutineEditorView.swift:334-344`) forks via `repo.makeNewVersion` when the active version is referenced and remembers the fork in `workingVersionId`.

### Other paths that create versions

| Caller | Line | Note recorded on the version |
|---|---|---|
| Library edit pushed into a routine | `WorkoutTracker/Persistence/CatalogSyncService.swift:67-73` | `"Updated <exercise> from the library"` — only if the active version is referenced; an up-to-date routine is left alone and never forks (`:89-91`). |
| Exercise deleted from the library | `RoutineRepository.swift:298-319` | `"Exercise removed from library"` via `editRoutine`. |
| Rest changed on the workout screen | `WorkoutTracker/Persistence/WorkoutRepository.swift:345-356` | `"Rest changed during a workout"` via `editRoutine`, only when the rests actually differ. |
| Calendar "apply to all recurrences" | `RoutineRepository.swift:241-251` | `"Edited from calendar"`: `replaceContent` forks, empties the fork, and copies the source routine's active version in. |
| "Save as a new routine" | `RoutineRepository.swift:228-236` | `cloneRoutine` makes a *new routine* (v1) with the source's content and the source's `DataSource` ("Demo and user data never mix"). |

### What the version holds

Only the active version is ever shown for future use; old versions are "frozen bookkeeping for sessions that already snapshotted from them" (`CatalogSyncService.swift:55-57`). `Routine.activeVersion` picks the highest-numbered active version, falling back to the highest-numbered version at all (`WorkoutTracker/Models/Routine.swift:39-44`). The Data Safety Check flags a routine with zero or two active versions, and `DataSafetyRepair.autoRepair` resets `isActive` so exactly one matches `activeVersion` (`WorkoutTracker/Services/DataIntegrityService.swift:543-551`).

Nothing at the SwiftData level stops a `RoutineVersion` from being mutated; `Routine.swift:64-66` calls it "immutable-by-convention". The convention is enforced only by routing every write through `editRoutine` / `ensureEditableVersion`.

**Tests.** `WorkoutTrackerTests/ImmutabilityAndVersioningTests.swift`: `test02_createRoutineVersion`, `test07_catalogEditUpdatesRoutineInANewVersion` (a library edit after a workout started yields version 2 with the new weight while version 1 keeps the old), `test09_completedSessionUnchangedByRoutineEdit`. `WorkoutTrackerTests/MigrationIntegrityTests.swift` `test17_lockedSnapshotStableAcrossRoutineChange` asserts the session still points at the old `routineVersionId` and the routine's active version is a different one.

## Rule 2: Starting a workout snapshots the version and the machine settings

`WorkoutRepository.startWorkout` (`WorkoutRepository.swift:32-75`) is "called the instant the user taps Start". Everything the session will ever display is copied at that moment:

| What is copied | Line | Into |
|---|---|---|
| Routine id, **version id**, routine name, `source` (from the version, else the routine) | `WorkoutRepository.swift:35-47` | `WorkoutSession` |
| All six rests | `:52` | `session.rests = version.rests` |
| Each section → a group instance; each exercise in order | `:54-67` | `WorkoutSessionExercise` with `groupIndex` per section, so two strength sections stay two groups |
| Name, notes, rest between sets, machine | `:79-98` | Read from the **live catalog `Exercise`** first (`fetchExercise`), falling back to the `RoutineExercise` mirror ("defense-in-depth in case reconciliation hasn't run"). The machine is the exercise's primary machine. |
| Cardio/stretch prescription and the Oct 2026 structure fields | `:104-107` | `snapshotGroupFields(from:)`, `snapshotStructure(from:)` (`WorkoutTracker/Models/WorkoutSession.swift:295-325`) |
| Planned sets | `:109-127` | From the catalog's default sets for that machine when present, else `re.effectivePlannedSets`; expanded per side by `SidePlan.expand` into `WorkoutSessionSet` rows |
| **Machine settings** | `:129`, `:135-144` | `snapshotMachineSettings` copies every `activeSettings` definition into a `SessionMachineSetting` with `definitionId`, label, order and the current value |

The session "never reads live routine data afterward" (`WorkoutRepository.swift:8-10`). An exercise added mid-workout is snapshotted the same way by `addUnplannedExercise` (`:408-444`), flagged `isAddedDuringWorkout`.

**Tests.** `ImmutabilityAndVersioningTests` `test03_startCreatesSession`, `test04_snapshotPlannedValues`, `test10_machineSettingsSharedButSnapshotted` (changing the shared default from 5 to 9 after start leaves the snapshot at 5), `test18_perSetPlannedSnapshot`.

### Until the workout is locked, the catalog still reaches in

Between Start and Finish the session is *not* frozen. `CatalogSyncService` pushes library changes into every not-yet-locked session: notes and rest (`CatalogSyncService.swift:117-118`), machine and structure only while no work is logged (`:122-124`), incomplete strength sets re-planned position by position with completed sets kept in place (`:149-178`), and machine settings rebuilt from the machine's active definitions (`:186-221`). `WorkoutRepository.setRests` also writes back to the routine (`:343-356`). So the invariant is "a **locked** session never changes", not "a started session never changes".

## Rule 3: Finishing locks the session; locked means read-only

### What "locked" and "completed" mean

| Term | Definition | Line |
|---|---|---|
| `status` | Recomputed from units done: every strength set is a unit; every set-less (cardio/stretching) exercise is one unit. All done → `.completed`; some → `.partial`; none → stays `.started`. | `WorkoutRepository.swift:248-270` |
| Finish | `finishWorkout` recomputes status, stamps `endedAt`, `completedAt`, `updatedAt`, calls `lock`, logs `session.finished`. | `:277-300` |
| Discard | If `!session.hasAnythingDone` at finish: status `.abandoned`, `deletedAt` set (hidden at once), still locked, logs `session.discarded`; `purgeDiscardedWorkouts` removes it for good at the next launch (see [[Persistence and Migrations]]). | `:279-291`, `:312-329` |
| `lockedAt` / `isLocked` | `lock` sets `lockedAt` once (idempotent) and freezes `distanceUnitRaw` to the current `DistanceUnit` if empty. | `:371-376`; `WorkoutSession.swift:65-66`, `:111` |

So **every** finished workout is locked, whether `completed`, `partial` or `abandoned` (`CatalogSyncService.swift:12-14` says the same). "Completed" is a status; "locked" is the immutability flag. The Data Safety Check treats "recorded" as `completedAt != nil` and reports any recorded-but-unlocked session (`DataIntegrityService.swift:105-118`); `DataSafetyRepair.lockFinishedWorkouts` fixes it by setting `lockedAt = completedAt` (`:563-570`).

A locked workout is never reopened: `reopen` returns immediately for a locked session (`WorkoutRepository.swift:392-398`), and Today's Resume card does the same (`WorkoutTracker/Views/TodayWorkoutView.swift:494-499`).

### What is blocked on a locked session

Every mutating path in `WorkoutRepository` starts with a lock check. The table lists the guard line.

| Operation | Guard | Behaviour when locked |
|---|---|---|
| `recordExerciseStarted` | `WorkoutRepository.swift:161` | no-op |
| `markExerciseComplete` / `unmarkExerciseComplete` | `:179`, `:187` | no-op |
| `completeSet` | `:205-208` | `assertionFailure` in Debug, no-op in Release |
| `uncompleteSet` | `:221` | no-op |
| `editActual` | `:235-238` | `assertionFailure` in Debug, no-op in Release |
| `recomputeStatus` | `:249` | no-op (status is frozen) |
| `setRests` | `:346` | no-op |
| `reopen` | `:393` | no-op |
| `addUnplannedExercise` | `:410` | `assertionFailure`, returns nil |
| `setSessionPlannedSets` | `:454` | no-op |
| `reorder` | `:478` | no-op |
| `switchMachine` | `:494` | no-op |
| `updateSessionSetting` | `:510` | no-op |
| `renameSetting` | `:524` | no-op (the shared definition is not renamed either) |
| `deleteSetting` | `:557` | no-op |
| `removeExerciseFromActiveSessions` | `:586` | skips locked sessions and any exercise with work done |
| `addSessionSetting` | `:610` | returns nil |

Services honour the same flag: `CatalogSyncService` only ever fetches sessions with `lockedAt == nil` (`CatalogSyncService.swift:107-111`) and `reconcileSession` returns early for a locked one (`:336-343`); `ExerciseStructureMigration.repoint` leaves locked sessions on their original machine (`WorkoutTracker/Persistence/ExerciseStructureMigration.swift:130`). Views that mutate a session directly also guard: `SessionEditorView.swift:217`, `:230`, `:240` ("A locked workout holds its values forever; these never touch one"), and `SessionExerciseSheet` switches to read-only layouts on `isLocked` (`WorkoutTracker/Views/SessionExerciseSheet.swift:67` and the branches at `:123-793`). The history screen labels a locked session "Locked history — immutable" (`WorkoutTracker/Views/WorkoutHistoryDetailView.swift:114-116`).

The two `assertionFailure`s and the file header now name `CorrectionService` (commit dcc1f53); at 61d4b44 they named a non-existent `applyCorrection` — see Discrepancies.

**Tests.** `WorkoutTrackerTests/LockedHistoryTests.swift`: `testStoppedWorkoutIsNeverReopenedOrResynced` (a partial, locked workout is byte-for-byte unchanged after a library edit, a machine-setting edit, `reopen`, and a full reconcile), `testSessionSettingEditsRefusedWhenLocked` (update/rename/delete/add of a session setting leave a locked session unchanged), `testDistanceUnitIsFrozenAtLock`, `testRelockKeepsRecordedUnit`, `testRestoreDoesNotAddRowsToAnExistingWorkout`. `ImmutabilityAndVersioningTests` `test08_lockedSessionUnaffectedByLaterCatalogEdit`. `MachineSettingsTests` `test22_renamePropagatesButSpareLockedHistory`, `test24_deleteIsSoftAndSparesLockedHistory`. `AbandonedAndDemoSeparationTests` `testFinishingWithNothingDoneDiscardsTheWorkout`, `testFinishingWithASetDoneKeepsTheWorkout`.

## Rule 4: Corrections are append-only (`WorkoutTracker/Persistence/CorrectionService.swift`)

"Past workouts are read-only. The ONLY way to 'fix' a recorded value is to append a `WorkoutCorrectionEvent`" (`CorrectionService.swift:5-8`).

| Mechanism | Line | Detail |
|---|---|---|
| `CorrectionService.correct(...)` | `CorrectionService.swift:22-45` | Creates a `WorkoutCorrectionEvent` carrying `targetEntity`, `targetEntityId`, `field`, `previousValue`, `correctedValue`, `note`, with `source` copied from the session; appends it to `session.corrections`; logs `session.corrected`. There is **no lock check**: "Allowed even on locked sessions — that's the point" (`:20`). The set's own `actualWeight`/`actualReps` are not touched. |
| Convenience wrappers | `:48-66` | `correctActualWeight`, `correctActualReps` — the only two fields corrected today. `nil` is encoded as `""` (`:68-69`). |
| Read side: `CorrectedView` | `:74-99` | Pure functions. `latest(session, entityId, field)` picks the newest event by `createdAt`; `effectiveActualWeight` / `effectiveActualReps` return the corrected value if one parses, else the stored original; `isCorrected` reports whether an overlay exists. |
| Where corrections are made | `WorkoutHistoryDetailView.swift:314-323` | The history detail's edit sheet calls the wrappers only when the value differs from the current effective value, and displays via `CorrectedView` (`:193-196`). |

Integrity: the Data Safety Check verifies every correction points at an existing session and set and that `previousValue` still equals the stored value while the session has stayed locked since the correction (`DataIntegrityService.swift:166-200`). A mismatch means an original was overwritten.

**Tests.** `ImmutabilityAndVersioningTests` `test11_correctionsAppendOnly` (original stays 100, effective view shows 110). `WorkoutTrackerTests/DataSafetyCheckTests.swift`: `testCorrectionWithIntactOriginalPasses`, `testOverwrittenOriginalFails`, `testCorrectionToMissingSetFails`, `testCorrectionWithDifferentSourceFromSessionFails`, `testReopenedCorrectedWorkoutRelogIsNotOverwrite`.

## Rule 5: Important changes are written to an append-only audit log (`WorkoutTracker/Models/Events.swift`)

`AuditEvent` (`Events.swift:69-102`) is written through `Audit.log` (`RoutineRepository.swift:328-339`) and never edited or individually deleted by app code. The events written at main @ 61d4b44:

| `type` | Written at | When |
|---|---|---|
| `routine.created` | `RoutineRepository.swift:39` | `createRoutine` (also for clones) |
| `routine.versioned` | `RoutineRepository.swift:172` | every `makeNewVersion` |
| `routine.softDeleted` | `RoutineRepository.swift:280` | `softDelete(_ routine:)` |
| `session.started` | `WorkoutRepository.swift:70` | `startWorkout` (summary includes the version number) |
| `session.finished` | `WorkoutRepository.swift:296` | `finishWorkout` with something done |
| `session.discarded` | `WorkoutRepository.swift:286` | `finishWorkout` with nothing done |
| `session.softDeleted` | `WorkoutRepository.swift:364` | `softDeleteSession` |
| `session.corrected` | `CorrectionService.swift:40` | every correction |
| `data.repaired` | `WorkoutRepository.swift:325`; `CatalogSyncService.swift:293`; `DataIntegrityService.swift:554`, `:612` | purge of abandoned workouts; duplicate planned-set removal; auto-repair; a manual fix |
| `data.migrated` | `ExerciseStructureMigration.swift:52`, `:76` | shared-machine split; exercise-structure conversion |
| `demo.deleted`, `demo.keptWorkouts` | `WorkoutTracker/Persistence/DemoDataManager.swift:53`, `:87` | Delete Demo Data |
| `import.performed`, `import.csv`, `import.sheet` | `ExportImportService.swift:493`; `CSVExerciseImporter.swift:421`, `CSVRoutineImporter.swift:607`; `SheetScheduleImporter.swift:152` | imports |

The log is consumed by the Data Safety Check (`DataIntegrityService.swift:97-103` uses `session.finished` timestamps to recognise a workout re-finished after a correction) and is exported and restored with backups, restored before the import's own entry so the log stays chronological (`ExportImportService.swift:467-473`). Events carry a `source`; demo-sourced events are removed by Delete Demo Data, and `DemoDataManager.keepRealWorkouts` re-sources the events belonging to a real workout done on a demo routine (`DemoDataManager.swift:77-83`). Nothing in `Views/` was found that lists the audit log on screen; only `DataIntegrityService` and `ExportImportService` read `AuditEvent`.

**Tests.** `DataSafetyCheckTests` `testFinishedWorkoutMissingFromAuditLogFails`, `testFutureDatedAuditEventFails`, `testRestoreWithoutAuditLogPasses`; `WorkoutTrackerTests/LaunchCleanupTests.swift` `testDemoSeedingLogsNoRepairs`.

## Rule 6: User-facing deletion is a soft delete

| What | How | Line |
|---|---|---|
| Routine | `deletedAt = .now`, audit `routine.softDeleted`; versions kept "for history" | `RoutineRepository.swift:277-282`; called from `RoutineListView.swift:92`, `RoutineEditorView.swift:99` |
| Exercise | `deletedAt = .now`, then the cascade: `removeExerciseFromAllRoutines` (forking referenced versions) and `removeExerciseFromActiveSessions` (locked sessions and exercises with work done untouched) | `RoutineRepository.swift:284-287`, `:298-319`; `WorkoutRepository.swift:579-596`; UI at `ExerciseLibraryView.swift:77-85` |
| Machine | `deletedAt = .now` | `RoutineRepository.swift:321-324` |
| Machine setting definition | `deletedAt = .now`, then `reconcileMachine` removes the snapshot from open sessions only | `WorkoutRepository.swift:556-570`; `ExerciseEditorView.swift:943`, `:988`; `SetBuilderSheet.swift:288` |
| Workout session | `deletedAt = .now`, audit `session.softDeleted` | `WorkoutRepository.swift:361-368`; `WorkoutHistoryDetailView.swift:48`, `TodayWorkoutView.swift:533` |
| Schedule rule | `deletedAt = .now` | `RoutineEditorView.swift:314`, `CalendarView.swift:303`, `SheetScheduleImporter.swift:127` |

Hard deletes exist in three places only: Delete Demo Data (`DemoDataManager.swift:40-57`, `.seedDemo` records only), the DEBUG-only `DevTools.wipeAllData` (`WorkoutTracker/Persistence/DevTools.swift:20-39`), and launch/import housekeeping of records that are not history — abandoned workouts (`WorkoutRepository.swift:312-329`), duplicate planned-set rows (`CatalogSyncService.swift:274-297`) and scratch routines that were never saved (`RoutineEditorView.swift:450`, `CalendarView.swift:307`, `:317`, `ScheduleWorkoutSheet.swift:207`).

**Tests.** `ImmutabilityAndVersioningTests` `test12_softDeleteKeepsHistory`; `MachineSettingsTests` `test24_deleteIsSoftAndSparesLockedHistory`; `WorkoutTrackerTests/LibraryMembershipTests.swift` (exercise-deletion cascade); `DataSafetyCheckTests` `testFinishedWorkoutWithDeletedExerciseIsHistoryNotAFailure`.

## Summary of the invariants

```text
Routine ──▶ RoutineVersion vN (active)      edit while unreferenced: mutate in place
                 │                          edit while referenced:   fork vN+1, deactivate vN
                 ▼ Start (snapshot: version id, name, rests, exercises, sets, machine settings)
          WorkoutSession (unlocked)         catalog edits still flow in; actuals editable
                 │
                 ▼ Finish (lock; nothing done → discard)
          WorkoutSession (locked)           repositories refuse writes
                 │
                 ▼ Correct
          + WorkoutCorrectionEvent          original value untouched; view layers the latest event
```

Related pages: [[Running a Workout]] for the UI side of the lock, [[Calendar and History]] for where corrections are entered, [[Demo Data and Data Safety]] for the Data Safety Check and `source` rules, [[Testing and Verification]] for the test files named above.

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **`WorkoutRepository.swift:13`, `:206` and `:236` direct callers to `applyCorrection`.** No method of that name exists in the repository (grep of `WorkoutTracker/` and `WorkoutTrackerTests/` finds only those three comments). The real API is `CorrectionService.correct` / `correctActualWeight` / `correctActualReps` (`CorrectionService.swift:22-66`).
2. **`README.md:133` says "Completed sessions are locked".** The code locks every *finished* session: `finishWorkout` calls `lock` for `completed`, `partial` and discarded (`abandoned`) alike (`WorkoutRepository.swift:277-300`). The README's wording is narrower than the behaviour; the product rule in `README.md:33` ("Completed workouts are immutable") is true but incomplete in the same way.
3. **`README.md:137` says "User-facing deletion is soft deletion".** True for routines, exercises, machines, settings, workouts and schedules, but the user-facing Delete Demo Data action hard-deletes demo records (`DemoDataManager.swift:40-57`), and cancelling a new routine or a calendar instance edit hard-deletes the scratch routine (`RoutineEditorView.swift:450`, `CalendarView.swift:307`, `:317`). Neither can touch user history.
4. **`WorkoutSession.swift:430` ("Planned snapshot (never edited after start)")** is contradicted by `CatalogSyncService.reconcileStrengthSets` (`CatalogSyncService.swift:157-170`) and `WorkoutRepository.setSessionPlannedSets` (`WorkoutRepository.swift:457-460`), both of which rewrite planned values on incomplete sets of unlocked sessions. The enforced rule is "never edited after lock".
5. **`WorkoutSession.swift:62-63` says `deletedAt` is only used for demo cleanup and that user history is never surfaced for deletion**, yet `softDeleteSession` is reachable from the history detail (`WorkoutHistoryDetailView.swift:48`) and Today (`TodayWorkoutView.swift:533`), and the comment on `softDeleteSession` itself says it is "used by the calendar" (`WorkoutRepository.swift:358-360`).
6. **`RoutineRepository.swift:294-297` says future and current scheduled workouts "read a routine's active version live (see CalendarView / WorkoutRepository.startWorkout)".** `startWorkout` does read the active version at start (`WorkoutRepository.swift:35`), so the claim holds; noted only because `CalendarView` was not read for this page and the cross-reference is unverified here.
