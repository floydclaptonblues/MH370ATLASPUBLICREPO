# Conditional path-to-surface catalogue — findings

Branch `claude/terminal-path-to-surface-catalogue`; method, manifest, run plan, restart module and offline tests
frozen at `7cbdde5` before any propagation. Continues the accepted Tier B population (`2875eea`). Every statement
below is a **conditional model result** under the qualifications in §10; nothing here is an investigator-endorsed
crash location, and geographic extents are sampled-case extents, not probability contours or physical bounds.

---

## Answers first

### Q1 — How many candidate paths reach the surface, and by which contact type?

**No aerodynamic path reaches the surface.** The kernel's propagated surface-contact event fired **0** times. Every
one of the 68 continued paths is censored at the lowest level of the strict ERA5 weather table (187–200 m WGS-84
height at the exit points), which lies above the model surface (−30.5 to −26.2 m), so a propagated contact is
unreachable by construction in this configuration. The catalogue therefore contains, by contact type:

| contact type | count | standing |
|---|---|---|
| PROPAGATED_CONTACT (kernel surface event) | **0** | — |
| ANALYTIC_TAIL_CONSTANT_GROUND_VELOCITY (A1) | **68** | hybrid: modelled path to the weather floor + 5.1–24.7 s kinematic tail |
| PROJECTED_INTERSECTION (A2 ballistic, A3 constant track rate) | **136** | hybrid: same handoff, alternative kinematic suffixes |
| CENSORED — model-support stop at 00:19:37+ (`CL_MODEL_SUPPORT`) | **332** | no supported surface conclusion (327 Tier B nominal + 5 rollout-duration distinct) |
| CENSORED — exploratory command alternatives (not continued, by design) | **24** | states only |

All 204 surface rows (68 paths × 3 scenarios) found a forward intersection; none were censored at the projection
stage (no `NO_FORWARD_INTERSECTION` and no insufficient-rate-sample cases).

### Q2 — Which specific paths reach the surface, where, and under what assumptions?

The 68 continued paths are the 65 Tier B `ROLLOUT|PINNED_RISE` horizon arms plus the 3 distinct rollout-duration
arms. All 68 reach the weather floor in a quasi-steady glide and, under the analytic tail, contact the model surface
between **00:25:47 and 00:26:53 UTC**, grouped into four bank-direction lobes (A1 coordinates; A2/A3 lie 278 m–3.9 km
away, median 375 m):

| history group | bank | n | contact latitude | contact longitude | track |
|---|---|---|---|---|---|
| C190 (J1/J2) | right (+60) | 16 | 33.103–33.110 °S | 94.766–94.773 °E | 245° |
| C190 (J1/J2) | left (−60), **marginal** | 16 | 32.970–32.973 °S | 96.319–96.346 °E | 100° |
| C191/C192 (J1/J2), 10 s | right (+60) | 33 | 33.440–33.456 °S | 94.351–94.387 °E | 245° |
| rollout-duration arms | | 3 | 15 s +60: 33.341 °S, 94.350 °E (trk 256°); 5 s +60: 33.554 °S, 94.424 °E (trk 235°); 5 s −60: 33.456 °S, 95.997 °E (trk 109°) | | |

Contact states (A1): ground speed 179–209 m/s, descent rate 8.7–44 m/s, after a tail of 962–5140 m. Assumptions on
every row: PINNED_RISE drag beyond its declared Mach 0.89 criterion; prescribed roll-out (5/10/15 s) from the saved
bank; saved C_L held; zero thrust; **the prescribed law held unchanged after APU fuel exhaustion** (00:24:21–00:24:26
UTC in all 68 — flagged per path as an additional unresolved control hypothesis); handoff at the weather-floor exit
(00:25:41–00:26:46 UTC); surface datum = the endpoint's native model-surface height held spatially constant; the
tail/suffixes discard lift, drag, the control law, wind coupling and Coriolis (A2 keeps constant effective gravity).

### Q3 — Did extending the horizon materially change the two-cluster picture?

**The two-cluster structure survives, but the geography changes materially.** The cluster identity of every path is
preserved (C190 contacts and C191/C192 contacts never mix; their contact centroids — 33.04 °S 95.55 °E and 33.45 °S
94.42 °E — are 114.6 km apart). What changes: (i) the conditional surface locations move **63.8–82.1 km (median
66.2 km)** from the original Tier A projections computed at the Mach 0.89 states, because the paths glide 68.4–85.9 km
beyond Mach 0.89 over 350–414 s before reaching the floor; (ii) each cluster's contact set splits into two
bank-direction lobes (left-bank tracks 100–109°, right-bank 235–256°), so a compact per-cluster zone becomes a pair
of small, widely separated boxes. Within each history×bank×law group the contacts span only a few km.

### Q4 — Effects of history, bank, drag, roll-out duration and projection method

