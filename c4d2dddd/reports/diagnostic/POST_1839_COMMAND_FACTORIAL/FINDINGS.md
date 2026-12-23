# Post-18:39 command factorial — findings

90 histories: the three six-component accepted parents
`B_M0.67_C311_T0480/0600/0720_C180` × Mach after 1200 s {0.67, 0.75, 0.84} ×
pressure {original climb toward 238 hPa, 120 s rate taper then hold} × course
after 1200 s {170°, 180°, 190°, 200°, 210°}. Every intervention starts at
u = 1200 s (18:42:12 UTC); all flight computation ends at u = 4731 s
(19:41:03). Atmosphere, geometry operator, force and fuel calculations,
historical acceptance rules, numerical settings and measurement calibration
are those of the preceding runs. Method: `METHOD.md` (committed before
execution, `ad0018e`).

## Answer

- **Holding pressure is what keeps the historical physical acceptance through
  19:41.** All 15 Mach 0.67 pressure-hold histories are resource-accepted to
  4731 s. So are 10 of the 15 at Mach 0.75 and 1 of the 15 at Mach 0.84. The
  other pressure-hold histories, 5 at Mach 0.75 and 14 at Mach 0.84, are
  accepted all the way to a geometry-domain stop before 4731 s and so have no
  19:41 prediction (see §3). **None of the 45 original-climb histories is
  accepted to 19:41.** Mach 0.67 is still rejected by the lift rule at
  1890–1903 s. Mach 0.75 postpones that rejection to 3435–3475 s, near 240 hPa.
  Mach 0.84 is rejected on thrust at 1345–1350 s, during the acceleration.
- **The course after 1200 s controls the 19:41 timing.** For otherwise identical
  histories, each additional 10° westward raises the BTO residual by
  420–574 µs: the predicted 19:41 position moves closer to the satellite. In
  every one of the 11 parent/Mach/pressure groups with 19:41 values on both
  sides, the observed BTO lies between two sampled courses: between 190° and
  200° in 10 groups, and between 180° and 190° in one (T0720, Mach 0.75).
- **The grid contains resource-supported endpoints near both observations.**
  `F_T0720_M0.67_PHOLD_C190` is resource-accepted to 19:41. Its BTO residual is
  **−30.6 µs** (−1.40 of the inherited 21.94 µs scale) and its centred BFO
  residual is **+0.41 Hz** (+0.10 of 4.3 Hz). It arrives with
  27,023.3 kg of fuel. `F_T0720_M0.75_PHOLD_C190` is also accepted, at
  **+4.7 µs** and **+5.07 Hz**, arriving with 26,307.8 kg. Both lie within the
  43 µs and 7 Hz magnitudes of the early components. Those magnitudes are used
  here only as descriptive scales, not as an acceptance rule for 19:41.
  These two histories are **possible** continuations under the declared model.
  This is not a determination of the flight path. They are single points of a
  coarse grid, built with one intervention time and one command construction.

The three baseline controls reproduced the `LOW_MACH_CONTINUATION_1941` records
exactly. That covers status, last accepted boundary and fuel, the complete fuel
trace, the rejected cell [1900, 1902.82] / [1900, 1902.82] / [1900, 1902.41] s
with every attempted-stage row, all 1,214 stage rows, the 19:41 state and the
residuals −684.867 / −597.798 / −513.234 µs and −1.050 / −1.103 / −1.194 Hz.
All 90 histories reproduced the parent exactly through 1080 s before any later
resource cell was released. The checks covered the command signature, the cuts,
the three early states and the 18:39 state, all six residuals, the 420 s and
1080 s endpoints, and every accepted fuel boundary and value.
The six-component result (all within bound) is carried with every history.

## 1  Speed and pressure: physical support through 19:41

| Mach after 1200 s | pressure | accepted to 4731 s | first limitation of the others | last accepted (s) | min lift margin after 1200 s | 19:41 arrival fuel (kg) |
| --- | --- | --- | --- | --- | --- | --- |
| 0.67 | original | 0 / 15 | lift rule (buffet fraction) | 1890–1903 | < 0 | — |
| 0.67 | hold | **15 / 15** | — | 4731 | 0.011–0.070 | 27,013–27,027 |
| 0.75 | original | 0 / 15 | lift rule | 3435–3475 | < 0 | — |
| 0.75 | hold | **10 / 15** | geometry domain stop (5), accepted to the stop | 4419–4731 | 0.018–0.074 | 26,299–26,315 |
| 0.84 | original | 0 / 15 | thrust (required > available) | 1345–1350 | 0.014–0.074 | — |
| 0.84 | hold | **1 / 15** | geometry domain stop (14), accepted to the stop | 4104–4731 | 0.015–0.074 | 25,107 |

