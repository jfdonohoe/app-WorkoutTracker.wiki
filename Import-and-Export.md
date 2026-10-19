Sets keeps all of its data on the device, so the only way data gets in or out is the **Import / Export** screen (Settings › Backup › Import / Export, `WorkoutTracker/Views/SettingsView.swift:57-60`). It offers four routes: a JSON backup that captures everything and restores non-destructively, two CSV importers (one for the exercise library, one for routines), and a one-tap Google Sheet import that runs those same importers over a shared sheet's tabs plus a two-week schedule. Every importer validates the whole file before it writes anything, and none of them ever changes a finished workout. Everything on this page was read from `main` at `61d4b44` (2026-10-19); see [[Data Model]] for the records named here and [[Demo Data and Data Safety]] for the check that runs after each import.

## The screen

`WorkoutTracker/Views/ImportExportView.swift` is a single `List` with five sections, in this order (`:76-231`):

| Section | Controls | Footer (verbatim summary) |
|---|---|---|
| Google Sheet (`:77-128`) | Link field (persisted in `@AppStorage("googleSheetLink")`, `:42`), **Import from Google Sheet** button (disabled until the link parses, `:95`), result rows for Exercises / Routines / Schedule / Photos | One run reads every exercise tab, then Routines, then Schedule; nothing is imported if any row has a problem; a filled Schedule tab replaces every current and future scheduled workout; share the sheet as "Anyone with the link" (Viewer) (`:127`) |
| Export (`:130-146`) | **Include demo data in export** toggle (default on, `:18`), **Create backup (JSON)**, then a **Share backup file** `ShareLink` | "Creates a JSON file with all workout data needed to restore later." (`:145`) |
| Import (`:148-164`) | **Import from backup file** | "Safe import: existing records are kept as-is and only new records are added. Afterwards the usual cleanups and automatic data-safety repairs run on the result." (reworded in commit dcc1f53; it previously said "nothing is overwritten") |
| Exercises from CSV (`:166-201`) | Group picker (Strength / Cardio / Stretching), **Get … template** / **Share … template**, **Import … exercises** | Per-group column list from `exGroupFooter` (`:62-73`) |
| Routines from CSV (`:203-230`) | **Get routines CSV template**, **Import routines from CSV** | Long footer on matching, `order`, sections, `setK` and cooldowns (`:229`) |

One shared `.fileImporter` serves the three file imports because several modifiers on one view conflict (`:22-27`, `:233-239`); backups accept `.json`, CSVs accept `.commaSeparatedText`, `.plainText`, `.text` and `.data` (`:58-60`). Every import and every export ends with `checkDataSafety`, which runs `DataIntegrityService.runAll()` and presents `DataSafetyCheckView` as a sheet only when a check `needsAttention` (`:245-253`, `:240-242`). An export still produces the file even when the check fails; the sheet's caption then reads "Your backup was created, but it includes these problems. Fix them, then create a new backup." (`:259-260`).

## JSON backups

### File format

`BackupDocument` in `WorkoutTracker/Services/ExportImportService.swift:17-116` is the stable JSON shape. The encoder writes ISO 8601 dates, pretty-printed with sorted keys (`:134-139`); the decoder reads ISO 8601 (`:140-144`). The file is written to the temporary directory as `WorkoutBackup-<ISO timestamp with ':' replaced by '-'>.json` and handed to the share sheet (`:241-247`).

Top-level keys: `formatVersion` (currently `4`, `:21`), `exportedAt` (`:22`), and one flat array per record type (`:24-43`): `locations`, `machines`, `settingDefs`, `exercises`, `exerciseDefaultSets`, `routines`, `versions`, `sections`, `routineExercises`, `routinePlannedSets`, `sessions`, `sessionExercises`, `sessionSets`, `sessionMachineSettings`, `corrections`, `schedules`, `auditEvents`. Parent links are plain ids (`machineId`, `versionId`, `sessionId`, …), not nesting.

### What is included

`makeBackup(includeDemo:)` (`:150-234`) walks every model type and keeps a record when `includeDemo` is true or its `source == .user` (`keep`, `:152`). With the toggle off, demo-origin records are left out entirely. The audit log is exported because "it is the only record of WHEN data-safety-relevant things happened" (`:224-227`). Soft-deleted records are exported with their `deletedAt` set; the export does not filter them.

