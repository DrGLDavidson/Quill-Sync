# Quill Sync

**enter and validate bird ringing data in the field**

*Built by ACME Research · Davidson Lab*

---

Quill Sync is a browser-based field data entry application for bird ringing and biometric studies. It runs entirely offline on a tablet or mobile device, requires no installation, and exports data as a standard CSV file compatible with downstream analysis pipelines. It was built for autumn and winter passerine ringing sessions, with real-time validation against BTO age codes, species biometric ranges, and individual bird histories.

---

## Contents

- [Features](#features)
- [Quick Start](#quick-start)
- [Field Use Guide](#field-use-guide)
- [Validation Rules](#validation-rules)
- [Data Fields](#data-fields)
- [Tabs and Data Types](#tabs-and-data-types)
- [Session Statistics](#session-statistics)
- [Individuals Database](#individuals-database)
- [Ring Series](#ring-series)
- [Data Tab and Danger Zone](#data-tab-and-danger-zone)
- [Species Reference](#species-reference)
- [Age Code Logic](#age-code-logic)
- [PIT Tag Scanning](#pit-tag-scanning)
- [Bird Slots (R1, R2, R3)](#bird-slots-r1-r2-r3)
- [Exporting Data](#exporting-data)
- [Offline Use](#offline-use)
- [Technical Notes](#technical-notes)
- [Recommended Hardware](#recommended-hardware)
- [Licence](#licence)
- [Citation](#citation)

---

## Features

- **Real-time validation** — wing length, weight, age codes, sex, species, and ring number checked on every keystroke, with colour-coded flags and a summary banner
- **BTO EURING age code validation** — biologically impossible age codes flagged on re-encounters based on estimated hatch year and calendar year elapsed
- **Individuals database** — import your existing individuals table from a CSV, or build it live from session records; re-encountered birds cross-checked automatically against history
- **PIT tag barcode scanning** — rear camera scanner reads Code 128 barcodes directly into the PIT tag field; manual entry always available
- **Bird slots (R1, R2 and an optional R3)** — up to three in-progress entries at once, toggled from a bar below the tabs on the Entry tab; each bird's data is held while the scribe switches between them
- **Edit saved entries** — correct a saved entry from the Records tab; the entry is overwritten in place and re-checked
- **Required fields** — Save stays greyed out until the required fields are complete, and lists what is still needed
- **Ring series** — import the ring series you hold; each ring is checked against them and against the ring size for the species, and the next ring is offered for a new bird
- **Offline-first** — no internet connection required after first load; all data stored in browser localStorage
- **CSV export** — one tap exports all session records to a UTF-8 CSV with BOM, compatible with Excel, R, and Python
- **Dark and daylight themes** — the default dark theme, plus a high-contrast daylight theme (dark text on light surfaces) for bright conditions. Tap the ☀ / ☾ button in the header to switch; the choice is remembered on the device. Large tap targets, glove-mode friendly
- **No installation** — single self-contained HTML file; open in any modern browser

---

## Quick Start

1. **Download** `quillsync.html` from this repository
2. **Copy it to your tablet** (via USB, email, cloud sync, or any file transfer method)
3. **Open it in Chrome or Safari** — tap the file in your file manager, or open your browser and navigate to the file
4. **Optional: add to home screen** — in Chrome tap ⋮ → *Add to Home screen*; in Safari tap Share → *Add to Home Screen*. This gives a full-screen, app-like experience
5. **Start your session** — tap the Session tab, tap **＋ New Session**, choose your site name, date and method, and tap **Create session**; add your ringers
6. **Import your individuals database** (if you have one) — see [Individuals Database](#individuals-database)
7. **Import your ring series** (if you have a list) — see [Ring Series](#ring-series)
8. **Start entering birds** on the Entry tab

> **Internet is only needed on first open** if you want the PIT tag barcode scanner to work (it loads the ZXing scanning library from a CDN). After that first load, the scanner is cached and the app runs fully offline. If you never need scanning, the app is offline from the start.

---

## Field Use Guide

### Session Setup (do this before going to the field)

A session is **one visit to one site on one date, with one method**. Birds cannot be entered until a session has been started: until then the Entry tab shows "No session started" with a button to the Session tab.

**Start a session** on the Session tab under **Start a New Session**. All three fields are required:

| Field | What to choose |
|---|---|
| Site Name | From a fixed list of site names, or **Other** to type a new one. Exported as the `location` column |
| Session Date | Pre-populated with today; change if needed |
| Method | Chosen from a fixed list. Exported as the `trappingMethod` column |

Tap **Create session**. The session ID combines the date and the site, for example `Session_2026-12-01_siteA`.

**Site, date and method are fixed once the session is created.** They are recorded with every bird saved in that session and cannot be edited, per session or per bird. To use a different site, date or method, start a new session. If you move to a different site on the same day, start a new session for it.

The Session tab then shows:

- **Current Session** — a read-only summary of the session the Entry tab is using: its ID, site, date, method and number of entry records.
- **Stored Sessions** — every session on the device. The current one is outlined and marked "✓ Current session". Tap another to make it current; the Entry, Records and Statistics views all follow the current session. If an entry is in progress, you are warned that switching will discard it. A session with no entry records has a **Remove** button, for one created by mistake.

Also on the Session tab:

| Card | What to do |
|---|---|
| Ringers Today | Add each ringer's initials and name |

The Entry tab shows the current session's site, method and date on a line above the form, and the header shows them too. The Entry tab uses separate Date and Time fields: the date is the session date, and the time comes from the device's local clock. Both work without an internet connection.

### Entering a Bird

Fields appear in the order a ringer typically processes a bird:

1. **Initials** — select the ringer from the dropdown for every bird; it returns to blank after each save
2. **Date / Time** — auto-stamped when the form opens; read-only
3. **Species code** — e.g. `ROBIN`, `BLUTI`, `GRETI` — validated live against the species reference list
4. **Ring Type** — N, R, X, C or T (the meanings are shown in the app); starts blank and must be chosen
5. **Ring Number** — auto-capitalised; validated against the individuals database and the imported ring series. For a new ring (N), once the species is entered the next ring is offered underneath to tap; see [Ring Series](#ring-series)
6. **PIT Tag** — scan with the camera 📷 button or type manually; auto-capitalised
7. **PIT Type** — N (new tag), R (retrap with existing tag), **Missed** (the tag was not read or fitted) or **Could not tag** (tagging was not possible). Choosing Missed or Could not tag fills the PIT Tag field with the same words
8. **Age** — BTO EURING codes 0, 1, 2, 3, 3J, 4, 5 and 6; see [Age Code Logic](#age-code-logic)
9. **Sex** — M, F, U, or blank if not scored
10. **Sexing Method** — P (plumage), B (brood patch), C (cloacal), G (guess)
11. **Wing** — length in mm; validated against species range
12. **Weight** — in grams; validated against species range
13. **Fecal Sample** — X (none), N (neat), R (RNA Shield) or G (glycerol)
14. **Comment** — free text

Wing and Weight each have a small dropdown beneath them: leave it on **Measured** and type the value, or choose **Missed** if the measurement was not taken.

### Saving

The Save button reads **Save R1**, **Save R2** or **Save R3**, matching the selected slot, and is the same colour for every slot. It stays greyed out until all required fields are complete, and a yellow warning line above it lists what is still needed, for example "⚠ Needs: age, wing".

| Required field | Notes |
|---|---|
| Initials, Species, Ring Type, Ring Number | Always |
| PIT Tag and PIT Type | Only for Great Tit (`GRETI`) and Blue Tit (`BLUTI`). Missed or Could not tag counts as complete |
| Age, Sex | Always. Sex U (unknown) counts as complete |
| Sexing Method | Only when Sex is M or F |
| Wing, Weight | A value, or Missed |
| Fecal Sample | X, N, R or G |

Comment is optional. Once Save is enabled, any validation flags still ask you to confirm before saving — you can save a flagged record anyway. The form then clears and timestamps itself ready for the next bird.

### Validation Banner

A coloured banner at the top of the Entry tab shows all current flags:

- ⛔ **Error (red)** — something is likely wrong (ring conflict, biometric out of range, biological impossibility, species or sex mismatch)
- ⚠ **Warning (yellow / amber)** — something is unusual but may be correct (species not in reference list, retrap ring not found in individuals, conflict on record)
- ✓ **OK (teal)** — shown under a field when a value checks out
- No banner — entry looks clean

Status is never shown by colour alone: every flag carries a ✓, ⚠ or ⛔ symbol, and each record on the Records tab shows the same symbol for how it was saved. The colours were chosen to stay distinguishable with red-green colour blindness, in both the dark and daylight themes.

Flags are **advisory only** — they never block entry. You can always save a flagged record once the required fields are complete.

### Switching Between Ringers

The toggle bar sits below the main tabs and is shown only on the Entry tab. It shows each ringer's slot. Tap a slot to switch. The current ringer's in-progress data is held while you work on the other bird — species and ring number are shown in the toggle bar so the scribe always knows who is who.

---

## Validation Rules

All validation runs live on every keystroke. The following checks are performed:

| # | Check | Level | Trigger |
|---|---|---|---|
| 1 | Species code not in reference list | ⚠ Warning | Species entered but not found in species DB |
| 2 | Wing outside species range | ⛔ Error | Wing value outside min–max for that species |
| 3 | Weight outside species range | ⛔ Error | Weight value outside min–max for that species |
| 4 | New ring with prior record | ⛔ Error | Ring type N but ring number already in individuals database or today's records |
| 5 | Retrap ring not in individuals | ⚠ Warning | Ring type R but ring number not found in individuals database |
| 6 | Species mismatch on retrap | ⛔ Error | Entered species disagrees with individuals database record |
| 7 | Sex mismatch on retrap | ⛔ Error | Entered sex (M or F) disagrees with individuals database record (M or F). Blank and U never trigger this, and nor does an entry whose sexing method is G (guess) |
| 8 | Age does not fit the bird's history | ⛔ Error | Age code is impossible for the bird's known hatch year, or not used at that time of year; see [Age Code Logic](#age-code-logic) |
| 9 | PIT tag mismatch on retrap | ⛔ Error | Entered PIT tag differs from tag recorded in individuals database; dedicated "Replace PIT tag" flow available |
| 10 | Conflict on record | ⚠ Warning | The imported individuals table marks this bird with a sex or species conflict; the conflict details are shown |
| 11 | Seasonal age warnings | ⚠ Warning | An age not used, or needing a moult check, at that time of year: 4 from January to August, 5 from July to December, 6 from June to December. See [Seasonal warnings](#seasonal-warnings) |
| 12 | Ring size mismatch | ⛔ Error | Ring type N or R, and the ring belongs to an imported series of a size the species does not take |
| 13 | New ring not in any series | ⚠ Warning | Ring type N but the ring number is not in any imported ring series |
| 14 | Ring type R not in individuals or any series | ⚠ Warning | Ring type R, and the ring number is in neither the individuals database nor any imported ring series: check for a typo. Replaces the wording of check 5 |

Checks 12 to 14 run only once at least one ring series is stored, and only for ring types N and R.

---

## Data Fields

The following fields are recorded per bird, and exported in this column order:

| Field | Description |
|---|---|
| `sessionId` | Session ID, combining date and site, e.g. `Session_2026-12-01_siteA` |
| `location` | Site name from the session, e.g. `siteA` |
| `date` | Date of encounter (YYYY-MM-DD) |
| `species` | BTO species code |
| `ringNo` | BTO ring number |
| `ringType` | N / R / X / C / T |
| `age` | EURING age code |
| `sex` | M / F / U / blank |
| `sexingMethod` | P / B / C / G |
| `wing` | Maximum flattened wing length (mm), or `Missed` |
| `weight` | Body mass (g), or `Missed` |
| `fecalSample` | X (none) / N (neat) / R (RNA Shield) / G (glycerol). Entries saved by earlier versions may hold Y or N meaning yes or no |
| `time` | Time of encounter (HH:MM) |
| `initials` | Ringer's initials |
| `pittagNo` | PIT tag identifier (hex, capitalised), or `Missed` / `Could not tag` |
| `pitType` | N / R / `Missed` / `Could not tag` |
| `comment` | Free text |
| `trappingMethod` | The session's method |
| `savedAt` | Full ISO 8601 timestamp of when record was saved |
| `flagged` | ERROR / WARN / blank — validation status at time of saving |

---

## Tabs and Data Types

The app has four tabs, in this order:

| Tab | What it is for |
|---|---|
| Entry | Entering birds. The R1 / R2 / R3 toggle bar appears here only |
| Records | The entry records for the **selected session only**. A heading shows the session ID and record count |
| Session | The current session, the list of stored sessions, ringers, statistics (including Same Day Retraps) and species reference |
| Data | Everything stored on the device across **all sessions**: data summary, individuals import, ring series, and the Danger Zone |

Quill Sync stores three types of data, and uses these names throughout the app:

| Type | Definition |
|---|---|
| **Entry Records** | One per bird processed: species, ring number, age, sex, biometrics, PIT tag and comment. Each belongs to one session |
| **Session Records** | One per site visit (`Session_YYYY-MM-DD_Site`): site name, date and method. A session groups its entry records |
| **Reference Data** | Shared across all sessions: imported individuals, ring series, the species reference list and the ringer list |

---

## Session Statistics

The Statistics card on the Session tab covers the current session: total entries, new rings, retraps, PIT tagged, flagged (entries saved with an error or a warning), and **Same Day Retraps (SDRs)**. An SDR is counted each time a ring number is encountered again within the same session, so a bird encountered twice is 1 SDR and a bird encountered three times is 2. PIT Tagged counts real tag numbers only, not Missed or Could not tag.

---

## Individuals Database

The individuals database holds all known birds, derived from two sources merged together. It is managed from the **Data tab**; tap **Show individuals** there to browse the full list (hidden by default):

1. **Imported tables** — the individuals tables generated by `build_individuals_table.py` from the lab's ringing data
2. **Entry records** — birds entered in any stored session are automatically added or updated

### Importing the individuals tables

The script writes two sheets with identical columns. Save each as a CSV and import both on the **Data tab**:

| Button | Sheet | Contains |
|---|---|---|
| **Import Individuals** | `Individuals` | Every ringed bird except nestlings never seen again |
| **Import never-resighted nestlings** | `nestlings_never_resighted` | Nestlings ringed in the nest and not recorded since. These have an exact hatch year, so importing them lets the app check their age the first time they are re-encountered |

**Each import replaces everything previously imported from that sheet.** It does not merge, so a bird removed or corrected in the source data is removed or corrected in the app. If a ring number appears in both tables, the `Individuals` row is used.

The script's column names are read as they are:

| Column | Use |
|---|---|
| `ring_no` | Required. Ring number |
| `species` | BTO species code, used for the species mismatch check |
| `sex` | M / F / U / blank, used for the sex mismatch check |
| `first_seen`, `last_seen` | YYYY-MM-DD |
| `n_records` | Number of records |
| `ring_type_first` | N / R |
| `age_first_seen` | Age code at first encounter |
| `hatch_year` | A year (`2023`) or `before 2023`, meaning 2022 or earlier |
| `hatch_year_exact` | yes / no |
| `first_location` | Free text |
| `pit_tag` | Converted to upper case |
| `sex_conflict`, `species_conflict`, `conflict_details` | A bird marked YES raises a warning, with the details, when it is re-encountered |

Other columns (`hatched_nestbox`, `nestling_letter_id`, `ambiguous_nestling_link`, `first_row_in_ringing_data`) are ignored. The older column names (Ring No, No. records, Age (first), Hatch year (est.)) are still recognised.

Rows that are not birds are skipped: blank rows, rows whose ring number is `NA`, and the "Generated …" note the script writes at the bottom. After each import a report shows how many birds were imported, how many the import replaced, which rows were skipped and why, and whether any expected column was missing.

### What the app learns during a session

What the app knows about a bird is rebuilt from the imported tables plus every stored entry record each time it is needed, so it is always up to date with what has been saved, including earlier the same day.

- **First seen, last seen, number of records** — updated by every entry
- **PIT tag** — if the bird has none on record, the first real tag number entered is used
- **Sex** — if the bird has no sex on record (blank or U), the first entry sexed by a certain method is used. A guess (method G) is never used
- **Hatch year** — if the hatch year is not already known exactly, an entry with an informative age (1, 3, 3J, 4, 5 or 6) fills it in or narrows it; see [Age Code Logic](#age-code-logic)

Nothing already known is overwritten. An entry that disagrees with the record raises an error when it is entered, and the record stays as it was.

Later entries for the same bird are checked against all of this. For example, a blue tit with no sex on record that is sexed F by brood patch in the morning will raise a sex mismatch if it is entered as M in the afternoon.

### Same-day retraps

When a ring number has already been entered on the same date, a note under the Ring Number field gives the time of the earlier entry. The entry is checked like any other re-encounter, against everything known about the bird including that morning's entry. Same-day retraps are counted in [Session Statistics](#session-statistics).

Import an updated individuals table before a session starts, not partway through: entries already saved are not re-checked against a table imported afterwards.

---

## Ring Series

Rings are issued in strings, and there is no fixed ring format per species, so Quill Sync works from the list of ring series you hold. It uses the list for three things: to check that a ring number is one of yours, to check that the ring is the right size for the species, and to offer the next ring for a new bird.

All of this is switched off until at least one ring series is stored.

### Importing ring series

On the **Data tab**, tap **Import ring series** and choose a CSV or tab-separated file with these three columns:

| Column | Contents |
|---|---|
| `ring_size` | The ring size label, for example AA, A, B, CC, C, D, D2, E, FC or SO. Any label is accepted and is converted to capitals |
| `series_start` | The first ring of the series, for example `BLK5601` |
| `series_end` | The last ring of the series, for example `BLK5700` |

Put current strings and used-up strings in the same file. Used-up strings are what allow a ring of type R to be recognised as one of yours.

**Each import replaces the ring series stored before.** After an import a report shows how many series were imported, which sizes they cover, how many repeated rows were left out, and any rows that were refused, with the reason. A row is refused when the size is blank, when the start or end is not letters followed by numbers, when the start and end have different letters or a different number of digits, or when the end comes before the start. The report also lists any series that overlap each other but have different sizes.

A ring belongs to a series when its letters are the same, it has the same number of digits, and its number falls between the start and the end.

### Viewing and editing

Tap **Show ring series** on the Data tab to list the stored series (hidden by default). Each row has **Edit** and **Delete**, and **＋ Add a ring series** adds one by hand. The same rules apply as for an import. Ring series are part of the Reference Data, so **Clear Reference Data** removes them.

### Ring size per species

Each species has one ring size for full-grown birds and one for pulli (age code 1 only). For many species the two are the same.

> **These sizes are currently built into the app** (the `RING_SIZES` list in `quillsync.html`) and reflect the population the app was written for. They cannot be changed on the device. Some species can take a second ring size; if that applies to your population, or you use different sizes, edit the list in the file. A species with no size in the list gets no size check and no next ring offer.

Sparrowhawk is the one exception to one size per age class: it takes D for males and E for females. Either size is accepted, a reminder is shown under the Ring Number field, and no next ring is offered.

### Checks

These apply to ring types N and R only:

| Situation | Flag |
|---|---|
| The ring belongs to a series of a size the species does not take | ⛔ Error, naming the series and the size expected. The size expected follows the age: the pullus size when the age is 1, otherwise the full-grown size, so the flag updates if the age is entered after the ring |
| Ring type N, and the ring is not in any stored series | ⚠ Warning |
| Ring type R, and the ring is in neither the individuals database nor any stored series | ⚠ Warning to check for a typo. It may also be a bird ringed by another group |

A ring of type R that is in the individuals database raises no ring series warning. Like all flags, these are advisory.

### Next ring

Once the species and ring type N have been entered, and while the Ring Number field is empty, the app shows the next ring under the field, for example "Next A ring: BLK5652 — tap to fill". Nothing is filled in until it is tapped, so the number can be checked against the ring itself first.

- **Which string.** For each ring size, the app follows the string that the most recent new ring of that size in the current session came from. Before any new ring of that size has been entered, it shows the size and asks for the first ring to be typed. Typing a ring from a different string of the same size switches to that string.
- **Which number.** The lowest number in that string, from the first one used in the session, that is not already in a saved entry, in the individuals database, or sitting unsaved in another bird slot. This means the offer stays correct when R1, R2 and R3 are saved in a different order from the one the rings were taken in.
- **What never changes it.** Entries of any ring type other than N, and edits made on the Records tab.
- **Between sessions.** Nothing is carried over. A new session starts by asking for the first ring of each size again.
- **End of a string.** When every ring in the string has been used, the app says so and asks for the first ring of the next string.

---

## Data Tab and Danger Zone

The **Data tab** shows everything stored on the device, across all sessions.

### Data Summary

- Number of sessions stored (sessions with saved details or entry records)
- Total number of entry records
- Imported individuals and total individuals known
- Date range of stored data
- Reference data counts (imported individuals, ring series, species, ringers)
- Approximate browser storage used

### Danger Zone

> **Do not delete entries or sessions until an updated individuals table has been imported.** Known individuals are built from the imported table plus the stored entry records, so deleted entries are no longer used for checks on re-encountered birds.

All destructive actions that affect every session live in the Danger Zone at the bottom of the Data tab. Each one opens a confirmation dialog stating exactly what will be deleted and that it cannot be undone, and each reports success or failure afterwards. Export anything you need first.

| Action | What it deletes | What it keeps |
|---|---|---|
| Clear Entry Records | Every entry record in all sessions | Session records, reference data |
| Clear Session Records | Every session record. Blocked while any entry records remain, so clear entry records first | Reference data |
| Clear Reference Data | Imported individuals, ring series and the ringer list; the species reference list returns to its defaults | Entry records, session records |
| Reset All | Entry records, session records and reference data. You must type `RESET` to confirm | Nothing |

After session records are cleared, start a new session before entering birds.

### Editing an entry

Tap an entry on the Records tab, then **Edit**. The entry's fields open for editing there, separately from the Entry tab, so a bird in progress on the Entry tab is not disturbed.

- All the bird's details can be changed. The date, time, site and method belong to the session and are kept as they were.
- The same checks and required fields apply as for a new entry. The entry is checked against what was known when it was processed: the imported table and any earlier entries, but not later encounters of the same bird.
- **Save changes** overwrites the stored entry. No extra copy is kept and nothing is added to the export to mark it as edited. A backup of the corrected entry is downloaded as `entry_edit_YYYY-MM-DD-HH-MM-SS.csv`.
- **Cancel edit** discards the changes and returns to the entry's details.
- After an edit or a delete, the other stored entries for the same ring are re-checked and their status symbols updated. For example, if a same-day re-encounter was flagged with a sex mismatch because the first entry was wrong, correcting the first entry clears the flag on the second.
- The ring series checks apply to an edited entry in the same way. No next ring is offered while editing.

### Deleting from the Records tab

Two smaller deletions are available on the Records tab, for the current session only. Both show **two separate warnings, each needing its own tap**, and the final button is held for a moment so a double-tap cannot pass both.

- **Delete one entry record:** tap the record, then **Delete**.
- **Clear this session's entries:** the button below the record list. The session record itself is kept.

---

## Species Reference

Quill Sync ships with biometric ranges for 53 common British species, mostly passerines. These are used for wing and weight validation.

To load the defaults, go to **Session → Species Reference → Load Defaults**.

You can add or edit species at any time using the form on the Session tab. Custom species are stored locally and persist across sessions.

The ring size for each species is listed beside its ranges. Ring sizes are built into the app and cannot be edited on the device; see [Ring Series](#ring-series).

### Default species included

Blackbird, Blackcap, Blue Tit, Bullfinch, Cetti's Warbler, Chaffinch, Chiffchaff, Coal Tit, Common Redpoll, Dunnock, Fieldfare, Firecrest, Garden Warbler, Goldcrest, Goldfinch, Great Spotted Woodpecker, Great Tit, Greenfinch, House Sparrow, Jackdaw, Jay, Kestrel, Lesser Redpoll, Lesser Whitethroat, Linnet, Long-tailed Tit, Magpie, Marsh Tit, Mistle Thrush, Nuthatch, Pied Flycatcher, Redstart, Redwing, Reed Bunting, Reed Warbler, Robin, Sedge Warbler, Siskin, Song Thrush, Sparrowhawk, Spotted Flycatcher, Stonechat, Swift, Tree Sparrow, Treecreeper, Wheatear, Whinchat, Whitethroat, Willow Tit, Willow Warbler, Wood Warbler, Wren, Yellowhammer.

> **Note:** Biometric ranges are approximate field guides and should be reviewed against your own population data. They can be edited freely in the Species Reference panel.

---

## Age Code Logic

Quill Sync uses the BTO/EURING age code system. Age codes above 6 are not used for passerines in the field and are not offered. The logic below is the same as `estimate_hatch_year()` in `build_individuals_table.py`.

### Age codes

| Code | Meaning | Hatch year for a bird encountered in year Y |
|---|---|---|
| 1 | Pullus (nestling) | Y, exact |
| 2 | Full grown, hatching year unknown | Y or earlier |
| 3 | Definitely hatched in the current calendar year | Y, exact |
| 3J | As 3, still in juvenile plumage | Y, exact |
| 4 | Hatched before the current calendar year | Y−1 or earlier |
| 5 | Definitely hatched in the previous calendar year | Y−1, exact |
| 6 | Hatched before the previous calendar year | Y−2 or earlier |

### Scoring age through the year

Age is scored from the plumage of the bird, so the codes that can be used depend on the time of year:

| Time of year | Codes in use |
|---|---|
| January to May | **5** hatched last year (juvenile feathers retained from the partial moult), **6** hatched before last year. **4** is not used. Nestlings and fledglings of the new season are **1**, **3J** or **3** |
| June to August (transition) | The switch from 5 / 6 to 4 happens as each bird finishes its moult, not on a fixed date, so **4**, **5** and **6** are all accepted for a bird not hatched this year. The app asks for a moult check on a 4 or a 6 |
| September to December | **3** hatched this year, **4** older, including birds that were a 6 in spring. **6** is not used |

A **5** from July onwards is only possible when a bird hatched last year is encountered during its first complete moult, with the retained juvenile feathers still visible, so the app asks for confirmation. Most birds have finished that moult by October, after which a 5 is highly unusual.

On 1 January a 3 becomes a 5 and a 4 becomes a 6. The two even codes mean different things: **4** is "not hatched this calendar year, hatched sometime before", and **6** is "not hatched last calendar year, hatched sometime before". After the breeding season a bird in adult plumage is a 4, even if it was known to be a 6 that spring, and after its first complete moult a bird hatched the previous year can no longer be told from older birds, so it too is scored 4 for the rest of that year.

### Age validation on re-encounter

When a re-encountered bird is entered, the app works out what is known about the bird's hatch year, from the imported table or from its first entry record. It does not demand the most precise age the records could give. It only rejects an age that is impossible for that bird, or that is not used at that time of year.

| What is known | January to May | June to August | September to December |
|---|---|---|---|
| Hatched this year (exact) | 3 (or 1 / 3J) | 3 (or 1 / 3J) | 3 (or 1 / 3J) |
| Hatched last year (exact) | 5 | 4 or 5 | 4, or 5 with a warning |
| Hatched two or more years ago (exact) | 6 | 4 or 6 | 4 |
| Hatched last year or earlier | 5 or 6 | 4, 5 or 6 | 4, or 5 with a warning |
| Hatched before last year | 6 | 4 or 6 | 4 |
| Hatched this year or earlier (first encountered this year as a 2) | Any | Any | Any |

Example, a bird ringed 14 November 2026 as a 3:

| Re-encountered | Accepted age |
|---|---|
| December 2026 | 3 |
| January 2027 | 5 |
| July 2027 | 4 or 5, each with a warning to check |
| November 2027 | 4, or 5 with a stronger warning |
| January 2028 | 6 |
| July 2028 | 4 or 6, each with a moult check warning |
| November 2028 | 4 |

An age that does not fit raises an error stating what is known about the hatch year and the ages accepted. Like all flags it is advisory and can be saved after confirmation.

### Seasonal warnings

These apply to every entry, whether or not the bird is in the individuals table. This covers new birds and re-encountered birds ringed elsewhere.

| Age | When | Warning |
|---|---|---|
| 4 | January to May | Age 4 is not used: a bird hatched last calendar year is a 5, and an older bird is a 6 |
| 4 | June to August | "Check the moult status. Are you sure this bird is a 4 and not a 6?" (or "not a 5" when the record shows the bird hatched last year) |
| 6 | June to August | "Check the moult status. Are you sure this bird is a 6 not a 4?" |
| 5 | July to September | "Are you certain this bird was hatched last calendar year?" |
| 5 | October to December | The same question, noting that a 5 is highly unusual once the complete moult is normally over |
| 6 | September to December | Age 6 is not used: an older bird is a 4 until 1 January |

---

## PIT Tag Scanning

The 📷 button on the PIT Tag field opens a camera overlay that scans **Code 128** barcodes in real time. The decoded string is automatically capitalised and entered into the PIT tag field. The camera overlay closes as soon as a code is detected.

**Requirements:**
- The device must have a rear-facing camera
- The browser must be granted camera permission (you'll be asked on first use)
- The ZXing library must have been loaded at least once with an internet connection (it is then cached for offline use)

**Tips for reliable scanning:**
- Ensure adequate lighting — the device torch can help in dark conditions
- PIT tag barcodes are often small; hold the device 10–20 cm from the tag
- If the camera struggles to focus, a clip-on macro lens (widely available, inexpensive) helps significantly
- Manual entry is always available as a fallback

**PIT tag conflict:** If a re-encountered bird already has a different PIT tag on record, Quill Sync flags this as an error and opens a dedicated confirmation dialogue. You can either go back and correct a scan error, or confirm a genuine tag replacement — which updates the individuals database.

---

## Bird Slots (R1, R2, R3)

The toggle bar sits below the main tabs and is shown only while the Entry tab is selected. It shows the bird slots **R1** and **R2**, and **R3** if it has been switched on, each displaying the initials chosen for that bird and its species and ring number so far.

Tapping a slot switches the Entry form to that bird. The other entries are held in memory — nothing is lost when switching slots or when moving to another tab and back. After saving a record, the form clears and is ready for that slot's next bird, while the other slots keep their data.

R1, R2 and R3 are bird slots, not fixed people: ringers swap often, so the ringer is chosen in the Initials field for each bird. To make ringers available in the Initials dropdown, add them under Session → Ringers Today.

**Optional third slot:** with two ringers, only R1 and R2 are shown. Tap **＋ R3** at the right of the bar to show a third slot; it then works like the other two, and the Save button reads "Save R3". Tap **－ R3** to hide it again. R3 cannot be hidden while it holds an unsaved bird. The choice is remembered on the device. There is no fourth slot.

---

## Exporting Data

Every time an entry is saved, Quill Sync immediately downloads a CSV containing that single entry. The file is named:

```
entry_save_YYYY-MM-DD-HH-MM-SS.csv
```

This provides an individual backup for each saved record. To export all entry records in the current session, open the **Records** tab and tap **⬇ Export CSV**. A message confirms "Export started. Check the file is in Downloads." The app can start a download but cannot check that the file was saved, so always check. The file is named:

```
Quill_Sync_Records_YYYY-MM-DD-HH-MM-SS.csv
```

Both CSV types are UTF-8 encoded with a byte order mark (BOM) for correct Excel compatibility. The session export contains records for the current session, including a `sessionId` column (date and site), separate `date` and `location` (site name) columns, and a `flagged` column showing ERROR, WARN, or blank for each record.

The browser chooses the download folder; the HTML file cannot specify an arbitrary filesystem path. Set the browser to ask where to save downloads, or configure a dedicated folder such as `Quill Sync/Entry Saves` and `Quill Sync/Session Exports`. Check that the file appears after each save and copy exports to a second device or drive when possible.

> **Tip:** Export the complete session at the end of every field session and after any significant batch of birds. Individual entry downloads are an additional backup, not a replacement for keeping a copy of the complete session export.

---

## Offline Use

Quill Sync is designed to work without internet access in the field. All data is stored in your browser's `localStorage` — it persists when you close the browser or turn the device off, and is recovered automatically when you reopen the file.

**To ensure full offline capability:**
1. Open `quillsync.html` once with internet access (this caches the ZXing scanner library from the CDN)
2. After that, the app and scanner work with no connectivity

**Alternatively**, for a fully self-contained version with no CDN dependency at all (the ZXing library inlined directly into the HTML file), open an issue or contact the Davidson Lab — this version is available on request and is recommended for field sites with no prior connectivity.

---

## Technical Notes

- **No server, no database, no accounts** — Quill Sync is a single static HTML file
- **Storage:** browser `localStorage`, scoped to the file's origin. Ring series are stored under `qs_ring_series`. Sessions are stored under `qs_sessions` using keys such as `Session_2026-09-27_siteA`; records are stored under `qs_records` with a matching `sessionId`. Data saved by earlier versions (sessions keyed by date only) is converted automatically on first load, using each entry's own date and site. Approximately 5MB limit — sufficient for thousands of records per session
- **Compatibility:** tested in Chrome (Android and desktop) and Safari (iOS). Any modern browser from 2020 onwards should work
- **Data persistence:** sessions and records survive browser restarts but will be lost if you clear browser site data. Export your CSV at the end of every session
- **Multiple devices:** data does not sync between devices. Each device maintains its own independent record store. If two scribes are working on separate tablets, export and merge CSVs afterwards
- **ZXing barcode library:** loaded from `cdnjs.cloudflare.com` on first use. Version pinned to 0.21.3 for stability
- **File size:** approximately 230KB including the embedded logo

---

## Recommended Hardware

Quill Sync works on any Android or iOS tablet/laptop with a modern browser. For field use, we recommend:

**Minimum spec:**
- Android tablet with 4GB RAM
- Snapdragon 680 / MediaTek Helio G99 or equivalent processor
- 8–10" screen
- USB-C with OTG support
- 5000mAh+ battery

---

## Licence

This work is licensed under a [Creative Commons Attribution-NonCommercial 4.0 International Licence (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

**You are free to:**
- Use, share, and adapt Quill Sync for your own field research
- Translate or modify it for different ringing schemes or species sets

**Under the following terms:**
- **Attribution** — You must give appropriate credit to the Davidson Lab and ACME Research, provide a link to this repository, and indicate if changes were made
- **NonCommercial** — You may not use this work for commercial purposes

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

---

## Citation

If you use Quill Sync in your research, please cite it as:

> Davidson Lab, ACME Research (2026). *Quill Sync: field biometric data capture for bird ringing studies* [Software]. Available at: https://github.com/DrGLDavidson/Quill-Sync

A BibTeX entry is available in `CITATION.bib`.

---


*Quill Sync is built by ACME Research (Animal Cognition and Microbial Ecology), Davidson Lab.*
