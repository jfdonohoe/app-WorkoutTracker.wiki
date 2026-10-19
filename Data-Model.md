Sets stores everything in one local SwiftData store made of 17 `@Model` classes, listed once in `WorkoutModels.all` (`WorkoutTracker/Persistence/Schema.swift:29-50`). The classes fall into four families: the **catalog** the user edits (gym, machines, exercises), **routines** whose content lives in immutable versions, **workout sessions** that snapshot a version when a workout starts, and **append-only events** (corrections and an audit log). Every family carries the same four conventions: a stable `id: UUID`, a `source` that is set once and never flipped, a `deletedAt` soft-delete marker, and enum values persisted as raw strings that must never be renamed. This page catalogs the fields that matter and the rule each one embodies; the rules themselves are walked through in [[Routine Versioning and Immutability]] and the store setup in [[Persistence and Migrations]].

Everything below was read from `main` @ 61d4b44 (2026-10-19).

## Conventions shared by every entity

| Convention | Where it is defined | What it means |
|---|---|---|
| Stable `id: UUID` on every model | `WorkoutTracker/Models/UUIDIdentifiable.swift:12-32` | All 17 models conform to `UUIDIdentifiable`, so export/import and the Data Safety Check can look any record up by id without per-type predicates. |
| Cross-aggregate references are **by id**, not by relationship | e.g. `Machine.locationId` (`Catalog.swift:65`), `RoutineExercise.exerciseId` (`Routine.swift:170`), `WorkoutSession.routineVersionId` (`WorkoutSession.swift:45`) | A soft-deleted or edited catalog record can never cascade into routines or history. |
| `source: DataSource` set once at creation | `WorkoutTracker/Models/Enums.swift:12-22`; every `init` takes `source` and writes `sourceRaw` | `.user` or `.seedDemo`. The comment at `Enums.swift:14-18` states the rule: once `.seedDemo`, always `.seedDemo`, even after the user edits it. See [[Demo Data and Data Safety]]. |
| Soft delete via `deletedAt: Date?` | `GymLocation`, `Machine`, `MachineSettingDefinition`, `Exercise`, `Routine`, `WorkoutSession`, `ScheduleRule` | `isSoftDeleted` is `deletedAt != nil`. Hidden records still resolve by id for history. |
| Enums stored as raw strings | `Enums.swift:6-7` | "All raw values are STABLE strings — never rename a case's rawValue … Add new cases instead of renaming." Every model exposes a typed computed property over a `…Raw` stored string, with a fallback when the string is unknown (e.g. `DataSource(rawValue:) ?? .user`). |
| Additive fields carry defaults | e.g. `Exercise.kindRaw = ""` (`Catalog.swift:237`), `WorkoutSession.distanceUnitRaw = ""` (`WorkoutSession.swift:71`) | Every field added since the first schema has a default so the store upgrades in place without a migration stage (see [[Persistence and Migrations]]). |

## Relationship diagram

Solid arrows are SwiftData `@Relationship(deleteRule: .cascade)` parent → child links. Dashed arrows are by-id references with no cascade.

```text
CATALOG                                   ROUTINES
GymLocation ◁╌╌ locationId ╌╌ Machine     Routine ──cascade──▶ RoutineVersion ──cascade──▶ RoutineSection
                                │                                   ▲                              │
                                ├─cascade─▶ MachineSettingDefinition│                           cascade
                                │                                   │                              ▼
Exercise ╌╌ machineId/machineIdsRaw ╌╌▶ Machine                     │              RoutineExercise ──cascade──▶ RoutinePlannedSet
   │                                                                │                    ╎
   └─cascade─▶ ExerciseDefaultSet ╌╌ machineId ╌╌▶ Machine          │          exerciseId ╎ machineId
                                                                    │                    ▼
SCHEDULING                                                          │              Exercise / Machine
ScheduleRule ╌╌ routineId ╌╌▶ Routine                               │
                                                                    │ routineVersionId (by id, never a relationship)
HISTORY (self-contained snapshot)                                   ╎
WorkoutSession ──cascade──▶ WorkoutSessionExercise ──cascade──▶ WorkoutSessionSet
   │                              │
   │                              └─cascade──▶ SessionMachineSetting ╌╌ definitionId ╌╌▶ MachineSettingDefinition
   └─cascade──▶ WorkoutCorrectionEvent

AUDIT
AuditEvent (no relationships; entityName + entityId strings/ids only)
```

