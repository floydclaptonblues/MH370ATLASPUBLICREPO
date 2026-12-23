# Handoff variation at 18:28 — findings

Method frozen at `2db91ab` before any flight computation. First stage only: nothing is carried beyond 420 s.

## Answer

**The first leg does not depend on the inherited 18:22:12 state being right.** 21 of the 27 alternative starting
states admit a first leg that satisfies the 18:25 and 18:28 components, and 18 admit one that also passes the resource
rules. What the starting state changes is the course that works.

| What was changed at 18:22:12 | Starting states | With a compatible first leg | With an accepted first leg | Compatible courses |
|---|---:|---:|---:|---|
| Nothing (control) | 1 | 1 | 1 | 311-314 deg |
| Rates of change set to zero | 1 | 1 | 1 | 311-314 deg |
| Track, Mach or altitude | 17 | 17 | 14 | 301-318 deg |
| Position moved 5 NM north or south | 2 | 2 | 2 | 309-314 deg |
| Position moved 5 NM east, west or diagonally | 6 | 0 | 0 | none in 280-330 deg |

1. **Track, Mach and altitude at 18:22:12 are not constrained by the 18:25-18:28 data.** Every combination tested
   (track 270 or 296 deg; Mach 0.887, 0.84, 0.80; about FL270, FL300, FL340) has compatible first legs. A slower start
   moves the compatible course toward 302-310 deg; a higher start widens it to as much as 311-318 deg.
2. **The resource rules reject most high-altitude starts** (lift margin) when the Mach target is 0.67: at FL300 and
   FL340 only the cases with target 0.78 are accepted (1 to 3 per starting state; none for three of the starts at Mach 0.887
   starts).
3. **East-west position is constrained.** A 5 NM shift east, west or diagonally leaves no compatible first leg within
   courses 280-330 deg (closest worst-component ratio 1.02-1.15). A 5 NM shift north or south does not matter. This is
   the timing measurements fixing the distance from the satellite, as expected.
4. The inherited rates of change make no difference to the verdict.

180 compatible and 63 accepted cases in all. The control (inherited state) reproduces the earlier runs exactly on all
62 shared cases.

## What this means for a different turn near Penang

A different turn near Penang would deliver a different track, speed and altitude at 18:22:12. Within the range tested,
such states still pass the first-leg test, so the satellite data up to 18:28 do not select the inherited one. Position
is the exception along the east-west direction. None of these alternative starts has been carried to 18:39 or beyond,
so nothing can be said yet about where they lead.

## Checks and limits

- Gate: the saved retained case reproduced exactly. 5,508 of 5,508 computed; none failed; none skipped.
- Courses outside 280-330 deg, position offsets other than 5 NM, combined position-and-kinematic changes, and a
  different handoff time were not tested. `analyze_hv.py` was written after the freeze (analysis only).
