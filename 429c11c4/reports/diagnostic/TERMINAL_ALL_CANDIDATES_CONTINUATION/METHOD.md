# Continuation of the newly compatible terminal responses beyond 00:19:37 UTC — prospective method

Frozen with `tcc_common.py`, `tcc_runner.py`, `test_tcc.py`, `CASE_MANIFEST.csv/.json` before any propagation.

## Question

The all-candidates onset map (`TERMINAL_ALL_CANDIDATES_ONSET`, `7c4e80f`) found 282 responses of the 0.67-to-0.70
speed family that reproduce the final two transmissions (138 at fuel-flow multiplier 1.000, 144 at 1.005). Where does
each go after 00:19:37 UTC, and which event ends the supported calculation?

## Existing work checked

No branch or ledger continues any 0.67-to-0.70 response beyond 00:19:37. The published chain for the 98 responses of
the 0.75-to-0.67 family is reused without change to physics, events or numerics.

## Population

All 282 compatible responses of that family (any of the four compatibility flags), listed in `CASE_MANIFEST.csv`.
The 96 compatible responses of the 0.75-to-0.67 family on the new onset grid are not rerun: the published catalogue
covers that family.

## Calculation

Each response is carried through the four published stages by their own drivers, each restarting from the exact
event-root state of the stage before:

1. `pc_common.continue_supported`, 00:19:37 to the operating-speed stop;
2. `dr_common.continue_to_onset`, to drag-rise onset;
3. `cmp_common.continue_arm` (pinned drag-rise term), to Mach 0.89;
4. `ptsc_common.continue_path` from that Mach 0.89 state, for two bank laws (60 deg bank held; roll to wings level
   over 10 s) and two drag-rise formulations (pinned; Part 3), to the first event or 00:29:37 UTC.

As in the published catalogue, all four stage-4 arms start from the pinned-formulation Mach 0.89 state. Zero thrust,
prescribed lift-and-bank law, strict ERA5 weather, intact airframe, law held after APU fuel exhaustion: the same
unresolved assumptions as the published catalogue, and beyond Mach 0.89 the aerodynamics are unvalidated. A response
whose stage ends in any other event than the expected one is kept with that event and not forced onward.

Declared differences from the published catalogue: stage 4 is one propagation to 00:29:37 for every arm (published:
00:21:37 for all, then extension of those still airborne); the 5 s and 15 s roll-out durations and the Tier A
kinematic projections to the surface are not run; stage-4 trajectories are retained at 1 s.

## Gate (before any production)

The full chain is run for the published pair (C191 J2, bank -60 and +60, delay 106 s) from the published 00:19:37
records. Required, bitwise on the 11-component state and exact on time: the end of stages 1, 2 and 3 against the
published records; the four arms at end 00:21:37 against the Tier B records; the four arms at end 00:29:37 against
the published catalogue record where one exists, otherwise against the Tier B record (an arm that stopped before
00:21:37 must not change with the longer end).

## Numerical check

Twelve responses (earliest onset in each multiplier x bank sign x turn-south-start group): stages 1-3 repeated at
half step with tight tolerances and compared at the Mach 0.89 state; the roll-out, pinned-formulation arm repeated at
half step from the nominal Mach 0.89 state. Criteria: same event, event time within 0.01 s, position within 1 m,
velocity within 0.01 m/s. Misses are reported, not hidden.

## Ceilings

2 control chains, 282 production chains, 12 half-step chains, 2 h of propagation wall time. No upstream flight, fuel
or satellite calculation is rerun.

## Reporting

Counts by ending event, multiplier, bank law and drag formulation; positions of the last computed states; comparison
with the published catalogue. Every position is a conditional model state, not a located aircraft.
