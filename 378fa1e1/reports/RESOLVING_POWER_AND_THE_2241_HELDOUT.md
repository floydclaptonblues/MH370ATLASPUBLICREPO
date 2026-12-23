# Resolving power of the single-course family, and the held-out 22:41 residual

**Date:** 29 October 2026
**Status:** Arithmetic on existing records. No propagation, no optimiser call, no
new model evaluation. Prompted by the observation that per-measurement
tolerances cannot be recovered, and that this may prevent a non-straight path
from being distinguished from a straight one.

---

## 1. The model has two degrees of freedom

Scored observations the commanded-flight family must explain between 19:41:03
and 00:11:00, from the program's own observation registry:

| epoch | BTO | BFO |
|---|---|---|
| 19:41:03 | σ = 21.939 µs | σ = 4.3 Hz |
| 20:41:05 | σ = 21.939 µs | σ = 4.3 Hz |
| 21:41:27 | σ = 21.939 µs | σ = 4.3 Hz |
| **22:41:22** | **held out** | σ = 4.3 Hz |
| 00:11:00 | σ = 21.939 µs | σ = 4.3 Hz |

Ten scored values; the 22:41 BTO is held out of every training objective,
selection and calibration — **but its BFO still does** — so **nine enter the fit.** *(Corrected 29 Oct evening: this read "eight" all day, directly beneath the table above showing nine scored values.)* (The registry marks that
BTO `SCORED_LATE` while Directive 16 and the TASK_053 audit both hold it out —
a second registry/practice discrepancy alongside the one in
`RESIDUAL_ORIGIN_REGRESSION.md` §10.5.)

Free parameters of the family at 19:41: latitude, longitude, commanded course,
commanded pressure, commanded Mach, plus the fitted common BFO offset. **Six.**

```
9 training values − 6 free parameters  =  3 NOMINAL degrees of freedom
```

At three nominal degrees of freedom the following **cannot be tested at all**, by any
estimator (and three is nominal — the effective count depends on identifiability,
active constraints, error dependence and the handling of the common BFO offset):

- whether the aircraft held one commanded course for four and a half hours or
  changed it;
- whether the measurement errors are independent, correlated, or
  heteroscedastic;
- which of fourteen candidate parents is correct.

**A good fit here is not evidence that the path was a single course.** It is
evidence that eight numbers cannot refute a six-parameter family. This is the
quantitative form of the concern, and it is more severe than the varying-
tolerance argument that prompted it: before per-measurement tolerances are even
considered, the model is nearly saturated.

Unrecoverable per-measurement tolerances then make it worse in a specific way.
If the errors share a common component — a slowly drifting oscillator thermal
state is the obvious candidate — the eight values carry **fewer than eight
independent constraints**, and the effective degrees of freedom fall toward zero
or below. The S50 BFO likelihood contract records exactly this risk and leaves
it open:

```
dependence_policy   CONDITIONAL_IID_BASELINE_WITH_DEPENDENCE_SENSITIVITY_OBLIGATION
NO_SQRT_N_VARIANCE_REDUCTION_WITHOUT_INDEPENDENCE_PROOF   true
S50_BFO_DEPENDENCE_SENSITIVITY_OBLIGATION   MANDATORY
S50_BFO_HEAVY_TAIL_SENSITIVITY_OBLIGATION   MANDATORY
```

Both mandatory obligations are undischarged.

## 2. The one observation that is not fitted says the family fails

With two degrees of freedom, the held-out 22:41 BTO is effectively the model's
only out-of-sample prediction. Directive 16 computed it for all 306 nodes. For
the five nodes that carry admissible solutions:

| 19:41 latitude | res 19:41 | res 20:41 | res 21:41 | res 00:11 | **res 22:41 (held out)** | on σ = 21.939 |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 °N | −5.82 | −20.64 | −6.58 | +32.25 | **+54.15 µs** | 2.5 σ |
| 1.0 °N | −5.82 | −22.64 | −10.98 | −8.07 | **+43.07 µs** | 2.0 σ |
| 4.0 °N | 0.00 | −21.32 | +7.70 | +26.73 | **+87.79 µs** | 4.0 σ |
| 5.0 °N | 0.00 | −20.88 | +9.80 | +3.27 | **+86.81 µs** | 4.0 σ |
| 6.0 °N | 0.00 | −21.64 | +9.12 | −35.47 | **+77.20 µs** | 3.5 σ |

