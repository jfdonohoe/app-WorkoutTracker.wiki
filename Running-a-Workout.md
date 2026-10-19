A running workout is a `WorkoutSession` shown by `WorkoutRunnerView` (inline on the Workout tab) with one `SessionExerciseSheet` per exercise for logging. Three timers run alongside it: the rest timer between sets and exercises (`RestTimerService`), the guided timer that walks a cardio or stretching group on its own (`GuidedTimerService`), and the one-shot hold countdown inside a Hold set. Rests are set per exercise *type* on the workout (copied from the routine at start and written back to it when changed); finishing locks the session as history. Everything below was read from `main @ 61d4b44` (2026-10-19); paths are relative to the repository root.

## The workout screen: `WorkoutRunnerView`

`WorkoutTracker/Views/WorkoutRunnerView.swift` is a `List` with no navigation stack of its own so it can be embedded (`WorkoutRunnerView.swift:10`, `:16-30`). From top to bottom:

1. An optional `listHeader` (the Workout tab passes the routine name with its `•••` menu) (`:56-62`).
2. While a guided run is active, a compact `GuidedTimerPanel` so the run can be paused with the sheet closed (`:64-72`).
3. While a rest is active or just finished, a `RestTimerBar` (`:74-80`).
4. A progress row: the status name ("In Progress", `WorkoutTracker/Models/Enums.swift:92`) and "done/total exercises" with a progress bar; progress counts exercises, not sets (`:82`, `:177-188`).
5. One section per group instance in routine order ("Strength", "Cardio", or "Strength 1"/"Strength 2" when a type repeats, `WorkoutTracker/Models/WorkoutSession.swift:156-160`). Each row shows a check, half-circle or empty circle for done / partly done / not started, the name and a one-line summary (`:86-93`, `:190-218`). Tapping opens the exercise sheet (`:89`).
6. The one finish button: "Finish Workout" (green) when every exercise is fully complete, else "Stop Workout" (black) (`:95-104`). Its confirmation dialog has three variants (`:109-121`): "Finish & lock" with "Completed workouts become permanent history and can only be changed with corrections."; "Stop & lock" with "This workout isn't finished. Stopping locks it as-is; you can't add to it later."; or, with nothing logged, "Discard Workout" with "Nothing has been logged yet, so this workout won't be saved."
7. Unless locked, the three `RestSettingsSections` with the footer "Rests apply within each type; moving from one type to the next has no rest. Changes here also update the routine for future workouts." (`:125-132`).

The body reads `session.updatedAt` so SwiftData relationship edits made in sheets re-render the list (`:49-54`). On appear it reconciles the session against the catalog and hooks the guided timer's two callbacks (`:157-162`); on disappear it stops the guided run and unhooks them only when `stopsGuidedRunOnDisappear` is true, which the Workout tab sets to false (`:24-26`, `:163-172`).

### Finishing prompt

When an exercise sheet closes after the last incomplete exercise was completed, the runner stops the rest timer and raises a `WorkoutCompletePrompt` in the lower third of the screen (`:134-139`, `:147-156`, `:225-230`): "Workout complete · All N exercises done · M min", with "Save & Exit Workout" and "Keep Going" and the caption "Saving locks this workout as permanent history." (`WorkoutTracker/Views/WorkoutComponents.swift:263-328`). Its comment states that saving is deliberately not automatic (`WorkoutComponents.swift:266-268`). The prompt is deferred until the sheet's dismissal has landed (`finishPromptPending`, `WorkoutRunnerView.swift:36-40`).

## The exercise sheet: `SessionExerciseSheet`

`WorkoutTracker/Views/SessionExerciseSheet.swift` is the per-exercise modal. Its `.id(ex.id)` makes auto-advance to the next exercise start with fresh state (`WorkoutRunnerView.swift:140-146`).

### Header convention

The navigation title and principal toolbar item are the exercise's **type** ("Strength", "Cardio", "Stretching") in secondary grey (`SessionExerciseSheet.swift:127-136`); the **exercise name** is a black Title 2 heading above the first card (`nameHeader`, `:205-216`), or above the Machine section when the exercise has several machines (`:90`, `:280`, `:418`). Left toolbar: "Edit"/"Done" (hidden when locked) (`:137-141`); right: "Close", hidden while editing (`:143-145`). Swipe-to-dismiss is disabled while a timer counts down in the card (`:149`, `:193-195`); Close by hand pauses a running rest or guided timer rather than leaving it out of sight (`:197-203`). Opening the sheet records the exercise's `startedAt` once (`:180-187`, `WorkoutTracker/Persistence/WorkoutRepository.swift:160-163`).

