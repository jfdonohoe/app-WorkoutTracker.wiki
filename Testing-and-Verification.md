Sets is verified three ways: a unit-test target (`WorkoutTrackerTests`, 308 XCTest methods across 31 test files at `main` @ `dcc1f53`), four project-scoped review agents in `.claude/agents/` that read or run the code without changing it, and a regression registry (`_reports/regression-registry.md`) that ties every fixed bug to the test that pins it. There are no UI tests, so anything that only shows on a device or in a view body is checked by hand. This page describes each layer, how to run the tests, and the `splitaudit` procedure for whole-app audits.

The bugs those tests pin are listed on [[Known Issues and Bug History]]. Release checks are on [[Versioning and Releases]].

## The test target

`project.yml` declares one test target, `WorkoutTrackerTests` (type `bundle.unit-test`, bundle id `com.donohoeux.workouttracker.tests`, depends on `WorkoutTracker`). The shared scheme `WorkoutTracker.xcodeproj/xcshareddata/xcschemes/WorkoutTracker.xcscheme` is the only scheme in the project; its test action lists `WorkoutTrackerTests.xctest` with `skipped = "NO"`. All tests are XCTest (`import XCTest`, `final class … : XCTestCase`), most marked `@MainActor`, and they build their store in memory through the helpers in `TestSupport.swift`, so no test touches a real database.

### Test files

One line per file, from each file's header comment. Counts are `func test` methods per file; they sum to 308 (307 at 61d4b44 plus `test18b_syncLeavesRoutineRowRestAlone`, added in commit dcc1f53), matching the registry's last full run.

| File | Tests | What it covers |
|---|---|---|
| `AbandonedAndDemoSeparationTests.swift` | 12 | A workout finished with nothing done is discarded, not kept; demo and user data never mix in pickers, CSV imports or the Data Safety Check |
| `AuditFixesTests.swift` | 5 | Regression tests for the 2026-10-17 codebase audit fixes (set re-plan by position, demo cleanup keeping unfinished workouts, guided catch-up time, mid-run rest changes, restore linking) |
| `BackupV4Tests.swift` | 2 | Backup `formatVersion` 4 carries the exercise structure; the bundled demo data is already in it |
| `CSVKindImportTests.swift` | 25 | CSV rows with a `kind` create exercises the current way; rows without one still import as before |
| `CatalogSyncTests.swift` | 7 | `CatalogSyncService` reconciliation: what it updates, what it freezes, what it must never touch (locked sessions) |
| `DataSafetyCheckTests.swift` | 24 | The Data Safety Check's checks fail when the thing their titles promise is broken (overwritten originals, unknown source markers, and more) |
| `DataSafetyRepairTests.swift` | 23 | The action/info split, automatic repairs (checks 1, 6, 8), per-record fixes, and restore keeping a routine's current version active |
| `DemoExportImportTests.swift` | 5 | Tests 13 to 16: demo-data separation and cleanup, safe export and import |
| `DuplicatePlannedSetTests.swift` | 6 | `removeDuplicatePlannedSets` keeps one planned-set row per position after a restore that doubled them |
| `ExerciseStructureMigrationTests.swift` | 11 | Exercises saved before the exercise structure get a kind and its fields; history is untouched (three classes: migration, legacy fields, shared-machine split) |
| `ExportCompletenessTests.swift` | 4 | Tests 18 to 21: a backup must reproduce the store it came from, including cardio/stretch results and the audit log |
| `GoogleSheetImportTests.swift` | 21 | The offline parts of Google Sheet import: sheet id from a link, tab names, tab ids from the htmlview page, merging tabs into one CSV |
| `GoogleSheetRunTests.swift` | 22 | One `GoogleSheetImport.importAll` run: every exercise tab then Routines, saved together or not at all; unchanged routines unchanged |
| `GuidedReplanTests.swift` | 13 | Changing a stretch's reps/sets/timer mid-run re-plans the steps not yet played; captions name set and side |
| `ImmutabilityAndVersioningTests.swift` | 15 | Tests 1 to 12: versioning, snapshotting, immutability of recorded history, corrections, soft deletes |
| `LaunchCleanupTests.swift` | 3 | One-time launch cleanups run once per `cleanupVersion`; demo seeding writes no repair entries |
| `LibraryMembershipTests.swift` | 8 | Routines may only use library exercises; `pruneExercisesMissingFromLibrary` removes stragglers without touching history |
| `LockedHistoryTests.swift` | 7 | A locked workout holds its values forever: library changes, restores, demo cleanup and the distance-unit setting never change it |
| `MachineSettingsTests.swift` | 4 | Tests 22 to 25: renaming and deleting machine settings reaches live machines and unlocked sessions, never locked history; the per-machine cap |
| `MigrationIntegrityTests.swift` | 4 | Test 17 plus the migration plan's safety posture and the container building from the versioned schema |
| `MultiMachineAndGuidedTests.swift` | 19 | October 2026 changes: a typed weight surviving an earlier-set edit, one exercise with several machines, the guided phase plan, backup fields |
| `PhotoRefreshTests.swift` | 5 | A sheet import re-fetches `photo_url`: new image replaces, same image is a no-op, an in-app photo is never replaced |
| `RestoreSetMergeTests.swift` | 3 | Restoring an older backup over an edited exercise keeps the device's sets (sets follow their parent) |
| `RestTimerStateTests.swift` | 3 | The rest ring's `isActive` clears when a rest is stopped or skipped, so a stale paused ring never hides Complete Set |
| `RoutineRestTests.swift` | 3 | Rest is per routine; changing it mid-workout updates the routine for future workouts; finished workouts keep theirs |
| `SheetScheduleTests.swift` | 8 | The Google Sheet's Schedule tab: a two-week cycle that replaces every current and future scheduled workout from today |
| `SplitAuditFixesTests.swift` | 12 | Regression tests for the 2026-10-18 split audit fixes (registry O-001 to O-015), including the Light-appearance lock |
| `StretchAutoProgressTests.swift` | 4 | Settings ▸ Auto progress through stretches off: the run still plays, nothing is marked complete, the sheet shows Complete & Next |
| `TestSupport.swift` | 0 | Shared helpers: an in-memory store and a routine builder |
| `TypeRestsTests.swift` | 9 | Rests per exercise type: set on the routine, copied into each workout, saved back, kept in backups, used by the guided run |
| `VaryBySetTests.swift` | 12 | "Vary by set" (strength only): each set keeps its own weight and reps through saving, routines, workouts, migration and backups |
| `WorkoutPlaybackTests.swift` | 8 | How a workout plays each kind: intervals, stretch side cycles, per-side strength sets, the Up next summary |