The pattern is unambiguous:

- **Every fitted residual lies within about 1.6 σ.** The family absorbs the four
  epochs it is allowed to use.
- **Every held-out residual is positive and larger**, at 2.0 to 4.0 σ, by a
  factor of two to four.
- The sign is the same at every admissible node, north and south.

This is the signature of a model family that cannot represent the true path:
the parameters soak up the fitted epochs, and the error surfaces where the
parameters are not permitted to reach. **No admissible single-course solution
explains the 22:41 observation.** The earlier saved southern anchor behaved the
same way, at +35.45 µs against the same 21.939 µs diagnostic threshold.

Directive 16 also recorded that the residual **changes sign** across the sampled
line, so a zero crossing exists — but at a point that fails the retained timing
screens. A zero crossing at an inadmissible point does not remove the
discrepancy.

> **WITHDRAWAL REVERSED — 29 October 2026.** See `reports/DEPENDENCE_SENSITIVITY_AND_WITHDRAWAL.md` §C. Superseded: ~~ This section compared two clusters that an
> honest error model does not separate. See
> `reports/DEPENDENCE_SENSITIVITY_AND_WITHDRAWAL.md`. The out-of-sample failure
> itself (§2) stands and is strengthened.

## 3. An out-of-sample discriminator, and it points south

This is the first quantity in the program that both discriminates between the
clusters **and** is not consumed by the fit:

| cluster | admissible nodes | held-out 22:41 residual |
|---|---|---|
| **southern** (0, 1 °N) | 2 nodes, 4 points | **+43.1, +54.1 µs** (2.0–2.5 σ) |
| **northern** (4, 5, 6 °N) | 3 nodes, 4 points | **+77.2, +86.8, +87.8 µs** (3.5–4.0 σ) |

The southern nodes are better by 23 to 45 µs — roughly 1.5 σ. **That is the
opposite direction from the reverse-drift comparison**, which placed the UWA
mark inside the northern footprint.

Both fail. Neither is explained. But on the single test not contaminated by
fitting, the southern cluster is the less bad one, and the tally of domains now
reads:

| domain | points to | status |
|---|---|---|
| fitted satellite residuals, 19:41 → 00:11 | nothing — 2 DOF | cannot discriminate |
| terminal satellite residuals, 00:19:29 | nothing — all within 1.11 σ | cannot discriminate |
| **held-out 22:41 BTO** | **southern, by ~1.5 σ** | **discriminates; both fail** |
| independent reverse drift (UWA) | northern, mark inside footprint | consistency, not precision |
| independent drift + imagery (CSIRO) | neither, 160–530 km | — |
| seabed non-detection | southern mostly swept | partial coverage only |

## 4. What this licenses, and what it does not

**Licensed.** The statement that the single-commanded-course family, as
constrained by the retained screens, does not explain the 22:41 observation at
any admissible start state. That is an out-of-sample failure of a model family,
established on records already committed.

**Not licensed.** Any preference between clusters strong enough to act on. The
22:41 comparison rests on five nodes from a sweep that was 15–17 of 18
bracket-limited at every latitude, with its determinate re-run outstanding. And
a 1.5 σ difference between two hypotheses that both fail at 2–4 σ is not a
selection.

**Not licensed either.** Any claim that the errors are correlated or
heteroscedastic. That remains the contract's undischarged obligation; this
report shows only that it matters, because at two degrees of freedom it would
consume what little capacity remains.

## 5. The next step this implies

Not another propagation campaign. The two findings above — two degrees of
freedom, and out-of-sample failure at 22:41 — together say that **the obstacle
is the model family, not the estimator, the conditioning or the compute.**

The productive sequence, cheapest first, none of it requiring the laptop:

1. **Discharge the dependence and heavy-tail sensitivity obligations.** Refit
   the admissible set under a shared-error term and under heavy tails, and
   measure how far the admissible region widens. Pure algebra on saved
   residuals. If it widens to cover both clusters, every geographic preference
   in this repository is void and should be withdrawn.
2. **Resolve the 18,400 / 18,440 µs provenance question.** One value, one source
   table. It currently sets the sign of the terminal residuals.
3. **Pre-register a wider path family.** One permitted post-19:41 course change
   adds two parameters and would take the degrees of freedom negative against
   eight training values — so it cannot be fitted, only *tested* against the
   held-out 22:41. That is the right experiment: ask whether a single course
   change at some time can bring 22:41 inside tolerance while the four fitted
   epochs stay inside theirs. It is a feasibility question with a yes or no
   answer, not a search.

Step 3 is the one that addresses the concern directly. If no admissible single
course change reconciles 22:41, the problem is upstream of 19:41 or in the
measurement model. If one does, the straight-path assumption was the error, and
the geography changes.

---

## 11. Withdrawal, 29 October 2026 evening: the held-out gap is prediction variance

**This report's central reading is withdrawn.** Codex identified a statistical
error running opposite to what I wrote, and a Monte Carlo at this project's own
configuration confirms it.

### 11.1 The error

I wrote that dividing a residual by the measurement scale **understates** its
significance. That holds for a **fitted** observation, where the standardised
residual is `r / (σ√(1−h))` and the denominator sits below σ. It is **false for a
held-out prediction**, where the quantity is `r / (σ√(1+h))` — the denominator
sits *above* σ, so the raw ratio **overstates**.

The two cases move in opposite directions, and I applied the fitted-case
intuition to the held-out observation, which is the one the whole argument rested
on.

### 11.2 Monte Carlo at n = 8, p = 6, correct model, zero modelling error

40,000 trials of an ordinary linear fit at this project's exact configuration:

| | mean \|r\|/σ | mean properly standardised |
|---|---:|---:|
| fitted observation | **0.368** | 0.798 |
| held-out prediction | **1.718** | 0.800 |

Both standardise to 0.80, which is √(2/π), the half-normal mean — confirming the
standardisation. **The held-out ratio runs 4.67× the fitted ratio from prediction
variance alone, with no model error of any kind.**

### 11.3 Against this project's own numbers

| 19:41 lat | mean fitted ratio | held-out ratio | factor |
|---:|---:|---:|---:|
| 0.0 °N | 0.744 | 2.468 | 3.32 |
| 1.0 °N | 0.541 | 1.963 | 3.63 |
| 4.0 °N | 0.635 | 4.002 | 6.30 |
| 5.0 °N | 0.387 | 3.957 | 10.23 |
| 6.0 °N | 0.755 | 3.519 | 4.66 |
| **mean** | **0.612** | **3.182** | **5.20** |

**Observed 5.20. Expected from a correct model at this size, 4.67. The excess is
about one tenth**, and the simulation is an illustration of magnitude rather than
this nonlinear model's exact predictive variance.

### 11.4 What is withdrawn and what survives

**Withdrawn:** that the held-out 22:41 observation demonstrates the
single-course family cannot represent the real path. §4's "signature of a model
family that cannot represent the true path", and every restatement of it today
including on the Atlas, rest on a pattern a **correct** model produces at two
degrees of freedom.

**And the two findings were never independent.** The 2-degrees-of-freedom count
and the held-out "failure" are the same fact twice: six parameters fitted to
eight values predict poorly, so a held-out error is large. The first predicts the
second.

**Survives:**
- **The degrees-of-freedom count.** Arithmetic, untouched.
- **The raw values in physical units**, which are more informative than any ratio
  label: held-out +43 to +88 µs, positive at every admissible node; fitted −35 to
  +32 µs, scattering in sign.
- **The ordering across start states** — the southern end doing better than the
  northern — because that is a comparison *among candidates*, not against zero,
  and the prediction-variance inflation applies to all of them.

### 11.5 Terminology, corrected