Not written any more: an exercise's `defaultRest` (`ExerciseDTO.defaultRest` is "Read from older backups only; no longer written (rest is per routine)", `:53-54`).

### Version history

The code never branches on `formatVersion`: the only reference is its declaration (`:21`). Compatibility comes from every later field being `Optional` with a `nil` default, because Swift's synthesized `Codable` throws on a missing key and does not fall back to a property default (`:87-91`).

| Version | Added | Where |
|---|---|---|
| 1 | The base shape above. Session exercises carried only name, section, order, rest, notes, `isAddedDuringWorkout`. Because cardio and stretching exercises have no set rows, a v1 backup "silently rendered every cardio and stretching entry as 'skipped' on restore" | `:80-85` |
| 2 | `auditEvents` (`:40-43`); on `SessionExerciseDTO`: `groupIndex`, `startedAt`, `endedAt`, `durationMinutes`, `intensity`, `holdSeconds`, `sides`, `rounds`, `markedCompleteAt` | `:92-100` |
| 3 | `ExerciseDTO.machineIdsRaw`, `countTimerSeconds` (`:55-56`); `ExerciseDefaultSetDTO.machineId` (`:67`); `SessionExerciseDTO.countTimerSeconds` (`:101-102`) | |
| 4 | The exercise structure: `ExerciseDTO.kind`, `reps`, `sets`, `perSide`, `perSideCustom`, `weight`, `implement`, `addedWeight`, `prop`, `distance`, `workSeconds`, `recoverySeconds`, `effort`, `varyBySet`, `photoSetInApp` (`:57-66`); `MachineDTO.weight` (`:49-50`); the workout's copy on `SessionExerciseDTO` (`kind`, `reps`, `setCount`, `perSide`, `perSideCustom`, `workSeconds`, `recoverySeconds`, `effort`, `plannedDistance`, `actualDistance`, `:103-107`); `SessionSetDTO.side` (`:110-111`). Per-exercise rest stopped being written | `:18-21` |

Other optional fields that arrived without a version bump: `MachineDTO.photoData` (`:47-48`), `VersionDTO` and `SessionDTO` per-type rests (`:70-71`, `:75`), `SessionDTO.distanceUnit` (`:75`), `ScheduleDTO.exceptionDatesRaw` (`:115`).

### How an older backup imports

- **v1 session exercises**: each missing v2 field "falls back to the same default the model itself declares — that restore is exactly as lossy as the v1 file, and no worse" (`:412-424`). Pinned by `WorkoutTrackerTests/ExportCompletenessTests.swift` `test20_version1BackupStillImports`, which strips the v2 keys from a fresh export and checks the defaults land.
- **No `kind` (pre-v4)**: exercises restore with an empty `kindRaw` (`:310`) and `ExerciseStructureMigration(context).run(log:)` gives them one after the restore (`:485-486`); session exercises without a kind "keep reading the fields above" (`:425-427`). Round-trip of the v4 structure is pinned by `WorkoutTrackerTests/BackupV4Tests.swift` `testStructureSurvivesBackupAndRestore`.
- **No `distanceUnit`**: filled by `WorkoutRepository.freezeDistanceUnits()` after the restore (`:404`, `:483-484`).
- **`defaultRest`** on an older exercise: read into the model's `defaultRest` (`d.defaultRest ?? 90`, `:303`); a v4 file carries none, so every restored exercise gets 90.

### Merge and restore rules

`restore(_:logImport:)` (`:262-496`) is the only path into the store for a backup; `importJSON` just decodes and calls it (`:251-253`). The rule stated in the header is "any record whose id already exists is SKIPPED, never overwritten" (`:5-9`), and `ImportResult` reports `Added N record(s), skipped M existing.` (`:118-122`). Beyond the id check there are ownership rules:

| Records | Rule | Lines |
|---|---|---|
| Locations, machines, setting definitions, routines, schedules, audit events | Added if the id is new; otherwise counted as skipped | `:269-292`, `:334-340`, `:460-473` |
| Exercise default sets | Added only for an exercise this restore created. If the exercise already exists "the device's copy wins and the backup's sets are skipped with it" — merging by id used to turn 2 sets into 4 because saving sets gives rows new ids | `:293-331` |
| Routine versions | Added if new, but `isActive` is honoured only when the routine itself was restored in this run; a version arriving for a routine already on the device "is added as history, not made active alongside it (which left two active versions)" | `:342-356` |
| Sections, routine exercises, planned sets | Only under a version / section / routine exercise created by this restore, so "a section or exercise deleted there isn't brought back" | `:357-387` |
| Sessions and their exercises, sets, machine settings, corrections | Children only under a session this restore created: "a workout already on the device keeps exactly what it has (a locked one holds its values forever)" | `:388-459` |
| Audit events | Restored before this import's own `import.performed` entry so the log reads chronologically | `:467-473`, `:492-494` |

Lookups go through a per-restore id index built once per type (`:506-517`), replacing a per-record fetch-and-scan that "made a large restore quadratic".

Tests: `WorkoutTrackerTests/DemoExportImportTests.swift` `test16_importIsNonDestructive` (re-importing the same backup skips everything and leaves a local edit alone), `WorkoutTrackerTests/RestoreSetMergeTests.swift` (`testRestoringOlderBackupKeepsCurrentExerciseSets`, `testRestoringOlderBackupKeepsCurrentRoutinePlannedSets`, `testRestoringIntoEmptyStoreBringsSets`), `WorkoutTrackerTests/DataSafetyRepairTests.swift` `testMergeRestoreKeepsDevicesActiveVersion`, `WorkoutTrackerTests/ExportCompletenessTests.swift` `test21_reimportDoesNotDuplicateAuditEvents`.

### What runs after a restore

In order (`:475-494`):

1. `CatalogSyncService.pruneExercisesMissingFromLibrary()` — drops routine entries for exercises deleted from the library (`WorkoutTracker/Persistence/CatalogSyncService.swift:225-257`).
2. `CatalogSyncService.removeDuplicatePlannedSets()` — cleans duplicate planned-set rows left by restores before 2026-10-16 (`:262-298`). Pinned by `WorkoutTrackerTests/DuplicatePlannedSetTests.swift` `testRestoringBackupWithDuplicatesEndsClean`.
3. `WorkoutRepository.purgeDiscardedWorkouts()` — abandoned workouts with nothing done are dropped (`WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift` `testRestoringBackupWithAbandonedWorkoutDropsIt`).
4. `WorkoutRepository.freezeDistanceUnits()`.
5. `ExerciseStructureMigration.run(log:)`.
6. `DataSafetyRepair.autoRepair()` — only when `logImport` is true; demo seeding passes `false` so no repair entry "would be logged as the user's and outlive Delete Demo Data" (`:487-490`; `WorkoutTrackerTests/LaunchCleanupTests.swift` `testDemoSeedingLogsNoRepairs`).
7. An `import.performed` audit event (`:492-494`).

`ImportExportView.handleImport` then saves and opens the Data Safety Check if anything still needs the user (`ImportExportView.swift:273-278`). Steps 1–4 and 6 modify or delete existing records when they find damage, which is narrower than the Import footer's "nothing is overwritten" (see Discrepancies).

## CSV: the exercise library

### Templates

One template per group, written to the temporary directory and shared (`WorkoutTracker/Services/CSVExerciseImporter.swift:106-146`): `StrengthExercisesTemplate.csv`, `CardioExercisesTemplate.csv`, `StretchingExercisesTemplate.csv`. The strength template's `^` row gives Leg Press a second machine (`:109-113`). `WorkoutTrackerTests/CSVKindImportTests.swift` `testEveryExerciseTemplateImportsWithKinds` imports all three.

### The `kind` column

Both CSV importers share `WorkoutTracker/Services/CSVExerciseFields.swift`. A row with a `kind` is described by that kind's own fields; a row without one uses the older columns and `ExerciseStructureMigration` picks its kind after import (`:5-8`). `kind` is matched after lowercasing and stripping spaces, hyphens, underscores and slashes, so `free_weight`, `Free weight` and `freeWeight` all match (`:236-249`). The CSV spellings (`:225-232`) and the kinds per group (`WorkoutTracker/Models/ExerciseKinds.swift:31-35`):

