The exercise library is the catalog of reusable exercises (and the machines they are done on) that routines and workouts are built from. It lives under Settings ▸ Exercises, is edited in a single sheet-based editor whose fields change with the exercise's kind, and is the single source of truth that `CatalogSyncService` pushes into every routine's active version and every workout that is not yet locked. This page describes the library screen, the editor, the routine-editing UI that consumes the library, photos and artwork, library sync, and how the demo seed fills the library. Everything below was read from `main` at 61d4b44 (2026-10-19).

Related pages: [[Routine Versioning and Immutability]], [[Data Model]], [[Running a Workout]], [[Settings]], [[Demo Data and Data Safety]].

## Where the library lives

- Settings ▸ Build ▸ Exercises pushes `ExerciseLibraryView` with the tab bar hidden (`WorkoutTracker/Views/SettingsView.swift:27-31`).
- The list queries every `Exercise` whose `deletedAt == nil`, sorted by name (`WorkoutTracker/Views/ExerciseLibraryView.swift:15`), and shows one section per `SectionType` in `allCases` order: Strength, Cardio, Stretching (`ExerciseLibraryView.swift:26-29`; order and display names in `WorkoutTracker/Models/Enums.swift:27-40`).
- Each row shows the name, a yellow "DEMO" capsule when `source == .seedDemo` (`ExerciseLibraryView.swift:67-71`), and the one-line `Exercise.summary` (`ExerciseLibraryView.swift:73`; summary rules in `WorkoutTracker/Models/Catalog.swift:354-387`).
- Empty state: "No exercises yet / Tap + to define an exercise." (`ExerciseLibraryView.swift:21-24`).
- Tapping a row opens the editor as a **sheet**, never a push. The comment explains why: the editor's `ForEach` over `@State` arrays looped at 125% CPU when pushed without its own `NavigationStack` (`ExerciseLibraryView.swift:31-32`, `WorkoutTracker/Views/ExerciseEditorView.swift:15-20`).
- Swipe-to-delete is a soft delete: it sets `deletedAt`/`updatedAt`, then removes the exercise from every routine's active version and from every unlocked workout that has no work logged on it (`ExerciseLibraryView.swift:77-85`; cascade in `WorkoutTracker/Persistence/RoutineRepository.swift:298-319` and `WorkoutTracker/Persistence/WorkoutRepository.swift:579-597`). Locked history is never touched.

## The exercise editor

`ExerciseEditorView` (1008 lines) creates or edits one library `Exercise`. It is presented as `.sheet { NavigationStack { … } }` with Cancel/Save; Save is disabled until the trimmed name is non-empty (`ExerciseEditorView.swift:184-192`). Title is "New Exercise" or "Edit Exercise" (`:182`).

### Form order

1. **Exercise**: Name; Category (a picker only for a new exercise without a forced group, otherwise a read-only label); Type (`ExerciseKind.kinds(in: category)`) (`ExerciseEditorView.swift:140-155`).
2. **Kind-specific fields** (`:253-371`, see table below).
3. **Machine blocks** for Machine, Steady and Intervals kinds (`:159-161`, `:131-133`).
4. **Photo** section when there are no machine blocks, or the cardio machine is unnamed (`:162-164`).
5. **Notes** (`:166-169`).
6. **Delete exercise** card, existing exercises only; the dialog says "It will be removed from your library and your routines. Past workouts that used it are unaffected." (`:173-179`, `:193-198`).

### Categories and kinds

`ExerciseKind` (`WorkoutTracker/Models/ExerciseKinds.swift:14-27`):

| Category (`SectionType`) | Kinds (display name) | Default kind for a new exercise |
|---|---|---|
| Strength | Machine, Free weight, Bodyweight, Hold | Machine |
| Stretching | Static, Dynamic | Static |
| Cardio | Steady, Distance, Intervals, Calisthenics | Steady |

Default kinds: `ExerciseKinds.swift:60-66`. Picking a category or type applies that kind's defaults; loading a saved exercise does not (`ExerciseEditorView.swift:230-249`).

### Fields and defaults by kind

Defaults come from `applyDefaults(for:)` (`ExerciseEditorView.swift:758-778`). Pick lists come from `PickRange` (`ExerciseKinds.swift:171-177`): Reps 1–50, Sets 1–10, Rounds 1–20.

