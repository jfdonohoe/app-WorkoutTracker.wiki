Sets keeps all of its data in one local SwiftData store built from a single pinned `VersionedSchema` (`WorkoutSchemaV1`, version 1.0.0) and a `SchemaMigrationPlan` that today has no stages. Every schema change since the first commit has been additive, with a default value on the new field, so the store upgrades in place; the data-shape changes that *did* need work (the Oct 2026 exercise structure, machines shared across exercises, a frozen distance unit) are done by idempotent launch tasks over the live store rather than by migration stages. The container never deletes or recreates the store on its own: a store that fails to open is a fatal error, by design. This page covers the schema and plan, the container and the launch sequence, the structure migration, the DEBUG-only dev tools, and the things a developer must never do.

Everything below was read from `main` @ 61d4b44 (2026-10-19). For what the models contain see [[Data Model]]; for the rules the launch tasks protect see [[Routine Versioning and Immutability]].

## The versioned schema (`WorkoutTracker/Persistence/Schema.swift`)

| Item | Line | Content |
|---|---|---|
| `WorkoutModels.all` | `Schema.swift:29-50` | The single list of all 17 `@Model` types; "Keep this in ONE place; AppContainer and tests both consume it." |
| `WorkoutSchemaV1` | `Schema.swift:54-60` | `versionIdentifier = Schema.Version(1, 0, 0)`; `models = WorkoutModels.all`. |
| `WorkoutMigrationPlan` | `Schema.swift:73-81` | `schemas = [WorkoutSchemaV1.self]`; `stages = []` — "No migrations yet." |

The file header (`Schema.swift:7-21`) explains why the plan exists before it is needed: pinning a versioned schema "from day one" forces every future change through a named version with a reviewable stage. It then lists four hard rules for anyone adding `WorkoutSchemaV2`:

1. never delete `WorkoutSession` / `WorkoutSessionExercise` / `WorkoutSessionSet` records in a migration;
2. never overwrite snapshot fields on recorded sessions;
3. prefer additive changes (new optional properties with defaults), which can use a `.lightweight` stage;
4. if a transform is unavoidable, use a `.custom` stage whose `willMigrate` backs up affected rows and whose `didMigrate` asserts counts, and add a test in `MigrationIntegrityTests` proving session counts and ids are preserved (the comment named a non-existent `MigrationSafetyTests` until commit dcc1f53).

A worked template for a V2 is in the comment at `Schema.swift:62-72`. `Schema.swift` has not changed since the initial commit (`git log` shows only 83df330, 2026-06-18).

### Why there are still no stages

Every field added since V1 carries a default in its declaration, which SwiftData treats as a lightweight, in-place change: for example `Exercise.machineIdsRaw = ""` and the whole Oct 2026 structure block (`WorkoutTracker/Models/Catalog.swift:196-263`, "All additive with defaults, so the store upgrades in place"), `Machine.photoData` and `Machine.weight` (`Catalog.swift:70-77`), the rests-per-type fields on `RoutineVersion` and `WorkoutSession` (`Routine.swift:80-87`, `WorkoutSession.swift:85-92`), `WorkoutSession.distanceUnitRaw` (`WorkoutSession.swift:71`), `WorkoutSessionExercise.groupIndex` (`WorkoutSession.swift:221`) and `ScheduleRule.exceptionDatesRaw` (`ScheduleRule.swift:42`). The *content* of those new fields is filled in by launch tasks (next sections), not by the migration plan.

**Tests.** `WorkoutTrackerTests/MigrationIntegrityTests.swift` `test17_migrationPlanIsSafe` asserts the plan contains `WorkoutSchemaV1`, that its version is 1.0.0, and that `stages.isEmpty` ("If you add a stage, it must be reviewed to ensure it never deletes/overwrites history"); `test17_containerBuildsFromVersionedSchema` builds the in-memory container.

## The container (`WorkoutTracker/Persistence/AppContainer.swift`)

| Function | Line | Behaviour |
|---|---|---|
| `makeLive()` | `AppContainer.swift:24-59` | `Schema(versionedSchema: WorkoutSchemaV1.self)`; `ModelConfiguration(isStoredInMemoryOnly: false, allowsSave: true, cloudKitDatabase: .none)`; `ModelContainer(for:migrationPlan: WorkoutMigrationPlan.self, configurations:)`. On any error: `fatalError` with the message "Failed to open the workout database. The app never deletes or recreates it automatically, to protect your history." |
| `destroyStoreFiles()` | `AppContainer.swift:61-77` | `#if DEBUG` only. Removes `default.store`, `-wal` and `-shm` under the app's Application Support directory. Runs only when the process was launched with the `--reset-store` argument (`:33-39`). |
| `makeInMemory()` | `AppContainer.swift:79-94` | Same schema and plan with `isStoredInMemoryOnly: true`; used by every unit test through `TestSupport.makeContext` (`WorkoutTrackerTests/TestSupport.swift:18-19`) and by previews. |