Below the first card come Machine settings (strength/cardio only), the photo section and, always last, Notes (`:97-101`). The bottom safe-area inset holds `WorkoutPeekSheet` — "Up next" and the next unfinished exercise's name, or "Last exercise · Nothing after this one" — unless a note is being typed, when a Done bar replaces it (`:116-126`, `WorkoutTracker/Views/WorkoutPeekSheet.swift:38-59`).

### Strength (set-based) card

Shown for any exercise with sets (`:84-91`). Each set row is one of four states (`setRow`, `:878-891`):

- **Collapsed completed** (`:893-910`): check, "Set 2" (or "Set 1 · Left"), "100 lb × 10"; tap to reopen (disabled when locked).
- **Reopened completed** (`:937-962`): weight and reps steppers whose edits save immediately through `WorkoutRepository.editActual` (`:1059-1081`), plus Done and a destructive "Mark not done" (`uncompleteSet`).
- **Active** — the first incomplete set (`:70-72`, `:922-935`): "Set 2 of 3", "Planned: 90 lb × 8", a `HoldCountdown` for Hold kinds, the weight row, a Reps (or Holds) stepper 0…100 and the complete-button slot.
- **Upcoming** (`:912-920`): "Planned …" in tertiary text, no button.

Weight is stepped in 5s from 0 to 2,000 in the current unit (`:1015`, `:1042-1054`). An exercise with no machine and nothing planned on the bar is treated as bodyweight: the weight row becomes an "Add weight" button and summaries read "8 reps" (`:1005-1023`, `:1036-1038`). Set titles divide by the number of sides, so a per-side exercise's sets read "Set 1 · Left", "Set 1 · Right" (`:1027-1034`).

**Vary-by-set.** The sheet does not have a vary-by-set control; the variation is already in the snapshot. A strength exercise of kind Machine, Free weight or Bodyweight may carry different planned weight/reps per set (`Exercise.varyBySet`, `WorkoutTracker/Models/Catalog.swift:260-263`; `ExerciseKind.supportsVaryBySet`, `WorkoutTracker/Models/ExerciseKinds.swift:68-70`), and the planned values the sheet shows are each set's own. Summaries show ranges such as "90–110 lb × 6–10" (`WorkoutPeekSheet.swift:65-72`, `Catalog.swift:361-364`). When the last set is completed, the performed values go back to the catalog exercise as its new default sets for that machine (`syncStrengthEditsToCatalog`, `:1106-1109`, `:1166-1179`; `RoutineRepository.updateExerciseDefaults`, `WorkoutTracker/Persistence/RoutineRepository.swift:257-272`); a workout done with differing sets turns vary-by-set on (`WorkoutTrackerTests/VaryBySetTests.swift:128` `testWorkoutWithDifferentSetsTurnsVaryOn`, `:111` `testWorkoutWriteBackKeepsVariation`).

**Completing a set** (`complete`, `:1092-1111`): records the drafted weight and reps via `WorkoutRepository.completeSet` (`WorkoutRepository.swift:198-218`), then either starts the between-sets rest for this exercise type and scrolls to the next set (`:1098-1104`), or, on the last set, syncs the catalog and calls `completeAndProceed`. The button's label on the finishing set is group-aware: "Complete & Next" when more exercises of this group remain, else "Complete <Type>" (`:978-984`, `:1138-1140`). While a rest is active the button slot shows the `RestRingTimer` instead (`:967-973`, `:991-1001`), which is what the README means by the button becoming the countdown (`README.md:166-180`).

**Advancing** (`completeAndProceed`, `:1144-1161`): the next incomplete exercise in the *same group instance* is preferred after the current one, else the first remaining (`nextInGroup`, `:1126-1132`). If one exists, a between-exercises rest starts for strength and cardio (never for stretching, whose get-ready is played by the guided run) and the runner swaps the sheet to that exercise (`onAdvance`); if none, the sheet closes and `onExerciseCompleted` fires, which may raise the finish prompt. Moving into a different group never rests.

