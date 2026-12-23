# Tier B population continuation — findings

Branch `claude/terminal-tier-b-population`. The method, manifest, plan, runner and tests were frozen at `d5ed16e`
before any propagation.

## Conditions (apply to every result)

- **What was computed.** Each of the 98 saved Mach 0.89 states was continued under four combinations: constant 60°
  bank or a 10 s roll to wings level, with either drag formulation (`PINNED_RISE` or `PART3_RISE`). The driver,
  laws, drag terms, guards and numerics are those of the accepted bank-and-drag comparison, unchanged.
- **Model status.** Conditional intact-airframe calculation. The pinned Poll–Schumann surrogate is continued beyond
  its declared Mach 0.89 criterion, where there is no aerodynamic validation evidence. Neither drag formulation is
  validated there, and the model cannot choose between them. Zero thrust; saved C_L held; λ_ff = 1.005; strict ERA5.
- **Roll-out.** A prescribed control hypothesis (peak 11.25 °/s), not an established aircraft or pilot response.
- **Lift-support stop (`CL_MODEL_SUPPORT`).** The end of the surrogate's support near Mach 0.9718. It is not an
  aircraft limit and not an impact.
- **Applicability.** No structural criterion. Aircraft, control-system, installed-antenna and APU-feed applicability
  UNRESOLVED.
- **Every end state is airborne.** No run reaches the surface. Nothing here is a wreck location.

## 1  Plain-language account

The pattern seen in the single C191_J2 pair holds across the whole population, with one difference between the two
clusters.

- **Constant bank: every identity stops at the lift-support limit.** All 196 arms (98 identities × 2 drag
  formulations) stop 7.0–9.1 s after Mach 0.89, at 3.4–3.9 km, between 00:19:55 and 00:20:05 UTC.
- **Roll-out with `PART3_RISE`: every identity stops at the lift-support limit.** All 98 arms stop after 7.4–7.9 s, at
  3.7–3.9 km.
- **Roll-out with `PINNED_RISE`: the outcome splits by bank direction and cluster.** 65 arms stay below the limit and
  are still airborne at 00:21:37; 33 reach the limit.

| Cluster | Left bank (−60°) | Right bank (+60°) |
|---|---|---|
| C190 (2 histories) | all 16 airborne at 00:21:37 | all 16 airborne at 00:21:37 |
| C191/C192 (4 histories) | all 33 stop at the lift-support limit | all 33 airborne at 00:21:37 |

Within each history and bank direction, the outcome is the same at every sampled delay. No outcome flips inside the
delay grid.

**How close the airborne arms come to the limit.** The gap between the lift-support crossing and the Mach maximum
actually reached is:

| Group | Gap (Mach) |
|---|---|
| Right bank, all six histories | 0.0033–0.0047 |
| Left bank, C190 | 0.00011–0.00079 |

The gap widens steadily with response delay, by about 0.0001 Mach per second in the C190 left-bank group.

The C190 left-bank result is therefore marginal. The rollout-duration follow-up showed that changing the roll-out from
10 s to 15 s raises the Mach maximum by about 0.003. That is several times the C190 left-bank gap. For those 16
identities, reaching the limit and staying below it are both possible within the model's untested choices. They should
not be read as a difference between the clusters.

**The arms still airborne at 00:21:37** behave like the pair's did. Each passes a Mach maximum of 0.9671–0.9717 about
10 s after Mach 0.89, pulls out at 2.5–2.7 km, climbs to 5.5–5.6 km, and is descending again through 2.2–2.7 km at the
horizon. Each has travelled 20.7–24.7 km horizontally from its Mach 0.89 state.

## 2  Results

### 2.1  First event, 392 nominal arms

| Law | Drag | Lift-support stop | Airborne at 00:21:37 | Other event |
|---|---|---:|---:|---:|
| Constant bank | `PINNED_RISE` | 98 | 0 | 0 |
| Constant bank | `PART3_RISE` | 98 | 0 | 0 |
| 10 s roll-out | `PINNED_RISE` | 33 | 65 | 0 |
| 10 s roll-out | `PART3_RISE` | 98 | 0 | 0 |
| **All** | | **327** | **65** | **0** |

No arm reached the Mach 1.00 guard, a weather-domain boundary or the model surface.

### 2.2  Roll-out with `PINNED_RISE`, by incoming history and bank direction