**Original climb.** At Mach 0.75 the dynamic pressure is higher, so the lift
margin first rises from about 0.074 at 1200 s to about 0.19. It then declines
during the continuing climb and reaches the inherited operating limit
0.77 − C_L/C_L,max = 0 near 240 hPa, 11,210 m and C_L = 0.489.
Example: T0600, 180°, first negative margin at 3467.5 s, −5.70 × 10⁻⁵.
At Mach 0.84 the required thrust exceeds the available thrust while the
aircraft is still accelerating through Mach 0.740 and climbing near 327 hPa.
Example: T0480, 180°, cell [1345, 1350] s. At 1350 s the required thrust is
157,561 N against 157,270 N available, a margin of −291 N; the lift margin
there is +0.18.

**Pressure hold.** The commanded climb stops near 331.66 hPa. The held surface
lies at 8,938–8,953 m ellipsoidal height, with vertical velocity within
±0.018 m s⁻¹. Example: `F_T0720_M0.67_PHOLD_C190`. The lift margin then rises
slowly as fuel burns. The lowest margins after 1200 s occur in the larger turns
(200°, 210°), at 0.011–0.028.

**Fuel.** At 19:41 the accepted histories hold about 27,020 kg at Mach 0.67,
about 26,305 kg at Mach 0.75 and 25,107 kg in the one Mach 0.84 case. The
handoff fuel was 34,962.86 kg. In the one-factor pairs, the change in arrival
fuel is −712 to −716 kg for Mach 0.67 → 0.75 and −1,912 kg for 0.67 → 0.84.
Course changes alter it by at most 13 kg.

**Residuals by speed and pressure** (paired, one factor changed):

| change | BTO residual change | centred BFO residual change |
| --- | --- | --- |
| original climb → hold (45 pairs) | −44 to +20 µs | +1.29 to +2.28 Hz |
| Mach 0.67 → 0.75 | −86 to +136 µs | +3.77 to +4.66 Hz |
| Mach 0.67 → 0.84 | −168 to +179 µs | +8.48 to +9.29 Hz |

Speed and pressure have little effect on the 19:41 timing. They move the
frequency: a higher speed lowers the predicted BFO by about 4.5 Hz per
0.08 Mach. At Mach 0.84 the centred residual is +5.9 to +8.1 Hz.

## 2  Course: timing and frequency for otherwise identical histories

Changes along the course factor (all 18 parent/Mach/pressure groups, paired):

| course change | BTO residual change | centred BFO residual change |
| --- | --- | --- |
| 170° → 180° | +492 to +573 µs | +0.50 to +0.72 Hz |
| 180° → 190° | +485 to +562 µs | −0.27 to −0.48 Hz |
| 190° → 200° | +464 to +574 µs | −1.15 to −1.77 Hz |
| 200° → 210° | +421 to +494 µs | −2.39 to −3.25 Hz |

The BTO residual rises nearly linearly with westward course. The centred BFO
residual stays within about ±1 Hz between 170° and 190°. At 200° and 210° it
becomes increasingly negative, by up to 5.3 Hz below the 170° value. The
predicted BFO is then higher than the observation.

**Where the BTO observation falls between courses** (`BTO_BRACKETS.csv`; 11
groups):

| parent | Mach | pressure | lower course: BTO / BFOc | upper course: BTO / BFOc | both resource-accepted |
| --- | --- | --- | --- | --- | --- |
| T0480 | 0.67 | hold | 190°: −197.9 µs / +0.45 Hz | 200°: +286.1 / −1.01 | yes |
| T0600 | 0.67 | hold | 190°: −113.0 / +0.43 | 200°: +366.4 / −1.07 | yes |
| T0720 | 0.67 | hold | 190°: **−30.6 / +0.41** | 200°: +444.1 / −1.12 | yes |
| T0600 | 0.75 | hold | 190°: −81.4 / +5.08 | 200°: +453.9 / +3.35 | yes |
| T0720 | 0.75 | hold | 180°: −553.8 / +5.41 | 190°: **+4.7 / +5.07** | yes |
| T0480, T0600, T0720 | 0.67 | original | 190°: −194 / −110 / −28 | 200°: +278 / +358 / +436 | no |
| T0480, T0600, T0720 | 0.75 | original | 190° or 180° | 200° or 190° | no |

