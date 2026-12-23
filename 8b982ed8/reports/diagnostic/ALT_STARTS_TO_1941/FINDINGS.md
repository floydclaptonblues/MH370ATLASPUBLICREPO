# Alternative starting states carried from 18:40 to the 19:41 arc: findings

13 November 2026. Method, manifest and code fixed at `e762c3b` before any history; gate passed at `b23f607`; early-flight integrity repair by Codex at `758ab7e`, applied and audited on the operating machine (`f684a4b`, `693810c`), with Codex's review of the operator's auditor change at `5c3e2ff`. Nothing after 19:41:03 was computed. The 22:41 observation is not involved and was not read.

## Answer

**All 54 selected parents can be flown to the 19:41 arc at their own speed and at Mach 0.75 with the 19:41 timing met and the 19:41 frequency residual inside the 7 Hz bound used at the earlier measurements. That includes the four faster parents at Mach 0.78 and 30,000 ft pressure altitude. At Mach 0.84 the frequency residual is about 10 to 11 Hz on every parent for which that speed could be flown.**

In each of 158 parent-and-speed groups the course was refined by flown histories until the 19:41 timing residual was within 1 microsecond (largest 0.99). The frequency residual on that course:

| Parents | Speed from 18:42:12 | Groups | Timing met | Centred frequency residual at 19:41 | Within 7 Hz | Course | Latitude at 19:41 | Fuel at 19:41 (kg) |
|---|---|---:|---:|---|---:|---|---|---|
| 50 at Mach 0.67, 25,700 to 27,800 ft | own (0.67) | 50 | 50 | 0.19 to 0.99 Hz | 50 | 189.4 to 192.6 | 0.14 S to 0.51 S | 26,810 to 27,043 |
| same | 0.75 | 50 | 50 | 4.89 to 5.73 Hz | 50 | 188.9 to 191.7 | 0.93 S to 1.31 S | 25,976 to 26,329 |
| same | 0.84 | 50 | 50 | **9.97 to 10.95 Hz** | **0** | 188.6 to 191.1 | 1.78 S to 2.17 S | 24,642 to 25,136 |
| 4 at Mach 0.78, level at 300.9 hPa (30,000 ft) | own (0.78) | 4 | 4 | 6.59 to 6.60 Hz | 4 | 186.9 to 187.0 | 1.36 S to 1.39 S | 26,292 to 26,325 |
| same | 0.75 | 4 | 4 | 4.96 to 4.97 Hz | 4 | 186.9 to 187.1 | 1.07 S to 1.09 S | 26,597 to 26,630 |
| same | 0.84 | 4 | no supported course | | | | | |

Heights in feet are pressure altitudes. The geometric heights at 19:41 of the 108 histories that meet both measurements are 8,230 to 9,637 m. Longitudes at 19:41 are 93.48 E to 93.68 E for all 158. Every history: `MATCHED_AT_1941.csv`; figure: `MATCHED_AT_1941.png`.

Three things follow.

1. **The slow, low history is not singled out at 19:41 either.** 108 histories from 13 starting states meet all eight measurement components from 18:25 to 19:41 (the six preserved early components plus BTO and BFO at 19:41), with lift, thrust and fuel support throughout: 54 at the parent's own speed and 54 at Mach 0.75.
2. **The faster, higher family survives to 19:41, narrowly.** At Mach 0.78 and 30,000 ft the frequency residual is 6.6 Hz against a bound of 7 Hz. It arrives about 1.4 S with about 26,300 kg of fuel, against about 0.3 S and 26,900 kg for the Mach 0.67 histories.
3. **The 19:41 frequency measurement resists Mach 0.84 at these levels.** The residual grows with speed: about 0.6 Hz at Mach 0.67, 5.3 at 0.75, 6.6 at 0.78 and 10.4 at 0.84. It is set mainly by the southward ground speed at 19:41 in level flight.

## What the Mach 0.84 results do and do not show

