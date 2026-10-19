This page gets a developer from a clone of the repository to the app running on a simulator or an iPhone, with the test suite passing. It covers opening the committed Xcode project, the XcodeGen fallback, schemes, signing, running the tests, what the app does on its very first launch (including the demo data it seeds), how to load or remove demo data, and a map of the repository's top-level folders. Everything was read from `main` @ `61d4b44` (2026-10-19).

## Requirements

- **Xcode.** `project.yml` says to open the committed project in Xcode 26 or later (changed from "Xcode 16+" in commit dcc1f53); the shared scheme's `LastUpgradeVersion` is `1600`. The reason: `WorkoutTracker/Views/RootView.swift:52-53` uses `#available(iOS 26.0, *)` and `.tabBarMinimizeBehavior(...)`, an API that is only in the iOS 26 SDK. Inference from the API, not verified by building with Xcode 16. The deployment target stays iOS 17. The Mac used for this page has Xcode 26.5 (`xcodebuild -version`: "Xcode 26.5, Build version 17F42").
- **Deployment target** iOS 17.0 (`project.yml:19`; `WorkoutTracker.xcodeproj/project.pbxproj:331`).
- **iPhone only**, portrait only, Light appearance only: `TARGETED_DEVICE_FAMILY: 1` (`project.yml:24`), `UISupportedInterfaceOrientations` portrait and portrait-upside-down (`project.yml:44`), `UIUserInterfaceStyle: Light` (`project.yml:46`, with the note "Theme.swift is light-only, so the app never shows Dark Mode" at `:45`).
- **Swift 5.0 language mode** (`project.yml:23`). No Swift packages or CocoaPods: `.gitignore:13-20` reserves paths for them but no `Package.swift`, `Package.resolved` or `Podfile` exists in the repository.

## Opening the project

Open `WorkoutTracker.xcodeproj` at the repository root. It is committed and ready to use (`project.yml:3`). It contains two targets, `WorkoutTracker` (the app) and `WorkoutTrackerTests` (unit tests), two build configurations, Debug and Release, and one shared scheme, `WorkoutTracker` (output of `xcodebuild -list -project WorkoutTracker.xcodeproj`; the only file in `WorkoutTracker.xcodeproj/xcshareddata/xcschemes/` is `WorkoutTracker.xcscheme`).

The scheme (`WorkoutTracker.xcscheme`):

| Action | Configuration | Notes |
|---|---|---|
| Build | — | Builds `WorkoutTracker.app` for running, testing, profiling, archiving and analysing (`:5-24`) |
| Test | Debug | Runs `WorkoutTrackerTests.xctest` (`:25-42`); no `.xctestplan` file exists in the repository |
| Run | Debug | Launches `WorkoutTracker.app` (`:43-63`) |
| Profile | Release | (`:64-80`) |
| Archive | Release | (`:84-87`) |

### The XcodeGen fallback

`project.yml` is an XcodeGen spec marked "FALLBACK ONLY" (`project.yml:1`). If the `.xcodeproj` ever fails to open, regenerate it (`project.yml:6-9`):

```sh
brew install xcodegen
cd WorkoutApp
xcodegen generate
```

The spec carries a warning worth repeating verbatim (`project.yml:11-13`): "Keep this in step with the committed project: a regenerated project with a different bundle id installs as a separate app, and the user's workout store stays behind with the old one." The bundle ids that must match are `com.donohoeux.workouttracker` for the app (`project.yml:35`; `project.pbxproj:337`, `:370`) and `com.donohoeux.workouttracker.tests` for the tests (`project.yml:59`; `project.pbxproj:388`, `:407`). The `bundleIdPrefix` is `com.donohoeux` (`project.yml:17`).

Version numbers also live in both places and must be kept in step: `MARKETING_VERSION: "1.1"` and `CURRENT_PROJECT_VERSION: 4` (`project.yml:25-26`; `project.pbxproj:336`, `:318` and the same values in the other three configurations). The rules for bumping them are in [[Versioning and Releases]].

## Build and run

### On a simulator

Select the `WorkoutTracker` scheme and any iPhone simulator, then Run. From the command line:

```sh
xcodebuild build -project WorkoutTracker.xcodeproj -scheme WorkoutTracker \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

Replace `iPhone 17` with a simulator present on your Mac (`xcrun simctl list devices available`). The simulator names above are from this Mac and are not fixed by the repository.

### On a device

Signing is automatic and tied to one team: `DEVELOPMENT_TEAM: 5TQCUYQZVA` and `CODE_SIGN_STYLE: Automatic` (`project.yml:36-37`; `project.pbxproj:317`, `:320`). Another developer must change the team in Xcode's Signing & Capabilities (and in `project.yml` if they regenerate the project) and keep the bundle id unchanged for the reason given in the XcodeGen section. The app asks for camera and photo-library access with the usage strings in `project.yml:39-40`, and for notification permission at launch (`WorkoutTracker/App/WorkoutTrackerApp.swift:60`).

Two device-specific cautions from the code:

- **Debug builds never reset the store.** `WorkoutTracker/Persistence/AppContainer.swift:19-23`: "No build ever deletes the store on its own: a failure to open is fatal and loud, so real history is protected, including a Debug build installed from Xcode onto the phone that holds it." A clean store is opt-in: add the `--reset-store` launch argument under Product ▸ Scheme ▸ Edit Scheme ▸ Run ▸ Arguments (`AppContainer.swift:33-39`; DEBUG only).
- **Launch artwork.** The launch storyboard is a solid colour with no image (`WorkoutTracker/LaunchBackdrop.storyboard:5`); the branded splash is drawn by the app in `WorkoutTracker/Views/SplashView.swift`, because iOS caches the rendered launch storyboard per app on a device (`SplashView.swift:8-14`). Do not add artwork to the storyboard. See [[Design System and Theme]].

## Running the tests

```sh
xcodebuild test -project WorkoutTracker.xcodeproj -scheme WorkoutTracker \
  -destination 'platform=iOS Simulator,name=iPhone 17'
