# Terminal onset map for all 24 candidates — findings

Method frozen at `e994b36` before any propagation. Conditional model results under the prescribed response law; nothing here
is a located aircraft.

## Answer

**The two clusters are not the whole terminal picture. With the fuel-timing filter removed, compatible final-transmission
states form five groups along the 7th arc, spanning about 126 km instead of 53 km.**

| Speed family | Multiplier | Candidates with a compatible response | Compatible responses | Fuel event to 00:19:29 log-on | Position at 00:19:37 |
|---|---|---:|---:|---|---|
| 0.75 to 0.67 (the published six) | 1.005 | 6 of 6 | 96 of 828 | 115-120 s | 32.81 S 95.47 E; 33.16 S 95.08 E |
| 0.75 to 0.67 | 1.000 | 0 of 6 | 0 of 150 | 2-7 s | none compatible |
| 0.67 to 0.70 | 1.000 | 9 of 9 | 138 of 1,242 | 64-74 s | 32.96 S 95.32 E; 33.30 S 94.94 E; 33.64 S 94.56 E |
| 0.67 to 0.70 | 1.005 | 9 of 9 | 144 of 1,242 | 173-182 s | the same three groups, within about 1.4 km |
| 0.67 hold | all | not applicable | - | fuel event 470-709 s after the log-on | powered and level at both transmissions |
| any | 0.995 | not applicable | - | fuel event after 00:19:37 | powered and level at both transmissions |

1. **Every one of the nine 0.67-to-0.70 candidates has compatible terminal responses**, at both multipliers, in the same narrow
   onset window as the published six (response beginning 14 to 5 s before 00:19:29). They were absent from the published
   envelope only because of the fuel-timing condition.
2. **Their positions add three groups** south-west of and between the two published clusters. From north-east to south-west
   the five groups sit at about 32.81 S 95.47 E, 32.96 S 95.32 E, 33.16 S 95.08 E, 33.30 S 94.94 E and 33.64 S 94.56 E.
3. **The fuel-flow multiplier barely moves the position** (about 1.4 km between 1.000 and 1.005). What it moves is the
   interval between fuel exhaustion and the log-on: 64-74 s at 1.000, 173-182 s at 1.005 for this family. By interpolation a
   multiplier near 1.0025 would give about 120 s, but no flight was computed at that value.
4. **The published six have no compatible response at the uncalibrated multiplier 1.000**: their fuel event falls 2-7 s before
   the log-on, too late for the response to develop.
5. **Which family is "electrically consistent" depends entirely on two unmeasured numbers**: the multiplier and the time the APU
   and terminal take to come up. 0.75-to-0.67 fits 60 + 60 s at 1.005; 0.67-to-0.70 fits 90 + 90 s at 1.005, about 60 + 60 s near
   1.0025 (not computed), and needs about 65-75 s in total at 1.000. The satellite frequencies do not choose between them.

## Checks

- Gate: 3 of 3 controls from the earlier map reproduced field for field before production.
- Production: 3,462 of 3,462 run; none skipped at a ceiling.
- Half-step checks: 4 of 4 met (same stop, stop time within 0.01 s, BTO within 0.1 us, BFO within 0.01 Hz).
- Window closure: 0 of 60 compatible windows touch the edge of the onset grid.
- The published six give 96 compatible responses here against 98 in the earlier map. The two maps sample the same windows at
  one-second steps with different phase (integer delay there, integer onset time here), so the counts differ at window edges.
- Offline tests: 8 of 8 before the freeze.

## Accounting

3 controls + 3,462 productions + 4 checks; 2,925 s of propagation wall time across two processes (ceiling 10,800 s). No
upstream flight, fuel or satellite calculation was rerun. Deviation: `analyze_tac.py` was written after the freeze (analysis
only).

## Not shown here

- Where these flights end. They are carried to 00:19:37 only; continuation beyond the transmissions is the next step.
- Multipliers other than the three saved values, bank magnitudes other than 60 degrees, and the upstream edges listed in the
  coverage audit.
- Readiness classes in `GRID_RESULTS.csv` are labels within 10 s of 120 s and 180 s, provided for sorting; they are not tests.
