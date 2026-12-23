# An additional finite turn after 20:41, to 00:11:00 — method

This method was committed before the first geometry evaluation, together
with the manifest, the second-turn adapter, the joint refinement procedure,
the runner and the offline checks. The same commit appends a scoped
clarification to `POST_1941_TURN_0011/FINDINGS.md`: that experiment
established the limitation of its declared single-turn timing and form;
where and how an intervention after 20:41 is placed is a choice made here.

Before starting, no `POST_2041_SECOND_TURN_0011` directory and no remote
branch for a second-turn experiment existed, so there was nothing to
reconcile.

## 1  Foundation and incoming histories

**Reused machinery.** This experiment builds on the completed first-turn
experiment and reuses its validated pieces:

- the guidance adapter (`TurnCommand`, `GuidanceView`) and the native wind
  triangle;
- family-B Mach semantics, the atmosphere and the geometry integrator;
- the ECEF force path and the augmented acceptance wrapper (seven checks at
  every RK stage);
- the observation-boundary splitter and the labelled-boundary audit;
- the measurement code.

**Carried verification.** The shared `refine_base()` is replayed offline
against all 16 saved first-turn decision records and their 25 refinement
evaluations (`RefineBaseReplay`). Selections, brackets, secant values,
offsets, statuses and best cases are all bitwise identical.

**Incoming histories.** These are exactly the 16 `best_case_id` records of
`POST_1941_TURN_0011/REFINEMENT.csv`. They were selected on the
resource-supported 20:41 BTO residual. Their first-turn offsets are taken at
full precision from the saved case records; this includes the five best
cases whose 20:41 residual magnitude is 0.100–0.140 µs.

Each case carries:

- the original 19:41 anchor, accepted fuel and mass;
- the Mach schedule and pressure;
- the first-turn command and its destinations D0 and D1;
- the early residuals and the 18:28/18:39 margins;
- the saved 19:41 and 20:41 residuals;
- the handoff classification and signed differences;
- the off-band flags.

Thirteen incoming histories have inherited 19:41 BTO within the descriptive
43 µs. The other three (`S_T0480_M0.67_C195_TM0.67`,
`S_T0480_M0.67_C195_TM0.70`, `S_T0720_M0.75_C189_TM0.67`) keep their flag in
every joint-sequence count. They supply 27 of the 144 coarse rows.

## 2  Frozen second-turn grid (`CASE_MANIFEST.csv`)

Downstream time is measured from 19:41:03.

| start t3 | start UTC | completion UTC |
| ---: | --- | --- |
| 4500 s | 20:56:03 | 21:01:03 |
| 6300 s | 21:26:03 | 21:31:03 |

- **Offsets:** Δ2 ∈ {−4°, −8°, −12°, −16°} at each start time.
- **Controls:** one zero-second-turn control per incoming history. Each
  control keeps its first turn.
- **Population:** 16 controls + 128 active histories = **144 distinct
  histories**.

The control supplies the Δ2 = 0 vertex at both start times. The two logical
vertices (4500, 0) and (6300, 0) are recorded as aliases of the same
evaluated control. The time window and angular range are prospective
choices.

## 3  Second-turn construction (`install_second_turn_class`, `make_two_turn_command`)

For each incoming history:

1. read its saved 20:41 position (the 20:41:05 epoch latitude and longitude
   of the incoming case record);
2. take the native bearing b2 = `_gcb`(that position, D1);
3. construct D2 = `_gcd`(that position, b2 + Δ2, 80°);
4. for t ≤ t3, delegate to the existing first-turn command;
5. for t3 < t < t3 + 300 s, use χ = χ1 + q(s) · wrap180(χ2 − χ1), with
   s = (t − t3)/300 and q(s) = 10s³ − 15s⁴ + 6s⁵, where χ1 and χ2 are the
   local native bearings toward D1 and D2;
6. for t ≥ t3 + 300 s, use the native guidance toward the fixed D2.

Δ2 = 0 returns the existing first-turn command object unchanged, including
its original knot list.

The blended bearing reaches the native `Command.sample` through
`GuidanceView`, so the wind triangle, Mach schedule, material height,
velocity and ECEF force path are the native ones. The second-turn boundaries
are added to the knot list: they become geometry bounds and native one-sided
resource-cell boundaries, labelled `SECOND_TURN_START` and
`SECOND_TURN_END` in the boundary audit.

