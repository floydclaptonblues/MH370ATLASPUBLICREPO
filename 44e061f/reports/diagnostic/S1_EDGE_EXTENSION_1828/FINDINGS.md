# Edge extension of the 18:28 test — findings

Method frozen at `9155fc4` before any flight computation. Results are conditional on the inherited 18:22:12 state and
the declared command construction. A compatible first leg is not a flight history.

## Answer

**The edge is not closed. It was the retained setting that sat at the edge; beyond it, on the side that had not been
tested, the first leg fits more easily.** With level flight or a gentle descent after 18:22:12 instead of a climb,
the 18:25 and 18:28 components are satisfied at four or five adjacent courses instead of one, at every Mach target
tested, and with the 18:28 frequency residuals near the middle of their band instead of at its limit.

| Vertical profile after 18:22:12 | Vertical speed at 18:28 | Compatible cases | Compatible courses | Accepted by the resource rules to 420 s | Smallest worst-component ratio |
|---|---|---:|---|---:|---:|
| Climb toward 238 hPa at 150 ft/min (retained) | +0.34 m/s | 10 | 311 deg only | 5 | 0.963 |
| Climb toward 250 hPa at 150 ft/min | +0.39 m/s | 5 | 311 deg only | 3 | 0.992 |
| Level at 365.1 hPa | -0.02 m/s | 70 | 311-314 deg | 46 | 0.854 |
| Descent toward 400 hPa at 50 ft/min | -0.22 m/s | 79 | 310-314 deg | 55 | 0.855 |
| Descent toward 400 hPa at 100 ft/min | -0.69 m/s | 82 | 310-314 deg | 58 | 0.855 |
| Descent toward 400 hPa at 150 ft/min | -1.22 m/s | 84 | 310-314 deg | 60 | 0.856 |
| Descent toward 400 hPa at 300 ft/min | -1.27 m/s | 85 | 310-314 deg | 61 | 0.857 |
| Climb toward 238 hPa at 100 and 50 ft/min | not computed | - | - | - | - |

(Ratio = residual divided by its bound, largest of the five components; below 1 is within all bounds.)

1. **415 compatible first legs, 288 accepted through 420 s**, against 3 before. Of the accepted, 130 have a Mach
   target of 0.65 or more.
2. **The 18:28 frequency residuals move to the centre of the band.** At course 311 deg and target 0.67 the centred BFO
   residuals are -5.9 / -6.9 Hz for the retained climb (bound 7 Hz), -4.4 / -5.3 Hz level, and +0.8 / -0.1 Hz for the
   150 ft/min descent. With the frequency no longer binding, the course window is set by the timing components.
3. **The descending side is not bounded in this run.** The steepest profile tested (300 ft/min toward 400 hPa, which
   gives -1.27 m/s at 18:28) has as many compatible cases as any.
4. **The Mach target is not bounded above for the new profiles.** Every target from 0.50 to 0.70 is compatible in the
   level and descending profiles, and 0.70 was the highest tested here. Because the Mach rate is fixed at 0.0005 per
   second, all targets give Mach 0.686-0.709 at 18:28; the target matters later.
5. **Mach targets below 0.65 cannot be carried on by this model.** The performance model has no support below Mach
   0.65. Targets 0.57-0.62 are rejected by that check before 420 s; targets 0.50-0.56 and 0.63-0.64 pass only because
   the Mach has not yet fallen to 0.65 at 420 s. This is a limit of the model, not a satellite rejection.
6. **The target pressure itself has a small effect**: 250 hPa instead of 238 hPa at the same climb rate narrows the
   compatible targets from ten to five.

## What this changes

Every published flight history descends from three first legs at the limit of one frequency bound. This run shows a
wider family of first legs that satisfy the same observations, which the earlier sweep excluded only because it tested
climbs of 150 ft/min or more. Whether those first legs connect to 18:39 and the later arcs, and where they would
arrive, is not known: they have not been continued. The published envelope is therefore the outcome of one branch.

## Checks

- Gate: four saved cases reproduced exactly (signature, states, residuals, verdict; resource status and fuel for the
  three compatible ones).
- Overlap: all 186 cases shared with the earlier run have identical verdicts and signatures; largest residual
  difference 0.
- 5,859 planned; 4,557 computed; 1,302 not computed (item below); none skipped at a ceiling.

## Deviations and errors

- **The two slow-climb profiles (1,302 cases) could not be constructed.** A climb from 365 to 238 hPa at 100 or
  50 ft/min takes longer than the 4,731 s the command curve spans, and the curve builder rejects it. This was an error
  in the experiment design, not a model result. Slow climbs remain untested; they lie between two profiles that both
  have compatible cases.
- One process was stopped by the execution time limit at 2,165 of 2,930 cases and resumed from its checkpoint; no
  case was computed twice.
- `analyze_edge.py` was written after the freeze (analysis only).

## Not tested

Mach targets above 0.70 for the new profiles; descents steeper than about -1.3 m/s at 18:28; slow climbs; courses
outside 296-326 deg; any other Mach rate; anything after 420 s.
