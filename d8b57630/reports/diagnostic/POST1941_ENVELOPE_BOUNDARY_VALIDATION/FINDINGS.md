# Correction and boundary validation of the post-19:41 speed and climb-time sample — findings

Source `POST1941_SPEED_CLIMB_ENVELOPE` at `033ada8`. Method frozen at `149ba34`, refrozen at `ba20c7b` (an offline geometry test had failed on round-off; fixed before any propagation). The 44 cells, 16 admissible cells and 244 compatible responses are retained unchanged. 22:41 remains sealed. Every position here is a conditional airborne model state at a final transmission, not an impact position.

## Executed

| Part | Powered evaluations | Terminal runs | Propagation |
|---|---|---|---|
| C. Mach 0.65 diagnosis | 6 | 0 | 23 s |
| D. Published arrival, Mach 0.72 | 13 | 0 (no onset map earned) | 193 s |
| E. Powered states behind the extremes | 5 | 3 checks | 82 s + 6 s |
| **Total** | **24 of 50** | **0 of 138 onset; 3 of 4 checks** | **305 s of 1,800 s** |

Recording left the dynamics unchanged: all three nominal 0.65 replays reproduce the source calls; the 0.72 nominal replay reproduces the stored fuel-event time exactly; the nominal replay of the 0.655 flight reproduces its stored residuals and fuel exactly.

## 1. Corrections to the earlier findings

Applied in place in `../POST1941_SPEED_CLIMB_ENVELOPE/FINDINGS.md` with a dated note, and in `BOUNDARIES.csv` (the withdrawn table is kept).

| Earlier statement | Status | Replacement |
|---|---|---|
| 465 km along-arc span; offsets −7 to +6 km | Withdrawn | 307 km along a fixed satellite-model arc for the new sample at 00:19:37; 385 km between the saved extremes of the new sample and the earlier climbed flights |
| Mach 0.65 stops at a limit of the performance tables | Withdrawn | Supplemental acceptance condition (realised Mach ≥ 0.65) coinciding with the target; native checks passed (section 3) |
| High-speed end closed at 0.01 resolution | Withdrawn | Unresolved: one seed trajectory per faster cell exhausted fuel before 00:11 and the fit stopped there (section 4) |
| Final timing residual "within −4 to +23 µs of 18,400" | Sign stated | Observed minus predicted (18,400 µs minus the prediction) |
| Outcome class used as the only boundary information | Extended | `CELLS_ACTIVE_BOUNDARIES.csv`: boundary fields for every cell regardless of class |

Active boundaries on admissible cells: three of the 16 (`LVL_M0.655_CS15763`, `LVL_M0.66_CS15763`, `LVL_M0.67_CS15763`) sit at the latest permitted climb start, including the northernmost cell of the sample. No fitted turn parameter is near a domain edge (smallest margins: first-turn offset 7.7°, second-turn start 549 s, second-turn offset 2.4°).

## 2. Geography against a fixed reference (`geo_analysis.py`; no propagation)

Reference: the locus where the terminal timing prediction equals 18,400 µs at 00:19:29 UTC and 6,000 m geometric height, tabulated from 30.5°S to 35.0°S (`ARC_0019_29_REFERENCE.json`; it crosses 33°S at 95.247°E). Great-circle lengths, sphere of radius 6,371 km. Along-arc coordinate measured from the arc point at 33.000°S, positive south-west. The same arc is used for every population.

The defect: the withdrawn formula gave 241 km for the piece of the old fitted curve between 33°S and 34°S, 158 km with longitudes shifted by −95°, and 339 km shifted by +100°; the great-circle length of that piece is 158 km. The corrected functions change by less than 10⁻⁸ km under longitude shifts of 37°, 137.5° and −95°.

| Population, 00:19:37 | Responses | Latitude | Along-arc coordinate | Extent along arc | Horizontal offset from arc |
|---|---|---|---|---|---|
| New sample | 244 | 32.04–34.03°S | −144.6 to +162.7 km | 307.4 km | −4.9 to +3.8 km |
| Earlier climbed flights | 185 | 31.51–33.71°S | −222.7 to +108.0 km | 330.6 km | +0.4 to +2.4 km |
| Both | 429 | 31.51–34.03°S | −222.7 to +162.7 km | 385.4 km | −4.9 to +3.8 km |

