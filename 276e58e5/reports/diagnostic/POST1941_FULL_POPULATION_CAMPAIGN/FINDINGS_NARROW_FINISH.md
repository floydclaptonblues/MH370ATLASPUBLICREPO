# Narrowed finish — findings (12 November 2026)

**Question (frozen in `NARROW_FINISH.md`):** do the specified configurations produce verified final-transmission states beyond the previously sampled northern or southern extremes?

**Answer:** yes, at both ends, for the configurations computed. This is a limited catalogue-extension result. It is not a geographic envelope, and it excludes nothing in the 5,458 configurations that were not computed.

All positions below are conditional airborne model states at the final transmissions (00:19:29 and 00:19:37 UTC). They are not impact positions and not glide end states. The 22:41 observation stayed sealed: predictions are saved and were compared with nothing.

## What was executed

* Production: all 39 selected configurations (22 specified + 17 previously searched ones completed). Final checkpoint `8abaa7e`, both workers `LEVEL_COMPLETE`.
* `finish_analysis.py checks` (charged propagation), `finish_analysis.py geography`, `accounting.py`.
* Not run: transition refinement, additional speeds, additional arrivals, glide calculations, any comparison with the 22:41 observation.

## 1. Compatible flights and final-transmission positions

Eighteen of the 39 configurations returned flights that fit the specified timing measurements (20:41, 21:41, 00:11 fitted) and whose fuel-exhaustion response is compatible with the final transmissions. They contribute 376 compatible responses (each with a state at 00:19:29 and at 00:19:37). Per-configuration ranges are in `COMPATIBLE_CELLS_SUMMARY.csv`; every state is in `NEW_COMPATIBLE_POSITIONS.csv`.

| Group | Configurations with compatible responses | Responses | Latitude at 00:19:37 | Longitude at 00:19:37 | Height at 00:19:37 |
|---|---|---|---|---|---|
| Descending arrival, turn 18:36, course 165° (index 9), Mach 0.655 and 0.66 | 6 of 6 | 96 | 31.216°S to 30.924°S | 97.056°E to 97.413°E | 4,341 to 8,342 m |
| Level arrival, same turn and course (index 3), late climb or no climb, Mach 0.655 and 0.66 | 10 of 12 | 250 | 31.168°S to 30.903°S | 97.152°E to 97.428°E | 5,719 to 8,463 m |
| Level arrivals with the 18:30 turn (indices 0 and 2), Mach 0.71, climb at 19:41:03 | 2 of 4 | 30 | 34.063°S to 33.917°S | 93.961°E to 94.152°E | 3,917 to 4,558 m |

Of the 376 responses, 280 are compatible only with the satellite-terminal warm-up assumption, 54 under every treatment evaluated, and 42 under some but not all treatments (flags are listed per state).

## 2. Does any verified position extend the previous catalogue?

Previous catalogue: 567 compatible states at 00:19:37.

| Extreme | Previous (source, response) | New response | New position at 00:19:37 | Beyond previous | Numerical check |
|---|---|---|---|---|---|
| North and east | 31.5097°S, 96.8289°E — `NEW_BRANCH_TERMINAL/ONSET_RESULTS.csv`, `DESC_CL2041_HOLD067__D150_M0.67_C312_T0840_C165__M0.67_C189.81\|L1.000\|-60\|O-14` | `A03_M0.6550_CS14397.000#R0\|-60\|O-9` | 30.9034°S, 97.4283°E | 88.3 km | Verified at half step |
| South | 34.0319°S, 94.0061°E — `POST1941_SPEED_CLIMB_ENVELOPE/ONSET_RESULTS.csv`, `LVL_M0.71_CS00000\|+60\|O-7` | `A02_M0.7100_CS00000.000#R0\|+60\|O-6` | 34.0634°S, 93.9665°E | 5.1 km | Verified at half step |
| West | 34.0315°S, 94.0014°E — same source, `LVL_M0.71_CS00000\|+60\|O-13` | `A02_M0.7100_CS00000.000#R0\|+60\|O-13` | 34.0630°S, 93.9613°E | 5.1 km | Verified at half step |

Separations are great-circle distances between the two states; they are not arc lengths. On the fixed 00:19:29 reference arc (origin 33°S, positive southward) the verified along-arc coordinates of the combined catalogue now run from −310.9 km to +167.8 km (previously −222.7 km to +162.7 km).

