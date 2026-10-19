The app's visual system is small and light-only: one brand green, a handful of status colours, warm neutral surfaces, and system text styles. In code it lives in `Theme.swift`; a static `DesignSystem.html` at the repo root documents an older version of the same palette; the branded splash is drawn by the app over a colour-only launch storyboard. This page lists the tokens as they are in `main` at 61d4b44 (2026-10-19), the asset catalog, the launch/splash mechanism, and the project's design conventions, and records where the HTML and code comments have drifted from the code.

Related pages: [[Settings]], [[Running a Workout]], [[Calendar and History]], [[Exercise Library and Machines]], [[Versioning and Releases]], [[Wiki Maintenance]].

## Theme.swift

`Theme` is "the single source of truth for the app's colors, mirroring DesignSystem.html" (`WorkoutTracker/Views/Theme.swift:5-7`). It contains colour tokens only.

### Colour tokens

| Token | Value | Stated use (`Theme.swift`) |
|---|---|---|
| `accent` | #007840 (0, 0.470, 0.250) | Brand accent; matches `AccentColor.colorset` and the all-complete Finish button (`:17-19`) |
| `timerContainer` | #D1E7DD | Faint container behind the rest countdown reveal (`:22-23`) |
| `stripeA` | #75B798 | Countdown fill / barber-pole stripe; "the timer's own color" (`:24-26`) |
| `stripeB` | #EAEBDD | Pale barber-pole stripe (`:27-28`) |
| `restWash` | #F4FAF7 | Rest ring panel wash (`:31-32`) |
| `restInk` | #0F5132 | Rest ring caption and numerals (`:33-34`) |
| `getReadyBackground` | #E5E5EA | Get-ready countdown panel (`:35-36`) |
| `lightOff` | #C7C7CC | Unlit start light (`:37-38`) |
| `completeSetButton` | = `statusGreen` | "Complete Set" fill (`:41-42`) |
| `completeExerciseButton` | = `statusGreen` | "Complete Exercise / Complete & Next" fill (`:43-45`) |
| `statusGreen` | #198754 | Success / completed (`:48-49`) |
| `statusOrange` | #FD7E14 | Warning / partial (`:50-51`) |
| `statusRed` | #DC3545 | Error / destructive / skipped (`:52-53`) |
| `statusYellow` | #FFC107 | Caution (`:54-55`) |
| `statusBlue` | #0D6EFD | Informational / corrected value (`:56-57`) |
| `statusBlack` | #000000 | Neutral ink (`:58-59`) |
| `neutralBadge` | #3A3A3C | Non-interactive badge fill, e.g. DEFAULT pill; "Green is reserved for things you can tap." (`:60-62`) |
| `launchBackground` | #6E7A3F | Launch-screen brand green; must match `LaunchBackdrop.storyboard` (`:65-68`) |
| `groupedBackground` | #FAF8F2 | App / grouped screen background (`:70-71`) |
| `surface` | #FFFFFF | Card / surface (`:72-73`) |
| `fill` | #F2EEE4 | Unselected chips, inline tokens (`:74-75`) |
| `mutedForeground` | #7A746A | Secondary button fill, subtitles, captions (`:76-78`) |
| `secondaryLabel` | = `mutedForeground` | Alias (`:79-80`) |
| `groupedBackgroundUI` | `UIColor` #FAF8F2 | Appearance proxies (`:82-85`) |

`completeSetButton` and `completeExerciseButton` are defined but referenced by no file outside `Theme.swift` (grep across `Views/` and `Services/`).

### Where the background is applied

At launch `UICollectionView.appearance().backgroundColor` and `UITableView.appearance().backgroundColor` are set to `Theme.groupedBackgroundUI`, so every List and Form sits on the warm off-white while cells stay white (`WorkoutTracker/App/WorkoutTrackerApp.swift:61-64`).

### Type and spacing

There are no type or spacing tokens in code. Views use system text styles inline, for example the exercise name header `.title2.weight(.semibold)` (`WorkoutTracker/Views/SessionExerciseSheet.swift:210`), the peek sheet's `.caption2.weight(.semibold)` uppercase label (`WorkoutTracker/Views/WorkoutPeekSheet.swift:41-44`), and the set badge `.footnote.weight(.bold).monospacedDigit()` (`WorkoutTracker/Views/ExerciseEditorView.swift:1001`). Recurring geometry is also inline: card radius 16 (`WorkoutTracker/Views/CalendarView.swift:266`), peek-sheet top corners 26 (`WorkoutPeekSheet.swift:31`), set badge 26 pt (`ExerciseEditorView.swift:996`). `DesignSystem.html` documents the type scale (below).

### Light only

The palette "is light-only, so the app is locked to Light appearance" (`Theme.swift:9-11`): `INFOPLIST_KEY_UIUserInterfaceStyle: Light` in `project.yml` (with the comment "Theme.swift is light-only, so the app never shows Dark Mode") and in `WorkoutTracker.xcodeproj/project.pbxproj` lines 330 and 363. `WorkoutTrackerTests/SplitAuditFixesTests.swift:232` `testAppIsLockedToLightAppearance` reads the built app's Info.plist to confirm it.

