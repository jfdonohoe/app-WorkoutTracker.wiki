The Calendar tab is where recorded workouts and future plans meet: a month grid marks past sessions and scheduled days, and selecting a day shows either the sessions recorded that day or the routines scheduled for it. Recorded sessions open a read-only history detail where the only edits are append-only corrections and a soft delete; a workout still in progress is edited through a separate editor. This page covers `CalendarView`, `WorkoutHistoryDetailView`, `WorkoutPeekSheet` and `SessionEditorView`, read from `main` at 61d4b44 (2026-10-19).

Related pages: [[Scheduling and the Today Screen]], [[Running a Workout]], [[Routine Versioning and Immutability]], [[Data Model]], [[Design System and Theme]].

## History versus plans

The distinction the README calls "history is a record, not a template" shows up in the Calendar as two different data sources:

- **History** is a `WorkoutSession` record. A session is placed on the day of `completedAt ?? startedAt ?? scheduledDate` (`WorkoutTracker/Views/CalendarView.swift:385-387`) and must have `deletedAt == nil` (`:200`, `:360`). Once finished a session is locked (`WorkoutRepository.lock`, `WorkoutTracker/Persistence/WorkoutRepository.swift:371-376`) and `CatalogSyncService` never changes it (`WorkoutTracker/Persistence/CatalogSyncService.swift:12-15`).
- **Plans** are computed, not stored: `ScheduleService.scheduledRoutineIds(on:rules:)` expands the non-deleted `ScheduleRule`s for a day and the result is intersected with routines that still exist, so a rule whose routine was deleted draws no dot and no detail (`CalendarView.swift:376-383`). No session is created for a future day; sessions appear only when the user starts one (`CalendarView.swift:6-8`).
- When a day has a session, the session wins: the dot and the detail come from the session, and the schedule is not consulted (`:359-363`, `:200-201`).

## The month grid

- Header: previous/next month chevrons around the month and year (`CalendarView.swift:124-132`, `:413-419`).
- Weekday labels start at the calendar's `firstWeekday`, matching the grid padding (`:142-148`, `:421-434`). Pinned by `WorkoutTrackerTests/SplitAuditFixesTests.swift:218` `testWeekdayHeaderStartsOnTheCalendarsFirstWeekday`.
- Seven-column `LazyVGrid`; each cell is the day number (accent colour when today), a 7 pt status dot, and an accent-tinted (15 %) background when selected (`:150-178`).
- **Dot colour** (`statusColor`, `:389-398`): Completed green, Partial orange, Missed red, Abandoned gray, In Progress yellow, Scheduled blue. These are SwiftUI system colours (`.green`, `.orange`…), not `Theme` tokens.
- **Dot priority** when a day has several sessions (`statusRank`, `:400-409`): completed 5, partial 4, started 3, abandoned 2, missed 1, scheduled 0; the highest wins (`:361-363`).
- With no session, a scheduled day is red if it is before today ("missed") and blue otherwise (`:364-373`).
- The legend shows four entries only: Completed, Partial, Missed, Scheduled (`:180-192`).

## Day detail

Below the grid, a white card (`Theme.surface`, radius 16) headed by the full date (`CalendarView.swift:196-267`).

- **Days with sessions**: one row per session with a status dot, the session's `routineName` and status, linking to `WorkoutHistoryDetailView` with the tab bar hidden (`:230-246`). An `abandoned` session is shown as "Partial" here (`:231-232`).
- **Days with only a schedule**: "Scheduled: {routine}" in `Theme.statusBlue` for today or later, "Missed: {routine}" in `Theme.statusRed` for past days (`:202-209`). Each has a menu: "Edit routine" (future days only) and "Delete" (`:211-222`).
- Otherwise "No workouts." (`:225-227`).
- **Add a workout** menu (`:249-262`): "Add one" lists every routine and a "Create a Routine" entry; "Schedule recurring…" opens `ScheduleWorkoutSheet` for the selected day (`:69`). "Add one" inserts a one-off `ScheduleRule`: weekly, interval 1, the day's weekday, `startDate == untilDate == day`, with the routine's source (`:112-120`). "Create a Routine" opens the routine editor in creation mode and adds the new routine as a one-off on Save (`:70-75`, `:104-110`).

