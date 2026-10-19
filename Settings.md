The Settings tab is a short list: links to the Routines and Exercises builders, two unit pickers, two workout toggles, the Import / Export screen, the Demo Data screen, and a version caption. Every setting is a `UserDefaults` value read through `@AppStorage`; there is no SwiftData model for settings. This page lists each setting with its key, default, storage and effect, as read from `main` at 61d4b44 (2026-10-19).

Related pages: [[Exercise Library and Machines]], [[Routine Versioning and Immutability]], [[Import and Export]], [[Demo Data and Data Safety]], [[Running a Workout]], [[Versioning and Releases]].

## Screen layout

`SettingsView` is the third tab ("Settings", `gearshape`) in `RootView` (`WorkoutTracker/Views/RootView.swift:35-38`). Selecting the tab, even while already on it, rebuilds its `NavigationStack` at the root (`RootView.swift:14-26`, `:36`). Every screen pushed from Settings hides the tab bar (`WorkoutTracker/Views/SettingsView.swift:22-23`).

Sections in order (`SettingsView.swift:19-77`):

| Section | Rows |
|---|---|
| Build | Routines → `RoutineListView(embedded: true)`; Exercises → `ExerciseLibraryView` (`:20-32`) |
| Units | Weight picker (lb / kg); Distance picker (mi / km); footer "Changes the label only; numbers you've saved aren't converted." (`:34-45`) |
| Workout | Timer sounds; Auto progress through stretches; footer explaining both (`:47-55`) |
| Backup | Import / Export → `ImportExportView` (`:57-61`) |
| Testing | Demo Data → `DemoDataView` (`:63-67`) |
| (no header) | Version caption, footnote, secondary colour, clear row background (`:69-76`) |

## Every setting

### Units

| Setting | Key | Default | Storage | Defined in |
|---|---|---|---|---|
| Weight | `settings.weightUnit` | `lb` | `UserDefaults` via `@AppStorage` | `WorkoutTracker/Models/ExerciseKinds.swift:181-190` |
| Distance | `settings.distanceUnit` | `mi` | `UserDefaults` via `@AppStorage` | `ExerciseKinds.swift:193-204` |

Effect:

- Both are labels only; stored numbers are never converted (`ExerciseKinds.swift:179-180`, `:192`). `WeightUnit.current` and `DistanceUnit.current` read the key directly for non-view code (`:187-189`, `:201-203`).
- The weight label appears in exercise summaries (`WorkoutTracker/Models/Catalog.swift:356`), the exercise editor steppers (`WorkoutTracker/Views/ExerciseEditorView.swift:30`, `:269`), and history rows (`WorkoutTracker/Views/WorkoutHistoryDetailView.swift:206`, `:212`).
- The distance unit also sets the Distance field's step: 0.25 for mi, 0.5 for km (`ExerciseKinds.swift:196-197`). A locked workout keeps the unit it was recorded in (`WorkoutTracker/Models/WorkoutSession.swift:68-76`; `WorkoutTracker/Persistence/WorkoutRepository.swift:371-388`), so changing this setting relabels only unlocked work. See [[Calendar and History]].

### Workout

| Setting | Key | Default | Storage | Defined in |
|---|---|---|---|---|
| Timer sounds | `settings.timerSounds` | on | `UserDefaults` (`object(forKey:) as? Bool ?? true`) | `WorkoutTracker/Models/WorkoutSettings.swift:11-25` |
| Auto progress through stretches | `settings.autoProgressStretches` | on | same | `WorkoutSettings.swift:16-19` |

`WorkoutSettings` is an `enum` of static accessors, not a `@Model`, despite living in `Models/` (`WorkoutSettings.swift:11`). Both flags are "true until the user turns it off" (`:21-24`). `WorkoutTrackerTests/StretchAutoProgressTests.swift:68` `testWorkoutSettingsDefaultToOn` pins the defaults.

Effect:

- **Timer sounds** off silences the countdown beeps and chimes and the rest-timer notification sound; vibrations still play (`WorkoutSettings.swift:12`; `WorkoutTracker/Services/SoundCues.swift:51`, `:59`; `WorkoutTracker/Services/NotificationService.swift:38`, `:55`).
- **Auto progress through stretches** off makes a guided stretch stop after its timer instead of flowing into the next one; "Complete & Next" then appears, as after a strength rest (`WorkoutSettings.swift:14-16`; `WorkoutTracker/Views/SessionExerciseSheet.swift:445-447`; `StretchAutoProgressTests.swift:23` `testOffStillPlaysEverySideThenLeavesCompletingToTheUser`, `:44` `testOnCompletesAsBefore`).
- The section footer reads: "Timer sounds: the countdown beeps and chimes (vibrations still play). Auto progress through stretches: when a stretch ends, the next one starts after the workout's Between stretches rest (taken from the routine; 5 seconds unless changed). Off: the timer stops after each stretch." (`SettingsView.swift`; reworded in commit dcc1f53, it previously said "after a 5-second get-ready").

### Settings that live elsewhere

These are also `UserDefaults` flags but are set from other screens or by the app:

| Key | Set by | Meaning | Defined in |
|---|---|---|---|
| `com.workouttracker.demoAutoSeedDisabled` | Demo Data ▸ "Add demo data on launch" toggle (inverted) | Launch never seeds demo data | `WorkoutTracker/Services/SeedDataService.swift:40-44`; `WorkoutTracker/Views/DemoDataView.swift:21-37` |
| `com.workouttracker.hasGraduatedFromDemo` | App, once user data exists | Demo data never reappears automatically | `SeedDataService.swift:33-35`, `:49-60` |
| `com.workouttracker.userDeletedDemoManually` | "Delete Demo Data" before graduation | Do not reseed on the next launch | `SeedDataService.swift:36-39` |
| `com.workouttracker.dataCleanupVersion` | App at launch | Which one-time cleanups have run (currently 1) | `WorkoutTracker/Persistence/CatalogSyncService.swift:301-318` |

