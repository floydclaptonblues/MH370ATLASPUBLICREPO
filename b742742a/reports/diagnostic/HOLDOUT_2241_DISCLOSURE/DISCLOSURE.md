# The 22:41 measurement: what this repository holds, and how it is described from now on

13 November 2026. Written after Codex's review of the cruise-level pilot found that the later-flight evaluator computes a prediction at 22:41. Nothing has been removed or rewritten: the original records and the Git history are kept as evidence, and this note is the correction attached to them.

## Status from now on

The 22:41:22 measurement is a **withheld-measurement consistency check with disclosed prior exposure**. Its handling so far is not described as fully sealed.

## What was promised and what happened

The later-flight experiments stated that the 22:41 measurement was sealed and that no prediction for it would be computed or published. That promise was not kept:

- The evaluator used by every later-flight experiment computes a predicted timing and frequency at each listed epoch, including 22:41, and withholds only the residual. The experiments stored what it returned, and those records were committed.
- Several result tables of earlier experiments carry columns named for a 22:41 prediction, and three carry columns named for a 22:41 residual.

## Inventory (counts and names only)

Produced by `scan_inventory.py` over the tracked files of this branch at commit `6519ec8`. No predicted value, observed value or residual was printed, written or read by a person or by Claude; the cells of the tables below were not inspected, so this note cannot say whether a given cell holds a number or a placeholder.

**A. Stored records.** 98 tracked files in 11 experiment directories hold a numeric predicted timing at the 22:41 epoch: 10,470 entries, of which 6,743 are distinct. The difference is duplication between checkpoints. Neither figure is a count of flights: one flight can be stored in more than one record layout. Per-directory and per-file counts are in `INVENTORY_BY_DIRECTORY.csv` and `INVENTORY_BY_FILE.csv`.

| Directory | Files | Entries |
|---|---:|---:|
| `POST1941_FULL_POPULATION_CAMPAIGN/checkpoint` | 15 | 4,176 |
| `POST1941_NORTHERN_CLOSING_WIDE/checkpoint` | 36 | 2,556 |
| `POST1941_BELOW_MACH065_NORTHERN/checkpoint` | 22 | 2,337 |
| `POST1941_NORTHERN_CLOSING/checkpoint` | 10 | 551 |
| `NEW_BRANCH_TWO_TURNS_0011/raw` | 2 | 217 |
| `POST_2041_SECOND_TURN_0011/raw` | 2 | 190 |
| `POST_1941_TURN_0011/raw` | 2 | 137 |
| `NEW_BRANCHES_CLIMB_0011/raw` | 2 | 108 |
| `NEW_BRANCHES_SCHEDULE_0011/raw` | 2 | 108 |
| `POST_1941_MACH_SCHEDULE_0011/raw` | 1 | 60 |
| `POST1941_SPEED_CLIMB_ENVELOPE/raw` | 4 | 30 |

**B. Result tables with columns named for 22:41.** Thirteen tracked CSV files; the list with column names is in `INVENTORY_SUMMARY.json`. Ten name a predicted timing or frequency (in `POST_1941_MACH_SCHEDULE_0011`, `POST_1941_TURN_0011`, `POST_2041_SECOND_TURN_0011`, `NEW_BRANCH_TWO_TURNS_0011` and others). Three name a residual: `TWO_TURN_FUEL_FLOW_SENSITIVITY/COVERAGE_72.csv`, `TWO_TURN_TERMINAL_DYNAMICS_PILOT/COVERAGE_24.csv`, `TWO_TURN_TERMINAL_ELECTRICAL_TIMELINE/LINKED_24.csv`.

**C. Files not opened.** A standing instruction says these are not to be opened, and the scan does not read them. They are tracked and therefore public:

- `TWO_TURN_HOLDOUT_2241/` (14 files). By its file names this is a separately declared comparison against the 22:41 measurement, with results for 24 candidate flights.
- `POST1941_SPEED_CLIMB_ENVELOPE/PREDICTIONS_2241_SEALED.csv`.

