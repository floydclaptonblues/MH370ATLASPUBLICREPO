# A climb after 19:41 for the new lower-altitude branches — findings

Method frozen at `791e111` before any flight computation in this stage. Conditional on the declared climb (to
331.7 hPa at a mean 300 ft/min, starting 19:41, 20:41 or 21:41) and the published downstream construction with
fuel-flow multiplier 1.0. No turn after 19:41 is included, so no 7th-arc position results.

## Answer

**With a climb to the published height, the new branches have the endurance, and the time of the climb sets when
the fuel runs out.** The fuel constraint therefore does not single out the published histories: it requires a climb
at some point, but leaves its timing free, and that timing trades directly against the fuel-exhaustion time.

Fuel at 00:11 (kg), or fuel-exhaustion time:

| Schedule | Published | Level branch, no climb | Level, climb 19:41 | Level, climb 20:41 | Level, climb 21:41 | Descent branch, no climb | Descent, climb 19:41 | Descent, climb 20:41 | Descent, climb 21:41 |
|---|---|---|---|---|---|---|---|---|---|
| Hold Mach 0.67 | 1,622-1,628 | 179-195 | 1,334-1,350 | 1,080-1,097 | 812-829 | out 23:56 | 952-972 | 411-431 | out 00:09 |
| 0.67 to 0.70 | 673-681 | out 00:01 | 383-402 | 106-126 | out 00:09 | out 23:44 | 10-22 (3 of 6); out 00:11 (3) | out 00:05 | out 23:57 |
| 0.67 to 0.75 | out 23:59 | out 23:42 | out 23:57 | out 23:53 | out 23:50 | out 23:25 | out 23:53 | out 23:46 | out 23:38 |

1. **45 of 108 flights reach 00:11**; the other 63 run out of fuel first. None is stopped by the performance rules:
   the climb is within the available thrust in every case.
2. **After the climb the consumption equals the published one** (about 5,520-5,560 kg per hour holding Mach 0.67,
   about 5,760 at 0.70; published 5,534 and 5,765). The fuel deficit that remains is what was burned at the lower
   height before the climb, plus the climb.
3. **Estimated fuel-exhaustion time relative to the 00:19:29 log-on**, from the fuel at 00:11 and the consumption
   between 21:41 and 00:11 (an extrapolation; the same estimate gives 84 s for a published 0.67-to-0.70 history whose
   computed value is 64-74 s):

   | Flight | Fuel exhaustion before the log-on |
   |---|---|
   | Published, 0.67 to 0.70 | 64-74 s (computed) |
   | Level branch, climb 19:41, 0.67 to 0.70 | about 257-270 s |
   | Descent branch, climb 20:41, hold 0.67 | about 228-241 s |
   | Level branch, climb 21:41, hold 0.67 | about 17-28 s **after** the log-on |
   | Descent branch, climb 19:41, hold 0.67 | about 111-125 s after |
   | Level branch, climb 19:41, hold 0.67 | about 6 minutes after |

   The published work treated about 120 s (or 180 s) before the log-on as the electrically consistent interval.
   Flights on either side of that interval exist for both branches, and the climb time moves the result
   continuously between them (for the descent branch holding 0.67: from about 2 minutes after the log-on with a climb
   at 19:41 to about 4 minutes before it with a climb at 20:41). No climb time was fitted; the three tested times are
   the declared ones.
4. **Timing residuals at 00:11 span the same ranges as the published ones** for the same schedule (hold 0.67:
   2,645-4,185 us against 3,053-3,908; 0.67 to 0.70: 2,244-3,837 against 2,668-3,548), and the climb changes them by
   less than about 250 us.
5. **Heights after the climb match the published level**: 8,931-8,944 m at 21:41 and 8,852-8,902 m at 00:11.

## What this changes

The previous stage showed that the lower branches cannot stay airborne if they stay low. This stage shows that a
climb, which is an ordinary manoeuvre, removes that obstacle, and that the unmeasured time of the climb is one more
quantity that can absorb the fuel-timing condition, alongside the fuel-flow multiplier and the start-up interval
identified earlier. The published histories are thus not the only branch that fits the measurements and the fuel.

What the surviving alternatives have in common with the published histories is more informative than what differs:
they fly at the same height for most of the flight, on the same family of speed schedules (hold 0.67, or 0.67 to
0.70), from nearly the same position at 19:41. Position along the 7th arc is set mainly by the speed schedule and the
later turns. The expectation, **not computed here**, is that these alternatives end in the same stretch of the arc
as the speed families already mapped (about 32.8-34.1 S), and not at a distant latitude. Confirming that needs the
two later turn stages and the terminal stage for a climbed branch.

## Checks

- Gate: with the wrapper installed and no climb requested, four published schedules reproduced exactly.
- 108 of 108 flights computed; none failed. `analyze_climb.py` was written after the freeze (analysis only).

## Limits

One climb rate, one target height, three start times; speeds below Mach 0.67 and slower first-leg climbs remain
untested; the fuel-exhaustion times in item 3 are extrapolations past 00:11, not computed events.
