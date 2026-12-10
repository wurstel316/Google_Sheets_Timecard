# Google Sheets Timecard

A Google Apps Script timekeeping and payroll application backed by Google Sheets. It supports employee clock-in/out, schedules, administrative time-entry review, payroll previews and exports, and California/AWS overtime rules.

## Main Features

- Employee clock-in/out with note prompts, missed-time entry, and recent-entry history
- Schedule and work-week configuration persisted in the `Schedule` sheet
- Admin review with verify, edit, delete, restore, and drill-down workflows
- Payroll preview and CSV export with permission-gated actions
- California daily and weekly overtime, plus AWS daily-threshold support
- Responsive, modal-based employee and administrator interfaces
- Test-environment data synchronization and reset tooling

## Repository Layout

- `src/Code.js` — server-side Apps Script logic, data access, payroll, permissions, and web-app entry point
- `src/UserInterface.js` — employee/admin host UI, actions, and modal orchestration
- `src/ScheduleHTML.html` — schedule and AWS configuration interface
- `src/*HTML.html` — focused employee and admin modal interfaces
- `src/DataMigration.js` — idempotent migration support for older sheet schemas
- `src/TestEnviromentReset.js` — test-sheet reset workflow
- `test data sheet.csv` — test fixture source; `src/TestDataSheetCsv.js` is generated from it
- `CHANGELOG.md` — release history and unreleased change log

## Sheet Model

The active application uses these sheets:

- `DataEntry` — current time entries
- `Archive` — historical and archived entries
- `AdminUsers` — administrator emails and comma-separated permissions
- `Schedule` — schedule roster and AWS state in `schedule_state_json`

Permission values are `edit`, `verify`, `payroll`, and `export`. The legacy `admin` value does not implicitly grant those permissions.

## Local Setup

1. Install dependencies:

   ```sh
   npm install
   ```

2. Authenticate clasp:

   ```sh
   npm run login
   ```

3. Check the active environment:

   ```sh
   npm run env:status
   ```

The repository keeps separate test and live clasp configuration files. Agents must not run live environment or release commands.

## Development and Test Deployment

Review the branch before testing:

```sh
npm run release:status
```

For the supported automated test deployment:

```sh
npm run push:test
```

This command bumps the push build, regenerates the Apps Script test-data source, switches to the test environment, and pushes/deploys to the test Apps Script project.

## Live Releases

Live releases are human-only operations and require an explicit confirmation gate:

```sh
CONFIRM_LIVE=YES npm run release:patch
CONFIRM_LIVE=YES npm run release:minor
CONFIRM_LIVE=YES npm run release:major
```

The release scripts create the version commit and tag, update the changelog, push Git history first, and then deploy to the live Apps Script environment. Do not run a live command to validate ordinary development work.

## Contribution and Changelog Rules

- Keep changes focused and preserve the existing Apps Script-only architecture.
- Prefer `Entry ID` lookups when mutating records.
- Enforce permissions on the server with `hasPermission()` and gate corresponding UI controls.
- Update `CHANGELOG.md` under `Unreleased` for non-trivial changes, including the change, reason, files, and validation.
- Run the smallest relevant validation and avoid committing generated or local environment artifacts.