Test: `WorkoutTrackerTests/MultiMachineAndGuidedTests.swift:310` `testDemoAutoSeedOptOut`.

### Rests are not in Settings

Rest durations per exercise type are stored on each routine version and copied into each workout, not in Settings (`WorkoutTracker/Models/TypeRests.swift:5-16`, `:54-90`). They are edited at the bottom of the routine editor and the workout screens (`WorkoutTracker/Views/RestSettingsSections.swift`). See [[Routine Versioning and Immutability]] and [[Running a Workout]].

## The version caption

The last row shows `"{display name} {version} ({build})"`, for example "Sets 1.1 (4)", read from the installed bundle's `CFBundleDisplayName` (falling back to `CFBundleName`, then "Sets"), `CFBundleShortVersionString` and `CFBundleVersion` (`SettingsView.swift:82-90`). The comment cites the approved Figma frame "Settings: app version caption" (`:69`).

The values come from the build settings: `MARKETING_VERSION = 1.1` and `CURRENT_PROJECT_VERSION = 4` in `project.yml` (lines 26-27) and in all four configurations of `WorkoutTracker.xcodeproj/project.pbxproj` (lines 318, 336, 351, 369, 383, 387, 402, 406); `INFOPLIST_KEY_CFBundleDisplayName = Sets` (`project.yml` target settings; pbxproj lines 323, 356). The project's versioning rules, including the move to three-part numbers at the next release, are in [[Versioning and Releases]].

## Dev and debug entries

`SettingsView` itself has no debug rows. The one developer control is on the Demo Data screen, compiled only in Debug builds:

- Section "Developer (debug builds only)" with "DEV: Erase ALL data & reseed", behind a confirmation whose message warns that every workout, routine, exercise, correction and log on the device is deleted (`DemoDataView.swift:74-95`). It calls `DevTools.resetAndReseed`, which deletes every record of every model type and reseeds demo data (`WorkoutTracker/Persistence/DevTools.swift:13-49`). The whole of `DevTools` is inside `#if DEBUG` (`DevTools.swift:5-7`).

## Links out

- **Import / Export** (Backup section): JSON backup export via the share sheet, additive import, CSV routine and exercise imports, Google Sheet import. See [[Import and Export]].
- **Demo Data** (Testing section): counts of demo vs user routines and sessions, "Delete Demo Data", "Re-seed demo data", the auto-seed toggle. See [[Demo Data and Data Safety]].
- **Data Safety Check** has no row in Settings. It is presented as a sheet by Import / Export only when an import or export finds something to fix (`SettingsView.swift:6-7`; `WorkoutTracker/Views/ImportExportView.swift:240-242`; `WorkoutTracker/Views/DataSafetyCheckView.swift:5-9`). See [[Demo Data and Data Safety]].

## Appearance

The app is locked to Light appearance (`INFOPLIST_KEY_UIUserInterfaceStyle: Light` in `project.yml`; pbxproj lines 330, 363) because `Theme.swift` is light-only; there is no appearance setting. Pinned by `WorkoutTrackerTests/SplitAuditFixesTests.swift:232` `testAppIsLockedToLightAppearance`. See [[Design System and Theme]].

## What the tests pin

| Rule | Test |
|---|---|
| Timer sounds and auto-progress default to on; the flag reads false once set | `WorkoutTrackerTests/StretchAutoProgressTests.swift:68` `testWorkoutSettingsDefaultToOn` |
| Auto-progress off plays every side, then leaves completing to the user | `StretchAutoProgressTests.swift:23`, `:44`, `:56` |
| "Add demo data on launch" off stops launch seeding | `WorkoutTrackerTests/MultiMachineAndGuidedTests.swift:310` `testDemoAutoSeedOptOut` |
| A locked workout keeps the distance unit it was recorded in | `WorkoutTrackerTests/LockedHistoryTests.swift:105`, `:125` |
| The app is locked to Light appearance | `WorkoutTrackerTests/SplitAuditFixesTests.swift:232` `testAppIsLockedToLightAppearance` |

Not covered by any test found: the unit pickers themselves, the version caption string, and the Settings navigation (these are view code; see [[Testing and Verification]]).

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. The Workout footer says a finished stretch moves on "after a 5-second get-ready" (`SettingsView.swift:54`). The get-ready is the routine's "Between stretches" rest, adjustable 0–60 s per routine (`RestSettingsSections.swift:24`; `TypeRests.swift:10-11`, `:29-32`; `WorkoutTrackerTests/TypeRestsTests.swift:80` `testStretchGetReadiesUseTheRoutinesSeconds`, `:85` `testZeroMeansNoGetReady`). Five seconds is only the default (`Catalog.swift:453-454`).
2. README.md lists "Import / Export", "Demo Data" and "Data Safety Check" as three items of the product scope. In code the Data Safety Check is not a destination; it is reachable only from an import or export result (`ImportExportView.swift:240-242`).
3. `Models/WorkoutSettings.swift` is named and placed like a model but is a `UserDefaults` accessor enum (`WorkoutSettings.swift:11`); nothing about settings is stored in SwiftData.
