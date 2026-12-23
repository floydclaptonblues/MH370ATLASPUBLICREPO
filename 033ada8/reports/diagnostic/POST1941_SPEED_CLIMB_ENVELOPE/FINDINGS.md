# Post-19:41 speed and climb-time envelope — findings (two tranches)

Method frozen at `5ef4610`; gate amended and refrozen at `c867e60` before production; second tranche frozen at `344cfb1` before its flights. Everything below is a conditional model state. None is a located aircraft, and none is an impact position: the calculation stops at the final transmission at 00:19:37.

## What was executed

| | attempts | propagation time |
|---|---|---|
| Fit gate, first attempt (not passed) | 14 flights | 118 s |
| Fit gate, amended (passed, 3 of 3 exact) | 12 flights | 109 s |
| Terminal gate (passed, 3 of 3 identical) | 3 runs | 10 s (wall, upper bound) |
| Turn fits, first tranche, 31 cells | 192 flights | 1,897 s |
| Turn fits, second tranche, 13 cells | 89 flights | 928 s |
| Terminal responses, 17 cells | 2,076 runs | 3,117 s |
| Half-step checks | 4 runs | 9 s |
| **Total** | **2,390** | **6,189 s of the 7,200 s ceiling** |

Sample: 3 of the 22 distinct 19:41 arrivals (`INCOMING_POPULATION.csv`): one level first leg, one descending first leg, one published arrival already at cruise level. 44 cells of (arrival, Mach held from 20:41, climb start). 22:41 stayed sealed; 30 predictions are saved in `PREDICTIONS_2241_SEALED.csv` and were compared with nothing.

"Fitted" below means the three timing values at 20:41, 21:41 and 00:11 (all within 1 µs; acceptance bound 43 µs). The Doppler values at those epochs are diagnostic and were all within 6.0 Hz. See `OBSERVATION_ROLES.csv`.

## Results by class (`CELLS.csv`, `MAP_MACH_CLIMB.png`)

| class | cells |
|---|---|
| Admissible: fitted, supported to the fuel event, at least one terminal response compatible with the final frequency pair | 16 |
| Measurement violation | 1 |
| Outside the fuel-triggered response family: fuel event after 00:19:37 | 13 |
| Outside the fuel-triggered response family: fuel exhausted before 00:11 | 11 |
| Model support limit (target 0.65) | 3 |
| Parameter boundary, search failure, budget unresolved | 0 |

Every cell that reached 00:11 was fitted; no turn parameter reached a domain edge and no solver failed. Of 2,076 terminal responses, 244 are compatible. In every admissible cell the compatible onsets lie 6–14 s before 00:19:29 and occur for both bank directions in equal numbers. Flags: frozen-equation calibration with warm-up 220, without 61; historical-offset calibration with warm-up 216, without 64.

## Answers

**1. Do supported, compatible histories exist below target Mach 0.67?** Yes, in this sample. Five admissible cells hold 0.66 (level arrival with climbs starting 23:11, 23:41 and 00:03:46; descending arrival with climbs 21:11 and 21:41) and one holds 0.655 (level arrival, climb 00:03:46). All need a late climb: at 0.66 with an earlier climb the aircraft still has fuel after the final transmissions. Target 0.65 stops at the powered model's support limit on all three arrivals.

**2. Which combinations extend the final-transmission geography?** Speed sets the position along the arc; climb time mainly sets whether the fuel event falls before the final transmissions, and moves the position by only a few kilometres at a given speed.

| Mach held | latitude at 00:19:37 | longitude | cells |
|---|---|---|---|
| 0.655 | 32.04–32.05°S | 96.28–96.29°E | 1 |
| 0.66 | 32.23–32.29°S | 95.98–96.11°E | 5 |
| 0.67 | 32.61–32.67°S | 95.55–95.70°E | 2 |
| 0.68 | 32.94–33.01°S | 95.26–95.36°E | 2 |
| 0.69 | 33.28–33.34°S | 94.86–94.99°E | 2 |
| 0.70 | 33.31–33.70°S | 94.37–94.95°E | 2 (published arrival north of the descending arrival) |
| 0.71 | 33.70–34.03°S | 94.00–94.47°E | 2 |

Across all 244 compatible responses (`RANGES.csv`, `EXTREMES.csv`, `MAP_FINAL_TRANSMISSION_POSITIONS.png`): at 00:19:29, 32.03–34.02°S, 94.01–96.29°E; at 00:19:37, 32.04–34.03°S, 94.00–96.29°E. Along the reference curve (a quadratic through the saved 00:19:29 positions, origin at 33°S, 95.25°E) the span is 465 km, from 217 km north-east to 249 km south-west of the origin; offsets across it are within −7 to +6 km. The 00:19:29 timing value is diagnostic: predicted values are within −4 to +23 µs of 18,400 µs.

