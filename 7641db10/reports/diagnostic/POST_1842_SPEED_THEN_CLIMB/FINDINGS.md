# Speed first, then climb, from 18:42:12: findings

12 November 2026. Method fixed at commit `ef24fc9` before the run. All 432 histories were computed; none failed to execute. No satellite fit is made at this stage and nothing is computed after 19:41:03.

## Answer

**The low cruise level of the project's later results is not forced by the flight model.** When the speed change is made first at the held level and the climb follows, the model supports cruise levels up to about 37,000 ft, including Mach 0.84 at 35,000 and 37,000 ft. The 6 November result that no climbing history was supported to 19:41 was a property of changing speed and height together at Mach 0.67, 0.75 and 0.84.

Each speed has a highest supported level, and above it the history stops on the model's lift-acceptance rule in every case (261 of 273 stops; the other 12 are the thrust stops of the speed-and-climb-together control at Mach 0.80 to 0.86).

| Mach after 18:42:12 | Highest level supported | Histories there: to 19:41 / to the edge of the geometry model / stopped |
|---|---|---|
| 0.60, 0.62 | none: lift rule at the held level (about 27,800 ft) | 0 / 0 / 3 |
| 0.64, 0.66, 0.67 | held level, about 27,800 ft | 3 / 0 / 0 |
| 0.68, 0.70 | about 30,100 ft (300 hPa) | 3 / 0 / 0 |
| 0.72 | about 32,000 ft (275 hPa) | 3 / 0 / 0 |
| 0.74, 0.75 | about 34,000 ft (250 hPa) | 3 / 0 / 0 and 2 / 1 / 0 |
| 0.76, 0.78, 0.80 | about 35,000 ft (238 hPa) | 2 / 1 / 0, 2 / 1 / 0, 1 / 2 / 0 |
| 0.82 | about 37,000 ft (217 hPa) | 1 / 2 / 0 |
| 0.84, 0.86 | about 37,000 ft (217 hPa) | 0 / 3 / 0 |

Totals: 74 histories supported to 19:41:03; 85 supported until the path left the area covered by the engine's geometry (between about 19:30 and 19:41); 273 stopped at a physical-support limit. Full table: `SUMMARY_BY_MACH_AND_PROFILE.csv`; every history: `RESULTS_432.csv`; figure: `SUPPORT_BY_MACH_AND_LEVEL.png`.

## Detail

- **No level at 39,000 or 41,000 ft is supported at any speed.** The Mach 0.84 histories stop on the lift rule at about 216 hPa while climbing toward 197 hPa, at a mass near 203 t.
- **Speed and height together (control).** Supported at Mach 0.76 and 0.78 (2 to 19:41, 1 to the edge, each), which the 6 November test did not sample. Stopped on the lift rule from Mach 0.60 to 0.75 and on thrust from Mach 0.80 to 0.86, as before.
- **Slow speeds.** At Mach 0.60 and 0.62 the lift rule is reached at the held level about 70 s after the speed change begins. Mach 0.64 to 0.67 are supported only at the held level. Lower speed therefore does not open higher levels at this mass; it closes them.
- **Fuel at 19:41** for the histories that reach it: 27,235 kg at Mach 0.64 held, falling to 25,719 kg at Mach 0.80 held. At a given speed a higher level leaves more fuel: at Mach 0.80, 25,719 kg held against 26,252 kg at 35,000 ft.
- **Histories that end at the edge of the geometry model** are supported at every step computed, and have no 19:41 prediction. They are the faster ones, which travel further south in the time. All 18 histories at Mach 0.84 and 0.86 at or below 37,000 ft are in this group. Completing them needs either a wider geometry model or a handoff to the later-stage engine before 19:41; neither was done here.
- **19:41 timing, diagnostic only.** With the course fixed at 180 degrees the predicted timing at 19:41:03 differs from the observation by 524 to 716 microseconds for the 74 histories that reach it (observed minus predicted, negative). On 6 November the course that removed this difference was near 191 to 194 degrees for the held-level parents. No course was fitted here, so these values decide nothing.

## Controls

- The three baseline controls reproduce the saved records exactly.
- All 18 histories shared with the 6 November experiment (including the baselines) give the same status, last supported time, fuel and first limit (`CONTROLS_VS_6_NOVEMBER.csv`).

## Limits of this result

- It is a test of lift, thrust and fuel support under one family of command sequences from the inherited 18:22:12 state and three early histories. It is not a fit to the satellite measurements at 19:41 or later, and a supported history is a candidate, not a compatible flight.
- The lift-acceptance rule that sets every ceiling here is the model's inherited rule (operating limit 0.77 minus the ratio of lift coefficient to its maximum). Its source and status are recorded in `../LIFT_LIMIT_SOURCE_AUDIT` and `../LIFT_ACCEPTANCE_SPECIFICATION`. The ceilings are ceilings of this rule.
- Speed rule: realised Mach at or above 0.55 for every history except the baselines (METHOD.md section 4). No history stopped on it.
- One climb rate (mean 300 ft/min), one settling time (60 s), one course. The alternative starting states of `HANDOFF_VARIATION_1828` were not used.

## Deviations

- `analyze.py` was corrected after the run: one history (`S_T0600_M0.78_PCL275_C180`) carries the engine label `DOMAIN_OR_OPERATOR_FAIL` for a geometry-edge stop at 4,720 s and was first counted as a physical stop. It is counted as supported to the edge of the geometry model. The figure title was also shortened.
- The run shared the machine with the northern closing run and was executed at low priority; this affects elapsed time only (4,059 s).
- The per-step stage logs (252 MB) are not committed; `raw/histories.jsonl.gz` holds every history record.

## Not run

No course fit, no computation after 19:41:03, no alternative starting state, no further speeds or levels.