Named separations at 00:19:37 (`EXTREME_SEPARATIONS.csv`):

| From → to | Great circle | Along-arc difference |
|---|---|---|
| Previous southernmost (level arrival T0480 C195, 0.67→0.70, right bank, onset −7 s) → new southernmost (`LVL_M0.71_CS00000`, right bank, onset −7 s) | 54.96 km | 54.77 km |
| Previous northernmost (descending arrival T0840 C165, hold 0.67, left bank, onset −14 s) → new southernmost | 385.07 km | 385.12 km |
| Previous northernmost → new northernmost (`LVL_M0.655_CS15763`, left bank, onset −12 s) | 78.07 km | 78.04 km |
| New northernmost → new southernmost | 307.08 km | 307.09 km |

So the "about 55 km" southern extension stands as a separation between the two named end states. These are endpoint separations; they do not show that every point between has a supported history. The offset column is a horizontal distance from the 6,000 m arc and includes the effect of each state's own height (3.8–8.4 km); it is not the timing residual. The timing residual at 00:19:29, observed minus predicted, is −4 to +23 µs for the new sample and is diagnostic. The earlier catalogue's 24-candidate families (32.81–33.65°S) lie inside these limits and were not reprocessed.

## 3. The three Mach 0.65 stops (`MACH065_DIAGNOSIS.csv`, `raw/mach065.jsonl.gz`)

| Case | Failed call | First rejected stage | Commanded Mach | Realised Mach | Below floor by | Native checks | Supplemental checks failed |
|---|---|---|---|---|---|---|---|
| Level arrival | first-turn flight | 20:40:59.94 | 0.6500003 | 0.6499999148 | 8.5×10⁻⁸ | all passed | realised-Mach floor |
| Published arrival | first-turn flight | 20:40:59.94 | 0.6500003 | 0.6499998337 | 1.7×10⁻⁷ | all passed | realised-Mach floor |
| Descending arrival | second-turn flight | 20:41:09.04 | 0.6500000 | 0.6499999999958 | 4.2×10⁻¹² | all passed | realised-Mach floor |

Each stop comes from the **supplemental policy condition** "realised Mach ≥ 0.65" in the inherited acceptance wrapper, not from native support and not from a measurement. At the rejected stage the native margins were wide: buffet margin 0.07–0.19, thrust margin 72–83 kN, native Mach-support margin 0.21–0.24, bank 0.02° against 35°. The half-step repeats fail on the same condition at the same time with the same realised Mach to 14 digits, so this is a stable rejection, not an integration artefact. It occurs because the tested target equals the floor: air-relative Mach differs from the command by wind-gradient terms of order 10⁻⁷, and any negative difference fails. The floor was not altered.

Consequence: this stage says nothing about flight at or below Mach 0.65. The provenance recorded for the floor is the downstream continuation stage (`POST_1941_CONTINUATION_2041/continuation_runner.py`, "realised Mach >= 0.65"); whether it stands for a property of the performance data or was a search-domain convention is not recorded there and needs review before it is changed.

## 4. Published arrival at Mach 0.72 (`PUB072_SEARCH.json`)

Fixed source parameters: fuel event at 16,189.2651 s after 19:41:03 (00:10:52.265) at steps of 15, 7.5 and 3.75 s; differences 2.8×10⁻⁵ s and 9.9×10⁻⁶ s against criteria of 0.5 s and 0.25 s (met). The shortfall is 7.735 s, equivalent to 12.2 kg of fuel at the final flow rate. It is not a numerical artefact.

Alternative turn solutions inside the unchanged domains, first turn held at its fitted value:

| Trial | Second-turn start (s) | Offset (°) | Fuel event before 00:11 |
|---|---|---|---|
| Source | 5,503 | −9.85 | 7.73 s |
| Seed from accepted 0.71 solution | 5,500 | −7.88 | 8.22 s |
| No second turn (control) | — | 0 | 12.55 s |
| Grid | 4,500 | −4 / −8 / −12 / −16 | 10.09 / 7.27 / 8.29 / 16.32 s |
| Grid | 6,300 | −4 / −8 / −12 / −16 | 11.04 / 9.07 / 9.14 / 14.43 s |