### Where the store lives

No explicit `url` is passed to `ModelConfiguration`, so SwiftData uses its default location. The only path in the code is the DEBUG reset helper, which assumes `<Application Support>/default.store` (`AppContainer.swift:62-70`). The store is local-only and offline-only: `cloudKitDatabase: .none` on both configurations (`:30`, `:86`), matching `README.md:200-202`.

Because the store is keyed to the app's bundle identifier on the device, the bundle id is part of the persistence contract. `project.yml:11-13` warns: "a regenerated project with a different bundle id installs as a separate app, and the user's workout store stays behind with the old one." The committed project and the XcodeGen spec both use `com.donohoeux.workouttracker` (`project.yml:35`; `WorkoutTracker.xcodeproj/project.pbxproj:337`, `:370`).

## What happens at launch (`WorkoutTracker/App/WorkoutTrackerApp.swift`)

`WorkoutTrackerApp.init()` (`WorkoutTrackerApp.swift:36-65`) runs the following in order on the container's main context. When the process is an XCTest host (`XCTestConfigurationFilePath` set) the container is not built at all, because a second `ModelContainer` for the same schema crashes SwiftData on some SDKs (`:25-34`).

| # | Call | Line | What it does | Safe to repeat? |
|---|---|---|---|---|
| 1 | `AppContainer.makeLive()` | `:41` | Opens the store (fatal on failure). | — |
| 2 | `SeedDataService(ctx).reconcileDemoData()` | `:45` | Demo-data policy (see *First launch* below). | Yes; once graduated it is a single `UserDefaults` read (`SeedDataService.swift:46-48`). |
| 3 | `CatalogSyncService(ctx).runOneTimeCleanupsIfNeeded()` | `:49` | Runs `pruneExercisesMissingFromLibrary` and `removeDuplicatePlannedSets` once per `cleanupVersion` (currently 1), remembered in `UserDefaults` key `com.workouttracker.dataCleanupVersion` (`CatalogSyncService.swift:301-318`). They repair damage whose cause is fixed (exercises deleted before the delete cascade existed, Aug 2026; planned sets duplicated by restores before 2026-10-16) and cost ~165 ms on 30 workouts, hence once rather than every launch. | Yes, gated by the version key. |
| 4 | `ExerciseStructureMigration(ctx).run()` | `:52` | Gives pre-Oct-2026 exercises a `kind` (next section). | Yes; exercises with a kind are skipped. |
| 5 | `WorkoutRepository(ctx).purgeDiscardedWorkouts()` | `:54` | Hard-deletes workouts with **nothing done** that were discarded or left open on an earlier day; today's are kept so Today does not auto-start the same routine again (`WorkoutRepository.swift:302-329`). Anything with a set done or an exercise marked complete is never touched. | Yes. |
| 6 | `WorkoutRepository(ctx).freezeDistanceUnits()` | `:56` | Locked workouts with an empty `distanceUnitRaw` get the current `DistanceUnit` ("It only records what is already displayed", `WorkoutRepository.swift:378-387`). | Yes. |
| 7 | `try? ctx.save()` | `:57-59` | Only if 3–6 changed anything. | |
| 8 | `NotificationService.shared.requestAuthorizationIfNeeded()`; UIKit appearance | `:60-64` | Not persistence. | |

The same cleanups (3–6, plus `DataSafetyRepair.autoRepair`) run again after every backup restore, un-gated (`WorkoutTracker/Services/ExportImportService.swift:475-490`), because an import is "the only way those problems can arrive" (`WorkoutTrackerApp.swift:46-48`). Launch does **not** run `DataSafetyRepair.autoRepair`; the comment at `DataIntegrityService.swift:513-514` says it is run "at launch", which is not what `WorkoutTrackerApp.init` does — see Discrepancies.

**Tests.** `WorkoutTrackerTests/LaunchCleanupTests.swift` `testCleanupsRunOnceThenSkip` (second call returns false and later damage is left for the Data Safety Check), `testCleanupsRunAgainAfterVersionBump`, `testDemoSeedingLogsNoRepairs`. `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift` `testEmptyWorkoutLeftOpenOnEarlierDayIsPurged`, `testOpenWorkoutWithASetDoneIsNeverPurged`, `testTodaysEmptyWorkoutInProgressIsKept`. `WorkoutTrackerTests/LockedHistoryTests.swift` `testDistanceUnitIsFrozenAtLock`, `testRelockKeepsRecordedUnit`.

