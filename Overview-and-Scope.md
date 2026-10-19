Sets (Xcode target `WorkoutTracker`, README title "Workout Tracker") is a native iPhone workout tracker built with SwiftUI and SwiftData for iOS 17 and later. Its organising idea, quoted from `README.md:5`, is that **"What you did in the past should remain trustworthy, even when your plans change."** This page describes the product principles, the workout lifecycle, the architecture decision that follows from the principle, and what is in and out of scope. Every claim below was checked against the source at `main` @ `61d4b44` (2026-10-19); where `README.md` and the code disagree, the code is described and the gap is listed at the end.

## The product problem

`README.md:13-25` separates two kinds of information: **plans**, which should be flexible (exercises, weights, schedules and routines can change at any time), and **history**, which should be stable (changing tomorrow's routine must not silently change the record of what was done three months ago). Rather than keeping workouts as editable rows in one table, the app separates future intent from completed activity and keeps that split visible in the UI. The persisted form of this split is described in [[Data Model]] and [[Routine Versioning and Immutability]].

## The five design principles

These are the five `###` headings under "Design principles" in `README.md:29-57`.

| Principle (`README.md`) | What it means | Where it lives in code |
|---|---|---|
| History is a record, not a template (`:31`) | Completed workouts are immutable; a later routine change does not touch them. | `WorkoutTracker/Models/WorkoutSession.swift:8-20` (immutability contract); `WorkoutTracker/Persistence/WorkoutRepository.swift` refuses writes to locked sessions (`isLocked` guards at `:161`, `:179`, `:187`, `:205`, `:221`, `:235`, `:249`, `:346`, `:393`, `:410`, `:454`, `:478`, `:494`) |
| Changes affect the future (`:37`) | Editing a routine creates a new version instead of mutating the one past workouts reference. | `WorkoutTracker/Models/Routine.swift:5-10`; `WorkoutTracker/Persistence/RoutineRepository.swift:144` (`makeNewVersion`), `:183` (`editRoutine`) |
| Corrections preserve what happened (`:43`) | Mistakes are fixed by append-only correction events; the original value stays. | `WorkoutTracker/Models/Events.swift:5-7`; `WorkoutTracker/Persistence/CorrectionService.swift:5-8` |
| Destructive actions should be difficult (`:49`) | History is protected from accidental deletion, destructive migrations and routine edits that rewrite the past. | Soft deletes in `WorkoutTracker/Models/Catalog.swift:9-12`; migration rules in `WorkoutTracker/Persistence/Schema.swift:13-21`; the store is never auto-deleted, `WorkoutTracker/Persistence/AppContainer.swift:19-23` |
| The interface should stay out of the workout (`:53`) | During a workout the next action is prominent and navigation is minimised. | `WorkoutTracker/Views/SessionExerciseSheet.swift:5-13`; the rest timer occupies the Complete-Set button slot (`:13-14`) |

Code comments across the model and persistence layers cite **numbered** principles (`#1` to `#8`, for example `WorkoutTracker/Models/WorkoutSession.swift:8`, `WorkoutTracker/Persistence/Schema.swift:7`, `WorkoutTracker/Persistence/DemoDataManager.swift:5`). The README's list is unnumbered and has five entries, so the numbers refer to an older or external list; see "Discrepancies" below.

## The workout lifecycle: Plan, Start, Perform, Complete, Review

`README.md:61-87` describes the MVP as covering the full lifecycle. The implementing screen for each stage:

| Stage | README (`README.md`) | Implementation |
|---|---|---|
| **Plan** | Create reusable routines with exercises, machine settings, weights, reps and scheduling (`:65-67`). | `WorkoutTracker/Views/RoutineEditorView.swift` (edits a routine's active version), `WorkoutTracker/Views/SetBuilderSheet.swift` (set-by-set plan), `WorkoutTracker/Views/ScheduleWorkoutSheet.swift` and `WorkoutTracker/Views/RecurrenceEditor.swift` (recurrence). See [[Routine Versioning and Immutability]] and [[Scheduling and the Today Screen]]. |
| **Start** | A workout scheduled for today opens directly (`:69-71`). | `WorkoutTracker/Views/TodayWorkoutView.swift:5-9`: a routine scheduled today "is started as soon as the tab shows it". Session creation goes through `WorkoutRepository.startWorkout` (`WorkoutTracker/Persistence/WorkoutRepository.swift:32`), which snapshots the routine. |
| **Perform** | Move through exercises and sets with the current task prominent; the rest timer is part of the completion interaction (`:73-77`). | `WorkoutTracker/Views/WorkoutRunnerView.swift` (live list, embedded inline on the Workout tab) and `WorkoutTracker/Views/SessionExerciseSheet.swift` (per-exercise logging modal). Rest: `WorkoutTracker/Services/RestTimerService.swift`, `WorkoutTracker/Views/InCardTimers.swift`, `WorkoutTracker/Views/RestCountdownViews.swift`. See [[Running a Workout]]. |
| **Complete** | Finishing creates a historical snapshot (`:79-83`). | `WorkoutRepository.finishWorkout` (`WorkoutTracker/Persistence/WorkoutRepository.swift:277`) and `lock` (`:371`) set `lockedAt`; `WorkoutSession.isLocked` is `lockedAt != nil` (`WorkoutTracker/Models/WorkoutSession.swift:111`). Note the snapshot is actually taken at **start**, not at completion (`WorkoutRepository.swift:8-10`); completion locks it. |
| **Review** | Calendar and history views revisit past activity (`:85-87`). | `WorkoutTracker/Views/CalendarView.swift` (month grid) and `WorkoutTracker/Views/WorkoutHistoryDetailView.swift` (read-only summary with correction mode). See [[Calendar and History]]. |

## The architecture decision: versioned routine snapshots

`README.md:91-123` explains that a UX principle required a system model. A conventional design lets a completed workout keep referencing the current routine, so a routine edit changes the meaning of the record. The app instead stores versioned snapshots:

```text
Routine
   ↓
Routine Version A ─────→ Completed Workout A
   ↓
Routine Version B ─────→ Future Workout
```

In code (`WorkoutTracker/Models/Routine.swift:5-10`): a `Routine` is a stable identity plus a name; its content lives in `RoutineVersion` records, one of which is active. `RoutineRepository.editRoutine` (`WorkoutTracker/Persistence/RoutineRepository.swift:183`) forks a new version when any session references the current one (`isReferencedBySession`, `:128`). A `WorkoutSession` stores the `routineVersionId` it was created from and, in addition, copies every planned value into its own child records at start (`WorkoutTracker/Models/WorkoutSession.swift:9-15`), so a locked session never reads live routine data at all. The versioning decision at the UI level is made in `RoutineEditorView.ensureEditableVersion` (`WorkoutTracker/Views/RoutineEditorView.swift:334-344`), which edits the active version in place only if nothing references it. Full detail: [[Routine Versioning and Immutability]].

## Protecting trust in the data

The README's principle-to-behaviour table (`README.md:131-139`), with the code that implements each row:

| Product principle | System behaviour (README) | Code |
|---|---|---|
| Completed sessions should not change | Completed sessions are locked | `WorkoutSession.lockedAt` / `isLocked` (`WorkoutTracker/Models/WorkoutSession.swift:66`, `:111`); guards throughout `WorkoutTracker/Persistence/WorkoutRepository.swift` |
| Routine edits should affect the future | Edits create new routine versions | `RoutineRepository.makeNewVersion` (`WorkoutTracker/Persistence/RoutineRepository.swift:144`) |
| History should reflect what was planned then | Sessions retain independent snapshots | `WorkoutRepository.startWorkout` snapshot-on-start (`WorkoutTracker/Persistence/WorkoutRepository.swift:8-10`, `:32`) |
| Corrections should be transparent | Corrections are append-only | `WorkoutCorrectionEvent` (`WorkoutTracker/Models/Events.swift:17`), `CorrectionService.correct` (`WorkoutTracker/Persistence/CorrectionService.swift:22`) |
| Removing something should not destroy history | User-facing deletion is soft deletion | `deletedAt` on catalog entities (`WorkoutTracker/Models/Catalog.swift:9-12`); `RoutineRepository.softDelete` for routines, exercises, machines (`WorkoutTracker/Persistence/RoutineRepository.swift:277`, `:284`, `:321`); `WorkoutRepository.softDeleteSession` (`:361`). Exceptions where a view hard-deletes a just-created or cloned routine are listed in [[Architecture and Code Layout]]. |
| App upgrades should not erase activity | Persistence uses explicit versioned migrations | `WorkoutSchemaV1` and `WorkoutMigrationPlan` (`WorkoutTracker/Persistence/Schema.swift:54`, `:73`); the store is never recreated on failure (`WorkoutTracker/Persistence/AppContainer.swift:47-57`). See [[Persistence and Migrations]]. |
| Demo content should never contaminate real history | Demo-origin data remains identifiable | `DataSource` (`.user` / `.seedDemo`) set once and never flipped (`WorkoutTracker/Models/Enums.swift:19`, `WorkoutTracker/Models/Catalog.swift:13-15`); `DemoDataManager` (`WorkoutTracker/Persistence/DemoDataManager.swift`). See [[Demo Data and Data Safety]]. |

`README.md:141-145` frames this as product trust rather than data integrity for its own sake.

## What is in scope

`README.md:184-198` lists eleven MVP features. Each was checked against `WorkoutTracker/Views/`:

| README item | Implementing view(s) | Where it is reached |
|---|---|---|
| Today's Workout | `WorkoutTracker/Views/TodayWorkoutView.swift` ("Screen 1, the Workout tab", `:5`) | The Workout tab, `WorkoutTracker/Views/RootView.swift:27-29`; the app always opens here (`RootView.swift:14`) |
| Active Workout | `WorkoutTracker/Views/WorkoutRunnerView.swift` (live exercise list, embedded inline, `:5-10`) plus `WorkoutTracker/Views/SessionExerciseSheet.swift` (per-exercise logging) and `WorkoutTracker/Views/SessionEditorView.swift` (edit an in-progress workout) | Inline on the Workout tab |
| Rest Timer | `WorkoutTracker/Services/RestTimerService.swift`; visuals in `WorkoutTracker/Views/InCardTimers.swift` (`RestRingTimer`), `WorkoutTracker/Views/RestCountdownViews.swift` (`RestTimerBar`) and the Complete-Set button slot in `SessionExerciseSheet.swift:13-14` | Inside the exercise card during a workout |
| Routine List | `WorkoutTracker/Views/RoutineListView.swift` ("Screen 4", `:5-6`) | Settings ▸ Build ▸ Routines (`WorkoutTracker/Views/SettingsView.swift:20-26`); `SettingsView.swift:5-6` notes routines "previously lived in their own tabs" |
| Routine Editor | `WorkoutTracker/Views/RoutineEditorView.swift` ("Screen 5"), `RoutineEditorSupport.swift`, `SetBuilderSheet.swift`, `RestSettingsSections.swift` | From the routine list, the Calendar and the Add Workout flow |
| Exercise and Machine Editor | `WorkoutTracker/Views/ExerciseEditorView.swift` (1,008 lines; machines are edited as blocks inside the exercise editor, `:8-10`) and `WorkoutTracker/Views/ExerciseLibraryView.swift`; mid-workout machine settings via `MachineSettingEditSheet` (`WorkoutTracker/Views/WorkoutComponents.swift:185`) and `AddMachineSettingSheet` (`SessionExerciseSheet.swift:1230`). No standalone machine editor view was found. | Settings ▸ Build ▸ Exercises (`SettingsView.swift:27-31`) |
| Calendar | `WorkoutTracker/Views/CalendarView.swift` ("Screen 7", `:5`) | The Calendar tab (`RootView.swift:31-33`) |
| Workout History | `WorkoutTracker/Views/WorkoutHistoryDetailView.swift` ("Screen 8", `:5`) | From the Calendar day detail and the Workout tab's completed cards |
| Import / Export | `WorkoutTracker/Views/ImportExportView.swift` ("Screen 9", `:5`) | Settings ▸ Backup (`SettingsView.swift:57-61`) |
| Demo Data | `WorkoutTracker/Views/DemoDataView.swift` ("Screen 10", `:5`) | Settings ▸ Testing (`SettingsView.swift:63-67`) |
| Data Safety Check | `WorkoutTracker/Views/DataSafetyCheckView.swift` ("Screen 11", `:5`) | Presented by Import / Export only, when an import or export finds something to fix (`DataSafetyCheckView.swift:5-6`; `SettingsView.swift:6-7`) |

The view headers number screens 1, 3, 4, 5, 7, 8, 9, 10 and 11; no "Screen 2" or "Screen 6" header exists, and the numbering's source document is not in the repository. The three top-level tabs are Workout, Calendar and Settings (`WorkoutTracker/Views/RootView.swift:27-38`).

Two features not in the README list also exist: a **Google Sheet import** (`WorkoutTracker/Services/GoogleSheetImport.swift`, `WorkoutTracker/Services/SheetScheduleImporter.swift`; UI in `ImportExportView.swift:41-47`) and **CSV imports** for routines and the exercise library (`WorkoutTracker/Services/CSVRoutineImporter.swift`, `WorkoutTracker/Services/CSVExerciseImporter.swift`). Both are documented in [[Import and Export]]. A **guided timer** for cardio and stretching runs (`WorkoutTracker/Services/GuidedTimerService.swift`, `WorkoutTracker/Views/GuidedTimerPanel.swift`) is covered in [[Running a Workout]].

## What is deliberately deferred

`README.md:206-215` lists six capabilities that were deferred. Status in the code at `61d4b44`:

| Deferred item | Found in code? |
|---|---|
| progression recommendations | Not found. A grep of `WorkoutTracker/Views/` for "progression" returns nothing; `GuidedTimerService.swift:5` uses the word for timer phase progression, which is unrelated. |
| richer recurrence editing | **Partly present.** `WorkoutTracker/Models/ScheduleRule.swift:5-8` still says "The MVP UI only exposes simple options (a weekday, 'every N days/weeks')", but `WorkoutTracker/Views/ScheduleWorkoutSheet.swift:5-7` documents and implements FREQ (daily/weekly/monthly), INTERVAL, BYDAY, BYMONTHDAY and an end condition (never / until date / after N occurrences), and `WorkoutTracker/Views/RecurrenceEditor.swift:5-6` is a reusable RRULE-style editor. |
| monthly statistics | Not found. No view computes statistics; `CalendarView.swift` is a month grid of markers only (`:5-8`). |
| machine groupings | Not found. `Machine` (`WorkoutTracker/Models/Catalog.swift:60`) has no group field. |
| multiple gym locations in the UI | **Model only.** `GymLocation` exists (`WorkoutTracker/Models/Catalog.swift:29`, "v1 assumes a single gym location, but the model supports multiple locations", `:26-27`) and `Machine.locationId` is an optional `UUID?` (`Catalog.swift:65`). No file in `WorkoutTracker/Views/` references `GymLocation`; it appears only in the schema, export/import, demo cleanup, integrity checks and the debug wipe. The bundled `WorkoutTracker/Resources/DemoData.json` has zero locations. The README's wording ("in the UI") is therefore accurate. |
| cloud synchronization | Not present. See the next section. |

## Local-first, offline, no accounts

`README.md` says the app is "intentionally local-first" with "no account system, server, or iCloud dependency" and, since commit dcc1f53, names the only network use: the opt-in Google Sheet import and `photo_url` photo fetches. (At 61d4b44 it said "offline-only".) Verified:

- **No CloudKit.** Both container configurations pass `cloudKitDatabase: .none` (`WorkoutTracker/Persistence/AppContainer.swift:30` and `:86`); the file header (`:5-7`) states "no CloudKit, no server". A grep for `CloudKit` / `iCloud` in `WorkoutTracker/` finds only those lines and two user-facing strings about files stored in iCloud Drive (`WorkoutTracker/Services/CSVRoutineImporter.swift:132`, `:184`).
- **No accounts, no push.** `WorkoutTracker/Services/NotificationService.swift:5-6`: "Local only — no push, no server."
- **The network is used in exactly two opt-in import paths**, both found by grepping for `URLSession`:
  1. `WorkoutTracker/Services/GoogleSheetImport.swift:247`, `:257`, `:267` download a public Google Sheet's tab list (`htmlview`) and each tab as CSV over `URLSession.shared`. The sheet must be shared as "Anyone with the link can view" (`:5-6`).
  2. `WorkoutTracker/Services/CSVExerciseImporter.swift:599` fetches an exercise photo from a `photo_url` column (Google Drive links are rewritten to direct-download endpoints, `:617-618`).

So "local-first" is accurate, and "offline" holds for everything except the Google Sheet import and `photo_url` downloads, which the user triggers from Settings ▸ Backup ▸ Import / Export. Core use (planning, running, reviewing workouts, JSON backup and restore, CSV file import) needs no connection.

Related pages: [[Getting Started]], [[Architecture and Code Layout]], [[Data Model]], [[Design System and Theme]], [[Settings]].

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **"Offline-only" and "local import / export" vs. network imports.** `README.md:200` and `:236` say offline-only / local import-export, but `WorkoutTracker/Services/GoogleSheetImport.swift:267` and `WorkoutTracker/Services/CSVExerciseImporter.swift:599` use `URLSession` to download a Google Sheet and exercise photos. Both are opt-in import features; the rest of the app is offline.
2. **Richer recurrence editing is listed as deferred but is largely built.** `README.md:212` defers it and `WorkoutTracker/Models/ScheduleRule.swift:5-8` still describes a simple MVP UI, while `WorkoutTracker/Views/ScheduleWorkoutSheet.swift:5-7` and `WorkoutTracker/Views/RecurrenceEditor.swift` implement FREQ/INTERVAL/BYDAY/BYMONTHDAY and end conditions. The `ScheduleRule.swift` comment is stale.
3. **Numbered principles without a numbered list.** Code comments cite principles `#1`–`#8` (e.g. `WorkoutTracker/Models/WorkoutSession.swift:8`, `WorkoutTracker/Persistence/Schema.swift:7`), but `README.md:29-57` has five unnumbered principles. No numbered list was found under `WorkoutTracker/` or in `README.md` (`_reports/` and `.claude/` were not read for this page).
4. **Snapshot timing.** `README.md:81` says "Finishing a workout creates a historical snapshot"; in code the snapshot is taken when the workout **starts** (`WorkoutTracker/Persistence/WorkoutRepository.swift:8-10`, `WorkoutTracker/Models/WorkoutSession.swift:9-12`) and finishing **locks** it (`WorkoutRepository.swift:277`, `:371`). The user-visible outcome is the same; the mechanism differs.
5. **Name.** `README.md:1` and `:3` call the product "Workout Tracker"; the shipped display name is "Sets" (`project.yml:38`, `WorkoutTracker.xcodeproj/project.pbxproj:323`) and Settings shows "Sets 1.1 (4)" (`WorkoutTracker/Views/SettingsView.swift:82-90`).
6. **Routine List location.** The README lists "Routine List" as an MVP feature without saying where it lives; it is no longer a tab but a row under Settings ▸ Build (`WorkoutTracker/Views/SettingsView.swift:5-6`, `:20-26`).
7. **Trailing empty bullet.** `README.md:265` is a bare `-` at the end of the "Testing the product rules" list, which renders as an empty bullet.
