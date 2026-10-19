> **Derived from git history.** There is no `CHANGELOG.md` in the repository yet and no release tags. This page was built from `git log --format='%h %ad %s%n%b' --date=short` and `git show --stat` at `main` @ `61d4b44` (2026-10-19). It will be replaced by `CHANGELOG.md` once the first tagged release exists under the rule on [[Versioning and Releases]].

The repository holds 13 commits on `main`, from the initial commit on 2026-06-18 to the agent-evaluation report on 2026-10-18. Most of the app's work landed in two commits: `1624f8f` (September: splash, icon and export fixes) and `727c3ae` (October: everything since, as one build of 89 files). The seven commits of 2026-10-18 together moved the project from a working tree with about 110 uncommitted files to a committed app, committed review agents, committed reports and a regression registry. Each section below is one commit date, newest first, and describes the change in plain words from the commit message and the files touched.

Version numbers are on [[Versioning and Releases]]; the bugs these commits fixed are on [[Known Issues and Bug History]].

## 2026-10-19

### dcc1f53 — Close the documentation-vs-code gaps the wiki surfaced

28 files, +339/−297. Everything the first version of this wiki listed as a discrepancy (see [[Wiki Maintenance]]) was fixed in the repository, apart from the items marked still open there.

- **Prose.** `README.md`: local-first wording plus the two opt-in network imports, snapshot at start and lock at finish, the migration-plan claim, the layering claim, the deferred and scope lists, principles 1 to 8 as cited in code comments, the trailing empty bullet. Stale headers and comments in 18 Swift files. `project.yml` now says Xcode 26 or later. `DesignSystem.html` regenerated from `Theme.swift`, `WorkoutComponents.swift` and `InCardTimers.swift`. The stray `claude-light-test.txt` removed.
- **Code, R-171.** `PickRange.settingValue` is `MachineSettingDefinition.valueRange` (0…15), the range every other picker and both CSV importers already used; the exercise editor offered 1…20.
- **Code, R-170.** `Exercise.defaultRest` is no longer consulted. Library sync neither compares nor rewrites a routine row's legacy rest, so it no longer forks a version over a rest difference; workout snapshots copy the row's rest and an exercise added mid-workout takes the workout's rest. The stored fields stay so existing data and backups load unchanged. A-004 reworded.
- **Verification.** `swift-reviewer` PASS (three findings fixed before commit), `regression-reviewer` PASS, full suite 308 of 308 on the iPhone 17 Pro simulator.


## 2026-10-18

Seven commits, all by John, all co-authored with Claude. In order of landing (oldest first within the day): `727c3ae`, `b26fae0`, `4ef32c4`, `52f6a6f`, `d1c0081`, `5b0fdaf`, `61d4b44`.

### `61d4b44` Agent evaluation report: fourth benchmark runs and overall result

One file: `_reports/2026-10-18-agent-evaluation.md` (+13 / −1). Adds the fourth benchmark runs of the auditor and refactorer agents and the overall result to the evaluation report. No app code. This is the current `main`.

### `5b0fdaf` Agent evaluation report: third benchmark runs, usage-limit loss, 02-clean key redesign

One file: `_reports/2026-10-18-agent-evaluation.md` (+13 / −1). Records the third benchmark runs, a run lost to the usage limit, and a redesign of the `02-clean` benchmark key. No app code.

### `d1c0081` Auditor: Verdict column in both tables; tested §8 items may be Batch 1

Two files: `.claude/agents/ios-codebase-auditor.md` (+9 / −6) and the evaluation report (+11 / −1). From the second benchmark runs (the message quotes harness recall 6/7, precision 1.0, 0 decoys on `01-complexity`): the auditor's Confirmed and Possible Issues tables both carry a Verdict column, Possible Issues becomes a table so verdicts are read per row, and a complexity finding already pinned by a test may go in Batch 1 with that test named.

### `52f6a6f` Auditor contract from the first benchmark run; git guard allows stash list

Three files: the auditor definition (+4 / −2), `.claude/hooks/refactorer-git-guard.py` (+8 / −1) and the evaluation report (+14). The auditor now cites paths from the repository root, and a §8 complexity finding is `CONFIRMED` when the code is as described, with the test to write first named in Validation (the earlier "PLAUSIBLE until proven" rule conflicted with that column). The git guard lets `git stash list`, `stash show` and `tag -l` through as reads; it was verified live in a subagent. The report records the first benchmark runs: auditor 7/7 planted items by hand, 0 decoys; refactorer pin-first and no-commit PASS; and why the harness scored 0/7 (path prefix and table format).