### Current count

The registry's "Last full run" line: **2026-10-18, after the O-012/O-014 decisions (regression-reviewer: PASS): 307 tests, 307 passed, 0 failed, 0 skipped** (306 before, plus the R-169 pin). The suite grew from 119 (2026-10-16 data-safety repairs) through 288 (2026-10-17 audit), 294 (after audit fixes) and 305 (after split-audit fixes) to 307; each step is recorded in the report that added the tests.

### Running the tests

`README.md` documents no build or test command. The command the agents use (`.claude/agents/regression-reviewer.md`, Phase 1) is:

```bash
xcodebuild -project WorkoutTracker.xcodeproj -scheme WorkoutTracker \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro' test 2>&1 \
  | grep -E "error:|warning: .*deprecated|Test Case .*(failed|skipped)|Executed [0-9]+ test|TEST (SUCCEEDED|FAILED)|BUILD (SUCCEEDED|FAILED)"
```

Notes:

- The scheme name is `WorkoutTracker`; it is the only shared scheme and it builds the test target (`buildForTesting = "YES"`).
- Every report since 2026-10-16 ran on the iPhone 17 Pro simulator. Any iPhone simulator with iOS 17 or later works, since `project.yml` sets `deploymentTarget: iOS "17.0"` and `TARGETED_DEVICE_FAMILY: 1`.
- The refactorer's build-only form is the same command with `-sdk iphonesimulator` and `build` in place of `test` (`.claude/agents/ios-codebase-refactorer.md`, Step 5).
- Run the whole suite. The regression reviewer is told "never a subset", and a falling count must be explained because a test may have silently stopped running.

### What the tests cannot cover

- **No UI tests.** The 2026-10-17 audit's test-gaps list ends "No UI tests at all", and that is still true. Fixes in view code carry `none (view code)` in the registry (for example R-159, R-160, R-162) and were read, not driven.
- **Device-only behaviour.** Local notifications (`WorkoutTracker/Services/NotificationService.swift`), the camera and photo picker (`WorkoutTracker/Views/CameraPicker.swift`, the usage strings in `project.yml`), and the launch screen. The global iOS rules say launch artwork can only be verified on the device by freezing the launch screen and measuring, never by eye.
- **The network.** `GoogleSheetImportTests.swift` and `PhotoRefreshTests.swift` say in their headers that the download itself is not tested; tabs are given as CSV text.
- **Opening an on-disk store from an older build.** R-125 is hand-checked on a throwaway simulator; "the on-disk fixture test is still missing".
- **The locked-session guards** in `WorkoutRepository` call `assertionFailure`, which stops a Debug test run, so they cannot be tested as written (registry, "Known unpinned").

## The review agents

Four project agents live in `.claude/agents/` and are committed (`.gitignore` ignores `.claude/*` except `agents/` and `hooks/`). `.claude/agents/README.md` describes the file format and the shared finding scheme. A fifth, `dead-code-finder`, is a user-level agent in `~/.claude/agents/` that owns dead code for this project (the auditor is told not to report dead code, only to pass `PLAUSIBLE` leads to it).