## DesignSystem.html

A static page at the repo root, titled "Sets — Design System". It was regenerated from `Theme.swift`, `WorkoutComponents.swift` and `InCardTimers.swift` on 2026-10-19 (commit dcc1f53) after the first version of this wiki found it had not changed since 2026-06-28 and no longer matched the code; its header and footer now say so and name `Theme.swift` as the source of truth. The README points to it as where the design system "is documented separately". Its sections, in order:

1. **Brand & timer colors**: Accent #007840; Timer container rgba(31,29,26,.08); Barber-pole A #6E7A3F ("Olive stripe… Text on it is black"); Barber-pole B #EAEBDD.
2. **Status & semantic colors**: Green #34C759 (completed), Orange #FF9500 (partial, demo data badge), Red #FF3B30 (missed, skipped, errors), Yellow #FFCC00 (in-progress dot), Blue #007AFF (upcoming scheduled date), Black #000000 (Stop Workout).
3. **Neutrals & backgrounds**: Grouped background #FAF8F2, Card #FFFFFF (radius 16), Fill #F2EEE4, Muted Foreground #7A746A.
4. **Text styles**: Large Title 34 Bold; Title 2 22 Bold; Title 3 20 Semibold mono digits; Headline 17 Semibold (primary buttons, status line); Body 17; Callout 16 (notes); Subheadline 15; Footnote 13; Caption 12; Caption 2 11; Timer clock 36 Bold Rounded mono digits.
5. **Button states**: Complete Set (solid accent, white text); Finish Workout (brand green, all complete); Stop Workout (black, incomplete); View Summary (secondary, muted foreground); Rest countdown (barber-pole, black text).
6. **Timer-state background / Barber-Pole Countdown**: an animated replica of the reveal.
7. **Rest timer — color explorer**: an interactive JavaScript card with colour inputs and presets for trying rest-timer palettes; it states the app "currently uses Muted Foreground #7A746A with white type & status".

The page is reference material; nothing in the app reads it.

## Splash and launch screen

- `LaunchBackdrop.storyboard` is "just a solid brand-green screen with NO image" (`WorkoutTracker/LaunchBackdrop.storyboard:2-16`): one view with background `red 0.4314 green 0.4784 blue 0.2471` sRGB (line 32), which is #6E7A3F, the same value as `Theme.launchBackground`. It is wired by `INFOPLIST_KEY_UILaunchStoryboardName: LaunchBackdrop` (`project.yml`; pbxproj lines 328 and 361).
- The reason is recorded in both files: iOS caches the rendered launch storyboard per app on the device and the cache survives uninstall, Home-screen delete, reboot, build-number bump and renames, so launch artwork in the storyboard goes stale while the simulator looks correct (`WorkoutTracker/Views/SplashView.swift:8-19`; storyboard lines 7-11).
- `SplashView` draws `Theme.launchBackground` with the `LaunchImage` asset (a 2208×2208 square, content measured within x 35.3–64.5 % of the width) scaled `.fill`, clipped, ignoring the safe area and hidden from accessibility (`SplashView.swift:27-47`).
- `WorkoutTrackerApp` shows `SplashView` in a `ZStack` over `RootView`, holds for `SplashTiming.hold` = 900 ms, then fades over `SplashTiming.fade` = 0.35 s; the app is fully built underneath (`WorkoutTrackerApp.swift:20-23`, `:82-94`; `SplashView.swift:49-56`).

## Asset catalog

`WorkoutTracker/Assets.xcassets` contains (listing at 61d4b44):

| Asset | Contents |
|---|---|
| `AccentColor.colorset` | one universal sRGB colour, red 0.000 green 0.470 blue 0.250 (= `Theme.accent`) |
| `AppIcon.appiconset` | `icon.png`, universal iOS 1024×1024 |
| `LaunchImage.imageset` | `launch.png`, universal, used by `SplashView` |
| `.DS_Store` | a stray Finder file, also present |

Build settings name them: `ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon` and `ASSETCATALOG_COMPILER_GLOBAL_ACCENT_COLOR_NAME = AccentColor` (`project.yml`; pbxproj lines 315-316, 348-349). Source artwork sits at the repo root in `images/`: `SetsAppIcon.png`, `SetsLaunchScreen.png`, and the `stretches/` folder described in [[Exercise Library and Machines]].

## Design conventions (project rules)

These are rules the project follows; where the code expresses them, the file is cited.

### Green means actionable

Green is only for actions and for success/pass states; neutral badges and labels use dark gray #3A3A3C.