```

or Cmd-U in Xcode. The test target is `WorkoutTrackerTests`: 32 Swift files in `WorkoutTrackerTests/`, 31 of them test cases plus `TestSupport.swift`, with 307 methods whose names begin with `test` (counted with `grep -c 'func test'`). Each test builds its own in-memory container through `TestSupport.makeContext()` (`WorkoutTrackerTests/TestSupport.swift:18-22`), which calls `AppContainer.makeInMemory()` (`WorkoutTracker/Persistence/AppContainer.swift:80`) and turns autosave off. The app process detects that it is an XCTest host and skips building its own container and demo seed, because a second `ModelContainer` for the same schema can crash SwiftData (`WorkoutTracker/App/WorkoutTrackerApp.swift:25-40`). The tests were **not** run while writing this page; see [[Testing and Verification]] for the suite's layout and how it is used in regression checks.

## First launch

`WorkoutTrackerApp.init()` (`WorkoutTracker/App/WorkoutTrackerApp.swift:36-65`) runs these steps, in order, on every launch:

1. `AppContainer.makeLive()` opens the on-disk store through `WorkoutSchemaV1` and `WorkoutMigrationPlan` (`WorkoutTracker/Persistence/AppContainer.swift:24-46`). CloudKit is disabled (`:30`).
2. `SeedDataService(ctx).reconcileDemoData()` applies the demo-data policy (`WorkoutTrackerApp.swift:45`; policy in the next section).
3. `CatalogSyncService(ctx).runOneTimeCleanupsIfNeeded()` runs one-time cleanups of old damage (`:49`).
4. `ExerciseStructureMigration(ctx).run()` gives pre-structure exercises a kind (`:52`).
5. `WorkoutRepository(ctx).purgeDiscardedWorkouts()` discards abandoned workouts with nothing done (`:54`).
6. `WorkoutRepository(ctx).freezeDistanceUnits()` pins the distance unit on locked workouts (`:56`).
7. `NotificationService.shared.requestAuthorizationIfNeeded()` asks for notification permission (`:60`).
8. The grouped-list background colour is set from `Theme.groupedBackgroundUI` (`:61-64`).

The UI then shows `SplashView` for 900 ms and cross-fades over 0.35 s (`WorkoutTracker/Views/SplashView.swift:53-55`; `WorkoutTrackerApp.swift:89-94`) into `RootView`, which always opens on the Workout tab (`WorkoutTracker/Views/RootView.swift:14`). The screen stays awake while the app is in the foreground (`WorkoutTrackerApp.swift:76-79`).

### What you see on an empty store

On a brand-new install the store has no user data, so step 2 seeds demo data (unless the opt-out below is set). Concretely, `SeedDataService.seed()` (`WorkoutTracker/Services/SeedDataService.swift:80-112`):

- restores `WorkoutTracker/Resources/DemoData.json` through the normal backup importer with every UUID replaced by a fresh one (`:116-135`). The bundled file (`formatVersion` 4, exported 2026-10-07) holds 2 routines, "Strength Workout A (Weeks 1-6)" and "Strength Workout B (Weeks 1-6)", 25 exercises, 14 machines, 18 machine-setting definitions, 23 exercise default sets and 0 locations, sessions, schedules or corrections (counted from the JSON arrays);
- schedules routine A weekly on Mondays and routine B weekly on Thursdays, anchored 30 days back (`:95-104`);
- creates two finished sessions for the calendar: routine A 7 days ago, fully completed, and routine B 4 days ago, half completed (`:106-108`);
- tags everything `.seedDemo` and clears the "user deleted demo" flag (`:111`).

So the first thing a new user sees is the Workout tab with either today's demo workout (if today is a Monday or Thursday) or the "No workout scheduled today" empty state (`WorkoutTracker/Views/TodayWorkoutView.swift:13`), a Calendar with two marked past days, and demo routines under Settings ▸ Build ▸ Routines.

### The demo-data policy

From `WorkoutTracker/Services/SeedDataService.swift:10-19` and `:49-66`, three `UserDefaults` keys control it (`:35-44`):

| Key | Meaning |
|---|---|
| `com.workouttracker.hasGraduatedFromDemo` | Set the first time the user has any non-deleted `.user` routine or session (`:53-59`). From then on demo data is deleted and never auto-reseeded; it is a one-way flag. |
| `com.workouttracker.demoAutoSeedDisabled` | The "Add demo data on launch" toggle in Settings ▸ Testing ▸ Demo Data (`WorkoutTracker/Views/DemoDataView.swift:31-37`). Survives app updates; resets only when the app is deleted. |
| `com.workouttracker.userDeletedDemoManually` | Set by "Delete Demo Data"; stops the next launch reseeding until the user reseeds explicitly. Cleared by `seed()`. |

Before graduation, demo data is reseeded automatically whenever it is missing (`:62-65`). Details and the cleanup rules are in [[Demo Data and Data Safety]].

## Loading and removing demo data by hand

Settings ▸ Testing ▸ Demo Data (`WorkoutTracker/Views/SettingsView.swift:63-67`; screen in `WorkoutTracker/Views/DemoDataView.swift`):

- **Re-seed demo data** calls `SeedDataService(context).seed()` directly (`DemoDataView.swift:60-65`); the button is enabled only when no demo routines or sessions exist.
- **Delete Demo Data** calls `DemoDataManager.deleteAllDemoData()` after a confirmation (`:47-58`, `:104-108`). It removes every record that started as demo data, including edited ones, but keeps real workouts done on demo routines by re-tagging them as the user's (`WorkoutTracker/Persistence/DemoDataManager.swift:10-14`, `:66-91`).
- **DEV: Erase ALL data & reseed** exists in DEBUG builds only (`DemoDataView.swift:74-95`), calls `DevTools.resetAndReseed` (`WorkoutTracker/Persistence/DevTools.swift:43-47`) and wipes user data too. It is compiled out of Release builds (`DevTools.swift:5-7`).

## Getting your own data in

Settings ▸ Backup ▸ Import / Export (`WorkoutTracker/Views/SettingsView.swift:57-61`) offers a JSON backup export via the share sheet, a non-destructive JSON import that only adds records whose ids do not already exist (`WorkoutTracker/Views/ImportExportView.swift:5-7`), CSV imports for routines and for each exercise group, and a one-link Google Sheet import (`ImportExportView.swift:41-47`). The Google Sheet and `photo_url` paths use the network; everything else is local. All of it is documented in [[Import and Export]]. The moment a user routine or session exists, the demo data is removed automatically (see the policy above).

## Repository folder map

Top level of the repository at `61d4b44` (`ls -la`):

| Path | What it is |
|---|---|
| `WorkoutTracker/` | App source: `App/`, `Models/`, `Persistence/`, `Services/`, `Views/` (63 Swift files), plus `Assets.xcassets` (AccentColor, AppIcon, LaunchImage), `LaunchBackdrop.storyboard` and `Resources/DemoData.json`. Laid out file by file in [[Architecture and Code Layout]]. |
| `WorkoutTrackerTests/` | 32 test files; see [[Testing and Verification]]. |
| `WorkoutTracker.xcodeproj/` | The committed project: `project.pbxproj`, `project.xcworkspace`, `xcshareddata/xcschemes/WorkoutTracker.xcscheme`. |
| `project.yml` | XcodeGen fallback spec (see above). |
| `README.md` | Product rationale and principles; summarised in [[Overview and Scope]]. |
| `CLAUDE.md` | Project rules for the AI coding assistant: versioning (`/ios-version`, three-part numbers at the next release) and the release-push requirement to commit a fresh Figma `.fig` export at `design/Sets-App-Screens.fig`. |
| `DesignSystem.html` | The design-system reference that `WorkoutTracker/Views/Theme.swift:5-6` mirrors; see [[Design System and Theme]]. |
| `images/` | `SetsAppIcon.png`, `SetsLaunchScreen.png` and `stretches/` (16 named stretch PNGs, an `optimized/` set and an untracked `stretch_images.psd`). |
| `_reports/` | 27 tracked Markdown reports (audits, regression registry). Not read for this page. |
| `.claude/` | Project agent definitions (`agents/README.md`, `ios-codebase-auditor.md`, `ios-codebase-refactorer.md`, `regression-reviewer.md`, `swift-reviewer.md`) and one tracked file under `hooks/`; `.gitignore:36-39` keeps only `agents/` and `hooks/` in git. Contents not read for this page. |
| `.gitignore` | Ignores `.DS_Store`, `xcuserdata/`, build products, package and pod caches, secrets (`.env`, `*.pem`, `*.p12`, provisioning profiles). |

No `design/` directory exists at this commit even though `CLAUDE.md` names `design/Sets-App-Screens.fig` as the release-push artefact; the first release under that rule will create it.

Next: [[Architecture and Code Layout]], [[Data Model]], [[Running a Workout]].

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **"Xcode 16+" vs. an iOS 26 API.** `project.yml:4` says Xcode 16+, but `WorkoutTracker/Views/RootView.swift:52-53` calls `.tabBarMinimizeBehavior` inside `#available(iOS 26.0, *)`. That symbol is only in the iOS 26 SDK, so the project is inferred to need Xcode 26 to compile; the inference was not tested with Xcode 16.
2. **"Seeds demo data on first launch."** `WorkoutTracker/App/WorkoutTrackerApp.swift:5-6` says the entry point "seeds demo data on first launch", but what it calls is `reconcileDemoData()` on **every** launch, which reseeds whenever demo data is missing before graduation (`WorkoutTracker/Services/SeedDataService.swift:10-14`, `:62-65`).
3. **`design/` does not exist.** `CLAUDE.md` requires `design/Sets-App-Screens.fig` in every release commit; there is no `design/` folder at `61d4b44`. Expected until the first release under that rule, but a fresh clone will not find it.
4. **Stray root file.** `claude-light-test.txt` ("Blink(1) test") is tracked at the root and referenced by nothing.
5. **Schema comment names a test file that does not exist.** `WorkoutTracker/Persistence/Schema.swift:20-21` tells future migration authors to add a test in `MigrationSafetyTests`; the file in `WorkoutTrackerTests/` is `MigrationIntegrityTests.swift`.