Cascade declarations: `Machine.settingDefinitions` (`Catalog.swift:83`), `Exercise.defaultSets` (`Catalog.swift:271`), `Routine.versions` (`Routine.swift:29`), `RoutineVersion.sections` (`Routine.swift:92`), `RoutineSection.exercises` (`Routine.swift:136`), `RoutineExercise.plannedSets` (`Routine.swift:189`), `WorkoutSession.exercises` and `.corrections` (`WorkoutSession.swift:94-100`), `WorkoutSessionExercise.sets` and `.machineSettings` (`WorkoutSession.swift:263-267`).

## Catalog entities (`WorkoutTracker/Models/Catalog.swift`)

The file header (`Catalog.swift:5-18`) states three rules: catalog records are never hard-deleted from the UI; `source` is set once and never flipped; machine settings are shared across routines but snapshotted into sessions.

### GymLocation (`Catalog.swift:28-55`)

| Field | Notes |
|---|---|
| `id`, `name` | v1 assumes a single gym; the model allows several (`Catalog.swift:26-27`). |
| `sourceRaw`, `createdAt`, `updatedAt`, `deletedAt` | Standard conventions. |

Nothing in `Views/` was found that lets the user create a second location; the README lists "multiple gym locations in the UI" as deferred (`README.md:214`).

### Machine (`Catalog.swift:59-120`)

| Field | Notes |
|---|---|
| `locationId: UUID?` | By id "to avoid cross-aggregate cascade deletes" (`Catalog.swift:63-64`). |
| `photoData: Data?` | `@Attribute(.externalStorage)`; shown instead of the exercise photo when this machine is in use (`Catalog.swift:70-73`). |
| `weight: Double?` | The weight used on *this* machine. "A machine belongs to one exercise" (`Catalog.swift:74-77`); two exercises can have same-named machines that are separate records. |
| `settingDefinitions` | Cascade; up to `Machine.maxSettings = 10` slots (`Catalog.swift:86-90`). |
| `activeSettings` | Non-deleted definitions sorted by `order` (`Catalog.swift:100-104`). |

### MachineSettingDefinition (`Catalog.swift:127-180`)

| Field | Notes |
|---|---|
| `label: String` | Required (`Catalog.swift:131`). |
| `order: Int` | Slot index `0 ..< Machine.maxSettings`. |
| `numericValue: Int?` / `otherText: String?` | Either a numeric pick in `valueRange = 0...15` (`Catalog.swift:154`) or free text for "Other". |
| `deletedAt` | Settings are soft-deleted (`WorkoutRepository.swift:562`, `ExerciseEditorView.swift:943`, `:988`). |

Rule: the definition holds the machine's *current shared default*; "when a workout starts, the value is snapshot into the session, so changing the shared default later never rewrites past workouts" (`Catalog.swift:124-126`). Tested by `WorkoutTrackerTests/ImmutabilityAndVersioningTests.swift` `test10_machineSettingsSharedButSnapshotted` and `WorkoutTrackerTests/MachineSettingsTests.swift` `test24_deleteIsSoftAndSparesLockedHistory`.

### Exercise (`Catalog.swift:188-428`)

The library exercise carries its *default prescription* so it can be dropped into a routine fully configured (`Catalog.swift:184-187`). Since Oct 2026 every exercise has a `kind` (see below) that decides which fields it uses (`Catalog.swift:229-234`).

