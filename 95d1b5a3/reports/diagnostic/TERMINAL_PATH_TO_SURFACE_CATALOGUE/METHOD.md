# Conditional path-to-surface catalogue — prospective method

Branch `claude/terminal-path-to-surface-catalogue`, from the accepted Tier B population at `2875eea`. This file,
`SOURCE_MANIFEST.json`, `RUN_PLAN.csv`, `ptsc_common.py`, `ptsc_runner.py` and `test_ptsc.py` are committed **before
any propagation**.

## 0  Objective and standing

Put the connected candidate paths and their possible surface outcomes on the table as a reproducible catalogue. Every
registered path is a **conditional model result**, not an investigator-endorsed crash location. Candidates that cannot
be carried to the surface are preserved with the exact point and reason they become unresolved. The cluster structure
(incoming histories) is kept; nothing is merged into an anonymous endpoint cloud.

## 1  Existing work checked (inspection record)

- No branch, ledger or record in the repository continues any arm beyond 00:21:37 (searched all branches and the run
  ledgers of the pilot, bank-and-drag, rollout-duration and Tier B experiments).
- Completed and reused: Tier B population (392 nominal arms, `2875eea`), rollout-duration sensitivity (`bff4ce3`),
  bank-and-drag (`afc8248`), pilot (`4b43c6e`), Tier A (`dff7ef8`), geographic synthesis (`e6d46b9`), search-coverage
  overlay v1/v2 (`1756337`/`97316ae`).
- Upstream chain with retained trajectories, for connecting each response to its incoming history:
  `TWO_TURN_POST_BURST_CONTINUATION` (00:19:37 → historical-speed stop) → `TERMINAL_TO_DRAG_RISE_ONSET` →
  `TERMINAL_DRAG_RISE_COMPARISON` (→ the saved Mach 0.89 states). All three `raw/trajectories.jsonl.gz` stores exist;
  the joins are verified numerically in the analysis (`JOIN_CHECKS.csv`), and a path with an unverified join is
  labelled incomplete.

## 2  Register (population, no propagation)

`REGISTER.csv`, built from committed outcomes only:

- 392 Tier B nominal arms (327 model-support stops, 65 airborne at 00:21:37), with the pair's 8 arms linked to their
  pilot/bank-and-drag originals;
- 8 distinct rollout-duration arms (5 s and 15 s; the four 10 s rows are links to the Tier B pair arms, not new
  candidates);
- 24 command-alternative Mach 0.89 states in a separate exploratory group (states only; not continued);
- controls and numerical checks are not candidates.

Each row carries: incoming history, primary designation, bank sign, response delay, control law, drag formulation,
electrical-readiness status, source records (file + label + commit), applicability limits, first event, and the
marginal flag on the 16 C190 left-bank roll-out arms (gap to the crossing 0.0001–0.0008 Mach, smaller than the
measured roll-out-duration effect).

## 3  Continuation of the airborne paths

**Eligible: 68 arms** — the 65 Tier B `ROLLOUT_10S|PINNED_RISE` horizon arms and the 3 distinct rollout-duration
horizon arms (`ROLLOUT_5S` −60/+60, `ROLLOUT_15S` +60; verified against the records). Model-support stops are not
restarted; nothing is forced to the water.

**Mechanism: horizon extension, not a mid-air restart.** Each arm is ONE propagation from its exact saved Mach 0.89
solver state (bitwise copy, checked) under its unchanged law and drag formulation, with the single declared change
that the fixed end moves from 00:21:37 to **00:29:37 UTC** (+480 s). The roll command keeps the saved Mach 0.89 epoch,
so the quintic is complete long before 00:21:37 and **no second roll-out can occur** (tested). The complete state
(position, velocity, lift-reference vector, commanded C_L, clocks, mass = NONFUEL + max(APU, 0), APU bookkeeping),
the strict EXTENDED ERA5 weather and all provenance are carried unchanged.

**Events (kernel-native, unchanged):** surface contact; weather-floor/ceiling exit; the usable-lift limit
(`CL_MODEL_SUPPORT`); the Mach 1.00 guard; APU exhaustion (recorded, reserve zeroed, integration continues — the
prescribed law is HELD UNCHANGED afterwards, an additional unresolved control hypothesis, flagged per path); numerical
and model-domain failures; the new fixed end. The first applicable event and its located state are recorded. The
extended-horizon status keeps the kernel's own name `REACHED_HORIZON_0029_37`.

## 4  Conditional surface intersections

- The actual weather-floor and model-surface heights at each endpoint come from the stop evidence (`floor_h`,
  `surface_h`).
- A path that exits the weather floor while descending keeps that exact state. A **separately labelled** analytic
  tail — constant saved ground velocity from the floor state to the endpoint's model surface — may be added, with its
  duration, travel and assumptions; it is never presented as propagated contact.