| Group | `kind` values |
|---|---|
| strength | `machine`, `free_weight`, `bodyweight`, `hold` |
| cardio | `steady`, `distance`, `intervals`, `calisthenics` |
| stretching | `static`, `dynamic` |

A kind from another group is an error (`CSVExerciseFields.swift:141-145`; `testKindMustBelongToTheGroup`). A filled column that the row's kind does not use is an error, "so a value is never silently dropped" (`:28-29`, `:150-154`; `testColumnTheKindDoesNotUseIsAnError`). A row with no `kind` that fills a current-structure column is also an error (`:130-135`; `testRowWithoutKindRejectsCurrentColumns`).

### Column contract (rows with a `kind`)

All columns except `exercise` and `kind` are optional; blank takes the kind's default (`:10`, defaults `:56-76`). Which kinds read which column, from `columnKinds` (`:92-114`), with the accepted range (`:179-189`):

| Column | Used by | Values |
|---|---|---|
| `reps`, `sets` | machine, free_weight, bodyweight, hold, static, dynamic, calisthenics | `reps` 1…50, `sets` 1…10 (`PickRange`, `ExerciseKinds.swift:171-174`) |
| `per_side`, `per_side_custom` | the same set kinds | `single`, `left_right`, `alternating`, `forward_back`, `right_center_left`, `custom`; `custom` requires `per_side_custom` text and the text is an error otherwise (`:192-202`) |
| `weight` | machine, free_weight | number ≥ 0; for Machine it is stored on the machine (`machineWeight`, `:284`), for Free weight on the exercise (`:269`) |
| `implement` | free_weight | `barbell`, `dumbbell`, `kettlebell`, `band`, `plate` |
| `added_weight` | bodyweight | number ≥ 0 |
| `hold_seconds` | hold, static | 1…600 |
| `prop` | static | free text |
| `timer_seconds` | dynamic | 5…600 (blank = estimated from reps, `:21`) |
| `duration_min` | steady | 1…300 |
| `distance` | distance | number > 0, in the user's distance unit |
| `work_seconds`, `recovery_seconds`, `rounds` | intervals | 1…600, 0…600, 1…20 |
| `effort` / `intensity` | steady, distance, intervals | `easy`/`moderate`/`hard`/`max`; the older `intensity` (`low`/`moderate`/`high`) is mapped (`:210-219`); both filled is an error |
| `machine` | machine, steady, distance, intervals | machine name; a Machine row with no name gets a machine named after the exercise (`:287-291`) |
| `machine_settings`, `settingK_label`/`settingK_value` | machine, steady, intervals (`settingKinds`, `:85`) | K = 1…`Machine.maxSettings` = 10 (`WorkoutTracker/Models/Catalog.swift:90`); a value in 0…15 (`MachineSettingDefinition.valueRange`, `Catalog.swift:154`) is a slider pick, anything else free text (`CSVExerciseImporter.swift:636-657`) |
| `sides` | nobody | the older stretching column; use `per_side` (`:105`) |
| `notes`, `photo_url` | all | `photo_url` is a web image (jpg/png/gif) fetched after import (`:245`, `:558-584`); Google Drive share links are rewritten to direct-download and thumbnail endpoints (`:606-622`) |

In a library file, `setK_reps`/`setK_weight` are rejected on a row with a kind: "a row with a kind uses reps, sets and weight" (`CSVExerciseFields.swift:155-159`).

### Older rows (no `kind`)

Required columns and per-group fields (`CSVExerciseImporter.swift:201-211`, `:276-314`): strength needs `set1_reps` and `set1_weight` and reads as many `setK` pairs as the header defines; cardio needs `duration_min` and `intensity`; stretching needs only `exercise`, with optional `hold_seconds`, `sides` (1 or 2), `rounds`. `testOlderFormatStillImports` covers this path. Older rows are never used to overwrite an existing exercise; they are skipped (`:253-255`, `:351-353`).

### Extra machines (`^` rows)

