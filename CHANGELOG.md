# Changelog

All notable changes to this project are documented in this file.

This format follows Keep a Changelog and Semantic Versioning principles.

## [Unreleased]

### Added
- _None yet._

### Changed
- Summary: Reworked the repository README into current project documentation and consolidated the release branch for promotion to `main`.
- Why: The previous README described only the release scripts and did not explain the application architecture, sheet model, permissions, or supported development workflow; `main` also remained on an unrelated legacy project layout.
- Files: README.md, src/TestDataSheetCsv.js
- Validation: Confirmed the documented scripts and project paths against package.json and the tracked source tree, passed `node --check` for all root `.mjs` and `src/*.js` files, and regenerated the test-data source before confirming an exact CSV match.

### Fixed
- _None yet._

### Removed
- Summary: Removed obsolete UI design mockups, a copied clasp manual, an empty tracked file, and an unused workspace configuration from the maintained release tree.
- Why: These artifacts were not referenced by production code or release tooling and made the release branch harder to navigate; the chosen UI is already represented by the production source.
- Files: ClaspAPIMarkdown.txt, node, mockups/, src/google-sheet-timeclock.code-workspace
- Validation: Searched tracked source and workflow references before deletion, verified the remaining test-data and migration tooling are still referenced and retained, and passed `git diff --check`.

## [2.5.0] - 2026-11-17

### Added
- _None yet._

### Changed
- Summary: Replaced the admin "Today at a glance" lane chips with a compact timeline overlay that highlights name backgrounds for in/expected/missing states and removes per-row status pills.
- Why: Admins needed a fast at-a-glance view under the clock area showing who is expected now, who is currently in, and who is missing without opening detailed admin workflows.
- Files: src/UserInterface.js
- Validation: Verified timeline render path now uses on-duty schedule segments plus current/closed punches, tokenized dayboard CSS variables for light/dark + mobile layout, and script syntax check passes with `node --check src/UserInterface.js`.
- Summary: Extended timeline expected overlays to include backup and lunch schedule segments in addition to on-duty segments.
- Why: Admins need the timeline to show all expected schedule windows (on-duty, backup, and lunch) even when only on-duty drives expected-now/missing-now status checks.
- Files: src/UserInterface.js
- Validation: Updated timeline segment parsing and rendering to map O/B/L statuses into distinct overlay colors while keeping expected-now and missing-now logic tied to on-duty ranges; verified script syntax with `node --check src/UserInterface.js`.
- Summary: Split each dayboard row into dual rails so expected schedule overlays and actual punches no longer obscure each other.
- Why: A single overlaid rail reduced readability because completed/open punch bars could hide expected windows, making fast visual comparisons harder.
- Files: src/UserInterface.js
- Validation: Refactored row markup/CSS into separate expected and actual rails with a shared now-line and missing marker, then verified script syntax with `node --check src/UserInterface.js`.
- Summary: Updated the dayboard timeline container to auto-size to its content so the panel itself no longer requires internal horizontal or vertical scrolling.
- Why: Admins requested a resize-to-fit dayboard presentation instead of nested scroll regions inside the "Today at a glance" card.
- Files: src/UserInterface.js
- Validation: Removed dayboard wrap max-height clipping and internal overflow scrolling, set timeline board width to fit container without a forced minimum, and verified script syntax with `node --check src/UserInterface.js`.

### Fixed
- _None yet._

### Removed
- _None yet._

## [2.4.3] - 2026-10-13

### Added
- _None yet._

### Changed
- Summary: Added clickable longest/shortest day drilldown in Employee Attendance Overview to reveal the underlying raw time-entry rows.
- Why: Admins need a direct way to inspect the raw records behind summary extrema without leaving the report view.
- Files: src/Code.js
- Validation: Confirmed attendance report payload now includes ISO day keys for longest/shortest matching, clickable cells render in the attendance table, and drilldown rows are filtered from cached records by exact employee + ISO day and shown in an inline detail panel.

### Fixed
- Summary: Excluded deleted Archive rows from report bootstrap data so Employee Attendance Overview and day drilldown no longer count deleted punches.
- Why: Attendance totals and longest/shortest day drilldowns could include archived rows flagged as deleted, inflating hours with records that should remain hidden.
- Files: src/Code.js
- Validation: Added archive deleted-row filtering in `getReportBootstrapData()` using the same sheet-boolean normalization logic as DataEntry filtering; verified script syntax with `node --check src/Code.js`.

### Removed
- _None yet._

## [2.4.2] - 2026-10-13

### Added
- _None yet._

### Changed
- _None yet._

### Fixed
- Summary: Fixed deleted-row filtering in report aggregation so rows marked as string `TRUE` / `FALSE` in Google Sheets are treated consistently with real booleans.
- Why: The deleted-row guard used strict `=== true` checks, which failed when Sheets returned string values, allowing deleted entries to leak into attendance and daily-summary totals.
- Files: src/Code.js
- Validation: Reproduced the defect with a `TRUE` string value and verified the report filter now recognizes it via the shared boolean-normalization helper before aggregation.

### Removed
- _None yet._

## [2.4.1] - 2026-09-30

### Changed
- No documented changes were recorded in Unreleased before this release.

## [2.4.0] - 2026-09-30

### Added
- _None yet._

### Changed
- Summary: Added always-on Add Missed Time trace logs in parent host flow and expanded iframe close diagnostics.
- Why: Modal-level logs showed valid payload creation on `Use Entry`, but parent flow visibility was still gated by debug mode, making null/cancel branch root-cause analysis difficult.
- Files: src/UserInterface.js, src/AddMissedTimeModalHTML.html
- Validation: Added non-gated `[TimeCard][AddMissedTime][TRACE]` events for open/resolve/cancel/error and employee caller branches, plus explicit scalar fields in `closeModalWithValue` logs; confirmed diagnostics report no file errors in touched files.

### Fixed
- Summary: Prevented false "Add missed time cancelled by user." outcomes when `Use Entry` is clicked but the shared modal unexpectedly resolves with null.
- Why: A submit-intent race can look like a user cancel to callers, which hides the real failure mode and confuses admins/employees.
- Files: src/UserInterface.js, src/AddMissedTimeModalHTML.html
- Validation: Added host-side submit-intent tracking via `onAddMissedTimeSubmit(...)`, null-after-submit guard with explicit error, and detailed debug trace logs across iframe open/cancel/submit/resolve paths; confirmed diagnostics report no file errors in touched files.

- Summary: Fixed admin shared Add Missed Time submit race by disabling iframe host-close-on-submit and guarding host null-resolution after recent submit intent.
- Why: Admin flow passed `closeHostOnSubmit: true`, which could call host close immediately after submit and clear the active resolver before payload delivery reached the parent handler.
- Files: src/AdminModalHTML.html, src/UserInterface.js
- Validation: Set admin modal options to `closeHostOnSubmit: false`, added host close trace + submit-intent null-resolution skip, and instrumented stale resolver exits; confirmed diagnostics report no file errors in touched files.

### Removed
- _None yet._

## [2.3.0] - 2026-09-29

### Changed
- Summary: Updated AWS settings dialog loading to keep deleted schedule data out of memory by default, only hydrating deleted employees when they have punch history and are not in the active schedule, and auto-adding truly unknown punched employees to active schedule state.
- Why: Reduces unnecessary deleted-roster loading for payroll AWS configuration while preserving edge-case visibility for deleted users with punches and ensuring new punched users are represented in live schedule data.
- Files: src/Code.js
- Validation: Refactored `fetchAWSConfigForDialog()` to read active schedule first, derive punch-backed non-active emails from `DataEntry` only using valid clock-in rows (instead of email-only presence), lazy-load deleted roster only when needed, include only matching deleted records in returned AWS config, and persist newly discovered non-deleted users into active schedule via existing append/save helpers.

- Summary: Updated Add Holiday Pay to use a flat default of 8 hours per selected holiday and added per-employee holiday-hour override inputs.
- Why: Holiday pay assignment should no longer depend on AWS vs CA for default hours, while still letting admins set custom holiday hours per employee when needed.
- Files: src/UserInterface.js
- Validation: Replaced AWS-dependent holiday increment logic with per-employee configurable hours (default 8), added row-level `Hours / Holiday` numeric inputs in the holiday matrix, updated preview recompute paths to apply the new override map, and confirmed diagnostics report no file errors in touched files.

- Summary: Extended Admin Timeline auto-collapse to fold employee rows when every rendered day is fully verified, and added a green verified check marker next to qualifying employee names.
- Why: Auto-collapse previously only applied at the day level; admins requested matching behavior at the user row level plus a clear visual signal when all visible days for that employee are verified.
- Files: src/AdminModalHTML.html
- Validation: Updated user collapse resolution to prioritize manual user overrides and otherwise auto-collapse only when all rendered days are fully verified, then added a user-level verified indicator in the employee header; confirmed diagnostics report no file errors in the touched file.

- Summary: Added day-level sick/vacation header styling in Admin Timeline so collapsed days still surface non-worked status at a glance.
- Why: When a day section is collapsed, row-level type styling is hidden, so admins still need a visible status cue from the day header.
- Files: src/AdminModalHTML.html
- Validation: Added day header type classification from non-deleted day rows and mapped `type-sick` / `type-vacation` classes onto `.day-head` with matching accent surfaces; confirmed diagnostics report no file errors in the touched file.

- Summary: Simplified Admin Timeline sync-pill rendering so `No sync-scored punches` is always styled as `no-data` via a direct render-time class binding.
- Why: This keeps that exact message visually static and removes extra summary-class branching, while still allowing light/dark theme colors to apply normally.
- Files: src/AdminModalHTML.html
- Validation: Removed the temporary `userSummary(...)` zero-scored class override and bound render class with `summaryText.indexOf('No sync-scored punches') === 0 ? 'sync-pill no-data' : ...`; confirmed diagnostics report no file errors in the touched file.

- Summary: Tightened Admin Timeline day-row density and note/timeline spacing, and added a subtle day-row indent under each employee header.
- Why: Day sections had extra vertical whitespace and weak visual separation from employee headers, which reduced scan speed in dense admin review flows.
- Files: src/AdminModalHTML.html
- Validation: Reduced day header/body vertical padding and inter-block gaps, compacted note tile spacing, and introduced slight day-row inset styling; confirmed diagnostics report no file errors in the touched file.

- Summary: Generalized AGENTS modal guidance from DateTimePicker-specific instructions into reusable architecture rules for all desktop/mobile modals.
- Why: Team guidance should apply project-wide across modal types, with DateTimePicker kept as a reference implementation instead of a one-off policy block.
- Files: AGENTS.md
- Validation: Replaced the DateTimePicker-only modal guidance section with a generic modal architecture standard covering host/child contracts, sizing/clamp strategy, typography scaling, mobile ergonomics, and unified action/close behavior.

- Summary: Centralized host modal stack ordering into one sorted configuration and reused it for z-index assignments plus modal scroll-lock visibility checks.
- Why: Modal layer values and tracked modal IDs were previously hardcoded in separate places, making stack maintenance error-prone when adding or reordering modals.
- Files: src/UserInterface.js
- Validation: Added a single sorted `HOST_MODAL_STACK` source of truth, derived z-index values and modal ID list from it, wired existing CSS z-index rules to the derived map, updated `updateDatePickerModalScrollLock()` to use the shared modal list, and confirmed diagnostics report no file errors.

- Summary: Corrected modal stack order for payroll child overlays and applied z-index values for every host modal ID directly from the centralized stack.
- Why: AWS and Holiday overlays can open from Payroll Preview and must always layer above it; relying on partial per-ID CSS assignments left some configured modal levels unapplied.
- Files: src/UserInterface.js
- Validation: Reordered `HOST_MODAL_STACK` levels (`...preview < holiday < aws < dateTimePicker`), added generated `HOST_MODAL_LAYER_CSS` from the stack so all modal IDs receive their configured z-index automatically, and confirmed diagnostics report no file errors.

- Summary: Removed the remaining host-level X close button from the Date Time picker modal wrapper so the picker closes only through in-modal actions.
- Why: The top-right X still appeared because it was coming from the parent host modal layer, not the picker iframe content.
- Files: src/UserInterface.js
- Validation: Deleted the `#dateTimePickerModal` host close button markup while keeping iframe sizing/layout intact; confirmed diagnostics report no file errors.

- Summary: Locked Date Time picker month/year heading to a single row in the calendar header with overflow-safe truncation.
- Why: Longer month names could wrap and break the calendar header layout at high scale, reducing readability and alignment.
- Files: src/DateTimePickerModal.html
- Validation: Made month title a centered flex item with `white-space: nowrap`, `overflow: hidden`, and `text-overflow: ellipsis`, and pinned nav buttons to non-shrinking flex items; confirmed diagnostics report no file errors.

- Summary: Removed the Date Time picker header X-close control, switched the primary footer action label to Apply, enlarged footer action buttons, and centered the time readout above the clock consistently in both 12h and 24h modes.
- Why: Requested simplification to close via footer actions only, clearer primary-action wording, larger touch targets, and stronger visual centering when AM/PM is hidden in 24h mode.
- Files: src/DateTimePickerModal.html
- Validation: Removed inline close button markup/styles/listener, updated primary button text to Apply, increased footer button height/padding, changed hidden AM/PM state to `display:none` so it no longer offsets centering, and confirmed diagnostics report no file errors.

- Summary: Rebalanced Date Time picker secondary typography and increased base text sizing by another 10%, plus tightened close-button geometry so the X sits cleanly inside the modal header.
- Why: After prior text scale increases, smaller labels/buttons were visually out of balance and the close control needed better inset/size tuning at high scale.
- Files: src/DateTimePickerModal.html
- Validation: Raised picker text baseline mapping from 1.5x to 1.65x, increased mode/status/month/day-of-week/AM-PM/footer button text scales, and adjusted close button size/offset plus header right padding to keep the control fully contained; confirmed diagnostics report no file errors.

- Summary: Increased Date Time picker text baseline so 100% UI scale now renders picker typography at 150% of the previous baseline.
- Why: Even at high scale the calendar/clock text was still visually undersized relative to the desired readability target, so the picker needs a stronger base typography anchor.
- Files: src/DateTimePickerModal.html
- Validation: Updated picker text scale mapping to apply a 1.5x multiplier at 100% (with expanded upper cap), and confirmed diagnostics report no file errors.

- Summary: Increased mobile Date Time picker calendar-day and clock numeral text emphasis to better match the large time readout at high UI scale, and widened clock ring spacing to keep enlarged numerals legible.
- Why: At 240% scale the calendar/clock text still looked undersized compared with the highlighted `08:00` readout, reducing readability and tap confidence.
- Files: src/DateTimePickerModal.html
- Validation: Added shared mobile emphasis scaling for day cells and clock numerals, increased mobile numeral hit-size dimensions, introduced runtime emphasis tuning from available clock size, adjusted mobile clock radii for enlarged labels, and confirmed diagnostics report no file errors.

- Summary: Rebalanced mobile Date Time picker geometry so calendar and clock each consume a full half-height region, with larger day/time controls and dynamic pane sizing for better tapability at high UI scales.
- Why: The prior mobile layout packed both panes at intrinsic height near the top, leaving large unused space and making calendar/clock controls look undersized relative to the header.
- Files: src/DateTimePickerModal.html
- Validation: Switched mobile picker grid rows from `auto/auto` to `1fr/1fr`, added dedicated `calendar-pane` and `clock-pane` layout tracks, introduced runtime `--mobile-day-height` and `--mobile-clock-size` sizing based on pane dimensions, increased mobile time readout/icon sizing, and confirmed diagnostics report no file errors.