| Field group | Fields | Notes |
|---|---|---|
| Identity | `id`, `name`, `notes`, `sourceRaw`, `createdAt`, `updatedAt`, `deletedAt` | |
| Machines | `machineId: UUID?` (primary), `machineIdsRaw: String` (CSV of UUIDs) | `machineIds` computed property parses/writes the CSV and keeps `machineId` as the first entry (`Catalog.swift:308-320`). CSV string chosen so the change was additive (`Catalog.swift:196-198`). |
| Category | `defaultSectionTypeRaw` (default `strength`), `kindRaw` (default `""` = not yet migrated) | `kind` returns `nil` for an unmigrated exercise (`Catalog.swift:288-292`). |
| Photo | `photoData` (external storage), `photoSetInApp: Bool` | An in-app photo is never replaced by a sheet import (`Catalog.swift:207-210`). |
| Strength | `reps = 10`, `sets = 3`, `defaultRest = 90`, `varyBySet`, `weight` (free weight), `implementRaw`, `addedWeight` (bodyweight), `perSideRaw`, `perSideCustom` | `defaultSets` rows are the per-set plan; with `varyBySet` off they are rebuilt from `sets`/`reps` on save (`Catalog.swift:260-263`, `ExerciseStructureMigration.swift:235-258`). |
| Cardio | `durationMinutes = 20`, `intensityRaw` (legacy 3-level), `effortRaw` (new 4-level), `distance`, `workSeconds = 30`, `recoverySeconds = 30`, `rounds` (Intervals) | Both `intensity` and `effort` are stored; `ExerciseLegacyFields.write` keeps the old one in step (`ExerciseStructureMigration.swift:265-270`). |
| Stretching | `holdSeconds = 30`, `sides = 1`, `rounds = 1`, `countTimerSeconds = 0`, `prop` | `holdSeconds == 0` means a count-based stretch (`Catalog.swift:346`). |
| Default sets | `defaultSets: [ExerciseDefaultSet]` (cascade) | `defaultSets(for: machineId)` resolves rows per machine; rows with `machineId == nil` belong to the primary machine, and a machine with no rows falls back to the primary's (`Catalog.swift:327-337`). |

### ExerciseDefaultSet (`Catalog.swift:431-449`)

| Field | Notes |
|---|---|
| `machineId: UUID?` | nil = primary machine (rows saved before multi-machine support). |
| `order`, `reps`, `weight` | One planned set. |

### ExerciseKind and friends (`WorkoutTracker/Models/ExerciseKinds.swift`)

| Type | Cases (rawValue = case name) | Notes |
|---|---|---|
| `ExerciseKind` (`:14-79`) | strength: `machine`, `freeWeight`, `bodyweight`, `hold`; stretching: `staticStretch`, `dynamicStretch`; cardio: `steady`, `distance`, `intervals`, `calisthenics` | `section` maps a kind to its `SectionType` (`:31-37`). `defaultKind(for:)` is machine / staticStretch / steady (`:60-66`). `supportsVaryBySet` = machine, freeWeight, bodyweight (`:70`). `usesSets` = the four strength kinds plus `calisthenics` (`:73-78`). |
| `PerSide` (`:83-116`) | `single`, `leftRight`, `alternating`, `forwardBack`, `rightCenterLeft`, `custom` | `sides(custom:)` returns the labels one cycle goes through; single and alternating are one pass (`:107-115`). |
| `Intensity` (`:119-151`) | `easy`, `moderate`, `hard`, `max` with RPE 3/5/7/9 | `init(legacy:)` maps the older `CardioIntensity` low/moderate/high → easy/moderate/hard (`:144-150`). |
| `Implement` (`:154-168`) | `barbell`, `dumbbell`, `kettlebell`, `band`, `plate` | Optional free-weight implement. |
| `PickRange` (`:171-177`) | `reps 1...50`, `sets 1...10`, `rounds 1...20`, `settingValue` = `MachineSettingDefinition.valueRange` (0...15 since commit dcc1f53; was 1...20) | Ranges for the shared number pick list. |
| `WeightUnit` (`:181-190`) / `DistanceUnit` (`:193-204`) | `lb`/`kg`; `mi`/`km` | Stored in `UserDefaults` under `settings.weightUnit` / `settings.distanceUnit`. **Label only**: "stored numbers are not converted" (`:179-180`). |
| `SidePlan`, `SetRangeText` (`:208-236`) | — | Pure helpers: expand planned sets per side; format a "3 sets · 90–110 lb × 6–10" line. |