### Cardio card

`cardioSection` (`:220-307`) picks a structured or legacy layout by whether the snapshot has an `ExerciseKind`:

- **Intervals**: "Rounds: N (W s on / R s off)" stepper, disabled while the run is on this exercise (`:236-244`).
- **Distance**: planned distance as text and a "Done: X <unit>" stepper 0…500 in the unit's step, saved as `actualDistance` (`:245-258`). Distance is logged by hand, never timed (`:521-530`).
- **Steady / other**: "Duration: N min" stepper 5…300 step 5 (`:259-265`); legacy cardio uses 0…600, floor 5 while being timed (`:292-294`).
- An Intensity picker (`:267-273`, `:295-299`), then the guided control and the complete control.

Edits write through to the catalog `Exercise` and reconcile every routine and in-progress session using it (`structureInt`, `:557-565`; `saveStructureToCatalog`, `:577-587`; `syncCardioStretchToCatalog`, `:610-629`), and re-plan a running guided timer (`:586`).

### Stretching card

`stretchSection` (`:309-397`), "timer first" per its comment (`:318-322`): the photo (if any), the guided control, then Hold (static only, 5…600 s step 5), Reps, Per side, Sets and, for dynamic stretches, "Timer per side" 5…600 s (`:324-363`). Legacy stretches show Hold 0…600 (0 = count-based, timer estimated from reps at 3 s per rep with a 10 s floor, `WorkoutTracker/Models/Catalog.swift:452-464`), Sides 1…2, Rounds/Reps and the per-side timer, with the fields disabled while the run is on this exercise (`:366-397`).

### Guided control and completion for cardio/stretching

`guidedControl` (`:402-436`): if a strength rest is still counting down it shows above Start; if the guided run includes this exercise it shows `GuidedTimerPanel` (compact when the run is on a different exercise); otherwise "Start Cardio"/"Start Stretches" plus a square Skip ("Skip this exercise": leave it not done and move to the next in the group, `:591-598`).

`startGuided` (`:440-458`) runs this exercise first, then the group's other unfinished exercises after it in list order, then those before it. With Settings ▸ "Auto progress through stretches" off, a stretch run contains only this stretch and does not complete it (`completesExercises: false`) (`:445-449`, `:457`; `WorkoutTracker/Models/WorkoutSettings.swift:14-19`). Starting resets any rest timer and stops a run on another exercise (`:452-453`).

`completeControl` (`:482-519`): locked → "Completed"/"Not completed" label; in the run → nothing (the run completes it); timer done with auto-progress off → the Complete button (`timerDoneExerciseId`); a timed-by-guide exercise not yet started → nothing (Start and Skip only); completed → "Completed" with "Mark not done"; otherwise the Complete button (`markComplete`, `:600-605`).

### Machine settings, photo and notes

- Machine settings (`:755-805`) are static rows; in Edit mode they open `MachineSettingEditSheet`, support swipe-to-delete and "Add setting" (`AddMachineSettingSheet`, `:1230-1268`, with "Also save to this machine" defaulting on). Saving a value writes the session snapshot *and* the shared machine definition and reconciles other in-progress sessions on that machine (`apply`, `:1189-1201`); `MachineSettingEditSheet` saves on every change and its delete message says finished workouts keep the value they recorded (`WorkoutComponents.swift:183-261`).
- The photo belongs to the machine in use when there is one, else to the exercise definition; it can be added from Camera or Photos, replaced or removed in Edit mode (`:636-677`, `:729-745`).
- Notes are the exercise definition's notes; the workout's copy follows while unlocked, and a locked workout shows only its own recorded note (`:682-725`).

### Multi-machine exercises

When the exercise definition lists more than one live machine, the sheet opens with a Machine section whose menu switches the machine for this workout (`switchableMachine`, `:808-812`; `machineSection`, `:839-871`). `WorkoutRepository.switchMachine` (`WorkoutRepository.swift:493`) keeps completed sets and re-plans the remaining ones from the new machine's defaults; the sheet then reloads drafts, names and photos (`:849-852`). The settings header names the machine ("Machine settings – Leg Press B", `:797-801`). Tests: `WorkoutTrackerTests/MultiMachineAndGuidedTests.swift:155` `testSwitchMachineMidWorkoutKeepsCompletedSets`, `:178` `testSwitchToDeletedMachineIsRefused`, `:144` `testWorkoutStartsOnDefaultMachineWhateverTheRoutineSaved`. See [[Exercise Library and Machines]].