### Editing a future scheduled routine

"Edit routine" clones the routine and opens `RoutineEditorView(isCreating: true, scheduleRoutineId: original)` on the clone, so the original is untouched until a scope is chosen (`CalendarView.swift:76-84`, `:271-276`). On Save a dialog asks "Apply changes to…" (`:85-92`):

- **Just this day**: the original's rules get an exception on that day and the edited clone is scheduled as a one-off on it (`:283-292`).
- **All future recurrences**: the clone's content replaces the original's (as a new version, `RoutineRepository.replaceContent`), any schedule set on the clone moves onto the original, and the clone is deleted (`:293-308`).
- **Cancel** deletes the clone and any rules made for it (`:313-321`).

Recurrence edits inside that editor apply live to the original's first recurring rule (`WorkoutTracker/Views/RoutineEditorView.swift:296-317`).

### Deleting a scheduled occurrence

If a recurring rule occurs on the day, a dialog offers "Delete for this day only" (adds an exception) or "Delete this and future occurrences" (sets `untilDate` to the day before and refreshes the RRULE); a one-off is removed directly (`CalendarView.swift:93-99`, `:325-353`).

### Catalog reconcile

The Calendar reconciles every routine with the library once per view lifetime, guarded by `hasSyncedCatalog`, rather than on every tab switch (`CalendarView.swift:27-30`, `:62-68`). See [[Exercise Library and Machines]].

## Workout history detail

`WorkoutHistoryDetailView` is "Screen 8. Read-only summary of a recorded workout" (`WorkoutTracker/Views/WorkoutHistoryDetailView.swift:5-7`). It is reached from the Calendar day detail (`CalendarView.swift:233-235`) and, with `isSummary: true`, as the post-workout summary sheet from the Workout tab (`WorkoutTracker/Views/TodayWorkoutView.swift:193-196`).

### What is shown

- **Success header** (summary mode only): a green seal, "Workout complete!" and "Nice work — N sets logged in M min." (`WorkoutHistoryDetailView.swift:75-93`).
- **Summary**: Date (`completedAt ?? startedAt`), Started, Ended, Status, counts of Completed / Partial / Skipped exercises, "Sets completed x / y", a "Demo data" label in orange for `seedDemo` sessions, and, when `session.isLocked`, "Locked history — immutable" with a lock icon in secondary colour (`:95-118`).
- **One section per exercise** (`:120-155`): Started/Ended times, snapshotted machine settings by order, then either the set rows (any exercise with sets, or any strength exercise), the kind's structure rows, or legacy rows for workouts recorded before the exercise structure, then Notes. The header shows the name and a trailing status word: "Skipped" red, "Partial" orange, "Done" green (`:146-154`).
- **Structure rows** (`:157-175`): static stretch Hold/Reps/Per side/Sets; dynamic stretch Reps/Per side/Sets; Intervals "Rounds: n (w s on / r s off)"; Distance planned "Distance" and actual "Done"; everything else "Duration: n min"; cardio kinds add "Intensity".
- **Set rows** (`:192-234`): check icon, "Set n" (numbered once per set across sides, `index / sideLabels.count + 1`, with the side appended), "Planned W unit × R" as caption; on the right the actual "W unit × R", a signed delta such as "+10 lb, -2 reps" in orange when it differs from the plan (`deltaText`, `:255-269`), the perceived effort, and "corrected" in blue when a correction applies. An incomplete set shows "—".
- **Corrections** section, present only when there are any: "{field}: {previous} → {corrected}" with timestamp and optional note (`:236-249`).
- **Delete workout** at the very bottom: "This removes the workout from your calendar and history." It calls `WorkoutRepository.softDeleteSession`, which sets `deletedAt` and logs an audit event; nothing is destroyed (`:39-56`; `WorkoutRepository.swift:358-369`).

