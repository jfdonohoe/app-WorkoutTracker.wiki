Sets stores a routine's schedule as an RRULE-shaped `ScheduleRule`, expands it on the fly with pure date math in `ScheduleService`, and never creates a `WorkoutSession` for a future date: a session only exists once a workout starts. The Workout tab (`TodayWorkoutView`) is what the app opens to; it lists today's planned, in-progress and finished workouts as cards, and auto-starts the routine scheduled for today the first time the tab shows it. Local notifications are used only to wake the user at the end of a rest or guided timer. Everything below was read from `main @ 61d4b44` (2026-10-19); file paths are relative to the repository root.

## What the app opens at launch

`WorkoutTracker/App/WorkoutTrackerApp.swift` is the entry point. Its `init()` (`WorkoutTrackerApp.swift:36-65`) does, in order:

1. Returns early with a `nil` container when the process is an XCTest host (`WorkoutTrackerApp.swift:32-34`, `:37-40`), so unit tests never share a second `ModelContainer`.
2. Builds the live SwiftData container with `AppContainer.makeLive()` (`:41`) — see [[Persistence and Migrations]].
3. Runs the launch reconciliations on the main context: `SeedDataService.reconcileDemoData()` (`:45`), `CatalogSyncService.runOneTimeCleanupsIfNeeded()` (`:49`), `ExerciseStructureMigration.run()` (`:52`), `WorkoutRepository.purgeDiscardedWorkouts()` (`:54`) and `WorkoutRepository.freezeDistanceUnits()` (`:56`), saving once if any of them changed something (`:57-59`).
4. Calls `NotificationService.shared.requestAuthorizationIfNeeded()` (`:60`) — see the Notifications section below.
5. Sets the grouped-background appearance for `UICollectionView`/`UITableView` (`:63-64`); see [[Design System and Theme]].

The scene (`WorkoutTrackerApp.swift:67-97`) shows `RootView` with the two timer services injected as `@EnvironmentObject`s and, for views that only need to *command* timers, as the `timerCommands` environment value (`:72-74`, `WorkoutTracker/Views/TimerCommands.swift:14-44`). The idle timer is disabled whenever the scene is active (`:76-79`). A `SplashView` is laid over the app for `SplashTiming.hold` = 900 ms and then fades out over 0.35 s (`WorkoutTrackerApp.swift:82-94`, `WorkoutTracker/Views/SplashView.swift:51-56`).

`WorkoutTracker/Views/RootView.swift` is the tab shell. `selection` starts at `.workout` (`RootView.swift:14`), so the app always opens on the Workout tab; there is no "restore last tab" logic. The three tabs are Workout (`TodayWorkoutView`), Calendar and Settings (`:27-38`). Selecting Settings (including re-tapping it) regenerates `settingsRootID`, which rebuilds Settings' navigation stack at its root (`:15-16`, `:21-26`). On iOS 26 the tab bar minimises on scroll-down while the Workout tab is selected; earlier iOS keeps it fixed (`:43`, `:47-57`).

## The schedule model: `ScheduleRule`

`WorkoutTracker/Models/ScheduleRule.swift` is a SwiftData `@Model` that stores one recurrence for one routine, referenced by `routineId` rather than a relationship so soft-deleting the routine does not break it (`ScheduleRule.swift:16-18`).

### Fields