- Summary: Hardened Date Time picker scale propagation by syncing all scale aliases and disabled mobile fit text downscaling so high UI scale applies consistently across header and picker body.
- Why: Reports showed header text appearing scaled while calendar/time text looked undersized, which can happen when a payload reads a different scale alias or when mobile fit shrinks body text.
- Files: src/UserInterface.js, src/DateTimePickerModal.html
- Validation: Synced `uiScalePercent`, `scalePercent`, and `pickerScalePercent` before picker open, set mobile fit `--mobile-text-fit-scale` to fixed `1`, and confirmed diagnostics report no file errors.

- Summary: Fixed Date Time picker 240% text scaling mismatch by applying picker text scale in mobile-specific day/time font overrides and raising picker text-scale ceiling to match app UI scale.
- Why: In mobile layout, two override rules bypassed `--picker-text-scale`, so calendar day labels and time boxes stayed comparatively small even when header text appeared scaled.
- Files: src/DateTimePickerModal.html
- Validation: Updated mobile `.day-btn` and `.time-box` font formulas to include `--picker-text-scale`, increased picker scale clamp from 200 to 240 for text scaling, and confirmed diagnostics report no file errors.

- Summary: Reworked Date Time picker sizing to cap host/frame footprint at viewport-safe limits and switched mobile fitting to a text-first geometry strategy.
- Why: At high UI scales the picker could exceed viewport height/width or over-shrink text while leaving unused space, making host-open behavior less clean than standalone picker load.
- Files: src/UserInterface.js, src/DateTimePickerModal.html
- Validation: Added host-side width/height clamp math with dvh-aware mobile bounds, changed picker shell to contained scrolling for overflow states, reduced geometry growth ceiling while preserving stronger text scale, and confirmed diagnostics report no new file errors.

- Summary: Polished the final Admin Timeline density pass by tightening the entry header-to-note gap and moving the timeline dots/line upward by about 20% while keeping the same track height.
- Why: The compact admin view still had a little too much vertical whitespace between the entry summary row and the first note block, and the timing markers sat a bit too low for the denser layout.
- Files: src/AdminModalHTML.html
- Validation: Reduced the header-to-note spacing from 8px to 4px and shifted the dot/line anchor positions from 12/18px to 10/15px without changing the track height; checked diagnostics for the touched file and confirmed no syntax issues.

- Summary: Compressed the Admin Timeline track to roughly half its previous height so each day uses less vertical space while preserving the same visual rhythm and controls.
- Why: The timeline card was leaving large unused vertical gaps, making day rows feel taller than necessary and consuming extra screen space during admin review.
- Files: src/AdminModalHTML.html
- Validation: Reduced the schedule track height and re-centered the dot/line positions for the compact layout; checked file diagnostics for the touched source file and confirmed no syntax issues.

- Summary: Raised the payroll preview, schedule tool, and more reports modal layers above the Admin Timeline while preserving the higher date-picker stack order.
- Why: The schedule tool, payroll report, and more reports panel were rendering beneath the timeline modal, making them appear hidden or clipped when opened on top of the admin view.
- Files: src/UserInterface.js
- Validation: Updated the modal stacking order so `#moreReportsModal`, `#scheduleToolModal`, and `#adminHtmlPreviewModal` sit above `#adminModalHtmlModal` but below the dedicated date-time picker overlays, and confirmed there are no file diagnostics in the touched source file.

- Summary: Removed the duplicated pay-period banner from the Admin Timeline modal and kept the single header label as the source of truth.
- Why: The same active pay-period text was being rendered twice in the modal, creating redundant UI noise without adding clarity.
- Files: src/AdminModalHTML.html
- Validation: Removed the duplicate banner markup and the redundant banner population logic while preserving the existing top header text; confirmed diagnostics report no file errors in the touched file.

- Summary: Implemented unique sick and vacation rendering in the live Admin Timeline using the approved B2 palette direction.
- Why: Non-worked entry types were present in data but visually blended with worked rows, making type-specific review slower than the legacy behavior.
- Files: src/AdminModalHTML.html
- Validation: Added entry-type design tokens and type-aware classes for timeline markers, entry note containers, and type tags; normalized render-time entry type handling to `worked|vacation|sick`; confirmed diagnostics report no file errors in the touched file.

- Summary: Updated the B2 timeline overlay mockup to preview unique vacation and sick entry styling using the modern timeline palette.
- Why: Provides a fast visual checkpoint for type-specific color/style direction before applying the same treatment to the live Admin Timeline implementation.
- Files: mockups/option-b2-timeline-overlay.html
- Validation: Added type-aware render classes and sample entry types, introduced dedicated vacation/sick tokens for cards, punches, notes, and badges, and confirmed diagnostics report no file errors in the touched mockup file.

- Summary: Made Admin Timeline delete/restore hold actions close the Edit Times modal immediately using optimistic-close behavior.
- Why: The modal visually appeared to wait on server round-trip before closing, which made delete/restore feel delayed.
- Files: src/AdminModalHTML.html
- Validation: Wired delete and restore hold actions to `saveRowUpdate(...)` with `closeModalOptimistically: true`, keeping existing rollback/error handling; confirmed diagnostics report no file errors in touched files.

- Summary: Made deleted entries visually dominant in Admin Timeline by forcing deleted timeline marker colors and applying deleted styling to attached notes.
- Why: When Show deleted was enabled, deleted rows could still resemble normal sync states, making historical deleted punches and their notes easy to miss.
- Files: src/AdminModalHTML.html
- Validation: Added deleted design tokens, forced deleted dot class precedence over warn/bad/open classes in timeline rendering, applied stronger deleted connector styling, and added deleted styles for entry note groups/pills/note cards/text; confirmed diagnostics report no file errors in the touched file.

- Summary: Removed non-working in-app refresh buttons from the main user surface and centered the remaining status/idle-lock text presentation.
- Why: Manual browser refresh is the preferred fallback, and removing unreliable in-app refresh controls reduces user confusion.
- Files: src/UserInterface.js
- Validation: Removed the status refresh icon button and idle-lock refresh action button markup, then centered status pill and idle-lock title/message/action alignment to preserve balanced layout.

- Summary: Fixed idle soft-refresh so it no longer resets the 30-minute lock timer, and added host/iframe refresh hooks to keep Admin Timeline and Schedule Tool modal data fresh safely while open.
- Why: Background refresh was incorrectly treated as user activity, extending lock time indefinitely, and iframe modals needed explicit host orchestration to refresh safely without clobbering unsaved edits.
- Files: src/UserInterface.js, src/AdminModalHTML.html, src/ScheduleHTML.html
- Validation: Removed soft-refresh write to `lastUserActivityAtMs`, marked idle refresh cycle completion without activity reset, added iframe APIs (`refreshFromHost`, `hasUnsavedHostSensitiveState`) plus host-triggered refresh calls for visible admin/schedule modals, and relayed iframe user activity back to parent idle tracking.

- Summary: Added an optional raw-times pill to the Admin Timeline entry header so the Show raw times toggle displays raw clock-in/out alongside the effective times.
- Why: Admins need a quick comparison between edited/effective times and the original raw punches without leaving the notes area.
- Files: src/AdminModalHTML.html
- Validation: Wired the Show raw times toggle into the entry note header render path, added a second pill with raw clock-in/out formatting, and confirmed the edit remains localized to the admin timeline view.

- Summary: Removed the visible legacy admin-mode switch from both admin surfaces and made the timeline admin view the default.
- Why: The legacy switch was no longer part of the desired user flow, and the timeline modal should be the primary admin experience while still allowing an automatic fallback if the modern modal fails to load.
- Files: src/AdminModalHTML.html, src/UserInterface.js
- Validation: Removed the admin-modal legacy button and the parent UI toggle, forced timeline mode during admin UI initialization, and kept a non-user-facing fallback to the legacy view if the timeline modal load fails.

- Summary: Improved Admin Timeline summary-pill readability for unknown-only states and changed Open status timeline visuals to green.
- Why: The `0/0 punches in sync | +N unknown` state was low-contrast and hard to read, and Open status needed a clearer positive/in-progress visual distinction.
- Files: src/AdminModalHTML.html
- Validation: Tuned `sync-pill.warn` and `sync-pill.no-data` contrast on the employee header surface, changed Open dot/line and legend swatch to green, switched unknown-only zero-scored summaries to `no-data`, updated zero-scored summary text to `No sync-scored punches`, and confirmed diagnostics report no file errors in the touched file.

- Summary: Refined Admin Timeline status semantics so warning and sync states are thresholded distinctly and non-timing states are separated.
- Why: Warning previously mixed timing drift with missing-context fallbacks, which made sync colors ambiguous for admins reviewing entries.
- Files: src/AdminModalHTML.html
- Validation: Added deterministic threshold logic (`ok <=15`, `warn 16-30`, `bad >30`), introduced render-priority state mapping for `saving/open/unknown/deleted`, updated legend copy to match runtime behavior, adjusted summary badge handling to include `no-data` and contextual suffix counts, and confirmed diagnostics report no file errors in the touched file.

- Summary: Added a concrete admin sync-status refinement plan and updated the timeline overlay mockup to render all proposed status states with deterministic threshold logic.
- Why: Captures the implementation contract in-repo and provides a practical visual testbed for distinguishing warning versus out-of-sync states plus non-timing states.
- Files: mockups/admin-sync-status-refinement-plan.md, mockups/option-b2-timeline-overlay.html
- Validation: Added a documented status contract (priority order, thresholds, summary rules, and tooltip semantics), implemented mock classification helpers with non-overlapping bands (ok <=15, warn 16-30, bad >30), expanded sample data to include ok/warn/bad/unknown/open/saving/deleted/no-data cases, and confirmed diagnostics report no file errors in touched files.

- Summary: Merged Admin Timeline Edit Times note-save into Apply, removed the separate Save Note button, and moved delete/restore to the far-right action slot.
- Why: Reduces action clutter in the edit modal and makes the primary edit workflow a single Apply action while keeping destructive controls visually separated.
- Files: src/AdminModalHTML.html
- Validation: Removed `editAddNoteBtn` markup/handler, updated Apply logic to save note-only changes and time+note changes (with required note validation for time edits), and aligned `.edit-hold-action-btn` to the far right of modal actions; diagnostics report no file errors in the touched file.

- Summary: Required a note for Admin Timeline time edits and auto-appended the existing audit note format client-side, while making edit-note updates render optimistically inside the open Edit Times modal.
- Why: Time edits needed explicit operator context in the same flow used elsewhere, and admins needed immediate visual note feedback before the server response.
- Files: src/AdminModalHTML.html
- Validation: Added client helpers matching legacy audit-note format (`Time edited by {user} at HH:mm MM/dd/yyyy`), enforced note-required only when time values actually change, passed `clientAppendedTimeEditNote` to prevent duplicate server append, and synced `editNotesList` on optimistic update and rollback; diagnostics report no file errors in the touched file.

- Summary: Made Admin Timeline Edit Times Apply close the modal immediately on click using optimistic close behavior.
- Why: Apply still felt delayed because modal close happened only after server success; optimistic close makes the interaction feel instant while save continues in background.
- Files: src/AdminModalHTML.html
- Validation: Extended `saveRowUpdate(...)` with optional `closeModalOptimistically` handling, wired Edit Apply to pass that option, retained rollback/error status handling, and confirmed diagnostics report no file errors in the touched file.

- Summary: Made Admin Timeline Add Missed Time close immediately on shared-modal submit and recompute edited row timeline sync color/hours through one unified derived-state helper.
- Why: Add Missed Time felt delayed because the host modal stayed open during submit flow, and timeline status color could remain stale after time edits until a full refresh.
- Files: src/AdminModalHTML.html
- Validation: Switched shared modal option `closeHostOnSubmit` to true, added `recomputeEntryDerivedState(...)` to recompute `status` via `evaluateSync(...)` and recalc hours on optimistic row edits, applied rollback coverage for status/hours, and confirmed diagnostics report no file errors in the touched file.

- Summary: Reworked Admin Timeline day notes to render one notes group per entry row with a single add-note button in each entry header.
- Why: Aligns the live admin experience with the approved V3 grouped-notes interaction so notes stay visually tied to their specific entry while preserving existing add/save/cancel behavior.
- Files: src/AdminModalHTML.html
- Validation: Updated `renderRowsList(...)` to group notes by row, moved add-note trigger to entry-group headers, preserved `openInlineNoteComposer(...)` and `saveInlineNoteComposer(...)` flows, and confirmed diagnostics report no file errors in the touched file.

- Summary: Reset Admin Timeline manual collapse overrides when Auto-collapse is cycled off and back on.
- Why: Users needed a quick way to return to pure auto-collapse behavior after manually expanding/collapsing employees or days.
- Files: src/AdminModalHTML.html
- Validation: Added cycle-aware auto-collapse listener state so disabling arms a reset and re-enabling clears stored manual user/day collapse preferences before render.

- Summary: Made Admin Timeline collapse behavior respect manual employee/day expand-collapse choices over auto-collapse defaults.
- Why: Auto-collapse correctly folded verified days, but manual expand/collapse choices were being lost on re-render because collapsed state was rebuilt from scratch.
- Files: src/AdminModalHTML.html
- Validation: Added persistent collapse preference maps keyed by employee/day, applied auto-collapse only when no manual day preference exists, and wired toggle handlers to store manual overrides before re-render.

- Summary: Updated the Admin Timeline so open punches draw from clock-in to the current time and added a timeline legend in the header.
- Why: Open punches were rendering their line to 00:00 when clock-out was missing, which made active shifts look incorrect; the legend clarifies the punch color meanings in the admin view.
- Files: src/AdminModalHTML.html
- Validation: Rendered open punches using a shared current-time point, removed the outbound dot for open rows, added a compact header legend, and confirmed diagnostics report no file errors in the touched file.

- Summary: Fixed the Verified Day button styling so it matches the surrounding admin action buttons and remains readable in both light and dark layouts.
- Why: The verified-state button used a low-contrast translucent background, making it visually disappear against the day header and look inconsistent with the other controls.
- Files: src/AdminModalHTML.html
- Validation: Updated the button background/border token to match adjacent action-buttons, preserved the verified green state with stronger contrast, and confirmed diagnostics report no file errors in the touched file.

- Summary: Made the legacy Admin View modal fullscreen and removed its fixed 60vh entries cap.
- Why: Admin could still appear non-fullscreen when UI mode was legacy, because the wrapper used constrained sizing and the entries region was hard-limited to 60vh.
- Files: src/UserInterface.js
- Validation: Updated `#adminViewModal` host overlay/content to full viewport sizing and replaced inline entries wrapper max-height cap with a flex scroll region; confirmed diagnostics report no file errors.

- Summary: Hardened Admin Timeline fullscreen behavior by injecting a host-side iframe CSS fullscreen shim and raising the host modal stack level.
- Why: Some Admin Timeline loads still appeared inset despite fullscreen host wrapper sizing, so the iframe document now gets explicit full-viewport resets at load time.
- Files: src/UserInterface.js
- Validation: Added Admin-frame injected CSS to force `html/body/admin-shell` to `100%` viewport occupancy with zero margins/radius and increased `#adminModalHtmlModal` z-index; confirmed diagnostics report no file errors.

