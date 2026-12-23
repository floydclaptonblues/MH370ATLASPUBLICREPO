# The joint 18:28 incompatibility over the complete S1 profile/course grid and its 1° refinement — findings

Geometry-only campaign under the declared operators: recovered `tapered_mode1`
handoff at 18:22:12, the original S1 command construction (course c1
established at the original 0.75°/s timing rule and held), frozen atmosphere,
frozen BTO equation and `doppler.bfo_components` with the fixed 150 Hz bias
and source compensation equation, frozen ephemeris and EAFC at each burst,
inherited bounds 43 µs and 7 Hz on the source-centred BFO residual
(observed − predicted + 0.18 Hz). Zero resource integrations. All residuals
observed − predicted.

## Main numerical answer

**The four-component joint 18:28 contract is met by 0 of 4,344 cases, and all
five components through 18:28 by 0 of 4,344**, in every group:

| group | cases | 18:25 BTO | 18:28:05.9 BTO | 18:28:05.9 BFO | 18:28:14.9 BTO | 18:28:14.9 BFO | both 18:28 BTO | both 18:28 BFO | **four 18:28** | **five through 18:28** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1. represented in the 1,565 population (coarse) | 332 | 177 | 68 | 46 | 58 | 44 | 41 | 42 | **0** | **0** |
| 2. other original 10° coarse combinations | 124 | 87 | 25 | 0 | 25 | 0 | 18 | 0 | **0** | **0** |
| 3. intermediate 1° courses | 3,888 | 2,358 | 810 | 418 | 805 | 419 | 678 | 384 | **0** | **0** |
| complete grid | 4,344 | 2,622 | 903 | 464 | 888 | 463 | 737 | 426 | **0** | **0** |

Components within bound per case over the grid: 0 → 958, 1 → 1,997, 2 → 824,
3 → 565, 4 → 0, 5 → 0. Since no case is compatible, there is no compatible
case to list with its profile, course, residuals and resource provenance,
and no compatible other-coarse case whose later screening history would need
tracing. (For the record, the 18 other-coarse cases that meet both 18:28 BTO
bounds — c1 = 200°/210° in 17 profiles and 232 hPa / Mach 0.887 / c1 = 320° —
miss both 18:28 BFO bounds by 11 to 54 Hz; their S1 segments were resource-
accepted to 1,014–4,104 s, 17 of them produced S2 candidates and S3 chains,
all `PHYSICAL_FAIL`, and the 320° case produced none.)

**Closest sampled residual vector (four 18:28 components):** intermediate
case **P11_C308 — 232 hPa / Mach 0.78 / 200 ft/min / c1 = 308°**
(`GEOMETRY_ONLY_NO_RESOURCE_RECORD`): 18:25 BTO −30.129 µs (within by
12.871); 18:28:05.904 BTO **+56.691 µs, 13.691 µs outside** the 43 µs bound;
18:28:05.904 BFO(c) **−8.510 Hz, 1.510 Hz outside** 7 Hz; 18:28:14.904 BTO
+42.694 µs (within by 0.306); 18:28:14.904 BFO(c) **−9.626 Hz, 2.626 Hz
outside**. Maximum component-to-bound ratio 1.3752 (descriptive). Next:
P01_C308 (238 / 0.80 / 150 / 308°; BTO +59.43 outside 16.43, BFO(c) −8.22
outside 1.22, BTO +45.58 outside 2.58, BFO(c) −9.32 outside 2.32; ratio
1.3820) and P01_C309 (1.4143). The closest coarse case remains P01_C310
(238 / 0.80 / 150 / 310°; ratio 1.4958: BTO +50.752 outside 7.752, BFO(c)
−9.374 outside 2.374, BTO +36.664 within, BFO(c) −10.471 outside 3.471). The
closest other-coarse case is P05_C320 (232 / 0.887 / 150 / 320°; ratio
2.7458). The 1° refinement moves the nearest approach from 1.4958 to 1.3752
and does not reach the box.

