The app is a single Xcode target, `WorkoutTracker`, whose 63 Swift files sit in five folders: `App/`, `Models/`, `Persistence/`, `Services/` and `Views/`, with a 32-file `WorkoutTrackerTests` target beside it. The intended rule (`README.md:250`) is that views read product state but do not own persistence behaviour, and that immutability and versioning rules live in a centralised data layer. This page lists every file with its purpose, traces the entry points and tabs, describes the repository and service objects, catalogues the observable state, and checks how closely the code follows the layering rule. Source: `main` @ `61d4b44` (2026-10-19).

## Folder layout

`README.md:239-248` gives the folder diagram; the real tree matches it exactly:

```text
WorkoutTracker/
  App/            1 file
  Models/        10 files
  Persistence/    9 files
  Services/      13 files
  Views/         30 files
  Assets.xcassets, LaunchBackdrop.storyboard, Resources/DemoData.json
WorkoutTrackerTests/   32 files
```

The one-line purposes below are condensed from each file's header comment (lines 5 onward of each file).

### App/

| File | Lines | Purpose |
|---|---|---|
| `App/WorkoutTrackerApp.swift` | 98 | `@main` entry point. Builds the local-only container, runs the launch reconciliation steps, owns the two timer services, shows the splash, hosts `RootView`. |

### Models/

| File | Lines | Purpose |
|---|---|---|
| `Models/Catalog.swift` | 479 | The reusable catalog: `GymLocation`, `Machine`, `MachineSettingDefinition`, `Exercise`, `ExerciseDefaultSet`. Every entity has `id`, `createdAt`, `updatedAt`, soft-delete `deletedAt` and a `source` set once. |
| `Models/Enums.swift` | 142 | Shared value types with stable string raw values: `DataSource`, `SectionType`, `CardioIntensity`, `SessionStatus`, `PerceivedEffort`, `RecurrenceFrequency`. |
| `Models/Events.swift` | 102 | Append-only `WorkoutCorrectionEvent` and `AuditEvent`, "the ONLY sanctioned way to 'change' recorded history" (`:5-7`). |
| `Models/ExerciseKinds.swift` | 236 | The exercise structure: `ExerciseKind` subcategories under three `SectionType` categories, plus `PerSide`, `Intensity`, `Implement`, `WeightUnit`, `DistanceUnit` and pick ranges. |
| `Models/Routine.swift` | 247 | Versioned routines: `Routine` (identity + name), `RoutineVersion` (immutable snapshot), `RoutineSection`, `RoutineExercise`, `RoutinePlannedSet`. |
| `Models/ScheduleRule.swift` | 182 | RRULE-compatible recurrence: a full RRULE string plus structured fields, with exceptions. |
| `Models/TypeRests.swift` | 90 | Rests per exercise type (strength, stretching, cardio), set on the routine and copied into each workout. |
| `Models/UUIDIdentifiable.swift` | 32 | Protocol giving every persistent entity a stable `id: UUID` for generic lookups. |
| `Models/WorkoutSession.swift` | 472 | The historical record: `WorkoutSession`, `WorkoutSessionExercise`, `SessionMachineSetting`, `WorkoutSessionSet`, with the immutability contract (`:8-20`). |
| `Models/WorkoutSettings.swift` | 25 | `UserDefaults` keys for the Workout section of Settings (timer sounds, stretch auto-advance). |

### Persistence/