**Nominal candidate, not verified.** On the descending arrival (index 9), `A09_M0.6550_CS05397.000#R0|-60|O-14` at 30.9235°S, 97.4126°E lies 85.6 km beyond the previous northern extreme. Its numerical check is unresolved (below). It does not change the reported extreme, because the verified index-3 state lies farther north and east.

### Numerical checks (`NUMERICAL_CHECKS.json`, log `FINISH_CHECKS.log`)

Six distinct flights carry the global and per-arrival extremes. Each was repeated with the powered-flight step halved, then propagated through the terminal response from the tighter fuel-event state.

| Flight | Extremes carried | Outcome | Largest terminal position change (half / quarter step) |
|---|---|---|---|
| `A03_M0.6550_CS14397.000#R0` | global north, east; index 3 north, east | Verified at half step | within 1 m |
| `A02_M0.7100_CS00000.000#R0` | global south, west; index 2 all four | Verified at half step | within 1 m |
| `A03_M0.6600_NC#R1` | index 3 south, west | Verified at half step | within 1 m |
| `A00_M0.7100_CS00000.000#R0` | index 0 all four | Unresolved | 2.8 m / 4.1 m |
| `A09_M0.6550_CS05397.000#R0` | index 9 north, east | Unresolved | 1.0 m / 1.2 m |
| `A09_M0.6600_CS07197.000#R0` | index 9 south, west | Unresolved | 2.0 m / 3.0 m |

For the three unresolved flights the powered-flight comparison passed, and every acceptance, compatibility and stopping classification was unchanged at both step sizes. The only criterion not met is the frozen 1 m tolerance on terminal position; the largest change is 4.1 m. Under the frozen rule they remain numerically unresolved, and the tolerance was not altered after seeing the result. The states themselves are about 18 km or more inside, or 85 km outside, the previous extremes, so a metre-scale change cannot move them across either comparison; that observation is offered as context, not as verification.

## 3. The other selected configurations

| Configurations | Outcome | Stopping reason |
|---|---|---|
| `A00_M0.7200_CS00000.000`, `A02_M0.7200_CS00000.000` | No returned flight | Fuel exhaustion occurred in every one of the 16 flights searched before a flight fitting the timing measurements was obtained |
| `A03_M0.6550_CS13497.000` | 6 returned flights, outside the response family | Fuel exhaustion 36.8 s after 00:19:29 — still powered at the final transmissions |
| `A03_M0.6600_CS11697.000` | 9 returned flights, outside the response family | Fuel exhaustion 16.5 to 16.9 s after 00:19:29 |
| 17 previously searched configurations at Mach 0.655 (`A00`–`A11` climb at 19:41:03; `A12`, `A13`, `A14`, `A15`, `A17` no climb) | 103 returned flights, all outside the response family | Fuel exhaustion 434 to 913 s after 00:19:29 |

"Outside the response family" means the model aircraft still has fuel at the final transmissions, so the fuel-exhaustion-triggered log-on sequence evaluated here does not apply. No terminal map is defined for these flights; this is a computed result, not a forecast. Within compatible configurations, incompatible individual responses stopped on the operational Mach/calibrated-airspeed limit or reached 00:19:37 without meeting the transmission measurements (`SELECTION_OUTCOMES.csv`).

## 4. Counts, cost, open questions

**5,750-configuration base grid (`ACCOUNTING_5750.csv`):**

| Status | Configurations |
|---|---|
| Search complete, no flight returned (250 of these are Mach 0.65 supplemental-policy stops) | 252 |
| Flights returned and extended; no applicable terminal map | 19 |
| Terminal maps complete with compatible responses | 18 |
| Searched, terminal stage not run (outside this selection) | 3 |
| Not computed | 5,458 |

Unique responses 3,016, of which 376 compatible; 24 of 24 required terminal maps complete. 64 base-grid configurations match earlier calculations exactly and 4 nearly; 60 of the exact matches are among the uncomputed.

**Cumulative cost:** 49,909 s numerical time charged of the 2,700,000 s ceiling (1.8%), including the gate and the numerical checks; 5,169 powered-flight and 3,060 terminal evaluations. No ceiling was reached; pauses were batch and wall-time pauses with clean checkpoints.

