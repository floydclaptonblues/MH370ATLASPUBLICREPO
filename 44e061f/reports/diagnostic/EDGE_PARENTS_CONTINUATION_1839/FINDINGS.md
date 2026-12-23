# Continuation of the new first legs to 18:39:58 — findings

Method frozen at `81459ee` before any flight computation. Conditional on the inherited 18:22:12 state and the declared
command construction. None of these histories has been tested against 19:41 or any later arc.

## Answer

**Yes. Every one of the 33 new first legs connects to 18:39:58, at every turn start and every course in the grid.**
1,466 of 1,496 histories satisfy all six components (18:25 BTO, four 18:28 components, 18:39:58 BFO) and are accepted
by the resource rules through 1,080 s. The earlier stage found three.

| First-leg profile | Parents | Histories | Six-component accepted to 1,080 s | Courses after the turn | Turn starts | Centred 18:39:58 BFO residual |
|---|---:|---:|---:|---|---|---|
| Retained climb (control parent) | 1 | 44 | 14 | 171-186 deg | 480, 600, 720 s | -6.9 to -6.5 Hz |
| Level | 7 | 308 | 308 | 165-195 deg (all sampled) | 480-840 s (all) | -4.1 to -0.6 Hz |
| Descent at 50 ft/min | 9 | 396 | 396 | all | all | -2.2 to +1.3 Hz |
| Descent at 150 ft/min | 9 | 396 | 396 | all | all | -3.9 to -0.3 Hz |
| Descent at 300 ft/min | 8 | 352 | 352 | all | all | -3.9 to -0.3 Hz |

1. **The 18:39:58 component does not select a course or a turn time for the new first legs.** The whole grid passes:
   courses 165-195 deg and turn starts 18:30:12-18:36:12. The grid is therefore unbounded on all four sides.
2. **The retained parent is the special case.** It passes only where its residual stays just inside the bound
   (-6.5 to -6.9 Hz against 7 Hz): courses 171-186 deg and turn starts up to 720 s. The earlier 10-degree grid saw this
   as "180 deg only".
3. **No history is stopped by the resource rules.** All 1,496 are accepted through 1,080 s.

## What this changes

The published flight histories all pass through one first leg and one southward course, both at the limit of a
frequency bound. This run shows that, under the same model and the same observations, the aircraft could have turned
south at any time between 18:30 and 18:36 onto any course between 165 and 195 deg, flying level or descending, with
the early frequency residuals near the middle of their bounds. The published terminal envelope is one branch of that
family. Where the other branches cross the later arcs has not been computed.

## Checks

- Gate: three saved histories reproduced exactly (18:39 prediction, verdict, resource status, fuel at 1,080 s).
- Each history's first 420 s was checked exactly against its parent's saved record; no integrity stop.
- 1,496 of 1,496 computed; none skipped at a ceiling. `analyze_ep.py` was written after the freeze (analysis only).

## Not tested

Courses outside 165-195 deg; turn starts outside 480-840 s; first-leg profiles D100, T250 and Mach targets other than
0.67 and 0.70; everything after 1,080 s (18:40:12).
