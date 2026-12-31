# Changelog

All notable changes to Quill Sync are documented here.

## [Unreleased] - 2026-12-31 (ring series management)

Closes #2.

### Added

- Ring series import on the Data tab: a CSV or tab-separated file with the columns `ring_size`, `series_start` and `series_end`, holding current and used-up strings together. Each import replaces the series stored before, and a report lists the series imported, repeated rows left out, rows refused with the reason, and any series that overlap with different sizes.
- A ring series list on the Data tab, hidden by default, where a series can be added, edited or deleted on the device.
- A ring size for each species, for full-grown birds and for pulli (age code 1 only). The sizes are built into the app (`RING_SIZES`) and are shown in the Species Reference list. Sparrowhawk takes D or E depending on sex: either is accepted and a reminder is shown.
- Ring size check for ring types N and R: an error when the ring belongs to a series of a size the species does not take.
- A warning for ring type N when the ring is not in any stored series, and for ring type R when the ring is in neither the individuals table nor any stored series.
- Next ring offer on the Entry tab: once the species and ring type N are entered, the next ring of the right size is shown under the Ring Number field to tap. It follows the string in use for each size from the first new ring of that size in the session, and offers the lowest number not in a saved entry, the individuals table or another bird slot, so it stays correct when slots are saved out of order.

### Changed

- Ring series are Reference Data, shared across sessions, and are removed by Clear Reference Data and Reset All. They are no longer part of a session record.
- Under each field, an error is now shown in preference to a warning when both apply.
- The Clear Session Records message now says that a new session must be started before entering birds. It previously said a blank session for today would be started.

### Removed

- The Ring Series Shortcut card on the Session tab (one prefix and one last number per session) and the Fill Next Ring Now button.

### Fixed

- The ring series no longer advances on every save. Previously it moved on after any saved entry, including ring type R and rings from a different series.

### Notes

- Ring series checks and the next ring offer are off until at least one ring series is stored.
- A prefix and last number saved with a session by an earlier version are ignored.
- Nothing is carried over between sessions: a new session asks for the first ring of each size again.

## [Unreleased] - 2026-12-30 (sessions: fixed site, date and trapping method)

### Added

- Trapping method, chosen per session from a fixed list: Mist net, Potter trap, Nestbox.
- Site Name is chosen from a fixed list of the lab's sites, with "Other" to type a new one.
- The Entry tab is blocked until a session with a site and a trapping method has been started, and shows a "No session started" message with a button to the Session tab.
- A reference line above the entry form showing the current session's site, trapping method and date; the header shows them too.
- A Remove button on stored sessions that hold no entry records.
- A "Save ring series" button on the Ring Series Shortcut card.

### Changed

- Site, date and trapping method are required to create a session and are fixed once it is created. They can no longer be edited, per session or per bird.
- The Session tab is reorganised: a read-only Current Session summary, a separate Start a New Session form, and the Stored Sessions list with the current session clearly marked.
- The export's `location` column (column 2) now holds the session's site name, matching the lab's existing records (for example `rabbitEnclosure`). It previously held a free-text per-bird location.
- The export's `site` column is replaced, in the same position, by `trappingMethod`.

### Removed

- "Default Location" on the Session tab and the free-text per-bird Location field on the Entry tab.
- The "Save Session" button, and editing of site and date on an existing session.
- The automatic blank session at first launch.

### Notes

- Entries saved by earlier versions export their stored site name as `location` and a blank `trappingMethod`. Sessions from earlier versions that have no trapping method cannot take new entries; start a new session instead.

## [Unreleased] - 2026-12-30 (edit entries and third slot)

Closes #5.

### Added