### StretchTiming (`Catalog.swift:452-465`)

`transitionSeconds = 5`, `secondsPerRep = 3`, `estimate(reps:) = max(10, reps * 3)`. `resolvedCountSeconds` uses the stored timer if > 0, else the estimate.

## Routines (`WorkoutTracker/Models/Routine.swift`)

The header (`Routine.swift:5-11`) states the rule: a `Routine` is a stable identity and name; its content lives in immutable `RoutineVersion` snapshots; older versions are kept forever because sessions reference them by id.

### Routine (`Routine.swift:18-62`)

| Field | Notes |
|---|---|
| `id`, `name`, `sourceRaw`, `createdAt`, `updatedAt`, `deletedAt` | Soft-deleted by `RoutineRepository.softDelete` (`RoutineRepository.swift:277-282`). |
| `versions: [RoutineVersion]` | Cascade. The comment says a hard delete "only happens for demo cleanup" (`Routine.swift:27-28`) — see Discrepancies. |
| `activeVersion` | The highest-numbered `isActive` version, else the highest-numbered version at all (`Routine.swift:39-44`). |
| `nextVersionNumber` | `max(versionNumber) + 1` (`Routine.swift:46-48`). |

### RoutineVersion (`Routine.swift:68-124`)

| Field | Notes |
|---|---|
| `routineId`, `versionNumber`, `isActive` | A session stores `routineVersionId`; only one version should be active (Data Safety Check `testRoutineWithTwoActiveVersionsFails` in `WorkoutTrackerTests/DataSafetyCheckTests.swift`). |
| `defaultRestBetweenExercises` (init default 60), `defaultRestBetweenSets = 60` | Strength rests. "Set cooldown is a ROUTINE-level setting, not part of an exercise's definition" (`Routine.swift:77-78`). |
| `stretchRestWithin = 5`, `stretchRestBetween = 5`, `cardioRestBetweenSetsOverride: Int?`, `cardioRestBetweenExercises = 0` | Rests per type, additive fields (`Routine.swift:80-87`). Exposed as `rests: TypeRests` (`TypeRests.swift:54-71`). |
| `note`, `sourceRaw`, `createdAt` | `note` records why a version was made ("Edited from calendar", "Rest changed during a workout", …). |
| `sections` | Cascade. |

"Immutable-by-convention" (`Routine.swift:64-66`): nothing in SwiftData prevents mutation; the rule is enforced in `RoutineRepository` (see [[Routine Versioning and Immutability]]).

### RoutineSection (`Routine.swift:127-160`)

| Field | Notes |
|---|---|
| `typeRaw` → `type: SectionType` | strength / cardio / stretching. |
| `title`, `order`, `durationMinutes: Int?` | `title` defaults to the type's display name. |
| `exercises` | Cascade. |

### RoutineExercise (`Routine.swift:166-230`)

| Field | Notes |
|---|---|
| `exerciseId: UUID`, `machineId: UUID?` | By id, soft-delete safe. |
| `displayName`, `order`, `notes`, `targetEffortRaw` | `displayName` is a snapshot of the name at edit time. |
| `setCount = 3`, `plannedWeight = 0`, `plannedReps = 10`, `restBetweenSets = 60` | Summary fields; fallback when no per-set rows exist. The comment says `plannedWeight` is "pounds only" (`Routine.swift:180`) — see Discrepancies. |
| `plannedSets: [RoutinePlannedSet]` | Cascade; when present they are the source of truth (`Routine.swift:186-190`). `effectivePlannedSets` returns the rows or `setCount` copies of the summary (`Routine.swift:224-229`). |

Since `CatalogSyncService` exists, a `RoutineExercise` is "a reconciled mirror of the catalog Exercise" (`WorkoutRepository.swift:83-85`): its values are pushed down from the library, not edited independently (see [[Exercise Library and Machines]]).

### RoutinePlannedSet (`Routine.swift:234-247`)

`order`, `plannedReps`, `plannedWeight`.