Adopted, in two categories:

| case | correct description |
|---|---|
| fitted observation | *absolute residual ÷ assumed measurement scale* — **not** a standardised residual |
| held-out observation | *absolute prediction error ÷ assumed measurement scale* — **not** a predictive standardised residual |

Raw microsecond values stay visible throughout. No blanket replacement of "σ"
was made: some historical calculations legitimately use a Gaussian likelihood
scale, and context decides.

**Nineteenth correction of the day, and the most consequential. It removes the
result this project had the most confidence in.**

---

## 12. Correction to §11, and to the count this report was built on

Codex found two further errors, one of which is in the arithmetic this report
opens with.

### 12.1 The degrees-of-freedom count was wrong all day

The table in §1 lists five epochs. The 22:41 **BTO** is held out; its **BFO** is
not. So **nine** values enter the fit, not eight, and against six parameters that
is **three** nominal degrees of freedom, not two.

The error sat directly beneath the table that contradicts it, and "two degrees of
freedom" was published on the Atlas, defended through four separate corrections
today, and described each time as the one piece of unassailable arithmetic in the
programme.

Codex's independent route gives the same answer: 4 BTO + 5 BFO = 9 observations
against 6 parameters; or, conditioning the 19:41 BTO to solve longitude, 8
residuals against 5 free parameters. **Both give 3.**

**And three is nominal.** The effective figure depends on local identifiability,
active constraints, measurement dependence and how the common BFO offset is
handled. None of that is established here.

### 12.2 §11's conclusion was also wrong, and for the same reason

§11 reported a correct-model expectation of **4.67×** and concluded the observed
**5.20×** showed nothing. **That simulation ran at n = 8.** At the corrected
n = 9:

| | simulated (correct model) | actual | actual ÷ sim |
|---|---:|---:|---:|
| mean fitted | 0.440 | 0.612 | **1.39×** |
| mean held-out | 1.434 | 3.182 | **2.22×** |
| held-out ÷ fitted | 3.26 | 5.20 | **1.60×** |

**The observed gap is about 60 per cent wider than a correct model of this size
produces.** And as Codex notes, comparing only the *ratio* was itself a mistake:
both absolute magnitudes exceed the null, so ratio agreement would not have been
a validation even had it held.

### 12.3 The decomposition that is actually informative

The assumed timing scale is 21.939 µs, derived from a **stationary-aircraft**
experiment. DSTG's published **in-flight** figure is 29 µs. Re-expressing on the
in-flight scale:

| | on 21.939 µs | on 29 µs | vs correct-model null |
|---|---:|---:|---:|
| mean fitted | 0.612 | 0.463 | **1.05×** |
| mean held-out | 3.182 | 2.407 | **1.68×** |

**The scale choice accounts for essentially all of the fitted excess and none of
the held-out one.** That is the sharpest statement this report can currently
make, and it is neither of the two it made earlier.

### 12.4 What is not established

- **The predictive leverage at 22:41 specifically.** The simulation uses a
  generic design; two models with identical counts can have very different
  predictive variance at one epoch. The real value requires the actual model
  Jacobian with the 19:41 BTO conditioning, which has not been computed.
- **Independence.** The five candidate values are related outputs from one
  observation set that already passed selection screens — not five independent
  held-out trials, and their mean is not a validation sample.

### 12.5 The position this report now holds

**The 22:41 residual is an unresolved out-of-sample diagnostic.** Its raw
magnitude is established — +43 to +88 µs, positive at every admissible start
state, against fitted residuals of −35 to +32 µs that scatter in sign. **Its
predictive significance has not been calibrated under the actual model geometry,
conditioning, constraints and measurement dependence.**

It is neither a refutation of the single-course family nor explained away by
prediction variance. **Two opposite over-statements of it were published today,
in one afternoon, about one number.**

The south-to-north ordering across the unresolved set remains a **descriptive**
finding. Converting it into a preference would require the differing predictive
uncertainties and the selection effects, and has not been done.

**Twentieth and twenty-first corrections of the day. The twenty-first corrects
the nineteenth.**