### First launch

On a fresh install the store is empty and no `UserDefaults` keys are set, so `reconcileDemoData` (`WorkoutTracker/Services/SeedDataService.swift:49-66`) falls through every guard and calls `seed()`:

1. `hasGraduatedFromDemoKey` (`com.workouttracker.hasGraduatedFromDemo`) is false → continue.
2. `hasExistingUserData()` counts non-deleted `.user` routines and sessions (`:70-78`) → 0 → continue.
3. No demo data yet, `userDeletedDemoKey` false, `autoSeedDisabledKey` false → `seed()`.

`seed()` (`SeedDataService.swift:80-112`) restores `Resources/DemoData.json` through `ExportImportService.restore(doc, logImport: false)` with every UUID replaced by a fresh one (`loadDemoDefinitions`, `:116-135`, so demo records never collide with the backup they were taken from), adds two weekly `ScheduleRule`s (Monday and Thursday, anchored 30 days back), seeds one completed and one partial past workout, saves, and clears `userDeletedDemoKey`. Everything created is `.seedDemo`.

Demo data is deleted automatically, and permanently stops reappearing, the first time the user's own routine or workout exists (`:53-60`); the only way back is the explicit re-seed in Settings. The policy is spelled out at `SeedDataService.swift:10-19` and covered in [[Demo Data and Data Safety]].

## The exercise-structure migration (`WorkoutTracker/Persistence/ExerciseStructureMigration.swift`)

This is a data migration run over the live store, not a `MigrationStage`. It converts exercises saved before the Oct 2026 exercise structure — those with `kindRaw == ""` — into a `kind` plus the fields that kind uses (`ExerciseStructureMigration.swift:5-22`).

| Step | Line | Rule |
|---|---|---|
| `splitSharedMachines()` first | `:50`, `:85-118` | "A machine belongs to one exercise": where several exercises list the same machine, the oldest (by `createdAt`) keeps it and each other gets a copy (name, location, photo, weight, active settings). `repoint` moves that exercise's default sets, routine plans and **unlocked** session exercises to the copy; locked history keeps the original (`:120-136`). Logs `data.migrated` on `Machine`. |
| Fetch pending | `:55-57` | One predicate fetch on `kindRaw == ""`; returns immediately when there is nothing to do. |
| Strength | `:138-169` | Reps and sets from the primary machine's default sets; `varyBySet` if any machine's sets differ or machines have different set counts. Live (non-deleted) machines present and not all named "Bodyweight" → `.machine`, each machine's `weight` = first of its own sets; no machine and a weight → `.freeWeight`; else `.bodyweight` with `addedWeight`. |
| Stretching | `:171-176` | `holdSeconds <= 1` → `.dynamicStretch`, else `.staticStretch`; `reps = rounds`, `sets = 1`, `sides > 1` → `.leftRight`. |
| Cardio | `:65-68` | `.steady`; `effort = Intensity(legacy: intensity)`; exercises whose notes mention "interval" or "work"+"recover" are listed in `Result.maybeIntervals` for the user to convert by hand. |
| Audit | `:72-76` | One `data.migrated` event summarising the count (and the maybe-Intervals names). `log: false` is used by demo seeding so no user audit entry outlives the demo data (`:44-46`). |

Scope and safety: "Only library exercises change. Routines, workouts and their history are not touched. Old fields are left as they were. Runs at launch and after every import; an exercise that already has a kind is skipped, so it is safe to repeat" (`:19-22`).

The second half of the file, `ExerciseLegacyFields` (`:188-277`), is the reverse direction: when an exercise is saved with its new fields, `write` regenerates the pre-structure fields (default-set rows per machine, hold/sides/rounds, duration/intensity) so routines and workouts that still read those keep working; `readBackSets` carries a workout's logged sets back into `reps`/`sets`/weight.

**Tests.** `WorkoutTrackerTests/ExerciseStructureMigrationTests.swift`: `testMachineExerciseTakesRepsSetsAndEachMachinesWeight`, `testStrengthWithoutMachine`, `testStretches`, `testCardioBecomesSteadyAndFlagsIntervals`, `testHistoryIsUntouchedAndRunIsRepeatable` (session ids, set snapshots and exercise links are identical before and after; a second run converts 0), `testRestoringOldBackupConvertsItsExercises`, `testSharedMachineIsCopiedForTheSecondExercise`, plus the `ExerciseLegacyFields` cases `testMachineKindWritesSetsPerMachine`, `testStretchesWriteHoldSidesAndRounds`, `testCardioWritesIntensityAndIntervalDuration`, `testRoutineGetsTheNewPrescription`.

