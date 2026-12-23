# Directive 15a — why the solver reports success at non-stationary points

**Issued:** 22 October 2026. **Replaces Directive 15**, whose central diagnosis
was wrong. 15 is retained with a correction note; do not work from it.

**Audience:** Codex, with repository write access and the TASK042 runtime.

---

## What Directive 15 got wrong

Directive 15 argued that qualification was failing because solutions were
pinned to the late engine-loss boundary, where the constraint's derivative is
unavailable, making scaled KKT ≤ 10⁻³ unreachable. **The stored records refute
this, and they refute it on their own terms.**

| | max \|∇J\| | KKT | active set |
|---|---|---|---|
| control omit 19:41, south | 4.9903 | 0.833065 | **NONE** |
| control omit 19:41, north | 10.3059 | 0.911552 | **NONE** |
| control omit 20:41, south | 4.2885 | 0.810911 | **NONE** |
| control omit 20:41, north | 6.7234 | 0.870524 | **NONE** |
| control omit 21:41, south | 3.5473 | 0.780091 | **NONE** |
| control omit 21:41, north | 11.0219 | 0.916821 | **NONE** |
| comparator omit 22:41, south | 0.0449 | 0.042962 | loss_late |
| comparator omit 22:41, north | 0.0521 | 0.028144 | loss_late |
| comparator full data, south | 0.7774 | 0.108512 | loss_late |

**All six new controls have empty active-constraint sets** — southern as well
as northern. The engine-loss constraint is not active for any of them, so its
derivative never enters their KKT residual. With no active constraint the
implemented metric reduces to `R = ‖∇J‖∞ / (1 + ‖∇J‖∞)`, and that identity
reproduces every recorded value exactly. Their rejection has nothing to do with
the loss window.

Four further corrections, all verified against the records:

1. **The southern 70 ms boundary margin was inherited, not discovered.** The
   southern frozen start already loses thrust at ≈16,615.930 s. The controls
   retain that margin because **they barely moved**.
2. **Steepest descent at the southern omit-19:41 return moves engine loss
   earlier**, not later. Directive 15's premise for re-deriving the fuel
   window — "the model wants a later loss than the contract permits" — is
   contradicted by the stored gradients.
3. **Event detection does not imply non-differentiability.** On a locally
   differentiable branch with a non-tangential threshold crossing, the implicit
   function theorem gives ∂t_loss/∂θ = −(∂F/∂θ)/(∂F/∂t). Asserting that a
   numerically detected event has no derivative was wrong. (The supporting
   citation offered in review carried a chat-tool tracking parameter and an
   identifier I cannot verify; the mathematical point stands without it.)
4. **The 19:41 control is not structurally degenerate.** Freeing initial
   longitude does not force the optimum onto the omitted arc — longitude also
   moves the retained predictions. The near-zero residual has a simpler cause,
   given below. **Do not retire that control.**

Counting corrections: eight of twelve assessments carry the KKT flag alone, not
nine; and "0 of 33 problems" mixed planned, unrun, continued and diagnostic
items. The clean accounting for this campaign is **nine optimization or
continuation calls, twelve qualification assessments, zero qualified
selections**, with all nine calls reporting solver success.

---

## The finding that replaces it

**Scaled displacement from the frozen start, against evaluations spent:**

| request | evaluations | ‖Δθ‖∞ (scaled) |
|---|---|---|
| comparator full data, south | 70 | **1.95 × 10⁻⁹** |
| control omit 19:41, south | 63 | **1.40 × 10⁻⁷** |
| comparator omit 22:41, south | 117 | 8.93 × 10⁻⁶ |
| comparator omit 22:41, north | 67 | 5.86 × 10⁻⁵ |
| control omit 19:41, north | 56 | 4.34 × 10⁻³ |
| control omit 20:41, south | 46 | 1.80 × 10⁻² |
| control omit 21:41, south | 46 | 2.36 × 10⁻² |
| control omit 20:41, north | 46 | 2.97 × 10⁻² |
| control omit 21:41, north | 46 | 4.19 × 10⁻² |

Every attempt reported `Optimization terminated successfully`. Every attempt
spent 46 to 117 evaluations at roughly 11.7 s each. **The largest movement of
any of the nine is 0.042 scaled units, and three of them did not move at all.**
Meanwhile the independent check finds objective gradients of 3.5 to 11.0 at the
six control returns.

> **The central question of this directive: why does the solver report
> successful termination after minimal displacement, when an independent
> derivative calculation at the same point indicates a large descent
> direction?**

This also explains the 19:41 observation without any structural claim: that
return moved 1.4 × 10⁻⁷ from a frozen start which already had a near-zero
19:41 residual by full-data ancestry. The near-zero prediction is inherited,
not produced.

Until this is resolved, **more fitting queues will keep returning
non-stationary points, and no change to the acceptance criterion or the fuel
window will alter that.**

---

## TASK A — reconcile the solver's view with the independent one

No new optimization. No fitting queue. Diagnostics on stored and
cheaply-recomputed quantities only.

### A.1 The decisive comparison

At each of the six control return points, obtain **the gradient the solver
itself held at termination** — from its callbacks, its internal finite
differences, or by reproducing its own gradient routine at that point — and
place it beside the independent qualification gradient (3.5 to 11.0).

- **If the solver's gradient is near zero** where the independent one is 10,
  the two calculations disagree and the defect is located in that disagreement:
  step size, scaling, or the routine itself. Report which.
