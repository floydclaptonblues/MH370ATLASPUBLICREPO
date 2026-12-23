# Northern closing run (second-turn range 0 to 32 degrees): findings

13 November 2026. Replaces the findings of 12 November, which covered 8 of the 25 configurations. Method fixed at `ea4a2b4`; control gate passed at `fced013`; decision rule as amended at `b87efb9` (Amendment 1); retry of the 17 blocked configurations fixed at `e7f5634` and its gate passed at `fa14429` (Amendment 2); allowance held back for the checks at `4cddce8` (Amendment 3); the last two configurations completed under Amendment 4 (`2452a90`), a recorded deviation. The 22:41 observation was not read.

## Answer: located, for this arrival, this model and this response family

All 25 configurations were computed. Under the rule of Amendment 1 the northern end is **located**: at target Mach 0.605 and at every lower speed in the list (0.600, 0.595, 0.590) every selected configuration, including the latest climb start and no climb, ends outside the fuel-exhaustion response family, and none is unresolved.

- **Compatible responses are present down to target Mach 0.610 and absent from Mach 0.605 to 0.590.**
- At the four lower speeds the fuel outlasts the second final transmission: by 59 to 78 s at Mach 0.605, 177 to 190 s at 0.600, 293 to 302 s at 0.595 and 407 to 412 s at 0.590. That is a statement about which terminal response applies. It does not show those flights to be impossible.
- The northernmost compatible state is at **28.953 S, 99.136 E** (Mach 0.610), an airborne model state at 00:19:37, not an impact position. The end lies between Mach 0.610 and 0.605, the spacing of the grid.

What "located" covers and what it does not. It is the northern end of one family of solutions: this arrival at 19:41, fuel-flow multiplier 1.000, one climb profile to one cruise pressure, and a flight that runs out of fuel before the final transmissions. It is not a northern limit on where the aircraft could be. Other arrivals, cruise levels, fuel flows and terminal responses are outside it.

How this should be read (added 13 November after review). Three things are distinct. First, the finite grid selected before the run was completed, under an amended procedure. Second, in that grid the outcome changes between the sampled targets Mach 0.610 and 0.605: a sampled transition, with nothing computed between them. Third, whether other speeds, climb schedules, turn solutions, arrivals or terminal behaviours allow states farther north is a wider question that this run does not answer. "Located" is the word of the rule written in Amendment 1 and means the second of these. A finite search is not a proof about every intermediate speed or every turn solution.

One procedural point bears on the answer. The two Mach 0.590 configurations were completed under Amendment 4, written after the outcomes of the other 23 were known; it released the unused part of the allowance held for the checks. It changed no rule by which a flight or response is accepted and stayed inside the original 60,000 s. Without it the answer would have been "unresolved" at 23 of 25.

## Outcomes by configuration (`CONFIGURATION_RESULTS.csv`, `SELECTION_OUTCOMES.csv`)

| Target Mach | Climb start (s after 19:41:03) | Fuel exhaustion relative to 00:19:29 | Outcome | Compatible responses | Latitude at 00:19:37 |
|---|---|---|---|---:|---|
| 0.625 | 10,797 | 28.9 s after | Outside the family (after 00:19:37) | | |
| 0.625 | 11,697 | 59.0 s before | Compatible | 16 of 136 | 29.655 to 29.657 S |
| 0.625 | 12,597 | 146.6 s before | Compatible | 28 of 276 | 29.697 to 29.700 S |
| 0.625 | 13,497 | 234.0 s before | Compatible | 16 of 138 | 29.713 to 29.716 S |
| 0.620 | 11,697 | 56.0 s after | Outside the family | | |
| 0.620 | 12,597 | 29.9 and 28.8 s before | Compatible | 36 of 150 | 29.438 to 29.498 S |
| 0.620 | 13,497 | 115.6 and 114.5 s before | Compatible | 48 of 414 | 29.466 to 29.516 S |
| 0.620 | 14,397 | 201.9 and 200.8 s before | Compatible | 32 of 276 | 29.465 to 29.513 S |
| 0.615 | 12,597 | 85.2 s after | Outside the family | | |
| 0.615 | 13,497 | 1.5 s after | Mapped, none compatible | 0 of 14 | |
| 0.615 | 14,397 | 82.8 s before | Compatible | 16 of 138 | 29.210 to 29.212 S |
| 0.615 | 15,297 | 167.0 s before | Compatible | 32 of 276 | 29.224 to 29.228 S |
| 0.610 | 14,397 | 35.1 s after | Outside the family | | |
| 0.610 | 15,297 | 47.2 s before | Compatible | 14 of 112 | 28.953 to 28.955 S |
| 0.610 | 15,344 (latest) | 51.5 s before | Compatible | 28 of 240 | 28.954 to 28.957 S |
| 0.610 | no climb | 26.6 s before | Compatible | 32 of 140 | 28.983 to 28.987 S |
| 0.605 | 15,297 | 71.4 s after | Outside the family | | |
| 0.605 | 15,344 (latest) | 67.1 to 67.3 s after | Outside the family | | |
| 0.605 | no climb | 86.1 s after | Outside the family | | |
| 0.600 | 15,344 (latest) | 184.6 to 184.8 s after | Outside the family | | |
| 0.600 | no climb | 198.2 s after | Outside the family | | |
| 0.595 | 15,344 (latest) | 300.8 s after | Outside the family | | |
| 0.595 | no climb | 309.6 s after | Outside the family | | |
| 0.590 | 15,344 (latest) | 415.2 s after | Outside the family | | |
| 0.590 | no climb | 419.5 s after | Outside the family | | |