- Summary: Made Admin Timeline and Schedule Tool open as true fullscreen host modals.
- Why: The previous host wrappers used centered modal sizing with overlay padding, which left viewport margins and prevented full-screen use.
- Files: src/UserInterface.js
- Validation: Updated host modal CSS for `#adminModalHtmlModal` and `#scheduleToolModal` to remove overlay padding/centering and force `100vw x 100vh` modal content with zero border radius; confirmed diagnostics report no file errors.

- Summary: Made the Schedule Tool sidebar 30% wider by default and added a desktop drag handle so users can resize the sidebar width.
- Why: The previous fixed narrow sidebar constrained controls and summaries; user-resizable width improves readability and lets each user tune the left rail without changing schedule data behavior.
- Files: src/ScheduleHTML.html
- Validation: Increased default sidebar basis from 160px to 208px, added a drag-to-resize handle with min/max clamping and local persistence, disabled resizing on mobile layout, and confirmed diagnostics report no file errors in the touched file.

- Summary: Simplified Schedule Tool controls by moving utility actions into a hamburger tools menu, removed the local theme toggle, and added configurable CA/AWS auto-fill lunch-hour settings.
- Why: Theme control now lives in the parent menu, while Schedule Tool needed a compact desktop-hover/mobile-tap tools surface and configurable shift generation for CA/AWS before/after lunch behavior.
- Files: src/ScheduleHTML.html, src/Code.js
- Validation: Added Schedule Tool tools trigger/dropdown with hover+tap interactions, moved Show deleted and Check for new employees into the menu, wired Auto-fill settings (before lunch / after lunch) into generation and hints, persisted settings in schedule_state_json with schemaVersion remaining 1, and confirmed diagnostics report no file errors in touched files.

- Summary: Expanded the auto-fill settings panel into a floating popover attached to the tools menu so it can be wider than the sidebar without widening the sidebar itself.
- Why: The settings form is wider than the left rail and needs more space for CA/AWS hour fields without making the Schedule Tool sidebar wider or affecting the compact layout.
- Files: src/ScheduleHTML.html
- Validation: Changed the settings panel to a positioned popover that anchors to the tools menu on desktop, keeps a stacked layout on smaller screens, and confirmed diagnostics report no file errors in the touched file.

- Summary: Fixed admin-launched Schedule Tool layering so it opens above the admin timeline, and added modal-driven scroll lock for admin modal stacks.
- Why: Schedule Tool could render behind the admin timeline when both modals were open at the same z-index, and admins could still scroll background content while modal overlays were active.
- Files: src/UserInterface.js, src/AdminModalHTML.html
- Validation: Raised `#scheduleToolModal` z-index above admin timeline layers, expanded host modal-open detection to include admin/schedule/report modal surfaces, and added in-admin overlay scroll lock (`body.modal-open` + `.admin-shell.modal-open .content`) tied to `openModal`/`closeModal`; confirmed diagnostics report no file errors in touched files.

- Summary: Added a manual layout override control to the hamburger tools menu (`Auto` → `Force Mobile` → `Force Desktop`) with persistent local storage.
- Why: Provides a deterministic QA/testing fallback when automatic environment detection differs from expected behavior on specific devices or test harnesses.
- Files: src/UserInterface.js
- Validation: Added `Layout` override button in top-left tools menu, persisted mode in `timecard_layout_override`, made responsive class resolver honor override before capability auto mode, aligned default UI-scale baseline to the resolved override mode, and confirmed diagnostics report no file errors.

- Summary: Switched the main app to strict class-only responsive mode using capability-based mobile detection and removed all viewport-width layout branching.
- Why: Viewport width checks were not reliable in testing (especially 320-390 behavior), while touch/capability detection has been consistently reliable for determining mobile mode.
- Files: src/UserInterface.js
- Validation: Removed remaining narrow-phone `@media` blocks, removed viewport-width layout code (`window.innerWidth` and rem breakpoint map), set responsive mode from touch/capability only, retained unified `mobile-layout`/`desktop-layout` classes, and confirmed diagnostics report no file errors.

- Summary: Converted key responsive CSS from media-query-first to class-first using the unified `mobile-layout`/`desktop-layout` mode layer.
- Why: Keeps mobile/desktop behavior consistent with the global detector and makes layout intent easier to reason about across JS, CSS, and modal flows.
- Files: src/UserInterface.js
- Validation: Removed duplicate recent-layout media block, moved top-controls/container mobile adjustments to `body.mobile-layout`, converted the core mobile sizing block to class-prefixed selectors, converted admin-dayboard mobile lane override to class-first, left only narrow-phone refinement media queries (`30rem`, `24.375rem`), and confirmed diagnostics report no file errors.

- Summary: Simplified app-wide responsive mode to two high-level layout classes (`mobile-layout` and `desktop-layout`) driven by one detector.
- Why: Reduces mode drift and debugging complexity by removing extra global layout classes that were not needed for whole-app behavior.
- Files: src/UserInterface.js
- Validation: Collapsed responsive state to a single `mobile` breakpoint, removed `mobile-recent-layout`/`compact-layout`/`small-layout`/`tiny-layout` class toggles and selectors, kept Open Unpaid switching keyed to `mobile-layout`, and confirmed diagnostics report no file errors.

- Summary: Unified client responsive-mode detection into a single rem-based layout state manager that applies global body classes on load/resize/orientation.
- Why: Mobile behavior was inconsistent across screens because different features used different breakpoints and detection styles, while Open Unpaid Entries used a more reliable hybrid path.
- Files: src/UserInterface.js
- Validation: Added one shared detector (`getResponsiveLayoutState`) with capability + viewport rem checks, centralized class toggles (`mobile-layout`, `mobile-recent-layout`, `compact-layout`, `small-layout`, `tiny-layout`), migrated JS consumers (UI scale bootstrap and recent-layout switch) to the shared state, converted all `@media (max-width: Npx)` breakpoints in this file to rem units, and confirmed diagnostics report no file errors.

- Summary: Increased the 100% UI-scale baseline typography by 20% across the main app and embedded modal/tool surfaces.
- Why: Improves default readability while preserving existing UI scale percentage controls and step presets.
- Files: src/UserInterface.js, src/AddMissedTimeModalHTML.html, src/DateTimePickerModal.html, src/AdminModalHTML.html, src/ScheduleHTML.html
- Validation: Updated root baseline font anchors from 16px to 19.2px (or equivalent modal-root formulas), aligned parent-scale fallback math to the same 19.2px reference, and confirmed diagnostics report no file errors for all touched files.

- Summary: Fixed quick-tools hamburger visibility and interaction so it appears and works on both desktop and mobile.
- Why: The menu trigger did not appear reliably and desktop could not open it due viewport-gated interaction logic.
- Files: src/UserInterface.js
- Validation: Converted quick-tools to universal trigger/dropdown styles, removed viewport-only open guards, preserved outside-click and Escape close behavior, and confirmed diagnostics report no file errors.

- Summary: Set mobile visual baseline to 200% readability and replaced the crowded mobile utility control strip with a tap-open 3-line dropdown menu.
- Why: Mobile looked correct only at 200% scale, and persistent inline utility controls (UI scale/theme/admin buttons) consumed too much space and felt noisy on phone widths.
- Files: src/UserInterface.js
- Validation: Updated mobile default scale to 200 and bumped stored mobile values below that floor during init, added a 900px mobile tools breakpoint with a hamburger trigger, converted top utility controls into a tap-open drawer with outside-click/Escape close behavior, and confirmed diagnostics report no file errors.

- Summary: Added a 375px-focused refinement pass for the main app screen, including narrower time pills, forced mobile recent-cards on small viewports, and stronger top-control compaction.
- Why: The 375px screenshot still showed dense table behavior and oversized chips/actions that reduced readability and touch comfort.
- Files: src/UserInterface.js
- Validation: Reduced `--tc-time-pill-width`, switched utility control compaction breakpoint to `max-width: 1024px`, forced cards/hid table under `max-width: 900px`, added an extra `max-width: 390px` tightening block, wired `resize` + `orientationchange` listeners for layout mode refresh, and confirmed diagnostics report no file errors.

- Summary: Implemented a cross-surface mobile sizing unification pass optimized for 390px comfort-density usage, including strict type/spacing tokens, tighter above-the-fold layout, and consistent modal control sizing.
- Why: The main app and modal surfaces showed inconsistent text sizes, uneven control dimensions, and excess vertical/horizontal waste on phone screens.
- Files: src/UserInterface.js, src/AddMissedTimeModalHTML.html, src/AdminModalHTML.html, src/DateTimePickerModal.html, src/ScheduleHTML.html
- Validation: Added tokenized text/spacing/control-height scales, aligned UI-scale runtime math to a 16px baseline, enabled mobile recent-card layout by viewport width (<=768px), normalized time-pill widths and key control sizes, aligned modal breakpoints to 768px, and confirmed diagnostics report no file errors for all touched files.

- Summary: Corrected Add Missed Time text scaling so rem-based modal typography follows UI scale settings.
- Why: Text size appeared fixed across UI scale levels because font scaling was applied to body while component typography is defined in rem units.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Moved modal font scaling to root html font-size via `--modal-font-scale`; confirmed diagnostics report no file errors.

- Summary: Split Add Missed Time scaling into separate container-scale and font-scale tracks to align modal text sizing with global UI scale.
- Why: Modal text could appear visually compressed/smaller than surrounding page text when UI scale changed because only shell size was being tuned.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Added `--modal-font-scale` and mapped it directly from UI scale while retaining dampened `--modal-scale` for modal footprint; confirmed diagnostics report no file errors.

- Summary: Tuned Add Missed Time modal UI-scale behavior so desktop size growth is dampened above 100% scale.
- Why: At higher global UI scale, modal width expansion felt too aggressive and visually heavy relative to surrounding page context.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Added modal-specific UI-scale mapping (slower growth above 100%, gentler shrink below 100%) with capped modal scale band; confirmed diagnostics report no file errors.

- Summary: Removed Add Missed Time host iframe surface fill to eliminate large desktop background slab beneath the inner card.
- Why: Even after host chrome removal, the iframe background still rendered a tall dark rectangle because host height is fixed for responsive bounds.
- Files: src/UserInterface.js
- Validation: Set `#addMissedTimeFrame` background to transparent while preserving current host sizing; confirmed diagnostics report no file errors.

- Summary: Removed Add Missed Time host-modal chrome so the iframe content modal is the single visible dialog layer.
- Why: The host wrapper background/shadow/close chrome created a nested-modal look and made sizing appear incorrect.
- Files: src/UserInterface.js, src/AddMissedTimeModalHTML.html
- Validation: Dropped outer Add Missed host close button and host panel chrome, restored inner modal card styling, and preserved mobile full-space behavior; confirmed diagnostics report no file errors.

- Summary: Applied second-pass Add Missed Time visual cleanup with desktop detail-grid layout and stronger mobile full-space behavior.
- Why: Reduces unused vertical space by placing Work Type and Note side-by-side on desktop, softens allowed-range visual weight, and prevents small-looking modal sizing on phones.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Added desktop-only `detail-grid` (Work Type + Note), reduced allowed-range chip contrast, and set mobile modal shell to full viewport height/width; confirmed diagnostics report no file errors.

- Summary: Simplified Add Missed Time modal chrome and spacing to remove duplicate range text and reduce nested modal appearance.
- Why: The modal showed allowed-range text twice and had extra framing/padding that made it read as a modal-inside-a-modal.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Removed duplicate range hint rendering, tightened header/body/footer spacing, made status line collapse when empty, and confirmed diagnostics report no file errors.

- Summary: Switched server manual-entry allowed-range computation to mode-driven constants aligned with Add Missed Time range policy.
- Why: Ensures `validateManualTimeEntry(...)` uses the same configurable range mode semantics as current Add Missed Time behavior instead of fixed hardcoded range limits.
- Files: src/Code.js
- Validation: Added server constants (`pay_period_only | pay_period_to_now | allow_all`) and wired `getAllowedDateRange()` to compute bounds by `ADD_MISSED_TIME_ALLOWED_RANGE_MODE`; confirmed diagnostics report no file errors.

- Summary: Added explicit removal-marker comments on now-unreferenced employee legacy manual-picker helpers retained in the main UI bundle.
- Why: These helpers are no longer referenced after employee Add Time Entry switched to the shared Add Missed Time modal, so comments now mark safe cleanup targets for a later removal pass.
- Files: src/UserInterface.js
- Validation: Verified helpers are unreferenced in-file before annotation (`ceilToManualStep`, `isSelectableManualClockIn`, `isSelectableManualClockOut`) and confirmed diagnostics report no file errors.

- Summary: Routed employee Add Time Entry in the main user interface to the shared Add Missed Time iframe modal contract, while preserving the admin-target legacy entry modal path.
- Why: The reusable modal was already integrated for host loading/bridging and documented with a canonical payload, so employee users now use the same validated contract and conflict-context behavior.
- Files: src/UserInterface.js
- Validation: Added employee modal option builder (`targetEmail`, `targetLabel`, `minDate`, `maxDate`, `rangeLabel`, defaults, `conflictContext`, `refreshConflictContext`), wired employee button flow through `openAddMissedTimeModal(...)` with best-effort preload, submitted modal payload via `submitManualTimeEntry(...)` using `isoClockIn`/`isoClockOut`, and confirmed diagnostics report no file errors.

- Summary: Refreshed Add Missed Time modal inline contract comments to reflect current host wiring and range/debugging behavior.
- Why: Recent range-policy and context-wiring fixes changed practical integration requirements, so comments were updated to prevent drift and future miswiring.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Documented host responsibilities for `minDate`/`maxDate` picker keys, `rangeLabel` display text, no extra range RPC expectation, and legacy fallback rationale; confirmed diagnostics report no file errors.

- Summary: Normalized allowed-range display text to U.S. date format (`MM/DD/YYYY`) across Admin timeline and shared Add Missed Time modal hints/messages.
- Why: Active pay period labels already use U.S. formatting, so showing allowed ranges in ISO format was inconsistent and confusing for admins.
- Files: src/AdminModalHTML.html, src/AddMissedTimeModalHTML.html
- Validation: Added U.S. date format helpers for range labels and bounds validation messages, updated shared modal fallback range hint formatting, and confirmed diagnostics report no file errors.

- Summary: Corrected Admin Timeline pay-period-to-now mode so allowed range ends at current time instead of active pay period end.
- Why: The configured mode text and behavior were inconsistent when today was after pay period end, showing a pay-period-only upper bound while labeled as through-now.
- Files: src/AdminModalHTML.html
- Validation: Updated `getAddMissedTimeAllowedBoundsMs()` so `pay_period_to_now` uses `Date.now()` as `endMs` (with start clamp), then confirmed diagnostics report no file errors.

- Summary: Unified Admin Timeline Add Missed Time and Edit Times to the same mode-driven allowed range, and made that range visibly render in modal UIs.
- Why: Confirms both workflows enforce identical date bounds and gives admins immediate visual confirmation of current range policy.
- Files: src/AdminModalHTML.html, src/AddMissedTimeModalHTML.html
- Validation: Verified shared Add Missed options pass `minDate`, `maxDate`, and `rangeLabel`; updated Edit picker opens to use the same computed bounds and added Edit apply-time bounds validation; added explicit allowed-range display blocks in shared Add Missed header and Admin fallback/edit modals; diagnostics report no file errors.