## Editing the plan mid-workout: `SetBuilderSheet`

`WorkoutTracker/Views/SetBuilderSheet.swift` is the set-by-set plan editor. In a running workout it is reached from the header's "Edit workout" → `SessionEditorView`, which presents it per exercise (`WorkoutTracker/Views/SessionEditorView.swift:108-139`). It shows the exercise's note and photo (`SetBuilderSheet.swift:84-103`), a Machine picker when `allowsMachineChoice` and several machines (`:107-135`), the sets — each with Weight (step 5, 0…2000) and Reps (1…100) — "Add set (copies last)" up to 15 sets, delete leaving at least one (`:139-165`), and the machine's shared settings with add/rename/soft-delete (`:169-219`, `:265-305`). Save returns the sets, a rest value and the chosen machine (`:40`, `:66-70`). From `SessionEditorView` the sets are written to the catalog exercise and reconciled; the rest value is used only for an ad hoc exercise with no catalog link (`SessionEditorView.swift:119-137`; see Discrepancies).

## Rests per exercise type

### The model

`WorkoutTracker/Models/TypeRests.swift:20-52` holds six seconds values: strength between sets / between exercises, stretching within a stretch (between sides and sets) / between stretches, cardio between sets (set-based cardio such as Calisthenics) / between exercises. `TypeRests.standard` is 60 / 60 / 5 / 5 / 60 / 0 (`:29-32`; the 5s are `StretchTiming.transitionSeconds`, `Catalog.swift:452-454`). The routine version and the session each store the six fields and expose them as `rests` (`TypeRests.swift:54-89`; `WorkoutTracker/Models/Routine.swift:76-87`; `WorkoutSession.swift:83-92`). Cardio-between-sets falls back to the strength between-sets value when its override is `nil` (`TypeRests.swift:59`, `:78`).

### Precedence, as the code has it

1. **Routine version → workout at start.** `startWorkout` copies `version.rests` into the session (`WorkoutRepository.swift:50-52`).
2. **The workout's rests drive every countdown.** The between-sets rest is `session.rests.betweenSets(exercise.sectionType)` (`SessionExerciseSheet.swift:1101`); the between-exercises rest is `session.rests.betweenExercises(type)`, forced to 0 for stretching (`:1150`); the guided plan takes `session.rests` for get-readies and the cardio between-exercises rest (`:450`, `:458`).
3. **Changing rests in the workout updates the routine.** The runner's steppers call `WorkoutRepository.setRests`, which stores the values on the session and, if the routine's active version differs, edits the routine with the note "Rest changed during a workout" — creating a new version when the current one is already referenced by history (`WorkoutRunnerView.swift:127-132`, `WorkoutRepository.swift:343-356`; see [[Routine Versioning and Immutability]]). A running guided timer also takes the new lengths for phases not yet started (`GuidedTimerService.updateRests`, `WorkoutTracker/Services/GuidedTimerService.swift:437-449`).
4. **No per-exercise rest is consulted.** `WorkoutSessionExercise.plannedRestBetweenSets` exists and is copied from the routine row's `restBetweenSets` at start (since commit dcc1f53; before that from `Exercise.defaultRest`, a constant 90 s), but nothing in the runner or the sheet reads it. There is therefore no "routine > exercise > type default" chain: the only live source is the workout's per-type values, seeded from the routine, with the type-level standard applying only to routines saved before the fields existed (`TypeRestsTests.swift:20`).

The steppers' ranges (`WorkoutTracker/Views/RestSettingsSections.swift:18-29`): strength 0…600 s step 15; stretching within 0…30 step 1, between 0…60 step 1; cardio 0…600 step 15; 0 reads "None" (`:39`).