## Scheduling: ScheduleRule (`WorkoutTracker/Models/ScheduleRule.swift`)

Not in the brief for this page but part of the schema. An RRULE-compatible rule stored with structured fields (`freqRaw`, `interval`, `byWeekdaysRaw`, `startDate`, `untilDate`, `count`, `byMonthDay`) plus the canonical `rruleString` and `exceptionDatesRaw` (EXDATE as CSV of `yyyy-MM-dd`). References its routine by `routineId`. See [[Scheduling and the Today Screen]].

## Workout sessions (`WorkoutTracker/Models/WorkoutSession.swift`)

The header (`WorkoutSession.swift:5-21`) is the immutability contract: snapshot on start, never read live routine data, corrections are appended not applied, `lockedAt` guards repository write paths.

### WorkoutSession (`WorkoutSession.swift:38-201`)

| Field | Notes |
|---|---|
| `routineId: UUID?`, `routineVersionId: UUID?`, `routineName` | By id "so routine edits/soft-deletes never cascade into history" (`:41-43`). `routineName` is a snapshot. |
| `statusRaw` → `status: SessionStatus` | See enums below. |
| `scheduledDate`, `startedAt`, `endedAt`, `completedAt` | `completedAt` is "when the session became recorded history (≈ end, kept for compatibility)" (`:57`). |
| `lockedAt: Date?` → `isLocked` | Set by `WorkoutRepository.lock` (`WorkoutRepository.swift:371-376`). |
| `deletedAt` | Comment says "Only used for demo cleanup; user history is never surfaced for deletion in the UI" (`:62-63`) — see Discrepancies. |
| `distanceUnitRaw = ""` | Frozen at lock so a later Settings change cannot relabel history (`:67-76`). |
| `restBetweenExercises = 60`, `restBetweenSets = 60`, `stretchRestWithin = 5`, `stretchRestBetween = 5`, `cardioRestBetweenSetsOverride`, `cardioRestBetweenExercises = 0` | Seeded from the routine at start (`WorkoutRepository.swift:52`); exposed as `rests: TypeRests` (`TypeRests.swift:73-89`). |
| `exercises`, `corrections` | Both cascade. |
| `hasAnythingDone` | Any completed set, any set-less exercise marked complete, or a logged distance (`:116-120`). A finished workout without this is discarded (`WorkoutRepository.swift:279-291`). |
| `orderedGroupKeys`, `groupTitle(for:)` | A workout can hold more than one group of the same type ("Strength 1", "Strength 2"), keyed by `SessionGroupKey(type, index)` (`:29-35`, `:130-160`). |

### WorkoutSessionExercise (`WorkoutSession.swift:206-386`)

| Field | Notes |
|---|---|
| `sourceRoutineExerciseId`, `exerciseId`, `machineId` | By id, all optional. |
| `name`, `sectionTypeRaw`, `groupIndex = 0`, `order`, `plannedRestBetweenSets`, `notes`, `isAddedDuringWorkout` | Snapshot at start. |
| `startedAt`, `endedAt` | Per-exercise timecodes for the summary. |
| Legacy group snapshot: `durationMinutes`, `intensityRaw`, `holdSeconds`, `sides`, `rounds`, `countTimerSeconds` | Filled by `snapshotGroupFields(from:)` (`:295-308`). |
| Structure snapshot (Oct 2026): `kindRaw`, `reps`, `setCount`, `perSideRaw`, `perSideCustom`, `workSeconds`, `recoverySeconds`, `effortRaw`, `plannedDistance`, `actualDistance` | Filled by `snapshotStructure(from:)` (`:310-325`). Empty `kindRaw` = recorded before the structure. |
| `markedCompleteAt: Date?` | Completion for set-less exercises (cardio / stretching). |
| `sets`, `machineSettings` | Both cascade. |
| `hasWorkDone` | A done set, marked complete, or a distance (`:289-291`). Once true, reconciliation stops re-planning the exercise's machine and shape (`CatalogSyncService.swift:119-124`). |

### WorkoutSessionSet (`WorkoutSession.swift:425-472`)