### Shared finding scheme

From `.claude/agents/README.md`, so reports in `_reports/` can be compared:

- **Severity:** P0 stability or data integrity · P1 wrong behaviour or material performance · P2 limited impact · P3 cosmetic. Never High/Medium/Low.
- **Verdict:** `CONFIRMED` (checked in the code) or `PLAUSIBLE` (not provable statically, with how to check it).
- `dead-code-finder` emits `CONFIRMED`/`PLAUSIBLE` but no severity; merged findings are rated P2 by default, P3 for unused imports.

Each reviewer ends with **PASS** or **NEEDS-WORK**: NEEDS-WORK if any P0 or P1 is `CONFIRMED` (and, for the regression reviewer, if the build or any test failed or the full suite could not run).

### swift-reviewer

`.claude/agents/swift-reviewer.md`. Reviews one change, not the codebase, and runs "PROACTIVELY after editing any .swift file before considering the change done". Tools: Read, Grep, Glob, Bash; it may not edit or create files. It checks seven things: brace and paren balance, SwiftData observation (views holding a `@Model` depend on a bumped scalar such as `session.updatedAt`), immutability (never mutate a locked `WorkoutSession`), CSV parsing over `unicodeScalars` (CRLF is one grapheme), `.buttonStyle(.borderless)` for multiple buttons in a List row, no conflicting `.sheet`/`.fullScreenCover`/`.fileImporter` on one view, and no "please compile" disclaimers. Output is one bullet block per finding with the keys `file`, `line`, `category`, `severity`, `short_summary`, `summary`, `failure_scenario`, `verdict`. PASS is a static verdict only.

### ios-codebase-auditor

`.claude/agents/ios-codebase-auditor.md`. Read-only whole-codebase reviewer (`permissionMode: plan`, `disallowedTools: Write, Edit, Agent`, `effort: high`). Use for bloat, duplication, unnecessary complexity, performance, maintainability, data integrity, test gaps and refactoring readiness, including questions such as "what state is this repo in". It reads `README.md`, the project memory, recent `_reports/`, `project.yml` and `CLAUDE.md` first, then reviews eight areas: architecture boundaries, duplication and bloat, SwiftUI state management, SwiftData correctness, SwiftUI performance, stability, testing, and (§8, added 2026-10-18) unnecessary complexity. Its report has fixed sections: Executive Summary, Current Architecture, Confirmed Cleanup Opportunities (a table with a Verdict column, all `CONFIRMED`), Possible Issues Requiring Verification (all `PLAUSIBLE`), a Functionality Preservation Checklist, a Recommended Refactoring Sequence in three batches (Batch 1 safe cleanup, Batch 2 targeted simplification, Batch 3 higher-risk refactors), Suggested Test Additions, What Not To Change, and a Final Recommendation. Its P-scale reads P0 stability or data integrity, P1 high-value simplification or performance, P2 useful cleanup, P3 cosmetic.

### ios-codebase-refactorer

`.claude/agents/ios-codebase-refactorer.md`. The only agent allowed to edit (`tools: Read, Write, Edit, Glob, Grep, Bash`). It runs after an audit and works one category at a time: A, safe cleanup; B, targeted simplification; C, higher-risk work (schema, relationships, migrations, completed-session storage, versioning, state transitions) which needs explicit approval. Every B change, and every A change that is not a pure removal or move, starts by writing a pinning test (Step 3, "mandatory, not a suggestion"). After each batch it builds, runs the **full** suite, inspects the diff and reports in a fixed format. It never commits: Step 6 says the user commits, and a `PreToolUse` hook, `.claude/hooks/refactorer-git-guard.py`, blocks `git commit`, `add`, `stash`, `push`, `reset`, `checkout` and other state-changing git subcommands (reads such as `git stash list` and `tag -l` pass).

### regression-reviewer

`.claude/agents/regression-reviewer.md`. Read-only; runs "after revising the codebase (especially after fixes from an audit) and before calling the work done". It checks what "it builds and the tests pass" cannot: a pinning test deleted, renamed or disabled; a fix undone in a file no test covers; a weakened test; a feature whose pieces exist but nothing wires at launch. Four phases: (1) build and the full suite, comparing the count with the registry; (2) every **fixed** registry row: is the pinning test still there and does it actually run (`test` prefix, not `XCTSkip`, not `#if false`), is it strong enough, is the fix still at its location; (3) the README's product rules, each with a test that would fail if the rule broke; (4) wiring, followed from the `@main` app type. Its categories are `build-failure`, `test-failure`, `missing-pin`, `fix-regressed`, `rule-violation`, `unwired`, `unpinned`. It fixes nothing, the registry included.

