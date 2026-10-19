This page says where the wiki lives, how it is edited, which repository files it is derived from, and what was found to disagree while writing it. The repository is authoritative; the wiki is a synthesis and is re-derived from the repository, never the other way round.

## Where the wiki lives

The wiki is the GitHub wiki of the public repository `jfdonohoe/app-WorkoutTracker`. Unlike the SenstreamRingKit2 and Breathe wikis, which are Google Docs because their repositories are private on a Free plan, this one uses GitHub's own wiki because the repository is public.

It is a separate git repository:

```text
https://github.com/jfdonohoe/app-WorkoutTracker.wiki.git
```

- One Markdown file per page. The file name is the page title with spaces replaced by hyphens, so `Routine Versioning and Immutability` is `Routine-Versioning-and-Immutability.md`. Titles avoid commas and apostrophes so file names and links stay simple.
- Pages link to each other with `[[Page Title]]`.
- `_Sidebar.md` is the left navigation and `_Footer.md` is the footer on every page. `Home.md` is the landing page and carries the version stamp.
- The default branch of the wiki repository is `master`.

## How to update it

**For a whole page or several pages (preferred):**

```bash
git clone https://github.com/jfdonohoe/app-WorkoutTracker.wiki.git
cd app-WorkoutTracker.wiki
# edit the page files
git add -A
git commit -m "Wiki: <what changed> (main @ <sha>)"
git push origin master
```

**For a one-line fix:** use the **Edit** button on the page at github.com. Each save is a commit on the same repository.

After either kind of update:

1. Re-stamp the version line on [[Home]] and the text in `_Footer.md` with the commit the wiki now describes.
2. Add a line to the update log below.
3. If pages were restructured, renamed or deleted (not just edited), say so in the commit message. Renaming a page breaks every `[[link]]` to it.

## Keeping it current

The update discipline is the one the Senstream projects use for their wiki documents:

- When a branch is merged to `main`, update the wiki as part of that merge, not later. Treat the merge as incomplete until the wiki reflects it.
- Only rewrite the pages the merge actually changed.
- Re-derive the changed pages from the source-of-truth files below. Never copy a fact into the wiki that those files do not already state. If the repo's own documentation is wrong, fix it there first and then re-derive.
- Report what changed, page by page, and stamp the wiki with the version or tag it now describes.

That rule is written into `Senstream/CLAUDE.md` for the Senstream projects. It is **not yet** written into this project's `CLAUDE.md`; see the update log.

## Source-of-truth files

| Wiki page | Derived from |
|---|---|
| [[Overview and Scope]], [[Getting Started]] | `README.md`, `project.yml`, `WorkoutTracker/App/`, `WorkoutTracker/Views/RootView.swift`, `WorkoutTracker/Persistence/AppContainer.swift` |
| [[Architecture and Code Layout]] | every file under `WorkoutTracker/` and `WorkoutTrackerTests/` |
| [[Data Model]] | `WorkoutTracker/Models/*.swift` |
| [[Routine Versioning and Immutability]] | `WorkoutTracker/Persistence/RoutineRepository.swift`, `WorkoutRepository.swift`, `CorrectionService.swift`, `WorkoutTracker/Models/Events.swift` |
| [[Persistence and Migrations]] | `WorkoutTracker/Persistence/Schema.swift`, `AppContainer.swift`, `ExerciseStructureMigration.swift`, `DevTools.swift` |
| [[Scheduling and the Today Screen]] | `WorkoutTracker/Models/ScheduleRule.swift`, `WorkoutTracker/Services/ScheduleService.swift`, `NotificationService.swift`, `WorkoutTracker/Views/TodayWorkoutView.swift`, `ScheduleWorkoutSheet.swift`, `RecurrenceEditor.swift` |
| [[Running a Workout]] | `WorkoutTracker/Views/WorkoutRunnerView.swift`, `SessionExerciseSheet.swift`, `SetBuilderSheet.swift`, `InCardTimers.swift`, `GuidedTimerPanel.swift`, `RestCountdownViews.swift`, `WorkoutTracker/Services/RestTimerService.swift`, `GuidedTimerService.swift`, `SoundCues.swift`, `WorkoutTracker/Models/TypeRests.swift` |
| [[Exercise Library and Machines]] | `WorkoutTracker/Views/ExerciseLibraryView.swift`, `ExerciseEditorView.swift`, `RoutineListView.swift`, `RoutineEditorView.swift`, `RoutineEditorSupport.swift`, `WorkoutTracker/Persistence/CatalogSyncService.swift`, `images/stretches/` |
| [[Calendar and History]] | `WorkoutTracker/Views/CalendarView.swift`, `WorkoutHistoryDetailView.swift`, `WorkoutPeekSheet.swift`, `SessionEditorView.swift` |
| [[Import and Export]] | `WorkoutTracker/Services/ExportImportService.swift`, `CSVExerciseFields.swift`, `CSVExerciseImporter.swift`, `CSVRoutineImporter.swift`, `GoogleSheetImport.swift`, `SheetScheduleImporter.swift`, `WorkoutTracker/Views/ImportExportView.swift` |
| [[Demo Data and Data Safety]] | `WorkoutTracker/Persistence/DemoDataManager.swift`, `WorkoutTracker/Services/SeedDataService.swift`, `DataIntegrityService.swift`, `WorkoutTracker/Views/DataSafetyCheckView.swift`, `DemoDataView.swift` |
| [[Settings]] | `WorkoutTracker/Views/SettingsView.swift`, `WorkoutTracker/Models/WorkoutSettings.swift` |
| [[Design System and Theme]] | `WorkoutTracker/Views/Theme.swift`, `SplashView.swift`, `DesignSystem.html`, the asset catalog |
| [[Known Issues and Bug History]] | `_reports/regression-registry.md`, the dated reports in `_reports/` |
| [[Testing and Verification]] | `WorkoutTrackerTests/`, `.claude/agents/*.md`, `_reports/regression-registry.md`, `_reports/2026-10-18-split-vs-broad-audit.md` |
| [[Versioning and Releases]] | `CLAUDE.md`, `project.yml`, `WorkoutTracker.xcodeproj/project.pbxproj` |
| [[Change History]] | `git log` (until `CHANGELOG.md` exists) |