## Dev tools (`WorkoutTracker/Persistence/DevTools.swift`)

The whole file is inside `#if DEBUG` (`DevTools.swift:13`, `:49`): "none of it ships in a Release/App Store build — there is no way to trigger a full wipe in production" (`:5-7`).

| Function | Line | Effect |
|---|---|---|
| `wipeAllData(_:)` | `:20-39` | `context.delete(model:)` for all 17 model types, children first, then save. |
| `resetAndReseed(_:)` | `:43-47` | `wipeAllData` then `SeedDataService.seed()`. Called from the Demo Data screen (`WorkoutTracker/Views/DemoDataView.swift:83`). |

Together with `--reset-store` (`AppContainer.swift:33-39`) these are the only ways to start from an empty store, and both are Debug-only. In Release the only destructive actions are Delete Demo Data (`.seedDemo` records only) and the housekeeping deletes listed in [[Routine Versioning and Immutability]].

## Launch sequence at a glance

```text
WorkoutTrackerApp.init()                              WorkoutTracker/App/WorkoutTrackerApp.swift:36-65
 ├─ XCTest host?  → container = nil, stop             :37-40
 ├─ AppContainer.makeLive()                           :41   (fatalError if the store won't open)
 │    └─ DEBUG + --reset-store → destroyStoreFiles()  AppContainer.swift:33-39
 ├─ SeedDataService.reconcileDemoData()               :45   graduated? user data? demo present? keys?
 │    └─ first launch → seed() from DemoData.json     SeedDataService.swift:49-66, :80-112
 ├─ CatalogSyncService.runOneTimeCleanupsIfNeeded()   :49   once per cleanupVersion (= 1)
 │    ├─ pruneExercisesMissingFromLibrary()           CatalogSyncService.swift:233-257
 │    └─ removeDuplicatePlannedSets()                 CatalogSyncService.swift:274-297
 ├─ ExerciseStructureMigration.run()                  :52   kindRaw == "" only; split shared machines first
 ├─ WorkoutRepository.purgeDiscardedWorkouts()        :54   nothing done + before today → hard delete
 ├─ WorkoutRepository.freezeDistanceUnits()           :56   locked + empty unit → current unit
 └─ ctx.save() if anything above changed              :57-59
```

After every backup restore the same housekeeping runs un-gated, plus `DataSafetyRepair.autoRepair()` (`ExportImportService.swift:475-490`).

## Adding a field safely (the pattern the codebase uses)

Every schema change since V1 has followed the same shape; a new one should too.

1. **Declare the stored property with a default** on the `@Model` (`var newThing: Int = 0`, or an optional). Existing rows get the default when the store opens; no `MigrationStage` is needed. Examples: `Catalog.swift:237`, `WorkoutSession.swift:71`.
2. **Store enums as a `…Raw` string** with a typed computed property and a fallback (`?? .default` or `nil`), as every existing enum field does (`Catalog.swift:288-304`). Never persist the enum itself.
3. **If old rows need real content**, write an idempotent filler and call it from `WorkoutTrackerApp.init` and from `ExportImportService.restore`, guarded so a second run is a cheap no-op. `freezeDistanceUnits` (`WorkoutRepository.swift:382-387`) is the smallest example; `ExerciseStructureMigration` the largest. Log a `data.migrated` audit event when something changed.
4. **If the filler is expensive and only needed once**, add it to `runOneTimeCleanupsIfNeeded` and bump `CatalogSyncService.cleanupVersion` (`CatalogSyncService.swift:301-303`).
5. **Add the field to the backup DTOs as optional**, bumping `formatVersion` (`ExportImportService.swift:21`), so older backups still decode and the launch filler covers what they lack (`ExportImportService.swift:404`, `:425`).
6. **Snapshot it into the session if history must keep it**: anything a locked workout displays must live on `WorkoutSession*` rows, not be read from the catalog (`WorkoutSession.swift:8-21`).
7. **Write a test** that the filler leaves locked sessions untouched and that a second run changes nothing (`ExerciseStructureMigrationTests.testHistoryIsUntouchedAndRunIsRepeatable` is the template).

Only a change that cannot be expressed with a default — a renamed or removed property, a type change, a split or merged entity — needs `WorkoutSchemaV2` and a stage, and then the four rules at `Schema.swift:13-21` apply.

## Backups and the store