- Summary: Added a single 3-mode Admin Timeline constant for Add Missed Time date bounds, defaulting to pay-period-start through now.
- Why: Makes allowed-range behavior easy to switch between strict active-period bounds, active-period-start-through-now bounds, or unrestricted client-side bounds without rewiring modal code.
- Files: src/AdminModalHTML.html
- Validation: Added `ADD_MISSED_TIME_ALLOWED_RANGE_MODE` with `pay_period_only | pay_period_to_now | allow_all`, wired range computation into shared modal `minDate/maxDate/rangeLabel`, applied same bounds to fallback picker defaults, and added submit-time bounds validation for fallback entry path; diagnostics report no file errors.

- Summary: Fixed Admin timeline pay-period context wiring so active pay-period labels are loaded from parent in-memory state at modal initialization and rendered prominently in the header.
- Why: Ensures Add Missed Time has pay-period bounds immediately available without a second server call and makes the active period clearly visible at the top of the admin timeline view.
- Files: src/UserInterface.js, src/AdminModalHTML.html
- Validation: Added `getAdminTimelineContextSnapshot()` parent accessor and updated iframe bridge `getAdminContext()` to use it, added visible `activePayPeriodBanner` rendering from initialized context, fixed startup preload invocation to call `preloadAddMissedTimeModal` correctly, and confirmed diagnostics report no file errors.

- Summary: Refined shared Add Missed Time modal UX by syncing target-day text with selected datetime, keeping validation errors in a single bottom pill, and hiding native datetime picker affordances when HTML picker bridge is available.
- Why: Improves clarity and responsiveness during day changes, removes duplicate error rendering, and keeps picker interaction consistent with the shared HTML picker flow.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Added dynamic target label refresh from current Clock In/Out values, removed status-line mirroring for validation messages so overlap/conflict feedback appears once in the bottom error pill, conditionally toggled native datetime picker indicators via `html-picker-available` class when `openDateTimePickerModal` bridge is present, and confirmed diagnostics report no file errors.

- Summary: Added explicit transitional/stale-candidate comments around fallback Add Missed Time paths and bridge compatibility shims.
- Why: Makes future validation and cleanup safer by clearly marking rollout-only behaviors that should be rechecked before removal.
- Files: src/AddMissedTimeModalHTML.html, src/AdminModalHTML.html, src/UserInterface.js
- Validation: Marked fallback manual modal state/handlers, host bridge compatibility shims, and legacy parsing/preload compatibility branches with targeted comments; diagnostics report no file errors.

- Summary: Wired Admin timeline Add Missed Time to the new shared AddMissedTime modal path, including host open/preload bridge plumbing and server HTML endpoint.
- Why: Enables incremental cutover from embedded admin-only modal logic to one reusable modal with faster warm-load behavior and shared validation UX.
- Files: src/AddMissedTimeModalHTML.html, src/Code.js, src/UserInterface.js, src/AdminModalHTML.html
- Validation: Added API/wiring comments in modal, exposed `getAddMissedTimeModalDialogHtml(...)`, added parent modal iframe lifecycle helpers (`openAddMissedTimeModal`, `closeAddMissedTimeModal`, preload/caching, frame bridge injection), extended admin iframe bridge with shared modal open/preload functions, routed add-missed action through shared modal payload submission with employee conflict context, and confirmed diagnostics report no file errors.

- Summary: Implemented Phase 1 and Phase 2 in the reusable Add Missed Time modal with non-blocking DateTime picker preloading and live employee conflict-context validation.
- Why: Improves first-picker interaction speed and gives immediate overlap/open-punch feedback while users edit times.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Added picker warm-state tracking and optional host preload hook usage (`preloadDateTimePickerModal`), configurable `preloadDateTimePicker` behavior, and live conflict checks using `openEntryStartIso/openEntryStartMs`, merged `conflictIntervals`, and optional `refreshConflictContext` callback; submit is disabled in real time when conflicts are present.

- Summary: Fixed Add Missed Time picker return normalization so valid local datetime strings are accepted consistently in both employee and admin flows.
- Why: A valid picker return such as `2026-09-02 08:10:00` could be rejected as invalid-format in some modal paths due to narrow string matching.
- Files: src/UserInterface.js, src/AdminModalHTML.html
- Validation: Expanded picker return parsing to accept local `YYYY-MM-DD HH:MM[:SS]` and `YYYY-MM-DDTHH:MM[:SS]` forms with optional milliseconds/quotes/timezone suffixes and normalize them to `datetime-local` input values.

- Summary: Added a reusable Add Missed Time modal artifact that follows the DateTimePicker blueprint and returns canonical picker-compatible datetime payloads.
- Why: Standardizes missed-time UI and validation behavior in one reusable file, and prevents downstream callers from needing extra datetime normalization.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Implemented strict live validation for ordering, active-range bounds, future-time blocking, 14-hour max span, required note, and canonical submit payload fields (`clockInDateTime`, `clockOutDateTime`, `workType`, `note`, `isoClockIn`, `isoClockOut`) with datetime strings emitted as `YYYY-MM-DD HH:MM:SS`.

- Summary: Added host-driven style token support and DateTimePicker-style presentation hooks to the reusable Add Missed Time modal.
- Why: Keeps modal visuals consistent with existing picker/UI themes while avoiding hardcoded visual dependencies and allowing runtime style overrides.
- Files: src/AddMissedTimeModalHTML.html
- Validation: Confirmed modal supports `themeMode/theme`, `uiScalePercent` aliases, host theme/scale events, and `styleTokens` semantic overrides with safe defaults when tokens are omitted.

- Summary: Replaced Date-object-based picker return validation with deterministic string-contract mapping to `datetime-local` values.
- Why: A valid picker return (`2026-09-02 08:05:00`) was still being rejected; mapping directly from the known picker contract avoids runtime date-constructor edge cases and false invalid-format errors.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified picker consumers now convert return strings via `pickerReturnToInputValue(...)` and assign `YYYY-MM-DDTHH:MM` directly to inputs.

- Summary: Improved picker-format error diagnostics by showing the returned picker string in UI error/status messages and logging the full value to console warnings.
- Why: Makes format mismatches immediately visible during testing without additional instrumentation.
- Files: src/UserInterface.js, src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified invalid-format branches now include `Returned: "..."` plus `console.warn(...)` payload logging.

- Summary: Adjusted strict DateTime picker contract parser to accept `YYYY-MM-DD HH:MM[:SS]` and `YYYY-MM-DDTHH:MM[:SS]` return shapes.
- Why: Keeps parsing deterministic while handling expected separator/seconds variants that can appear across cached picker iframe versions, preventing false "Picked date time format was invalid" errors.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified picker consumers still parse only explicit contract-like datetime strings via `parsePickerDateTimeValue(...)`.

- Summary: Simplified DateTime picker return handling to strict contract parsing (`YYYY-MM-DD HH:MM:SS`) and removed broad normalization behavior for picker results.
- Why: Uses the known picker output format directly, avoids unnecessary normalization layers, and ensures consistent value acceptance across employee/admin picker consumers.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified both `openManualEntryDateTimePicker(...)` and `openAdminTimeEditDateTimePicker(...)` now parse picker output via strict `parsePickerDateTimeValue(...)` before writing to inputs.

- Summary: Fixed false "Picked date time format was invalid" errors in employee Add Missed Time by broadening DateTime picker return normalization to accept common local/ISO datetime variants.
- Why: Some valid picker return strings were being rejected by an overly strict parser shape check, preventing selected values from loading into employee manual-entry fields.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified normalization now accepts `YYYY-MM-DD HH:MM[:SS]`, `YYYY-MM-DDTHH:MM[:SS]` with optional milliseconds/`Z`, plus Date-parseable fallback formatting.

- Summary: Fixed employee Add Missed Time picker value application by adding deterministic local datetime parsing for `datetime-local` values.
- Why: Prevents browser-dependent `new Date(...)` parsing from treating valid picker return strings as invalid and triggering fallback resets, which made selected times appear not to load.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified `parseDateTimeInputValue(...)` now explicitly parses `YYYY-MM-DDTHH:MM[:SS]` / `YYYY-MM-DD HH:MM[:SS]` into local Date values before fallback parsing.

- Summary: Aligned employee Add Missed Time DateTime picker open flow with Admin modal behavior by rebuilding picker bounds on each open and adding an in-flight open guard for trigger buttons.
- Why: Improves reopen reliability in the employee modal by reducing pre-open state churn and preventing duplicate open races that can leave picker interactions appearing unresponsive after first use.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified employee picker launch now uses a single in-flight request gate with both trigger buttons disabled during open and restored in `finally`.

- Summary: Hardened DateTime picker reopen reliability by ignoring stale picker promise callbacks from prior sessions when a new open request is active.
- Why: Prevents late resolution of an old picker promise from closing or resolving the current picker open, which could make the picker appear to only open once.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified picker promise `.then/.catch` handlers now check active request identity before resolving/rejecting and closing host modal.

- Summary: Fixed intermittent DateTime picker modal load stalls by preserving the iframe load handler while an in-flight picker frame load promise is active.
- Why: Prevents a close/reopen race from clearing `frame.onload` too early, which could leave shared loader promises unresolved and make modal opens appear stuck without console errors.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified `closeDateTimePickerModal(...)` now clears `frame.onload` only when no frame-load promise is active.

- Summary: Enforced allowed-range forwarding on all current DateTime picker launch points by passing active pay-period bounds for Admin timeline Add Missed Time and Edit Times picker button opens.
- Why: Guarantees consistent date-range restrictions across employee/manual, admin/missed-time, and admin/edit-time picker flows.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified Admin timeline picker calls for `manualClockIn`, `manualClockOut`, `editClockIn`, and `editClockOut` now pass `{ useActivePeriodBounds: true }`, while UserInterface employee/admin picker launches already pass explicit `minDate`/`maxDate` options.

- Summary: Removed Flatpickr completely from the main user interface and switched manual-entry/admin-edit datetime handling to direct `datetime-local` inputs with standalone DateTime picker launch buttons.
- Why: Simplifies the date-time stack to one picker implementation and avoids adapter complexity while preserving existing validation and overlap safeguards.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors, verified no `flatpickr` references remain under `src/`, verified manual and admin edit pickers still open via `openDateTimePickerModal(...)`, and verified allowed `minDate`/`maxDate` values are passed in picker options on open.

- Summary: Matched employee Add Time Entry Clock In/Out field visuals to the Admin modal datetime field style and fixed picker overlay stacking so the DateTime picker appears above the Add Missed Time modal.
- Why: Ensures consistent field appearance across admin/employee flows and prevents the picker from rendering behind the parent modal.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors, verified employee manual fields now render as `datetime-local` inputs with admin-matching input tokens, and verified `#dateTimePickerModal` z-index is above `#manualEntryModal`.

- Summary: Aligned employee Add Time Entry date-time field wrapper and calendar-trigger styling/classes with the same side-button pattern used in Admin modal pickers.
- Why: Keeps picker launch controls visually consistent across employee and admin missed-time/edit flows for easier reuse and lower UI drift.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors and verified employee manual Clock In/Out now use the same `field-input-with-trigger` and `field-calendar-trigger` pattern/geometry as Admin modal.

- Summary: Wired employee Add Time Entry Clock In/Out controls to the standalone DateTime picker with right-side trigger buttons and disabled legacy flatpickr popup opening for those fields.
- Why: Unifies date/time entry UX across employee and admin flows while preserving the existing manual-entry validation engine and keeping picker launches fast.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors, verified picker options include `minDate`/`maxDate` from the existing manual allowed-range/rule state on each open, and verified selected values are written back into the existing manual-entry inputs used by submit/overlap validation logic.

- Summary: Wired Edit Times clock-in/clock-out inputs in timeline Admin to the standalone DateTime picker using right-side calendar trigger buttons and hidden native picker indicators.
- Why: Keeps date/time interactions consistent with Add Missed Time and standardizes future picker rollout while preserving existing edit-save validation and overlap checks.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors, verified Edit Times inputs now use custom trigger buttons for picker launch, and verified Add Missed Time remains pay-period bounded while Edit Times picker launch remains unbounded.

- Summary: Hardened DateTime picker reuse by normalizing host open options and adding explicit picker API contract comments for future call-site consistency.
- Why: Supports seamless rollout across all date/time entry points by accepting common option aliases (`use24Hour`, `timeMode`, scale aliases) while keeping behavior deterministic.
- Files: src/UserInterface.js, src/DateTimePickerModal.html
- Validation: Confirmed diagnostics report no file errors and verified `openDateTimePickerModal(...)` now normalizes option aliases before each launch while picker-side `applyOptions(...)` recognizes `timeMode` and `use24Hour` consistently.

- Summary: Optimized DateTime picker host loading by caching picker HTML after first fetch and reusing a warm iframe between opens, while preserving fresh per-open option application.
- Why: Reduces repeated server round trips and iframe reparse cost for faster back-to-back picker launches during admin Add Missed Time workflows without risking stale default/range data.
- Files: src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors, verified host now performs a single lazy picker HTML fetch per page session, verified close no longer tears down picker iframe content, and verified each `openDateTimePickerModal(options)` call still applies a fresh options object before opening.

- Summary: Rewired only the Add Missed Time clock-in/clock-out calendar triggers in timeline Admin to open the new standalone DateTime picker modal through the parent iframe host bridge.
- Why: Enables incremental migration in one controlled location while preserving existing Add Missed Time validation, submission flow, and data contract behavior.
- Files: src/AdminModalHTML.html, src/UserInterface.js
- Validation: Confirmed diagnostics report no file errors, verified new Admin host bridge exposes `openDateTimePickerModal(options)`, and verified clicking the new calendar trigger buttons beside Add Missed Time fields opens the standalone picker and writes confirmed selections back into existing `datetime-local` inputs.

- Summary: Started DateTime picker Phase 1 production wiring by adding a dedicated picker HTML payload, server endpoint, and parent iframe modal bridge in the main UI without replacing existing call sites.
- Why: Establishes the Schedule/Admin-style host architecture for incremental rollout so current flows remain stable while the new picker contract is integrated.
- Files: src/DateTimePickerModal.html, src/Code.js, src/UserInterface.js
- Validation: Confirmed diagnostics report no errors for touched files, verified `getDateTimePickerDialogHtml(preferredThemeMode)` serves themed HTML, and verified host bridge functions (`openDateTimePickerModal`, `closeDateTimePickerModal`, `buildDateTimePickerFrameHtml`) load the child picker API and resolve/cancel promise results.

- Summary: Reworked Calendar V3 into a compact modal-style click/tap picker with side-by-side desktop layout, stacked mobile layout, and a top selected datetime display.
- Why: Aligns the V3 direction to a production-ready small modal picker concept that can be called with allowed date range and default datetime inputs and return a datetime string output.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed the mock exposes a callable API (`window.CalendarCompactPicker.open(options)`), enforces min/max allowed date selection in calendar interactions, supports click/tap-only date and time picking (including 12h/24h toggle), and resolves selected value as `YYYY-MM-DD HH:MM:00` on confirmation.

