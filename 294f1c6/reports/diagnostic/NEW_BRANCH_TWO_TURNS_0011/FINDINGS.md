# Two climbed branches through the two turn stages to 00:11 — findings

Method frozen at `08c0c5c` before any flight computation in this stage. The turn offsets and second-turn time are
fitted to the 20:41, 21:41 and 00:11 timing measurements, as in the published stages, so agreement with those three
arcs is by construction. Nothing after 00:11:00 is computed.

## Answer

**Both climbed branches match the later arcs, and at 00:11 they are in the same places as the published histories
flying the same speed schedule.** The expectation stated after the climb test is confirmed as far as 00:11.

| Set | Latitude at 00:11 | Longitude at 00:11 | Centred BFO residual 20:41 / 21:41 / 00:11 (Hz) | Fuel at 00:11 | Second turn start (s after 19:41:03), offset |
|---|---|---|---|---|---|
| Published, hold 0.67 | 30.66-31.39 S | 95.83-96.54 E | -5.4 to -4.9 / -4.3 to -3.7 / +2.9 to +4.0 | 1,612-1,627 kg | 5,399-5,891, -12.4 to -10.2 deg |
| **New, descent then climb at 20:41, hold 0.67** | **30.58-31.76 S** | **95.45-96.62 E** | -4.5 to -4.2 / -4.6 to -3.7 / +2.4 to +4.1 | 401-433 kg | 5,446-5,658, -12.0 to -11.2 deg |
| Published, 0.67 to 0.70 | 31.98-32.67 S | 94.46-95.22 E | -3.9 to -3.4 / -3.1 to -2.5 / +1.6 to +2.6 | 675-687 kg | 5,366-6,023, -9.3 to -7.2 deg |
| **New, level then climb at 19:41, 0.67 to 0.70** | **31.64-32.76 S** | **94.36-95.57 E** | -3.9 to -3.2 / -3.2 to -2.2 / +1.5 to +3.1 | 383-408 kg | 5,486-5,774, -8.7 to -8.0 deg |
| Published, 0.75 to 0.67 (the six carried to the end) | 31.88-32.23 S | 94.95-95.32 E | -6.0 to -5.7 / -5.0 to -4.7 / +1.8 to +2.2 | 743-749 kg | 5,318-5,677, -13.5 to -11.5 deg |

1. **All 12 arrivals are solved.** The 21:41 and 00:11 timing residuals are within 1 us in every case and the 20:41
   residual within 0.12 us (four first-turn refinements stopped at 0.11-0.12 us, just outside the 0.1 us tolerance,
   after the two refinements the procedure allows). 205 flights in all; every final flight is accepted by the
   performance and fuel rules to 00:11.
2. **Each new flight is 4 to 36 km from a published two-turn history at 00:11.** The new ranges are a little wider
   than the published ones because the new parents span a wider range of turn times and turn courses before 18:42.
3. **The fitted turns are the published turns**: first-turn offsets of -4.9 to -12.9 deg and second turns starting
   about 21:11-21:17 with offsets inside the published ranges.
4. **The frequency residuals, which were not fitted, are in the published ranges** at all three epochs.
5. **Fuel at 00:11 is 383-433 kg**, about four minutes of flight, against 675-1,627 kg for the published histories
   on the same schedules. Extrapolated at the consumption between 21:41 and 00:11, fuel exhaustion falls about four
   minutes before the 00:19:29 log-on. That is an estimate past the end of the computation.

## What this means

A flight that leaves the handoff level or descending instead of climbing, turns south at a different time on a
different course, climbs later and holds a different speed from the published six ends up, after fitting the same
two turns, on the same part of the 00:11 arc as published histories of the same speed schedule. The position on the
late arcs is governed by the speed schedule and the two later turns, not by the first hour.

Two consequences:

- **The early-flight non-uniqueness found by the closure tests does not move the late-flight geography.** That part
  of the published result is robust to it.
- **The speed schedule is what spreads the positions, and the fuel no longer selects one schedule.** With the climb
  time free, "hold 0.67" becomes as admissible as the published "0.75 to 0.67", and it sits about one degree of
  latitude to the north-east at 00:11 (30.6-31.8 S against 31.9-32.2 S). The published terminal maps cover the
  0.75-to-0.67 family and, since the closure tests, the 0.67-to-0.70 family; they do not cover a hold-0.67 family.
  If its last 8.6 minutes resemble those of the mapped families, its final-transmission positions would extend the
  stretch of arc to roughly 31.5 S. That figure is an estimate, not a computed result.

## Checks

- Gate: two published one-turn flights and two published two-turn flights reproduced exactly with the climb wrapper
  installed and inactive.
- 12 of 12 arrivals completed; none failed. `analyze_tt.py` was written after the freeze (analysis only).
- Not carried over from the published runners: boundary-audit records and half-step checks.

## Limits

Two declared branches, one first-leg course and Mach target, one climb rate and target height; the 22:41 observation
remains sealed; nothing after 00:11 (fuel exhaustion, final transmissions, descent) is computed for these branches.