Tests: `WorkoutTrackerTests/TypeRestsTests.swift:20` `testARoutineSavedBeforeStartsWithTheStandardRests`, `:30` `testAWorkoutCopiesTheRoutinesRestsAndANewVersionKeepsThem`, `:40` `testChangingRestsInAWorkoutUpdatesTheRoutine`, `:80` `testStretchGetReadiesUseTheRoutinesSeconds`, `:85` `testZeroMeansNoGetReady`, `:92` `testCardioRestBetweenExercisesIsARestRingPhase`; `WorkoutTrackerTests/RoutineRestTests.swift:16` `testRestChangeDuringWorkoutUpdatesRoutineForFutureWorkouts`, `:36` `testRepeatedChangesDontPileUpVersions`, `:52` `testFinishedWorkoutCannotChangeRest`.

## The rest timer: `RestTimerService`

`WorkoutTracker/Services/RestTimerService.swift` derives the remaining time from an absolute `endDate`, never from accumulated ticks, so a locked phone catches up correctly (`RestTimerService.swift:5-8`). Timer history is not persisted (`:10`).

- `start(seconds:upcoming:title:)` (`:46-58`): ignores `seconds <= 0`, sets the title ("Rest between sets" / "Rest between exercises" from the sheet), the upcoming-set label, starts a 0.25 s Combine ticker (`:111-116`) and schedules the "Rest complete" notification.
- `pause` / `resume` (`:60-77`) cancel/reschedule the notification; `reset` returns to the full length stopped (`:79-88`); `override(seconds:)` restarts a running rest at the new length or changes a paused one's remaining time (`:90-101`); `stop` ends it (`:103-109`).
- `tick` (`:118-137`) publishes only on whole-second changes, plays a low beep on each of the last 5 seconds (`countdownBeepSeconds`, `:38-39`, `:133-135`) and a high beep plus haptic at zero (`:142-144`). `isPaused`/`isActive` (`:146-151`) are what the views test.

Two views show it. In the exercise card, `RestRingTimer` — a mint ring around a 44 pt countdown with Pause/Resume and a square green Skip (which calls `reset`, `SessionExerciseSheet.swift:1182-1184`) (`WorkoutTracker/Views/InCardTimers.swift:20-69`). On the workout list, `RestTimerBar` — "Resting"/"Rest complete", the time, the upcoming-set label, an olive fill growing left to right, and Pause/Resume, Reset, "+30s" (override to `totalSeconds + 30`) and Done (`WorkoutComponents.swift:92-179`).

Tests: `WorkoutTrackerTests/RestTimerStateTests.swift:17` `testPausedRestIsActiveUntilStopped`, `:29` `testSkippingAPausedRestClearsIt`, `:37` `testOverrideKeepsTitleAndPausedLength`.

## Guided timers for cardio and stretching

### The plan: `GuidedPlan`

`GuidedPlan.phases(for:rests:)` (`GuidedTimerService.swift:74-120`) turns a list of session exercises into `GuidedPhase`s (`:35-72`):

- **Steady cardio** (any cardio kind other than Intervals/Distance/Calisthenics): one work phase of `durationMinutes × 60` s; skipped when 0 (`:88-94`).
- **Intervals**: work and recovery per round, no recovery after the last; captions "Work · Round r of n" (`:151-169`).
- **Distance / Calisthenics**: not timed (`:86-87`).
- **Structured stretches**: static — for each set, each hold, each side, a hold phase of `holdSeconds`; dynamic — for each set, each side, a phase of the per-side timer (`:171-207`). Legacy stretches use hold/sides/rounds (`:209-231`).
- **Strength**: ignored (`:98-99`).

Between consecutive phases of the same type it inserts get-readies for stretches (`stretchWithin` inside a stretch, `stretchBetween` into a new one; omitted when 0) and a rest-ring rest between two cardio exercises when `cardioExercises > 0` (`:102-119`). Nothing is inserted across a type boundary. A transition belongs to the exercise it leads into (`:37-39`).

Tests: `WorkoutTrackerTests/MultiMachineAndGuidedTests.swift:206` `testTimedStretchPhases` (30/5/30), `:219` `testCountStretchUsesEstimateThenSavedTimer`, `:227` `testTransitionsBetweenStretchesLeadIntoNext`, `:236` `testCardioRunsBackToBackWithNoTransitions`; `WorkoutTrackerTests/WorkoutPlaybackTests.swift:32` `testIntervalsAlternateWorkAndRecovery`, `:46` `testStaticStretchCyclesSidesWithinEachSet`, `:59` `testDynamicStretchTimesEachSide`.

### The service: `GuidedTimerService`