| Field | Notes |
|---|---|
| `index`, `plannedWeight`, `plannedReps`, `side = ""` | "Planned snapshot (never edited after start)" (`:430`). Note that `CatalogSyncService.reconcileStrengthSets` does rewrite `plannedWeight`/`plannedReps` on *incomplete* sets of *unlocked* sessions (`CatalogSyncService.swift:166-169`) — see Discrepancies. |
| `actualWeight`, `actualReps` | "Editable during the active workout only" (`:437`). |
| `isCompleted`, `completedAt` | |
| `perceivedEffortRaw`, `effortNote`, `note`, `restOverrideSeconds` | Per-set extras. |

### SessionMachineSetting (`WorkoutSession.swift:391-420`)

| Field | Notes |
|---|---|
| `definitionId: UUID?` | Traceability back to the `MachineSettingDefinition`; nil for an ad hoc setting added mid-workout without "also add to machine" (`WorkoutRepository.swift:625`). |
| `label`, `order`, `numericValue`, `otherText` | A frozen copy: "Independent of the live Machine, so future default changes never rewrite it" (`:388-389`). |

## Shared enums (`WorkoutTracker/Models/Enums.swift`)

| Enum | Cases | Where used |
|---|---|---|
| `DataSource` (`:19-22`) | `user`, `seedDemo` | Every model's `sourceRaw`. |
| `SectionType` (`:27-58`) | `strength`, `cardio`, `stretching` | `isTimeBased` is true for cardio and stretching; `sortIndex` 0/1/2. |
| `CardioIntensity` (`:61-72`) | `low`, `moderate`, `high` | The pre-structure cardio intensity, still written for compatibility. |
| `SessionStatus` (`:75-99`) | `scheduled`, `started`, `completed`, `partial`, `missed`, `abandoned` | `recomputeStatus` only assigns `completed`, `partial`, `started` (`WorkoutRepository.swift:248-270`); `abandoned` is assigned by `finishWorkout` when nothing was done (`:280`). No code was found that writes `scheduled` or `missed` to a stored session. |
| `PerceivedEffort` (`:102-118`) | `easy`, `moderate`, `hard`, `tooHard` | `WorkoutSessionSet.perceivedEffortRaw`, `RoutineExercise.targetEffortRaw`. |
| `RecurrenceFrequency` (`:122-142`) | `daily`, `weekly`, `monthly` | `ScheduleRule.freqRaw`. |

## TypeRests (`WorkoutTracker/Models/TypeRests.swift`)

A value struct, not a model. Six rests: `strengthSets`, `strengthExercises`, `stretchWithin`, `stretchBetween`, `cardioSets`, `cardioExercises`. `TypeRests.standard` is 60 / 60 / 5 / 5 / 60 / 0 (`:29-32`). `betweenSets(_:)` and `betweenExercises(_:)` pick the rest for a `SectionType` (`:35-51`). Extensions map it onto the six stored fields of `RoutineVersion` (`:54-71`) and `WorkoutSession` (`:73-90`); for cardio sets, a nil override falls back to the strength value. Tested in `WorkoutTrackerTests/TypeRestsTests.swift` and `RoutineRestTests.swift`.

## WorkoutSettings (`WorkoutTracker/Models/WorkoutSettings.swift`)

Not persisted in SwiftData. Two `UserDefaults` flags, both true until switched off (`:21-24`): `settings.timerSounds` and `settings.autoProgressStretches`. See [[Settings]].

## Events: the audit log (`WorkoutTracker/Models/Events.swift`)

### WorkoutCorrectionEvent (`Events.swift:17-63`)

| Field | Notes |
|---|---|
| `session: WorkoutSession?` + `workoutSessionId: UUID` | Both a relationship (cascade from the session) and an id; `DemoDataManager.keepRealWorkouts` matches by id because "a restored correction can lack the relationship" (`DemoDataManager.swift:75-76`). |
| `targetEntity: String`, `targetEntityId: UUID?`, `field: String` | Strings "so new correctable fields need no schema change" (`:22-24`). Today only `"WorkoutSessionSet"` / `"actualWeight"` and `"actualReps"` are written (`CorrectionService.swift:48-66`). |
| `previousValue`, `correctedValue: String` | String-encoded; the original stays on the set. |
| `createdAt`, `note`, `sourceRaw` | `source` is copied from the session (`CorrectionService.swift:36`). |