A row with `^` in the `exercise` column adds a machine to the exercise above it, filling only `machine`, `weight` and `settingK_*` (`WorkoutTracker/Services/GoogleSheetImport.swift:316-323`, `:399-416`). A file's own `^` rows are split out the same way as a sheet's, but only when the header has a `kind` column (`CSVExerciseImporter.swift:182-194`, `:240-242`). Only a Machine exercise may have more than one machine, and two machines of one exercise cannot share a name (`:263-274`). Tests: `WorkoutTrackerTests/GoogleSheetImportTests.swift` `testCaretRowAddsAMachine`, `testCaretRowOnlyForMachineKind`, `testDuplicateMachineNamesAreRejected`; `GoogleSheetRunTests.swift` `testACaretRowNeedsAKindColumn`.

### How existing exercises are matched and what is overwritten

- **Match key**: exercise name + group, among live exercises whose `source == .user` only. "A demo exercise with the same name is not a match, so the user gets their own copy" (`:321-329`). Two rows naming the same exercise in one file are an error when replacing (`:253-262`; `testRepeatedExerciseIsRejectedWhenReplacing`).
- **Screen behaviour**: the file import passes `replaceExisting: true` (`ImportExportView.swift:388-389`), the same as the sheet. A row with a kind therefore overwrites the matched exercise in place (`replaceDefinition`, `:476-510`): kind and fields (`fields.apply`, `CSVExerciseFields.swift:262-281`), `notes` only when the file has a `notes` column, `varyBySet` reset to false, machines matched by name (case-insensitive) and updated, new names get new machines, machines no longer listed are "unlinked but kept, as history may reference them" (`testDroppedMachineIsUnlinkedNotDeleted`). Settings are matched by label; unmatched definitions are soft-deleted (`replaceSettings`, `:512-539`). A Distance exercise's machine keeps its settings (`:498-500`).
- **Unchanged detection**: a `definitionSignature` before and after decides between `exercisesUpdated` and `exercisesUnchanged`, and an unchanged exercise keeps its old `updatedAt` (`:341-350`, `:432-458`).
- **Propagation**: every updated exercise is pushed into routines and in-progress workouts by `CatalogSyncService.reconcileExercise` — "never into finished workouts" (`:416-419`). `testReimportUpdatesInPlaceAndKeepsHistory` pins that the id, history and routines survive.
- **Photos**: an existing exercise's `photo_url` is fetched again; it fills a missing photo and replaces one whose image changed, but a photo set in the app (`photoSetInApp`) is left alone (`:354-361`, `:586-594`; `WorkoutTrackerTests/PhotoRefreshTests.swift`).
- Without `replaceExisting` (the default used by tests, not the screen) an existing exercise is counted as `exercisesSkipped` (`:351-353`; `testFileImportStillSkipsExisting`).

Validation is all-or-nothing: pass 1 collects every error and throws `CSVImportError.invalidData` before pass 2 inserts anything (`:230-319`). The error text lists the first 10 problems (`WorkoutTracker/Services/CSVRoutineImporter.swift:135-138`). A `.csv` extension is required, and a 0-byte read is reported as unreadable with an iCloud hint (`:148-155`, `:130-132`).

## CSV: routines

### Template and columns

`CSVRoutineImporter.exampleCSV` (`CSVRoutineImporter.swift:163-172`) is written as `WorkoutRoutineTemplate.csv` (`:686-690`) and has five `setK` pairs. Header names are case-insensitive and may be in any order (`:229-233`); only `routine` and `exercise` are required (`:234-236`). `testRoutineTemplateImports` imports it.

