# Family-B Mach schedules from the 19:41 bracket arrivals to 00:11:00 — findings

## Design

- **Schedules:** 60, from the ten 19:41 one-degree bracket arrivals ×
  target Mach {0.67, 0.70, 0.75, 0.80, 0.84, 0.86}.
- **Ramp-then-hold:** the Mach changes linearly from the arrival value to the
  target at 20:41:00, then holds the target.
- **Fixed inputs:** a fixed great-circle command on the arrival bearing (set
  at 18:42), pressure held near 331.66 hPa, each arrival's own fuel, k = 1.0,
  and all seven historical checks at every RK stage.
- **One integration per case,** through 00:11:00 (t = 16197 s) or the first
  stop. 20:41:05, 21:41:27 and 22:41:22 are accepted resource boundaries.
- **Method:** `METHOD.md`, committed before the first evaluation
  (`08f6378`).

The result below applies to **this declared ramp-then-hold family only**.

## Answer in plain language

**The speed change improves the frequency agreement but not the timing, and
fuel limits it.**

1. **Timing at 20:41 is almost insensitive to the speed change.** Across the
   whole target range the 20:41 BTO residual moves from its hold value by
   only −45 to +27 µs: at most −45 µs with a ramp to 0.86, and up to +27 µs
   when the Mach 0.75 arrivals slow to 0.67. Every case stays **+48 to +544 µs** from the observation: the
   modelled aircraft is still closer to the satellite than observed. The
   20:41 mismatch was set by the position and course before 20:41: by the
   course applied at 18:42 and the fixed great circle from 19:41.
2. **Timing at 21:41 and 00:11 improves with speed, but not enough within the
   fuel available.**
   - At 21:41 the best resource-supported value is **+63 µs**. That is the
     off-band start T0720 / 0.75 / 189° ramped to 0.86 (+119 µs at 0.84).
     The next best start reaches +237 µs (T0720 / 0.75 / 190° at 0.86).
   - At 00:11 the residual reaches zero only for the fastest schedules from
     the Mach 0.75 arrivals: interpolated targets 0.837 and 0.855 for T0720,
     and +3 µs at 0.86 for T0600 / 191°.
   - **Those 00:11 points are geometry-only.** These aircraft exhaust their
     fuel at 23:05–23:14, about an hour before 00:11.
3. **Frequency improves with speed.**
   - At **20:41** the centred BFO residual crosses zero near target
     **Mach 0.80** for every start: −0.70 to +1.20 Hz at 0.80, against −5.4
     to −6.4 Hz on hold.
   - At **21:41** it is near zero for targets 0.80–0.84.
   - At **00:11** it is near zero near 0.75, but geometry-only for most of
     those cases.

   A single speed of about Mach 0.80 after 20:41 brings 20:41 and 21:41 into
   frequency agreement. It does not bring them into timing agreement.
4. **Fuel is the binding physical constraint.** No historical acceptance
   check is ever triggered: no stage is flagged by the added bank, crab or
   Mach-floor checks, and none is natively invalid. **44 of 60 histories
   exhaust their fuel before 00:11.** Only the slow schedules reach 00:11
   under resource acceptance:

   | start | target | reaches 00:11? | fuel at 00:11 |
   | --- | --- | --- | --- |
   | Mach 0.67 | hold 0.67 | yes, 6 / 6 | 1,622–1,628 kg |
   | Mach 0.67 | 0.70 | yes, 6 / 6 | 673–681 kg |
   | Mach 0.75 | 0.67 | yes, 4 / 4 | 743–747 kg |
   | Mach 0.75 | hold 0.75 | no; exhausted at 23:50 | — |
   | any start | ≥ 0.75 | no | — |

5. **All three early-turn families behave alike.** The family and course move
   the residuals by a nearly constant offset. Speed moves every family the
   same way. No family reaches the timing observations at 20:41, 21:41 and
   00:11 together under this command family.

**For scale only** (arithmetic, not a computed flight): the fuel remaining at
00:11, divided by the fuel flow at 00:11, would last about 18 minutes for the
Mach 0.67 holds, 7.3 minutes for the 0.67 → 0.70 ramps and 8.4 minutes for
the 0.75 → 0.67 ramps.

**Sensitivity carried forward.** Every history passes the 18:28:14.9
frequency check by only 0.117 Hz. The 18:39:58 margin is 0.14–0.49 Hz. Two
starting arrivals were already beyond 43 µs at 19:41: **T0480 / 0.67 / 195°
(+47.92 µs)** and **T0720 / 0.75 / 189° (−50.16 µs)**.

## 1  Coverage and outcomes (`RESULTS_60.csv`, `SUMMARY_BY_TARGET.csv`)