- **Drag formulation decides eligibility entirely**: no PART3_RISE arm reached 00:21:37 in Tier B, so every continued
  path is PINNED_RISE. Neither formulation is validated above Mach 0.89 and neither is preferred; the catalogue
  cannot say the aircraft travelled farther because one surrogate permits it.
- **Bank direction decides the glide direction**: left-bank survivors glide ~E–ESE, right-bank ~WSW; the lobes of one
  cluster are ~75–150 km apart — the largest single geographic effect.
- **History decides which left-bank arms glide**: only C190 left-bank arms survive the first Mach trough (margins
  0.0001–0.0008, the 16 `MARGINAL_SMALL_MACH_MARGIN` rows); all C191/C192 left-bank arms stop at the usable-lift
  limit. The eastern (left-bank) lobes therefore rest on margins smaller than the measured roll-out-duration effect
  (~0.003) and are not robust.
- **Roll-out duration** shifts contacts by kilometres along/across the lobe (15 s +60 lies 13–14 km north of the
  10 s +60 box; 5 s +60 lies ~12 km south) without changing the lobe structure.
- **Response delay** moves contacts only within a lobe (hundreds of metres to a few km across delays 0–420 s).
- **Projection method (A1/A2/A3)** is the smallest effect: within-path scenario spread 278 m–3.9 km (median 375 m),
  small against every other factor. The handoff state, not the suffix choice, controls the location.

### Q5 — Which cases remain censored, and what would be needed to continue them?

- **332 usable-lift stops** (all remaining Tier B nominal arms and 5 rollout-duration arms): continuing them needs
  validated aerodynamic evidence above the Mach 0.89 criterion (lift/buffet behaviour at the model-support limit) or
  an established control response that avoids the limit. They are preserved with exact stop states in
  `AIRBORNE_STOPS.csv`; a model-support stop is not stall or breakup.
- **68 weather-floor exits**: carrying these to a propagated contact needs weather below the lowest ERA5 level —
  the strict configuration deliberately excludes near-surface extrapolation — plus a model validated in ground
  effect/low altitude. The floor-exit states are retained in full; the analytic tails are the labelled substitute.
- **24 command-alternative states**: not continued by design (exploratory group); a decision to promote them would
  require the same freeze-and-gate treatment as the nominals.
- The **16 marginal C190 left-bank arms** are continued but flagged: their presence in the catalogue depends on
  Mach margins an order of magnitude below the roll-out-duration sensitivity.

### Q6 — Validation: what passed, failed, was not run

Everything planned was run; nothing failed; nothing was skipped at a ceiling.

| check | result |
|---|---|
| Control gate (8 accepted pair arms re-run at 00:21:37) | **8/8 reproduced bitwise** (same event, same final time, final 11-state identical), evaluated 2026-11-10T04:19:23Z before any production charge |
| Published-overlap continuity (68 productions vs published trajectories over [Mach 0.89, 00:21:37]) | **68/68 met**; max position difference 5.09×10⁻⁶ m, i.e. the horizon extension is numerically the same flight |
| Half-step checks (10 preselected, HALF_STEP_TIGHT) | **10/10 met** (same event; max event-time diff ≤1.4×10⁻⁵ s; max position 2.14×10⁻² m vs 1 m criterion) |
| Join checks (upstream chain 00:19:37 → Mach 0.89, 68 paths × 3 joins) | **204/204 bitwise** (Δt = 0, Δstate = 0) |
| Starting-state checks (66 distinct Mach 0.89 states) | 66/66 exact copy + manifest SHA match |
| Offline tests | 13/13 before freeze and 13/13 re-run after the run (`OFFLINE_TESTS.log`) |
| Not run | none (`not_run_ceiling` empty; recovery attempts 0) |

---

## 1  Register (`REGISTER.csv`, 424 rows)

392 Tier B nominal arms (327 `CL_MODEL_SUPPORT`, 65 horizon) + 8 rollout-duration distinct arms (the four 10 s rows
are recorded as duplicate links to the pair arms, not new candidates) + 24 command alternatives (separate exploratory
group). Each row carries history, primary designation, bank, delay, law, roll duration, drag arm,
electrical-readiness status, first event, source file/label/commit, applicability limits, the marginal flag (16
rows) and the continuation link (68 rows continued). Controls and half-steps are numerical checks, not candidates.

## 2  Continuation physics (why every path ends at the weather floor)

Each continued arm is a single propagation from its exact saved Mach 0.89 solver state with the fixed end moved from
00:21:37 to 00:29:37 UTC (+480 s); the roll-command epoch is unchanged, so no second roll-out occurs (tested). The
phugoid that follows the drag-rise deceleration damps over about four cycles into a quasi-steady descending glide.
Sampled Mach beyond 00:21:37 peaks at only 0.814–0.828 (margin to the 0.9718 crossing ≥ 0.1435), so the usable-lift
limit is never re-approached: **Tier B's first-trough outcome fully determines which arms glide on.** APU fuel is
exhausted at 00:24:21–00:24:26 UTC in all 68 (recorded event; integration continues under the held law, flagged).
All 68 exit the weather table's lowest level (187–200 m) descending at 8.9–44 m/s, ground speed 179–209 m/s, Mach
0.54–0.61, between 00:25:41 and 00:26:46 UTC — 00:29:37 is never reached airborne.

