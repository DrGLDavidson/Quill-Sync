# Changelog

All notable changes to Quill Sync are documented here.

## [Unreleased] - 2026-12-30

### Added

- Save is greyed out until the required fields are complete: initials, species, ring type, ring number, age, sex, sexing method (when sex is M or F), wing, weight and fecal sample, plus PIT tag and PIT type for `GRETI` and `BLUTI`. A yellow warning line above the button lists what is still needed.
- "Missed" option for wing, weight, PIT tag and PIT type, for birds that escape or are released before the data is taken. Stored and exported as `Missed`.
- "Could not tag" option for PIT type, stored and exported as `Could not tag` in both PIT columns.
- Same Day Retraps (SDRs) count in session statistics: each repeat capture of a ring number within the session counts once.
- Fecal sample codes: X (none), N (neat), R (RNA Shield), G (glycerol).
- Daylight theme (dark text on light surfaces) for bright outdoor conditions, switched with a ☀ / ☾ button in the header. The choice is remembered on the device; dark remains the default.

### Changed

- The Save button is the same colour for both slots and reads "Save R1" or "Save R2".
- Ring Type starts blank and must be chosen (previously defaulted to N).
- Initials return to blank after every save and must be chosen for each bird.
- PIT Tagged in statistics, and the PIT tag held for an individual, ignore Missed and Could not tag.
- Main tabs are larger, bold and in capitals.
- Export CSV and Refresh on the Records tab are now coloured (green and blue) so they stand out from the background.
- Status colours (OK, warning, error) changed in both themes to stay distinguishable with red-green colour blindness: teal for OK, yellow or amber for warnings, red or crimson for errors.
- Status is no longer shown by colour alone: the Records list shows ✓, ⚠ or ⛔ in place of a coloured dot, and field flags and status messages carry the same symbols.
- README updated for all of the above.

### Removed

- "Assign to toggle bar" on the Session tab. R1 and R2 are now two bird slots; the ringer is chosen per bird.
- Fecal sample options Y (yes) and N (no). Entries saved earlier keep their stored value; `N` now means neat.

## [Unreleased] - 2026-12-29

### Added

- A **Data** tab showing everything stored on the device across all sessions: a data summary (sessions, entry records, individuals, date range, reference data counts, storage used), in-app definitions, the individuals import, and the Danger Zone.
- In-app definitions of the three data types: Entry Records, Session Records and Reference Data (imported individuals, species reference list, ringer list).
- Danger Zone actions: Clear Entry Records (all sessions), Clear Session Records (blocked while entry records remain), Clear Reference Data, and Reset All.
- A confirmation dialog for every destructive action, stating what will be deleted and that it cannot be undone. Reset All requires typing `RESET`.
- Success or failure feedback after each destructive action.
- A heading on the Records tab showing the selected session ID and its entry record count.
- Sessions are now one visit to one site on one date, with IDs such as `Session_2026-12-01_Wicken-Fen`, so two sites can be worked on the same date.
- A Stored Sessions list on the Session tab: tap a session to make it the current session.
- A New Session form (site, date, default location). New sessions start blank.
- A warning before switching or starting a session while an entry is in progress.
- "Export started. Check the file is in Downloads." message after Export CSV.
- Deleting a single entry record now needs two separate warnings, each with its own tap.
- A "Clear this session's entries" button on the Records tab, with the same two warnings.
- A warning on the Danger Zone and on every deletion: do not delete entries or sessions until an updated individuals table has been imported.

### Changed

- Tab order is now Entry, Records, Session, Data. The tabs sit directly below the header.
- The Ringer 1 / Ringer 2 toggle bar now sits below the tabs and is shown only on the Entry tab. In-progress entries for both ringers are still held when switching to another tab and back.
- The Individuals tab has been merged into the Data tab. The individuals list is hidden by default behind a Show individuals button.
- The Danger Zone has moved from the Session tab to the Data tab.
- The `sessionId` column in exported CSVs now holds the full session ID (date and site) instead of the date alone. The `date` and `site` columns are unchanged.
- Site name and session date are locked once a session has entry records; they remain editable before the first entry.
- Sessions and entry records saved by earlier versions are converted automatically, using each entry's own date and site.
- Session saves and export feedback use in-app messages instead of browser alerts.
- Export CSV with no entry records in the current session now shows a message instead of downloading an empty file.
- README updated for all of the above, and corrected: 53 default species (previously stated 46), with the species list matching the app.

### Removed

- Choosing a session by changing the Session Date picker; sessions are now chosen from the Stored Sessions list.
- The old Clear Records and Reset All buttons on the Session tab and the Clear Imported button. Their functions are covered by the Danger Zone and the Records tab.

## [Unreleased] - 2026-09-27

### Added

- Multiple date-keyed sessions stored as `Session_YYYY-MM-DD`.
- Separate Entry Date and Entry Time fields, populated from the selected session and the device's local clock.
- A Save Session button for saving session details and assigned initials.
- Session IDs in exported CSV records.
- Automatic per-entry CSV backup after every successful save.
- Entry backup filenames using the format `entry_save_YYYY-MM-DD-HH-MM-SS.csv`.
- Timestamped full-session CSV export from the Records tab.
- Session export filenames using the format `Quill_Sync_Records_YYYY-MM-DD-HH-MM-SS.csv`.

### Changed

- Records, statistics, duplicate checks, and session exports now use the currently selected session.
- CSV generation now uses a shared download helper for individual-entry and full-session exports.
- README documentation now explains local browser storage, CSV backups, browser-controlled download locations, and recommended field backup procedures.

### Notes

- Records are stored locally in browser `localStorage` and remain available offline.
- The browser controls the download folder; the application cannot choose an arbitrary filesystem path.
- Session exports should still be copied to a second device or drive when possible.