Not sources: review reports other than the ones named (they describe the code at the time they were written, and fixes have landed since), Figma, and the Claude Code memory notes (those are working notes, not product documentation).

## Update log

| Date | Describes | What changed |
|---|---|---|
| 2026-10-19 (later) | main @ dcc1f53, version 1.1 build 4 | Discrepancy close-out: README, 18 Swift file comments, project.yml and DesignSystem.html corrected in the repository; two code changes (one setting-picker range, R-171; per-exercise rest no longer consulted by sync or snapshots, R-170); stray file removed. Pages touched: Home, Overview and Scope, Getting Started, Data Model, Routine Versioning and Immutability, Persistence and Migrations, Running a Workout, Exercise Library and Machines, Import and Export, Settings, Design System and Theme, Known Issues and Bug History, Testing and Verification, Change History, this page. Every per-page discrepancy section got a status banner. |
| 2026-10-19 | main @ 61d4b44, version 1.1 build 4 | Wiki created. GitHub wiki enabled on the repository and the first page saved in the browser (GitHub only creates the wiki's git repository on the first saved page; the first save attempt returned a GitHub 500 and the second succeeded). All pages generated from the repository source. The merge-to-main update rule is not yet in this project's `CLAUDE.md`. |

## Discrepancies found while writing


Places where `README.md`, `DesignSystem.html` or a code comment disagrees with the code at main @ 61d4b44. In each case the wiki describes the code.

Each page also ends with its own "Discrepancies found while writing" section with the full list for that topic. This is the consolidated set as found at main @ 61d4b44, with the status after commit dcc1f53 (2026-10-19), which closed them: "Fixed" means the README, comment, DesignSystem.html or code was changed in the repository; "Still open" means it was left alone. Citations are to 61d4b44; the close-out commit shifted lines in the files it edited.

### Stale prose that should be corrected in the repository

- `README.md` says the app is "offline-only" with "local import / export" (`README.md:200`, `:236`). `WorkoutTracker/Services/GoogleSheetImport.swift:267` and `WorkoutTracker/Services/CSVExerciseImporter.swift:599` download a shared Google Sheet and `photo_url` images over `URLSession`. Both are opt-in import paths; CloudKit is off (`WorkoutTracker/Persistence/AppContainer.swift:30`, `:86`) and nothing else touches the network. See [[Overview and Scope]], [[Import and Export]]. — **Fixed.**
- `README.md:212` and `WorkoutTracker/Models/ScheduleRule.swift:5-6` describe recurrence editing as simple or deferred. `WorkoutTracker/Views/ScheduleWorkoutSheet.swift:128-154` and `RecurrenceEditor.swift:85-107` are a full RRULE editor (daily, weekly, monthly; interval 1 to 52; weekday sets; until date; count). See [[Scheduling and the Today Screen]]. — **Fixed.**
- `README.md:81` says finishing a workout creates the historical snapshot. The code snapshots the routine version and machine settings at **start** and locks the session at finish (`WorkoutTracker/Persistence/WorkoutRepository.swift`). `README.md:133` says "Completed sessions are locked"; every finished session (completed, partial, abandoned) is locked. See [[Routine Versioning and Immutability]]. — **Fixed.**
- `README.md:138` and `:231` credit "explicit versioned migrations". `WorkoutMigrationPlan` has one schema and zero stages (`WorkoutTracker/Persistence/Schema.swift:78-79`); every upgrade so far is additive defaults plus idempotent launch tasks. See [[Persistence and Migrations]]. — **Fixed.**
- `README.md:250` says views do not own persistence behaviour. That holds for history (locking, snapshots and corrections stay inside `WorkoutRepository` and `CorrectionService`), but six view files insert and delete catalog and schedule records directly (19 sites, listed on [[Architecture and Code Layout]]) and the version fork is triggered from `WorkoutTracker/Views/RoutineEditorView.swift:334-344`. — **Fixed.**
- `README.md` lists "Exercise and Machine Editor" and "Data Safety Check" as screens. There is no separate machine editor (machines are blocks inside `ExerciseEditorView`), and the Data Safety Check opens only from an import or export result (`WorkoutTracker/Views/ImportExportView.swift:240-253`), although `DataSafetyCheckView.swift:5` calls itself "Screen 11". See [[Demo Data and Data Safety]]. — **Fixed.**
- `README.md:265` ends in an empty bullet. — **Fixed.**
- `DesignSystem.html` (last changed 2026-06-28) no longer matches `WorkoutTracker/Views/Theme.swift`, which claims to mirror it (`Theme.swift:6`): status colours, timer colours and several tokens differ. Details on [[Design System and Theme]]. — **Fixed (page regenerated from Theme.swift).**
- `CLAUDE.md` names `design/Sets-App-Screens.fig`; the `design/` folder does not exist yet (expected: no release has been cut under that rule). — **Still open, expected: the folder appears with the first release cut under the rule.**

### Code comments that no longer describe the code

- `WorkoutTracker/Services/DataIntegrityService.swift:513-515` says `autoRepair` runs "at launch". `WorkoutTracker/App/WorkoutTrackerApp.swift:44-59` never calls it; it runs on import only (`WorkoutTracker/Services/ExportImportService.swift:490`). — **Fixed.**
- `WorkoutTracker/Persistence/WorkoutRepository.swift:13`, `:206`, `:236` point callers to `applyCorrection`, which does not exist; the API is `CorrectionService.correct` / `correctActualWeight` / `correctActualReps`. — **Fixed.**
- `WorkoutTracker/Persistence/Schema.swift:20-21` names `MigrationSafetyTests`; the guard is `MigrationIntegrityTests.test17_migrationPlanIsSafe`. — **Fixed.**
- `WorkoutTracker/Models/WorkoutSession.swift:62-63` says `deletedAt` is only used for demo cleanup and history is never deleted from the UI. `WorkoutHistoryDetailView.swift:39-56` and `TodayWorkoutView.swift:533` soft-delete sessions through `WorkoutRepository.softDeleteSession`. `WorkoutSession.swift:430` says sessions are never edited after start; unlocked sessions are rewritten by `CatalogSyncService.reconcileStrengthSets` (`:157-170`) and `WorkoutRepository.setSessionPlannedSets` (`:457-460`). The invariant that holds is "never changed after lock". — **Fixed (both comments).**
- `WorkoutTracker/Models/Routine.swift:27-28` and `Catalog.swift:10-11` say hard deletes happen only for demo cleanup. Scratch routines that no session ever used are hard-deleted in `RoutineEditorView.swift:450`, `CalendarView.swift:307`, `:317` and `ScheduleWorkoutSheet.swift:207`. History is unaffected. — **Fixed (Routine.swift and RoutineListView.swift comments).**
- `WorkoutTracker/Models/Catalog.swift:152-153` says every setting picker reads `MachineSettingDefinition.valueRange` (0...15). The exercise editor uses `PickRange.settingValue` (1...20) at `ExerciseEditorView.swift:704`; the in-workout pickers and both CSV importers use `valueRange`. — **Fixed in code: `PickRange.settingValue` is now `MachineSettingDefinition.valueRange` (R-171).**
- `WorkoutTracker/Views/SessionExerciseSheet.swift:6-18` header: the title is the exercise type, not the name (`:127-136`); a machine dropdown exists (`:839-871`); the rest indicator is a ring, not a left-to-right fill (`:991-1001`); there is no cooldown row. — **Fixed.**
- `WorkoutTracker/Views/RestCountdownViews.swift` (`RestFill`, `RevealMask`, `startRestReveal`) is referenced nowhere outside its own file, though its header says `RestTimerBar` uses it. `WorkoutComponents.swift:5-7` lists an add-unplanned-exercise sheet and a "this workout only / future default" choice that are not in the file. — **Fixed (both headers; the unused file is kept and its header says so).**
- `WorkoutTracker/Services/GuidedTimerService.swift:9-14` says cardio has no rest and stretch transitions are fixed at 5 s; the plan uses the workout's cardio between-exercises rest when above zero (`:113-114`) and the configurable stretch rests (`:110-112`). `WorkoutTracker/Views/SettingsView.swift:54` also hard-codes "a 5-second get-ready"; 5 s is only the default of the routine's "Between stretches" rest (0 to 60 s, `RestSettingsSections.swift:24`, `TypeRests.swift:29-32`). — **Fixed (service header and Settings footer).**
- `WorkoutTracker/Services/ExportImportService.swift:18-20` says per-exercise rest is no longer written. `Exercise.defaultRest` still exists (`Catalog.swift:211-212`), nothing assigns it, so it is a constant 90 s, and `CatalogSyncService.isStale` / `setPlannedSets` (`CatalogSyncService.swift:80-81`, `:98`) treat it as the truth. That is why a CSV `set_cooldown` reverts on the next library sync (accepted issue A-004 on [[Known Issues and Bug History]]). The per-exercise `plannedRestBetweenSets` on a session is snapshotted and editable but never read by a timer; `SessionEditorView.swift:126` discards it. — **Fixed in code: library sync and workout snapshots no longer consult `Exercise.defaultRest` (R-170); the stored fields stay and their comments say they are legacy.**
- `WorkoutTracker/Views/ImportExportView.swift:163` ("nothing is overwritten") and the view header ("only ADDS records") are narrower than `restore()`, which then runs prune, duplicate-set removal, purge of discarded workouts, distance-unit freeze, structure migration and `autoRepair` (`ExportImportService.swift:475-490`). `ImportExportView.swift:229` says "setK_reps/setK_weight (up to 15)"; the importer reads as many pairs as the header defines (`CSVRoutineImporter.swift:250-253`). — **Fixed (header, both footers, importer header).**
- `WorkoutTracker/App/WorkoutTrackerApp.swift:5-6` says demo data is seeded "on first launch"; `reconcileDemoData()` runs every launch and reseeds until the user has their own data. — **Fixed.**
- `WorkoutTracker/Models/Catalog.swift:204-206` says exercise photos are for strength and cardio only; the editor shows Photo for stretches too. — **Fixed.**
- `WorkoutTracker/Models/Routine.swift:180` calls `plannedWeight` "pounds only" though `WeightUnit` allows a kg label (numbers are never converted; open issue O-010). — **Fixed (comment; O-010 itself is still open).**
- Data Safety Check comments number the checks 1 to 12, but check 12 is coded before 11 (`DataIntegrityService.swift:374`, `:416`). — **Fixed (comments renumbered to match code order).**
- Code comments cite numbered data-safety principles #1 to #8; `README.md` has five unnumbered principles and no numbered list exists anywhere in the repository. The principle table on [[Demo Data and Data Safety]] was reconstructed from the citations. — **Fixed (README now lists principles 1 to 8).**

### Project facts worth knowing

- `project.yml:4` says Xcode 16+, but `WorkoutTracker/Views/RootView.swift:52-53` uses `.tabBarMinimizeBehavior` under `#available(iOS 26.0, *)`, which needs the iOS 26 SDK. This was inferred from the API, not confirmed by building with Xcode 16. — **Fixed (project.yml says Xcode 26 or later; still an inference from the API).**
- `SessionStatus.scheduled` and `.missed` are never assigned (only the unknown-raw fallback at `WorkoutSession.swift:103`), though `CalendarView` still styles them. — **Still open (raw values are persisted strings; removing the cases is a data decision).**
- `DemoDataView` counts include soft-deleted records while `hasExistingUserData` excludes them; `hasDemoData()` counts only routines and sessions, so Re-seed can become available while demo exercises and machines still exist and would then add a second set. — **Still open.**
- `images/stretches/` (16 PNGs plus an `optimized/` set) is referenced by nothing in the app or project files; the app shows each exercise's stored photo data (`AnimatedImageView(data:)`), which the Google Sheet import fetches from the row's `photo_url`. `images/stretches/stretch_images.psd` is untracked. — **Still open (not a defect: the folder is the artwork source that was uploaded for `photo_url` import; the app shows each exercise's stored photo data, not the asset catalog).**
- `claude-light-test.txt` at the repository root is a stray file. — **Fixed (removed).**
- The on-device store path was not verified: `AppContainer` passes no URL, and "Application Support/default.store" is only what the DEBUG reset helper assumes. — **Still unverified.**
