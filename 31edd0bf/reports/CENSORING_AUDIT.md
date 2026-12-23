# Censoring audit: how much of this project's published transport results is the wind-domain boundary

**Status:** executed 15 October 2026, after the wind-slip sweep exposed the
mechanism. This audit re-examines runs already published. It changes the
standing of three published claims and leaves the rest intact.

## The mechanism

The transport model advances objects with `dx/dt = u_ocean + slip·U_10m`. If
either field is unavailable at an object's position, the object terminates. The
narrow (matched) wind field stops at **129.375 °E**. The release latitudes used
throughout this project, 33–45 °S, lie in the Southern Ocean westerlies, where
the wind term pushes material **east**. Objects driven past 129.375 °E lose
their forcing and are removed.

Two things made this invisible until now:

1. The runner records both wind-domain exit and land-mask contact under the
   single status `MASK_OR_INTERPOLATION`. The project's own governance already
   required these to be distinguished; they were not.
2. Gate counts were published without the retained fraction beside them. A
   count of objects crossing a meridian cannot be read without the count still
   available to cross it.

Both are now fixed in reporting. Neither is a defect in the ocean data, the
integrator, or the physics.

## Retention measured across the published run families

Terminations within 0.5° of the 129.375 °E wind edge, as a share of released
objects. The wide-domain (`ind_*`) runs are excluded throughout: their wind
field reaches 159.375 °E, so a terminal longitude past 128.8 °E is not a wall
contact there and the same test would be meaningless.

### Matched-domain ocean-field comparison — all at slip 0.012

| ocean field | lost on the 129 °E wall | reached 50 °E |
|---|---|---|
| ORAS5 (ECMWF) | 57 of 120, **47.5%** | 13, 10.8% |
| C-GLORS (CMCC) | 49 of 120, **40.8%** | 19, 15.8% |
| GLORYS12V1 (Mercator, 1/12°) | 167 of 481, **34.7%** | 168, 34.9% |
| GLORYS2V4 (Mercator, 0.25°) | 36 of 120, **30.0%** | 49, 40.8% |

**The ordering is exactly inverted between the two columns, across all four
fields.** The product that exports most material east delivers least to the far
west, monotonically. Eastward export is therefore not a constant of the
experiment but a property of each ocean, varying by 17.5 percentage points —
and it varies in the direction that would manufacture the published result.

### Arc-7 latitude response — 420 objects per field

| ocean field | wall, all latitudes | wall, releases at or south of 41 °S | reached 50 °E from south of 41 °S |
|---|---|---|---|
| GLORYS12V1 | 95 of 420, 23% | 71 of 75, **95%** | 1 |
| GLORYS2V4 | 79 of 420, 19% | 67 of 75, **89%** | 6 |
| ORAS5 | 104 of 420, 25% | 75 of 75, **100%** | 0 |
| C-GLORS | 108 of 420, 26% | 75 of 75, **100%** | 0 |

### Wind-slip sweep — GLORYS12V1, monthly winds

| slip | 0.000 | 0.006 | 0.012 | 0.018 | 0.024 | 0.030 |
|---|---|---|---|---|---|---|
| on the wall | 8 | 26 | 43 | 53 | 68 | 61 |
| still drifting at day 1,637 | 100 | 53 | 15 | 4 | 0 | 1 |

## Consequences for published claims

### 1. The factor of 3.8 is an upper bound, not a point estimate

**Published as:** across four reanalyses the fraction reaching 50 °E ranges
from 10.8% to 40.8%, a factor of 3.8.

**Corrected to:** a factor **between about 1.4 and 3.8.** The measured range is
unchanged; what changes is that part of it is attributable to differential
eastward export rather than to differential westward transport.

The bound: the gap at 50 °E is 40.8 − 10.8 = 30.0 percentage points. The
difference in wall losses between the same two fields is 47.5 − 30.0 = 17.5
points. Crediting ORAS5 with every one of those extra lost objects as a
hypothetical far-western arrival gives 10.8 + 17.5 = 28.3% against 40.8%, a
factor of 1.44. That is an extreme bound and almost certainly far too generous:
an object carried out to 129 °E is a poor candidate to later reach 50 °E, being
several thousand kilometres the wrong way with limited time remaining. The true
value is in that interval and likely near its upper end.

**What is unaffected:** that far-western delivery differs materially between
assimilation systems, and that a single product gives no way to know how much
of an answer is the product. The recommendation to use more than one ocean
reanalysis is untouched.