### How locked sessions are rendered

- The lock label in the summary is the only visual marker (`WorkoutHistoryDetailView.swift:114-116`). No field is editable in place; the toolbar's only mode is correction mode (`:60-63`).
- Elsewhere a locked session hides its controls: the exercise sheet drops the Edit button and the peek sheet (`WorkoutTracker/Views/SessionExerciseSheet.swift:120-125`, `:137-140`), and the runner drops the rest steppers (`WorkoutTracker/Views/WorkoutRunnerView.swift:125-133`).
- Repository write paths refuse locked sessions: `setRests` (`WorkoutRepository.swift:345-346`), `reopen` (`:393-399`), `addUnplannedExercise` (`:408-410`), and `CatalogSyncService` (`CatalogSyncService.swift:116`, `:336-338`). Tests: `WorkoutTrackerTests/LockedHistoryTests.swift:27` `testStoppedWorkoutIsNeverReopenedOrResynced`, `:149` `testSessionSettingEditsRefusedWhenLocked`; `WorkoutTrackerTests/CatalogSyncTests.swift:47` `testReconcileNeverTouchesLockedSession`; `WorkoutTrackerTests/RoutineRestTests.swift:52` `testFinishedWorkoutCannotChangeRest`.

### Unit display

- **Weight** rows use `WeightUnit.current`, the unit chosen in Settings right now (`WorkoutHistoryDetailView.swift:206`, `:212`, `:262`, `:295`). Switching the unit relabels past weights; numbers are never converted (`WorkoutTracker/Models/ExerciseKinds.swift:179-190`; Settings footer at `WorkoutTracker/Views/SettingsView.swift:44`).
- **Distance** rows use `session.distanceUnit`, which is frozen into `distanceUnitRaw` when the session is locked and backfilled at launch for sessions locked before the field existed (`:159`, `:169-170`; `WorkoutTracker/Models/WorkoutSession.swift:68-76`; `WorkoutRepository.swift:371-388`; `WorkoutTracker/App/WorkoutTrackerApp.swift:55-56`). Tests: `LockedHistoryTests.swift:105` `testDistanceUnitIsFrozenAtLock`, `:125` `testRelockKeepsRecordedUnit`.

## Corrections

Corrections are the only way to change a recorded value, and they are append-only (`WorkoutTracker/Persistence/CorrectionService.swift:5-8`).

- Tap **Edit** in the toolbar to enter correction mode; completed sets gain a blue pencil and tapping one opens `CorrectionSheet` (`WorkoutHistoryDetailView.swift:60-63`, `:197-199`, `:228-230`).
- The sheet ("Correct Set n · side") offers Weight 0–2000 in steps of 5, Reps 0–100, and an optional reason; its footer says "Original values are preserved. This adds an append-only correction event." (`:273-311`). It starts from the currently effective (already corrected) values (`:287-288`).
- Save writes one `WorkoutCorrectionEvent` per changed field through `CorrectionService.correctActualWeight` / `correctActualReps`, each also logging an audit event (`:314-322`; `CorrectionService.swift:20-66`). Correcting is allowed on locked sessions "— that's the point" (`CorrectionService.swift:20`).
- Display layers the latest event per (set id, field) over the original (`CorrectedView`, `CorrectionService.swift:72-99`). Only `actualWeight` and `actualReps` of completed sets can be corrected; planned values, cardio durations, distances and stretches have no correction path in this view (not found in the file).
- Test: `WorkoutTrackerTests/ImmutabilityAndVersioningTests.swift:214` `test11_correctionsAppendOnly`.

## Editing a workout in progress

`SessionEditorView` is the "Full editor for a workout IN PROGRESS", opened from the workout screen's Edit button as a sheet (`WorkoutTracker/Views/SessionEditorView.swift:5-18`; `TodayWorkoutView.swift:191`). It mirrors the routine editor but writes to the live `WorkoutSession` snapshot.