Export/import is its own page ([[Import and Export]]); the points that touch the schema: the backup `formatVersion` is 4 (`ExportImportService.swift:21`), each version added optional DTO fields so older backups still decode (`:40-58`), restore is additive by id ("already exists" rows are skipped), and after restoring it runs the same cleanups as launch plus `ExerciseStructureMigration` so a pre-structure backup is converted on the way in (`:475-490`). Audit events are restored before the import's own `import.performed` entry (`:467-473`).

## What a developer must never do

| Never | Why | Source |
|---|---|---|
| Rename an enum case's `rawValue` (`DataSource`, `SectionType`, `SessionStatus`, `ExerciseKind`, `PerSide`, `Intensity`, `Implement`, `CardioIntensity`, `PerceivedEffort`, `RecurrenceFrequency`, `WeightUnit`, `DistanceUnit`) | Persisted records store the raw string; a renamed case decodes to the fallback (`?? .user`, `?? .strength`, …) or to `nil`. "Add new cases instead of renaming." | `WorkoutTracker/Models/Enums.swift:6-7` |
| Change `PRODUCT_BUNDLE_IDENTIFIER` or regenerate the project with a different `bundleIdPrefix` | The store is per bundle id; the user's history "stays behind with the old one". | `project.yml:11-13`, `:17`, `:35` |
| Delete or recreate the store to recover from an open failure | History is protected; the app deliberately `fatalError`s instead. Have the user export first. | `AppContainer.swift:19-23`, `:47-57` |
| Add a `MigrationStage` that deletes session records or rewrites snapshot fields | Rules 1–2 of the schema header; `test17_migrationPlanIsSafe` will fail until the test is consciously updated. | `Schema.swift:13-16`; `MigrationIntegrityTests.swift:69-80` |
| Add a non-additive field without a new `VersionedSchema` and stage | The plan only knows V1; a destructive lightweight change would run unreviewed. | `Schema.swift:7-11` |
| Add a new `@Model` without listing it in `WorkoutModels.all` | The schema is built from that list; an unlisted model is not in the store. | `Schema.swift:27-28` |
| Name a stored property `entity` on a model | It shadows the managed-object backing and corrupts schema generation. | `WorkoutTracker/Models/Events.swift:73-76` |
| Ship a launch task that is not idempotent | Every launch task runs on every launch (or once per `cleanupVersion`) and again after every import. | `ExerciseStructureMigration.swift:19-22`, `CatalogSyncService.swift:301-318` |
| Construct a second `ModelContainer` in the test host | Crashes SwiftData on some SDKs; `WorkoutTrackerApp.init` skips the live container under XCTest. | `WorkoutTrackerApp.swift:25-39` |

Releases and the version numbers in `project.yml` / `project.pbxproj` are covered in [[Versioning and Releases]].

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **`Schema.swift:21` tells a future migrator to add a test "in MigrationSafetyTests".** No file of that name exists in `WorkoutTrackerTests/`. The tests that guard the plan live in `WorkoutTrackerTests/MigrationIntegrityTests.swift` (`test17_migrationPlanIsSafe`, `test17_containerBuildsFromVersionedSchema`, `test17_lockedSnapshotStableAcrossRoutineChange`).
2. **`README.md:138` and `:231` present "explicit versioned migrations" as the mechanism that keeps upgrades from erasing activity.** The plan is pinned (`Schema.swift:73-81`) but has never had a stage; in practice every upgrade so far has relied on additive defaults plus idempotent launch tasks (`WorkoutTrackerApp.swift:45-59`, `ExerciseStructureMigration.swift`). The README is not wrong about intent, but the migration plan has not yet done any migrating.
3. **`DataIntegrityService.swift:513-514` says `DataSafetyRepair.autoRepair` runs "at launch, after every import, and from the check screen's Fix button".** `WorkoutTrackerApp.init` (`WorkoutTrackerApp.swift:36-65`) does not call it; it runs after imports (`ExportImportService.swift:490`) and from the check screen. The launch comment at `WorkoutTrackerApp.swift:46-48` says the opposite, explicitly: "The Data Safety repairs run on import only."
4. **`AppContainer.swift:62-63` describes the store path as "Application Support/default.store".** That is the location the DEBUG reset helper assumes; the live configuration passes no URL, so the actual location is whatever SwiftData's default resolves to on the device. It was not verified from a device for this page.
5. **`project.yml:25-26` carries `MARKETING_VERSION: "1.1"` and `CURRENT_PROJECT_VERSION: 4`**, which match all four build configurations in `project.pbxproj` (`:318`, `:336`, `:351`, `:369`, `:383`, `:387`, `:402`, `:406`). No `CHANGELOG.md` exists yet; `CLAUDE.md` says the first release under the versioning rule will create it. Not a code discrepancy, noted so the next release does not look for a file that is not there.