| Column | Meaning | Lines |
|---|---|---|
| `routine` | Rows with the same name form one routine | `:61-63` |
| `order` | Whole number ≥ 1; fill it on every row of a routine or on none (none = file order); duplicates within a routine are errors; all order problems are reported together | `:297-305`, `:457-488`; `testOrderMustBeCompleteAndUnique` |
| `group` | `strength`, `cardio`, `stretch`/`stretching` (`:694-701`). Optional: blank takes the row's `kind`'s group, else the single group the exercise name is known in (library, the sheet's exercise tabs, or another row with a group or kind). Unknown or ambiguous names need it | `:265-275`, `:307-335`; `testGroupComesFromKindOrAnotherRow`, `testUnknownOrAmbiguousExerciseNeedsGroup` |
| `exercise` | Shared by name + group with the user's library and earlier rows | `:255-263`, `:512-564` |
| `kind` + its columns | Define a NEW exercise the current way (same columns as the library templates). A row for an exercise already in the library must use that exercise's kind or leave `kind` blank; two kinds for one name in a file is an error | `:354-364`; `testRoutineKindMustMatchLibraryExercise`, `testTwoKindsForOneExerciseInTheFileIsAnError` |
| `machine`, `machine_settings` | `machine_settings` is `Label=Value; Label2=Value2`, at most 10 entries | `:703-731` |
| `setK_reps`, `setK_weight` | One planned set per filled pair; reps > 0, weight ≥ 0; for a kind row the weight may be blank (= 0). Read for as many pairs as the header defines | `:250-253`, `:366-398`; `testBlankSetWeightIsZeroForKindsWithoutWeight` |
| `duration_min`, `intensity` | Cardio (older rows); on a `steady` kind row only a filled `duration_min` sets the section length | `:382-385`, `:400-410`; `testSteadyRowWithBlankDurationLeavesSectionLengthUnset` |
| `hold_seconds`, `sides`, `rounds` | Stretching (older rows) | `:412-427` |
| `set_cooldown` | Seconds ≥ 0, stored on that routine row's `restBetweenSets` (blank = the version's `defaultRestBetweenSets`). No timer reads it: rest between sets comes from the routine's Rest – Strength setting (TypeRests) | `:429-434`, `:663` |
| `exercise_cooldown` | Seconds ≥ 0 between exercises, one value per routine; if rows differ the largest wins | `:436-446`, `:601-604` |
| `notes` | Routine-exercise notes | `:352`, `:679` |

Each run of consecutive rows in the same group becomes one section, so a group can appear twice (`:622-633`; `testOrderWithoutGroupBuildsSectionsInRunOrder`). A cardio section's length is the first duration its rows give (`:627-629`; `testCardioSectionLengthComesFromTheFirstRowWithADuration`). When a strength row leaves its sets blank the exercise's own `effectiveDefaultSets` are used, else a single `10 × 0` starter set (`:665-675`).

### Existing routines

The screen passes `updateExisting: true` (`ImportExportView.swift:366`). An existing user routine (matched by name, `.user` source only, `:500-507`) is compared with the file on sections, exercise ids in order, and a cardio length or exercise cooldown the file fills (`version(_:matches:exerciseCooldown:)`, `:635-652`). Sets, set cooldowns and notes are not compared because "the library owns those" (`:65-71`). If anything differs the version is rebuilt — in a new version when `RoutineRepository.isReferencedBySession` says a workout was started from it (`:579-582`; `GoogleSheetRunTests.swift` `testAnEditedRoutineGetsANewVersionWhenAWorkoutUsedIt`), otherwise in place. A cardio length the file leaves blank keeps the routine's own (`:583-588`; `testABlankCardioLengthKeepsTheRoutinesOwn`). Routines not in the file are untouched; without `updateExisting` an existing routine is skipped (`:569-573`; `testRoutineCSVFileImportStillSkipsExistingRoutines` uses the default initialiser).

### Known limitation: `setK` lasts until the next library sync

`setK_reps`/`setK_weight` are written onto the routine's planned sets on import (`:663-679`). But routines follow the library: `CatalogSyncService.isStale` (`CatalogSyncService.swift:92-102`) compares each routine exercise's planned sets against the library exercise's default sets, and `reconcileRoutineExercises` rewrites them whenever they differ (`:49-89`). That reconcile runs every time the Routines, Workout (Today) or Calendar tab appears (`WorkoutTracker/Views/RoutineListView.swift:71-75`, `WorkoutTracker/Views/TodayWorkoutView.swift:182-189`, `WorkoutTracker/Views/CalendarView.swift:64-69`). The importer's header and the screen footer say so (`CSVRoutineImporter.swift`, `ImportExportView.swift`). `set_cooldown` is different since commit dcc1f53: it is stored on the row and left alone by sync, but no timer reads it, because rest between sets is the routine's Rest – Strength setting (`TypeRests`). Before that commit the sync also compared the row's rest with the exercise's constant `defaultRest` (90) and reverted it. `GoogleSheetRunTests.swift` `testRoutineSetsFromTheSheetDontCountAsAnEditAfterReconcile` pins that the reconcile does not then count as an edit on re-import. Accepted issue A-004 on [[Known Issues and Bug History]].

## Google Sheet import

