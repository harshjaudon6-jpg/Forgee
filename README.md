# DAYFORGE — Personal Discipline OS

A single-user, local-first discipline and self-improvement web app. No login, Supabase, subscription, server database, alarms, or push notifications required.

## Deploy
1. Download and extract `DAYFORGE-final.zip`.
2. Upload the `dayforge` folder (or its contents) to a static host such as Netlify, Vercel, or GitHub Pages.
3. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` together at the site root.
4. Open the HTTPS URL on Android Chrome and choose **Install app** / **Add to Home screen**.

## Local use
Open `index.html` in a modern browser for local use. PWA installation and service-worker offline caching require HTTPS or localhost.

## Features
- Responsive dashboard with daily completion and weekly activity
- Three built-in habits plus custom habits
- Custom one-time, daily, weekday and weekly tasks
- Task completion, undo, skip-with-reason and history by date
- Daily planner with top-three priorities
- 90-day challenge calendar and daily reflections
- Statistics, streaks and contribution heatmap
- Fitness logs and body-weight/running entries
- Pomodoro/focus timer and manual study logs
- Morning/night skincare checklists
- Nutrition, meal and water tracking
- Private on-device journal
- Achievements and XP
- Midnight, Snow, AMOLED and Black & Purple themes
- JSON backup/restore and CSV completion export

## Privacy and storage
All information is stored in this browser's local storage. No account, cloud sync, analytics, or external data service is used. Data does not sync between devices. Export a JSON backup regularly. Clearing browser/site data can erase your records.

## Notifications
DAYFORGE intentionally has no alarms, reminders, browser notifications, or push notifications.

## Important
This is a static personal-use app. Keep backups before changing browsers/devices. The app does not provide medical, nutrition, or training advice.


## DAYFORGE 2.0 improvements
- Refined visual styling, clearer mobile task layout, stronger focus states and smoother interactions.
- More robust local data loading and save-error handling.
- Fixed date keys to use local calendar dates consistently.
- Corrected daily, weekday and weekly recurring task scheduling.
- Fixed XP adjustment when a completed task is skipped.
- Focus timer breaks no longer count as study sessions; manual study logs validate duration.
- Saving a challenge reflection no longer automatically marks a day as missed. Added a working challenge restart action.
- Added validation for water goals, nutrition and fitness measurements.


## DAYFORGE brand update (2.2)
The app now uses the Japanese enso / red sun / torii emblem in its header and app icon. An Obsidian Crimson theme has also been added to complement the new black, ivory and crimson identity. Existing themes and local data storage are retained.


## DAYFORGE 2.4 task completion UI
Completed daily tasks now replace the check-in checkbox with a completed mark and status label. An Undo action remains available if a task was checked by mistake.


## DAYFORGE 2.5
The mobile bottom navigation bar now has a transparent background with no blur or opaque panel fill, allowing the page background to show through.


## DAYFORGE 3.0 — usability and performance update
- Refined responsive spacing, touch targets, focus visibility and reduced-motion behavior.
- Added task search and status filters to the Daily Planner.
- Improved focus timer pause/resume and preset switching behavior.
- Improved backup restore validation and nested-state normalization.
- Corrected challenge day display before the configured start date.
- Preserved local-first storage, existing data key, themes, and transparent mobile navigation.


## DAYFORGE 3.1 — Professional UI release
- Reworked visual hierarchy, typography, spacing, navigation and component styling.
- Added a dashboard welcome panel with quick links to the planner, focus timer and fitness log.
- Refined mobile navigation while preserving its transparent background.
- Updated new-install default theme to Obsidian Crimson to align with the DAYFORGE Japanese red-sun identity.
- Existing installations retain their selected theme and local data.
- Updated PWA metadata and service-worker cache version.


## DAYFORGE 3.2 — mobile layout hotfix
- Fixed mobile viewport and content width constraints.
- Forced dashboard cards and the welcome panel to use the full available screen width.
- Restored the intended two-column stat cards and single-column dashboard layout on narrow screens.
- Updated service-worker cache to v32.