## What this does and does not establish

- The promise that no 22:41 prediction would be computed or published was broken.
- A published prediction does not by itself show that the observed measurement influenced any fit or selection.
- A residual field marked `SEALED`, or a counter showing no read of the observation, does not establish an independent blinded validation. That stronger claim is not made.
- Section C shows that a comparison against the measurement exists in the repository for 24 flights. Any later statement that 22:41 was excluded from fitting must name the experiments and code paths it covers.

## Statements that can be made, with their scope

- **Cruise-level pilot (revision `1f89bd4cad32`).** No prediction is evaluated at 22:41 in its gate or production flights: the epoch is not a measurement epoch, a guard refuses the sealed index, and the count of refused requests is zero in the gate (`ALT_STARTS_CRUISE_LEVEL_PILOT/GATE_RESULT.json`). The observation is not read in those processes. This covers that revision's runs only.
- **Gates of four campaigns** (`POST1941_FULL_POPULATION_CAMPAIGN`, `POST1941_BELOW_MACH065_NORTHERN`, `POST1941_NORTHERN_CLOSING`, `POST1941_NORTHERN_CLOSING_WIDE`). Each gate report records that a read of the observation was refused and that none had occurred in that gate process. This covers the gate runs, not the production runs, and says nothing about predictions.
- **Everything else** is unaudited by this note.

## Limits of the inventory

Tracked files of one branch at one commit. Not covered: other branches, files deleted from the tree but present in history, untracked local records, and the Model Atlas repository. The patterns recognise the record layouts of the later-flight evaluator and campaign ledgers; a prediction stored in another layout would be missed. Codex has not independently recounted.

## Addendum, 16 November 2026: the measurement is in memory whenever the flight model is imported

Written after Codex's review of the terminal package (`CATALOGUE_TERMINAL`, commit `2fc9d0e`). The text above is left as it was written; this addendum corrects it.

**What happens.** The flight model's shared setup runs when the model is imported. It reads the project's event table (19 satellite events with their recorded frequency and their raw and corrected timing; one of them is at 22:41) and builds from it an array of recorded frequencies at five times, one of which is 22:41. The table and the array are then held by four of the model's modules. This happens before any guard of any experiment is installed, and no experiment asks for it.

**What it changes above.** The statement that, in the cruise-level pilot, "the observation is not read in those processes", and the gate reports recording that "a read of the observation was refused and that none had occurred", are too strong as written. They are true of requests made through the guarded evaluator. They are not true of the process as a whole: the recorded 22:41 values were in its memory. The same holds for every process that has imported this flight model, including every later-flight experiment listed above, the 108-arrival production run (revision `2a016b1294fa`), and the dry check of the checkpoint-restart package.

**What it does not change.** No prediction, residual or comparison at 22:41 follows from the values being in memory. Where a guard counted requests for a 22:41 prediction and found none (the cruise-level pilot's gate; the production run), that count stands.

**Accesses while preparing and reviewing the terminal package, 16 November.**

- Sixteen processes run by Claude imported the flight model without computing anything (nine binding checks, three collections of the frozen file list, two inspections of the loaded objects, and two commands that were refused after import). In each the event table and the array were loaded.
- One inspection printed the names, column names, types and shapes of the loaded tables and arrays. It printed no value.
- A standing note in Claude's working session says that the source lines of the model's `common.py` holding the measurement table are not to be printed again. That implies they were displayed at least once earlier in the session. The record of when is no longer available to Claude.
- Codex reports that during its review the pre-existing array was displayed while it traced the dependency path.
- The event table is now on the terminal package's frozen file list and is hashed there. Hashing reads the file's bytes and displays nothing.

**How the terminal package is described.** It makes no prediction, residual or comparison at 22:41, and a request for a prediction at any time other than the two final transmissions stops the run. It does not claim that the measurement is unread, and it does not intercept the flight model's setup, which is frozen source that the calculation reuses.