| Field | Meaning | Source |
|---|---|---|
| `freqRaw` → `freq` | `RecurrenceFrequency`: `.daily`, `.weekly`, `.monthly` (RRULE `FREQ`) | `ScheduleRule.swift:20`, `:49-52`; `WorkoutTracker/Models/Enums.swift:122-133` |
| `interval` | RRULE `INTERVAL`; clamped to at least 1 in `init` | `ScheduleRule.swift:21-22`, `:122` |
| `byWeekdaysRaw` → `weekdays` | RRULE `BYDAY` as CSV of `Calendar` weekday ints (1 = Sunday … 7 = Saturday); empty for daily rules | `:23-25`, `:97-106` |
| `startDate` | RRULE `DTSTART` | `:26-27` |
| `untilDate` | RRULE `UNTIL`; `nil` = open-ended | `:28-29` |
| `count` | RRULE `COUNT`; `nil` = unbounded | `:30-31` |
| `byMonthDay` | RRULE `BYMONTHDAY` for monthly rules; `nil` = the start date's day | `:32-34` |
| `rruleString` | Canonical RRULE text, derived from the fields and stored "for future-proofing" | `:36-38`, `:163-181` |
| `exceptionDatesRaw` | RRULE `EXDATE` as CSV of `yyyy-MM-dd` day keys: days the rule must not fire | `:40-42`, `:71-94` |
| `sourceRaw` → `source` | `DataSource` (user or demo); a schedule belongs to its routine's side | `:44`, `:53-56` |
| `deletedAt` | Soft delete | `:47`, `:57` |

`buildRRULE` (`ScheduleRule.swift:163-181`) emits `FREQ`, `INTERVAL`, `BYDAY` (weekly only), `BYMONTHDAY` (monthly only) and then either `COUNT` or `UNTIL` (as `yyyyMMdd` in UTC). If both `count` and `untilDate` are set, only `COUNT` is written (`:172-178`). `refreshRRULE()` recomputes the string after a field edit (`:137-141`).

### Recurring vs. one-off

`isRecurring` (`ScheduleRule.swift:62-69`) is true when `count > 1`, or when `untilDate`'s day is after `startDate`'s day, or when the rule is open-ended. A one-off occurrence is therefore a rule bounded to its own start day. The Calendar creates one-offs exactly that way: a weekly rule whose `untilDate == startDate` (`WorkoutTracker/Views/CalendarView.swift:113-120`); the sheet importer uses `count: 1` (seen in `WorkoutTrackerTests/SheetScheduleTests.swift:81`).

### Human-readable summary

`summaryText` (`ScheduleRule.swift:144-161`) produces strings like "Every 2 weeks on Mon, Wed", "Monthly on day 15", with " · 10 times" or " · until <date>" appended. It is what the Schedule sheet and the routine editor show as their live preview.

## Expansion: `ScheduleService`

`WorkoutTracker/Services/ScheduleService.swift` is a value type with no persistence and no side effects; its header states the key invariant that a future scheduled date is never turned into a stored session (`ScheduleService.swift:5-7`). It uses `Calendar.current` with `firstWeekday` forced to 1 (Sunday) (`:13-17`).

`occurs(_:on:)` (`ScheduleService.swift:20-34`) answers "does this rule fire on this day?":

