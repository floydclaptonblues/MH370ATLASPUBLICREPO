# Coverage audit of the six-history reconstruction

Date: 2026-11-10. Read-only: built from the committed case manifests, methods and findings of each stage.
**No flight, weather or satellite calculation was run.** The table is `COVERAGE.csv` (23 rows).

## Question

Did the campaign simulate every feasible flight? **No.** It swept a declared grid stage by stage and kept what
satisfied each stage's conditions. This audit records, for every dimension, what was swept, where the retained
flights sit in that range, and what was held at a single value.

## Result

| Position of the retained flights | Rows | Meaning |
|---|---:|---|
| Closed | 4 | Retained values lie inside the swept range with rejected values on both sides, at the stated step. |
| Edge, selected, coarse or not continued | 13 | The envelope is not shown to end where the sweep ended. |
| Fixed or assumed | 6 | One value only; never varied. |

**Closed:** course after 18:42 (1 deg), first-turn course change within left turns, second-turn course change,
terminal onset delay (1 s; 102-115 s compatible inside 90-135 s).

**Retained at an edge of the swept range:** pressure target (238 hPa, top), climb parameter (150 ft/min, bottom),
early Mach target (0.65-0.67, bottom of 0.65-0.80), turn-south start (480 s, bottom), Mach after 18:42 and in the
later schedule (0.67, bottom), fuel-flow multiplier (1.005, top).

**Never varied:** the 18:22:12 handoff state (so the turn near Penang), the 18:42:12 intervention time, the
first-turn timing, turn durations, the 60-degree bank magnitude, the lift law, the 60 + 60 s APU and terminal
readiness interval.

## A correction this audit forces

The six histories were **selected on fuel-exhaustion timing**. `TWO_TURN_FUEL_FLOW_SENSITIVITY` shows that at the
uncalibrated baseline (multiplier 1.0) the Mach 0.75-to-0.67 histories exhaust fuel 113-118 s too late for the
00:19:29 log-on under a 60 + 60 s readiness interval; at 1.005 they fall -0.2 to +4.8 s from it. The terminal-onset
method then took "the six saved lambda_ff = 1.005 fuel-event states" and states it "was designed after inspecting
the preceding results" and that the multiplier "is a diagnostic scenario, and its independent calibration is
unresolved".

So the agreement between the modelled fuel exhaustion (00:17:28.8-00:17:33.8) and the log-on is a **condition the
six histories were chosen to meet**, not a check they passed. A statement published on the Atlas on 10 November
that the model "was given no information about that timing" was wrong and is withdrawn (Atlas commit following
this audit). The remaining 18 of 24 candidates were excluded at this step by that timing condition, not by their
satellite residuals; under a 90 + 90 s interval the 0.67-to-0.70 histories would have met it instead.

## What closure would take

1. Extend each edge dimension until rejected values appear beyond the retained ones: pressure above 238 hPa, climb
   below 150 ft/min, Mach targets below 0.65 and 0.67, turn-south start before 480 s, multiplier above 1.005.
2. Vary the single-valued dimensions, starting with the handoff state and the turn near Penang (the planned
   location-unconstrained reconstruction), then the intervention and first-turn timings.
3. Carry the 18 excluded candidates through the terminal stage under each declared readiness interval, so the
   terminal geography is reported per assumption instead of for one.
4. Refine the 10-degree turn-south course grid inside 170-190 degrees.
5. Decide how the 332 lift-boundary stops are to be continued, or report them as open.

Each is a frozen-method run on the execution machine. Until they are done, "the envelope" means the envelope of
this grid under these selections.

## Limits of this audit

Built from manifests and the headline findings of each stage; rejection reasons for individual cases were not
re-derived. The first-leg course (swept 180-360 degrees at 1 degree) was not checked for position. Earlier model
generations are out of scope.
