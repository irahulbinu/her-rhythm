# HerRhythm

**Your rhythm, your space.** A local-first women's personal health and emotional wellness application. This project contains a React/Vite frontend, an Express backend and a shared JavaScript cycle/analytics engine. Personal data are stored in separate JSON files, not browser storage or an external database.

## Start on Windows, macOS or Linux

Install Node.js 20.19+ or 22 LTS and npm. Extract the ZIP, open a terminal in the `her-rhythm` folder, and run:

```bash
npm install
npm run setup
npm run dev
```

Open **http://localhost:5173** (or http://127.0.0.1:5173). The Express API listens at http://127.0.0.1:3001. Vite proxies `/api` to the backend. Press Ctrl+C to stop the development processes. The first visit opens onboarding; no health records are created until you enter them. On Windows, you can also double-click `START-WINDOWS.bat` after installing Node.js. The default ports must be free.

For a production-style local run:

```bash
npm install
npm run setup
npm run build
npm start
```

Open http://127.0.0.1:3001. Do not deploy this single-user application publicly. Both servers bind to loopback. If you change `PORT` in `.env`, also change the Vite proxy target when using development mode. `.env` is optional; defaults are built in. `DATA_DIR` can point to a different **private local** absolute directory.

## Main workflows

- **Overview and onboarding:** nickname, age (optional), period history, cycle estimates, goals, sleep/check-in preferences, local time zone and privacy controls. Quick logs for periods, mood, symptoms, events, journal, sleep, water and check-ins.
- **My Cycle:** confirmed start/end dates, ongoing period, flow/spotting and pain; edit/delete records; cycle history, estimate range, estimated ovulation/fertile window, delayed period indication and cycle phase education.
- **Calendar and history:** month/week/day views, selectable layers, actual versus estimated markers, date navigation, historical date detail, combined emotional timeline and linked wellness logs.
- **My Emotions:** multiple timestamped entries per day, emotion/intensity/stress/energy, custom emotions and triggers, timeline, mood changes, anger/irritation context and reflection prompts.
- **Something Happened:** events, emotions before/during/after, people, triggers, resolution, linked moods and later reflections. Journal entries can also link records and be tagged or favorited.
- **Daily wellness:** optional check-in, symptoms, sleep, hydration, meals, self-care, weight, vital signs, medication/intake, existing conditions and appointments. Trackers share reusable forms and real CRUD operations. Weight is hidden from the wellness overview by default but accessible from Settings.
- **Understand Myself / Insights:** actual record counts, logged-day denominators, time-of-day distribution, triggers, symptom and sleep trends, phase comparisons, cycle-day emotional intensity, recovery, and traceable descriptive observations. Monthly report can hide sensitive sections and be printed or exported.
- **I Need a Moment:** 1/3/5-minute breathing timer, grounding exercise, private logging, reminders and follow-up mood entries.
- **Settings:** light/dark, profile/preferences, reminders, optional access password, JSON/CSV export, local backups, import, restore and confirmed reset. Reminders run while the app is open; browser notification delivery requires permission and is not guaranteed with the app closed.

## Optional fictional demo (separate from personal records)

Stop the normal server first, then run `npm run demo`. This launches the same UI with a clearly fictional profile and separate `backend/demo-data/` directory. It does not add records to the personal directory. Stop the demo and run `npm run dev` to return to personal mode. `npm run demo:clear` removes only the fictional demo directory. Do not enter personal data in demo mode. The theme preference can be shared between both modes; records are separate.

## Architecture

```text
her-rhythm/
  package.json             npm workspaces and root scripts
  .env.example             local server settings
  shared/
    schema.js              reusable record / field definitions
    dates.js               calendar and local-time conversion
    cycle.js               period history and prediction calculations
    analytics.js           historical views, search, descriptive analytics
  frontend/
    src/
      components/           responsive layout, record forms, reusable cards
      context/              app state, theme and API-backed refresh
      pages/                trackers, history, insights, privacy, support
      services/api.js       fetch, downloads, CSV quoting
      App.jsx, main.jsx, index.css
  backend/
    src/
      server.js             local server startup
      app.js                Express REST API and validation wiring
      storage.js            serialized JSON writes, backup and restore
      validation.js         fields, record, relationship and import validation
      auth.js               optional scrypt password and cookie sessions
    tests/                  Node test runner, core and HTTP integration
    data/                   created at runtime; never committed
  scripts/                  setup and isolated fictional demo
```

## Data storage

The server creates `backend/data/` if it does not exist. `profile.json`, `settings.json`, `periods.json`, `menstrual-flow.json`, `mood-entries.json`, `emotional-events.json`, `emotional-reflections.json`, `daily-checkins.json`, `symptoms.json`, `journal-entries.json`, `sleep-logs.json`, `hydration-logs.json`, `meal-logs.json`, `activities.json`, `weight-logs.json`, `vital-signs.json`, `medications.json`, `medication-logs.json`, `health-conditions.json`, `appointments.json`, `reminders.json` and `notifications.json` are separate files. `schema.json` stores the format version. `access.json` is created only when a password is set. `backups/` contains backup snapshots. Records have UUIDs and creation/update timestamps. Date/time are local calendar values, and timestamps are stored as ISO UTC instants.