`start` (`:299-315`) loads the phases, sets `isActive`/`isRunning`, ticks every 0.2 s (`:466-471`) and schedules the end-of-run notification. `tick(now:)` (`:474-486`) catches up across every phase that has already ended — several, if the phone was locked — chaining each phase's end from the previous one's, and plays a cue only for a boundary crossed in the last 1.5 s (`:478-479`). Cues (`:488-494`, `:507-508`): on a between phase a low beep at 2 s and 1 s and a high beep as it ends; on a work phase longer than 1 s the end chime in its last second.

`pause`/`resume` (`:317-332`); `skipPhase` ends the current phase silently, finishing the exercise if it was its last work phase, and stays paused if the run was paused (`:334-345`); `stop` abandons the run without marking anything (`:451-462`). `replan(_:)` (`:354-432`) rebuilds an exercise's not-yet-played steps after a mid-run edit — a longer/shorter steady cardio moves its end keeping the time done; a shorter one than the time done finishes now; dropping sets during a get-ready can finish the stretch at once — pinned by `WorkoutTrackerTests/GuidedReplanTests.swift:39-233` (e.g. `:39` `testDroppingToOneSetAfterSetOneFinishesTheStretch`, `:192` `testLongerCardioMovesTheEndAndKeepsTheTimeDone`, `:206` `testShorterCardioThanTheTimeDoneFinishesIt`).

Session data is never touched by the service (`:27-28`): the runner's `onExerciseFinished` marks the exercise complete at the time it actually ended (`lastExerciseEndedAt`) and moves an open sheet on to the exercise now being timed (`WorkoutRunnerView.swift:250-262`); `onSequenceFinished` closes the sheet and raises the finish prompt if nothing is left (`:266-283`). Tests: `MultiMachineAndGuidedTests.swift:249` `testGuidedTimerAdvancesAndFinishes` (includes the locked-phone catch-up), `:276` `testGuidedTimerPauseHoldsTime`, `:292` `testSkipFinishesExercise`.

### Stretch auto-progress

With Settings ▸ "Auto progress through stretches" on (the default, `WorkoutSettings.swift:21-24`; toggle at `WorkoutTracker/Views/SettingsView.swift:50`), finishing a stretch's last side completes it and the run continues into the next stretch after its get-ready. Off: the run holds only the current stretch, `completesExercises` is false, and when its timer ends the service records `timerDoneExerciseId` instead of calling the callbacks; the sheet then shows the Complete button ("Complete & Next" / "Complete Stretching") for the user to tap, as after a strength rest (`GuidedTimerService.swift:250-257`, `:516-525`; `SessionExerciseSheet.swift:445-457`, `:488-496`). Tests: `WorkoutTrackerTests/StretchAutoProgressTests.swift:23` `testOffStillPlaysEverySideThenLeavesCompletingToTheUser`, `:44` `testOnCompletesAsBefore`, `:56` `testStartingAgainClearsTheDoneTimer`, `:68` `testWorkoutSettingsDefaultToOn`.

### The panel and in-card countdowns

`GuidedTimerPanel` (`WorkoutTracker/Views/GuidedTimerPanel.swift`) shows a work phase as caption ("Work · Round 2 of 8", "Set 2 of 2 · Forward", or "Time left"), the 52 pt time, the detail, a thin progress bar, and Pause/Resume plus Skip (`:29-86`, `:114-120`). A between phase in the full (non-compact) panel is drawn instead by `InCardTimers` (`:27-28`, `:91-112`): an interval recovery or cardio rest as `RestRingTimer`; a stretch get-ready as `GetReadyCountdown` — a 72 pt number and up to five start lights, one more lit each second, the last two red to match the low beeps (`InCardTimers.swift:71-126`). Both end with white Pause/Resume and a square green Skip (`:129-163`).

### Hold countdown

`HoldCountdown` (`SessionExerciseSheet.swift:1273-1305`) sits inside the active set of a Hold-kind exercise: Start runs `holdSeconds` once; at zero it counts one hold toward the set's holds and plays the end chime; completing the set is still the user's tap. It is view-local state, not a service, and schedules no notification.

## Sound cues