- From every final airborne endpoint, the existing Tier A scenarios are computed where applicable, with these rules
  frozen now: the equations are `proj_common.project_enu/intersect/state_at` unchanged; the surface datum is the
  native model-surface height at the endpoint, held spatially constant; A3's ground-track rate uses the existing
  fitting procedure (`track_rate_from_samples`) over the production window of 1.0 s of retained history, needing ≥ 3
  samples; the finite intersection-search interval is [0, 120 s]. Insufficient samples or no forward intersection are
  reported as such. The original Mach 0.89 Tier A projections are retained separately for comparison.
- Every analytic suffix discards the aerodynamic forces (lift, drag), the held-C_L/bank law, wind coupling and
  Coriolis; A2 keeps only a constant effective gravity. A modelled prefix joined to a kinematic suffix is a **hybrid
  scenario**, not a complete aerodynamic reconstruction. No aerodynamic coefficients, structural-failure laws or
  ballistic transitions are invented, and no claim is made that the aircraft must lie between the scenarios.

## 5  Validation and budget (frozen)

- **Gate:** the 8 accepted-pair arms re-run through this module at the published end (00:21:37) must each reproduce
  the published Tier B record (same first event, same final time, final 11-component state bitwise). All 8 before any
  production charge.
- **Overlap checks (restart continuity):** every production is compared against its published trajectory at every
  common retained time over [Mach 0.89, 00:21:37]: position ≤ 1 m, velocity ≤ 0.01 m/s (expected near-bitwise;
  differences can enter only through the final formerly-clipped solver step). B vector, C_L and APU differences are
  recorded. This covers every eligible history and bank group and each roll-out duration.
- **Half-step checks (10, preselected):** the smallest-delay identity of each of the 8 eligible (history, bank)
  groups at 10 s, plus `ROLLOUT_5S|-60` and `ROLLOUT_15S|+60`, at HALF_STEP_TIGHT. Criteria (existing): same event,
  event time within 0.01 s, position within 1 m, velocity within 0.01 m/s. Misses are reported, not repaired.
- **Budget:** controls 8 + productions 68 + half-steps 10 + recovery 4 (implementation failure only) = **90 attempts**
  (≤ 150); **600 s propagation wall ceiling**, checked before every charge. The extended spans may exceed it
  (inventory estimate ~9–13 s per long arm); the production order is frozen for coverage — the 10 preselected
  half-step identities first (each half-step immediately after its nominal), then the remainder round-robin across
  the groups by ascending delay — so a ceiling cut leaves every group represented. Anything unstarted is recorded
  `NOT_RUN_CEILING` and reported unrun.
- **No** new upstream flight, fuel, satellite or drift fitting; no tuning toward any search location.

## 6  Deliverables

`REGISTER.csv`; `CONTINUATION_OUTCOMES.csv`; `SURFACE_OUTCOMES.csv` and `AIRBORNE_STOPS.csv`;
`PATH_SEGMENTS.csv` (segment-level, with source file/label and join verification) ; `JOIN_CHECKS.csv`;
`OVERLAP_CHECKS.json`; `TIERA_ENDPOINT_PROJECTIONS.csv`; `SCENARIO_COMPARISON.csv`; `GEOGRAPHIC_EXPORT.geojson`;
maps (whole-route, terminal close-ups by cluster, altitude/time and Mach/time profiles) with `PLOTTED_STATES.csv`;
`CONTROL_GATE.json`, `HALF_STEP_CHECKS.json`, `OFFLINE_TESTS.log`, `RUN_STDOUT.log`, `raw/*`, `FINDINGS.md`.

Segment kinds are distinguished everywhere: SAVED_MODELLED_FLIGHT (upstream chain), HIGH_SPEED_SURROGATE_CONTINUATION
(beyond Mach 0.89), ANALYTIC_SUFFIX (A1/A2/A3, analytic tail), PROPAGATED_CONTACT (kernel surface event),
PROJECTED_INTERSECTION, CENSORED/FAILED. Geographic extents are reported by history and scenario, never as probability
contours or physical bounds. Search-coverage statements use only the verified overlay fields; no location is called
searched or cleared from an outline, review circle or unavailable raster.

## 7  Qualifications carried into every output

Conditional intact-airframe calculation; pinned Poll–Schumann surrogate beyond its declared Mach 0.89 criterion (no
aerodynamic validation above it; neither drag formulation validated); zero thrust; saved C_L held; prescribed
roll-out hypothesis; λ_ff = 1.005; strict ERA5; no structural criterion; aircraft, control-system, antenna and
APU-feed applicability UNRESOLVED; a model-support stop is not stall or breakup; APU exhaustion is not impact.