### AuditEvent (`Events.swift:69-102`)

| Field | Notes |
|---|---|
| `timestamp`, `type: String`, `entityName: String`, `entityId: UUID?`, `summary`, `sourceRaw` | Written only through `Audit.log` (`RoutineRepository.swift:328-339`). |

`entityName` is deliberately not called `entity`: that name collides with the managed-object backing and corrupts schema generation (`Events.swift:73-76`). The `type` strings currently written are `routine.created`, `routine.versioned`, `routine.softDeleted`, `session.started`, `session.finished`, `session.discarded`, `session.softDeleted`, `session.corrected`, `demo.deleted`, `demo.keptWorkouts`, `data.migrated`, `data.repaired`, `import.performed`, `import.csv`, `import.sheet` (grep of `Audit.log(` across `WorkoutTracker/`). The Data Safety Check reads `session.finished` events to detect re-finished workouts (`WorkoutTracker/Services/DataIntegrityService.swift:97-103`) and has an info-only "Audit log is intact" check for malformed, future-dated or missing finish events (`DataIntegrityService.swift:416-434`).

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **`Catalog.swift:152-153` says every picker reads `MachineSettingDefinition.valueRange` (0...15) "so the range can't drift"**, but `WorkoutTracker/Views/ExerciseEditorView.swift:704` builds its setting-value menu from `PickRange.settingValue` (1...20, `ExerciseKinds.swift:176`). The other pickers (`WorkoutComponents.swift:225`, `SetBuilderSheet.swift:183`, `SessionExerciseSheet.swift:1250`) and both CSV importers use `valueRange`. The two ranges have drifted.
2. **`Routine.swift:180` comments `plannedWeight` as "pounds only"**, but `WeightUnit` (`ExerciseKinds.swift:179-190`) lets the user label weights as kg; numbers are unit-less and never converted. The comment predates the unit setting.
3. **`WorkoutSession.swift:62-63` says `deletedAt` is "only used for demo cleanup; user history is never surfaced for deletion in the UI"**, but `WorkoutRepository.softDeleteSession` is called from `WorkoutHistoryDetailView.swift:48` and `TodayWorkoutView.swift:533`, and `finishWorkout` sets `deletedAt` on a discarded workout (`WorkoutRepository.swift:283`). Users can soft-delete a workout from history.
4. **`Routine.swift:27-28` says a hard delete of a routine "only happens for demo cleanup"**, but three views hard-delete scratch routines: a cancelled new routine (`RoutineEditorView.swift:450`), a calendar instance-edit clone (`CalendarView.swift:307`, `:317`) and routines created then abandoned in the schedule sheet (`ScheduleWorkoutSheet.swift:207`). None of these can have history (they are never-used routines), so the data-safety intent holds, but the comment is incomplete.
5. **`WorkoutSession.swift:430` says a set's planned values are "never edited after start"**, but `CatalogSyncService.reconcileStrengthSets` rewrites `plannedWeight`/`plannedReps`/`side` on not-yet-completed sets of unlocked sessions when the library exercise changes (`CatalogSyncService.swift:157-170`), and `WorkoutRepository.setSessionPlannedSets` does the same from the workout editor (`WorkoutRepository.swift:457-460`). The invariant that actually holds is "never edited after *lock*".
6. **`Catalog.swift:10-11` says catalog records are never hard-deleted from the UI**, but Settings › "Delete Demo Data" (`DemoDataManager.deleteAllDemoData`, `DemoDataManager.swift:40-57`) hard-deletes every `.seedDemo` record, and the DEBUG-only `DevTools.wipeAllData` deletes everything. Both are deliberate; the comment should say "user records".
7. `README.md:265` ends with an empty bullet (`-`) in the "Testing the product rules" list — a truncated line, not a factual claim.