| Kind | Fields shown (`ExerciseEditorView.swift:254-371`) | Defaults |
|---|---|---|
| Machine | Reps, Sets (hidden when varying), Per side, Vary by set; weight lives on each machine block | 10 reps, 3 sets, Single |
| Free weight | Reps, Weight (step 5), Sets, Per side, Implement (None/Barbell/Dumbbell/Kettlebell/Band/Plate), Vary by set; footer "For dumbbells, the weight is per hand." | 10 reps, 3 sets, Single |
| Bodyweight | Reps, Per side, Sets, Added weight (step 5), Vary by set | 10 reps, 3 sets, Single |
| Hold | Hold time, Reps, Per side, Sets; footer "Reps is the number of holds in each set." | 30 s, 1 rep, 3 sets, Single |
| Static (stretch) | Hold time, Reps, Per side, Sets, Prop | 30 s, 1 rep, 1 set, Left/Right |
| Dynamic (stretch) | Reps, Per side, Sets, Timer per side (5–600 s, step 5; estimated from reps until set) | 10 reps, 1 set, Left/Right |
| Steady | Duration (5–300 min, step 5), Intensity | 20 min, Moderate |
| Distance | Distance (step 0.25 mi or 0.5 km), Intensity, Machine name (optional) | Moderate |
| Intervals | Work time, Recovery time, Rounds, Intensity; footer "Intensity applies to the work time." | 30 s / 30 s / 8 rounds, Hard |
| Calisthenics | Reps, Sets, Per side | 15 reps, 3 sets, Single |

- Seconds steppers run 5–600 in steps of 5 (`ExerciseEditorView.swift:484-486`).
- The distance step is `DistanceUnit.step` (`ExerciseKinds.swift:197`); weight and distance units are labels from Settings (see [[Settings]]).
- Per side options: Single, Left/Right, Alternating L/R, Forward/Back, Right/Center/Left, Custom… (`ExerciseKinds.swift:83-102`). Sides cycle within a set (`ExerciseKinds.swift:81-82`, `:206-214`).
- The dynamic-stretch timer estimate is `max(10, reps × 3)` seconds (`Catalog.swift:452-464`).
- On save, fields the kind does not use are cleared: weight/implement (Free weight only), added weight (Bodyweight only), prop (Static only), distance (Distance only); rounds is kept only for Intervals (`ExerciseEditorView.swift:851-863`).

### Default rest

`Exercise.defaultRest` still exists and defaults to 90 s (`Catalog.swift`), but since commit dcc1f53 nothing reads it: it is a legacy field kept so existing stores and older backups load. No control in `ExerciseEditorView` edits it. Rests are set per routine, per exercise type, in the routine editor and workout screens (`WorkoutTracker/Views/RestSettingsSections.swift`, `WorkoutTracker/Models/TypeRests.swift:29-32`: strength 60/60, stretching 5/5, cardio 60/0).

### Vary by set

"Vary by set" is a toggle on Machine, Free weight and Bodyweight exercises only (`ExerciseKind.supportsVaryBySet`, `ExerciseKinds.swift:68-70`; pinned by `WorkoutTrackerTests/VaryBySetTests.swift:30` `testOnlyStrengthKindsVary`).

- Turning it **on** expands today's Sets × Reps @ weight into that many numbered rows, each with its own weight (0–2000, step 5) and reps (`ExerciseEditorView.swift:376-391`, `:427-454`). "Add set (copies last)" is disabled at 10 sets (`:449-453`). Deleting the last row leaves one row (`:445-448`).
- Turning it **off** asks "Use the same for every set?" and, on confirm, collapses to set 1's values and the row count (`:200-205`, `:403-417`).
- For Machine exercises each machine has its own set list; a new machine starts with the default machine's rows (`:111-112`, `:555-558`). Changing type while varying carries the rows across (`:393-401`).
- On save the rows become `ExerciseDefaultSet` records per machine; an empty list gets Sets × Reps at that machine's weight (`:909-932`). `ExerciseLegacyFields.write` keeps Reps/Sets/weight in step with set 1 (`WorkoutTracker/Persistence/ExerciseStructureMigration.swift:191-209`, `:232-241`).
- In lists the summary shows a range, e.g. "3 sets · 90–110 lb × 6–10" (`SetRangeText`, `ExerciseKinds.swift:216-236`; `Catalog.swift:361-363`; `VaryBySetTests.swift:177` `testSummaryShowsRanges`).
- In the routine editor there is no vary control: a routine only lists which exercises, in what order; the rows are copied from the exercise when the routine is reconciled (`WorkoutTracker/Views/RoutineEditorView.swift:37-39`; `WorkoutTracker/Persistence/CatalogSyncService.swift:82-83`; `VaryBySetTests.swift:73` `testRoutineAndWorkoutGetTheVaryingSets`).