| start Mach | target | cases | to 00:11 | fuel exhausted (time after 19:41:03) | fuel at 20:41 | fuel at 21:41 |
| --- | --- | ---: | ---: | --- | --- | --- |
| 0.67 | **0.67 (hold)** | 6 | 6 | — | 21,187–21,191 kg | ≥ 15,421 kg |
| 0.67 | 0.70 | 6 | 6 | — | ≥ 21,049 kg | ≥ 15,049 kg |
| 0.67 | 0.75 | 6 | 0 | 15,505–15,510 s (00:00) | ≥ 20,794 kg | ≥ 14,337 kg |
| 0.67 | 0.80 | 6 | 0 | 14,302–14,306 s (23:39) | ≥ 20,500 kg | ≥ 13,443 kg |
| 0.67 | 0.84 | 6 | 0 | 13,274–13,279 s (23:22) | ≥ 20,224 kg | ≥ 12,542 kg |
| 0.67 | 0.86 | 6 | 0 | 12,748–12,752 s (23:14) | ≥ 20,070 kg | ≥ 12,018 kg |
| 0.75 | 0.67 | 4 | 4 | — | ≥ 20,240 kg | ≥ 14,490 kg |
| 0.75 | 0.70 | 4 | 0 | 16,049–16,052 s (00:08) | ≥ 20,088 kg | ≥ 14,102 kg |
| 0.75 | **0.75 (hold)** | 4 | 0 | 14,954–14,957 s (23:50) | 19,809–19,810 kg | ≥ 13,366 kg |
| 0.75 | 0.80 | 4 | 0 | 13,779–13,782 s (23:31) | ≥ 19,480 kg | ≥ 12,434 kg |
| 0.75 | 0.84 | 4 | 0 | 12,777–12,780 s (23:14) | ≥ 19,170 kg | ≥ 11,498 kg |
| 0.75 | 0.86 | 4 | 0 | 12,265–12,268 s (23:05) | ≥ 18,996 kg | ≥ 10,955 kg |

Every history is resource-accepted at 20:41 and at 21:41. The first stopping
event is always engine-fuel exhaustion (`COMBUSTION_THRUST_LOSS`), recorded
with its bracketing cell, and no other limitation occurs. Every geometry
reaches 00:11. Epochs after exhaustion are labelled `GEOMETRY_ONLY` with the
exhaustion time.

**Controlling margins** (minimum over accepted stages):

| margin | value |
| --- | --- |
| Mach floor | 0.020 (the Mach 0.67 arrival state) |
| buffet | 0.088 (at 19:41) |
| Mach support | falls with target: 0.14 at ≤ 0.75, 0.09 at 0.80, 0.05 at 0.84, 0.03 at 0.86 |
| thrust | ≥ 35,430 N |
| bank | ≥ 34.89° |
| crab | ≥ 24.3° |

## 2  Initial command change at 19:41:03

**Starting state.** All 60 cases reproduce the saved downstream starting
state **bit for bit**: position, velocity, pressure, initial Mach, fuel and
mass. The handoff classification `COMPATIBLE_EXCEPT_HEIGHT_REPRESENTATION`
and its signed differences are carried unchanged.

**Hold controls.** All ten also reproduce the saved right-sided state and the
first 15 s geometry segment bit for bit.

**The 50 ramps.** Prescribed initial Mach rates range from −0.00133 to
+0.00317 per minute.

- **Declared rate response.** The rate response ṁ·a / cos(crab), along the
  ground track, is −0.0070 to +0.0167 m/s².
- **Acceleration change.** The right-sided ECEF acceleration changes from the
  saved held-Mach state by 0.0026–0.0167 m/s². Its along-track component
  equals the declared rate response to within 0.04 %. The residual vector
  after removing it is at most 5.3 × 10⁻⁷ m/s². The acceleration change is
  therefore entirely the declared Mach-rate change.
- **Stencil check.** The halved-stencil acceleration difference is at most
  5.1 × 10⁻¹⁰ m/s².
- **Demands at the starting mass.** Required thrust changes by m·Δa: from
  +530 N (0.67 → 0.70) to +3,357 N (0.67 → 0.86), and −1,408 N for
  0.75 → 0.67. Thrust margin stays ≥ 55,702 N and buffet margin ≥ 0.088.
  Every initial state is accepted under all seven checks.

The handoff's held-Mach acceleration criterion (2.9–4.4 × 10⁻⁴ m/s²) is kept
in its original context and is not applied to the ramps.

## 3  Hold controls against the completed constant-Mach first hour

| criterion (declared) | result |
| --- | --- |
| 20:41 BTO within 10⁻⁶ µs | max \|Δ\| 5.8 × 10⁻¹¹ µs (10 / 10) |
| 20:41 BFO within 10⁻⁶ Hz | max \|Δ\| 5.7 × 10⁻¹⁴ Hz (10 / 10) |
| accepted fuel at 20:41 within 0.01 kg | max \|Δ\| 2.7 × 10⁻⁶ kg (10 / 10) |
| support through 20:41 | 10 / 10 |