### Fetching the sheet

`GoogleSheetImport.spreadsheetID(from:)` takes the id from `/spreadsheets/d/<id>` in the pasted link (`GoogleSheetImport.swift:78-83`; `testSpreadsheetIDFromLinks`). Tab ids are read from the sheet's public **`htmlview`** page, `https://docs.google.com/spreadsheets/d/<id>/htmlview`, by regex over its `{name: "…", pageUrl: "…", gid: "…"}` entries (`:246-254`, `:279-288`; `testTabIDsFromHTMLView`). Each tab is then downloaded with `export?format=csv&gid=<gid>` (`:256-263`), chosen over the by-name `gviz/tq` endpoint because that one "types each column by its majority and blanks the rest" (`:25-30`). Requests ignore the local cache (`:266`). Errors (`:36-64`, `:265-276`): HTTP 401/403 or a CSV body starting with `<` (a sign-in page) → "Couldn't read the sheet. In Google Sheets, tap Share and set General access to 'Anyone with the link' (Viewer)"; 404 → sheet not found; an empty tab list → `noTabList`; no recognised tab → `noImportTabs`; a tab whose header lacks `exercise` and `kind`, or whose rows carry another known kind → `wrongTab`. Hidden tabs are not listed on `htmlview` (`:244-245`).

### Tab layout

| Tab name | Contents |
|---|---|
| `Machine`, `Free weight`, `Bodyweight`, `Hold`, `Static`, `Dynamic`, `Steady`, `Distance`, `Intervals`, `Calisthenics` | One tab per `ExerciseKind.displayName` (`:72-75`, `ExerciseKinds.swift:39-50`), same columns as the library templates. A blank `kind` takes the tab's kind (`:378-386`; `testBlankKindTakesTheTabsKind`). `^` rows add machines (`:364-373`) |
| `Routines` | Same columns as the routines CSV (`:68`) |
| `Schedule` | The two-week cycle (`:70`, below) |

Any subset of tabs is accepted; a sheet with none of them is an error (`:119-121`). Tabs of one group are merged into one CSV with the union of their columns, and error messages are relabelled from merged line numbers to "`<Tab> row N`" (`:342-397`, `:419-434`; `testErrorsNameTheTabAndRow`).

### The run