## Machines

A machine belongs to one exercise; two exercises' machines may share a name but are separate records with their own weight and settings (`Catalog.swift:74-77`). `Exercise.machineIds` lists every machine, primary first; `machineId` is always the first entry (`Catalog.swift:192-199`, `:306-320`).

- Machine exercises show one block per machine with the machine name as a large bold header, a pencil menu (Rename…, "Names used before" from the same demo/user side), and, when there are several machines, a "DEFAULT" badge on the first or a "Set as default" button that moves a block to position 0 (`ExerciseEditorView.swift:568-622`, `:643-662`). The badge uses `Theme.neutralBadge`, not green, because it is not tappable (`:604-609`).
- "Add another machine" copies the default machine's weight and set rows and opens the rename dialog; the footer reads "For when the usual machine is taken. Each machine keeps its own weight and settings; you pick one during the workout." (`:552-565`).
- "Delete machine" (shown when there is more than one) only unlinks the machine on save; the record is never deleted because history may reference it (`:538-546`, `:897-899`).
- Steady and Intervals get one optional machine: the block starts as a "Machine (optional)" field and gains settings and a photo once named (`:514-520`, `:534-537`); Distance shows only a machine name field (`:348-351`) and leaves that machine's photo and settings untouched on save (`:888-893`).
- An unnamed machine is saved with a fallback name: the exercise name, or "Exercise N" when there are several (`:624-631`, `:876-886`).

### Machine settings

- Each machine holds up to `Machine.maxSettings = 10` labelled settings (`Catalog.swift:79-90`). The "Settings" row shows the count and expands to the list; "Add setting" disappears at the cap (`ExerciseEditorView.swift:664-692`).
- A setting is a label plus either a number from `PickRange.settingValue` or "Custom…" free text (`:694-713`; `ExerciseKinds.swift`). Since commit dcc1f53 `PickRange.settingValue` *is* `MachineSettingDefinition.valueRange` (0–15), the same range the in-workout pickers and CSV importers use; it was 1–20 at 61d4b44. Placeholders differ for machine ("Seat, Back…") and cardio ("Level, Incline…") settings (`:696`).
- Saving updates `MachineSettingDefinition` records in place and soft-deletes removed ones, because session snapshots and `CatalogSyncService` match definitions by id (`:952-991`). Tests: `WorkoutTrackerTests/MachineSettingsTests.swift:43` `test22_renamePropagatesButSpareLockedHistory`, `:76` `test24_deleteIsSoftAndSparesLockedHistory`, `:100` `test25_machineSettingCap`.

## Photos

- Every photo block has one button, "Add photo" or "Replace photo". If a camera is available a dialog offers Camera or Choose Photo; otherwise it goes straight to the library (`ExerciseEditorView.swift:717-740`). "Remove photo" appears when a photo is set (`:741-745`).
- Both pickers are presented from a single `.fullScreenCover(item:)` so a sheet and a cover never compete on the same view (`:116-121`, `:219-227`).
- `CameraPicker` wraps `UIImagePickerController` with `sourceType = .camera`; `PhotoLibraryPicker` wraps `PHPickerViewController` filtered to images, one selection, returning JPEG at quality 0.8 (`WorkoutTracker/Views/CameraPicker.swift:17-52`, `:57-90`). The camera capture is also saved as JPEG 0.8 (`ExerciseEditorView.swift:224`). They are deliberately not embedded in a Form because SwiftUI's `PhotosPicker` stalled the Simulator when built eagerly (`CameraPicker.swift:8-10`).
- Usage strings come from `project.yml`: `NSCameraUsageDescription` "Take a photo of an exercise or machine to attach to its definition." and `NSPhotoLibraryUsageDescription` "Choose an exercise or machine photo from your library."
- Storage: a Machine exercise keeps the photo on the machine (`exercise.photoData` is cleared), other kinds keep it on the exercise; Distance keeps its own (`:891`, `:900-901`). On load, an exercise-level photo is shown on the default machine so a save does not drop it (`:829-835`). `Exercise.photo(on:in:)` resolves machine photo first, then exercise photo (`Catalog.swift:467-479`). Both fields are `@Attribute(.externalStorage)` (`Catalog.swift:73`, `:206`).
- `photoSetInApp` records that the user chose the photo here, so a sheet/CSV import never replaces it (`:902-907`; `Catalog.swift:207-210`; `WorkoutTrackerTests/PhotoRefreshTests.swift:41` `testAPhotoSetInTheAppIsNotFetchedOrReplaced`).
- `AnimatedImageView` shows the data in a `UIImageView` (aspect-fit, no crop); multi-frame GIF data is rebuilt into a looping `UIImage.animatedImage`, frame delays under 0.011 s are clamped to 0.1 s, and the image is only re-decoded when the data changes, because decoding on every timer tick pegged the CPU (`WorkoutTracker/Views/AnimatedImageView.swift:37-71`). `aspectRatio(of:)` reads the pixel size for the `.aspectRatio` modifier (`:73-85`).

