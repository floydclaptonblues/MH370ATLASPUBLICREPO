# Speed schedules from the new 19:41 arrivals to 00:11 — findings

Method frozen at `23840c9` before any flight computation in this stage. Conditional on the published downstream
construction: great circle on the arrival bearing, pressure held at the arrival pressure, Mach changed to the target
by 20:41 and then held, fuel-flow multiplier 1.0. No turn after 19:41 is included, so no 7th-arc position results.

## Answer

**Under the published family of speed schedules, the new lower-altitude branches do not have the fuel to reach the
final transmissions.** They burn about 5,800-6,300 kg per hour against about 5,540-5,640 kg per hour for the published
histories at 8,938 m.

| Schedule from 19:41 | Published (8,938 m) | New, level (8,231 m) | New, after descent (7,546 m) |
|---|---|---|---|
| Hold Mach 0.67 | flies to 00:11 with 1,622-1,628 kg | flies to 00:11 with **179-195 kg** | fuel exhausted **23:56:10-23:56:19** |
| 0.67 to 0.70 | flies to 00:11 with 673-681 kg | fuel exhausted 00:01:18-00:01:29 | fuel exhausted 23:44:27-23:44:37 |
| 0.75 arrival, to 0.67 | flies to 00:11 with 743-747 kg | fuel exhausted 00:01:37-00:01:39 | fuel exhausted 23:43:46-23:43:47 |
| 0.67 to 0.75 | fuel exhausted 23:59:28-23:59:33 | 23:42:19-23:42:29 | 23:25:33-23:25:45 |
| faster targets | fuel exhausted 23:05-23:39 | 15-17 minutes earlier than published | 31-33 minutes earlier, or stopped at the Mach limit (target 0.86) |

1. **6 of 108 schedules reach 00:11**, all of them the level branch holding Mach 0.67. 93 run out of fuel before
   00:11 and 9 (target 0.86 at the lowest height) stop at the model's Mach limit.
2. **The one surviving combination runs out of fuel too early for the published timing.** With 179-195 kg at 00:11
   and a consumption near 5,800 kg per hour it has about two minutes of fuel left, which puts fuel exhaustion near
   00:13, about six and a half minutes before the 00:19:29 log-on. The published histories were selected with fuel
   exhaustion about two minutes before the log-on. The two-minute figure here is an extrapolation of the consumption
   rate, not a computed event.
3. **The three schedules that were carried to the end in the published work all fail for both new branches**, except
   "hold 0.67" on the level branch as described.
4. **The timing residuals at 20:41, 21:41 and 00:11 span the same ranges as the published ones** (for hold 0.67 at
   00:11: 2,674-4,074 us new level, 3,053-3,908 us published). They are large in both because this stage has no
   turns after 19:41; the published work removed them with two small turns in later stages.
5. **Nothing is introduced at the handoff between the two models**: the downstream 19:41 timing residual equals the
   upstream one to within 1 us for all 18 arrivals.

## What this means

The early satellite measurements (18:25 to 19:41) did not separate the published climbing branch from the level and
descending ones. **Fuel endurance does.** In this model an aircraft that stays at 8,200 m or below after 18:42 cannot
remain airborne until the final transmissions on any schedule at Mach 0.67 or faster, or does so with a margin that
puts fuel exhaustion several minutes too early. The published branch, which climbs to about 8,900 m, can.

That restores some standing to the published histories: the alternatives found by the closure tests are, as flown,
excluded by a physical constraint and not by a choice of the analyst. It does not close the question, because three
ways out were not tested:

- **a climb after 19:41** (pressure is held at the arrival value throughout here);
- **a speed below Mach 0.67**, which burns less; the schedule grid stops at 0.67 and the performance model has no
  support below 0.65;
- **first legs between the published climb and level flight** (slower climbs), which could not be constructed in the
  18:28 edge extension.

Any branch that does have the endurance must spend most of the flight near the published height, and the 19:41 stage
showed such branches arriving at nearly the same position. The untested branches most likely to survive are therefore
the ones most like the published histories.

## Checks

- Gate: four published schedules reproduced exactly (labels, predictions and fuel at every epoch, exhaustion time).
- 18 of 18 arrivals accepted, each with a 19:41 timing residual within 0.3 us of zero; 108 of 108 schedules computed.
- Deviation: the 15-minute fuel trace intended for each record was not captured (the filter matched only the starting
  time), so consumption rates are taken from the fuel at the observation epochs. `analyze_sched.py` was written
  after the freeze (analysis only).
