# Continuation of the newly compatible terminal responses — findings

Method frozen at `c9c33dc` before any propagation. Conditional model results; nothing here is a located aircraft.

## Answer

**The 0.67-to-0.70 family behaves like the published family after the final transmissions, and it widens the
terminal geography.** All 282 responses reach Mach 0.89 within seconds of 00:19:37. From there:

| Bank law after Mach 0.89 | Drag-rise formulation | Multiplier 1.000 (138) | Multiplier 1.005 (144) |
|---|---|---|---|
| 60 deg bank held | pinned | 138 stop at the lift-support limit | 144 stop |
| 60 deg bank held | Part 3 | 138 stop | 144 stop |
| roll to wings level in 10 s | Part 3 | 138 stop | 144 stop |
| roll to wings level in 10 s | pinned | 79 stop, **59 glide to the weather floor** | 18 stop, **126 glide to the weather floor** |

1. **Stops.** 943 of 1,128 arms end at the lift-support limit between 00:19:52 and 00:20:07 UTC, 2.3-4.7 km above the
   ellipsoid, within a few km of the five 00:19:37 groups. As in the published catalogue, this limit is where the
   aerodynamic model stops being usable; it does not by itself negate the flight.
2. **Glides.** 185 arms, all under the same single combination as the published 68 (roll-out, pinned formulation),
   reach the lowest level of the weather record 218-227 m above the model surface, at 00:24:22-00:24:30 (multiplier
   1.005) or 00:25:45-00:25:52 (multiplier 1.000), descending at 14-51 m/s.
3. **Geography of the last computed states.** Right-bank glides end west-south-west of their 00:19:37 groups, left-bank
   glides to the east, as in the published catalogue. Together with the published 68 endpoints the last computed
   states now span **32.96-34.06 S, 93.88-96.29 E** (published reporting endpoints alone: 32.96-33.55 S, 94.36-96.29 E). The extension is
   to the south-west: the southernmost new group is at 34.06 S, 93.88 E.
4. **The multiplier matters after the transmissions even though it barely moves the 00:19:37 position.** The same
   incoming flight ends about 25-30 km apart under 1.000 and 1.005, and whether a response glides or stops changes
   with it (59 of 138 against 126 of 144). The reason is the different interval between fuel exhaustion and the
   response, which changes the height and speed at 00:19:37 (7.1-7.8 km against 6.3-6.9 km).
5. **Left-bank glides at multiplier 1.000 exist only for the latest turn-south group** (21 of 69); the others stop.

## Checks

- Gate: the full chain for the published pair reproduced every published stage end bitwise, the four arms at 00:21:37
  against Tier B bitwise, and the published 00:29:37 catalogue record bitwise; arms that stopped before 00:21:37 were
  unchanged by the longer end.
- Production: 282 of 282 chains, 1,974 propagations; none ended before Mach 0.89; none skipped at a ceiling.
- Half-step: 12 of 12 met to Mach 0.89 and 12 of 12 met beyond it (largest position difference 0.022 m).
- Offline tests 7 of 7 before the freeze and after the run.

## Accounting

2 control chains, 282 production chains, 12 half-step chains; 1,199 s of production wall time in two processes
(ceiling 7,200 s). No upstream flight, fuel or satellite calculation was rerun. Deviation: `analyze_tcc.py` was
written after the freeze (analysis only).

## Limits

- Every glide depends on the roll-out to wings level and on the more favourable of two unvalidated drag
  formulations; with the other formulation, or with the bank held, no response of either family glides.
- The control law is held after APU fuel exhaustion; the airframe is assumed intact.
- Not run here: 5 s and 15 s roll-out durations, kinematic projections from the weather floor to the surface, and
  the Mach-margin sensitivity that flagged 16 published arms as marginal.
- The extents are those of the sampled cases, not probability regions or physical bounds.