### Stretch artwork in `images/stretches`

`ls images/stretches` at 61d4b44 shows 16 PNGs plus an `optimized/` folder with the same 16 names, and an untracked `stretch_images.psd`:

arm_crossovers, half_kneeling_floor_rock, lying_figure_4_glute_stretch, lying_hamstring_stretch, lying_knees_to_chest, seated_hamstring_stretch, shoulder_circles_full_arm_circles, standing_calf_stretch, standing_chest_opener_cactus_arms, standing_hamstring_stretch, standing_hip_circles, standing_hip_flexor_stretch, standing_quad_stretch, standing_shoulder_lat_stretch, standing_torso_turns, standing_triceps_stretch (all `.png`).

They were added in commit 4ef32c4 "Stretch artwork: 16 named PNGs plus optimized set, old images removed". No Swift source, `project.yml` source list or `project.pbxproj` entry references this folder, so the PNGs are not bundled with the app. The only code paths that put a photo on an exercise are the editor above, a backup restore, and the `photo_url` column of a CSV or sheet import (`WorkoutTracker/Views/ImportExportView.swift:63`, `WorkoutTracker/Services/CSVExerciseImporter.swift:168`, `:245`). How these files reach an exercise was not found in the repository.

## Routines: list and editor

### Routine list

- Settings ▸ Build ▸ Routines shows `RoutineListView(embedded: true)` (`SettingsView.swift:21-26`); `embedded` skips a second `NavigationStack` (`WorkoutTracker/Views/RoutineListView.swift:16-30`).
- Rows: name, DEMO capsule, and "v{versionNumber} · {n} section(s)" from the active version (`RoutineListView.swift:38-57`).
- "+" creates a routine named "" with one Strength section and opens the creation editor in a sheet (`:78-88`); swipe deletes are soft (`:90-94`; `RoutineRepository.swift:277-282`).
- On appear every listed routine is reconciled with the library (`:71-75`).

### Routine editor

`RoutineEditorView` edits a routine's **active** version (`RoutineEditorView.swift:5-14`).

- **Version safety.** The first edit calls `ensureEditableVersion()`: if any non-deleted session references the active version, a new version is forked and a "Saving created a new version (vN). Past workouts are unchanged." notice appears; otherwise the active version is edited in place (`:334-344`, `:67-79`; `RoutineRepository.swift:128-180`).
- **Sections (groupings).** One `Section` per `RoutineSection` in order (`:83-90`). The toolbar "+" menu adds a grouping of any type; time-based groupings (cardio, stretching) start at 20 min (`:130-136`, `:354-360`; `Enums.swift:42-48`). A grouping header menu moves it up/down or deletes it, because SwiftUI lists cannot drag whole sections (`:222-236`, `:362-390`). Time-based groupings show a Duration stepper 0–120 min in steps of 5 (`:173-187`).
- **Rows.** Each row shows the exercise name and the library exercise's `summary` (`:189-200`). Tapping a row opens `ExerciseEditorView` for the library exercise itself; the comment says "changes apply to every routine that uses it" (`:191-199`, `:145-149`). Rows can be reordered within a grouping, swiped away, or moved to another grouping of the same type (`:202-216`, `:409-416`).
- **Add exercise** opens `ExercisePickerSheet` filtered to the grouping's type and the routine's demo/user source (`:138-144`, `:218-221`). `addExercise` seeds planned sets from `effectiveDefaultSets` (or one set of 10 reps at 0 if empty), uses the routine's `defaultRestBetweenSets` (or 60), then reconciles the exercise immediately so a later sync needs no new version (`:418-432`).
- **Rests** per exercise type sit after the groupings (`:88-89`, `:154-164`): Strength between sets / between exercises (0–600 s, step 15), Stretching between sides and sets (0–30 s) / between stretches (0–60 s), Cardio between sets / between exercises (0–600 s, step 15); 0 shows as "None" (`RestSettingsSections.swift:18-43`).
- **Schedule** section appears only when opened from the Calendar with `scheduleRoutineId` (`:81`, `:247-317`); see [[Calendar and History]] and [[Scheduling and the Today Screen]].
- **Creating.** With `isCreating`, Cancel deletes the routine outright and Save trims the name; swipe-down dismissal is disabled so a half-made routine cannot be left behind (`:117-129`, `:446-460`).
- **Delete routine** is a soft delete with the message "It will be removed from your routines. Past workouts are unaffected." (`:92-108`).