- Edit a saved entry from the Records tab. The fields open in the record view, separately from the Entry tab. Save changes overwrites the entry in place, keeping its date, time and session; Cancel edit discards the changes.
- A backup CSV named `entry_edit_YYYY-MM-DD-HH-MM-SS.csv` is downloaded for each edit.
- An edited entry is checked against what was known when it was caught (the imported table and earlier entries), with the same required fields as a new entry.
- After an edit or a delete, other stored entries for the same ring are re-checked and their status updated.
- An optional third bird slot, R3, shown with "＋ R3" on the toggle bar and hidden with "－ R3". It cannot be hidden while it holds an unsaved bird, and the choice is remembered on the device. It uses a neutral colour that stays distinct from the blue and orange of R1 and R2 for colour-blind users.

### Not changed

- The ring series still advances on every save. Making it advance only for new rings from the matching series is held for the ring series work in #2.
- No "+ New Entry" button was added: the form already clears and is ready after each save.

## [Unreleased] - 2026-12-30 (same-day retraps and learning from entries)

Closes #3.

### Added

- A note under Ring Number when the ring has already been entered on the same date: "This bird was caught today at 09:10".
- Sex learned from an entry: when a bird has no sex on record (blank or U), the first entry sexed by a certain method sets it, and later entries are checked against it. A guess (method G) is never used.
- Age learned from an entry: when a bird's hatch year is not known exactly, an entry with an informative age (1, 3, 3J, 4, 5 or 6) fills it in or narrows it, and later entries are checked against it.

### Changed

- "Flagged" in session statistics now counts entries saved with a warning as well as those saved with an error.
- README: new sections on what the app learns during a session and on same-day retraps.

### Notes

- Nothing already known about a bird is overwritten by an entry; a disagreeing entry is flagged when entered.
- Entries already saved are not re-checked when an individuals table is imported afterwards. Import the table before a session starts.

## [Unreleased] - 2026-12-30 (individuals import and age checking)

### Fixed

- Retrap age checking now follows the BTO age code definitions and matches `estimate_hatch_year()` in `build_individuals_table.py`. Previously the app treated codes 4, 5 and 6 as "hatched this year", so it accepted impossible ages and suggested wrong ones. Closes #6.
- The individuals import silently dropped `n_records`, `ring_type_first`, `hatch_year` and `hatch_year_exact` because the column names did not match, which switched off age checking for every imported bird.
- The "Generated …" footer line and the row with ring number `NA` were imported as birds.
- Age code 3J no longer loses its hatch year.

### Added

- The import reads the columns of `build_individuals_table.py` as written, including `hatch_year` values of the form `before 2023`.
- A second import for the `nestlings_never_resighted` sheet, so nestlings are known the first time they are retrapped.
- An import report: birds imported, how many were replaced, rows skipped and why, and any expected column not found.
- Seasonal age warnings on every entry, including new birds and retraps not in the individuals table: age 4 from January to May, age 6 from September to December, and a moult check for a 4 or a 6 from June to August ("Check the moult status. Are you sure this bird is a 4 and not a 6?").
- A warning on any entry aged 5 and dated July to December: "Are you certain this bird was hatched last calendar year?" From October it adds that a 5 is highly unusual, as the complete moult is normally over.
- A warning when a retrapped bird is marked with a sex or species conflict in the imported table, showing the conflict details.

### Removed

- Age codes 7, 8 and 9 from the age dropdown, and the warning that went with them. Codes above 6 are not used for passerines in the field.

### Changed

- Each import now replaces everything previously imported from that sheet, instead of merging.
- Retrap age rule: age is scored from plumage, so the app only rejects an age that is impossible for the bird's known hatch year or not used at that time of year. January to May: 5 for a bird hatched last year, 6 for older birds. June to August is a transition in which 4, 5 and 6 are accepted, because birds finish moulting at different times. September to December: 4 for any bird not hatched that year, 5 allowed with a warning for a bird that could have hatched last year, and never 6.
- A sexing method of G (guess) no longer raises a sex mismatch, and a guessed sex is not taken as a bird's sex when the bird is known only from entry records.
- PIT tags are converted to upper case on import.
- README: Individuals Database and Age Code Logic sections rewritten; validation table updated.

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
