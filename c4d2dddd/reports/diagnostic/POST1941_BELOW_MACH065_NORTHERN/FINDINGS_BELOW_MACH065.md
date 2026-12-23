# Target speeds Mach 0.650 to 0.630 on the two northern arrivals: findings

12 November 2026. Method, scope and ceilings were frozen in `METHOD.md` (commit `9883d19`) before any flight was computed; the control gate passed at `e9f6d61`. This file reports what was executed and what it returned. The observation at 22:41 was not read, compared or published at any point.

## 1. What was computed

28 configurations, all of them the frozen selection in `SELECTION.csv`:

- **Descending arrival (index 9), 21 configurations.** Target Mach 0.650, 0.645, 0.640, 0.635 and 0.630 after 20:41, with four climb-start times at each speed (five at Mach 0.630), 900 s apart.
- **Level arrival (index 3), 7 configurations.** The latest climb start (15,763 s after 19:41:03) at each of the five speeds, plus a climb at 15,297 s and no climb at Mach 0.650.

Each configuration was searched for turn pairs whose timing predictions agree with the measurements at 20:41, 21:41 and 00:11 within the acceptance of 43 microseconds. Each returned flight was continued to fuel exhaustion. Where fuel exhaustion fell in the range the terminal-response family covers, the unpowered descent was computed for banks of +60 and -60 degrees and a range of bank-onset times, and each response was tested against the timing and frequency measurements at 00:19:29 and 00:19:37 under four terminal treatments.

Speed rule of this run only: a flight is retained if its realised Mach stays at or above 0.55 (rule v2). The evidence for using the fuel-flow model at these speeds is `APPLICABILITY_SUMMARY.json`. No configuration recorded a speed-rule stop.

Totals: 216 returned flights, 16 terminal maps (one per configuration whose fuel exhaustion fell inside the family), 1,952 terminal responses, **239 compatible responses in 15 configurations**. Nothing outside the 28 was computed; the other 1,222 rows of this run's declared grid are uncomputed.

## 2. Which configurations produced compatible responses

All 15 are on the **descending arrival**. None is on the level arrival. Full table: `CONFIGURATION_RESULTS.csv`.

| Target Mach | Climb starts with compatible responses (s after 19:41:03) | Compatible responses | Latitude of the compatible states at 00:19:37 | Longitude |
|---|---|---:|---|---|
| 0.650 | 6,297; 7,197; 8,097 | 48 | 30.740 to 30.808 S | 97.478 to 97.586 E |
| 0.645 | 7,197; 8,097; 8,997 | 46 | 30.549 to 30.587 S | 97.688 to 97.762 E |
| 0.640 | 8,097; 8,997; 9,897 | 46 | 30.347 to 30.361 S | 97.905 to 97.939 E |
| 0.635 | 8,997; 9,897; 10,797 | 50 | 30.118 to 30.125 S | 98.110 to 98.142 E |
| 0.630 | 10,797; 11,697; 12,597 | 49 | 29.883 to 29.940 S | 98.254 to 98.349 E |

Two things follow from the table and should be stated plainly.

1. **Lower speed did not remove compatibility on this arrival.** At every one of the five speeds, three climb-start times returned responses that fit the specified timing and frequency measurements at the final transmissions.
2. **The compatible states move north and east as the speed falls, by about 0.2 degrees of latitude per 0.005 of Mach, and that progression had not stopped at Mach 0.630.** The run ends at Mach 0.630 because that is the frozen scope, not because the model returned a limit there. Nothing in this run locates a northern limit.

These are conditional airborne model states at the final transmissions on the configurations computed. They are not impact positions, and the density of rows is not a probability.

## 3. Checked final-transmission positions

Extremes of the 239 compatible responses at 00:19:37 (`EXTREMES_VS_PREVIOUS.csv`, `NUMERICAL_CHECKS.json`):

| Extreme | Response | Position at 00:19:37 | Height | Numerical check | Against the earlier computed states |
|---|---|---|---:|---|---|
| Northernmost and easternmost | `A09_M0.6300_CS10797.000#R0\|-60\|O-14` | **29.8833 S, 98.3491 E** | 7,236 m | repeated at half step: agrees | 143.8 km beyond the previous northernmost and easternmost state (30.9034 S, 97.4283 E) |
| Southernmost and westernmost | `A09_M0.6500_CS08097.000#R0\|+60\|O-13` | 30.8076 S, 97.4779 E | 5,899 m | half step differs by 1.11 m against a 1 m criterion; quarter step agrees (0.48 m) | does not extend the previous southern or western extreme |