- Summary: Refined Calendar V3 clock flow so tapping an hour automatically advances to minute selection on the same clock face and removed the separate minute button grid below the clock.
- Why: Keeps the picker compact and reduces extra UI controls while making hour-to-minute selection faster on touch devices.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed hour taps switch the active selection state to minute mode immediately and minute selection continues on the radial clock without the lower minute grid.

- Summary: Added an AM/PM toggle beside the minute box in Calendar V3 for 12-hour mode period selection.
- Why: Makes period changes explicit and fast in compact touch flow without reopening or reselecting hour values.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed AM/PM controls appear next to the minute box in 12h mode, hide in 24h mode, and correctly shift selected time between AM and PM while preserving hour/minute value.

- Summary: Corrected Calendar V3 24-hour clock layout so hour labels render in proper centered inner/outer rings with improved sizing and radial alignment.
- Why: Fixes off-center and undersized 24h labels while keeping the compact clock interaction usable and visually balanced.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed 24h labels now map to a two-ring geometry (0-11 outer, 12-23 inner), hand alignment follows hour angle correctly, and 12h mode behavior remains unchanged.

- Summary: Fixed Calendar V3 clock-face render timing so 24h labels are positioned only after modal layout is visible and sized.
- Why: Prevents collapsed/off-corner number placement caused by computing radial coordinates while the hidden modal reports near-zero clock width.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed open flow now defers number layout until after modal open paint and radial labels render centered on the clock face in 24h mode.

- Summary: Updated Calendar V3 interaction polish so 24h hand length targets inner or outer ring based on selected hour, and added hover highlights with live hand preview for clock/calendar options.
- Why: Improves 24h ring clarity and gives immediate visual feedback while hovering candidate selections before click/tap commit.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed in 24h hour mode the hand shortens for inner-ring hours (12-23) and extends for outer-ring hours (0-11), calendar/clock items show hover highlighting, and hovering clock values dynamically previews hand angle/length.

- Summary: Added a theme-and-scale integration prewire pass to Calendar V3 so the compact modal can adopt main-app light/dark mode tokens and dynamic UI scale signals when embedded.
- Why: Reduces migration effort when moving the mockup into production by aligning with existing `data-theme` and `timecard-ui-scale-change` patterns used by current modals.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed the mock exposes `applyThemeMode` and `applyScalePercent`, accepts `themeMode` and scale options in `open(...)`, reads parent theme/font-scale fallbacks, listens for host scale/theme events, and reflows clock geometry after scale changes.

- Summary: Added an in-file production integration blueprint to Calendar V3 describing the extraction path to `DateTimePickerModal.html` and host bridge contracts.
- Why: Captures the exact API and wiring plan in the mockup so migration into Code.js/UserInterface.js follows existing Schedule/Admin modal patterns with less ambiguity.
- Files: mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Confirmed comments now define endpoint naming, frame host function expectations, open options shape, result contract, and theme/scale bridge event expectations.

- Summary: Added three standalone calendar replacement mockups covering vertical time scroll, snap time reel, and clock-based picking with 12h/24h mode toggle, all linked from the mockup index.
- Why: Creates focused alternatives for replacing the current admin/calendar picker experience while preserving keyboard-first workflows and touch/mouse parity before production integration.
- Files: mockups/index.html, mockups/option-calendar-v1-date-plus-time-scroll.html, mockups/option-calendar-v2-date-time-reel.html, mockups/option-calendar-v3-date-plus-clock-toggle.html
- Validation: Verified each mockup runs as standalone HTML, supports typed entry with tab flow, supports wheel/swipe interactions for time selection, enforces min/max date restrictions by disabling out-of-range days and blocking out-of-range typed values, and is reachable from the mockup index.

- Summary: Removed inline note-save flashing in timeline Admin so save feedback relies on status messaging instead of pending pulse visuals.
- Why: Reduces visual distraction during frequent note updates while preserving clear save-state communication.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified inline note saves still apply optimistically with status updates and rollback on failure.

- Summary: Removed the timeline helper legend footer text and adjusted content top padding so the first employee/email row sits flush under the header divider.
- Why: Reduces visual noise and reclaims vertical space while improving alignment with the top divider.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors after removing legend markup/styles and tightening content spacing.

- Summary: Ran a compact top-chrome pass on timeline Admin by reducing header/title/control sizing and converting toolbar/switch rows to horizontal scroll strips to reclaim vertical space.
- Why: Increases default visible rows within the modal without changing feature behavior.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified all header controls remain available while taking less vertical space.

- Summary: Updated timeline Admin V3 notes to use true optimistic inline saving (note appears instantly, sync runs in background, rollback on failure) and removed fixed-height content capping so the view fills modal height.
- Why: Improves perceived responsiveness for note entry and fixes wasted vertical space inside the admin modal.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified inline notes render immediately, save via Enter/Save, and revert on server failure.

- Summary: Promoted the V3 inline note workflow into the live timeline Admin notes panel so plus opens an in-grid typable note tile with Save/Cancel and keyboard controls.
- Why: Lets admins add notes directly in context without leaving the day notes surface while keeping timeline-dot edit modal behavior intact.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified inline composer supports Enter to save, Shift+Enter for line breaks, and Escape to cancel.

- Summary: Updated the V3 inline note composer keyboard behavior so Enter saves the note in-place (with Shift+Enter reserved for line breaks).
- Why: Makes inline note entry faster and matches expected quick-add behavior during admin review.
- Files: mockups/option-notes-v3-hybrid-grid.html
- Validation: Confirmed Enter saves, Save button still works, and Escape still cancels the inline composer.

- Summary: Iterated V3 notes mockup with inline note composition so plus opens an in-place typable note tile (save/cancel) instead of modal-style behavior.
- Why: Supports faster UX iteration for day-level note entry directly inside the contained notes grid before applying production Admin UI changes.
- Files: mockups/option-notes-v3-hybrid-grid.html
- Validation: Confirmed inline composer opens from per-note plus buttons, supports Save/Cancel and keyboard shortcuts (Ctrl/Cmd+Enter, Esc), and inserts saved notes back into the same grid style.

- Summary: Applied the selected V3 notes containment style to timeline Admin: one large day-level notes box using a compact responsive grid so shorter notes share rows when space allows.
- Why: Increases information density while keeping a clean daily notes surface and preserving per-note plus actions.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors after replacing row-stack notes rendering with hybrid-grid tile rendering.

- Summary: Added three focused note-containment mockups to evaluate denser day-level note grouping before further production UI changes.
- Why: Speeds iteration by comparing layout density options side-by-side (single stream, wrapped shared rows, and hybrid grid) for the new Admin timeline notes surface.
- Files: mockups/option-notes-v1-single-stream.html, mockups/option-notes-v2-wrap-rows.html, mockups/option-notes-v3-hybrid-grid.html, mockups/index.html
- Validation: Confirmed files render as standalone HTML mockups and linked all variants from the mockup index for one-click review.

- Summary: Unified timeline Admin day notes into a single cross-entry notes list so note rows are grouped by day instead of by underlying sheet entry, with one plus action rendered per note row.
- Why: Matches admin workflow expectations where daily notes matter more than internal entry boundaries.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified plus actions still route through existing add-note flow.

- Summary: Reworked timeline Admin day detail cards into a single grouped notes panel per day, removing duplicated time/hour text and removing pencil actions so timeline dots remain the edit entrypoint while plus buttons continue to add notes.
- Why: Tightens visual hierarchy and matches intended interaction model (timeline for edits, notes panel for note management).
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified add-note buttons still open the edit modal focused on note input.

- Summary: Corrected timeline Admin user-row sticky behavior by removing overflow clipping on employee sections so each user header stays pinned until the next user section reaches the top.
- Why: Restores legacy-style sticky grouping behavior for easier scanning in long admin lists.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors after the CSS adjustment.

- Summary: Updated the timeline Admin modal to match legacy control details by making employee headers sticky, converting filter options to legacy-style switch tracks, and using icon-style row actions including a dedicated add-note affordance.
- Why: Improves visual/interaction parity so old vs new Admin testing focuses on behavior differences instead of control styling inconsistencies.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified new controls still route through existing edit/add-note flows.

- Summary: Flattened the new AdminModalHTML container so it renders full-bleed inside the parent iframe modal and removed the duplicate in-frame close button.
- Why: Prevents the new Admin timeline UI from appearing as a second nested modal during testing.
- Files: src/AdminModalHTML.html
- Validation: Confirmed diagnostics report no file errors and verified layout now uses the parent modal as the sole shell.

- Summary: Completed the first full AdminModalHTML implementation pass by replacing the scaffold with a live B2.1-style timeline admin app, wiring real admin mutations (verify/edit/delete/restore/note/manual add), and adding a persistent test-mode toggle to switch between legacy and timeline Admin UIs.
- Why: Enables side-by-side migration testing with safe rollback while exercising real server contracts from the new dedicated Admin HTML surface.
- Files: src/AdminModalHTML.html, src/UserInterface.js, src/Code.js
- Validation: Confirmed diagnostics report no errors, verified new iframe host bridge provides context and legacy handoff hooks, and ensured Admin View routing now honors persisted mode (`legacy` vs `timeline`) for repeatable testing.

- Summary: Started AdminModalHTML migration by adding a dedicated server HTML endpoint, parent iframe modal/bridge wiring, guarded rollout switch routing from Admin View, and an initial AdminModalHTML scaffold that loads and groups admin entries.
- Why: Establishes the new ScheduleHTML-style architecture for Admin UI while preserving the legacy Admin modal path for phased rollout and safe fallback.
- Files: src/Code.js, src/UserInterface.js, src/AdminModalHTML.html
- Validation: Confirmed endpoint/theme injection path compiles conceptually against existing modal patterns, retained legacy show/hide admin behavior behind `USE_ADMIN_MODAL_HTML`, and scaffolded child UI to load `getAllEntriesForAdminView(...)` through iframe bridge hooks.

- Summary: Expanded B2.1 implementation comments for Add Missed Time with explicit server hook routing, optimistic reconcile/rollback flow, and a custom picker module plan that avoids reusing the current calendar picker stack.
- Why: Prepares the mockup as an implementation-ready spec for a dedicated Admin HTML modal with fast, reliable data flow and clear ownership of missed-time validation/submission behavior.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Reviewed live hook compatibility (`submitManualEntryFromMenu`, `submitManualTimeEntry`), documented custom picker contract and error handling flow, and confirmed diagnostics report no file errors.

- Summary: Completed an internal consistency pass on B2.1 by wiring `warn`/CHECK rows to timeline color states and adding explicit implementation comments about adopting established `--tc-*` dark/light styling tokens during production migration.
- Why: Ensures example data matches legend semantics (missing schedule snippet visibly renders as CHECK) and keeps future Admin HTML migration aligned with the existing theme-token architecture.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed rows with `status: 'warn'` render warn-colored dots/lines in timeline view, legend semantics now match visible state, and diagnostics report no file errors.

- Summary: Expanded B2.1 mockup implementation comments with a performance-first backend/data-flow plan for the future dedicated Admin HTML modal migration.
- Why: Establishes concrete non-visual optimization guidance for responsive UX, including normalized client stores, row/day patch rendering, optimistic rollback scopes, delta payloads, lazy deleted-data loading, and batched verify contracts.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed added comments map to existing live endpoints and workflows (`getAllEntriesForAdminView`, `adminSaveEntryUpdate`, `adminSetEntryVerifiedBatch`, iframe bridge pattern) and diagnostics report no file errors.

- Summary: Added an in-file implementation blueprint to B2.1 with a deep-dive parity map against the current admin modal, including concrete hook names, mutation endpoints, and a dedicated Admin HTML-file migration/data-flow plan.
- Why: Captures the implementation path before production changes so the mockup doubles as a technical spec for moving Admin View into its own HTML surface (Schedule Tool style).
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Verified comments reference current live client/server hook names (`getAllEntriesForAdminView`, `adminSaveEntryUpdate`, `adminSetEntryVerifiedBatch`, schedule iframe bridge pattern) and diagnostics report no file errors.

- Summary: Added a red strike-through visual state for deleted B2.1 timeline entries so deleted punches render crossed out until restored.
- Why: Makes deleted-row state immediately visible on the timeline while preserving recoverability through restore.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed deleted rows render red strike overlays across the punch segment with muted red-labeled dots, and restored rows return to normal styling; diagnostics report no file errors.

- Summary: Corrected B2.1 timeline hour-label alignment by replacing auto-distributed tick layout with exact percentage-positioned tick anchors.
- Why: Ensures the text above the bars lines up precisely with the 24-hour grid and expected-bar positions.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed each 2-hour tick is anchored at exact 1/12 intervals from 00:00 through 24:00 and diagnostics report no file errors.

- Summary: Adjusted B2.1 edit-modal behavior so saving a note is note-only and does not trigger time-edit pending flows, and Apply now skips time-edit execution when Clock In/Out are unchanged.
- Why: Prevents note-only workflows from appearing to edit punches and avoids creating synthetic time-edit actions when no actual time change was made.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed Save Note updates only the modal notes list with toast feedback, and Apply with unchanged times closes modal with a no-op message instead of running edit mutation flow.

- Summary: Updated B2.1 Edit Times inputs to 24-hour HH:MM format for both display and save behavior.
- Why: Keeps edit fields consistent with timeline dot labels and avoids AM/PM ambiguity during admin edits.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed opening Edit Times now pre-fills Clock In/Out as HH:MM, applying edits persists HH:MM values, and diagnostics report no file errors.

- Summary: Cleaned B2.1 punch/timeline visuals by switching punch-dot captions to 24-hour HH:MM format only and removing IN/OUT and AM/PM text, while aligning expected bars to parsed schedule hours and hiding expected-bar text labels.
- Why: Reduces visual noise on dense timelines and improves hour alignment readability by anchoring schedule bars to explicit start/end clock times.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed punch dots render HH:MM labels only, expected bars render without text overlays, and schedule bars use time-parsed placement across the full 24-hour axis with clean diagnostics.

- Summary: Performed a B2.1 timeline formatting pass to reduce clipping, switch to a full 24-hour axis, and render all punch entries on one shared visual row.
- Why: Improves scan consistency and makes the timeline a complete-day view while avoiding edge clipping for punch anchors and labels.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed timeline ticks render 00:00 through 24:00, hourly grid spans full width, punch dots and connectors share a single row, and diagnostics report no file errors.

- Summary: Refined B2.1 edit-modal controls by restoring the original icon-style hold-delete/green-restore button behavior, closing the edit modal immediately after a completed hold-delete, removing day-row cards under the timeline, and adding Enter-to-save note support.
- Why: Keeps the timeline as the only row-level interaction surface, preserves safer delete confirmation ergonomics, and speeds note entry workflows without extra pointer travel.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed row edit opens from timeline dots only, active rows require 3-second hold on DEL icon before delete, modal closes immediately after hold-delete completes, restore uses green pill state, and pressing Enter (without Shift) in note input saves the note.

- Summary: Updated B2.1 Edit Times modal so active rows require a 3-second hold action to delete, while deleted rows can be restored with a normal click.
- Why: Preserves the safer hold-to-delete pattern after moving row controls into the modal and prevents accidental deletes during fast edit workflows.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed active modal row actions now show Hold 3s to Delete, only delete after sustained hold, and keep restore as a one-click action with clean diagnostics.