| File | Lines | Purpose |
|---|---|---|
| `Persistence/AppContainer.swift` | 95 | Centralised `ModelContainer` construction: `makeLive()` (on disk, never auto-deleted, CloudKit off) and `makeInMemory()` for tests and previews. |
| `Persistence/CatalogSyncService.swift` | 356 | Pushes a catalog (exercise/machine) change into every routine and unlocked session that references it; never touches a locked session. Also the one-time launch cleanups. |
| `Persistence/CorrectionService.swift` | 99 | Appends `WorkoutCorrectionEvent`s and computes the corrected view (`effectiveActualWeight`, `effectiveActualReps`). |
| `Persistence/DemoDataManager.swift` | 129 | One-click demo cleanup; keeps real workouts done on demo routines by re-tagging them. |
| `Persistence/DevTools.swift` | 49 | DEBUG-only full wipe and reseed; the whole file is inside `#if DEBUG`. |
| `Persistence/ExerciseStructureMigration.swift` | 277 | Converts exercises saved before the exercise structure (Oct 2026) to a kind and its fields; also `ExerciseLegacyFields`. |
| `Persistence/RoutineRepository.swift` | 339 | All routine and versioning writes; soft deletes for routines, exercises and machines; the `Audit` log helper (`:328`). |
| `Persistence/Schema.swift` | 81 | `WorkoutModels.all` (17 model types), `WorkoutSchemaV1` (1.0.0) and `WorkoutMigrationPlan` (one schema, no stages). |
| `Persistence/WorkoutRepository.swift` | 632 | All workout-session writes: snapshot-on-start, set completion, finish/lock, purge of abandoned workouts, unplanned exercises, machine switching and session settings. |

### Services/

| File | Lines | Purpose |
|---|---|---|
| `Services/CSVExerciseFields.swift` | 292 | The exercise-structure CSV columns shared by both CSV importers. |
| `Services/CSVExerciseImporter.swift` | 658 | Imports the exercise library from CSV, one template per group; downloads `photo_url` images (`:599`). Owns `PhotoImportStatus`. |
| `Services/CSVRoutineImporter.swift` | 773 | All-or-nothing CSV import of routines with their exercises. |
| `Services/DataIntegrityService.swift` | 670 | Read-only data-safety checks for the Data Safety Check screen, plus `DataSafetyRepair` (`:508`) which applies fixes. |
| `Services/ExportImportService.swift` | 523 | JSON backup (`BackupDocument`) export and non-destructive restore; existing ids are skipped. |
| `Services/GoogleSheetImport.swift` | 444 | Downloads a shared Google Sheet's tabs as CSV and runs the CSV importers all-or-nothing, in a scratch context first. |
| `Services/GuidedTimerService.swift` | 538 | Automated progression through cardio and stretching phases; `ObservableObject`. |
| `Services/NotificationService.swift` | 64 | Local notifications for rest-timer alerts; no push, no server. |
| `Services/RestTimerService.swift` | 163 | Rest timer derived from an absolute `endDate`, with a local notification; `ObservableObject`. Timer history is not persisted. |
| `Services/ScheduleService.swift` | 84 | Pure date math expanding `ScheduleRule`s into dates; never creates sessions. |
| `Services/SeedDataService.swift` | 154 | Seeds demo data from `Resources/DemoData.json` and applies the launch demo policy. |
| `Services/SheetScheduleImporter.swift` | 193 | The Google Sheet's Schedule tab: a two-week cycle that replaces current and future scheduled workouts. |
| `Services/SoundCues.swift` | 99 | Synthesised countdown beeps and the completion chime; `.ambient` audio session. |

### Views/