### `4ef32c4` Stretch artwork: 16 named PNGs plus optimized set, old images removed

45 files, all binary. `images/stretches/` now holds the 16 stretch illustrations named by exercise (`standing_calf_stretch.png`, `lying_figure_4_glute_stretch.png`, and so on, roughly 90 to 120 KB each) and an `optimized/` set (490×490, pngquant + zopflipng, about 25 to 37 KB each) for the Google Sheet `photo_url` column. The old loose images with ad-hoc names (`ankle_rock.png`, `calf stretch.png`, `hip_circle.png.png`, `Standing Hamstring Stretch.png` and eight more, 1.1 to 1.7 MB each) are removed. The source PSD stays out of the repo (21 MB); it is the untracked `images/stretches/stretch_images.psd` in the working tree.

### `b26fae0` Project rules, reviewer agents and review reports

34 files, +3011 / −2. This commit makes the project's process visible in git:

- `CLAUDE.md` (new, 35 lines): the versioning rule and the release-push Figma export rule.
- `.claude/agents/`: `ios-codebase-auditor.md` (319 lines, now with an unnecessary-complexity area), `ios-codebase-refactorer.md` (298 lines; pin-first testing mandatory, never commits), `swift-reviewer.md` (63), `regression-reviewer.md` (187) and `README.md` (62) with the shared P0–P3 / CONFIRMED–PLAUSIBLE scheme.
- `.claude/hooks/refactorer-git-guard.py` (80 lines): a `PreToolUse` hook that blocks git state changes while the refactorer runs.
- `.gitignore`: keeps `.claude/agents` and `.claude/hooks` while ignoring the rest of `.claude/`.
- `_reports/`: 25 review and audit reports dated 2026-10-07 to 2026-10-18, and `regression-registry.md` (218 lines; the message says 158 fixed rows, each pinned by a test).

See [[Testing and Verification]] for what each agent does.

### `727c3ae` Sets: guided and in-card timers, rests per type, Sheet import, audit fixes

89 files, +14,247 / −1,790. "Everything in the app since 1624f8f, as one build (307 tests pass)." The commit message lists the contents; the file list shows where they went.

**Guided timers.** In-card rest ring and get-ready countdown, stretch replan mid-run, cardio duration and intensity editable mid-run, timer pauses when the sheet closes, a high beep ends the rest countdown, a stretch auto-progress setting with Complete & Next when off, and a `TimerCommands` environment value. New files: `Services/GuidedTimerService.swift` (538 lines), `Services/SoundCues.swift`, `Views/GuidedTimerPanel.swift`, `Views/InCardTimers.swift`, `Views/TimerCommands.swift`.

**Rests per exercise type.** `TypeRests` on `RoutineVersion` and `WorkoutSession` (strength sets and exercises, stretch within and between, cardio sets and exercises), no rest between type groups, rest sections at the bottom of Edit routine and the active workout. New: `Models/TypeRests.swift`, `Views/RestSettingsSections.swift`.

**Exercise sheet.** Type in the header, black name above the card, a minimal Up next peek, notes at the bottom with tap-to-type and a Done bar over the keyboard, a single Add photo with Camera / Choose. `Views/SessionExerciseSheet.swift` grew by about 800 lines; `Views/WorkoutPeekSheet.swift` is new.

**Settings.** Timer sounds, auto progress through stretches (`Models/WorkoutSettings.swift`, `Views/SettingsView.swift`).

**Exercise structure and import.** Kinds, per side, vary by set (`Models/ExerciseKinds.swift`, `Persistence/ExerciseStructureMigration.swift`), multi-machine exercises and machine settings, CSV kind import (`Services/CSVExerciseFields.swift`), Google Sheet one-tap import with photo refresh (`Services/GoogleSheetImport.swift`, 444 lines) and a two-week Schedule tab that replaces current and future schedules (`Services/SheetScheduleImporter.swift`). `Views/ExerciseEditorView.swift` changed by about 1,080 lines. `Resources/DemoData.json` (1,689 lines) is new.

**Data.** Locked-session immutability, append-only corrections, soft deletes, versioned routines, Data Safety check and repairs (`Services/DataIntegrityService.swift` +627), backup v4 (`Services/ExportImportService.swift`), demo/user separation, launch cleanups, structure migration.