- **From the 50 slower parents:** Mach 0.84 is supported by the lift, thrust and fuel rules to 19:41 at their held levels (25,700 to 27,800 ft pressure altitude) and the timing can be met. The frequency residual on that course is outside the 7 Hz bound on all 50. This agrees with the 10 to 11 November result for three earlier branches (about 11 Hz).
- **From the four faster parents:** all 64 histories stop on the thrust rule 40 to 43 s after the acceleration from Mach 0.78 begins. That is a limit under this commanded acceleration (0.0005 Mach per second) at 300.9 hPa and about 208 t. A slower acceleration was not tried, so sustained Mach 0.84 at that level is untested, not rejected.
- **Not tested:** Mach 0.84 at 35,000 ft or above, where the same Mach number is a lower true airspeed; a flight that is climbing, descending or turning at 19:41:03, which changes the frequency; and turn times other than 18:32:12, which change the course that meets the timing. The 7 Hz bound is the one used at the earlier measurements; a different bound gives a different count, and the residuals are listed so that it can be applied.

So the statement supported here is narrow: **level flight at Mach 0.84 at about 26,000 to 28,000 ft on the timing-matched course at 19:41, after a turn at 18:32, does not meet the 19:41 frequency within 7 Hz.** It is not a statement that the aircraft was not at Mach 0.84.

## Base grid (2,646 histories; `RESULTS_BASE_GRID.csv`, `SUMMARY_BY_PARENT_AND_SPEED.csv`)

| Speed from 18:42:12 | Supported to 19:41:03 | Left the fields (incomplete) | Stopped at a support limit |
|---|---:|---:|---:|
| Unchanged control | 30 | 4 | 20 (lift rule) |
| Parent's own Mach | 856 | 8 | 0 |
| Mach 0.75 | 826 | 38 | 0 |
| Mach 0.84 | 720 | 80 | 64 (thrust) |
| All | 2,432 | 130 | 84 |

- **Controls.** The 30 level Mach 0.67 parents continue supported on their own commands. The 20 climbing parents go on climbing and stop on the lift rule, as the saved control of 12 November does. The four faster parents keep their course of 210 degrees and leave the fields.
- **Left the fields.** All 126 non-control cases are on the two westernmost courses, 204 and 206 degrees, and end between 4,301 and 4,715 s. They are incomplete calculations at the western edge of the fields (91.5 E), which was left where it was. None is next to a timing bracket.
- **Brackets.** 158 of 162 parent-and-speed groups have two adjacent sampled courses, both supported, between which the timing residual changes sign. The other four are the faster parents at Mach 0.84, with no supported course.
- **Refinement.** 751 histories flown, 0 to 6 per bracket; every bracket ended within 1 microsecond; none met an unsupported history.
- 59 of the 158 matched histories are at 19:41 south of 1.25 S, the edge of the original height fields: all 50 at Mach 0.84, 5 at Mach 0.75 and the four faster parents at their own speed. They could not have been computed without the wider fields.

## Limits

- One history per first leg, all turning at 18:32:12. The other 755 histories accepted at 18:40 are not continued, and the range of turn times from 18:30 to 18:36 is not represented.
- Counts are counts of sampled histories, not probabilities, and a starting state with more first legs has more of them.
- Nothing here says whether any history meets the measurements after 19:41, or has the endurance to reach the final transmissions. The faster family arrives with about 600 kg less fuel than the slow one and is further south.
- In the non-control histories, any ongoing climb is ended over 120 s beginning at 18:42:12, then the reached pressure level is held. Other climbs, descents and speed schedules between 18:42 and 19:41 were not flown.
- The 34,000 ft starts have no parent here, because their turns were not supported at the bank angles tried at 18:39.

## Integrity of the early flight

Each history recomputes its parent's first 1,080 s from its own starting state on the wider height fields and is compared with the saved record.