The full-length controls set the runtime projection: 14.2 s per case, 851 s
projected; 812 s actual.

## 4  Residuals along the same history

**Ranges by start Mach and target** (`EPOCH_RESIDUALS.csv`; plots
`residuals_by_target.png` and `bto_sequence_by_start.png`). BTO residuals
are observed − predicted; BFO residuals are source-centred.

| start → target | BTO 20:41 | BTO 21:41 | BTO 00:11 | BFOc 20:41 | BFOc 21:41 | BFOc 00:11 |
| --- | --- | --- | --- | --- | --- | --- |
| 0.67 → 0.67 hold | +279 to +544 µs | +862 to +1307 | +3053 to +3908 | −5.4 to −6.3 Hz | −3.6 to −4.6 | +2.7 to +3.4 |
| 0.67 → 0.70 | +273 to +542 | +802 to +1258 | +2668 to +3548 | −3.9 to −4.8 | −2.6 to −3.8 | +1.7 to +2.4 |
| 0.67 → 0.75 | +262 to +538 | +697 to +1172 | +1993 to +2914 (geo) | −1.3 to −2.3 | −1.1 to −2.3 | +0.1 to +0.8 (geo) |
| 0.67 → 0.80 | +250 to +532 | +584 to +1079 | +1269 to +2225 (geo) | **+0.2 to +1.2** | **−0.7 to +0.4** | −0.9 to −1.5 (geo) |
| 0.67 → 0.84 | +240 to +527 | +488 to +998 | +670 to +1644 (geo) | +2.2 to +3.2 | +0.6 to +1.4 | −2.4 to −2.9 (geo) |
| 0.67 → 0.86 | +234 to +525 | +439 to +956 | +367 to +1347 (geo) | +3.2 to +4.3 | +1.2 to +2.0 | −3.1 to −3.6 (geo) |
| 0.75 → 0.67 | +115 to +318 | +547 to +865 | +2424 to +3005 | −5.9 to −6.4 | −4.6 to −5.2 | +1.5 to +1.9 |
| 0.75 → 0.70 | +105 to +311 | +478 to +802 | +2019 to +2616 (geo) | −4.4 to −4.9 | −3.7 to −4.4 | +0.5 to +0.9 (geo) |
| 0.75 → 0.75 hold | +88 to +298 | +356 to +693 | +1303 to +1925 (geo) | −1.9 to −2.5 | −2.3 to −2.9 | −0.7 to −1.0 (geo) |
| 0.75 → 0.80 | +70 to +285 | +227 to +576 | +558 to +1192 (geo) | **0.0 to +0.6** | −0.9 to −1.2 | −2.5 to −2.9 (geo) |
| 0.75 → 0.84 | +56 to +273 | +119 to +477 | −51 to +591 (geo) | +2.0 to +2.6 | **+0.1 to +0.4** | −4.0 to −4.3 (geo) |
| 0.75 → 0.86 | +48 to +267 | +63 to +425 | −360 to +284 (geo) | +3.0 to +3.6 | +0.7 to +1.1 | −4.6 to −5.0 (geo) |

"(geo)" marks geometry-only values, after fuel exhaustion. **22:41:22** has
blind predictions only: the BTO observation stays sealed and the BFO
observation was not read. They are in `EPOCH_RESIDUALS.csv` with no residual.

**The ten bracket starts at their best supported timing**
(`TARGET_FOR_ZERO_BTO.csv`). In every family the closest supported 20:41 and
21:41 timing comes at the fastest target, 0.86:

| start | best supported 20:41 BTO | best supported 21:41 BTO | BFOc at those points (20:41 / 21:41) |
| --- | --- | --- | --- |
| T0480 / 0.67 / 194° | +420 µs | +793 µs | +3.3 / +1.3 Hz |
| T0480 / 0.67 / 195° (off-band at 19:41) | +525 | +956 | +3.2 / +1.2 |
| T0600 / 0.67 / 192° | +328 | +617 | +3.8 / +1.7 |
| T0600 / 0.67 / 193° | +433 | +781 | +3.7 / +1.7 |
| T0720 / 0.67 / 190° | +234 | +439 | +4.3 / +2.0 |
| T0720 / 0.67 / 191° | +340 | +604 | +4.1 / +2.0 |
| T0600 / 0.75 / 191° | +154 | +253 | +3.1 / +0.7 |
| T0600 / 0.75 / 192° | +267 | +425 | +3.0 / +0.7 |
| T0720 / 0.75 / 189° (off-band at 19:41) | +48 | +63 | +3.6 / +1.1 |
| T0720 / 0.75 / 190° | +162 | +237 | +3.5 / +1.1 |