## 3  Surface catalogue and scenarios

`SURFACE_OUTCOMES.csv` (204 rows) records, per path and scenario, the handoff state, datum, assumptions, discarded
forces, tail duration/travel and contact state. A1 (constant saved ground velocity) is simultaneously the directive's
optional analytic tail — it is labelled `ANALYTIC_TAIL_CONSTANT_GROUND_VELOCITY` and never presented as propagated
contact. A2 (ballistic, constant effective gravity) and A3 (constant ground-track rate, rate fitted over the final
1.0 s of retained history, ≥3 samples — satisfied on all 68) are `PROJECTED_INTERSECTION`. The original Mach 0.89
Tier A projections are retained in `SCENARIO_COMPARISON.csv` for the displacement figures in Q3. No claim is made
that the aircraft must lie between or within the scenarios.

## 4  Path segments and geography

`PATH_SEGMENTS.csv` (408 rows) assembles each continued path from 00:19:37: S1–S3 SAVED_MODELLED_FLIGHT (post-burst,
to drag-rise onset, to Mach 0.89; sources and joins verified bitwise), S4 HIGH_SPEED_SURROGATE_CONTINUATION (this
run), S5 ANALYTIC_SUFFIX. All 68 paths carry `COMPLETE_FROM_0019_37`. `GEOGRAPHIC_EXPORT.geojson` and the maps
(`MAP_ROUTES_OVERVIEW/‥_C190/‥_C191_C192.png`, `PROFILES_HEIGHT_MACH.png`, markers in `PLOTTED_STATES.csv`) show the
whole routes, the terminal lobes by history, and the altitude/Mach histories with the APU-exhaustion band and the
floor. Search-coverage statements are limited to the verified overlay fields of `97316ae`; no location is called
searched or cleared from an outline, review circle or unavailable raster.

## 5  Execution accounting

- Attempts: **86 of 90 ceiling** — 8 controls + 68 productions + 10 half-steps + 0 recovery (150 allowed).
- Propagation wall: **442.51 s of 600 s**; every charge preceded the launch; `not_run_ceiling` empty.
- Analysis wall: 30.6 s (`analyze_ptsc.py`) + 3.8 s (`maps_ptsc.py`).
- Pointwise weather evaluations: 112,025. New upstream flight/fuel/satellite/drift fitting: **0**. Tuning toward any
  search location: **none** (no parameter was chosen with reference to any geographic outcome).

## 6  Deviations from the frozen method

1. `analyze_ptsc.py` and `maps_ptsc.py` (analysis and plotting only) were written after the run; the frozen files
   (`METHOD.md`, `SOURCE_MANIFEST.json`, `RUN_PLAN.csv`, `ptsc_common.py`, `ptsc_runner.py`, `test_ptsc.py`) were not
   edited after the freeze commit.
2. A1 serves as both the Tier A constant-ground-velocity scenario and the directive's optional analytic tail — one
   computation, labelled as the tail; this was frozen in METHOD §4 and is restated here for clarity.

## 7  Readings NOT supported by this catalogue

- That any specific coordinate is the aircraft's location, or that the aircraft reached the surface along any
  catalogued path: every surface row is a hybrid (modelled prefix + kinematic suffix) under an unvalidated surrogate.
- That the aircraft must lie between or within the A1/A2/A3 scenarios, or inside the per-group extent boxes: extents
  are sampled-case extents under sampled delays and durations, not bounds.
- That the eastern (left-bank) lobes are as credible as the right-bank lobes: they rest on Mach margins smaller than
  the measured roll-out-duration effect.
- That the glide continued after APU fuel exhaustion: the held-law assumption from 00:24:2x onward is an unresolved
  control hypothesis, flagged on every row it affects.
- That a `CL_MODEL_SUPPORT` stop is stall or breakup, or that APU exhaustion is impact: both are model-domain
  markers, not physical events.
- Any search-coverage conclusion beyond the verified overlay fields.

## 8  Qualifications (carried on every output)

Conditional intact-airframe calculation; pinned Poll–Schumann surrogate beyond its declared Mach 0.89 criterion (no
aerodynamic validation above it; neither drag formulation validated or preferred); zero thrust; saved C_L held;
prescribed roll-out hypothesis; λ_ff = 1.005; strict EXTENDED ERA5 (no near-surface extrapolation, no vertical wind);
no structural criterion; aircraft, control-system, installed-antenna and APU-feed applicability UNRESOLVED.
