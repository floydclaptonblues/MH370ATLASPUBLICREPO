# Fuel exhaustion, final transmissions and descent for the climbed two-turn flights — findings

Method frozen at `ad90cc8`, corrected at `d134689` before any production flight (see the method's correction note).
Conditional on the declared climb, the fitted turns, fuel-flow multiplier 1.0 and the prescribed terminal response.
Nothing here is a located aircraft.

## Answer

**All 12 climbed flights reproduce the two final transmissions, and the hold-0.67 schedule extends the stretch of
the 7th arc north-east to 31.5 S.** The estimate given after the two-turn stage ("roughly 31.5 S") is now a computed
result.

| | Hold Mach 0.67 (descent, climb 20:41) | 0.67 to 0.70 (level, climb 19:41) |
|---|---|---|
| Fuel exhaustion | 00:15:28-00:15:50 UTC | 00:15:04-00:15:22 UTC |
| ... before the 00:19:29 log-on | 219-241 s | 247-265 s |
| Flights with a compatible terminal response | 6 of 6 | 6 of 6 |
| Compatible responses (of 828 run per branch) | 93 | 92 |
| Response begins | 14 to 6 s before the log-on | 14 to 7 s before |
| Position at 00:19:37 | **31.51-32.68 S, 95.60-96.83 E** | 32.59-33.71 S, 94.45-95.72 E |
| Height at 00:19:37 | 5.8-6.6 km | 5.6-6.3 km |
| Glides to the weather floor (of 4 arms per response) | 139 of 372 | 138 of 368 |
| Last computed states of the glides | 31.49-32.82 S, 95.03-97.55 E | 32.63-33.85 S, 93.89-96.31 E |
| Glide ends | 00:24:17-00:25:28 | 00:23:01-00:24:17 |

1. **The terminal response window is the same as for every other family examined**: the lift-and-bank response must
   begin 14 to 6 s before the log-on. No compatible window touches the edge of the onset grid.
2. **An unpowered interval of about four minutes before the log-on does not prevent a match.** The published
   histories had 64-182 s. During that interval the aircraft holds the inherited lift and bank and loses height:
   it is at 5.6-6.6 km at 00:19:37 against 6.3-7.8 km for the earlier families. Runs that stop at the model's
   operating speed limit (1,059 of 1,656) are those whose response begins more than about 15 s before the log-on: the
   response itself accelerates the aircraft past that limit before 00:19:37. That is the edge of the validated range
   of the model, as in the published onset maps, not a satellite rejection.
3. **Continuation beyond 00:19:37 follows the published pattern.** Of 740 arms, 463 stop at the lift-support limit
   between 00:19:55 and 00:20:11, 1.4-2.8 km above the ellipsoid; 277 glide to the lowest level of the weather record,
   213-227 m above the model surface. Every arm that holds the 60 deg bank stops. Left-bank glides end east of their
   00:19:37 position, right-bank glides west-south-west.
4. **One difference from the published catalogue:** 92 right-bank glides occur under the Part 3 drag formulation as
   well as the pinned one. In the published catalogue and the closure-test continuation no Part 3 arm glides. The
   lower height at 00:19:37 is the likely reason (a lower peak Mach in the descent); that explanation was not tested.
5. **Numerical check:** 4 of 4 half-step repeats met (largest position difference 0.0004 m).

## The stretch of arc consistent with this model

Final-transmission positions computed so far, by speed schedule after 19:41:

| Schedule | Latitude at 00:19:37 | Source |
|---|---|---|
| Hold 0.67 (requires a climb after 19:41 timed to the fuel) | 31.51-32.68 S | this stage |
| 0.75 to 0.67 (the published six; fuel-flow multiplier 1.005) | 32.81-33.16 S | published |
| 0.67 to 0.70 (published height) | 32.95-33.65 S | closure test |
| 0.67 to 0.70 (level first leg, climb at 19:41) | 32.59-33.71 S | this stage |

Together: **about 31.5 S to 33.7 S at the final transmissions**, and 31.5 S to 34.1 S for the last computed states of
the glides (longitude 93.9-97.6 E). Along the arc that is roughly 300 km. Each schedule fits the timing measurements
by construction and the frequencies within their bounds; nothing computed here ranks one above another.

## Gates and deviations

- Step 1 gate: three published event states reproduced exactly, on the second run. The first run did not pass
  because the 00:19:29 cell boundary of the published powered continuation was missing from the runner; corrected
  and refrozen before any production flight; the failed record is kept as
  `CONTROLS_EVENTS_attempt1_not_passed.json`.
- For all 12 flights the extended run reproduces the fitted flight's predictions and fuel at 19:41, 20:41 and 21:41
  exactly.
- Step 2 gate: three onset controls identical to the earlier records; the continuation gate (bitwise) is cited with
  its code and inputs hash-checked unchanged.
- 1,656 of 1,656 onset runs and 185 of 185 continuations computed; none skipped at a ceiling.
- Two partial record files were committed while the run was writing them and were then untracked; the complete
  files are committed with these results. `analyze_term.py` was written after the freeze; its first version read
  the trajectory files in place of the continuation records and was corrected (analysis only).

## Limits

Two branches, one climb rate and height, three climb times tested of which two are carried here; fuel-flow
multiplier 1.0 only; speeds below Mach 0.67 and slower first-leg climbs untested; the 22:41 observation remains
sealed; every glide depends on a prescribed roll-out, on unvalidated aerodynamics beyond Mach 0.89 and on a control
law held after all electrical power is lost; the airframe is assumed intact.