"Outside the family" means fuel exhaustion later than 00:19:37, which is 8 s after 00:19:29. Totals: 194 returned flights, 20 mapped representatives, 2,310 terminal responses, 298 compatible, in 11 configurations. A "representative" is one of the solutions this finite search returned for a configuration; it does not show that the configuration has only one solution. The compatible responses are variants of the terminal response (bank direction and onset time) on those flights, not independent routes.

Compatible states by target speed (conditional airborne model states at 00:19:37, not impact positions):

| Target Mach | Compatible responses | Latitude | Longitude | Height (m) |
|---|---:|---|---|---|
| 0.625 | 60 | 29.655 to 29.716 S | 98.455 to 98.548 E | 6,130 to 7,998 |
| 0.620 | 116 | 29.438 to 29.516 S | 98.573 to 98.733 E | 6,403 to 8,404 |
| 0.615 | 48 | 29.210 to 29.228 S | 98.884 to 98.924 E | 6,671 to 7,919 |
| 0.610 | 74 | 28.953 to 28.987 S | 99.092 to 99.136 E | 6,460 to 8,115 |

## Why the family ends where it does

Fuel. At lower target speed the aircraft burns less, so the fuel lasts longer. Within one speed, a later climb start brings exhaustion earlier (the aircraft spends longer at the lower, less economical level), and the latest climb start exhausts fuel slightly earlier than no climb at all. At Mach 0.610 the three latest options still run out 27 to 52 s before 00:19:29. At Mach 0.605 the earliest of them runs out 67 s after 00:19:29, which is 59 s after the second transmission, and the interval grows by about 116 s for each further 0.005 of Mach, to 407 s at Mach 0.590. No timing measurement, lift, thrust or speed rule excluded anything at these speeds; the measurements from 19:41 to 00:11 were fitted at every speed computed.

This end is conditional on the things held fixed: this arrival, the fuel-flow multiplier 1.000, one climb profile to one cruise pressure, the fuel on board at 19:41 on this arrival, and the response family studied (fuel exhaustion before the final transmissions). A higher fuel flow, a different level history or a different response at the final transmissions would move it or remove it.

## The turn search

Every computed configuration returned converged turn solutions: first turn 7.5 to 7.9 degrees, second turn starting 5,642 to 5,683 s after 19:41:03 for the converged solutions, and a second-turn course change that grows steadily as the speed falls: 16.0 to 16.3 degrees at Mach 0.625, 16.0 to 16.9 at 0.620, 17.2 to 17.4 at 0.615, 17.8 to 18.0 at 0.610, 18.5 to 18.6 at 0.605, 19.3 to 19.4 at 0.600, 20.0 to 20.1 at 0.595, 20.8 to 20.9 at 0.590. Nearly all lie beyond the 16-degree edge of the earlier range, which is why the first issue of this run was stopped. None lies on an edge of the present ranges (first turn 0 to 20 degrees, second-turn start 4,500 to 6,300 s, second turn 0 to 32 degrees), and no configuration reached the limit on trial flights (68 to 90 used of 160). At three Mach 0.620 configurations the search also returned a grid solution with the second turn starting at 5,400 s, and at several others an unconverged solution inside the acceptance band; these were kept as separate representatives.

## Checked positions (`NUMERICAL_CHECKS.json`, `NUMERICAL_CHECKS_NO_WARMUP.json`)

