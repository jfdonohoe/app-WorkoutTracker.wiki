Sets ships as the Xcode target `WorkoutTracker` with bundle id `com.donohoeux.workouttracker`, and is at version `1.1`, build `4`, at `main` @ `61d4b44` (2026-10-19). The rules for choosing the next number, where it is written, and what a release push must include come from `CLAUDE.md` at the repository root, which adopts the user's iOS project standard (`~/.claude/ios-project-standard.md`, §10) as of 2026-10-18. No release has yet been made under those rules: there are no git tags and no `CHANGELOG.md`, so [[Change History]] is still built from the git log.

Everything on this page was read from `CLAUDE.md`, `project.yml` and `WorkoutTracker.xcodeproj/project.pbxproj`; numbers were confirmed with `grep`.

## App identity

All from `project.yml` (the XcodeGen spec, kept in step with the committed project) and confirmed in `project.pbxproj`:

| Setting | Value | Where |
|---|---|---|
| Xcode project / target | `WorkoutTracker` | `project.yml` `name:` and `targets:` |
| Display name | **Sets** | `INFOPLIST_KEY_CFBundleDisplayName: Sets` (`project.yml`; `project.pbxproj:323, :356`) |
| Bundle id | `com.donohoeux.workouttracker` | `PRODUCT_BUNDLE_IDENTIFIER` (`project.yml`; `project.pbxproj:337, :370`) |
| Test bundle id | `com.donohoeux.workouttracker.tests` | `project.yml` `WorkoutTrackerTests` target |
| Bundle id prefix | `com.donohoeux` | `project.yml` `options.bundleIdPrefix` |
| Development team | `5TQCUYQZVA`, automatic signing | `DEVELOPMENT_TEAM`, `CODE_SIGN_STYLE: Automatic` |
| Deployment target | iOS 17.0 | `deploymentTarget: iOS "17.0"`; `IPHONEOS_DEPLOYMENT_TARGET = 17.0` in every configuration |
| Device family | iPhone only | `TARGETED_DEVICE_FAMILY: 1` |
| Orientations | Portrait and portrait upside down | `INFOPLIST_KEY_UISupportedInterfaceOrientations` |
| Appearance | Light only | `INFOPLIST_KEY_UIUserInterfaceStyle: Light`, with the comment "Theme.swift is light-only, so the app never shows Dark Mode" (`project.pbxproj:330, :363`) |
| Launch storyboard | `LaunchBackdrop` (solid colour, no artwork) | `INFOPLIST_KEY_UILaunchStoryboardName` |
| Swift version | 5.0 | `SWIFT_VERSION` |
| Privacy strings | Camera: "Take a photo of an exercise or machine to attach to its definition." Photo library: "Choose an exercise or machine photo from your library." | `INFOPLIST_KEY_NSCameraUsageDescription`, `INFOPLIST_KEY_NSPhotoLibraryUsageDescription` |

`project.yml` is marked "FALLBACK ONLY": the committed `WorkoutTracker.xcodeproj` is what you open, and the spec exists so the project can be regenerated with `xcodegen generate` if it ever fails to open. Its header warns that a regenerated project with a different bundle id installs as a separate app and leaves the user's workout store behind. The drift between the two files was itself a P1 audit finding (O-007), fixed in `727c3ae` and pinned as registry row R-163 ("compare with project.pbxproj"). The Light lock is R-169, pinned by `SplitAuditFixesTests › testAppIsLockedToLightAppearance`.

## Current version

| Setting | Value | `project.yml` | `project.pbxproj` |
|---|---|---|---|
| `MARKETING_VERSION` | `1.1` | line 25 | lines 336, 369, 387, 406 |
| `CURRENT_PROJECT_VERSION` | `4` | line 26 | lines 318, 351, 383, 402 |

The four `project.pbxproj` occurrences are the Debug and Release configurations of the app target and of the test target; those are the "all 4 build configurations" that `CLAUDE.md` refers to. (The project-level Debug and Release configurations at lines 196 and 258 do not set a version.) `project.yml` sets both values once, under `settings.base`, so they apply to both targets.