Linear interpolation between the sampled courses puts the BTO observation near
194°, 192° and 191° for the three Mach 0.67 pressure-hold parents. These are
interpolations of sampled values, not evaluated flights.

## 3  Geometry-domain stops (censored, not physical events)

34 histories end their geometry before 4731 s with
`C2_DOMAIN_NO_EXTRAPOLATION`: the path leaves the spatial support of the native
geometry basis, which is not extrapolated. The stops lie near latitude
1.1–1.25° S for courses 170°–200° and near 91.5° E for 210°. They affect the
faster histories, which travel farther in the same time:

- **Mach 0.84:** 12 of the 15 original-climb histories (all after the
  thrust rejection) and 14 of the 15 pressure-hold histories.
- **Mach 0.75:** 5 pressure-hold and 3 original-climb histories (the latter
  after the lift-rule rejection).

The pressure-hold cases are resource-accepted to the stop, between 4104 s and
4650 s. They are **censored**: they have no 19:41 prediction, and the stop is
not a physical outcome. The censoring falls selectively on fast, southward or
westward endpoints, so the grid's coverage at Mach 0.75–0.84 is incomplete.

## 4  Command boundaries

States and native margins on both sides of every new knot are in
`raw/histories.jsonl` under `command_boundaries`. Command value and first
derivative are continuous at every knot, so height rate, position and velocity
are continuous too. Only the second derivative changes, which shows as small
steps in the stage margins. Example: T0720, Mach 0.67, hold, 190°. The lift
margin is 0.07444 left of 1200 s and 0.07504 right of it. At 1320 s, the start
of the pressure hold, it is 0.06980 left and 0.06922 right. The height rate is
0.968 m s⁻¹ on both sides of 1200 s and −0.0008 m s⁻¹ on both sides of 1320 s.
The new acceleration, turn and pressure transitions produced no limitation in
the accepted histories. The only new limitation that occurred was the Mach 0.84
thrust shortfall during the acceleration combined with the climb.

## 5  What this establishes and what it does not

Within the three parents, the intervention at 1200 s, the native
Hermite/PCHIP constructions and the sampled levels, the model shows the
following:

- Continuing the climb toward 238 hPa is not compatible with the inherited
  lift rule at any sampled speed.
- Stopping the climb near 331.7 hPa keeps all Mach 0.67 histories within every
  historical check through 19:41.
- Course after 18:42 sets the 19:41 timing, with the observation falling
  between 190° and 200° for the Mach 0.67 holds.
- One sampled point, T0720 / Mach 0.67 / hold / 190°, is resource-supported and
  near both 19:41 observations. A second, at Mach 0.75, is near the BTO with a
  +5.1 Hz BFO residual.

Not established:

- Uniqueness, or any preference among parents. T0720 lies closest at 190°
  only because of where the sampled levels fall.
- Behaviour at unsampled courses, Mach numbers, hold levels or intervention
  times.
- Endpoints for the 34 censored histories.
- Any statement beyond 19:41.

The 43 µs and 7 Hz magnitudes were used only descriptively. The lift rule is
the inherited one, including its undocumented 0.77 factor. No parameter was
adjusted toward the observations; the factor levels were fixed in the
directive and the manifest before execution.

## 6  Computation inventory and coverage

| item | value |
| --- | --- |
| histories | 90 / 90 completed; no prefix-integrity or baseline-reproduction stop; nothing outstanding |
| baseline reproduction | 3 / 3 exact |
| geometry starts / completed to 4731 s / domain stops | 90 / 56 / 34 |
| resource evaluations | 90 (geometry reuse asserted for all) |
| resource-accepted to 4731 s | 26 |
| measurement-state samples | 596 (6 per history plus the 4731 s endpoint for 56) |
| boundary state samples / 60 s profile samples | 528 / 5,237 |
| scientific measurement evaluations | 652 (6 early components × 90 + 19:41 BTO and BFO × 56) |
| engine arrival BTO records used / adapter cross-checks | 56 / 56 (difference 0 in every case) |
| RK cells / stage rows logged | 65,497 / 261,988 |
| resource guard trips | 0 |
| numerical wall time | 879.0 s of the 3,600 s cap |