**Mesh cuts.** 4500 s and 6300 s do not lie on the 15 s mesh that continues
from 3602 s. A cut there shortens one step and shifts the mesh after it. The
geometry through 3602 s, and up to the last node before t3, is unchanged.

Every history is propagated from its original 19:41 anchor, with fuel from
its original accepted arrival fuel and k = 1.0.

**Recorded motion** for both turns:

- the actual ground track at initiation and completion;
- the accumulated track change;
- the maximum track rate (1 s grid from 20 s before to 20 s after the
  transition);
- left, right and central states at the second-turn boundaries:
  acceleration, bank and position–velocity consistency, with the augmented
  margins at the accepted fuel there;
- maximum bank and crab in accepted stages inside the second transition.

For the controls, the natural motion in both windows is recorded for
reference.

## 4  Prefix reproduction, controls and numerical checks

These are integrity gates. A failure preserves its evidence and halts the
dependent experiment.

**Every history, through t = 3602 s (20:41:05):**

| quantity | requirement |
| --- | --- |
| command values, first-turn offset, D0, D1, b0, anchor, pressure, b2 (and D2 for active turns) | match the incoming record and manifest |
| geometry nodes, local spline coefficients and rows through 3602 s | bitwise identical to the incoming geometry |
| right-sided initial acceleration | bitwise identical to the incoming history |
| 20:41 measurement predictions | within 10⁻⁶ µs BTO and 10⁻⁶ Hz BFO; position, height and velocity differences recorded |
| accepted fuel at 20:41 and every trace entry through 3602 s | within 0.01 kg, at the same boundaries |
| physical decisions (stage times, native and augmented validity, flags) for every resource cell ending at or before 3602 s | identical; the margin differences are recorded |

**Second-turn boundaries:** the boundary audit requires one-sided states.
Continuity, acceleration, bank and position–velocity consistency are
recorded.

**Zero-second-turn controls** run first, through the full horizon. They are
compared with their published counterparts at 20:41:05, 21:41:27, 22:41:22
(blind prediction) and 00:11:00:

- BTO within 10⁻⁶ µs;
- BFO within 10⁻⁶ Hz;
- accepted fuel within 0.01 kg;
- identical support and outcome label.

Full-horizon geometry identity and stage-row identity (SHA-256) are also
recorded.

**Half-step checks**, selected beforehand. Each is a geometry-only repeat
with dt = 7.5 s against the dt = 15 s history, through the full horizon,
using the same measurement code and stencil (ε = 0.125 s):

- `S_T0480_M0.67_C194_TM0.67` (best first-turn case), t3 = 4500 s,
  Δ2 = −16°;
- `S_T0720_M0.67_C190_TM0.70` (best first-turn case), t3 = 6300 s,
  Δ2 = −16°.

They require |ΔBTO| < 0.1 µs and |ΔBFO| < 0.01 Hz at 20:41, 21:41 and
00:11, and the same geometry status. The following differences are recorded:

- position, height, velocity and track at all epochs;
- second-turn kinematics;
- acceleration, bank and position–velocity consistency at both second-turn
  boundaries.

## 5  Joint refinement against 21:41 and 00:11 (`joint_refine`)

Both 21:41 and 00:11 BTO are **adjustment data** in this experiment. The
residual vector is r = [BTO residual at 21:41, BTO residual at 00:11]. BFO,
fuel and physical outcomes are reported separately as consequences of each
evaluated command. At most two further full-horizon histories are evaluated
per incoming case (32 in all).

1. **Grid.** Start times {4500, 6300} s and offsets {−16°, −12°, −8°, −4°,
   0°}. The 0° vertices are the control's aliases.
2. **Triangulation.** Each cell [4500, 6300] × [oa, ob] is divided along the
   diagonal (4500, oa)–(6300, ob):
   - E = {(4500, oa), (4500, ob), (6300, ob)};
   - L = {(4500, oa), (6300, oa), (6300, ob)}.

   This gives 8 triangles, `K−16−12_E` … `K−04+00_L`.
3. **Support.** A triangle is used only if all three vertices are
   resource-supported at both 21:41 and 00:11. Otherwise it is
   `UNSUPPORTED_VERTEX`.
4. **Joint solve.** Find weights w with Σw = 1 and Σ wᵢ rᵢ = 0. With
   c1 = r1 − r3 and c2 = r2 − r3, the triangle is
   - `SINGULAR_RESIDUALS` if |c1|·|c2| = 0 or
     |det(c1, c2)| ≤ 10⁻¹⁰ · |c1|·|c2|. This includes the alias triangle
     `K−04+00_E`, whose two 0° vertices carry identical residuals;
   - `PARAMETER_DEGENERATE` if its area in dimensionless parameter
     coordinates ((t − 4500)/1800, Δ2/4°) is ≤ 10⁻¹⁰.
