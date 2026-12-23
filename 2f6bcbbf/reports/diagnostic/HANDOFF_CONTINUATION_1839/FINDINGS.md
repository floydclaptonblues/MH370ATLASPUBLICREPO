# Continuation of the accepted alternative starting states to 18:39:58: findings

13 November 2026. Method, case list and code fixed at `8236420` before any history was computed; three reproduction controls exact at `bdb57fc`. Population and turn grid as prepared by Codex (`8753e54`). The 22:41 observation is not involved before 18:40 and was not read.

## Question

`HANDOFF_VARIATION_1828` found 63 first legs, from 18 starting states at 18:22:12, that meet the 18:25 and 18:28 measurements and pass the model's lift, thrust and fuel rules to 18:29:12. Earlier work had carried forward only first legs from the inherited starting state: the climbing Mach 0.67 leg behind the retained histories, and on 10 and 11 November the level Mach 0.67 leg on course 312 together with descending legs (`NEW_BRANCHES_TO_1941`). No alternative starting state had been carried past 18:29:12. Which of the 63, after a turn, also meet the 18:39:58 frequency measurement and stay supported to 18:40:12?

## Result

All 11,403 histories were computed (63 first legs, each with no turn and with 180 turns: starts at 480, 600, 720, 840 and 960 s after 18:22:12, onto courses 0 to 350 degrees in steps of 10). None failed to execute. Every one reproduced its parent's first 420 s exactly.

| Outcome | Histories |
|---|---:|
| Accepted: all six measurements met, supported to 18:40:12 | 809 |
| Supported, 18:39:58 frequency not met | 9,118 |
| Stopped at the lift rule before 18:39:58 | 1,475 |
| Left the geometry model (not a physical result) | 1 |

**The inherited start is not the only one that passes.** Accepted histories come from 13 of the 18 starting states and 54 of the 63 first legs.

By starting state (`SUMMARY_BY_STARTING_STATE.csv`):

| Starting state at 18:22:12 | First legs | Accepted | State of the accepted histories at 18:40:12 |
|---|---:|---:|---|
| Inherited: Mach 0.887, 25,700 ft, track 270 (H00, and H01 with zero rates) | 5 + 5 | 83 + 83 | Mach 0.67, 25,700 to 27,300 ft |
| Mach 0.84 or 0.80 at 25,700 ft, track 270 (H04, H07) | 8, 6 | 98, 75 | Mach 0.67, 25,700 to 27,300 ft |
| Track 296 at 25,700 ft, Mach 0.887, 0.84, 0.80 (H10, H13, H16) | 6, 6, 4 | 69, 74, 50 | Mach 0.67, 25,700 to 27,300 ft |
| Inherited state moved 5 NM north or south (H19, H23) | 7, 3 | 89, 60 | Mach 0.67, 25,700 to 27,300 ft |
| **30,000 ft, Mach 0.84 or 0.80, track 270 or 296 (H05, H08, H14, H17)** | 1 each | **32 each** | **Mach 0.78, level at 30,000 ft pressure altitude** |
| 34,000 ft, any speed or track (H06, H09, H12, H15, H18) | 9 in all | 0 | see below |

Two populations pass:

1. **Slow and low (681 histories).** Mach 0.67 at 25,700 to 27,300 ft pressure altitude (geometric height 8,239 to 8,785 m at 18:40:12), turning onto courses 160 to 200 degrees. This contains the retained histories, the level branch continued on 10 and 11 November, and many neighbours of them from other starting states.
2. **Faster and higher (128 histories).** Mach 0.78, level at a pressure of 300.9 hPa (pressure altitude 30,000 ft; geometric height 9,647 to 9,659 m at 18:40:12), from four starting states, turning onto courses 140 to 210 degrees. Their closest fits to the 18:39:58 measurement are within 0.02 to 0.04 Hz of the centre of the 7 Hz bound. No history from these starting states had been carried past 18:29 before.

Every accepted history has a turn starting between 480 and 840 s after 18:22:12 (18:30:12 to 18:36:12). No history without a turn passes (residuals 60 to 68 Hz), and none with a turn starting at 960 s passes (the closest is 7.2 Hz from centre against a bound of 7 Hz).

## The 34,000 ft starts

None of the nine first legs that start at 34,000 ft (250 hPa) produced an accepted history, and the reason is the turn, not the measurement.