| | Completed (locked) session | In-progress session |
|---|---|---|
| Where | `WorkoutHistoryDetailView` | `SessionEditorView` ("Edit Workout") and `SessionExerciseSheet` |
| Add / remove / reorder exercises | No | Yes: per-group "Add exercise", toolbar "+" for a new group of a type, `EditButton` move and swipe-delete (`SessionEditorView.swift:59-94`, `:216-236`) |
| Reorder groupings | No | Header menu "Move grouping up/down" (`:193-210`, `:239-248`) |
| Sets, reps, weight | Append-only corrections to actual values of completed sets | Tap a strength row for `SetBuilderSheet`; the result is written **to the library exercise** and reconciled back, not to the snapshot, unless the exercise has no catalog link (`:108-140`) |
| Cardio / stretch prescription | No | Not editable here; rows are display-only (`:157-163`) |
| Rests | No (`setRests` refuses, `WorkoutRepository.swift:345-346`) | Rest steppers per type; the change also updates the routine for future workouts (`:183-189`; `WorkoutRepository.swift:343-356`; `RoutineRestTests.swift:16`, `WorkoutTrackerTests/TypeRestsTests.swift:40`) |
| Delete | Soft delete from history detail | Not from this editor (finish/stop is on the runner) |

Every mutation in `SessionEditorView` is guarded by `guard !session.isLocked` (`:214-247`). On appear it reconciles the session with the library (`:79-82`). Adding an exercise filters the picker to the group's type and the session's demo/user source (`:95-106`).

## The peek sheet

`WorkoutPeekSheet` is the white panel (top corners 26, soft shadow) pinned to the bottom of an exercise during a workout (`WorkoutTracker/Views/WorkoutPeekSheet.swift:5-12`, `:30-35`). It shows "UP NEXT" and the name of the next unfinished exercise after the current one, or "LAST EXERCISE / Nothing after this one" (`:38-59`). It is not shown on a locked session (`SessionExerciseSheet.swift:120-125`). Its static `summary(_:)` is the one-line description used by workout lists and the in-progress editor, e.g. "3 sets · 90–110 lb × 6–10" for varying sets or "Hold 30s · Left/Right" for a static stretch (`:61-95`; `SessionEditorView.swift:166-167`). Tests: `WorkoutTrackerTests/WorkoutPlaybackTests.swift:94` `testUpNextSummaries`, `WorkoutTrackerTests/VaryBySetTests.swift:87`.

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. `WorkoutSession.swift:62-63` says `deletedAt` is "Only used for demo cleanup; user history is never surfaced for deletion in the UI", but the history detail has a "Delete workout" button that soft-deletes any session (`WorkoutHistoryDetailView.swift:39-56`), and `WorkoutRepository.softDeleteSession` is documented as "used by the calendar" (`WorkoutRepository.swift:358-360`). README's "User-facing deletion is soft deletion" matches the code; the model comment is stale.
2. The Calendar draws dots and the legend with SwiftUI system colours (`CalendarView.swift:182-185`, `:391-396`) while the day-detail labels use `Theme.statusRed` / `Theme.statusBlue` (`:209`), so "red" and "blue" on the same screen come from two palettes; neither matches `DesignSystem.html` (see [[Design System and Theme]]).
3. The legend lists four states but the grid can also draw gray (abandoned) and yellow (in progress) dots (`CalendarView.swift:180-188` vs `:393-395`).
4. `CalendarView.swift:5-8` calls the history "read-only"; the detail allows corrections and a soft delete. The same comment contains a typo ("arun").
5. Weight is relabelled with the current Settings unit while distance is frozen per locked session (`WorkoutHistoryDetailView.swift:206` vs `:159`). This follows the Settings footer ("label only"), but it means a locked session's weights are not unit-stable the way its distances are.