- Summary: Moved B2.1 note management and delete/restore controls into the Edit Times modal, and simplified the day note list to timestamp rows that open the modal.
- Why: Consolidates row editing workflows into one popup, reduces visual clutter below the timeline, and keeps timeline space prioritized while preserving existing admin actions.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed clicking timeline dots or day-row Open Edit launches the modal with row details, existing notes, add-note input, and delete/restore toggle; verified day panel no longer renders inline note/delete controls and diagnostics report no errors.

- Summary: Updated B2.1 to use a single day-level verify control in the day header and removed per-entry verify controls from the timeline area.
- Why: Frees horizontal space for the day timeline while preserving the same verification workflow semantics at the day scope.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed one Verify Day button appears on each day row, toggles all non-deleted entries for that day, and timeline width expands after removing the left verify rail.

- Summary: Simplified B2.1 day details by removing duplicate per-session in/out/schedule bars below the timeline and replacing them with a day-level notes panel containing timestamped notes plus delete/restore actions.
- Why: In/out and schedule context are already represented in the day timeline, so the lower area now focuses on note auditing and entry removal workflows with less visual duplication.
- Files: mockups/option-b2-1-day-timeline.html
- Validation: Confirmed timeline remains the primary source for in/out and schedule context, dot-click edit and left-rail verify interactions remain active, and add-note stays alongside the note lines for each timestamped note item.

- Summary: Consolidated mockup exploration around B2 by removing non-B2 variants and adding B2.1 as a full workflow-parity day-timeline iteration.
- Why: Review focus shifted to timeline-first admin UX; B2.1 preserves current admin workflows while testing one timeline per user-day with dot-driven edit interaction.
- Files: mockups/index.html, mockups/option-b2-1-day-timeline.html, mockups/option-a1-punch-paired.html, mockups/option-b1-row-audit.html, mockups/option-b3-exception-queue.html, mockups/option-b4-current-view-sync.html, mockups/option-b5-full-admin-workflow-parity.html
- Validation: Verified B2 remains unchanged as baseline, B2.1 includes full parity controls/modals, clickable in/out dots open edit flow, verify controls sit left of timeline, add-note action is located by note lines, and removed options are no longer listed in index.

- Summary: Upgraded B2 from a directional timeline concept to a full workflow-parity admin mock while retaining timeline-overlay visualization.
- Why: B2 needed the same functional depth as the parity mock so timeline-first review can validate complete admin workflows, not just visual treatment.
- Files: mockups/index.html, mockups/option-b2-timeline-overlay.html
- Validation: Added interactive admin controls and modal workflows (verify/edit/add-note/hold-delete/restore/add-missed/payroll preview+export/AWS settings/holiday pay/schedule tool/more reports) and preserved per-punch schedule snippet + +/-15 minute sync cues on timeline tracks.

- Summary: Added a full workflow parity admin mockup (B5) that preserves current Admin View controls and end-to-end workflows while layering in per-punch schedule sync context.
- Why: Directional concepts were not sufficient for implementation planning; this provides a closer functional simulation of the existing admin experience before production edits.
- Files: mockups/index.html, mockups/option-b5-full-admin-workflow-parity.html
- Validation: Implemented interactive mock flows for row verify/edit/add-note/delete-hold/restore and modal workflows for missed time, payroll preview/export, AWS settings, holiday pay, schedule tool, and more reports.

- Summary: Added a fourth admin mockup option (B4) that closely mirrors the current Admin View layout while adding per-punch schedule snippets and +/-15 minute sync flags.
- Why: Provides a low-risk visual path for rollout by keeping familiar grouping, controls, and punch rows while exposing schedule alignment at the exact punch level.
- Files: mockups/index.html, mockups/option-b4-current-view-sync.html
- Validation: Confirmed B4 is linked from the mockup index and verified the new file is isolated to the mockups directory.

- Summary: Added three new admin-view mockup options focused on per-punch schedule snippet visibility and out-of-sync highlighting using a +/-15 minute leeway model.
- Why: Provides side-by-side design directions for quickly auditing punch-to-schedule alignment before implementation changes to production files.
- Files: mockups/index.html, mockups/option-b1-row-audit.html, mockups/option-b2-timeline-overlay.html, mockups/option-b3-exception-queue.html
- Validation: Confirmed new mockup files exist, updated the mockup index with navigation cards for each option, and verified changes were isolated to the mockups directory plus changelog documentation.

- Summary: Performed a simplification pass by removing the legacy dark-only override block that had become redundant after token migration, and replaced it with a single shared `.info` rule.
- Why: Reduces CSS size and cascade complexity while preserving identical theme behavior through existing token-based styles.
- Files: src/UserInterface.js
- Validation: Confirmed removed dark override selectors had no remaining unique behavior requirements, added token-based `.info` base styling, and verified diagnostics plus node --check pass.

- Summary: Completed a hardcoded style/color cleanup pass by tokenizing remaining semantic action/button/row states, recent-card accents, iframe and preview-shell inline colors, and AWS error/empty-state inline text colors.
- Why: Eliminates non-standard hardcoded colors outside token definitions so light/dark theming is consistent and easier to maintain without extra runtime logic.
- Files: src/UserInterface.js
- Validation: Replaced remaining selector and inline-style hardcoded hex values with theme variables, verified no non-token hardcoded color selectors remain in targeted sweeps, and confirmed diagnostics plus node --check pass.

- Summary: Standardized element-level color tokens for form fields, picker surfaces, modal secondary/close controls, note surfaces, table row borders, and empty-state text so border/background/text behavior is consistent across light and dark mode.
- Why: Removes remaining hardcoded neutral colors in high-use UI elements, improving visual consistency and reducing dark-mode contrast glitches without adding runtime overhead.
- Files: src/UserInterface.js
- Validation: Added shared field/picker/neutral tokens to both theme roots, migrated targeted selectors and inline empty-state styles to token usage, and confirmed src/UserInterface.js diagnostics plus node --check pass.

- Summary: Completed Zone 5 theme tokenization for the admin dayboard, payroll preview table, holiday matrix surfaces, and AWS settings container, and removed now-redundant dark-only overrides for those selectors.
- Why: Finishes the staged minimal-CSS refactor by collapsing duplicated dark override rules into shared token-based selectors for lower cascade complexity and stable runtime repaint behavior.
- Files: src/UserInterface.js
- Validation: Repaired malformed Zone 5 CSS block boundaries, replaced hardcoded color values with semantic variables, removed matching dark overrides, updated runtime placeholder styles to use tokens, and confirmed src/UserInterface.js passes diagnostics plus node --check.

- Summary: Started zone-by-zone tokenization by converting shared shell/primitives to semantic theme tokens and trimming redundant dark-mode overrides.
- Why: Reduces CSS cascade complexity and runtime styling conflict risk while keeping theme switching fast and visually stable.
- Files: src/UserInterface.js
- Validation: Tokenized shared controls/status/buttons/inputs/modal shell text colors, removed matching dark-only override entries that became redundant, and confirmed diagnostics plus syntax checks pass.

- Summary: Added project-wide light/dark mode support with integrated theme controls, per-user theme persistence, and cross-frame synchronization between the main app, Schedule Tool, and admin report surfaces.
- Why: Enables users to swap all interactive UI to light or dark mode consistently across the application and retain their preference across sessions.
- Files: src/UserInterface.js, src/ScheduleHTML.html, src/Code.js
- Validation: Added theme token layers and runtime toggles, passed theme mode into embedded dialogs/iframes, synced iframe theme updates back to the parent app, and confirmed diagnostics report no errors for all touched files.

- Summary: Reduced theme runtime overhead by removing redundant live cross-frame theme listeners and unused theme read API while preserving per-user persistence and open-time theme alignment.
- Why: Keeps implementation minimal and improves stability/performance by avoiding extra event wiring and parent-frame mutation work.
- Files: src/UserInterface.js, src/ScheduleHTML.html, src/Code.js
- Validation: Removed `timecard-theme-change` emit/listener flow and parent write-back path in schedule iframe, retained server-side theme injection for generated HTML, and confirmed diagnostics/syntax checks pass.

- Summary: Fixed malformed UI scale control CSS introduced during theme edits.
- Why: Prevents style parsing glitches and unintended button coloration/regressions.
- Files: src/UserInterface.js
- Validation: Restored proper rule closure and consistent token-based styling for `ui-scale-step-btn`/`ui-scale-value`; verified diagnostics and syntax checks pass.

- Summary: Aligned the top control pills into a single left-edge stack by placing Display Menu, idle timer pill, and Admin View together with matching widths.
- Why: Ensures consistent edge alignment and equal visual sizing for the requested top-of-page controls.
- Files: src/UserInterface.js
- Validation: Added a shared top-left controls container, removed split left/right absolute button placement, and confirmed diagnostics report no file errors.

- Summary: Repositioned the idle timer into a small inline pill directly below the Display Menu control, removed the manual refresh button, and limited copy to two countdown lines: Auto Refresh and Lock.
- Why: Restores the intended compact pill presentation and keeps timer status consistent and unobtrusive during testing.
- Files: src/UserInterface.js
- Validation: Updated idle timer markup/CSS to inline pill geometry, removed refresh-action elements, normalized countdown copy format, and confirmed diagnostics report no file errors.

- Summary: Restored the top idle timer to a compact floating pill style instead of a full-width banner while keeping always-visible countdown behavior.
- Why: Prevents regression from the expected small pill presentation used during testing.
- Files: src/UserInterface.js
- Validation: Updated idle timer container/button styling to pill geometry, kept always-visible state messaging, and verified diagnostics report no file errors.

- Summary: Made the top idle timer pill always visible on the main page by showing live auto-refresh and lock countdown states instead of hiding the pill before the idle refresh threshold.
- Why: In testing, the timer needed to remain visible at all times so admins can confirm refresh/lock timing behavior without waiting for warning gates.
- Files: src/UserInterface.js
- Validation: Replaced idle hide paths with countdown/status messaging for pre-refresh, paused, offline, and post-refresh states; confirmed diagnostics report no file errors.

- Summary: Simplified main-page idle refresh behavior to auto-refresh every 5 minutes of inactivity and lock the session at 30 minutes, removing separate warning-threshold gating.
- Why: Matches the requested behavior so refresh happens on a strict idle cadence without waiting for an earlier warning-only phase.
- Files: src/UserInterface.js
- Validation: Set fixed idle soft-refresh and lock thresholds in client logic, replaced warning-gate check with soft-refresh gating, and confirmed diagnostics report no file errors.

- Summary: Removed the admin dayboard hour sidebar in the main app and kept employee name/status metadata in a fixed left column beside expected and actual punch tracks across viewport sizes.
- Why: Aligns production UI with the approved A1 review direction for cleaner scan flow while preserving side-by-side lane readability.
- Files: src/UserInterface.js
- Validation: Removed hour-rail markup generation and CSS selectors, kept two-column lane layout at desktop and mobile breakpoints, and verified diagnostics show no file errors.

- Summary: Updated the A1 dayboard mockup to match the current production-style light layout while removing the left hour sidebar, and consolidated mockup review scope to A1 only.
- Why: Supports the requested UI direction review (no hour rail) before applying changes to live project files and removes stale alternative mockups.
- Files: mockups/option-a1-punch-paired.html, mockups/index.html, mockups/option-a-timeline-board.html, mockups/option-a2-punch-timeline.html, mockups/option-a3-dual-track.html, mockups/option-b-split-focus.html, mockups/option-c-dense-grid.html
- Validation: Verified mockups directory now contains only index + A1, updated index links to A1 only, and confirmed edited files applied cleanly.

### Fixed
- Summary: Added a neutral clock-in note message branch for between-shifts cases where an earlier on-duty start has already passed and a later on-duty start is still upcoming.
- Why: The prior wording could read as misleading "early for later shift" guidance when users were between two scheduled on-duty windows after missing an earlier start.
- Files: src/UserInterface.js
- Validation: Updated `getClockNoteRequirement()` decision ordering and rule-table documentation to classify between-shifts timing separately while keeping required-note gating unchanged; confirmed touched-file diagnostics report no errors.

- Summary: Improved 15-minute idle auto-refresh reliability by preventing passive preview/dayboard fetches from blocking refresh and by guarding idle-trigger unsaved-check errors.
- Why: Idle time could continue increasing past the soft-refresh threshold when non-critical background loads were still marked in flight or when unsaved-work checks threw at trigger time.
- Files: src/UserInterface.js
- Validation: Updated `hasUiWorkInFlight(...)` to only treat passive loads as blocking when explicitly requested and wrapped `triggerIdleSafeRefresh(...)` unsaved-work evaluation in a safe error guard.

- Summary: Restored reliable 10-minute idle warning visibility on the main employee page by making idle-banner rendering and unsaved-draft checks fault-tolerant.
- Why: A runtime issue in draft-state evaluation could suppress the idle warning update path, and banner rendering should not depend on optional control lookup.
- Files: src/UserInterface.js
- Validation: Updated `setIdleRefreshBanner(...)` to render when bar/message nodes exist and guard button access, and wrapped idle unsaved-work evaluation in error-safe handling so warning state still updates.

- Summary: Fixed a false "refresh is waiting for current actions to finish" idle message on the main employee page when no action was actually running.
- Why: The top-level Processing indicator was visible on first load, and the idle in-flight guard treated that as active work, which blocked the 15-minute quiet refresh path.
- Files: src/UserInterface.js
- Validation: Hid the top-level loading indicator by default and switched the in-flight loading check to computed visibility so idle refresh only waits when the Processing indicator is truly visible.

- Summary: Standardized idle-session handling across interactive HTML surfaces by introducing a shared idle policy profile and reusable guard behavior in the main app, Schedule Tool, More Reports iframe, and Set Pay Period dialog.
- Why: Keeps stale-data protection consistent project-wide and makes idle behavior easier to tune/reuse from one policy shape instead of per-page ad hoc timings.
- Files: src/Code.js, src/UserInterface.js, src/ScheduleHTML.html
- Validation: Added `getStandardIdlePolicy_()` for shared timing defaults, switched main app and Schedule Tool to policy-driven constants, and added idle banner/lock flows with dirty-safe refresh controls to report/pay-period generated HTML.

- Summary: Added Schedule Tool idle-session refresh management with an inline idle banner and edit-safe refresh behavior that pauses automatic refresh when unsaved schedule edits exist.
- Why: Keeps schedule roster data fresher during long idle sessions while preventing silent overwrites of in-progress schedule edits.
- Files: src/ScheduleHTML.html
- Validation: Added schedule idle timers/activity tracking, in-flight guard flags for save/load/check/refresh operations, manual idle refresh button, and server refresh hydration that applies only when no unsaved local changes are pending.

- Summary: Stopped page scrolling from dismissing the idle refresh sidebar so users can review long sections without clearing the idle refresh prompt.
- Why: Scroll movement was being counted as activity, which hid the idle sidebar too aggressively during read-only navigation.
- Files: src/UserInterface.js
- Validation: Removed `scroll` from idle activity listeners while keeping click/keyboard/touch activity listeners intact.