| File | Lines | Purpose |
|---|---|---|
| `Views/AnimatedImageView.swift` | 86 | Shows image `Data`, looping animated GIFs. |
| `Views/CalendarView.swift` | 435 | Screen 7: month grid of past and scheduled workouts; day detail; instance edits of a scheduled routine. |
| `Views/CameraPicker.swift` | 90 | `CameraPicker` and `PhotoLibraryPicker` UIKit wrappers. |
| `Views/DataSafetyCheckView.swift` | 215 | Screen 11: runs the checks, offers the repairs. |
| `Views/DemoDataView.swift` | 109 | Screen 10: demo toggle, delete, reseed, DEBUG wipe. |
| `Views/ExerciseEditorView.swift` | 1,008 | Create/edit a library exercise; kind-driven fields; one block per machine. |
| `Views/ExerciseLibraryView.swift` | 86 | Settings ▸ Exercises list. |
| `Views/GuidedTimerPanel.swift` | 121 | The visible guided cardio/stretch timer. |
| `Views/ImportExportView.swift` | 401 | Screen 9: JSON export/import, CSV imports, Google Sheet import; presents the Data Safety Check. |
| `Views/InCardTimers.swift` | 163 | `RestRingTimer` and `GetReadyCountdown` inside the exercise card. |
| `Views/RecurrenceEditor.swift` | 126 | Reusable RRULE-style recurrence editor and value model. |
| `Views/RestCountdownViews.swift` | 136 | `RestTimerBar` and the shared rest fill animation. |
| `Views/RestSettingsSections.swift` | 44 | Rest – Strength / Stretching / Cardio form sections. |
| `Views/RootView.swift` | 58 | The tab shell. |
| `Views/RoutineEditorSupport.swift` | 73 | The catalog exercise picker sheet for the routine editor. |
| `Views/RoutineEditorView.swift` | 461 | Screen 5: edits a routine's active version; forks a new version on first edit when needed. |
| `Views/RoutineListView.swift` | 95 | Screen 4: routine list, create, soft-delete. |
| `Views/ScheduleWorkoutSheet.swift` | 252 | Assign a routine to an RRULE recurrence; save-as-new on edited routines. |
| `Views/SessionEditorView.swift` | 263 | Full editor for a workout in progress (mirrors the routine editor on the live snapshot). |
| `Views/SessionExerciseSheet.swift` | 1,305 | The per-exercise logging modal; Complete-Set slot doubles as the rest timer. |
| `Views/SetBuilderSheet.swift` | 307 | Set-by-set plan editor used by routines and unplanned exercises. |
| `Views/SettingsView.swift` | 91 | Settings tab: Build, Units, Workout, Backup, Testing, version caption. |
| `Views/SplashView.swift` | 60 | The in-app branded launch screen and `SplashTiming`. |
| `Views/Theme.swift` | 86 | Central light-only colour palette mirroring `DesignSystem.html`. |
| `Views/TimerCommands.swift` | 44 | Environment value giving views command-only access to the timers without per-tick re-renders. |
| `Views/TodayWorkoutView.swift` | 626 | Screen 1, the Workout tab: today's scheduled, in-progress and finished workouts. |
| `Views/WorkoutComponents.swift` | 328 | Rest-timer bar, add-unplanned-exercise sheet, `MachineSettingEditSheet`, text prompt sheet. |
| `Views/WorkoutHistoryDetailView.swift` | 324 | Screen 8: read-only summary with append-only correction mode. |
| `Views/WorkoutPeekSheet.swift` | 96 | "Up next" sheet during a workout. |
| `Views/WorkoutRunnerView.swift` | 285 | The live workout surface, embedded on the Workout tab. |

## Entry points and navigation

1. `WorkoutTracker/App/WorkoutTrackerApp.swift:13-14` is `@main`. Its `init()` (`:36-65`) builds the container via `AppContainer.makeLive()`, runs the launch steps listed in [[Getting Started]], and its `body` (`:67-97`) injects `RestTimerService`, `GuidedTimerService` and `TimerCommands` into the environment (`:72-74`), attaches `.modelContainer(container)` (`:80`) and overlays `SplashView` (`:82-85`).
2. `WorkoutTracker/Views/RootView.swift:13-45` is a `TabView` with three tabs, always opening on `.workout` (`:14`):
   - **Workout** → `TodayWorkoutView` (`:27-29`)
   - **Calendar** → `CalendarView` (`:31-33`)
   - **Settings** → `SettingsView`, rebuilt at its root every time the tab is selected (`:15-16`, `:24`, `:35-38`)
3. `WorkoutTracker/Views/SettingsView.swift:17-79` pushes `RoutineListView` and `ExerciseLibraryView` (Build), `ImportExportView` (Backup) and `DemoDataView` (Testing); `DataSafetyCheckView` is presented from `ImportExportView` only.

The live workout is not a separate screen: `WorkoutRunnerView` is embedded inline on the Workout tab (`WorkoutTracker/Views/WorkoutRunnerView.swift:10`) and opens `SessionExerciseSheet` per exercise.

## The data layer: repositories and services

The README (`:233`) calls this "repository-based data mutation". Three objects in `Persistence/` own the product rules; all are `@MainActor` structs wrapping a `ModelContext`:

| Object | Owns | Key entry points |
|---|---|---|
| `RoutineRepository` (`WorkoutTracker/Persistence/RoutineRepository.swift:20`) | Routine creation and content, versioning, soft deletes, the `Audit` log | `createRoutine` (`:29`), `addSection` (`:45`), `addExercise` (`:58`, `:85`), `setPlannedSets` (`:105`), `isReferencedBySession` (`:128`), `makeNewVersion` (`:144`), `editRoutine` (`:183`), `cloneRoutine` (`:228`), `replaceContent` (`:241`), `softDelete` for routine/exercise/machine (`:277`, `:284`, `:321`), `Audit.log` (`:330`) |
| `WorkoutRepository` (`WorkoutTracker/Persistence/WorkoutRepository.swift:21`) | Every write to a `WorkoutSession`; the lock | `startWorkout` (`:32`), `completeSet` (`:198`), `editActual` (`:231`), `recomputeStatus` (`:248`), `finishWorkout` (`:277`), `purgeDiscardedWorkouts` (`:312`), `setRests` (`:345`), `softDeleteSession` (`:361`), `lock` (`:371`), `freezeDistanceUnits` (`:382`), `reopen` (`:392`), `addUnplannedExercise` (`:408`), `switchMachine` (`:493`), session machine settings (`:507-605`) |
| `CorrectionService` (`WorkoutTracker/Persistence/CorrectionService.swift:15`) | Append-only corrections to locked sessions and the corrected read view | `correct` (`:22`), `correctActualWeight` (`:48`), `correctActualReps` (`:58`), `latest` (`:75`), `effectiveActualWeight` (`:81`), `effectiveActualReps` (`:88`), `isCorrected` (`:96`) |

Every mutating method on `WorkoutRepository` begins with a `guard !session.isLocked` (sixteen such guards, e.g. `:161`, `:179`, `:205`, `:410`), which is where "completed sessions are locked" is enforced. `CatalogSyncService` (`WorkoutTracker/Persistence/CatalogSyncService.swift:22`) sits beside them: `reconcileExercise` (`:32`), `reconcileMachine` (`:186`), `pruneExercisesMissingFromLibrary` (`:233`), `removeDuplicatePlannedSets` (`:274`), `runOneTimeCleanupsIfNeeded` (`:312`), `reconcileRoutine` (`:324`), `reconcileSession` (`:336`).

Services and what each owns:

| Service | Owns | Notes |
|---|---|---|
| `ScheduleService` (`Services/ScheduleService.swift:12`) | `occurs(rule, on:)` (`:20`), `scheduledRoutineIds(on:rules:)` (`:81`) | Pure; no persistence (`:5-7`) |
| `ExportImportService` (`Services/ExportImportService.swift:125`) | `makeBackup` (`:150`), `exportJSONData` (`:236`), `writeBackupFile` (`:241`), `importJSON` (`:251`), `decodeBackup` (`:255`), `restore` (`:262`) | `BackupDocument` DTOs at `:17` |
| `DataIntegrityService` / `DataSafetyRepair` (`Services/DataIntegrityService.swift:84`, `:508`) | `runAll` (`:89`), `autoRepair` (`:517`), `apply(fix)` (`:573`) | Read-only checks; repairs separate |
| `CSVRoutineImporter`, `CSVExerciseImporter`, `GoogleSheetImport`, `SheetScheduleImporter` | File and sheet imports | Covered in [[Import and Export]] |
| `SeedDataService` (`Services/SeedDataService.swift:26`) | Demo seed and launch policy | Writes to the store through `ExportImportService.restore` and `WorkoutRepository` (`:87`, `:81`) |
| `RestTimerService`, `GuidedTimerService`, `SoundCues`, `NotificationService` | Timers, audio cues, local notifications | UI-adjacent; see below |

## Observable and persisted UI state

A grep of `WorkoutTracker/` for `@Observable` finds **no** uses of the Observation macro; the app uses Combine-era `ObservableObject`:

| Type | Declared | Created | Consumed |
|---|---|---|---|
| `RestTimerService: ObservableObject` | `Services/RestTimerService.swift:21` | `@StateObject` in `App/WorkoutTrackerApp.swift:17` | `@EnvironmentObject` in `WorkoutComponents.swift:93`, `SessionExerciseSheet.swift:29`, `WorkoutRunnerView.swift:18` |
| `GuidedTimerService: ObservableObject` | `Services/GuidedTimerService.swift:236` | `@StateObject` in `App/WorkoutTrackerApp.swift:18` | `@EnvironmentObject` in `SessionExerciseSheet.swift:30`, `GuidedTimerPanel.swift:22`, `WorkoutRunnerView.swift:19` |
| `PhotoImportStatus: ObservableObject` | `Services/CSVExerciseImporter.swift:45` | `@StateObject` twice in `Views/ImportExportView.swift:39`, `:46` | Same view |
| `TimerCommands` (plain struct) | `Views/TimerCommands.swift` via `TimerCommandsKey: EnvironmentKey` (`:35-39`) | `.environment(\.timerCommands, ...)` in `App/WorkoutTrackerApp.swift:74` | `@Environment(\.timerCommands)` in `TodayWorkoutView.swift` and one other view; exists so a tab root can stop timers without re-rendering every tick (`TimerCommands.swift:5-9`) |

`@Environment` usage across `Views/` (counted by grep): `\.modelContext` 15 times, `\.dismiss` 16 times, `\.timerCommands` 2 times, `\.scenePhase` once (in the App). `@Query` is used directly in views for reads, e.g. `TodayWorkoutView.swift:35-37` and `DemoDataView.swift:16-19`.

`@AppStorage` keys (all `UserDefaults`):

| Key | Where declared | Used in |
|---|---|---|
| `settings.weightUnit` (`WeightUnit.storageKey`) | `Models/ExerciseKinds.swift:184` | `SettingsView.swift:13`, `ExerciseEditorView.swift:30` |
| `settings.distanceUnit` (`DistanceUnit.storageKey`) | `Models/ExerciseKinds.swift:198` | `SettingsView.swift:14`, `ExerciseEditorView.swift:31` |
| `WorkoutSettings.timerSoundsKey`, `WorkoutSettings.autoProgressStretchesKey` | `Models/WorkoutSettings.swift` | `SettingsView.swift:15-16` |
| `com.workouttracker.demoAutoSeedDisabled` (`SeedDataService.autoSeedDisabledKey`) | `Services/SeedDataService.swift:44` | `DemoDataView.swift:22` |
| `googleSheetLink` | literal in `Views/ImportExportView.swift:42` | Same view |

## Does the code follow the layering rule?

`README.md:250`: "Views read product state but do not directly own persistence behavior. Rules such as historical immutability and versioning live in a centralized data layer so they can be tested independently of the UI."

**What holds.** No view calls `Audit.log` (grep count 0). The lock on finished sessions is enforced inside `WorkoutRepository`, and `WorkoutRepository` and `RoutineRepository` are instantiated throughout the views (`TodayWorkoutView.swift:58-59`, `RoutineEditorView.swift`, `CalendarView.swift`, `WorkoutHistoryDetailView.swift:27` for `CorrectionService`, and so on). `CatalogSyncService` is called defensively from many views. The versioning rule itself, fork a new version when any session references the current one, lives in `RoutineRepository.isReferencedBySession` and `makeNewVersion`.

**Where views write to the context directly.** A grep of `WorkoutTracker/Views/` for `context.insert(` and `context.delete(` finds 19 call sites in six files, plus 66 `context.save()` calls:

| View | Lines | What is inserted or deleted |
|---|---|---|
| `Views/ExerciseEditorView.swift` | `:843` insert `Exercise`; `:884` insert `Machine`; `:912` delete old `defaultSets`; `:929`, `:982` insert `ExerciseDefaultSet` / `MachineSettingDefinition` | Catalog editing is done by the view, not a repository |
| `Views/SetBuilderSheet.swift` | `:302` insert `MachineSettingDefinition` | Writes straight to the shared `Machine` (header `:12-13`) |
| `Views/RoutineEditorView.swift` | `:311` insert `ScheduleRule`; `:378`, `:387`, `:396` delete `RoutineSection` / `RoutineExercise`; `:450` **hard-delete** the `Routine` when creation is cancelled | The fork-or-edit decision is made in the view's `ensureEditableVersion()` (`:334-344`), which asks the repository but applies the choice itself |
| `Views/ScheduleWorkoutSheet.swift` | `:207` hard-delete routines created in the sheet and not kept; `:232` insert `ScheduleRule` | |
| `Views/SessionEditorView.swift` | `:222` delete a `WorkoutSessionExercise` from an in-progress session | Guarded by the view's own `guard !session.isLocked` (`:217`), then calls `WorkoutRepository.recomputeStatus` (`:225`) |
| `Views/CalendarView.swift` | `:118`, `:292` insert `ScheduleRule`; `:307`, `:317` hard-delete the temporary routine clone; `:316` delete its schedule rules | Instance editing of a scheduled routine |

Assessment: the **history** rules (locking, snapshot, corrections) are centralised as the README says, and nothing in `Views/` mutates a locked session. The **catalog** (exercises, machines, default sets, machine-setting definitions) and **schedule rules** are written directly by views, and the routine-version fork is triggered from the view. The hard deletes at `RoutineEditorView.swift:450`, `ScheduleWorkoutSheet.swift:207` and `CalendarView.swift:307`/`:317` apply only to routines created or cloned moments earlier within the same flow, so no history references them, but they are exceptions to the "user-facing deletion is soft deletion" row of the README table. See [[Known Issues and Bug History]] for whether any of these have been audited.

Imports also show the boundary is soft: `Services/RestTimerService.swift:14-17` imports Combine, AudioToolbox and UIKit; `Services/SoundCues.swift:19-21` imports AVFoundation, AudioToolbox and UIKit; `Services/CSVExerciseImporter.swift:41` imports UIKit (for `UIImage` validation of downloaded photos). Nothing in `Models/`, `Persistence/` or `Services/` references `Theme`, and nothing outside `Views/` imports SwiftUI.

## Dependency direction

```text
App/WorkoutTrackerApp
   │  owns RestTimerService, GuidedTimerService, TimerCommands; builds the container
   ▼
Views/RootView ──► TodayWorkoutView │ CalendarView │ SettingsView ──► RoutineList, ExerciseLibrary,
   │                                                                  ImportExport (─► DataSafetyCheck), DemoData
   │  @Query reads; @Environment(\.modelContext); @EnvironmentObject timers
   ▼
Persistence/  RoutineRepository ─ WorkoutRepository ─ CorrectionService ─ CatalogSyncService
              DemoDataManager ─ ExerciseStructureMigration ─ DevTools (DEBUG)
   │                                        ▲
   │  Services/ ScheduleService (pure)      │  SeedDataService, ExportImportService,
   │            RestTimer, GuidedTimer,     │  DataIntegrityService/DataSafetyRepair,
   │            SoundCues, Notification     │  CSV*/GoogleSheet importers write via the context
   ▼                                        │
Models/  Catalog ─ Routine ─ WorkoutSession ─ Events ─ ScheduleRule ─ Enums ─ ExerciseKinds ─ TypeRests
   ▼
Persistence/Schema (WorkoutSchemaV1, WorkoutMigrationPlan) ─ AppContainer ─ SwiftData
```

Arrows point from the layer that depends to the layer it depends on. Views also write to `Models` directly at the 19 sites listed above. `Services/` and `Persistence/` both depend on `Models/`; neither depends on `Views/` (verified by the import and `Theme` greps). The Figma-approved design tokens are consumed only through `Views/Theme.swift`; see [[Design System and Theme]].

## Test target layout

`WorkoutTrackerTests/` is a `bundle.unit-test` target depending on `WorkoutTracker` (`project.yml:50-60`), with no UI-test target and no `.xctestplan`. It contains 32 files and 307 `func test...` methods. `TestSupport.swift` (`:15-77`) provides `makeContext()` (an in-memory container, autosave off), `buildRoutine(...)` (one strength section with one machine exercise), `firstExercise(of:)` and `finishWithOneSetDone(...)`. The remaining 31 files group by theme (file headers, lines 5 onward):