The northern witness is the flight at target Mach 0.630 with climb start 10,797 s, bank command -60 degrees starting 14 s before 00:19:29. Its position at 00:19:29 is 29.8714 S, 98.3391 E at 7,962 m.

Detail of the checks (integration step 15 s nominal; repeats at 7.5 s and, where needed, 3.75 s; criteria unchanged from the earlier campaign):

- Northern witness, half step: timing predictions at 20:41, 21:41 and 00:11 differ by 0.0002 microseconds, fuel at 00:11 by 0.017 kg, fuel-exhaustion time by 0.012 s and position at fuel exhaustion by 2.5 m. The selected response and both neighbouring onsets differ by 0.22 m in position at 00:19:37 and by under 0.005 Hz in predicted frequency. Compatibility and treatment flags are unchanged.
- Southern witness, half step: powered flight agrees (position at fuel exhaustion 8.0 m against a 150 m criterion), but the three terminal responses differ by 1.10 to 1.11 m against the 1 m criterion, so the half-step comparison is recorded as a disagreement. At quarter step they differ by 0.48 to 0.49 m and pass. Compatibility and treatment flags are identical at every step.
- **Limitation of the southern check.** The quarter-step difference from the nominal result is smaller than the half-step difference. For a simple truncation error it would be larger. The differences are therefore not behaving as a clean convergence sequence at the metre level, and the check supports the position to a few metres, not to the 1 m of the criterion. This does not affect the reported coordinates at the precision given here.

Only the overall extremes and their neighbouring onsets were repeated. The other 233 compatible responses were not individually repeated.

## 4. Terminal-treatment assumptions

The four treatments are assumptions about the transmitter at the final log-on, not votes. Counts over the 239 compatible responses (`EXTREMES_BY_TERMINAL_TREATMENT.csv`):

| Treatment | Compatible responses | Configurations |
|---|---:|---:|
| Frozen equations, with oscillator warm-up | 209 | 15 |
| Historical frequency offset, with warm-up | 211 | 15 |
| Frozen equations, no warm-up | 60 | 15 |
| Historical frequency offset, no warm-up | 60 | 15 |

- 177 responses pass only the two warm-up treatments, 28 only the two no-warm-up treatments, 32 all four, and 2 only the historical-offset warm-up treatment.
- **Every one of the 15 configurations has four responses that pass without the warm-up assumption**, under both frequency conventions.
- The exact northernmost response (`O-14`) passes the two warm-up treatments only. On the same flight, the response with onset 8 s before 00:19:29 (`O-8`) passes all four treatments at 29.8843 S, 98.3444 E, about 470 m from it. That response was not among the half-step repeats.
- Likewise the exact southernmost response (`O-13`) passes the warm-up treatments only; `O-7` on the same flight passes all four at 30.8074 S, 97.4823 E, also not repeated.

So the exact extreme points depend on the warm-up assumption, and the presence of compatible states near 29.88 S does not.

## 5. What stopped the other 13 configurations

No configuration failed the timing fit. Every one of the 28 returned between 6 and 8 flights that fit 20:41, 21:41 and 00:11. What separates the outcomes is **when the fuel runs out**.

| Outcome | Configurations | What it means |
|---|---:|---|
| Fuel exhaustion after the final transmissions | 12 | Fuel remains at 00:19:29, so the flight is outside the fuel-exhaustion response family. It is not shown to be impossible; this model has no terminal response for it. |
| Terminal map computed, no compatible response | 1 | `A09_M0.6300_CS09897`: fuel exhaustion 3.7 s after 00:19:29. Ten responses reached 00:19:37 and none fit under any treatment. |
| Compatible responses | 15 | Fuel exhaustion between 19 s and 266 s before 00:19:29. |

- **Level arrival (7 of 7 outside the family).** Fuel exhaustion falls after 00:19:29 by 36 to 59 s at Mach 0.650 and by 151, 266, 379 and 492 s at Mach 0.645, 0.640, 0.635 and 0.630, even with the latest climb start in the grid. On this arrival, lowering the speed moves the flight further from the response family, not closer. Whether such a flight could produce the final transmissions with fuel remaining is outside what this model tests.
- **Descending arrival (5 of 21 outside the family, 1 mapped without a fit).** At each speed the earliest selected climb start leaves fuel at the final transmissions (by 11, 32, 51, 72 and 93 s from Mach 0.650 to 0.630). Starting the climb 900 s later brings fuel exhaustion before 00:19:29 and compatible responses appear. The climb-start window with compatible responses moves later as the speed falls.
- Among incompatible responses inside the computed maps, the recorded reasons are a stop at the descent model's Mach or airspeed support limit, or reaching 00:19:37 without fitting under any treatment. Those are separate outcomes and are kept separate in `SELECTION_OUTCOMES.csv`.