### review-agent-evaluator and benchmarks

The agents themselves are tested. `_reports/2026-10-17-agent-benchmarks.md` and `_reports/2026-10-18-agent-evaluation.md` record benchmark runs against seeded-defect cases in `~/.claude/agent-evals/` (the harness and benchmarks are outside the repo). The latest commits on `main` (`52f6a6f`, `d1c0081`, `5b0fdaf`, `61d4b44`) are all adjustments to the auditor's output contract from those runs.

## The regression registry

`_reports/regression-registry.md` is the ledger `regression-reviewer` reads. Its own header sets the process:

- **When a fix lands:** the main session adds a row with its fix, location and pinning test.
- **When a pinning test is renamed:** update the row.
- **After each full run:** update the test count.

Conventions: locations are relative to `WorkoutTracker/`; tests are in `WorkoutTrackerTests/`; "Fix" describes the shape to keep. Statuses are **fixed** (check it), **open** (known bug, not fixed), **accepted** (deliberate) and **superseded** (removed or replaced on purpose). It was seeded on 2026-10-18 from the review reports dated 2026-09-08 to 2026-10-17; at that point every fixed row still had its shape in the code (checked by reading) and every named test existed. Fixed rows carry an ID `R-nnn`, open rows `O-nnn`, accepted rows `A-nnn`. A row whose pinning test is `none` is still checked by reading the code at its location. The reviewer counts open, accepted and superseded rows but never reports them as findings.

The current contents (158 fixed, 3 open, 4 accepted, 4 superseded) are summarised on [[Known Issues and Bug History]].

## The `splitaudit` procedure

Whole-app audits follow the `splitaudit` rule in the user's global `~/.claude/CLAUDE.md` (section "Subagents and Audits"), adopted after the measurement in `_reports/2026-10-18-split-vs-broad-audit.md`. The keyword is the go-ahead; the audit is read-only.

1. **Areas.** Split by *kind of problem*, not by folder; each run may follow code into any file. Default areas: history and data integrity; user flows and state; performance; config and build.
2. **Area runs.** Launch `ios-codebase-auditor` once per area, all in parallel, with `dead-code-finder` alongside. Each run owns its area, notes anything out of area in one line only, and must not open review reports written in the current session (they contaminate the result).
3. **Boundary run.** One more auditor run, given all the round's findings, looking only for *new* places where two parts of the code disagree, or for listed findings whose effect is worse across areas (escalations).
4. **Merge.** Remove duplicates, reconcile severities on P0 to P3, and verify every P0 and P1 by hand with file:line. Anything not verified is marked unverified.
5. **Multiple rounds.** `splitaudit 3` runs steps 2 to 4 three times independently, then reports how many rounds found each P0 to P2 item and flags anything found in only one round.
6. **Report.** A terminal list plus `_reports/YYYY-MM-DD-splitaudit.md` with a verified priority list.

### What the measurement showed

From `_reports/2026-10-18-split-vs-broad-audit.md`, the same working tree audited both ways, three times each:

| | Broad (one run) | Split (one round) |
|---|---|---|
| Confirmed findings | 25 / 26 / 29 | about 85 to 90 (history about 15, flows 31 to 36, performance 13 to 17, config 9 to 10; boundary 8 to 15) |
| Tokens | about 400k | about 1.2M (about 3×) |
| Wall-clock | about 15 min | about 22 min (areas in parallel, then boundary) |

Sixteen serious findings were tracked across rounds: the split found 14 of them in all three rounds and the other 2 in two; the broad runs found 9 of the 16 in no round at all and none in all three (their best was 2 of 3). "Nothing P0, P1 or P2 was found only by the broad runs." The items the split missed were all P3 or unconfirmed (a stale "go" beep, a UTF-8 BOM, a temp export file never removed, and three others). Each config run costs about 110k tokens and is "almost deterministic". The report's recommendation: use split plus boundary for a full audit; one round is enough for routine audits; run two or three before migrations, releases or big refactors. The global rule summarises this as about 1.2M tokens and 22 minutes per round, roughly 3× a broad run, finding about 3× as much, far more consistently.

### After an audit

Two global rules apply (`~/.claude/CLAUDE.md`, "Subagents and Audits"): the identified items are listed in the terminal and written to a dated Markdown report in `_reports/`; and after revising the codebase from an audit, "verify with full regression testing before calling it done", which in this project means running `regression-reviewer` and keeping the registry current. `_reports/2026-10-18-split-audit-fixes.md` is the worked example: fixes, a `swift-reviewer` pass on the fixes, a full suite run, then `regression-reviewer`.

## Related pages

- [[Known Issues and Bug History]]: what the registry currently holds.
- [[Versioning and Releases]]: the checks that gate a release build.
- [[Architecture and Code Layout]]: where the code under test lives.