**Scope of the conclusion.** Within the tested grid — the 24 frozen
profiles, every course from 180° to 360° in 1° steps, the S1 construction
(immediate turn to c1 at ≤ 120 s, course then held; commanded Mach moving
from the handoff value to the profile Mach at 0.0005 s⁻¹; climb at the
profile rate), the fixed handoff state and the frozen measurement operators
and calibration — the intersection of the 18:28 BTO and 18:28 BFO bounds is
empty: compatible cases occur neither among the omitted coarse combinations
nor among the intermediate courses.

## 1  Why the sets do not meet, in raw units

At each burst the admissible courses form two bands that never touch
(`TABLE_BY_PROFILE_COURSE_SETS.csv`): both 18:28 BTO bounds are met at
c1 = 193°–211° and 312°–329° (737 cases); both 18:28 BFO bounds at
c1 = 280°–304° (426 cases). Per profile the angular gap between the nearest
BTO-admitting course and the nearest BFO-admitting course is 8° to 19°. In
residual units: among cases with the 18:28:05.9 BFO within bound the smallest
|BTO residual| is **+69.0 µs** (P11_C305; BFO(c) −6.77); among cases with
the BTO within bound the smallest |BFO(c)| is **10.5 Hz** (P01_C312; BTO
+41.8). At 18:28:14.9 the corresponding figures are +62.5 µs (P01_C304) and
9.6 Hz (P11_C308). Over the 426 both-BFO cases the 18:28 BTO residuals are
+62.5 to +166.4 µs; over the 737 both-BTO cases the centred BFO residuals are
−25.4 to +66.7 Hz. The figure (`grid_1828_figure.png`, zoom
`grid_1828_figure_zoom.png`) shows each profile's 1° course sequence as an
arc in the (BTO, BFO) plane passing to the right of and below the box; the
coarse points sit on the same arcs.

Full-grid signed residual distributions (min / q25 / median / q75 / max):
18:25 BTO −130.6 / −68.5 / −23.8 / +13.1 / +35.5 µs; 18:28:05.9 BTO −180.5 /
−30.6 / +71.5 / +146.2 / +193.7 µs; 18:28:05.9 BFO(c) −30.5 / −14.9 / +16.9 /
+49.6 / +68.0 Hz; 18:28:14.9 BTO −202.3 / −47.2 / +58.0 / +134.8 / +183.7 µs;
18:28:14.9 BFO(c) −31.7 / −16.0 / +15.8 / +48.5 / +67.0 Hz. The vertical term
at 18:28 is +1.2 to +5.7 Hz (climb 0.27–1.31 m/s). Controlling component
(largest ratio among the four): 18:28:05.9 BFO 1,836 cases, 18:28:05.9 BTO
1,224, 18:28:14.9 BFO 1,126, 18:28:14.9 BTO 158.

## 2  Historical measurement control (zero propagation)

The two archived native controls (`tapered_mode1`, `route97_return`;
`native_force_only: true`, `unified_model_qualification: false`,
`bit_exact_pass: true`) supplied eight archived states (two × four epochs)
whose ECEF position, height and three-component ENU velocity were fed
through the current adapter. **All 12 post-handoff residuals reproduce the
saved `signed_early_residuals` with difference exactly 0.0** (tolerance
10⁻⁶): tapered_mode1 −2.0769 / +7.8873 / −0.5679 / −6.6180 / +0.4500 /
+0.0030; route97_return −2.1023 / +7.9072 / −0.5709 / −6.6049 / +0.4476 /
+0.0007 (µs, µs, Hz, µs, Hz, Hz). Schema confirmed by internal consistency
(ECEF from geodetic 3 × 10⁻⁹ m; ENU from ECEF velocity 3 × 10⁻¹⁴ m/s); the
producing function is in no reachable tree. The tapered_mode1 state at
−4,731 s equals the G3AX handoff in latitude, longitude and pressure exactly
and in track to 1.8 × 10⁻¹⁰°; its Mach is 0.88637 against the handoff's
0.88746 (difference −0.0011, unresolved here). route97_return differs by
−0.23 hPa and −0.0078°.