### Exercise picker (`RoutineEditorSupport.swift`)

`ExercisePickerSheet` lists non-deleted exercises of the same `DataSource` as the routine or workout and, when a group is given, only that group's type (`WorkoutTracker/Views/RoutineEditorSupport.swift:14-34`). Its "Create new exercise" opens the editor locked to that group and source (`:40-43`, `:68-70`). Pinned by `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift:75` `testPickerOffersOnlyExercisesOfTheSameSource`.

## Library sync (`CatalogSyncService`)

The catalog is "the single source of truth for exercise settings … for anything not yet completed" (`CatalogSyncService.swift:5-10`). A locked session is never touched; only `WorkoutCorrectionEvent` may change history (`:12-15`, `:336-338`).

### What it does

`reconcileExercise(id)` (`:32-39`), a no-op for a missing or soft-deleted exercise:

1. **Routines** (`:49-87`): for every `RoutineExercise` referencing the exercise in a live routine's active version that `isStale`, it writes `displayName`, `notes`, `machineId` (always the exercise's default machine) and replaces the planned sets with `exercise.defaultSets(for:)` at `exercise.defaultRest`. If a workout was started from that version, the update goes into a **new version** noted "Updated {name} from the library" (`:67-73`).
2. **Unlocked sessions** (`:113-136`): writes notes (and, until commit dcc1f53, `plannedRestBetweenSets`; no longer); if no work is logged, re-snapshots the machine and structure; set-based kinds have their undone sets re-planned **in place** position by position, keeping completed sets and dropping undone sets past the new prescription (`:149-178`); cardio and stretching re-snapshot the prescription until started.
3. **Machines** (`:186-221`): pushes each active setting definition into unlocked session exercises on that machine, updating by definition id, adding new ones, deleting ones whose definition was removed; ad hoc settings added mid-workout (no definition id) are left alone.

### When `isStale` triggers

`isStale` (`:92-102`) is true when a routine exercise differs from the library in any of: display name, notes, machine id, set count, planned-set count, or any planned reps/weight pair. Until commit dcc1f53 it also compared the row's `restBetweenSets` with `exercise.defaultRest`; rest is the routine's, so that comparison (and the version forks it caused) was removed and `ImmutabilityAndVersioningTests.test18b_syncLeavesRoutineRowRestAlone` pins it. An up-to-date routine is left alone and never forks a version (`:89-91`; `WorkoutTrackerTests/CatalogSyncTests.swift:177` `testReconcileEditsAnUnusedVersionInPlace`, `:154` `testReconcileForksAVersionAWorkoutUses`).

### When it runs

- Saving an exercise in the editor (`ExerciseEditorView.swift:935-936`) and adding one to a routine (`RoutineEditorView.swift:430`).
- Defensively on appear: routine list (`RoutineListView.swift:71-75`), routine editor on appear and after the exercise sheet closes (`RoutineEditorView.swift:110-113`, `:145-147`, `:326-332`), Calendar once per view lifetime (`WorkoutTracker/Views/CalendarView.swift:27-30`, `:62-68`), workout editor (`WorkoutTracker/Views/SessionEditorView.swift:79-82`).
- Write-through from a workout's set builder (`SessionEditorView.swift:119-139`).
- At launch, `runOneTimeCleanupsIfNeeded` runs `pruneExercisesMissingFromLibrary` and `removeDuplicatePlannedSets` once per `cleanupVersion` (currently 1, key `com.workouttracker.dataCleanupVersion`) (`:299-318`; `WorkoutTracker/App/WorkoutTrackerApp.swift:46-49`; `WorkoutTrackerTests/LaunchCleanupTests.swift:23`, `:43`). Every import runs them too (`:308-309`).