| History | Bank | Identities | Lift-support stop | Airborne at 00:21:37 | Gap to crossing (Mach) | End height (m) |
|---|---|---:|---:|---:|---|---|
| C190_J1 | left | 8 | 0 | 8 | 0.00011–0.00079 | 2,186–2,550 |
| C190_J1 | right | 8 | 0 | 8 | 0.00358–0.00467 | 2,169–2,657 |
| C190_J2 | left | 8 | 0 | 8 | 0.00011–0.00079 | 2,186–2,550 |
| C190_J2 | right | 8 | 0 | 8 | 0.00358–0.00467 | 2,169–2,657 |
| C191_J1 | left | 8 | 8 | 0 | not observed | 3,486–3,566 |
| C191_J1 | right | 8 | 0 | 8 | 0.00341–0.00432 | 2,222–2,713 |
| C191_J2 | left | 9 | 9 | 0 | not observed | 3,484–3,574 |
| C191_J2 | right | 9 | 0 | 9 | 0.00329–0.00432 | 2,181–2,724 |
| C192_J1 | left | 8 | 8 | 0 | not observed | 3,483–3,563 |
| C192_J1 | right | 8 | 0 | 8 | 0.00339–0.00431 | 2,178–2,639 |
| C192_J2 | left | 8 | 8 | 0 | not observed | 3,482–3,563 |
| C192_J2 | right | 8 | 0 | 8 | 0.00339–0.00431 | 2,180–2,643 |

"Not observed" means the arm stopped at the lift-support limit while Mach was still rising, so its maximum is censored.

### 2.3  Timing and distance by group

| Group | Arms | Time beyond Mach 0.89 | End height (m) | Horizontal travel | End UTC |
|---|---:|---|---|---|---|
| Constant bank, `PINNED_RISE`, lift-support stop | 98 | 8.07–9.08 s | 3,368–3,716 | 1.99–2.13 km | 00:19:56.5–00:20:05.1 |
| Constant bank, `PART3_RISE`, lift-support stop | 98 | 7.00–7.35 s | 3,718–3,923 | 1.62–1.85 km | 00:19:55.4–00:20:03.3 |
| Roll-out, `PINNED_RISE`, lift-support stop | 33 | 9.47–9.59 s | 3,482–3,574 | 2.49–2.53 km | 00:19:57.9–00:20:05.7 |
| Roll-out, `PINNED_RISE`, airborne at horizon | 65 | 100.9–108.6 s | 2,169–2,724 | 20.7–24.7 km | 00:21:37.000 |
| Roll-out, `PART3_RISE`, lift-support stop | 98 | 7.42–7.87 s | 3,672–3,892 | 1.78–2.04 km | 00:19:55.8–00:20:03.9 |

### 2.4  Where the sampled 00:21:37 states lie

| Cluster | Arms | Latitude | Longitude | Note |
|---|---:|---|---|---|
| C190 | 32 | 32.878–32.924° S | 95.235–95.762° E | right-bank arms end to the west, left-bank arms to the east |
| C191/C192 | 33 | 33.260–33.271° S | 94.825–94.873° E | right-bank arms only |

These are the extents of sampled airborne states under one control hypothesis and one drag formulation. They are not
search boundaries.

## 3  What this does and does not establish

**Established for this model and these laws:**

- The pair's pattern is general. `PART3_RISE` reaches the lift-support limit for every identity under both laws.
  Constant bank reaches it for every identity under both drag formulations.
- Under the roll-out with `PINNED_RISE`, right-bank responses stay below the limit in all six histories, with a gap of
  0.0033–0.0047 Mach.
- The sampled response delay does not change any outcome.

**Not established:**

- **Which outcome applies.** It depends on the drag formulation and the bank law, and neither is constrained by
  evidence above Mach 0.89.
- **The C190 left-bank outcome.** Its gap of 0.0001–0.0008 Mach is smaller than the effect of a 5 s change in roll-out
  duration measured earlier. Both outcomes are possible.
- **Anything about the surface.** Every run ends airborne, at 2.2–3.9 km. The 65 arms that reach 00:21:37 are still
  descending under a held-C_L model that represents no further pilot or aircraft action.
- **The aircraft's location.** The clusters are where this conditional model places its sampled states, given its
  incoming histories. The run measures the model's behaviour; it does not test the histories.