**What differs in the controls' early motion** (source-model labels
retained; `SUMMARY.json` `control_states`): the native control trajectories
satisfy all six post-handoff components (and were built to), and at the same
epochs they are **slower, higher and still turning**. At 18:25:27 the control
is at 9,306 m, Mach 0.690, TAS 217 m/s, track 323°; the S1 cases are at
8,269–8,333 m, Mach 0.78–0.887, horizontal speed 247–287 m/s. At 18:28:05.9
the control is at 9,074 m, Mach 0.677, 213 m/s, track 305.1°, v_N +123 m/s,
v_U −0.014 m/s (level); the S1 cases at the same course (c1 = 305°) are at
8,309–8,479 m, 256–276 m/s, v_N +147 to +158 m/s, climbing +0.3 to +1.3 m/s,
with BTO +72 to +86 µs and BFO(c) −8.2 to −10.1 Hz. Between the two 18:28
bursts the control's track changes from 305.1° to 301.6° (−0.39°/s) and its
Mach from 0.677 to 0.666, i.e. it is in a turn and decelerating, while every
S1 case holds c1 at constant commanded Mach. By 18:39:58 the control is on
192° at 234 m/s. So the archived solution reaches the 18:28 box by flying
≈ 20 % slower and ≈ 700–1,000 m higher than any S1 case and by not having
settled on a fixed course; the S1 family cannot represent that motion,
because its Mach is bounded below by the profile value reached within 215 s
of the handoff and its climb is the profile rate.

## 3  Reproduction and computational reproduction checks (passed; distinct from the measurement result)

- 24 anchors (smallest represented c1 per profile) and then every one of the
  **332 represented cases**: early states at 195, 353.904 and 362.904 s
  identical to the saved 1080 s prefix states of the reference parent
  (maximum difference 0.0), all five residuals identical to
  `EARLY_RESIDUALS_1565.csv` (0.0), and the S1 construction's prefix
  signature through 420 s identical to the archived parent commands'
  (polynomials, knots and solver cuts ≤ 420 s, handoff, environment, step):
  332 / 332 exact (`REPRODUCTION_332.csv`).
- Consistency check on all 4,344 cases: commanded track equals c1 with zero
  track rate at both 18:28 epochs (established leg); `motion.K` restored
  after every case.
- Historical measurement control: 12 / 12 exact (§2).

## 4  Execution accounting

| item | value |
| --- | --- |
| manifest keys | 4,344; all present in `raw/cases.jsonl` (4,344 checkpoints, one per key, no duplicates) |
| geometry-prefix starts / completed / failed / interrupted | 4,344 / 4,344 / 0 / 0 (24 anchors + 4,320) |
| state evaluations / measurement evaluations | 13,032 / 21,720 |
| reproduction checks (exact) | 332 (332) |
| historical-control saved-state residual comparisons | 12 (12 exact) |
| resource integrations / guard trips | 0 / 0 |
| prefix rate (anchors) | 0.18–0.43 s per case, median 0.31 s |
| numerical wall time | anchors 7.5 s + grid 1,358.2 s = **1,365.7 s** of the 3,600 s cap; not stopped at cap; incomplete cases: none |

## 5  Resource provenance

Coarse cases (456) carry their original S1 record: every one was
resource-accepted beyond 804.504 s (minimum 804.5041 s; support interval
`[0, last_accepted_s]` attached per case; 454 segments then left the forcing
domain, 2 ended in `DOMAIN_OR_OPERATOR_FAIL`), with their S2 node results and
S3 chain statuses. The 3,888 intermediate cases carry
`qualification = GEOMETRY_ONLY_NO_RESOURCE_RECORD`: no resource integration
was performed or inherited for them, and their measurement results are a
geometry-only statement. Recorded support and new measurement results are
separate fields in `GRID_RESIDUALS_4344.csv`.

## 6  What the completed grid establishes and what it does not