- Summary: Added a blocking idle-session overlay that requires a full refresh after extended inactivity, with a guarded "Return to editing" path when unsaved drafts are present.
- Why: Prevents stale, long-idle sessions from continuing silently while still protecting users from unexpectedly losing in-progress edits.
- Files: src/UserInterface.js
- Validation: Added idle lock threshold handling, overlay UI state, online-aware refresh button behavior, and full reload unlock flow; confirmed unsaved-draft lock mode offers a non-destructive return option.

- Summary: Added a client-side idle refresh manager with a gray idle banner, a manual "Refresh now" action, and unsaved-edit detection that pauses automatic refresh while users are actively editing notes/time entries.
- Why: Keeps dayboard/status/entry data from going stale during long idle sessions without silently discarding in-progress edits.
- Files: src/UserInterface.js
- Validation: Added idle timers, activity listeners, and a safe refresh path that updates status/recent entries/schedule preview/dayboard only when no dirty drafts are present; manual refresh now prompts before proceeding if unsaved draft state exists.

- Summary: Added a cooldown-guarded global stale punch sweep on admin data loads so open entries older than the 14-hour cap are auto-closed even when the affected employee has not opened the app recently.
- Why: Previously stale auto-close was reliably triggered per-user in status checks, but long-open punches could remain until that specific employee returned; admin/dayboard workflows now quietly reconcile these stale entries.
- Files: src/Code.js
- Validation: Added `maybeAutoCloseStaleEntriesForAdminPath_()` with script lock + script-property cooldown and invoked it from `getAllEntriesForAdminView(...)`, which is used by admin/dayboard fetch paths; verified syntax and completed test deploy via `npm run push:test`.

- Summary: Moved the admin dayboard from inside Admin View to the main page under the signed-in user schedule preview, and now load/render it only for users with admin-view permissions.
- Why: The intended UX is an at-a-glance dashboard on the primary page for admins; non-admin users should not request or render this panel.
- Files: src/UserInterface.js
- Validation: Relocated dayboard markup below the employee schedule cards, removed admin-modal embedding and load triggers, added admin-gated bootstrap/refresh calls on the main page, and confirmed diagnostics are clean.

### Changed
- Summary: Added an admin-only punch-aware dayboard under the Admin View controls that shows who is in now, who clocked in today, today’s schedule chips, and multiple punch sessions adjacent to the expected schedule pills.
- Why: Matches the chosen A1 design direction and gives admins a fast at-a-glance view of current coverage and punch history without leaving the admin modal.
- Files: src/Code.js, src/UserInterface.js
- Validation: Added the new dayboard payload endpoint, client normalization/render/load helpers, admin modal markup and styling, and confirmed both touched files pass `node --check` plus language-server diagnostics with no errors.

### Changed
- Summary: Restyled the A1 punch-paired mockup to better match the Schedule Tool's dark slate theme, compact cards, and status accent colors, and updated the unscheduled example so it only appears as a punch-driven case.
- Why: The mockup now reads closer to the production schedule UI and better reflects the real rule that unscheduled employees surface only when they have punches.
- Files: mockups/option-a1-punch-paired.html
- Validation: Updated the mockup palette, card radii, typography, and state badges, then verified the edited HTML file reports no errors and passes `git diff --check`.

### Changed
- Summary: Expanded the A1 punch-paired mockup roster with additional employee examples, including one employee shown as not scheduled for the day.
- Why: Gives the A1 design a broader set of sample states so the paired expected-vs-actual layout can be reviewed against scheduled, off-duty, and unscheduled cases.
- Files: mockups/option-a1-punch-paired.html
- Validation: Added two new example lanes in the mockup and verified the edited HTML file reports no errors.

### Fixed
- Summary: Split the required clock-in note copy into separate messages for no on-duty shift today, early for a later shift, and late clock-in cases, and removed duplicated punctuation from the shared note helper.
- Why: The previous fallback collapsed different schedule states into one message and rendered awkward punctuation when the reason already included a trailing period.
- Files: src/UserInterface.js
- Validation: Updated `getClockNoteRequirement()` and `buildRequiredNoteMessage()` to branch on on-duty schedule timing, then verified the edited file is syntactically consistent with the existing UI logic.

### Changed
- Summary: Added a persisted `Schedule Snapshot` JSON field to every new `DataEntry` row and the archive copy path, populated from the current schedule state at creation time for regular clock-ins, manual entries, and midnight split rows without adding extra server fetches.
- Why: Captures the schedule active at punch time so payroll/audit workflows can trace which day schedule was in force when the entry was created, even for missed entries and cross-midnight time splits.
- Files: src/Code.js
- Validation: Added the new schema column, centralized snapshot generation with `buildEntryScheduleSnapshot_()`, and passed the snapshot through `buildDataEntryRow()` and the primary insertion paths; confirmed JavaScript syntax validates successfully with `node --check src/Code.js`.

### Fixed
- Summary: Restored the missing client-side `isVerifiedValue(...)` helper in the Admin View script scope so verified-state rendering and actions no longer throw a runtime ReferenceError.
- Why: Recent admin/client paths call `isVerifiedValue` in multiple render and action handlers; without the helper, the UI can fail with `isVerifiedValue is not defined`.
- Files: src/UserInterface.js
- Validation: Reintroduced the helper near other shared client utilities and confirmed diagnostics report no errors in the touched file.

### Changed
- Summary: Split Schedule Tool persistence into two Schedule-sheet keys by storing active roster data in `schedule_state_json` and deleted roster data in `schedule_deleted_employees_json`, and updated the Schedule Tool to lazy-load deleted employees only for explicit deleted-view and check-new-employee flows.
- Why: Reduces default schedule payload size and avoids loading deleted-roster data during normal schedule editing while preserving restore behavior for new-employee checks and deleted-row visibility.
- Files: src/Code.js, src/ScheduleHTML.html
- Validation: Added separate read/write helpers for active/deleted schedule state, added a dedicated `fetchDeletedScheduleEmployees()` endpoint, kept active-only fetch/save responses for normal schedule flow, and confirmed diagnostics show no errors in touched files.
- Summary: Refreshed Schedule Tool location and employee-type filter metadata immediately after lazy-loading deleted employees so deleted-only location/type values can be filtered without requiring another render cycle.
- Why: Prevents deleted employees from being temporarily omitted under certain sidebar filter combinations right after first-time deleted-data load.
- Files: src/ScheduleHTML.html
- Validation: Added post-fetch filter sync calls (`syncKnownLocationsFromData`, `rebuildLocationSelect`, `syncKnownEmployeeTypesFromData`, `rebuildEmployeeTypeFilter`) before sidebar re-render.

### Changed
- Summary: Reworked clock note guidance into a prioritized schedule-aware ruleset with a shared required-note template, adding Backup-required clock-in notes, On-Duty start-window helper text, first-punch late-lunch note gating, and the updated off-schedule phrase.
- Why: Keeps note guidance clear and lightweight for employees while reducing copy maintenance to one required-note template with per-rule reason phrases.
- Files: src/UserInterface.js
- Validation: Refactored `getClockNoteRequirement()` and `updateClockNoteRequirementUi()` to preserve existing submit flow, confirmed helper text now renders for informational and required states, and verified touched file diagnostics report no errors.

### Changed
- Summary: Expanded the Schedule Tool Add Employee modal so admins pick a start time and can optionally check extra days, then click an employee to auto-fill a full shift based on workweek rules (CA=8 hours, AWS=10 hours).
- Why: Replaces the old single 08:00 write with a faster onboarding flow that applies complete shifts consistently while preserving manual control over start hour and extra target days.
- Files: src/ScheduleHTML.html
- Validation: Added modal start-time/day controls, per-employee CA/AWS duration indicators, deterministic auto-fill assignment with 6th-hour lunch insertion (`L`), midnight rollover into following day, overwrite behavior for existing statuses, and a single post-apply render/dirty-state update.

### Changed
- Summary: Updated Schedule Tool uncovered-shift logic so only Driver employees count toward O/B coverage; Office employees remain visible/editable but no longer reduce uncovered totals.
- Why: Aligns uncovered calculations with dispatch coverage rules where only Driver staffing should satisfy slot coverage.
- Files: src/ScheduleHTML.html
- Validation: Added a dedicated driver-only day coverage set in render flow and switched uncovered evaluation to that set while preserving existing table rendering and status cycle behavior.

### Changed
- Summary: Added dynamic employee-type checkboxes under Show deleted in the Schedule Tool sidebar, auto-populated from schedule employee records and applied as an active visibility filter for both schedule columns and sidebar employee lists.
- Why: Lets admins quickly focus views by employee type (currently Driver and Office) while keeping the filter resilient to additional type values present in saved employee data.
- Files: src/ScheduleHTML.html
- Validation: Added type-filter UI rendering and state management, wired type checks into both filtered schedule data and sidebar deleted/active lists, and confirmed src/ScheduleHTML.html diagnostics report no errors.

### Changed
- Summary: Added a third schedule status `L` (Lunch) to the Schedule Tool edit cycle, save payload path, and schedule preview rendering, and introduced employee type metadata (`Office` or `Driver`) with a new `Change Type` submenu in the employee action menu.
- Why: Supports explicit lunch-state scheduling and allows admins to categorize employees directly from the existing sidebar dropdown workflow without schema-version changes.
- Files: src/ScheduleHTML.html, src/Code.js, src/UserInterface.js
- Validation: Updated status validation/cycling/rendering and warm-yellow Lunch styling in the Schedule Tool, extended server/client schedule segment normalization to preserve/render Lunch labels, added employeeType normalization/defaulting on client and server, placed `Change Type` beneath `Change Workweek` and above `Delete`, and verified no schema bump (remains `schemaVersion: 1`).

### Changed
- Summary: Performed a calendar-picker cleanup pass by removing unused legacy day-scan helper functions and simplifying the manual range helper text to remove the old "highlighted in red and rejected on submit" sentence.
- Why: The removed helper functions were no longer referenced after moving to date-only disable predicates, and the previous helper sentence no longer matches the streamlined picker guidance.
- Files: src/UserInterface.js
- Validation: Confirmed no remaining call sites for removed picker helpers and retained active date-disable logic on current flatpickr instances.

### Changed
- Summary: Standardized picker calendar date disabling so add/edit time pickers now disable only out-of-range dates (not times), and aligned edit-date bounds to payroll start through today.
- Why: Restores simple calendar day blocking with clearer behavior while keeping time validation in red-message/apply-submit checks instead of hard-locking time selectors.
- Files: src/UserInterface.js
- Validation: Reviewed existing range logic (`getManualAllowedWindow`, `getActivePayPeriodBounds`) and legacy day-disable helpers, then added a shared date-only disable predicate used by manual and admin flatpickr instances.

### Changed
- Summary: Upgraded the Admin Edit Times modal to run live rule-specific validation before Apply (including overlap checks) and to keep Apply disabled until all rules pass, matching missed-time picker behavior.
- Why: Ensures admins see the exact failed rule while adjusting times instead of learning about overlap/range failures only after clicking Apply.
- Files: src/UserInterface.js
- Validation: Added shared admin time-edit validation state helper, wired it into live picker/input events and Apply-click guard, and kept red field highlighting + message updates synchronized with button disable state.

### Changed
- Summary: Replaced generic red manual picker validation text with rule-specific messages so users now see the exact failing condition (before/after allowed range, overlap, open-entry boundary, missing Clock In, or 14-hour cap overflow).
- Why: The prior message bundled multiple rules into one sentence, which made it unclear what needed to be fixed.
- Files: src/UserInterface.js
- Validation: Added explicit invalid-reason helpers for manual Clock In/Clock Out checks and wired them into the existing red hint flow while preserving submit-disable behavior for invalid selections.

### Changed
- Summary: Locked background scrolling whenever the manual date/time entry modal or admin time-edit modal is open, and standardized both picker modals to use the top-right `x` close control while removing their inline Cancel buttons.
- Why: Prevents page movement behind active picker dialogs and aligns date/time modal close behavior with the rest of the app's modal UX.
- Files: src/UserInterface.js
- Validation: Added modal-open body scroll-lock toggling in open/close handlers, updated modal markup to use `modal-close-x`, removed Cancel actions from both picker modals, and confirmed diagnostics report no file errors.

### Changed
- Summary: Reworked the manual/admin time pickers to behave like Google Calendar by allowing out-of-range values to be selected without forcing them back to valid min/max boundaries, while keeping red invalid highlighting and submit/apply disabling until the fields are valid.
- Why: The old flatpickr flow was forcing date/time choices and making the UI feel restrictive and messy; the new flow keeps the existing rejection message as the fallback explanation but lets users pick a value first and then reject it on submit when it is actually invalid.
- Files: src/UserInterface.js
- Validation: Updated the picker initialization to stop locking min/max dates, default new entries to today 8:00 AM to 1:00 PM, preserve selected admin-edit values, and keep Submit/Apply disabled until the selected values pass validation. Verified the file still parses cleanly and the project deploy check runs successfully.

### Changed
- Summary: Removed first-load clock-in note-requirement lag by preloading the signed-in employee schedule preview into initial HTML and using it for immediate client-side gating before async schedule refresh completes.
- Why: Prevents delayed transitions in required vs not-required note state that previously depended on a post-load RPC round trip.
- Files: src/Code.js, src/UserInterface.js
- Validation: `doGet()` now passes preloaded schedule preview into `createMobileHtml(...)`, client initializes schedule state from that payload on boot, and the existing async refresh path remains for reconciliation.

### Changed
- Summary: Updated employee schedule preview segments to render in chronological day order with contiguous split blocks (for example separate overnight and evening Backup segments), and stack each time block pill vertically per day.
- Why: Better mirrors how shifts appear on the schedule timeline and avoids collapsing non-contiguous periods into one misleading range.
- Files: src/Code.js, src/UserInterface.js
- Validation: Reworked day-segment builder to emit contiguous O/B runs in start-time order and adjusted schedule pill layout to column flow so each block appears on its own line.

### Changed
- Summary: Added UI-only note gating for clock actions so clock-in requires a note when no On Duty schedule window is within +/-15 minutes, and clock-out requires a note once an open shift exceeds 5 hours.
- Why: Provides immediate employee guidance for off-schedule starts and long open-shift closures while keeping enforcement client-side only as requested.
- Files: src/UserInterface.js
- Validation: Wired note requirement checks into schedule preview updates, recent-entry refreshes, notes input typing, status refresh, and clock-toggle submit flow; confirmed no server-side verification changes were introduced.
- Summary: Refined clock note UX to keep note input placeholders fixed (`Clock in note`/`Clock out note`), moved requirement guidance to the red helper text, and added a first-load clock-out fallback check from the current status text to prevent delayed disable.
- Why: Keeps the input box text simple while making requirement messaging explicit below the field and tightening initial load behavior before recent-entry hydration completes.
- Files: src/UserInterface.js
- Validation: Confirmed the 5+ hour clock-out requirement now applies from either hydrated open-entry data or parsed status text and the helper text shows the full missed-break instruction copy.

### Changed
- Summary: Added an employee schedule preview directly below the clock button with today/tomorrow summaries, On Duty vs Backup color-coded pills, and a read-only full-week modal opened from the schedule pills.
- Why: Gives employees immediate visibility into current and next-day schedule expectations without opening admin-only tools, while preserving clear fallback messaging when no shift exists.
- Files: src/Code.js, src/UserInterface.js
- Validation: Added a current-user-only schedule preview RPC that reuses existing schedule normalization/roster helpers, wired client rendering into startup + refresh + clock-toggle success flows, and verified touched files pass diagnostics checks.