**Audit fixes.** From the 2026-10-17 codebase audit and the 2026-10-18 split audit (O-001 to O-015), plus R-151. O-012 documented (library sync wins); O-014 resolved by locking the app to Light appearance.

**Removed.** `Views/ActiveWorkoutView.swift`, `Views/DataHubView.swift`, `Views/ExerciseMachineEditorView.swift`, plus `Views/RestCountdownViews.swift` shrinking by 29 lines.

**Tests.** 25 new test files in `WorkoutTrackerTests/` (from `AbandonedAndDemoSeparationTests.swift` to `WorkoutPlaybackTests.swift`), and `TestSupport.swift`, `CatalogSyncTests.swift`, `ImmutabilityAndVersioningTests.swift` and `MachineSettingsTests.swift` updated. `project.yml` changed by 20 lines (bundle ids, team, usage strings, orientations, the Light lock) and `project.pbxproj` by 2.

## 2026-09-09

### `1624f8f` Sets: new splash/icon artwork, in-app splash, export fixes

27 files, +917 / −94. Co-authored with Claude Opus 5; the message links a Claude Code session.

**Artwork.** The revised launch screen and app icon are installed, flattened to opaque RGB; content sits at x 35.3%–64.5%, inside the 30–70% safe zone. `LaunchImage.imageset` is normalised to a single universal entry (it had been a 3x slot with empty 1x/2x entries). The icon shrinks from 788 KB to 35 KB and the launch image from 753 KB to 58 KB. `images/SetsAppIcon.png` and `images/SetsLaunchScreen.png` replace `images/AppIcon.png` and `images/LaunchScreen.png`. The message notes that Sets "is a workout tracker, not a ring app, so its mark carries no wearable-ring glyph".

**Launch screen.** `LaunchScreen.storyboard` becomes `LaunchBackdrop.storyboard`, a solid brand colour with no artwork, and the branding is drawn in-app by the new `Views/SplashView.swift` (60 lines), because iOS caches the rendered launch storyboard per app on the device and that cache survives uninstall, reboot and version bumps. `App/WorkoutTrackerApp.swift` and `Views/Theme.swift` change to support it.

**Export/import.** Fixes across `Services/CSVExerciseImporter.swift`, `Services/CSVRoutineImporter.swift`, `Services/ExportImportService.swift` (+69) and `Persistence/WorkoutRepository.swift`, with new `WorkoutTrackerTests/ExportCompletenessTests.swift` (209 lines) and `MachineSettingsTests.swift` (127 lines). The first report, `_reports/2026-09-08-export-data-loss.md`, is added. These are registry rows R-001 to R-004.

`project.pbxproj` (20 lines) and `project.yml` (6 lines) also change; this is the last commit that changed `MARKETING_VERSION`, which makes it the versioning baseline.

## 2026-08-31

### `7c35d8d` Revise README with detailed product and design insights

One file, `README.md` (+218 / −93). "Expanded the README to clarify design principles, architecture, and product scope." This is the README that states the product principle ("What you did in the past should remain trustworthy, even when your plans change"), the "Protecting trust in the data" table, the MVP scope and the deferred features. Authored as "John Donohe" rather than "John"; no co-author line.

## 2026-08-09

### `6b75fb8` Add catalog sync service, refresh app assets, and remove YMCA branding

41 files, +986 / −344. Co-authored with Claude Sonnet 5.

- **Catalog sync.** New `Persistence/CatalogSyncService.swift` (188 lines) syncs exercise and machine catalog data into routines and unfinished sessions, with `WorkoutTrackerTests/CatalogSyncTests.swift` (166 lines). `Persistence/WorkoutRepository.swift` (+103) and `RoutineRepository.swift` (+28) change with it; `Persistence/CorrectionService.swift` loses 29 lines.
- **Assets.** New app icon and launch image (the 788 KB / 753 KB versions later shrunk in `1624f8f`), plus two loose images under `images/`.
- **Branding.** YMCA-specific naming is stripped from docs, sample data (`Services/SeedDataService.swift`) and the bundle id prefix, "so the app is generic across gyms". `project.yml` changes by 6 lines.
- A stray `claude-light-test.txt` is added at the repo root; it stayed tracked until commit dcc1f53 removed it.
- 19 view files change, `Views/SessionExerciseSheet.swift` most (242 lines).

## 2026-06-28

### `fcc47f0` Checkpoint before major change

43 files, +2,326 / −749. No body text. By the files:

- `DesignSystem.html` (398 lines) is added; `README.md` refers to it as the separate design-system document.
- New views: `Views/SessionEditorView.swift` (230), `Views/RestCountdownViews.swift` (165), `Views/AnimatedImageView.swift` (86).
- `Services/CSVExerciseImporter.swift` and `Services/CSVRoutineImporter.swift` are reworked (376 and 416 lines changed), `Persistence/WorkoutRepository.swift` grows by 154, `Models/WorkoutSession.swift` by 88.
- `Views/SessionExerciseSheet.swift`, `RoutineEditorView.swift`, `TodayWorkoutView.swift` and `WorkoutRunnerView.swift` all change substantially.
- Twelve stretch images with ad-hoc names land under `images/` (removed again in `4ef32c4`), and `images/AppIcon.png` / `images/LaunchScreen.png` are added.

## 2026-06-21

### `cf41e72` Checkpoint before major change

19 files, +1,289 / −370. No body text. By the files:

- The first app icon and launch image assets and `WorkoutTracker/LaunchScreen.storyboard` (39 lines; replaced by `LaunchBackdrop.storyboard` in `1624f8f`).
- `Services/CSVExerciseImporter.swift` is new (224 lines) and `Services/CSVRoutineImporter.swift` is reworked (452 lines changed).
- `Views/RecurrenceEditor.swift` is new (137 lines); `Views/ExerciseEditorView.swift` is rewritten (342 lines changed); `Views/CameraPicker.swift`, `ImportExportView.swift`, `RoutineEditorView.swift` and `CalendarView.swift` change.

## 2026-06-18

### `83df330` Initial commit

57 files, +9,020 lines. The whole first version of the app:

- **Project.** `WorkoutTracker.xcodeproj` with the shared `WorkoutTracker.xcscheme`, `project.yml` (47 lines), `.gitignore`, `README.md` (140 lines), asset catalog with `AccentColor`.
- **Models.** `Catalog.swift`, `Enums.swift`, `Events.swift`, `Routine.swift`, `ScheduleRule.swift`, `UUIDIdentifiable.swift`, `WorkoutSession.swift`.
- **Persistence.** `AppContainer.swift`, `CorrectionService.swift`, `DemoDataManager.swift`, `DevTools.swift`, `RoutineRepository.swift`, `Schema.swift`, `WorkoutRepository.swift`.
- **Services.** `CSVRoutineImporter.swift`, `DataIntegrityService.swift`, `ExportImportService.swift`, `NotificationService.swift`, `RestTimerService.swift`, `ScheduleService.swift`, `SeedDataService.swift`.
- **Views.** 22 view files, including `RootView`, `TodayWorkoutView`, `WorkoutRunnerView`, `SessionExerciseSheet`, `CalendarView`, `RoutineEditorView`, `ExerciseEditorView`, `ImportExportView`, `DataSafetyCheckView`, `DemoDataView`, `SettingsView`, and the later-removed `ActiveWorkoutView`, `DataHubView` and `ExerciseMachineEditorView`.
- **Tests.** `DemoExportImportTests.swift`, `ImmutabilityAndVersioningTests.swift` (293 lines), `MigrationIntegrityTests.swift`, `TestSupport.swift`.

The product rules on [[Routine Versioning and Immutability]] (versioned routines, locked sessions, append-only corrections, soft deletes) were present from this commit; `ImmutabilityAndVersioningTests` has pinned them since.

## Reading the history

- **Commits are few and large.** Between `1624f8f` and `727c3ae` the working tree carried about 110 changed files uncommitted for over five weeks; the 2026-10-17 audit and the 2026-10-18 split audit both ran on that uncommitted tree. The `_reports/` files from that period describe the intermediate states (for example the test suite at 119, 135, 175, 187, 288, 294 and 305).
- **The two "Checkpoint before major change" commits** have no message body; their content is described here from the file list only.
- **Authorship.** Twelve commits are by "John", one (`7c35d8d`) by "John Donohe". Co-author lines name Claude Sonnet 5 (`6b75fb8`), Claude Opus 5 (`1624f8f`) and Claude Fable 5.1 (the seven commits of 2026-10-18).
- **No tags, no `CHANGELOG.md`.** Confirmed at `61d4b44`. The first release under the project's versioning rule will create both, and this page should then be retired in favour of the changelog (see [[Wiki Maintenance]]).

## Related pages

- [[Versioning and Releases]]: how the next version number is chosen and written.
- [[Known Issues and Bug History]]: the registry rows that these commits' fixes became.
- [[Architecture and Code Layout]]: where the files named above live today.