`importAll` first saves, then performs the whole run in a scratch `ModelContext` on the same container that is never saved; only if that finds no problem does it run again in the real context and save (`:125-159`). Order inside `run` (`:163-224`): strength, cardio, stretching exercise tabs (`CSVExerciseImporter` with `replaceExisting: true, saves: false`), then the Routines tab (`CSVRoutineImporter` with `updateExisting: true` and the exercise tabs' names as `knownExercises`, `:197-209`), then the Schedule tab last "it names routines the Routines tab may have just added" (`:211-219`), then `ExerciseStructureMigration` (`:222`). Every tab's problems are collected before throwing (`:221`), and photos download after the save (`:157`). Tests: `GoogleSheetRunTests.swift` `testOneRunImportsEveryGroupThenRoutines`, `testAProblemOnAnyTabImportsNothing`, `testARollbackRestoresExistingExercisesAndRoutines`, `testRunningTheSameSheetAgainChangesNothing`.

The screen shows one result row each for Exercises, Routines (only if the sheet has that tab), Schedule and Photos, in the form "19 added · 16 updated · 3 unchanged" with zero counts left out (`ImportExportView.swift:102-123`, `:307-311`).

### The Schedule tab

`WorkoutTracker/Services/SheetScheduleImporter.swift` reads a `start_date` row (`YYYY-MM-DD`, or the US formats Sheets displays, `:174-185`) and a grid headed `day | week_1 | week_2` with one row per weekday (full or 3-letter names, `:167-171`). Week 1 is the Monday-to-Sunday week holding `start_date` (`:16`, `:116-119`). Each filled cell names a routine; the user's own routines are matched first, demo ones only if no user routine matches, and a name shared by two routines is an error (`:97-110`; `WorkoutTrackerTests/SheetScheduleTests.swift` `testADuplicateRoutineNameIsAProblemAndUserRoutinesWin`). An empty grid returns `nil` and changes nothing (`:113`; `testAnEmptyGridChangesNothing`).

A filled grid replaces every current and future `ScheduleRule`: rules starting today or later are soft-deleted, rules that started earlier and have no `untilDate` or one on/after today get `untilDate = yesterday` (`:121-135`). Past days and workout sessions are never touched (`:19-21`; `testItReplacesCurrentAndFutureSchedulesButNotThePast`). Each cell becomes one `ScheduleRule`, weekly with `interval: 2`, on that weekday, starting on the cell's first date on or after today (`:137-149`), with the routine's own source so a demo routine's schedule is demo (`:147`). The result row reads "N workouts every 2 weeks · from <date>" (`ImportExportView.swift:345-349`). An `import.sheet` audit event records the cycle (`:152-154`).

### What a sheet re-import overwrites, and what it keeps

A re-import overwrites the library definition of every exercise it lists (`replaceDefinition`), and `reconcileExercise` pushes that into every routine's active version and into the not-yet-done sets of unlocked workouts (`CatalogSyncService.swift:32-39`, `:110-130`). A routine version a workout was started from is never edited; the update goes into a new version (`:70-74`). Locked (finished) workouts are never touched: "History is frozen; only WorkoutCorrectionEvent may touch it" (`:12-15`; `WorkoutTrackerTests/CatalogSyncTests.swift` `testReconcileNeverTouchesLockedSession`). So if a workout recorded different sets than the sheet now prescribes, the sheet wins for the routine and the workout keeps its own record. This is by design; it is the accepted consequence of the library being the single source of truth for anything not yet completed (`:5-10`).

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **Import footer vs. post-restore cleanups.** The Import section says "existing records are kept as-is … nothing is overwritten" (`ImportExportView.swift:163`), and the file header says import "only ADDS records" (`:5-7`). `restore` is id-non-destructive, but it then runs `pruneExercisesMissingFromLibrary`, `removeDuplicatePlannedSets`, `purgeDiscardedWorkouts`, `freezeDistanceUnits`, `ExerciseStructureMigration` and `DataSafetyRepair.autoRepair()` (`ExportImportService.swift:475-490`), each of which can modify or delete records that were already on the device (duplicate planned-set rows, orphaned routine entries, abandoned workouts, lock timestamps, source markers, active flags).
2. **"setK_reps/setK_weight (up to 15)"** in the routines footer (`ImportExportView.swift:229`). The importer reads as many `setK` pairs as the header defines with no upper bound (`CSVRoutineImporter.swift:250-253`); the only 15 in the importer is the settings value range `0...15`. The template ships five pairs.
3. **"Per-exercise rest is no longer written — rest is set per routine"** (`ExportImportService.swift:18-20`) vs. `Exercise.defaultRest` still existing (`Catalog.swift:211-212`) and driving `CatalogSyncService.isStale` / `setPlannedSets` (`CatalogSyncService.swift:80-81`, `:98`). Because nothing assigns it, it is a constant 90, which is what makes a CSV `set_cooldown` revert at the next sync (see the Known limitation above). The backup not carrying it is harmless today only because it can never differ from 90.
4. **`CSVImportReport` doc comments** describe `exercisesUpdated` / `routinesUpdated` as "(Google Sheet import)" (`CSVRoutineImporter.swift:83-89`), but the screen's file imports pass `replaceExisting: true` and `updateExisting: true` too (`ImportExportView.swift:366`, `:388-389`), so the file imports also report updates. The importer headers are correct on this ("the Google Sheet and CSV file imports", `CSVExerciseImporter.swift:27-28`, `CSVRoutineImporter.swift:65-66`).
5. **Exercise CSV footer** says "an existing exercise (same name) is updated from the file" (`ImportExportView.swift:64`). In code the match is name + group among `.user` exercises only, and only a row with a `kind` updates; an older-format row is skipped (`CSVExerciseImporter.swift:253-255`, `:321-353`).
6. **`CSVExerciseImporter` header** still lists `setting1..4_label/value` for older rows (`:9-11`) while the parser and the next paragraph read K = 1…10 (`:16-17`, `:636-657`).
7. **README.md** names the app "Workout Tracker" throughout, while the display name is `Sets` (`project.yml:38`); README's "local import / export" and "Import / Export" scope entries (`README.md:196`, `:235`) match the code but do not mention the Google Sheet route.