The northernmost and easternmost response is 0.655 on the level arrival (the lowest speed, as it happens — this was found, not assumed). The southernmost and westernmost are 0.71 on the level arrival with the climb at 19:41. That southern end, 34.03°S at the final transmission, is about 55 km along the arc beyond the southernmost final-transmission position in the existing catalogue (33.71°S). The northern end, 32.04°S, lies inside the existing catalogue's range (which reaches 31.51°S on other arrivals). This sample therefore extends the catalogue southward and not northward; the three arrivals used here are not the northernmost arrivals.

Height at 00:19:37 ranges from 3.7 to 8.4 km, lowest in the cells with the longest interval between fuel event and log-on.

**3. Does either sampled end meet a measurement or supported performance constraint?** Neither end is set by a measurement. The high-speed end is set by endurance: at 0.72 fuel is exhausted before 00:11 on all three arrivals even with the most economical sampled climb (19:41), and the last admissible cells arrive at 00:11 with 27–343 kg. That is a performance constraint of the fuel model at multiplier 1.000, and it is the reason the response family does not apply — not an observed mismatch. The single measurement violation is interior: descending arrival, 0.66, climb 20:41, fuel event 6 s before log-on, so that only onsets later than the compatible 6–14 s window are available.

**4. Does either end remain open at a model, parameter or computational boundary?** The low-speed end is open at a model boundary. 0.655 is admissible; 0.65 is stopped by the powered model's table-support margin (buffet, thrust, upper Mach limit and fuel flow were all satisfied; the record does not itemise the margin further). That is a limit of the performance data, not evidence about the aircraft. The late-climb edge is a declared-domain boundary: the lowest-speed admissible cells use the latest start that completes by 00:11, and climbs finishing later, or no climb, were not sampled. The high-speed end is closed at 0.01 resolution for these three arrivals (0.705/0.715 unsampled). `BOUNDARIES.csv` lists each end.

**5. Which unresolved degree of freedom would most directly test a further extension?** In order:
1. The other 19 arrivals. Position along the arc at a given speed differs between arrivals by up to about 70 km here, and the existing catalogue's northern end (31.51°S) is on an arrival not sampled in this stage. Running 0.655–0.66 with a late climb on the northernmost arrivals is the most direct test of a northward extension.
2. The low-speed model boundary: whether the performance data can be supported below 0.65. This is a data question, not a parameter to adjust.
3. Climb variations outside the declared domain (incomplete or absent climb, other rates and target levels), which control fuel-event timing and so which speeds are applicable.
4. The fuel-flow multiplier, held at 1.000. Endurance sets the high-speed end, and the interval "fuel event after the final transmissions" removes 13 cells; both move with the multiplier. It was not varied and must not be chosen for its effect on position.
5. 22:41, still sealed, is the one retained observation not yet used.

## Fuel-event time (`FUEL_EVENT_TIME.png`)

The event time is an output and ranges from 68 min before to 15 min after 00:19:29 over the sample. It becomes earlier by roughly 3.5–4 min per 0.01 Mach, and earlier by 3–6 min per hour of climb delay. In the admissible cells the event precedes log-on by 11–496 s; no interval was imposed. Cells with the event after 00:19:37 are inapplicable to the fuel-triggered family; they are not rejected by any observation.

## Numerical checks

Half-step repeats of the responses at the four geographic extremes (three distinct responses in two cells): position within 3 mm, velocity within 2×10⁻⁵ m/s, frequencies within 5×10⁻⁵ Hz, compatibility unchanged (`HALF_STEP_CHECKS.json`). Every extension to the fuel event reproduced its fit at the fitted epochs exactly.

## Limits of these statements

* A finite sample: 44 cells on 3 arrivals. The extents are those of the sampled admissible cells. Unsampled: 19 arrivals; speeds 0.73, 0.74, 0.76–0.79, 0.81–0.85 (all expected to be endurance-limited by the trend but not computed); most intermediate climb times; 0.005 steps other than 0.655.
* One solution per cell, continuous with the seed. Other turn solutions inside the unchanged domains were not searched and are not excluded.
* Speeds above 0.71 were classified from the flight at the seed turn parameters (turns were not refitted once fuel ran out before 00:11); turn changes of this size alter fuel use by a few kilograms.
* "Measurement violation" is conditional on the response family, including its rule that the response cannot begin before the fuel event.

## Deviations

1. First gate attempt not passed: the solver refined a source solution whose 20:41 residual (−0.124 µs) lay outside this solver's 0.1 µs target. The gate was amended to fly source parameters unrefined and refrozen before production. Record kept.
2. An operator error started a duplicate of fit worker 0 for 60 s. It wrote four duplicate flights to the ledger (identical results, about 40 s). They are charged. Cell records are unaffected.
3. The turn fit is a seeded local solver, not the published grid-and-bracket procedure; no restart set was run.
4. Second-tranche worker 0 used 551 s against a 500 s cap (the cap is tested before each cell).
5. Along-arc distance uses a curve fitted to the saved positions, not the satellite-model arc stated in the method; cross-arc offset is given as kilometres east of that curve, and the timing offset is reported separately in microseconds.
6. Fit-level numerical repeats at status changes were not run.

## Not done in this stage

No glide catalogue, no wider route search, no comparison with 22:41, no change to any earlier result or to the published site.