`WorkoutTracker/Services/SoundCues.swift` synthesises two sine tones — low 440 Hz for 0.18 s with a light haptic, high 880 Hz for 0.5 s with a heavy haptic (`SoundCues.swift:30-31`, `:39-47`) — and plays the two-tone system sound 1322 with a success haptic as `endChime` (`:49-53`). The audio session is `.ambient` with `mixWithOthers`, so cues play over the user's music and respect the silent switch (`:12-13`, `:68-69`). With Settings ▸ Timer sounds off, tones and the chime are silent but haptics still play (`:57-62`, `:51`). Cues only play in the foreground; a backgrounded timer relies on its notification (`:14-15`; see [[Scheduling and the Today Screen]]).

## Timer kinds at a glance

| Timer | Owner | Starts when | Stops / ends when | Shown as |
|---|---|---|---|---|
| Rest between sets | `RestTimerService` | A set is completed and another set remains (`SessionExerciseSheet.swift:1098-1104`), length `rests.betweenSets(type)` | Reaches 0 (high beep, notification); Skip (`reset`); Done on the bar (`stop`); starting a guided run (`reset`); finishing the workout; deleting the live workout | `RestRingTimer` in the button slot; `RestTimerBar` on the list |
| Rest between exercises | `RestTimerService` | The last set of a strength/cardio exercise is completed and another exercise of the same group remains (`:1150-1153`); never for stretching or into a new group | Same as above; also when the group's last exercise completes (`WorkoutRunnerView.swift:225-230`) | Same |
| Guided work phase (steady cardio, interval work, stretch hold/side) | `GuidedTimerService` | "Start Cardio" / "Start Stretches" (`:440-458`) or the previous phase ending | Phase end (end chime in the last second), Skip, `stop` on finish/Close-of-screen-in-sheet-mode/delete/new run | `GuidedTimerPanel` |
| Interval recovery | `GuidedTimerService` (`isRecovery`) | Previous work round ends | Ends (high beep) or Skip | `RestRingTimer` ("Recovery · Round r of n") |
| Stretch get-ready | `GuidedTimerService` (`isTransition`, `isStretch`) | Previous hold/side ends; length `stretchWithin` or `stretchBetween`; dropped when 0 | Ends (low beeps at 2 and 1 s, high beep) or Skip | `GetReadyCountdown` start lights |
| Cardio rest between exercises | `GuidedTimerService` (`isRest`) | A cardio exercise's work ends and `rests.cardioExercises > 0` | Ends or Skip | `RestRingTimer` ("Rest between exercises") |
| Hold countdown | `HoldCountdown` view state | Start tapped inside a Hold set | Reaches 0 (end chime, counts one hold) or Stop | Row inside the active set |

`TimerCommands.stopAll()` (`TimerCommands.swift:24-27`) stops the rest and guided timers together; the Workout tab calls it when the live session vanishes or is deleted (`WorkoutTracker/Views/TodayWorkoutView.swift:177-181`, `:529-533`).

## Completing a workout, and what locking means

Pressing Finish/Stop/Discard (or "Save & Exit Workout" on the prompt) runs `WorkoutRunnerView.finish()` (`WorkoutRunnerView.swift:232-243`): `WorkoutRepository.finishWorkout`, both timers stopped, a save, and `onFinished`. `finishWorkout` (`WorkoutRepository.swift:277-300`) first recomputes the status from the set and exercise counts (`:248-270`: all units done → `.completed`; some → `.partial`; none → `.started`), then:

- **Nothing done** (`hasAnythingDone` false, `WorkoutSession.swift:116-120`: no completed set, no marked-complete exercise, no logged distance): status `.abandoned`, `endedAt`/`completedAt`/`deletedAt` stamped, locked, audit `session.discarded`. It is hidden immediately and physically deleted at the next launch after today (`purgeDiscardedWorkouts`, `:302-329`).
- **Otherwise**: `endedAt` and `completedAt` stamped, status `.completed` or `.partial`, locked, audit `session.finished`.