- `Theme.neutralBadge` is documented as "Non-interactive badge fill… Green is reserved for things you can tap." (`Theme.swift:60-62`).
- The DEFAULT machine pill and the numbered set badges use it; the badge comment reads "Not tappable, so neutral gray rather than green." (`ExerciseEditorView.swift:604-609`, `:1004-1005`). Also used by `WorkoutTracker/Views/InCardTimers.swift:89` and the informational icon in `WorkoutTracker/Views/DataSafetyCheckView.swift:108`.
- Tappable chevrons, pencil menus and "Set as default" are tinted `Theme.accent` (`ExerciseEditorView.swift:599`, `:616`, `:658`, `:676`, `:710`); success states use `Theme.statusGreen` (e.g. `WorkoutHistoryDetailView.swift:78`, `:152`, `:202`; `DataSafetyCheckView.swift:36`).

### Exercise sheet header

The exercise sheet in a workout is titled by the exercise's **type** (Strength / Cardio / Stretching) in secondary gray, as the navigation title and principal toolbar item, and the **exercise name** heads the first section in black (`.primary`), Title 2 semibold, 8 pt above the card; the comment cites the approved Figma frame (`SessionExerciseSheet.swift:127-135`, `:205-216`).

### Figma file and the `.fig` export

- The design file is "Sets – App Screens", Figma fileKey `gZYXjlKrbasKtfgyWKafjr` (project `CLAUDE.md`, "Release push: include the Figma file"). Code comments reference approved frames by name, e.g. "Edit Exercise – v2" (`ExerciseEditorView.swift:172`, `:427`, `:523`), "Rests per exercise type" (`WorkoutTracker/Models/TypeRests.swift:5`), "Settings: timer sounds and stretch auto-advance" (`WorkoutTracker/Views/SettingsView.swift:47`), "Settings: app version caption" (`SettingsView.swift:69`).
- The rule is that each release commit carries a fresh export at `design/Sets-App-Screens.fig`, checked for freshness, size and a `fig-kiwi` or `PK` signature. **At 61d4b44 the path does not exist**: `ls design` reports "No such file or directory" and `git log --all -- design` is empty. No release has been tagged under this rule yet (`MARKETING_VERSION` is still the two-part `1.1`, see [[Versioning and Releases]]), so this is expected rather than a lapse.

## Discrepancies found while writing

> **Updated 2026-10-19.** Most items below were resolved in the repository in commit dcc1f53; the consolidated list on [[Wiki Maintenance]] says which were fixed and which remain open. The `file:line` citations on this page describe main @ 61d4b44; the close-out commit shifted lines in the files it edited.

1. **Status colours differ between `DesignSystem.html` and `Theme.swift`.** HTML: green #34C759, orange #FF9500, red #FF3B30, yellow #FFCC00, blue #007AFF. Code: #198754, #FD7E14, #DC3545, #FFC107, #0D6EFD (`Theme.swift:48-57`). `Theme.swift:6` still says it mirrors the HTML; the HTML has not changed since 2026-06-28 while `Theme.swift` changed on 2026-10-18.
2. **Timer colours differ.** HTML: barber-pole A #6E7A3F (olive), B #EAEBDD, container rgba(31,29,26,.08). Code: `stripeA` #75B798, `stripeB` #EAEBDD, `timerContainer` #D1E7DD (`Theme.swift:22-28`). #6E7A3F is now the launch background. A code comment also still says "solid olive #6E7A3F" next to `Theme.stripeA` (`WorkoutTracker/Views/RestCountdownViews.swift:94`).
3. **Tokens missing from the HTML**: `neutralBadge`, `restWash`, `restInk`, `getReadyBackground`, `lightOff`, `launchBackground`, and the in-card timer section they belong to.
4. **"Complete Set" button**: HTML says "Solid accent"; `Theme.completeSetButton` is `statusGreen` #198754 (`Theme.swift:41-42`), and that token is unused anyway.
5. **Demo badge colour**: HTML says the demo data badge is orange #FF9500. The DEMO capsules in the library and routine lists are `.yellow.opacity(0.3)` (`WorkoutTracker/Views/ExerciseLibraryView.swift:67-71`, `WorkoutTracker/Views/RoutineListView.swift:45-49`); the history detail's "Demo data" label is `Theme.statusOrange` (`WorkoutHistoryDetailView.swift:111-112`). The yellow capsule is also a non-interactive label that does not use `neutralBadge`, so it sits outside the stated green/neutral rule.
6. **Calendar colours** bypass `Theme` entirely: dots and legend use SwiftUI `.green/.orange/.red/.blue/.gray/.yellow` (`CalendarView.swift:182-185`, `:391-396`), while the day-detail labels use `Theme.statusRed/statusBlue` (`:209`).
7. **Naming**: `DesignSystem.html` is titled "Workout App — Design System" / "Workout Tracker"; the shipped display name is "Sets" (`project.yml` `INFOPLIST_KEY_CFBundleDisplayName`).
8. The HTML's "Rest timer — color explorer" says the app "currently uses Muted Foreground #7A746A with white type & status" for the in-progress rest bar; the current in-card rest ring uses `restWash` #F4FAF7, `restInk` #0F5132 and `stripeA` (`InCardTimers.swift:37-61`).
9. `design/Sets-App-Screens.fig` does not exist yet, although the project rule names it as part of every release commit (see above).