- **A defect of mine, found by Codex during production.** The runner recorded any changed early decision but never raised the stop the method promises, and it wrote an exact-reproduction flag regardless. Codex supplied a repair with regression tests and a record audit. No history is known to have had a changed decision.
- **Audit result:** all 2,646 base records and all 751 refinement records pass. 2,213 base records were made before the repair and are audited from what they recorded (fuel trace, six saved predictions, identity guards and a conservative position bound); they do not carry sampled early states or a per-history lift minimum, and that limit stands. The other 433 base records and the 751 refinement records were made by the repaired runner and carry direct evidence. No early measurement or support decision changed in any history, and no stop marker was written.
- **An auditor rule I changed, since reviewed.** The first audit refused two histories that the engine had labelled `DOMAIN_OR_OPERATOR_FAIL`, its label for a field-edge exit met inside the fuel integration. I allowed that label under stated evidence; Codex confirmed the cause from the engine source and tightened the rule; the two histories pass the tightened rule and are counted among those that left the fields. Details in `INTEGRITY_REPAIR.md`.
- **Native reproduction controls:** three saved histories recomputed with the repaired runner are bit-identical to the earlier records. This is a three-history check, not a replay of every production history.

## Gate, cost and deviations

- Gate: four of four passed before production (`GATE_RESULT.json`).
- Cost: 2,646 base histories at about 13 s each (forecast 40 s), about 4.2 hours elapsed in two processes over four invocations; 751 refinement histories in about 1.3 hours over two invocations.
- Deviations: (1) the integrity defect and repair above, during production; (2) the auditor change above; (3) the first gate launch selected no cases because of a case-selection error in the runner, corrected before any history was computed; (4) the refinement mode and both analysis scripts were written while production ran, the refinement rule itself having been fixed in the method beforehand; (5) the third production invocation started with the unrepaired code before I had seen the repair, and was stopped on record boundaries after 13 histories; (6) the machine restarted during the refinement, which was resumed from whole records.
- `GROUP_UPDATE.md` (Codex) was written during production and describes the stage as in progress.

## Files

`METHOD.md`, `INTEGRITY_REPAIR.md`, `CASE_MANIFEST.csv`, `as_runner.py`, `alt_commands.py`, `prefix_integrity.py`, `audit_prefixes.py`, `test_prefix_integrity.py`, `analyze.py`, `analyze_refine.py`, `figure_matched.py`, `GATE_RESULT.json`, `RESULTS_BASE_GRID.csv`, `SUMMARY_BY_PARENT_AND_SPEED.csv`, `SUMMARY_BASE_GRID.json`, `BRACKETS.csv`, `PREFIX_AUDIT_BASE_GRID.json` and `.csv`, `MATCHED_AT_1941.csv`, `SUMMARY_REFINEMENT.json`, `MATCHED_AT_1941.png`, `RUN_LOG_0of2.json`, `RUN_LOG_1of2.json`. Raw records (about 2.8 GB) are kept on the working machine.

## Not run

Any flight after 19:41:03. The 755 unselected histories. Mach 0.84 from the faster parents at a slower acceleration. Any higher cruise level than 300.9 hPa (about 30,000 ft pressure altitude; a higher level has lower pressure). Gentler turns for the 34,000 ft starts. A wider western edge.

## Independent published-record review (Codex, 13 November 2026)

The published matched table was cross-checked against the full audit table at
`1fbba492cbf06e9709a0c9faf1f15115aff754b1`: 3,397 unique audited records pass
(2,213 legacy and 1,184 with direct prefix evidence). All 158 selected timing
matches have direct prefix evidence, including the one selected base-grid
history. Their recorded timing and frequency values reproduce the 158 timing
passes and 108 frequency passes. The 751 refinement histories sum correctly;
the largest absolute selected timing residual is 0.9915223483694717 microseconds.
This review checked the published records and selection code; it did not reopen
the operating machine's raw histories or repeat native flight integrations.

The earlier phrase "seven measurements" in this findings text was a counting
error. The six preserved early components and the two at 19:41 make eight.
The correction changes no residual, acceptance bound, selected case or result.
The group-facing update is in `GROUP_UPDATE.md`; the next-stage preparation
boundary is in `NEXT_STAGE.md`.