`CLAUDE.md`: "The current `1.1` becomes three-part (`1.x.0`) at the next release. The first release under this rule creates `CHANGELOG.md` and the first tag. Until then the baseline is the last commit that changed `MARKETING_VERSION`." That baseline commit is `1624f8f` (2026-09-09), the last commit whose diff touches `MARKETING_VERSION` in `project.pbxproj` and `project.yml`; `727c3ae` changed `project.yml` but only to align it with the project (see [[Change History]]).

Confirmed at `61d4b44`: `git tag` prints nothing, and `ls CHANGELOG.md` reports "No such file or directory".

## The versioning rule

From `CLAUDE.md`, "Versioning". Semantic Versioning as set out in §10 of the iOS project standard:

| Kind | Form | Meaning |
|---|---|---|
| Full release | `X.0.0` | major |
| Point release | `x.Y.0` | minor |
| Dot release | `x.y.Z` | patch |

- **Before every release push, TestFlight or App Store build,** run `/ios-version`. It suggests the number from the changes since the last release. The user approves the number before anything changes.
- **Approved numbers** go in all 4 build configurations in `project.pbxproj` *and* in `project.yml`, plus a `CHANGELOG.md` entry and an annotated `vX.Y.Z` tag on the release commit.
- **Device or TestFlight builds of an unchanged version** bump only `CURRENT_PROJECT_VERSION`.

The `/ios-version` skill is described in its own listing as read-only until the number is approved; then it applies the number everywhere it is set, updates `CHANGELOG.md` and tags the release commit. The global `~/.claude/CLAUDE.md` ("iOS Apps") repeats the rule: "Before any release push, TestFlight or App Store build, run the `/ios-version` skill to suggest the version number (full / point / dot, §10). I approve the number before anything is changed."

### What this means in practice

1. Decide the level from the changes since `1624f8f` (full, point or dot). The skill does this; the user approves.
2. Write the same `MARKETING_VERSION` into `project.yml:25` and `project.pbxproj:336, :369, :387, :406`, and the same `CURRENT_PROJECT_VERSION` into `project.yml:26` and `project.pbxproj:318, :351, :383, :402`.
3. Add the `CHANGELOG.md` entry (creating the file on the first release).
4. Commit, with the `.fig` export (next section), and tag the commit `vX.Y.Z` with an annotated tag.
5. For a later device or TestFlight build of the same version, change only `CURRENT_PROJECT_VERSION`.

## Release push: the Figma file

From `CLAUDE.md`, "Release push: include the Figma file". A **full release push to git** is not complete until the commit includes a fresh `.fig` export of the design file.

- **Source:** "Sets – App Screens" (Figma fileKey `gZYXjlKrbasKtfgyWKafjr`).
- **Path in repo:** `design/Sets-App-Screens.fig`. Always the same path, overwritten each release; git history holds the old versions.

At `61d4b44` the `design/` folder does not exist yet; it will be created by the first release under this rule.

### The five steps

1. **Export.** Neither the Figma MCP/plugin API nor the REST API can produce a `.fig`. It comes only from the Figma app's **File → Save local copy…**. Before committing, Claude stops and asks the user to save it to `design/Sets-App-Screens.fig`. No PNG or PDF substitute.
2. **Verify before staging.** The file must exist; have been modified within the last hour; be non-trivial in size; and start with a `.fig` signature (`fig-kiwi`, or `PK` for the zipped format). If any check fails, say so and ask again; never commit a stale or wrong file.
3. **Size check.** Over 50 MB: tell the user before committing (GitHub warns at 50 MB). Over 100 MB: don't commit at all, because GitHub rejects the push; raise Git LFS instead.
4. **Commit it with the release.** Stage the `.fig` in the same release commit, not a separate follow-up, and name it in the commit message (e.g. "Design: Sets-App-Screens.fig exported YYYY-MM-DD"). The same commit carries the approved version number and its CHANGELOG entry, and the `vX.Y.Z` tag goes on it.
5. **Report.** The release summary gives the version and build, the `.fig` file's size and its export time.

Where the design file's pages are and how work is organised in it is on [[Design System and Theme]].

## Before a release build

The project rules and the global iOS rules add checks that are not version numbers:

- **Regression testing.** After any revision from an audit, run full regression testing before calling it done (`~/.claude/CLAUDE.md`, "Subagents and Audits"); in this project that is `regression-reviewer` and a current `_reports/regression-registry.md`. See [[Testing and Verification]].
- **A deep audit before risky work.** `splitaudit 3` is recommended "before risky work such as migrations, releases or big refactors".
- **Device and release checklists** from the iOS project standard are raised "when the project reaches those points" (`~/.claude/CLAUDE.md`, "iOS Apps"). The standard's release checklist item for versioning reads: "Version number suggested by `/ios-version` and approved by John, set in every configuration, entered in CHANGELOG.md, and tagged `vX.Y.Z` (§10)."
- **Launch artwork.** The launch storyboard is colour-only and the splash is drawn in-app by `SplashView`, because iOS caches the rendered launch storyboard per app and the cache survives uninstall and version bumps. Launch artwork is never verified by eye; see the global rule and `~/.claude/ios-splash-standard.md`. This was done in `1624f8f`.
- **Build products on the Mac tell you nothing about what is on the phone.** To verify a device bundle, have the app report its own `Bundle.main` contents and read it with `devicectl … --console`.

## History of the number

Values read from `project.yml` at each commit (`git show <commit>:project.yml`); `git log -G'MARKETING_VERSION'` over `project.yml` and `project.pbxproj` names only `83df330` and `1624f8f` as commits that changed the marketing version.

| Commit | Date | `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` | Note |
|---|---|---|---|
| `83df330` | 2026-06-18 | `1.0` / `1` | Initial commit |
| `cf41e72`, `fcc47f0`, `6b75fb8` | 2026-06-21 to 2026-08-09 | `1.0` / `1` | Unchanged |
| `1624f8f` | 2026-09-09 | `1.1` / `4` | The last commit that changed `MARKETING_VERSION`; the versioning baseline |
| `727c3ae` | 2026-10-18 | `1.1` / `4` | `project.yml` aligned with the project (O-007); its diff touches no version line |
| `61d4b44` | 2026-10-18 | `1.1` / `4` | Current `main` |

The commits themselves are described on [[Change History]].

## Where each rule is written

| Rule | File | Section or line |
|---|---|---|
| Semantic Versioning levels; `/ios-version` before any release build; numbers in 4 configurations plus `project.yml`; `CHANGELOG.md` entry and `vX.Y.Z` tag; `1.1` becomes `1.x.0`; build-only bumps | `CLAUDE.md` (repo root) | "Versioning" |
| `.fig` export in the release commit, the five steps, 50 MB and 100 MB limits | `CLAUDE.md` (repo root) | "Release push: include the Figma file" |
| The standard the project follows, adopted 2026-10-18 | `CLAUDE.md` (repo root) | first paragraph |
| `/ios-version` before any release push, TestFlight or App Store build; device-install and release checklists | `~/.claude/CLAUDE.md` | "iOS Apps" |
| §10 Version numbering (10.1 where the numbers live, 10.2 what sets the level, 10.3 how the suggestion is made); §9 release checklist | `~/.claude/ios-project-standard.md` | §9, §10 |
| Launch storyboard colour-only, splash drawn in-app | `~/.claude/CLAUDE.md`, `~/.claude/ios-splash-standard.md` | "iOS Apps", "Splash screens" |
| The numbers themselves | `project.yml:25-26`; `WorkoutTracker.xcodeproj/project.pbxproj:318, :336, :351, :369, :383, :387, :402, :406` | `MARKETING_VERSION`, `CURRENT_PROJECT_VERSION` |
| App identity (bundle id, team, display name, device family, orientations, Light) | `project.yml` `targets.WorkoutTracker.settings.base` | and the matching `project.pbxproj` lines in the table above |
| Light lock pinned by a test | `WorkoutTrackerTests/SplitAuditFixesTests.swift` | `testAppIsLockedToLightAppearance` (registry R-169) |
| `project.yml` kept equal to the project | `_reports/regression-registry.md` | R-163 |

Files under `~/.claude/` are the user's global rules, outside the repository; the wiki quotes them only where `CLAUDE.md` points at them.

## Related pages

- [[Change History]]: the commit-by-commit record that `CHANGELOG.md` will replace.
- [[Testing and Verification]]: the regression checks a release depends on.
- [[Getting Started]]: opening the project and the simulator it is tested on.
