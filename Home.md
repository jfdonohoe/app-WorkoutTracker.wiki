**Sets** (Xcode target `WorkoutTracker`) is a native iPhone workout tracker built with SwiftUI and SwiftData around one product principle: *what you did in the past should remain trustworthy, even when your plans change.*

**Version:** main @ dcc1f53, 2026-10-19 — marketing version 1.1, build 4 (no release tags yet; the first tagged release will be `1.x.0`, see [[Versioning and Releases]]) · First generated 2026-10-19 at 61d4b44, updated the same day for commit dcc1f53 (the discrepancy close-out) · Repository: [jfdonohoe/app-WorkoutTracker](https://github.com/jfdonohoe/app-WorkoutTracker) (public)

This wiki is the same shape as the SenstreamRingKit2 and Breathe wikis: one page per topic, `##` sections within a page. Every factual claim was read out of the repository source at the version above. Where a number matters (a default, a limit, a rule), the file that defines it is named inline. Where the repo's own prose (`README.md`, code comments, `DesignSystem.html`) disagrees with the code, the code is described and the discrepancy is listed on [[Wiki Maintenance]].

The repository is authoritative and this wiki is a synthesis of it. Re-derive pages from the code, `README.md`, `CLAUDE.md` and `_reports/regression-registry.md`; never copy a fact into the wiki that those do not already state.

## Pages

### Product
1. [[Overview and Scope]] — what the app is, the design principles, the Plan → Start → Perform → Complete → Review lifecycle, what is in and out of scope.
2. [[Getting Started]] — opening the project in Xcode, building for simulator and device, running the tests, first launch, loading demo data.
3. [[Architecture and Code Layout]] — the App / Models / Persistence / Services / Views layering, every source file and its purpose, entry points, dependency direction.

### Data
4. [[Data Model]] — catalog entities (gym, machine, exercise and its three kinds), routines and routine versions, workout sessions, the shared enums and the rules they embody.
5. [[Routine Versioning and Immutability]] — why editing a routine creates a new version, what a completed (locked) session can and cannot do, append-only corrections, the audit log, soft deletion.
6. [[Persistence and Migrations]] — the versioned SwiftData schema, migrations, the store container, launch cleanup, and what must never be renamed.

### Using the app
7. [[Scheduling and the Today Screen]] — recurrence rules, the schedule service, notifications, how today's workout is chosen and opened at launch.
8. [[Running a Workout]] — the runner and the exercise sheet, rest timers and rest precedence, in-card and guided timers, sound cues, completing a workout.
9. [[Exercise Library and Machines]] — the library and editors, machine settings, photos and stretch artwork, library sync.
10. [[Calendar and History]] — the calendar, history detail, peek sheet, and what can be edited after the fact.
11. [[Import and Export]] — the backup file and its versions, CSV contracts, the Google Sheet one-tap import.
12. [[Demo Data and Data Safety]] — seeded demo data, Delete Demo Data, the Data Safety Check and each of its repairs.
13. [[Settings]] — every setting, where it is stored and what it affects.
14. [[Design System and Theme]] — colour, type and spacing tokens, the light-only rule, splash and icon, the Figma file.

### Quality and process
15. [[Known Issues and Bug History]] — open and accepted issues, fixed-bug themes from the regression registry, the audit history.
16. [[Testing and Verification]] — the test suite, how to run it, what it cannot cover, the reviewer agents, the regression registry, `splitaudit`.
17. [[Versioning and Releases]] — Semantic Versioning rules, where the number lives, the release push checklist including the Figma `.fig` export.
18. [[Change History]] — derived from git history until `CHANGELOG.md` exists.
19. [[Wiki Maintenance]] — how to edit and republish this wiki, source-of-truth files, the update log, discrepancies found while writing.