## 7  Files

`METHOD.md`, `CASE_MANIFEST.csv`, `CASE_MANIFEST_SUMMARY.json`,
`local_commands.py`, `runner_factorial.py`, `test_factorial.py` (10 checks),
`analyze_factorial.py`, `RUN_LOG.json`, `RUN_STDOUT.log`,
`raw/histories.jsonl`, `raw/stages_*.json.gz` (all stage rows),
`RESULTS_90.csv` (complete 90-row table including the BFO decomposition),
`PAIRED_COMPARISONS.csv` (315 one-factor pairs),
`SUMMARY_BY_MACH_PRESSURE.csv`, `SUMMARY_BY_COURSE.csv`, `BTO_BRACKETS.csv`,
`SUMMARY.json`, `residuals_bto_bfo.png`, `lift_margin_by_mach_pressure.png`.

## Corrections (2026-11-06, after review)

1. **Outcome inventory.** The 90 histories divide into **26 resource-accepted
   arrivals at 4731 s**, **19 histories resource-accepted up to an earlier
   geometry boundary** (all pressure-hold: 5 at Mach 0.75, 14 at Mach 0.84;
   censored, no 19:41 prediction), and **45 historical physical rejections**
   (all original-climb histories).
2. **Geometry stops.** Of the 34 geometry-domain stops, **15 occur in histories
   already physically rejected** earlier (3 Mach 0.75 and 12 Mach 0.84
   original-climb). Only the other 19 censor an otherwise accepted history.
3. **First limitations of the original climb.** The Mach 0.84 original-climb
   histories first fail on **thrust**. The Mach 0.67 and 0.75 original-climb
   histories first fail on the **lift rule**.
4. **Speed and pressure effects on BTO.** The statement that speed and
   pressure "have little effect on the 19:41 timing" is withdrawn. Changes of
   −86 to +136 µs (Mach 0.67 → 0.75), −168 to +179 µs (0.67 → 0.84) and −44 to
   +20 µs (original → hold) are up to about 8 times the 21.94 µs scale and up to
   4 times the 43 µs magnitude. They are relevant at the measurement scale.
   Course has the larger effect, not the only one.
5. **Course-induced BFO changes against absolute residuals.** "The centred BFO
   residual stays within about ±1 Hz between 170° and 190°" described the
   *change* with course, not the residual. In one-factor pairs the change
   from 170° to 190° is between +0.04 and +0.72 Hz. The *absolute* centred
   residuals at 170°–190° range from −1.92 to +7.54 Hz, depending mainly on
   Mach and pressure history.
6. **Pair counts.** `PAIRED_COMPARISONS.csv` holds 315 declared one-factor
   pairs. 150 are endpoint-evaluable (both members have a 19:41 prediction),
   and 55 are resource-supported (both members accepted to 4731 s). The
   ranges in §1–§2 were taken over the endpoint-evaluable pairs. Per comparison
   (declared / evaluable / supported):

   | change | declared | endpoint-evaluable | resource-supported |
   | --- | --- | --- | --- |
   | original → hold | 45 | 26 | 0 |
   | Mach 0.67 → 0.75 | 30 | 22 | 10 |
   | Mach 0.67 → 0.84 | 30 | 4 | 1 |
   | Mach 0.75 → 0.84 | 30 | 4 | 1 |
   | 170° → 180° | 18 | 10 | 5 |
   | 180° → 190° | 18 | 10 | 5 |
   | 190° → 200° | 18 | 12 | 5 |
   | 200° → 210° | 18 | 8 | 4 |
   | 170° → 190° / 200° / 210° | 18 each | 12 / 12 / 7 | 5 / 5 / 3 |
   | 180° → 200° / 210° | 18 each | 10 / 6 | 5 / 3 |
   | 190° → 210° | 18 | 7 | 3 |

   The original → hold changes compare geometry only: no original-climb
   history is accepted.
7. **Baseline reproduction count.** The baselines reproduced **1,214 RK cells
   and 4,856 stage rows** (all three together), not "1,214 stage rows".
8. **Stale counter descriptions** in `RUN_LOG.json` (inherited from the
   18:39 runner): `geometry_completed` means geometry reached **4731 s** (not
   1080 s), and `geometry_domain_stops` means the native domain refinement
   stopped the geometry before **4731 s**.