Writes are queued in one process, written to temporary files and atomically renamed. Existing records are not overwritten at startup. Corrupt or unreadable files cause an error rather than silent data loss. Backups/imports are schema-validated before replacement. Multi-file operations create a prior backup and attempt rollback on error; they are **not** database transactions and a machine crash between separate file writes may require manual restoration. Run only one backend process against a data directory. Do not edit active data files externally. Historical cycle context is derived from the current confirmed period history at read time, so corrections update history and analytics instead of persisting stale estimates.

## Cycle and analysis choices

Completed cycle length is the number of calendar days between consecutive confirmed starts. At least three completed cycles use the most recent six lengths. Otherwise a configured usual length is preferred; available limited history is used if no estimate was supplied. No universal 28-day default is imposed. Estimate range uses recent variability with a wider minimum window for limited/irregular history; it is a heuristic range, not a calibrated confidence interval. Estimated ovulation uses 14 days before the estimated next start, with a calendar-only fertile window. These cannot confirm ovulation or reliably prevent pregnancy. Actual period records are never created from predictions. For an open-ended period, only the confirmed start date is counted until an end date is entered; flow and spotting logs remain separate. Overdue or uncertain phases may be unknown. Disable predictions in Settings when inappropriate.

Analytics distinguish no record from a recorded negative/zero. Repeated descriptive associations require minimum logged-day or session coverage, show the supporting dates/records, and do not claim a cause or diagnose conditions. Sleep/hunger/activity metrics reflect what users recorded, not medical measurements or clinician advice.

## API overview

- `GET /api/state`; `GET/PUT /api/profile`; `GET/PUT /api/settings`.
- `GET/POST /api/{collection}`; `GET/PUT/DELETE /api/{collection}/:id` for periods, flow, moods, events, reflections, journal, checkins, symptoms, sleep, hydration, meals, activities, weight, vitals, medications, medication-logs, conditions, appointments, reminders and notifications. Collection GET accepts `from` / `to` calendar dates.
- `/api/cycle/current`, `/prediction`, `/history`, `/context/:date` under the cycle prefix.
- `/api/moods/date/:date`, `/summary`, `/timeline`; `GET/POST /api/events/:id/reflections`.
- `GET /api/calendar`, `/api/history/:date`, `/api/history/search` with filters, and `/api/insights` (also `/emotions`, `/triggers`, `/mood-swings`, `/cycle-correlation`, `/sleep-correlation`, `/self-care`), `/api/reports/monthly?month=YYYY-MM`.
- `/api/data/export`, `/api/data/import`, `/api/data/backup`, `/api/data/backups`, `/api/data/restore`, `/api/data/reset`.
- `/api/auth/status`, `/api/auth/login`, `/api/auth/password`, `/api/auth/logout`.

Destructive delete/restore/import/reset requests require a JSON body with `confirmation: "CONFIRM"`. Import and restore replace all current data after backing it up. Linked optional references are unlinked when a record is deleted; dependent required-link reflections and medication intake records are also removed after user confirmation and backup.

## Privacy and security

- No telemetry, third-party health data APIs, cloud storage or external AI. The theme alone uses localStorage. Fonts use the system stack; no remote fonts or images.
- The backend binds only to localhost, rejects non-local Host headers and unapproved Origins, requires JSON for modifying requests, and does not serve the data folder. React renders text rather than injecting HTML.
- Optional password uses salted scrypt and in-memory, expiring HTTP-only SameSite cookies. Sessions expire/restart with the backend. Access passwords are not included in health exports/backups.
- **Health JSON files and backups are plaintext, not encrypted.** The access password does not protect files from someone with filesystem access. Use operating-system account permissions and disk encryption. Don't put this folder in a synced or publicly accessible directory.
- Reset retains the password and prior backups intentionally. To permanently delete everything, stop the server, remove the data directory and any exported copies, and follow your operating system's deletion guidance. Backups are not silently pruned.
- Browser notifications may reveal content on-screen; enable dashboard hiding to reduce sensitive details. Notifications may not work when the app is closed or suspended.
- This software is for personal tracking, not medical diagnosis, treatment or contraception. Consult a qualified clinician for persistent/severe symptoms.

## Testing and delivery status

```bash
npm test
```

22 dependency-free core tests cover JSON persistence/restart, concurrent writes, CRUD, backup/restore, invalid imports, corrupted files, leap years, local time and DST, regular/irregular cycles, insufficient data, corrections, the multiple-mood acceptance scenario, date search, and evidence-based analytics. An additional Express HTTP integration test runs after npm dependencies are installed; without Express it explicitly skips. The source JSX and JavaScript were syntax-parsed in the build environment. **The npm registry was unreachable during delivery, so installation, Vite production build, HTTP integration and browser rendering were not verified here.** Run `npm install`, `npm test`, `npm run build` and the manual checks below on a machine with npm registry access before relying on it with sensitive personal data.

Manual smoke check: complete onboarding, add four period starts, log an event and two different moods on one date, add sleep/symptoms, navigate to that date, verify the order and cycle context, edit a period, restart, check persisted records, create a backup, restore, test dark mode, mobile layout and password lock. Inspect the build output and browser console. Use fictional demo data for these checks.

Scope: this is an initial broad working-source implementation, with shared tracker and analytics screens rather than 28 independently designed interfaces. It is not independently security-audited, clinically validated, or a production-certified medical product. No encryption at rest, background notification service, calibrated fertility model, or every bespoke statistical analysis from the requirements is claimed. The UI includes the main workflows, record-driven charts and descriptive observations rather than diagnoses or automated emotional forecasts. The app does not perform external uploads.
# her-rhythm