### What it overwrites and what it keeps

Overwritten in routines: name, notes, machine, planned sets, rest. Overwritten in unlocked workouts: notes, planned rest, undone sets, machine settings from definitions. Kept: locked sessions (`CatalogSyncTests.swift:47` `testReconcileNeverTouchesLockedSession`), completed sets (`CatalogSyncTests.swift:21`), the machine and structure of an exercise with work logged (`WorkoutTrackerTests/SplitAuditFixesTests.swift:139`, `:161`), ad hoc session settings, and old routine versions (`:55-57`). More coverage: `WorkoutTrackerTests/ImmutabilityAndVersioningTests.swift:110` `test07_catalogEditUpdatesRoutineInANewVersion`, `:129` `test08_lockedSessionUnaffectedByLaterCatalogEdit`, `WorkoutTrackerTests/LibraryMembershipTests.swift` (prune), `WorkoutTrackerTests/DuplicatePlannedSetTests.swift`.

## How the demo seed fills the library

`SeedDataService.seed()` restores `Resources/DemoData.json` through `ExportImportService.restore` with every UUID replaced by a fresh one, so demo records never collide with the user's own backup (`WorkoutTracker/Services/SeedDataService.swift:80-92`, `:116-135`). The JSON already carries `source == seedDemo` for its machines, exercises and routines (`:83-86`). It then schedules the first two routines (by name) on Monday and Thursday weekly and records two past sessions, 7 and 4 days ago (`:95-112`). The policy for when seeding happens (never after the user has their own data, unless re-seeded by hand) is in `:10-19` and `:49-66`; see [[Demo Data and Data Safety]].

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **Two different numeric ranges for machine settings.** `MachineSettingDefinition.valueRange = 0...15` (`Catalog.swift:152-154`) says "Every picker and the CSV importer read this so the range can't drift", and the in-workout pickers and CSV importers do (`WorkoutTracker/Views/WorkoutComponents.swift:225`, `WorkoutTracker/Views/SetBuilderSheet.swift:183`, `WorkoutTracker/Views/SessionExerciseSheet.swift:1250`, `CSVExerciseImporter.swift:650`, `WorkoutTracker/Services/CSVRoutineImporter.swift:724`). The exercise editor instead offers `PickRange.settingValue = 1...20` (`ExerciseEditorView.swift:704`, `ExerciseKinds.swift:175-176`). `WorkoutTrackerTests/MultiMachineAndGuidedTests.swift:305` `testSettingValuesStartAtZero` pins the 0-based range only.
2. **Rest per routine vs `Exercise.defaultRest`.** The routine editor states "Rest is set per routine (never per exercise)" (`RoutineEditorView.swift:155-156`) and the exercise editor has no rest control, yet `CatalogSyncService` treats `exercise.defaultRest` (90 s, no UI) as the source of truth for `RoutineExercise.restBetweenSets` and `WorkoutSessionExercise.plannedRestBetweenSets` (`CatalogSyncService.swift:83`, `:98`, `:118`). `RoutineEditorView.addExercise` first writes the routine's rest (or 60) and then calls reconcile (`:425-430`), which, if 60 ≠ 90, is stale and rewrites it. Whether those per-exercise fields drive any timer was not checked here (see [[Running a Workout]]).
3. `Catalog.swift:204-206` says the exercise photo is "(Strength & cardio only.)", but the editor shows the Photo section for every kind without machine blocks, including Static and Dynamic stretches (`ExerciseEditorView.swift:162-164`).
4. README.md "Product scope" lists an "Exercise and Machine Editor"; there is no separate machine editor. Machines are blocks inside `ExerciseEditorView` (`ExerciseEditorView.swift:5-10`).
5. README.md ends with an empty bullet ("-") at line 265 under "Testing the product rules".
6. `images/stretches` is present in the repo but referenced by nothing in the app or project files (see above).