| Extreme | Response | Position at 00:19:37 | Treatments passed | Check |
|---|---|---|---|---|
| Northernmost and easternmost | `A09_M0.6100_CS15297.000#R0\|-60\|O-12` | 28.9531 S, 99.1357 E, 7,611 m | the two warm-up treatments | Half step agrees: 0.47 m, 0.029 Hz; compatibility and flags unchanged |
| Northernmost without warm-up | `A09_M0.6100_CS15297.000#R0\|-60\|O-7` | 28.9541 S, 99.1323 E, 8,047 m | all four | Half step agrees: 0.40 m, 0.045 Hz; unchanged |
| Southernmost and westernmost of this run | `A09_M0.6250_CS13497.000#R0\|+60\|O-14` | 29.7160 S, 98.4553 E, 6,130 m | the two warm-up treatments | **Numerically unresolved**: 4.5 m at half step and 3.2 m at quarter step against the 1 m criterion; compatibility and flags unchanged at every step |
| Southernmost without warm-up | `A09_M0.6250_CS13497.000#R0\|+60\|O-8` | 29.7155 S, 98.4602 E, 6,704 m | all four | **Numerically unresolved**: 4.6 m and 3.3 m |

The checks repeat the flight and the terminal response at half the integration step. Agreement to under a metre describes how well the calculation reproduces itself. It is not the accuracy with which the model locates the aircraft. Only the extreme responses were repeated, not all 298.

The northern state is 128.5 km beyond the northernmost state of the lower-speed run (29.8833 S, 98.3491 E, Mach 0.630) and 66.6 km beyond the northernmost state reported on 12 November (29.4385 S, 98.7331 E, Mach 0.620). The southern witness of this run does not extend any earlier extreme.

Treatments (298 compatible responses): 269 and 272 pass the two warm-up treatments; 73 and 76 pass the two no-warm-up treatments. All 11 compatible configurations have responses that pass without warm-up. The treatments are alternative assumptions about the terminal's frequency behaviour, not votes.

## Cost, gates and restarts

- This issue: 58,611 s of its 60,000 s allowance, including both gates and the checks (2,571 powered-flight and 2,334 terminal evaluations). With the stopped first issue (10,979 s): 69,590 s.
- By target speed, from the evaluation ledgers: about 1,060 s per configuration at Mach 0.625 and 1,280 s at 0.620; 2,300 s at 0.615, 3,300 s at 0.610, 3,400 s at 0.605 and about 2,500 s at 0.600 to 0.590, against a forecast of 1,500 s.
- Gates: four reproduction controls exact, three terminal controls identical, sealed observation unread, Mach 0.65 control flight supported. Retry gate: all 17 blocked schedules accepted by the local input range; a completed Mach 0.620 flight reproduced exactly; flights at Mach 0.615 and 0.590 integrated to 20:41 and to 00:11.
- The machine restarted twice (once in the first attempt, once in the retry). Four evaluations in flight were repeated from the saved records, and 480 s of reserved time for them is counted in the total. No completed record was altered.

## Deviations and shortcomings

1. **Seventeen configurations failed at first on an input range inherited from an earlier experiment** (target speeds accepted only between Mach 0.62 and 0.86). The gate had tested no flight below Mach 0.62. They were retried under Amendment 2 with a local lower bound of Mach 0.590 on the commanded speed; the realised-speed rule (Mach 0.55) and every physical check were unchanged. The failed records are kept in `failed_attempt_1/`.
2. **The stopping rule was changed with results in view (Amendment 4).** The lower speeds cost about twice the forecast. Amendment 3, written before any position from the retry had been read, held 2,000 s back for the checks and said the search would not be relaunched after pausing at 57,700 s. The pause took effect with the two Mach 0.590 searches in progress. The checks then cost about 100 s. Amendment 4 released the unused reserve to finish those two searches, with a new pause at 59,400 s that was not reached. They needed 769 s more. This is a departure from a stated stopping rule and is reported as one; it added no configuration and changed no acceptance rule.
3. The written decision rule was amended after the run began and before any configuration was complete (Amendment 1), following review.
4. The southernmost witness does not meet the 1 m criterion at half or quarter step (it differs by a few metres). It is kept labelled as unresolved.
5. `treatment_tables.py` was run once before `finish_analysis.py geography` by mistake and produced an unchanged table from the old inputs; it was rerun in the proper order. The tables in this directory are from the proper order.
6. The map legend first described its points by the full range of speeds computed (Mach 0.590 to 0.625). The points are the 298 compatible responses, which lie at Mach 0.610 to 0.625. Legend and title corrected on 13 November; no position changed.

## Not run

No other arrival, cruise level, fuel-flow multiplier or starting state. No speed below Mach 0.590. No glide calculation. No other terminal response family, so nothing here says what a flight with fuel remaining at the final transmissions would have done.