**Open questions (none pursued here):**

1. The northern extreme is carried by a configuration next to one that is outside the response family (level arrival, Mach 0.655: climb at 14,397 s is compatible with fuel exhaustion 9.8 s before 00:19:29; climb at 13,497 s is still powered). Climb times between the two were not computed, so the northern limit of this family on this arrival is not located.
2. Target Mach between 0.65 and 0.655 remains untested. Mach 0.65 stops are supplemental-policy stops, not aircraft-performance results.
3. The southern extension is 5 km and comes from a neighbouring arrival at the same speed. Mach 0.72 returned no flight on either arrival; speeds between 0.71 and 0.72 were not computed.
4. Arrivals outside the four used here (indices 0, 2, 3, 9) remain unresolved. The extremes reported are extremes of what was computed.
5. Three flights at per-arrival extremes are numerically unresolved at the 1 m terminal-position tolerance.
6. Three searched configurations (`A00`, `A01`, `A02` `_M0.6550_CS13497.000`) have no terminal stage.
7. The 22:41 comparison has not been made.

## Deviations from the frozen procedure

1. After the frozen geography run, the map legend was moved from lower left to upper left because it covered the southern markers (`finish_analysis.py` line 207, one argument). No table or number changed; the self-test passes; geography and accounting were re-run and are the committed versions.
2. `COMPATIBLE_CELLS_SUMMARY.csv` is an additional per-configuration summary derived only from `NEW_COMPATIBLE_POSITIONS.csv`.
3. The legend text for the southern group originally read "Mach 0.71–0.72"; only Mach 0.71 returned flights. Corrected on review (below).

## Corrections after Codex review, 12 November (no flight recomputed)

1. **Map legend:** the southern group is now labelled Mach 0.71.
2. **Comparison table:** the claim label "inside the previous catalogue" is replaced by "does not extend this previous directional extreme". The old label was too broad: for example the level-arrival southernmost state at 31.1681°S does not extend the previous southern extreme but lies north of the previous northernmost latitude. Coordinates, distances and extension flags are unchanged.
3. **Arrivals:** the 22 targeted configurations use four arrivals; with the 17 completed configurations the 39-configuration job spans 17 distinct arrivals.
4. **Terminal treatments of the three verified extremes** (four treatments evaluated: two frequency formulations, each with and without satellite-terminal warm-up). North and east, `A03_M0.6550_CS14397.000#R0|-60|O-9`: compatible only with warm-up, under both formulations. West, `A02_M0.7100_CS00000.000#R0|+60|O-13`: the same. South, `A02_M0.7100_CS00000.000#R0|+60|O-6`: compatible under one treatment only (frozen equations, no warm-up). These assumptions belong with the coordinates wherever they are quoted.
5. **Unresolved checks:** the 1 m terminal-position criterion was the intended frozen requirement, and it compares positions at a common clock time (00:19:37), whereas the 150 m powered-event comparison is made at each calculation's own fuel-exhaustion time. The two are separate tests and the powered tolerance is not an uncertainty to carry forward. Both finer calculations were compared with the nominal one, so a larger quarter-step difference does not show divergence. The three witnesses did not satisfy the frozen repeatability criterion and stay unresolved. Only 6 witness flights were checked; the 376 compatible responses are not 376 individually verified flights. Passing the check shows numerical stability under the specified comparison, not metre-level knowledge of the aircraft's position.
6. **The 478 km separation and the terminal treatments.** The single northernmost and single southernmost responses are compatible under different treatments, so that exact pair is not demonstrated under one common terminal assumption. Read from the saved states treatment by treatment (`EXTREMES_BY_TERMINAL_TREATMENT.csv`, no flight recomputed), each of the four treatments has its own compatible northern and southern state on the same two flights, at neighbouring response onsets 60 m or less from the single extremes, and the separation within each treatment is 478.3 to 478.4 km. All four responses involved (`A03_M0.6550_CS14397.000#R0|-60|O-9` and `O-8`; `A02_M0.7100_CS00000.000#R0|+60|O-6` and `O-7`) were among those covered by the half-step check and passed it. The treatments are assumptions under evaluation, not independent votes; passing more of them carries no probability weight, and the dependence of one response says nothing about every possible flight near the same latitude.