**00:11 positions (geometry):** about 30°–39° S, 82°–88° E, further south
for faster targets. The positive 00:11 timing residual of the supported slow
schedules, +2,424 to +3,908 µs, says those aircraft are much closer to the
satellite at 00:11 than the observation.

## 5  What this establishes, and the next bounded experiment

**Within the ramp-then-hold family B,** on fixed great circles from the ten
bracket arrivals:

- a speed increase after 19:41 brings the 20:41 and 21:41 frequencies into
  agreement near Mach 0.80;
- it cannot repair the timing, which is mainly a matter of position along the
  arcs set by the course before and at 19:41;
- the arrival fuel does not support speeds of 0.75 or more to 00:11.

These are model outcomes under the declared commands, not a determination.

**What the measurements point to.** The timing residuals are positive and
grow along the whole sequence: +88 to +544 µs at 20:41, larger at 21:41 and
00:11. The modelled aircraft is consistently too close to the satellite.
From the course refinement and the 20:41 continuation, the 20:41 timing
prefers courses after 18:42 about 1.7°–4.5° lower than the 19:41 timing does.

**Proposed next experiment.** Combine the two levers:

- **Upstream:** a bounded course grid at 18:42, from the 19:41-matched course
  down to about 4.5° below it, at the course resolution used before.
- **Downstream:** the same ramp-then-hold family B with targets around
  0.75–0.80, where the 20:41 and 21:41 frequencies agree.

Each history would be connected through the validated handoff and run to
00:11 with the same acceptance and observation boundaries, carrying fuel
throughout.

The question is whether any connected history meets the 19:41, 20:41 and
21:41 timing and frequency together while its fuel lasts to 00:11. That fuel
condition already excludes holds at Mach 0.75 and above in this experiment.
A course change after 19:41 is still outside the existing downstream command
families.

## 6  Computation inventory and coverage

| item | count |
| --- | ---: |
| pre-launch check | no prior directory or branch; nothing to reconcile |
| schedules | 60 / 60 completed (10 hold controls first); outstanding: none |
| geometry starts | 60 (each to 16197 s; none reused) |
| resource integrations | 60 |
| augmented performance calls inside the integrations | 702,288 |
| initial pointwise performance calls | 60 |
| kinematics: initial (main and halved) / epoch / inserted boundary states | 120 / 240 / 720 |
| material evaluations | 300 |
| measurement evaluations | 480 (20:41, 21:41, 22:41 blind, 00:11; BTO and BFO) |
| observation splits at 20:41, 21:41 and 22:41 | 180 (3 per case) |
| stages flagged by the added checks / natively invalid | 0 / 0 |
| integrity failures / interrupted attempts | 0 / 0 |
| observation access | BTO and BFO indices 1, 2 and 4 only; index 3 (22:41) never read; never unsealed |
| wall time | 811.6 s of 3,600 s |

Coverage: all **60 / 60** declared schedules, from **10 / 10** bracket
arrivals × **6 / 6** targets.

## 7  Files

**Method and setup:** `METHOD.md`, `CASE_MANIFEST.csv`,
`CASE_MANIFEST_SUMMARY.json`.

**Code:** `schedule_runner.py`, `test_schedule.py` (18 checks),
`analyze_schedule.py`.

**Run records:** `RUN_LOG.json`, `RUN_STDOUT.log`,
`raw/schedule_inputs.jsonl`, `raw/geometry.jsonl`, `raw/cases.jsonl`,
`raw/stages_*.json.gz`.

**Results:** `RESULTS_60.csv`, `EPOCH_RESIDUALS.csv`,
`SUMMARY_BY_TARGET.csv`, `TARGET_FOR_ZERO_BTO.csv`, `SUMMARY.json`,
`residuals_by_target.png`, `bto_sequence_by_start.png`.

## Correction (appended before the post-19:41 turn experiment)

Section "Answer in plain language", item on the 20:41 frequency, gave the
Mach-0.80 range as "−0.70 to +1.20 Hz at 0.80". Rechecked from
`RESULTS_60.csv` (columns `bfoc_2041`, `bfoc_2141`, target Mach 0.80, n = 10):

- At target Mach 0.80, the 20:41 centred BFO range across all ten starts is
  **+0.0183457 to +1.1994040 Hz**.
- At the same target, the 21:41 range is **−1.2478089 to +0.3549554 Hz**.
- The earlier −0.70 Hz endpoint belongs to 21:41.

The table in section 4 already gave these ranges correctly (+0.2 to +1.2 Hz
for the 0.67 starts and 0.0 to +0.6 Hz for the 0.75 starts at 20:41; −0.7 to
+0.4 Hz and −0.9 to −1.2 Hz at 21:41). No other number changes.