Scope of these statements: they describe the turn pairs and bank-onset times actually evaluated. A bounded search that returns nothing is not a proof that nothing exists.

## 6. What limits each speed

Within the 28 configurations the limiting factor at every speed is fuel-exhaustion timing relative to 00:19:29, set jointly by speed and climb start. The timing measurements at 20:41, 21:41 and 00:11 did not exclude any configuration, and the speed rule did not stop any flight. The run does not contain a speed at which the descending arrival stops producing compatible responses.

## 7. Cost, gates and deviations

- Numerical time charged: 30,923 s of the 120,000 s ceiling, including the gate (679 s) and the checks (140 s). 2,231 powered-flight and 1,961 terminal evaluations.
- Gate before production: four controls exact, three terminal controls identical, sealed observation unread (`GATE_RESULT.json`).
- Deviations from the frozen method:
  1. The run needed five invocations instead of the forecast three to four. Elapsed time was about 8 hours against a forecast of 6 to 7.
  2. The cloud machine restarted during the fourth invocation. One powered-flight evaluation was interrupted and 120 s of reserved time was written off (`budget.json`: `interrupted_powered` 1, `lost_reservations_s` 120). All record files read back intact; the configuration in progress (`A09_M0.6300_CS12597`) was completed by the runner's normal restart path. No completed record was altered.
  3. `finish_analysis.py geography` was run once before the checks finished, to inspect outcomes. Its outputs were regenerated after the checks and the committed files are from the second run.
  4. `treatment_tables.py` was added after the freeze. It reads only the published tables of this directory and computes no flight.
- Not run: no further speeds, arrivals, climb times, refinement or glide calculations, as the method specifies.

## 8. Files

`SELECTION_OUTCOMES.csv` (every selected configuration), `CONFIGURATION_RESULTS.csv` (results by configuration and treatment), `NEW_COMPATIBLE_POSITIONS.csv` (478 rows: 239 responses at two epochs), `EXTREMES_VS_PREVIOUS.csv`, `EXTREMES_BY_TERMINAL_TREATMENT.csv`, `NUMERICAL_CHECKS.json`, `FINISH_CHECKS.log`, `GEOGRAPHY_SUMMARY.json`, `ARC_0019_29_REFERENCE_EXTENDED.json`, `MAP_BELOW_MACH065.png`, `CAMPAIGN_STATUS.json`, `checkpoint/` (record store).

## 9. Addendum: check of the responses that pass without warm-up (requested by Ryan, 12 November)

Fixed in `METHOD.md` and `extra_checks.py` at commit `d7459a0` before it was run. Same procedure, steps and criteria as section 3. Results: `NUMERICAL_CHECKS_NO_WARMUP.json`, `EXTRA_CHECKS.log`. `NUMERICAL_CHECKS.json` is unchanged (same SHA-256 before and after).

| Response | Position at 00:19:37 | Treatments passed | Result |
|---|---|---|---|
| `A09_M0.6300_CS10797.000#R0\|-60\|O-8` (north) | 29.8843 S, 98.3444 E, 7,805 m | all four | Half step agrees: position 0.22 m, predicted frequency 0.009 Hz, predicted timing 0.0006 microseconds. Compatible at both steps with identical treatment flags. |
| `A09_M0.6500_CS08097.000#R0\|+60\|O-7` (south) | 30.8074 S, 97.4823 E, 6,420 m | all four | Half step differs by 1.07 m against the 1 m criterion; quarter step agrees (0.47 m). Compatible at every step with identical treatment flags. The limitation stated in section 3 applies here too. |

Neighbouring onsets were repeated with each. On the northern flight the onset 7 s before 00:19:29 passes the two no-warm-up treatments only and the onset 9 s before passes the two warm-up treatments only; both repeat within 0.22 m with unchanged flags. So a compatible state near 29.88 S that does not rely on the warm-up assumption is now numerically checked, not only recorded.

The powered-flight repeats of these two flights were reused from section 3 (same flights, same steps); nine terminal responses were recomputed. Cost 16 s; total 30,939 s of the 120,000 s ceiling. This addendum was run after the catalogue import, so the catalogue (pinned to `4505f82`) does not yet carry these two check records.