`lock` (`:371-376`) sets `lockedAt` and freezes the distance unit the workout was recorded in. From that moment `isLocked` is true (`WorkoutSession.swift:111`) and every repository write path refuses the session: `completeSet`, `editActual`, `setRests`, `switchMachine`, `reopen` and the setting edits all guard on `isLocked` (`WorkoutRepository.swift:205-208`, `:235-238`, `:346`, `:392-394`, `:494`, `:510`, `:524`, `:557`, `:610`). The exercise sheet turns read-only (`isLocked` checks throughout, e.g. `SessionExerciseSheet.swift:67`, `:138`, `:482-486`), and the Workout tab never reopens a locked session (`TodayWorkoutView.swift:497-500`). A stopped (partial) workout is as locked as a completed one. The rules for corrections, versions and immutability are on [[Routine Versioning and Immutability]]; the summary and history views are on [[Calendar and History]].

Tests: `WorkoutTrackerTests/AbandonedAndDemoSeparationTests.swift:19` `testFinishingWithNothingDoneDiscardsTheWorkout`, `:41` `testFinishingWithASetDoneKeepsTheWorkout`; `WorkoutTrackerTests/LockedHistoryTests.swift:27` `testStoppedWorkoutIsNeverReopenedOrResynced`, `:105` `testDistanceUnitIsFrozenAtLock`, `:149` `testSessionSettingEditsRefusedWhenLocked`; `WorkoutTrackerTests/RoutineRestTests.swift:52` `testFinishedWorkoutCannotChangeRest`.

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **`SessionExerciseSheet` header comment describes an older design.** `SessionExerciseSheet.swift:18` says "Title is just the exercise name — no dropdown", but the title is the exercise *type* (`:127-136`), the name is a heading above the first card (`:205-216`), and a machine dropdown exists for multi-machine exercises (`:839-871`). `:13-16` describes the rest as "a countdown with the accent fill revealed left-to-right over a darker track"; the code shows the `RestRingTimer` ring (`:991-1001`). `:6-7` says "Machine settings and cooldown are STATIC text by default"; no cooldown/rest row appears in the sheet — rests live in the runner (`WorkoutRunnerView.swift:126-132`).
2. **Per-exercise rest is stored and edited but never used.** `WorkoutSessionExercise.plannedRestBetweenSets` is snapshotted from `Exercise.defaultRest` = 90 s (`WorkoutRepository.swift:97`, `Catalog.swift:212`) and offered in `SetBuilderSheet` (header `SetBuilderSheet.swift:7`: "Cooldown between sets defaults to the routine's default"; `SessionEditorView.swift:112`, `:118`), yet the countdown reads only `session.rests` (`SessionExerciseSheet.swift:1101`) and `SessionEditorView.swift:126` itself says "Rest is set per routine, not per exercise", discarding the returned value for catalog-linked exercises (`:124-137`). The 90 s default also differs from `TypeRests.standard`'s 60 s.
3. **`WorkoutComponents.swift` header lists things the file does not contain.** `WorkoutComponents.swift:5-7` names "the add-unplanned-exercise sheet" and a machine-setting sheet "with the 'this workout only / future default' choice"; the file holds `TextPromptSheet`, `BigActionLabel`, `RestTimerBar`, `MachineSettingEditSheet` and `WorkoutCompletePrompt`, and `MachineSettingEditSheet`'s own comment says there is no per-workout vs. future choice (`:183-184`).
4. **`RestCountdownViews.swift` is unreferenced and its header is stale.** `RestCountdownViews.swift:10-12` says `RestFill` is "Used by: RestTimerBar"; `RestTimerBar` draws its own fill (`WorkoutComponents.swift:107-125`), and `RestFill`, `RevealMask` and `startRestReveal` have no references outside their own file (grep over `WorkoutTracker/`).
5. **`GuidedTimerService` header predates configurable rests.** `GuidedTimerService.swift:9-11` says cardio runs "back to back — no rest after cardio" and `:14` says every stretch work phase is "separated by a 5 s transition"; the plan inserts the workout's cardio between-exercises rest when it is above 0 (`:113-114`) and uses the workout's `stretchWithin`/`stretchBetween`, dropping transitions set to 0 (`:110-112`). The Settings footer (`SettingsView.swift:54`, "after a 5-second get-ready") likewise states the default as if fixed.
6. **README's "rest timer" wording vs. two rest surfaces.** `README.md:172` says "The button itself becomes a visual countdown"; that is true of the exercise card (`SessionExerciseSheet.swift:967-973`) but the workout list shows a separate `RestTimerBar` with its own controls (`WorkoutRunnerView.swift:74-80`), i.e. a second timer surface the README does not mention. Minor.