- 1,475 of their 1,629 histories stop at the model's lift (buffet) rule 5 to 25 s after the turn begins. In the stage record of one example, at Mach 0.78, 34,000 ft and about 208.6 t, the lift margin is 0.3 per cent at 20.6 degrees of bank and negative at 21.1 degrees. The turns in this grid bank to between 23 and 29 degrees.
- The 154 that are supported are the no-turn histories and turns of 20 degrees or less from the first-leg course, which bank less. Their courses stay north-westerly and they miss the measurement by 54 to 71 Hz.
- For 252 of the stopped histories the geometry alone, ignoring the lift rule, would have met the 18:39:58 measurement.

So for the 34,000 ft starts this experiment shows that **the turn as modelled (one turn-rate rule, banking to 23 to 29 degrees) is not supported at that height and weight**. It does not show that an aircraft at 34,000 ft could not have made the southward turn: a gentler turn, a turn made while descending, or a different speed in the turn were not in the grid. Those starts are unresolved, not excluded.

## What this does and does not show

- It shows that the early measurements (18:25 to 18:40) do not single out the slow, low history. A Mach 0.78 flight level at 30,000 ft meets all six as well.
- It does not show that either population continues to meet the later measurements. Nothing after 18:40:12 was computed here. In particular it says nothing yet about Mach 0.84 after 19:41.
- The grid is coarse (10 degrees of course, 120 s of turn start, one turn rule). "Accepted" counts are counts of grid points, not probabilities, and a starting state with more first legs has more chances.
- The engine's own rules were used unchanged, including its realised-speed rule (Mach 0.65) and its lift rule.

## Controls and integrity

- The three control histories (inherited start, turn at 480, 600, 720 s onto course 180) reproduced the saved histories of 10 November exactly: frequency prediction, acceptance, fuel at 1,080 s, status.
- All 11,403 histories reproduced their parent's first 420 s exactly (command signature, states, the five early residuals, fuel trace).
- One history left the geometry model 1.2 s before 1,080 s: `H14_L_M0.78_C308_T0480_C000`, a turn onto course 000 from one of the 30,000 ft starts. It is counted separately. The nine 34,000 ft first legs have no such case: their 1,629 histories are 1,475 lift stops and 154 supported misses.

## Cost, restarts and deviations

- About 5 s of processor time per history; 11,403 evaluations in two processes at low priority behind the closing-run retry, about 7.5 hours elapsed.
- The processes were stopped and resumed several times (two-hour background limits and one machine restart at 10:26 UTC). Each resume reads the saved records and computes only what is missing; the records were scanned for damage after each stop and none was found. No history was computed twice into the record (the analysis refuses duplicates).
- `analyze.py` was written while the run was in progress and tested on partial records; it reads saved records only. Partial counts were reported to Ryan Hall during the run.
- No deviation from `METHOD.md`.

## Corrections, 13 November (after review by Codex)

- The history that left the geometry model was first attributed here to a 34,000 ft start. It belongs to a 30,000 ft start (H14). Corrected above; no count changes.
- The statement that only one of the 63 first legs had been carried further was too broad, and so was the statement that all later results rest on three climbing histories. The inherited level leg was continued on 10 and 11 November. Corrected above. The same sentence in `METHOD.md` section 1 is left as frozen and is wrong in the same way.
- Heights given in feet are pressure altitudes. Geometric heights are now stated beside them. The two are different quantities and neither replaces the other in a handoff.

## Files

`RESULTS_11403.csv` (one row per history), `ACCEPTED_AT_1080.csv` (the 809, with state and fuel at 18:40:12), `SUMMARY_BY_STARTING_STATE.csv`, `SUMMARY_BY_PARENT.csv`, `SUMMARY.json`, `OUTCOMES_BY_STARTING_STATE.png`, `RUN_LOG_0.json`, `RUN_LOG_1.json`, `CONTROLS_RUN.json`. Raw records (`raw/`, about 260 MB) are kept on the working machine and are not in the repository.

## Parents selected for the stage to 19:41 (added 13 November)

`select_parents.py` applies the rule Codex fixed before these results existed: within each first leg, the lower median of its accepted histories sorted by turn start, new course and case identifier. It selects 54 histories, one for each first leg that has an accepted history: 50 with a first-leg target of Mach 0.67 and all four with Mach 0.78. `SELECTED_PARENTS_54.jsonl.gz` holds their complete saved records, copied byte for byte, with hashes in `SELECTED_PARENTS_54.csv` and `SELECTED_PARENTS_54_MANIFEST.json`.

Limits of this selection: every selected history turns at 600 s (18:32:12), because that is where the median falls in each first leg, so the first tranche does not represent the range of turn times from 18:30 to 18:36. 755 of the 809 accepted histories are not selected and remain uncontinued.

## Not run

Anything after 18:40:12. Gentler or descending turns for the 34,000 ft starts. Finer course or timing steps. Starting states not among the 18 accepted on 10 November.