1. Soft-deleted rules never fire (`:21`).
2. A day listed in `exceptionDatesRaw` never fires (`:22`).
3. Days before the start day, or after the `untilDate` day, never fire (`:23-26`).
4. The day must match the base pattern (`baseMatches`, `:38-60`):
   - **daily**: whole days since start divisible by `interval` (`:41-43`);
   - **weekly**: the weekday must be in `weekdays` (or equal the start date's weekday when the set is empty), and the number of calendar weeks between the start's week and the day's week must be divisible by `interval` (`:45-52`);
   - **monthly**: the day-of-month must equal `byMonthDay` (or the start date's day) and whole months since start divisible by `interval` (`:54-58`). There is no handling for months shorter than the target day; a rule on day 31 simply does not fire in a 30-day month.
5. If `count` is set, the day's 1-based occurrence index (counted from the start, base matches only, ignoring exceptions) must be ≤ `count` (`:29-32`, `:64-78`). The scan is capped at 4,000 days (`:68`), described in the comment as "~10+ years".

`scheduledRoutineIds(on:rules:)` (`ScheduleService.swift:81-83`) filters a rule list with `occurs` and returns the routine ids. Both the Workout tab and the Calendar call it with every non-deleted rule.

### Supported recurrence shapes

Daily every N days; weekly on any set of weekdays every N weeks; monthly on one day-of-month every N months; each optionally ended by a date or by a number of occurrences; plus per-day exceptions. Not supported in the model or expansion: yearly rules, multiple `BYMONTHDAY` values, `BYSETPOS`, times of day (rules are day-granular; `startOfDay` is applied throughout), and time zones other than `Calendar.current` (the `UNTIL` text uses UTC but expansion compares local days).

## Creating and editing schedules

### Schedule Workout sheet

`WorkoutTracker/Views/ScheduleWorkoutSheet.swift` is presented from the Workout tab's Add Workout sheet ("Schedule for later", `WorkoutTracker/Views/TodayWorkoutView.swift:213-215`, `:472`) and from the Calendar for the selected day (`CalendarView.swift:69`). It has four form sections (`ScheduleWorkoutSheet.swift:49-58`):

- **Routine** (`:89-124`): a menu of all non-deleted routines plus "Create new routine…" (`:91-96`); the chosen routine's strength exercises are previewed with their set counts (`:107-116`) and an "Edit routine" link pushes `RoutineEditorView` (`:117-121`). Routines created inside the sheet and not scheduled are deleted when the sheet closes (`:37-40`, `:84`, `:203-210`).
- **Starts**: a date picker (`:51-53`), initialised to the day the sheet was opened for (`:73-79`).
- **Repeat** (`:128-154`): Frequency picker (daily/weekly/monthly), "Every N <unit>" stepper 1…52 (`:133`), a weekday row of seven circular toggles for weekly (`:135-137`, `:164-181`), a caption "On day N of the month" for monthly (`:138-141`), and an Ends picker: Never / On date (date picker, default one month after the start, `:76`) / After N times (stepper 1…365, default 10, `:34`, `:151`).
- **Summary**: `summaryText` from a throwaway rule (`:55-57`, `:183-185`).

Tapping Schedule (`:63-64`, enabled only with a routine chosen) checks whether the routine's `updatedAt` changed since it was selected; if so a confirmation offers "Save as a new routine" (clones it as "<name> (edited)") or "Update the existing routine" (`:212-237`). The rule is built from the form (`:239-251`): weekly with no weekday chosen falls back to the start date's weekday, monthly uses the start date's day-of-month, and the rule's `source` is the routine's (`:231`), so a schedule for a demo routine is demo data (see [[Demo Data and Data Safety]]).

### Recurrence editor in the routine editor (Calendar only)

`WorkoutTracker/Views/RecurrenceEditor.swift` holds the same controls as reusable rows (`RecurrenceEditor.swift:81-126`) driven by a `RecurrenceState` value (`:17-78`) that converts to and from a `ScheduleRule` (`:30-38`, `:58-75`). It is embedded only when `RoutineEditorView` is opened with a `scheduleRoutineId`, which the Calendar sets (`WorkoutTracker/Views/RoutineEditorView.swift:30-32`, `:81`, `:245-263`). There the editor shows a "Repeat on a schedule" toggle; it loads the routine's first *recurring* rule (`:265-287`), and applies edits live: updating that rule or inserting a new one, and turning the toggle off ends every rule for the routine (`:296-311`, per its comment). Loading prefers `untilDate` over `count` when a rule somehow has both (`RecurrenceEditor.swift:35-36`).

### One-off occurrences and imports

The Calendar adds a single occurrence as a weekly rule bounded to one day (`CalendarView.swift:113-120`). Schedules can also arrive from the Google Sheet import, which writes `ScheduleRule`s with the routine's source (`WorkoutTrackerTests/SplitAuditFixesTests.swift:190-203`); see [[Import and Export]] and [[Calendar and History]].

## Today's workout: `TodayWorkoutView`

`WorkoutTracker/Views/TodayWorkoutView.swift` is the Workout tab, titled "<Mon D> Workout" (`TodayWorkoutView.swift:163-165`). Its header comment states the one-workout-a-day assumption and the four states it shows (`:5-13`). It queries non-deleted routines, non-deleted schedule rules and *all* sessions (`:35-37`).

### How today's cards are chosen

`dayItems` (`TodayWorkoutView.swift:86-112`) builds the card list:

1. **Today's sessions**: non-deleted sessions with a `startedAt` whose `scheduledDate ?? startedAt ?? createdAt` is today (`:81-83`, `:87-88`).
2. **Planned routines**: routines returned by `ScheduleService.scheduledRoutineIds(on: .now, …)` that have no session today (`:91-92`).
3. Ordering: unfinished workouts from earlier days first (sorted by their start), then planned routines at the start of today, then today's sessions by creation time (`:95-111`). A session that is locked becomes a `.completed` card, otherwise `.inProgress` (`:107-109`).

`unfinishedEarlier` (`:135-142`) are unlocked sessions not from today, started more than 12 hours ago, that have something logged (`hasAnythingDone`). They get a Resume card so they are not lost, but never replace today's workout.

### The live workout

`activeSession` (`TodayWorkoutView.swift:118-130`) is the one unlocked session shown inline as a running workout: the session picked with Resume if any, otherwise the most recently started unlocked session that is either today's or was started within the last 12 hours (so a workout running past midnight stays on screen). When it exists, the tab's content is a `WorkoutRunnerView` embedded with the routine-name header, `stopsGuidedRunOnDisappear: false` (switching tabs must not kill a guided run), and a `.id(session.id)` (`:256-274`). What the runner does is on [[Running a Workout]].

If the live session disappears without finishing here (deleted from the Calendar, for example), the tab stops both timers via `timerCommands.stopAll()` (`:177-181`).

### Auto-start of the scheduled workout

`routineToAutoStart` (`TodayWorkoutView.swift:148-152`) is the first planned routine for today, provided *no* session for that routine exists today — including soft-deleted and discarded ones — so a workout the user deleted or discarded is not restarted. `.task(id: routineToAutoStart?.id)` on the content (`:173`) calls `startScheduledWorkoutIfNeeded()` (`:489-492`), which starts it only when there is no active session. This is the behaviour the README describes as the app opening "directly into that workout" (`README.md:71`). Because `purgeDiscardedWorkouts` keeps today's discarded workouts until tomorrow (`WorkoutTracker/Persistence/WorkoutRepository.swift:302-322`), a discarded scheduled workout does not auto-start again the same day; `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift:19-39` (`testFinishingWithNothingDoneDiscardsTheWorkout`) pins that.

A catalog reconciliation sweep over all routines and sessions runs once per app session on first appearance (`:43-46`, `:182-189`).

### What the screen offers

- **Planned card** (`TodayWorkoutView.swift:321-333`): routine name, exercise count across all sections (`:355-358`), a `•••` menu with Delete workout, and a green "Start Workout" button.
- **In-progress card** (`:360-378`): "In progress — done/total exercises" (or "Unfinished from <day> — …" for earlier days; progress counts exercises, not sets), with "Resume Workout". Resume only sets `resumedSessionId` (`:497-500`); a locked session is never reopened.
- **Finished card** (`:380-411`): "Workout complete" (status `.completed`) or "Workout stopped" (anything else locked), the status name and duration in minutes, and a "View Summary" button that opens `WorkoutHistoryDetailView(isSummary: true)` (`:193-197`). When a workout finishes as completed from the inline runner, the summary sheet opens by itself after a 500 ms delay (`:267-272`).
- **Empty state** (`:429-447`): "No workout scheduled today" with a prominent "Add Workout" button; when cards exist the same button is bordered at the bottom of the list (`:459-465`).
- **Add Workout sheet** (`AddWorkoutSheet`, `:565-626`): every routine with its exercise count under "Start now" (tapping starts immediately), then "Schedule for later" and "Create a routine". The chosen action runs from the sheet's `onDismiss` (`:49-52`, `:206-212`, `:467-475`) because presenting a second sheet in the same turn would be dropped.
- **Create a routine** (`:555-560`): makes an unnamed routine with one strength section and opens `RoutineEditorView(isCreating: true)`; saving starts the workout once the editor sheet has closed (`:198-205`).
- The live workout's header `•••` menu offers "Edit workout" (`SessionEditorView`) and "Delete workout" (`:296-317`).

### Start, resume, finish, stop, discard

- **Start** (`TodayWorkoutView.swift:480-484`) clears any Resume pick and calls `WorkoutRepository.startWorkout(from:scheduledDate: .now)`. `startWorkout` (`WorkoutRepository.swift:32-75`) inserts a session with `status: .started`, `startedAt: now`, copies the routine version's rests (`:52`), snapshots each section's exercises into group instances (`:54-67`) and logs `session.started`. Sessions are self-contained snapshots from then on; see [[Routine Versioning and Immutability]].
- **Finish / Stop / Discard** happen inside `WorkoutRunnerView` (the one button's label depends on whether everything is complete and whether anything was logged, `WorkoutTracker/Views/WorkoutRunnerView.swift:95-123`). All three call `WorkoutRepository.finishWorkout` (`WorkoutRepository.swift:277-300`): with nothing done the session becomes `.abandoned`, soft-deleted and locked at once ("discarded"); otherwise it is stamped `endedAt`/`completedAt` and locked with its recomputed status (`.completed` or `.partial`). The locking rules are on [[Running a Workout]] and [[Routine Versioning and Immutability]].
- **Save failure**: if the save after finishing throws, the tab shows a "Workout not saved" alert with Try Again / Later (`TodayWorkoutView.swift:32-33`, `:216-231`).
- **Delete** (`:502-551`): always confirmed. If the routine has a *recurring* rule firing today and the target is today's (or a planned) workout, the dialog asks "Delete for this day only" or "Delete this and future occurrences" (`:511-517`, `:232-251`). Deleting a session soft-deletes it (`WorkoutRepository.softDeleteSession`, `:361-368`) and stops the timers if it was live (`:529-533`). For the schedule, only rules that put the routine on today are touched: "this day" adds an exception date; "future" sets `untilDate` to yesterday and refreshes the RRULE (`:535-549`). An unfinished workout from an earlier day only deletes that workout (`:513-515`).

## Notifications

`WorkoutTracker/Services/NotificationService.swift` is a thin `UNUserNotificationCenter` wrapper; local only, no push (`NotificationService.swift:5-8`).

- **Authorization** is requested once at launch, only while the status is `.notDetermined`, for `.alert` and `.sound` (`NotificationService.swift:21-27`; called from `WorkoutTrackerApp.swift:60`).
- **Rest complete**: `scheduleRestComplete(id:after:)` (`:30-43`) schedules a one-shot time-interval notification titled "Rest complete" / "Time for your next set.", replacing any pending request with the same id. `RestTimerService` uses the fixed id `"rest-timer"` (`WorkoutTracker/Services/RestTimerService.swift:37`): scheduled on `start` (`:57`) and `resume` (`:76`), cancelled on `pause` (`:66`), `reset` (`:87`) and `stop` (`:108`).
- **Guided run finished**: `schedule(id:after:title:body:)` (`:47-59`) is used by `GuidedTimerService` with id `"guided-timer"` (`WorkoutTracker/Services/GuidedTimerService.swift:270`). It is scheduled for the end of the *whole remaining run* — the current phase's remaining time plus every later phase (`:530-537`) — with the body "Open the app to continue your workout." and a title passed at start: "Cardio complete", "Stretches complete" or, with stretch auto-progress off, "Stretch timer done" (`WorkoutTracker/Views/SessionExerciseSheet.swift:455-456`). It is rescheduled after resume, skip, replan and rest changes, and cancelled on pause and stop (`GuidedTimerService.swift:322`, `:331`, `:344`, `:365`, `:448`, `:461`).
- **Sound**: both notification kinds use the default sound only while Settings ▸ Timer sounds is on (`NotificationService.swift:38`, `:55`; `WorkoutTracker/Models/WorkoutSettings.swift:13-18`).

No notification is scheduled for a scheduled workout's day or time; the schedule is only consulted when the Workout tab or Calendar is drawn.

## Tests that pin this behaviour

- `WorkoutTrackerTests/SheetScheduleTests.swift:52` `testTheCycleRepeatsEveryTwoWeeksFromToday` — weekly rules with `interval == 2` expanded through `ScheduleService.scheduledRoutineIds` across several weeks; `:76` `testItReplacesCurrentAndFutureSchedulesButNotThePast` — `occurs` honours an `untilDate` set to yesterday; `:93` `testAStartDateInAnyDayOfTheWeekMeansThatWeek`.
- `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift:159` `testScheduleForDemoRoutineIsDemoAndGoesWithIt` — `RecurrenceState.buildRule` carries the routine's source and demo cleanup removes the rule; `WorkoutTrackerTests/SplitAuditFixesTests.swift:190` `testSheetScheduleForADemoRoutineIsDemo`.
- `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift:19` `testFinishingWithNothingDoneDiscardsTheWorkout`, `:117` `testEmptyWorkoutLeftOpenOnEarlierDayIsPurged`, `:126` `testOpenWorkoutWithASetDoneIsNeverPurged`, `:137` `testTodaysEmptyWorkoutInProgressIsKept` — the discard/purge rules the auto-start relies on.
- Not found: a direct unit test of daily or monthly expansion, of `COUNT`, or of exception dates in `ScheduleService`; and no test of `TodayWorkoutView`'s card selection (it is a view). See [[Testing and Verification]].

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **README and model comment say recurrence editing is simple; the UI is a full RRULE editor.** `README.md:212` lists "richer recurrence editing" as deliberately deferred, and `WorkoutTracker/Models/ScheduleRule.swift:5-6` says "The MVP UI only exposes simple options (a weekday, 'every N days/weeks')". The code exposes daily/weekly/monthly, interval 1–52, any weekday set, an until date and an occurrence count in both `ScheduleWorkoutSheet.swift:128-154` and `RecurrenceEditor.swift:85-107`.
2. **`NotificationService` and the app header describe rest-timer alerts only.** `NotificationService.swift:5` ("for rest-timer alerts") and `WorkoutTrackerApp.swift:6` ("requests notification permission for rest-timer alerts"); the service also delivers the guided cardio/stretch run notification (`NotificationService.swift:45-59`, `GuidedTimerService.swift:530-537`).
3. **Schedule sheet preview shows only strength exercises.** `ScheduleWorkoutSheet.swift:108` previews `orderedSections.first { $0.type == .strength }`, so a cardio- or stretching-only routine previews as empty, while the Today planned card counts exercises across every section (`TodayWorkoutView.swift:355-358`).
4. **`SessionStatus` has `.scheduled` and `.missed` cases that nothing assigns.** `WorkoutTracker/Models/Enums.swift:76-77`, `:84-85` document them as "Planned by a schedule rule" and "A scheduled date passed"; the only writer is the unknown-raw-value fallback in `WorkoutSession.swift:103`, consistent with `ScheduleService.swift:5-7` saying future dates never become sessions. The Calendar still has colour/sort cases for them (`CalendarView.swift:393-407`).
5. **`COUNT` and `UNTIL` together are resolved differently in three places.** `ScheduleRule.buildRRULE` writes only `COUNT` (`ScheduleRule.swift:172-178`), `ScheduleService.occurs` applies both (`ScheduleService.swift:26`, `:30-32`), and `RecurrenceState.init(rule:)` loads such a rule as "On date" and drops the count on the next apply (`RecurrenceEditor.swift:35-36`, `:70-71`). The in-app editors never set both, so this only matters for imported or hand-made data.