### 2. The sub-41 °S result is not demonstrated

**Published as:** below roughly 41 °S, no available ocean reconstruction carries
material from the arc to the longitude of Madagascar within four and a half
years. Flagged on the atlas as the clearest cross-model result in the project.

**Corrected to: not demonstrated by these runs.** Between **89% and 100%** of
objects released at or south of 41 °S terminate on the wind-domain boundary.
They were removed from the experiment before they could reach any western gate.
A zero count among objects that were deleted is not evidence of zero transport.

The physical reading is probably still right, and should be stated as a
physical expectation rather than a measurement: at those latitudes the
circumpolar flow and the overlying westerlies both set eastward, so material is
expected to leave the Indian Ocean to the east and not return within this
window. **But that is an argument from circulation, not a result from these
runs.** The runs establish only that the objects left the eastern edge of the
available forcing.

The cross-model agreement is also weaker than presented. Four models agreeing
on zero, when all four removed 89–100% of the relevant objects at the same
boundary, is agreement about the boundary.

### 3. Cross-model absolute rates carry the same caveat

**Published as:** the four systems disagree by 17 to 57 percentage points on
absolute westward rates.

**Corrected to:** the disagreement is real, and its magnitude is inflated by
differential eastward export in the same way as the factor of 3.8. Wall losses
across the four fields in the latitude experiment run 19% to 26%.

## What this audit does not change

- **The ocean data.** All four archives, the 1,760-day continuity, the ingest
  and validation work, the masking and grid checks: unaffected. Nothing needs
  re-acquiring.
- **The physics, integrator and numerical convergence.** Unaffected.
- **Resolution versus assimilation system.** *Reinforced.* GLORYS2V4 and
  GLORYS12V1 are both Mercator and now group together on two independent
  measures — far-western delivery and eastward retention — while ECMWF's ORAS5
  and CMCC's C-GLORS group separately on both. A second, unplanned lineage
  signature is harder to explain away than the first, and it is not produced by
  the censoring, since the censoring is itself one of the two measures.
- **The latitude response's *shape*.** The claim that latitude dominates
  along-arc position, and that the curves correlate at r = +0.76 to +0.95
  between models, concerns the relative shape of the response across latitudes
  and is not created by a boundary that acts on all latitudes in the same
  direction. The southern *endpoint* of those curves is affected; the ordering
  and the gradient are not.
- **The flaperon reachability conclusion.** It rests on delivery being non-zero
  from on-arc origins in all twelve runs. Censoring can only suppress delivery,
  never create it, so a non-zero result survives a censoring correction by
  construction. Its citation of the factor of 3.8 as a corroborating figure
  needs the same range applied.
- **Within-product uncertainty — eddy phase and year.** Those runs share one
  ocean and one domain, and the comparison is between runs censored by the same
  boundary in the same way. The published conclusion that the year dominates
  eddy phase is unaffected.

## What closes this out

1. **Split the status codes.** `WIND_DOMAIN_EXIT`, `OCEAN_DOMAIN_EXIT` and
   `LAND_MASK_CONTACT` as separate categories, which the project's governance
   already requires and which the debris landfall work needs regardless.
2. **Report retention beside every gate count**, in new work and
   retrospectively.
3. **Re-derive the cross-field magnitude on the wide domain**, where the wind
   edge is at 159.375 °E rather than 129.375 °E. GLORYS12V1 cannot follow,
   since its currents stop at 130 °E, so this is the three 0.25° members
   against each other — sufficient to size the effect, because ORAS5 and
   GLORYS2V4 are the two extremes.
4. **Re-run the sub-41 °S latitudes on the wide domain** before any claim about
   them is restated.

## Appendix: how this was found, and a method note

The wind-slip sweep was designed to compare the slip term against the
ocean-field term. It failed at that, because the swept parameter controls
eastward export and therefore controls the censoring rate. That failure is what
exposed the mechanism.

The first reaction was to argue that the ocean-field comparison must be safe,
on the grounds that all four fields ran at identical slip and were therefore
censored identically. That argument is wrong, and it was wrong in a way that
reasoning could not have caught — the censoring is identical in *mechanism* and
very different in *magnitude*, because each ocean exports material east at its
own rate. It took four lines of arithmetic over data already on disk. **An
experiment whose design flaw is known should have its siblings measured, not
defended.**