All eleven configurations exhaust fuel before 00:11, so no trial has a powered 00:11 residual, no bracket exists for the published refinement (`NO_ADMISSIBLE_PROPOSAL`), and the Newton and joint-refinement steps were not run. Across the whole turn grid the event time moves by 9 s; the closest approach to 00:11 is 7.27 s.

No fitted, supported Mach 0.72 history was found for this arrival, so no fuel event or onset map was computed. This is a bounded search result, not a proof: the grid is coarse (four offsets at two start times), the first turn was held fixed, and speeds between 0.71 and 0.72 were not flown. Since 0.71 arrives at 00:11 with 343 kg and 0.72 falls 12 kg short, a powered-through-00:11 limit for this arrival near 0.72 is likely, but its value is unresolved. A flight whose fuel ends seconds before 00:11 and which meets the 00:11 timing value unpowered is a distinct question and was not examined.

## 5. Powered states behind the geographic extremes (`POWERED_EXTREME_CHECKS.json`)

| | `LVL_M0.655_CS15763` (north) | `LVL_M0.71_CS00000` (south) | Criterion |
|---|---|---|---|
| Fitted-epoch timing predictions, max difference | 1.8×10⁻⁴ µs | 3.0×10⁻⁵ µs | 0.1 µs |
| Fuel at 00:11 | 0.056 kg | 0.002 kg | 0.5 kg |
| Fuel-event time | 0.039 s | 0.0014 s | 0.5 s |
| Fuel-event position / velocity | 7.8 m / 2.6×10⁻⁴ m/s | 0.3 m / 1.3×10⁻⁵ m/s | 150 m / 0.1 m/s |
| Extreme responses rerun from the half-step event: 00:19:37 position change | 0.28 m | 0.07 m (both) | — |
| Frequencies at the two final transmissions, change | 0.064, 0.067 Hz | 0.0005 Hz | — |
| Compatibility and stop status | unchanged | unchanged | — |

All criteria met. The geographic extremes are not sensitive to the integration step of the powered flight.

## 6. Next northern test (`NEXT_NORTHERN_TEST_MANIFEST.json`; prepared, not run)

The earlier northernmost state (31.5097°S, 96.8289°E at 00:19:37) belongs to the flight `DESC_CL2041_HOLD067` on arrival `D150_M0.67_C312_T0840_C165__M0.67_C189.81`: descending first leg at 150 ft/min, turn starting 18:36:12, arriving at the 19:41 arc at 0.408°N, 93.692°E, 400 hPa (7,546 m), Mach 0.67, with 26,532 kg of fuel; then Mach 0.67 held, climb at 20:41, fuel event 241 s before log-on. That arrival is the fourth most northerly of the 22 at 19:41, not the most northerly. Being at 400 hPa it has the climb-time control. Manifest: targets 0.66 (climb 20:41, 21:11, 21:41) and 0.655 (climb 21:11, 21:41, 22:11), six cells.

## Unresolved

* Speeds at or below Mach 0.65: blocked by a policy floor whose intended meaning is unrecorded.
* Upper speed limit of the powered-through-00:11 family for each arrival; 0.705–0.715 unsampled; level and descending arrivals at their first failing speed were not searched beyond the seed trajectory.
* Unpowered passage through 00:11.
* The 19 unsampled arrivals, including the one in section 6.
* Alternative terminal behaviour for the 13 combinations with fuel remaining.
* 22:41, sealed.

## Deviations

1. The first freeze (`149ba34`) contained a failing offline test (round-off in a projection distance). Fixed and refrozen at `ba20c7b` before any propagation.
2. The joint-refinement allowance was set to four evaluations (published: two); it was never reached.
3. The 0.72 search held the first turn at its fitted value; the first-turn domain was not searched.
4. The earlier 24-candidate families were not re-expressed in arc coordinates.
5. The public site was not changed by this follow-up. (A separate publication correction was made to the preview branch on the same day.)