Established, at the scope of the completed grid and under the declared
operators: no S1 profile/course combination — original or refined to 1° —
reproduces the two 18:28 bursts' range and frequency measurements together
within the inherited bounds; the nearest approach misses the first burst's
BTO bound by 13.7 µs and both BFO bounds by 1.5 and 2.6 Hz; refining the
course spacing changes the nearest approach by 0.12 in ratio and does not
close the gap; the admissible course bands are separated by 8°–19° in every
profile. The archived native solution that does satisfy these components
differs from every S1 case in speed (≈ 213 vs 246–287 m/s), height (≈ 9.1 vs
8.3–8.5 km) and in still turning at 18:28.

Not established: anything outside the tested grid — a slower early speed
profile, a faster climb, a later or gradual course change, a different
18:22:12 state, or a channel-specific treatment of the observations — none
of which was evaluated; any physical verdict on the 1,565 histories (the
bounds are the inherited contract's screens and no model-error budget exists
for this geometry); anything about resource feasibility of the intermediate
courses (geometry only); anything at later epochs.

## 7  Files

`METHOD.md`, `historical_controls.py`, `HISTORICAL_CONTROLS.json`,
`grid_runner.py`, `test_grid.py` (6 checks), `CASE_MANIFEST.csv`,
`CASE_MANIFEST_SUMMARY.json`, `ANCHOR_RUN.json`, `RUN_LOG.json`,
`raw/cases.jsonl` (4,344 checkpoints), `raw/run_stdout.txt`,
`GRID_STATES.csv` (13,032 rows), `GRID_RESIDUALS_4344.csv`,
`REPRODUCTION_332.csv`, `TABLE_BY_PROFILE_COURSE_SETS.csv`,
`CLOSEST_VECTORS.csv`, `SUMMARY.json`, `analyze_grid.py`,
`grid_1828_figure.png`, `grid_1828_figure_zoom.png`.

## Corrections (2026-11-06, after review)

1. **Scope of the exclusion.** The empty intersection is established for the
   tested handoff (the current recovered `tapered_mode1` state at 18:22:12),
   the S1 command construction (immediate turn to c1 at the 0.75°/s rule,
   course then held; Mach moving to the profile value at 0.0005 s⁻¹; climb at
   the profile rate), the 24 frozen profiles and the one-degree course grid.
   It does not cover other fixed-heading starts — other initial states, speed
   or height profiles, or course changes after the first leg — and the
   sentence in §6 ("no S1 profile/course combination — original or refined to
   1° —") is to be read with that scope. The result is a reason to move
   beyond those assumptions, not a statement about every fixed-heading start.
2. **The archived reference's differences are simultaneous, not attributed.**
   §2 describes the archived native solution as slower, higher and still
   turning at 18:28. Those are three simultaneous differences from the S1
   cases; their separate causal contributions to its measurement agreement
   are unresolved here, and nothing in this grid isolates one of them. The
   reference's reproduction of the six components establishes it as a
   reference for the observation calculation; its physical acceptability
   under the current model would require a resource evaluation that has not
   been performed.
3. **Height comparison at the first 18:28 burst.** The reference is at
   9,074.3 m; the S1 cases at that epoch span 8,302–8,500 m, so the
   difference is ≈ 0.6–0.8 km (not "≈ 700–1,000 m"); the ≈ 1 km figure
   applies at 18:25:27 (9,306 m against 8,269–8,333 m).
4. **Handoff agreement, field by field** (archived tapered_mode1 state at
   −4,731 s against the current TASK052 handoff): latitude 6.577655° and
   longitude 96.340864° identical; pressure 365.1133880880694 hPa identical;
   track 270.0077540° against 270.0077540° (difference 1.8 × 10⁻¹⁰°);
   **height 8,276.936537038893 m archived against 8,254.695107870108 m in the
   current handoff (−22.24 m)**; Mach 0.886365 archived against 0.887464
   (+0.0011); TAS 282.788 against 283.083 m/s (+0.29 m/s); ENU velocity
   differences +0.0010 (E), −0.0000 (N), −0.0004 (U) m/s. The handoff is
   therefore the archived state in position, pressure and track, with height,
   Mach and small velocity differences. The lower-Mach experiment that
   follows uses the current recovered handoff throughout.