5. **Admissibility.** A proposal is admissible only if every weight is
   ≥ −10⁻¹⁰. Weights within that tolerance of zero are set to 0 and the rest
   renormalised; such boundary and vertex solutions are flagged. The proposed
   command is Σ wᵢ (t3ᵢ, Δ2ᵢ). Otherwise the triangle is `OUTSIDE`.
6. **Selection.** Smallest |Δ2|, then earliest t3, then the triangle
   identifier.
7. **Evaluation.** The selected command is evaluated through the full
   horizon. It becomes a flight result only after its geometry and resource
   evaluations complete.
8. **Subdivision.** If the actual residual is supported and outside
   tolerance, and the budget allows, the selected triangle is replaced by its
   three subtriangles through the evaluated point, using its actual residual
   vector. One further proposal may come from those subtriangles under the
   same rules.
9. **Stopping:**

   | status | condition |
   | --- | --- |
   | `WITHIN_TOLERANCE_AT_GRID` | a grid point is already within tolerance; no evaluation |
   | `WITHIN_TOLERANCE_AFTER_REFINEMENT` | both \|r\| ≤ 1 µs |
   | `UNRESOLVED_AFTER_BUDGET` | two evaluations used |
   | `NO_ADMISSIBLE_PROPOSAL` | no supported admissible proposal on the grid |
   | `NO_ADMISSIBLE_PROPOSAL_AFTER_SUBDIVISION` | no supported admissible proposal among the subtriangles |
   | `UNSUPPORTED_EVALUATION` | the evaluated history lacks resource support at 21:41 or 00:11 |
   | `DUPLICATE_PROPOSAL_TERMINATED` | the proposal equals an already-evaluated command, within 10⁻⁶ s and 10⁻⁹°, or any Δ2 = 0 command (the control); no evaluation, the saved record is used |

Every triangle's status, determinant, weights and proposal are recorded
(`raw/joint_refinement_decisions.jsonl`). The offline tests cover:

- the singular alias triangle;
- exact interpolation of a linear residual field;
- subdivision;
- edge, near-edge, outside and vertex solutions;
- parameter degeneracy;
- the selection order;
- duplicates, including the Δ2 = 0 identity;
- unsupported vertices and unsupported evaluations;
- the two-evaluation ceiling.

## 6  Execution and limits

**Order:**

1. the 16 controls, followed by the runtime projection;
2. the two half-step reference histories, then the two dt = 7.5 s checks;
3. the other 126 coarse histories;
4. joint refinement, incoming case by incoming case.

Each history has one geometry calculation (`partial_geometry`, dt = 15 s,
to 16197 s or the domain stop), followed by one resource integration
(`integrate_from`, arrival fuel, k = 1.0) with augmented acceptance, the
observation-boundary splitter and the boundary audit.

| item | ceiling |
| --- | ---: |
| coarse and control histories | 144 |
| additional joint-refinement histories | 32 |
| total history evaluations | 176 |
| geometry starts, including the half-step checks | 178 |
| resource integrations | 176 |
| numerical wall time | 3,600 s |

Every completed case is checkpointed (`raw/cases.jsonl.gz`,
`raw/geometry.jsonl.gz`). A stop lists the outstanding allocation.

**Stage rows** are persisted in full for joint refinements and half-step
reference histories. Other active histories persist their second-turn window
(±60 s); controls persist none, because their rows are identical to the
incoming ones. Every history records the SHA-256 of its full stage-row list.

**Measurements:**

- 20:41:05, 21:41:27 and 00:11:00 use observation indices 1, 2 and 4;
- 22:41:22 stays sealed (`SealedObs`, BTO and BFO), with a blind prediction
  and its resource status recorded;
- every epoch records accepted fuel and mass, or `GEOMETRY_ONLY`;
- 19:41 residuals are inherited;
- the 43 µs and 7 Hz magnitudes are descriptive;
- joint-sequence counts require resource support at every relevant epoch
  and report the inherited 19:41 status.

The 22:41 seal is preserved for a later frozen-candidate evaluation.

    python3 -I second_turn_runner.py --build-manifest
    python3 -I test_second_turn.py
    python3 -I second_turn_runner.py --run
    python3 -I analyze_second_turn.py