### Changed
- Summary: Made the Admin View employee name grouping row stay sticky at the top while scrolling long entry lists.
- Why: Keeps user context visible during long-scroll review and edit workflows without changing row actions or grouping logic.
- Files: src/UserInterface.js
- Validation: Added CSS-only sticky positioning on `.admin-group-row td` with top anchoring and layering; confirmed existing admin list scroll container (`overflow:auto; max-height:60vh`) already provides the sticky context.

### Changed
- Summary: Set the payroll PDF export to render in landscape A4 orientation and widened the HTML table layout so the 14-day summary remains readable in exported PDFs.
- Why: The payroll export was previously using a portrait default that compressed the 15-column summary, making the generated report harder to read and print.
- Files: src/Code.js
- Validation: Updated the PDF HTML `@page` rule and table sizing in `buildPayrollPdfHtml()`, and verified the export path still passes through the same preview cache and Drive-save flow without altering the actual payroll logic.

### Changed
- Summary: Auto-bootstrap schedule roster membership when the saved schedule is blank or missing the active user so the app discovers employees before admin or recent-entry loads.
- Why: Prevents a brand-new or empty schedule state from remaining stale; the schedule now self-heals once by scanning DataEntry and Archive for missing employee emails before data is rendered.
- Files: src/Code.js
- Validation: Verified the new bootstrap helper is called from the admin load path, the schedule tool data fetch, and the current-user recent-entry loaders, and confirmed the file remains syntactically valid with a focused parse check.

### Changed
- Summary: Limited all add-note inputs in the HTML interface to 150 characters using native maxlength attributes across employee and admin views.
- Why: Enforces a consistent lightweight client-side note length cap without adding server validation or extra client logic.
- Files: src/UserInterface.js
- Validation: Confirmed maxlength="150" is applied to clock note, manual entry note, recent add-note composers (table/card), and admin preview add-note textarea templates.

### Changed
- Summary: Started entryId-only mutation hardening by removing row-fallback targeting in server edit paths, threading entryId through recent/admin/clock-out UI calls, and switching interactive add-entry writes to append behavior instead of chronological row insertion.
- Why: Prevents mis-targeted edits when rows shift, enforces entryId as the canonical mutation key, and reduces mid-operation row movement caused by insert-time reordering.
- Files: src/Code.js, src/UserInterface.js
- Validation: Verified diagnostics show no errors in both touched files and ran targeted searches confirming no remaining interactive insert-sort call sites and no UI empty-string entryId payload fallbacks.

### Changed
- Summary: Updated the recent-entry and admin add-note controls so a second click while the composer is open behaves like pressing Enter and saves the draft immediately.
- Why: Users can now save a note either by hitting Enter or by clicking the add-note button again after typing, which reduces friction without changing the normal open-and-type flow.
- Files: src/UserInterface.js
- Validation: Confirmed both note composer handlers now check for an open composer with text and fall back to the existing save path; JavaScript diagnostics remain clean.

### Changed
- Summary: Added explicit optimistic UI guidance to the project agent rules so future UI work follows a consistent fast-feedback, pending-state, and rollback pattern.
- Why: The codebase increasingly relies on immediate row-level feedback and in-flight state handling; documenting those expectations avoids regressions and keeps actions consistent across admin and clock workflows.
- Files: AGENTS.md
- Validation: Updated the agent guidance with optimistic UI rules, pending-state expectations, rollback requirements, and destructive-action hold patterns.

### Added
- Summary: Added a manual "Check for new employees" action to the Schedule Tool that discovers missing employee emails and reports exactly who was added.
- Why: Keeps new employee discovery explicit instead of mutating schedule membership during normal load/save flows.
- Files: src/Code.js, src/ScheduleHTML.html
- Validation: Wired the new server action and client button/status path, then verified the touched files parse cleanly.

### Changed
- Summary: Compressed the admin entry action area into a single column so the add-note and delete/restore controls share the same cell and the row no longer carries an empty spacer cell.
- Why: Removes wasted horizontal space around the delete/restore icon column while keeping the same action behavior and row permissions.
- Files: src/UserInterface.js
- Validation: Updated the admin table row builder and header/empty-state colspans to 5 columns, then prepared for a test deployment check.

### Changed
- Summary: Replaced admin row delete/restore confirm dialogs with a 3-second press-and-hold interaction that shows a rotating countdown ring around the action icon while keeping optimistic pending states.
- Why: Prevents accidental destructive taps/clicks, removes blocking browser confirm prompts, and preserves the fast optimistic UI feel for admin actions.
- Files: src/UserInterface.js
- Validation: Verified delete/restore now trigger only after hold duration, release/cancel before 3 seconds does not submit, both actions remain in the same final column with icon swap by deleted state, and existing pending chip/status flow remains intact.
- Summary: Refined admin hold affordance into a full 3-second progress spinner that visibly fills to complete before delete/restore executes, while preserving the same hold timing and optimistic state flow.
- Why: The prior ring read as a thin rotating accent at different UI scales; a fill-to-complete spinner makes progress duration obvious and reduces ambiguity for destructive actions.
- Files: src/UserInterface.js
- Validation: Replaced the hold ring with a schedule-style SVG track/progress asset tied to the hold button size, wired 3-second stroke-dash fill animation on hold class, and confirmed src/UserInterface.js diagnostics report no errors.
- Summary: Simplified the admin hold spinner sizing model so icon and ring remain paired as one visual asset by using fixed SVG ring geometry inside the shared hold container.
- Why: Rem-based SVG radius/stroke overrides introduced drift between icon and ring proportions; fixed viewBox geometry scales consistently with the container and keeps the implementation minimal.
- Files: src/UserInterface.js
- Validation: Removed CSS geometry overrides (`r`/`stroke-width`) from the ring class, retained 3-second fill behavior, tied icon size to hold-size variable, and confirmed src/UserInterface.js diagnostics report no errors.
- Summary: Fixed the Admin View active-pay-period filter so it uses the configured pay-period end date instead of the current day.
- Why: The admin row list was leaking entries after the configured end date because the client-side bounds helper had been widened to today during the manual edit-range refactor.
- Files: src/UserInterface.js
- Validation: Updated the filter helper to use the preloaded active pay-period end label and kept the existing manual-entry fallback path intact.
- Summary: Updated the Schedule Tool to use the normalized email address as the employee identifier throughout the UI while showing a short local-part label for readability.
- Why: Keeps the schedule roster keyed by the canonical email value and avoids relying on a separate display name field for lookups or mutations.
- Files: src/ScheduleHTML.html
- Validation: Confirmed the schedule table, sidebar summary, and add-employee modal now render readable labels while still using email-based identity for edits and hover behavior.
- Summary: Standardized fast-feel client feedback for high-frequency actions by introducing shared pending-action helpers, instant clock-toggle feedback messaging, and visible row-level pending states for admin missed-time/create/delete/restore flows.
- Why: Reduces perceived latency by acknowledging clicks immediately, prevents duplicate in-flight actions, and makes optimistic/admin server-roundtrip states explicit in the rendered UI.
- Files: src/UserInterface.js
- Validation: Verified src/UserInterface.js diagnostics report no syntax errors and confirmed pending row/render paths are wired for optimistic missed-time creation plus delete/restore in-flight states.
- Summary: Consolidated schedule persistence into a single `schedule_state_json` blob with active `Employee_data` and `deleted_employee_data` arrays, plus AWS fields stored on each employee record.
- Why: Removes split schedule keys, makes email the stable employee identifier, and keeps deleted employees recoverable without hard deletion.
- Files: src/Code.js, src/ScheduleHTML.html, src/TestEnviromentReset.js
- Validation: Updated schedule load/save hydration, AWS derivation, deleted-employee move/restore flows, and test reset cleanup; confirmed `src/Code.js`, `src/ScheduleHTML.html`, and `src/TestEnviromentReset.js` have no syntax errors.
- Summary: Updated Schedule Tool autosave to run only after in-memory edits and disabled the Save button when there are no unsaved changes.
- Why: Prevents unnecessary save attempts before edits and keeps manual save behavior consistent with edit-driven persistence.
- Files: src/ScheduleHTML.html
- Validation: Verified mutation paths mark the schedule dirty, countdown idles with "Waiting for changes" until edits occur, clean manual save is skipped, and successful saves clear dirty state and disable Save again.

### Added
- Summary: Added an Admin View Schedule Tool launch path with a near full-screen modal/iframe container and permission gating.
- Why: Allows schedule management to be opened directly from Admin workflows with maximum usable screen space.
- Files: src/UserInterface.js, src/Code.js
- Validation: Confirmed new toolbar button wiring, permission guards, modal open/close handlers, and server HTML loader method are present.

### Changed
- Summary: Migrated AWS config and employee email cache persistence from Script Properties to the new Schedule worksheet key/value storage.
- Why: Moves schedule-adjacent source data into sheet-backed storage for v3 direction and removes dependency on Script Properties for these domains.
- Files: src/Code.js
- Validation: Updated read/write paths for getAWSConfig/buildAndCacheAWSConfig/saveAWSConfigFromWeb and employee cache helpers to use Schedule sheet settings.
- Summary: Wired Schedule Tool save/load RPCs to persist and retrieve schedule array data from the Schedule worksheet.
- Why: Replaces in-memory placeholder behavior with durable sheet-backed persistence.
- Files: src/ScheduleHTML.html, src/Code.js
- Validation: Implemented fetchScheduleToolData/saveScheduleToolData server methods and client-side google.script.run handlers.
- Summary: Schedule fetch now auto-adds missing users by scanning DataEntry and Archive emails and appending blank employee schedule rows.
- Why: Keeps Schedule Tool roster aligned with real time-entry users without requiring manual first-time seeding.
- Files: src/Code.js
- Validation: Added checkForNewUsers_ helper, invoked it from fetchScheduleToolData, and persist updated schedule payload when new users are discovered.
- Summary: Optimized the doGet hot path to avoid full-sheet `getDataRange()` reads for employee status/history lookup.
- Why: Large DataEntry used-ranges can make web app loads stall for over a minute when doGet scans unnecessary columns/cells.
- Files: src/Code.js
- Validation: Updated getEmployeeEntries and findLatestEmployeeEntry to read only `lastRow` and `DATA_COL_COUNT` columns, then verified diagnostics are clean.

### Fixed
- Summary: Removed the redundant schedule-array `awsEnabled` flag and made `workweek` the single source of truth for CA/AWS state.
- Why: The schedule array stored the same decision in two places, which caused the sidebar to show the wrong label when the payload carried conflicting values.
- Files: src/Code.js, src/ScheduleHTML.html
- Validation: Updated the normalization and AWS config application paths to write only `workweek`, then verified the project still deploys via `npm run push:test`.
- Summary: Fixed test environment reset to restore active pay period script properties from generated CSV suggested dates after clearing transient state.
- Why: Reset flow cleared `activePayPeriodStartDate`/`activePayPeriodEndDate` but never reapplied parsed fixture dates, causing fallback drift to a current-date 14-day range.
- Files: src/TestEnviromentReset.js
- Validation: Verified reset flow now calls `setActivePayPeriod(parsed.startDate, parsed.endDate)` after row load/flush and keeps MM/dd/yyyy property formatting via existing setter.
- Summary: Updated the test environment reset flow to clear Schedule-backed state and stale pay-period preview properties, then repopulate only DataEntry test rows.
- Why: The reset helper was still leaving Schedule worksheet data and script-property pay-period state behind, which made the new schedule storage model incompatible with a clean test reset.
- Files: src/TestEnviromentReset.js
- Validation: Ran `npm run push:test` successfully after the change to confirm the updated reset code deployed cleanly.
- Summary: Fixed clasp environment switching to read env source files from `clasp.test.json`/`clasp.live.json`, write the active target to `.clasp.json`, and corrected the missing-config error message.
- Why: The switch script previously looked for wrong source filenames and then regressed by writing to `clasp.json`, which caused clasp to fail with "Project settings not found."
- Files: clasp-env.mjs
- Validation: Ran `node clasp-env.mjs test && node clasp-env.mjs status && node clasp-env.mjs live` to confirm switching works and the active config is restored.

### Removed
- Summary: Replaced legacy src/ScheduleHTML.js prototype artifact with an Apps Script HTML file.
- Why: Prevents invalid JS source and enables HtmlService file loading.
- Files: ScheduleHTML.js, src/ScheduleHTML.html
- Validation: Renamed file into HtmlService-compatible extension and updated server loading path.

## [2.2.1] - 2026-08-05

### Added
- _None yet._

### Changed
- Summary: Hardened automated release commands to clear injected Git author/committer environment variables before running version and git steps.
- Why: Prevents signed release commits from failing when editor tooling injects generic identity values (for example GitHub noreply committer values).
- Files: run-release.mjs
- Validation: Verified release script now runs all child commands with sanitized env and no inherited GIT_AUTHOR/GIT_COMMITTER overrides.

### Fixed
- Summary: Preserved Entry ID values when archiving entries so archived rows keep the same identifier as their DataEntry source.
- Why: Archive rows previously lost the new Entry ID column and could not carry the same identifier forward for downstream review or matching.
- Files: src/Code.js
- Validation: Reviewed the archive row construction and header/schema setup paths to confirm Entry ID is now included in archived payloads and archive results.

### Removed
- _None yet._

## [2.1.0] - 2026-08-05

### Changed
- No documented changes were recorded in Unreleased before this release.

## [2.0.1] - 2026-07-30

### Added
- _None yet._

### Changed
- _None yet._

### Fixed
- Summary: Fixed push prerelease bumping so stable versions advance to the next patch prerelease.
- Why: Prevents patch release collisions with existing tags (for example trying to re-tag v2.0.0) and keeps semantic release progression aligned.
- Files: bump-push-version.mjs
- Validation: Verified bump logic now maps stable X.Y.Z to X.Y.(Z+1)-push.0 and existing X.Y.Z-push.N to X.Y.Z-push.(N+1).

### Removed
- _None yet._

## [2.0.0] - 2026-07-30

### Added
- _None yet._

### Changed
- _None yet._

### Fixed
- Summary: Fixed Admin View verify toggle updates by correctly mapping batch verify responses back to row indices.
- Why: Verify actions were being reverted in the UI because batch responses did not include row identifiers, causing every row to be treated as a failed update.
- Files: src/Code.js, src/UserInterface.js
- Validation: Verified the batch response now returns rowIndex per action, client mapping uses those rowIndex values, and failure/debug messages now include explicit server reason text.
- Summary: Hardened Admin View verify UI persistence when batch responses are partial or mixed.
- Why: Some successful server updates could still appear unsaved in the UI when response payload fields were incomplete or when mixed failures were masked by a generic success message.
- Files: src/UserInterface.js
- Validation: Added fallback result mapping by action position, fallback verified-state assignment from requested value, and accurate mixed-result status messaging.

### Removed
- _None yet._

## [2.0.0] - 2026-07-30

### Changed
- No documented changes were recorded in Unreleased before this release.

## Entry Template (copy into Unreleased)

### Changed
- Summary: <short description of what changed>
- Why: <reason for the change>
- Files: <comma-separated file paths>
- Validation: <tests/checks/run steps performed>