- **If the solver's gradient is also large**, the solver is terminating on a
  criterion other than gradient magnitude — a step-size floor, a function-value
  tolerance, or a trust-region collapse. Report which test fired, with its
  value and threshold.

These two outcomes point at different repairs. Determine which it is before
proposing either.

### A.2 Establish the objective's noise floor

A gradient estimated by finite differences is meaningless if the objective's
own numerical noise exceeds the difference being measured. With event detection
and a 15 s / 7.5 s mesh this is a live possibility.

Re-evaluate one representative parameter vector repeatedly **without changing
it**, and separately at perturbations spanning the solver's own step sizes.
Report the objective's reproducibility, the implied noise floor, and the
smallest parameter perturbation that produces a signal cleanly above it.

If the solver's internal step sits below that floor, its gradient is noise and
"terminated successfully" means it stopped on a random walk. **That would be the
whole explanation**, and it is testable at the cost of a few tens of
evaluations.

### A.3 Check the scaling

Report, per parameter, the scaled-to-physical mapping the solver uses and the
one the qualification check uses. Confirm they agree. A scaling mismatch makes
the two gradients differ by a per-coordinate factor and would show up as a
structured, not random, disagreement in A.1.

### A.4 Report

State which mechanism is established, which are excluded, and which remain
open. **If the records cannot identify it, say so and name the instrumentation
needed** — that is a successful outcome for this task.

---

## TASK B — the fuel window, demoted and reframed

Directive 15 made the window the second priority on a premise the gradients
contradict. **It is no longer a priority, and the re-derivation is deferred
until Task A reports.**

The physical justification for the inherited window remains a legitimate
separate question. Two things must be said whenever it is raised:

- A properly qualified optimum sitting at a constraint boundary would show
  sensitivity to the imposed assumption. It would **not** establish that the
  assumption is physically wrong.
- The guard from Directive 15 stands unchanged and unconditionally: **the fits
  pressing against a boundary is never a reason to move it.** If the window is
  ever re-derived, it is re-derived from fuel mass, burn model, allocation
  semantics and propagation alone, without reference to fit behaviour, and a
  narrower or unchanged result is accepted on the same terms as a wider one.

One real eligibility issue stands on its own and should be recorded: the
full-data comparator's fine histories remain powered at the 16,616 s horizon,
approximately **0.268 grams** above the engine-allocation loss threshold. The
event is therefore undefined within the permitted horizon and **must not be
assigned the horizon time**. This affects that one comparator; the six controls
pass their fine physical checks.

---

## TASK C — do not change the acceptance criterion yet

Directive 15 proposed a stationarity test valid at a non-smooth active
constraint. That proposal rested on the refuted diagnosis and is withdrawn.

The existing check already permits a constrained minimum to carry a non-zero
objective gradient — it subtracts active-constraint normal contributions, and
the three comparators are assessed with `loss_late` active and non-zero
multipliers. These returns are not being rejected for having a non-zero
gradient. They are being rejected for having a gradient of **10**.

A non-smooth criterion may become appropriate for a demonstrated non-smooth
case. The presence of an event in the model does not demonstrate one. **Leave
the 10⁻³ threshold and the active-set convention exactly as they are** until
Task A reports.

---

## What stands from the control campaign

Provisional, from unqualified solver returns, and now with a confound that
must be stated alongside it.

- **22:41 is positive in all nine returns**, +31.60 to +53.07 µs, and is the
  largest absolute retained BTO residual in all seven that include it in
  training.
- **The omit-22:41 returns fit the other four BTOs substantially better**
  (5.01, −8.68, 3.20, 0.63 µs). On the same four retained observations, the
  full-data versus omit-22:41 comparison remains the cleaner descriptive
  contrast; cross-fold RMS values use different observation sets and are not
  interchangeable.
- The withheld magnitudes are 53.07/52.85 at 22:41 against 24.49/40.51 at
  20:41 and 17.91/26.34 at 21:41.

Three limits, all binding on how this may be written:

1. **"No omission can suppress it" is withdrawn.** The supported statement is
   that *none of the saved returns from the three control omissions suppressed
   the positive 22:41 residual.* The first is a claim about what the model can
   do; only the second describes what these attempts did.
2. **The comparison is not like-for-like.** The 22:41 comparator states carry
   gradients of 0.045–0.052; the three control states carry 3.5–11.0. A
   near-stationary point is being compared with three points that are not.
   **This must be stated wherever the comparison appears.**
3. It identifies no cause. It is equally consistent with the 22:41 observation,
   the trajectory restrictions, the resource assumptions, the loss-window
   contract, or the solver behaviour this directive is about.

---

## Standing rules

1. Never tune a parameter, threshold, window or criterion toward a desired
   result, including toward qualification.
2. Change one thing per run.
3. Unqualified returns stay unqualified; they may be described, never promoted.
4. Keep failed, capped and unresolved attempts explicit.
5. Scientific and technical language; CSV and PNG; JSON for provenance.
6. A reported blocker is a successful outcome.

## Completion

`reports/SOLVER_TERMINATION.md`: the A.1 gradient reconciliation, the A.2 noise
floor, the A.3 scaling check, the mechanism established or the instrumentation
needed, the corrected campaign accounting, and an appendix of failed
hypotheses — including the three this directive withdraws. Limitations must
state that this cannot identify a global optimum, locate a crash, resolve
calibration versus geometry, or validate the incoming and terminal flight, and
that every 00:11 coordinate is an aircraft state.