## 4  Validation and accounting

- **Starting-state checks:** all 98 passed: exact copy, manifest hash, exact recomputation of the saved quantities,
  and roll-out start equal to the saved bank and C_L.
- **Control gate: passed** (2026-11-10T03:47:57Z), before any production. All eight re-runs of the accepted pair
  reproduced the published records: same event, same final time, final state bitwise equal.
- **Half-step checks: all 12 met.** Same event in every case; event-time differences ≤ 9.3e-6 s; position ≤ 6.6 mm;
  velocity ≤ 1.1e-4 m/s. The preselected set includes the two C190 left-bank identities with the smallest gap
  (0.00011 Mach), and both kept the same outcome at the tighter settings.
- **Tests:** `test_tbp.py` 7 of 7 and `test_bdc.py` 13 of 13, at the freeze and again after the run
  (`OFFLINE_TESTS.log`).
- **Propagations:** 404 of the 408 allowed.

  | Kind | Run | Allowed |
  |---|---:|---:|
  | Controls | 8 | 8 |
  | Productions | 384 | 384 |
  | Half-step checks | 12 | 12 |
  | Recovery | 0 | 4 |

  No adapter exceptions; nothing left unrun.
- **Wall time:** propagation 266.9 s of the 600 s ceiling; analysis 16.7 s; maps 2.1 s.
- **Pointwise evaluations outside propagation:** 98 model values (starting checks) and 45,135 weather evaluations
  (Mach-extremum procedure).
- **Upstream work:** 0 flight calculations, fuel integrations, satellite predictions and observation accesses.

## 5  Deviations and notes

1. `analyze_tbp.py` and `maps_tbp.py` were written after the run. They implement METHOD.md §4 and change no
   propagated state.
2. The Mach maxima use the frozen extremum procedure of the rollout-duration follow-up (`rds_common.extrema`).
3. **Not run (unrun):**
   - roll-out durations other than 10 s for the population;
   - the four command alternatives beyond Mach 0.89;
   - any continuation past 00:21:37 or to the surface;
   - any structural or control-capability assessment;
   - a search-coverage overlay of the new end states.

## 6  Files

**Frozen at `d5ed16e`:** `METHOD.md`, `SOURCE_MANIFEST.json`, `RUN_PLAN.csv`, `tbp_common.py`, `tbp_runner.py`,
`test_tbp.py`.

**Evidence:** `raw/records.jsonl.gz`, `raw/trajectories.jsonl.gz`, `raw/ledger.jsonl`, `raw/accounting.json`,
`raw/pointwise_checks.jsonl`, `CONTROL_GATE.json`, `HALF_STEP_CHECKS.json`, `RUN_STDOUT.log`, `OFFLINE_TESTS.log`.

**Analysis:**
- `OUTCOMES.csv`: one row per arm (404), with first event, UTC, position, height, velocity and Mach maximum.
- `OUTCOME_BY_IDENTITY.csv`: one row per identity with its four outcomes.
- `OUTCOME_COUNTS.csv`, `MARGIN_BY_DELAY.csv`, `SUMMARY.json`.

**Plots:** `MAP_TIER_B_C190.png`, `MAP_TIER_B_C191_C192.png`, `MARGIN_BY_DELAY.png`; `PLOTTED_STATES.csv` (1,013
markers, each with identity, UTC, position, height and velocity).

## Appendix — readings not supported

| Reading | Why not |
|---|---|
| "The aircraft was still flying at 00:21:37" | Only under one drag formulation with a prescribed roll-out. Under the other formulation, or with the bank held, every identity leaves the model's support by 00:20:06. |
| "C190 survives a left-bank roll-out and C191/C192 does not" | The C190 left-bank gap is 0.0001–0.0008 Mach, smaller than the measured effect of roll-out duration. Both outcomes are possible for C190. |
| "The 00:21:37 positions bound the impact area" | They are airborne states at 2.2–2.7 km, 21–25 km from Mach 0.89, in a model with no further control action and no structural criterion. |
| "`PINNED_RISE` is the better formulation because it keeps runs alive" | Choosing a formulation by its outcome would tune the model toward a result. Neither is validated above Mach 0.89. |
| "The clusters show where the aircraft is" | They show where this conditional model's incoming histories place its states. This run did not test those histories. |
