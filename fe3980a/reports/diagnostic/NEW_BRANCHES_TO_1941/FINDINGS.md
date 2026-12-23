# New first-leg branches carried to the 19:41 arc — findings

Method frozen at `ecaa451` before any flight computation. Twelve sampled parents; conditional on the inherited 18:22:12
state and the published 18:42:12 intervention. A branch that reaches 19:41 is untested against 20:41 and later arcs.

## Answer

**The new branches reach the 19:41 arc, and they reach it at nearly the same place as the published histories, but
lower and with less fuel.** The 19:41 timing measurement fixes the southward course for each branch, as it did for the
published ones, so the wide choice of turn time and turn course allowed at 18:39 narrows to one course per branch.

| After 18:42:12 | Groups with the 19:41 BTO matched (of 12) | Course that matches | Centred 19:41 BFO residual | Latitude at 19:41 | Height | Fuel at 19:41 |
|---|---:|---|---|---|---|---|
| Mach 0.67, new branches | 12 | 188.0-196.5 deg | 0.0 to +1.5 Hz | 0.75 S to 0.49 N | 8,231 m (level) / 7,546 m (descent) | 26,812-26,820 kg / 26,530-26,534 kg |
| Mach 0.67, published | - | 191-194 deg | +0.1 to +0.3 Hz | 0.57 S to 0.15 N | 8,938 m | 27,019-27,023 kg |
| Mach 0.75, new branches | 6 | 187.5-189.3 deg | +5.5 to +6.3 Hz | 0.31 S to 0.45 S | as above | 25,984-25,987 kg / 25,578-25,580 kg |
| Mach 0.75, published | - | 190-191 deg | +5.0 to +5.1 Hz | 0.66 S to 1.03 S | 8,938 m | 26,306-26,308 kg |
| Mach 0.84, new branches | 3 | 187.4-188.8 deg | +10.8 to +11.0 Hz | 1.17 S to 1.21 S | 8,230 m | 24,648-24,651 kg |

1. **No history is rejected by the fuel and lift rules.** 352 of 576 are accepted through 19:41; the other 224 are
   stopped by the edge of the model's geometry domain between 4,149 and 4,731 s (a limit of the model's coverage, not
   an aircraft event), mostly at Mach 0.75 and 0.84 on the early turn start.
2. **All 12 parents match the 19:41 timing at Mach 0.67.** The early-turn parents (18:30:12) do so at 191.5-196.5 deg,
   the late-turn parents (18:36:12) at 188.0-190.0 deg. The course taken at the turn (165, 180 or 195 deg) shifts the
   matching course by about 2.5 deg each way.
3. **Position at 19:41 is close to the published arrivals**: longitude 93.59-93.70 E in every case, latitude within
   about half a degree of the published range.
4. **Height and fuel differ.** The new branches arrive 700 m (level) or 1,400 m (descent) lower, with about 200 kg
   and 490 kg less fuel at Mach 0.67, and about 320 kg and 730 kg less at Mach 0.75.
5. **Mach 0.84 after 18:42 now survives the fuel and lift rules** at the lower height, where the published stage found
   it mostly rejected; its 19:41 frequency residual is about +11 Hz, well outside the 7 Hz band used at earlier epochs.
   The published stage attached no bound to the 19:41 frequency, and none is applied here.
6. **Mach 0.75 on the early turn start is not bracketed** (5 or fewer accepted courses, the rest stopped by the
   geometry domain), as in the published stage for the 480 s parent.

## What this means for the terminal regions

The branches converge in position at 19:41, which is evidence that the later arcs will not send them to a very
different part of the 7th arc purely through geometry. The fuel difference works the other way. The published
histories were selected because their fuel exhaustion falls about two minutes before the 00:19:29 log-on, and a
half-percent change in fuel flow moved that time by about 110 s. A deficit of 200 to 730 kg at 19:41 is roughly 2 to
7 minutes of flight at the published consumption, before counting the higher consumption of continued flight at a
lower height. This is an estimate from the published sensitivity, not a computed result. If it holds, these branches
would meet the fuel-timing condition with a different speed schedule from the published one, and a different speed
schedule arrives at a different point on the 7th arc. Computing that requires the 19:41 to 00:11 stages.

## Checks

- Gate: three published histories reproduced exactly (19:41 BTO and BFO predictions, position, height, status, fuel).
- For every history the accepted fuel trace through 1,080 s equals its parent's saved trace exactly.
- 576 of 576 computed; none failed; none skipped. `analyze_nb.py` was written after the freeze (analysis only).

## Limits

Twelve parents from two of four new profiles, one first-leg course and one first-leg Mach target; course step 2 deg
with linear interpolation of the zero crossing; the intervention time and construction are the published ones and were
not varied; nothing after 19:41:03 is computed.