- **Immutability and versioning:** `ImmutabilityAndVersioningTests` (15 tests, "Tests 1–12"), `LockedHistoryTests` (7), `RoutineRestTests` (3), `TypeRestsTests` (9), `VaryBySetTests` (12), `MachineSettingsTests` (4, "Tests 22–25").
- **Migrations and launch:** `MigrationIntegrityTests` (4, "Test 17"), `ExerciseStructureMigrationTests` (11), `LaunchCleanupTests` (3), `LibraryMembershipTests` (8), `DuplicatePlannedSetTests` (6), `CatalogSyncTests` (7).
- **Backup, import and safety:** `BackupV4Tests` (2), `ExportCompletenessTests` (4, "Tests 18–21"), `RestoreSetMergeTests` (3), `DataSafetyCheckTests` (24), `DataSafetyRepairTests` (23), `CSVKindImportTests` (25), `GoogleSheetImportTests` (21), `GoogleSheetRunTests` (22), `SheetScheduleTests` (8), `PhotoRefreshTests` (5).
- **Demo data:** `DemoExportImportTests` (5, "Tests 13–16"), `AbandonedAndDemoSeparationTests` (12).
- **Workout playback and timers:** `WorkoutPlaybackTests` (8), `MultiMachineAndGuidedTests` (19), `GuidedReplanTests` (13), `StretchAutoProgressTests` (4), `RestTimerStateTests` (3).
- **Audit regressions:** `AuditFixesTests` (5, pins the 2026-10-17 audit fixes) and `SplitAuditFixesTests` (12, pins the 2026-10-18 split-audit fixes, registry rows O-001 to O-015).

The network parts of the Google Sheet and photo imports are explicitly untested (`GoogleSheetImportTests.swift:8-9`, `PhotoRefreshTests.swift:7`). How the suite is run and tied to the regression registry is in [[Testing and Verification]].

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **Layering rule vs. direct writes from views.** `README.md:250` says views do not own persistence behaviour, but 19 `context.insert`/`context.delete` sites in six view files write catalog records, schedule rules and routine content directly (table above), and the routine-version fork is initiated from `RoutineEditorView.ensureEditableVersion()` (`WorkoutTracker/Views/RoutineEditorView.swift:334-344`). The history rules themselves are centralised.
2. **Hard deletes of routines from views.** `README.md:137` says user-facing deletion is soft, and `WorkoutTracker/Views/RoutineListView.swift:5-6` promises "never hard-deleting", yet `RoutineEditorView.swift:450`, `ScheduleWorkoutSheet.swift:207` and `CalendarView.swift:307`, `:317` call `context.delete` on routines. Each targets a routine created or cloned within the same flow and not yet referenced by history.
3. **`Schema.swift` names a missing test file.** `WorkoutTracker/Persistence/Schema.swift:20-21` says to add migration tests to `MigrationSafetyTests`; the file is `WorkoutTrackerTests/MigrationIntegrityTests.swift`.
4. **Stale recurrence comment.** `WorkoutTracker/Models/ScheduleRule.swift:5-6` says the MVP UI exposes only a weekday and "every N days/weeks"; `WorkoutTracker/Views/ScheduleWorkoutSheet.swift:5-7` implements daily/weekly/monthly FREQ, INTERVAL, BYDAY, BYMONTHDAY and end conditions.
5. **Folder names vs. contents.** `CatalogSyncService` (a service by name) lives in `Persistence/`, while `SeedDataService` and the importers in `Services/` write to the store; timer and audio services in `Services/` import UIKit and AVFoundation. The split is by convention, not enforced.
6. **"Screen N" numbering.** View headers cite Screens 1, 3, 4, 5, 7, 8, 9, 10 and 11 from a specification that is not in the repository; Screens 2 and 6 have no header.
7. **Typo.** `WorkoutTracker/Views/CalendarView.swift:6` reads "and arun link" (should be "a run" or "a").
