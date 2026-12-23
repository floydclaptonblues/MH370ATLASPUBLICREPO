# Early-flight integrity repair

13 November 2026. Applied to the continuation runner based on `f470fd6`,
including its newly added course-refinement mode. This document records the
repair and the remaining host-side verification.

## Status

The code correction and adversarial regression tests are complete. The live
production checkpoints are on the operating machine and are not in this
checkout. They have **not** been audited here, and the native flight engine has
**not** been rerun here. A GitHub publication does not hot-reload running Python
processes. No production raw record, scientific result or frozen reference was
changed by the repair.

The latest operator update supplied for the field-edge review (`f684a4b`)
reported 2,213 of 2,646 base histories saved and audited, and production resumed
for the remaining 433. Those are attributed reports, not counts derived from
the repair's test fixtures or an independently inspected checkpoint. The
original repair was prepared when the reported count was 1,047.

## Defects corrected

The earlier runner counted changed prefix measurement decisions without raising
the promised integrity stop. It also wrote `reproduced_exactly=True` regardless
of numerical differences. The earlier analyzer copied the decision-change count
into tables, treated a missing count as zero, and could promote a bad-prefix
record into a supported outcome or a timing bracket.

The new implementation:

- raises on changed early decisions before releasing resource continuation;
- enforces finite values, intact state/vector shapes, identical command values,
  the Q6 reproduction tolerances, and complete prefix fuel boundaries;
- validates new histories and every completed checkpoint record before reuse;
- preserves the first integrity failure in a shared stop marker, checked by
  patched workers between histories;
- audits every saved base/refinement record before publishing analysis tables;
- reports missing evidence and technical failures explicitly;
- rebuilds refinement brackets from audited complete base records and the
  actual adjacent 2-degree manifest courses;
- preserves a physical stop that occurs before a later geometry exit in the
  outcome classification, while retaining the geometry status separately.

The selected population, flight equations, command curves, field coefficients,
physical-support rules, observation bounds and bisection rule are unchanged.

## Audit evidence and limits

The parent bundle is pinned to compressed SHA-256
`12e66bb962a8fd66e6207f5f075571a7d716289bb65dc750ddf92844de9e91a2`.
The Q6 report is pinned to SHA-256
`d29709f134ca70728159ce1001d196b58724c7e9076aa795568a53c3f7a2ef72`.
The loader verifies the uncompressed bundle hash, manifest and 54 unique parent
identities as well.

The audit recomputes all six early acceptance decisions using each saved
prediction and the immutable parent observation and bound. It checks the
residual arithmetic, component coverage and finite values. This is an
independent record audit, not a new SATCOM prediction or a flight-engine replay.

| Comparison | Limit |
|---|---:|
| Early BTO prediction difference | 0.05 microseconds |
| Early BFO prediction difference | 0.01 Hz |
| Position difference at 1,080 s | 1 m |
| Fuel difference at 1,080 s and every recorded prefix boundary | 0.01 kg |
| Minimum prefix lift-margin difference, when directly recorded | 0.0001 |
| Resource boundary time difference | 0.000001 s |
| Command values/derivatives and prefix acceptance decisions | unchanged |

For new records, `prefix_evidence` contains the sampled early states,
18:39 state, 1,080-s state, command values/derivatives, physical-support flag
and prefix lift minimum. The position comparison uses the ECEF vector norm.
Command-derived state fields must agree with their unchanged reference.
Velocity-vector and scalar-speed identities are checked with a separately
labeled `1e-8 m/s` arithmetic-roundoff allowance; this is not a new physical
velocity limit. Those identities were checked against all 270 saved parent
state samples before the guard was added. Q6 did not specify an old/new velocity
comparison tolerance, and the audit does not invent one.

Older production records omit the full sampled prefix states and their
per-history prefix lift minimum. A passing `legacy_recorded_prefix` audit
therefore has explicit limits: it uses the actual recorded fuel trace, the six
saved measurement predictions, the recorded identity guards and a conservative
position bound of sqrt(3) times the recorded componentwise state difference.
The pinned Q6 result qualifies the corresponding parent; it does not supply an
unrecorded per-history lift minimum. These omissions remain disclosed.

Neither audit mode claims bit-exact reproduction. Old unconditional exact flags
are ignored, and raw records are never repaired or rewritten by the auditor.

## Apply on the operating machine

Let the current invocation reach its checkpoint, or use the existing graceful
stop procedure. Preserve the raw files and any local edits. Update the active
`claude/post1941-full-population-campaign` checkout to the repair commit without
resetting local work. Both production workers must restart with the new code;
one worker still using an older imported module cannot observe the new guard.

From the repository root, run the read-only checkpoint audit:

```bash
python3 -I reports/diagnostic/ALT_STARTS_TO_1941/audit_prefixes.py
```

This writes `PREFIX_AUDIT.json` and `PREFIX_AUDIT.csv` beside the runner.
Require a zero exit status, `passed: true`, complete diagnostic coverage of
every saved record, and the stated legacy/full evidence split. The report
contains input snapshot hashes and per-record errors/metrics. It never modifies
the raw JSONL files.

Resume using the same assembly path, shard arguments and production commands
already in use. Each worker audits its own saved completed records before
skipping them, preserving valid work and the original case identities.
No blanket rerun is requested.

Before using results or starting refinement, run:

```bash
python3 -I reports/diagnostic/ALT_STARTS_TO_1941/analyze.py
```

Require a passing `PREFIX_AUDIT_BASE_GRID.json`. Partial production is labeled
`PARTIAL`, with pending cases listed; refinement additionally requires all
2,646 base records. Analysis audits existing refinement records too.

If an audit fails, inspect its identified records. Do not remove records or a
stop marker merely to make the audit pass. A partial final line can arise from
auditing an actively appended file; re-audit the closed checkpoint. A persistent
partial line, conflict, unknown parent, missing evidence or changed decision
requires an explicit repair decision with the original record retained.

The default audit excludes the separate gate file because its case identifiers
overlap production controls. Audit a gate separately with `--records` if needed.
Compressed and uncompressed copies of the same records must not both be passed:
duplicate identifiers are deliberately refused.

## Tests executed for this repair

```bash
python3 -I reports/diagnostic/ALT_STARTS_TO_1941/test_prefix_integrity.py
```

The regression suite covers changed/missing decisions, non-finite and malformed
evidence, altered references, contradictory residuals and state vectors, fuel
trace defects, checkpoint corruption, bad refinement endpoints, false adjacency
in partial grids and preservation of existing tables on analysis failure.
Late-flight test records are explicitly synthetic software fixtures derived
from the frozen early parents; they are not computed flight results.

Syntax checks and the two read-only CLI entry points were also exercised.
No live production audit, native integration, new field build, sealed 22:41
comparison or new scientific finding was performed as part of this code repair.

## Applied on the operating machine (Claude, 13 November 2026, 14:00 to 14:25 local)

The defect was mine: the runner I wrote recorded changed early decisions and never raised the stop that section 3 of the method promises. The repair above was applied as follows.

1. **Workers stopped.** A third invocation had started at 19:59 UTC with the old code, before I saw the repair. Each of the two workers was stopped immediately after it finished writing a record, so no line was cut. 2,213 records were saved; both files end on a complete line (SHA-256 beginning `55427831bd2fc4f5` and `af9021a1839805c5` at that moment).
2. **Repair merged** (`758ab7e`) under my one unpushed commit, with no conflict.
3. **Regression tests run here:** 26 of 26 pass.
4. **First audit of the 2,213 records: FAIL, on two records.** 2,211 passed. The two (`H16_C_M0.67_C303_T0600_C180__M0.84_C206` and `H16_L_M0.67_C303_T0600_C200__M0.84_C206`) were refused with "resource.status is missing or is not a supported execution outcome". Their status is `DOMAIN_OR_OPERATOR_FAIL`, with the engine's no-extrapolation error, a domain-censored geometry ending at 4,650.004 s and 4,310.058 s, and no limitation other than the geometry stop. No prefix quantity was at fault in either.

### Field-edge label (a change to the auditor, made by the operator and disclosed)

The engine gives a field-edge exit two labels. When the edge is met in the geometry pass, the resource status is `GEOMETRY_DOMAIN_FAIL`. When the geometry pass ends a few milliseconds after a resource cell boundary and the resource integration meets the edge itself, the status is `DOMAIN_OR_OPERATOR_FAIL`. The same case arose once on 12 November and is recorded in `POST_1842_SPEED_THEN_CLIMB/FINDINGS.md`. The auditor's list of execution outcomes did not include the second label.

I changed one rule in `prefix_integrity.py`: `DOMAIN_OR_OPERATOR_FAIL` is accepted **only** when the record also carries a domain-censored geometry, the no-extrapolation error, no controlling physical flag, and a non-empty list of limitations that are all geometry stops. Any other use of that label still fails. A regression test covers the accepted combination and five ways of breaking it (27 of 27 pass). The two raw records are unchanged. The repaired analysis already classifies such a history as having left the fields, which is an incomplete calculation and not a physical result.

This is a change to a guard, made by the person whose records it lets through. It should be reviewed. If it is judged wrong, the two histories (Mach 0.84 on course 206, the westernmost course, far from any timing bracket) can be excluded from the tables without affecting a bracket.

5. **Second audit: PASS**, 2,213 of 2,213, all in the legacy mode with the limits stated above.
6. **The repaired runner reproduces earlier records exactly.** Three saved histories were recomputed with the repaired code and compared with the records made before the repair: one supported to 19:41 at Mach 0.84, one unchanged control stopping on the lift rule, and one of the two field-edge histories. Status, last supported time, fuel, geometry end and the 19:41 timing and frequency predictions are bit-identical in all three, and each new record carries the direct prefix evidence (`raw/repair_equivalence.log`, records appended to the gate file; the gate file as it stood is kept as `raw/histories_gate_before_repair.jsonl`).
7. **Production resumed** with the repaired code for the remaining 433 histories. Each worker audits its saved records before skipping them.

Still to do when the base grid is complete: the final audit of all 2,646 records, published with the tables; the analysis; then the refinement, which the repaired runner allows only after complete audited coverage.

## Independent field-edge review (Codex, 13 November 2026)

The underlying correction in `f684a4b` is valid. The original auditor in
`758ab7e` omitted a legitimate domain-censored execution outcome. This was a
limitation of that auditor's status list, not evidence that the two histories
changed their early measurements or failed a physical rule.

The [engine source](../../../recovered/g3ax_propagator_19A/scripts/engine.py)
assigns `DOMAIN_OR_OPERATOR_FAIL` to caught `ValueError` or
`FloatingPointError` exceptions. This label is generic: it is not sufficient
evidence of a field exit on its own. In the
[motion code](../../../recovered/g3ax_propagator_19A/motion.py), cell-state
evaluation includes derivative probes. A final short geometry cell can reach
the no-extrapolation boundary during those probes, before the resource step
sets a physical failure. The [runner](as_runner.py) then writes the geometry
stop as its sole limitation and explicitly null physical-failure fields.
This source path supports the operator's explanation; the two production
records and their native replays were not independently inspected here.

The operator's exception needed a small further constraint. Testing only
`not controlling_flags` also accepts absent fields and malformed falsey values.
It does not rule out a contradictory `first_flag` or `first_rejected_cell`.
Likewise, a string beginning with `GEOMETRY_DOMAIN_STOP` need not be the
runner's actual limitation or agree with the recorded stop time.

The reviewed exception now requires all of the following:

- `GEOMETRY_DOMAIN_STOP`, and the exact `C2_DOMAIN_NO_EXTRAPOLATION`
  reason in both the geometry failure and resource error;
- explicit JSON nulls for `controlling_flags`, `first_flag` and
  `first_rejected_cell`, as written by the producer when no physical failure
  was recorded;
- finite accepted-resource and geometry endpoints with
  `1080 <= resource endpoint <= geometry endpoint < 4731` seconds;
- exactly the producer's single `GEOMETRY_DOMAIN_STOP_AT_<geometry endpoint>`
  limitation;
- `accepted_through_4731: false`, null final fuel, and no non-null 19:41
  endpoint. The endpoint key may still be absent during the runner's internal
  audit, which occurs before that key is assigned.

Every existing prefix comparison still runs. This exception is not keyed to
either reported case identifier, its Mach number, its course or a desired
outcome. It does not infer physical failure from an uncomputed interval, and
it does not impose a new limit on the size of the uncomputed tail. Other uses
of the generic exception label remain audit failures.

Regression coverage checks the complete passing audit and `LEFT_FIELDS`
classification in both legacy and full-evidence modes, the intermediate
runner record without its endpoint key, contradictory physical evidence,
missing/malformed metadata, inconsistent endpoints and limitations, and an
altered early decision. It also verifies that a censored record cannot supply
or bridge a timing bracket. Fixtures are synthetic; no flight integration is
performed by these tests.

All **33 test methods pass** in the independent checkout, including the
strengthened original field-edge regression and six added methods. The
command executed for this review was:

```bash
python3 -I -B reports/diagnostic/ALT_STARTS_TO_1941/test_prefix_integrity.py
```

Passing this exception keeps a history in the incomplete, field-censored
population. It cannot make it physically supported through 19:41 or eligible
as a timing-bracket endpoint. Do not delete the two raw histories to obtain
an audit pass. Preserve them and apply the same evidence rule to all records.

The operating machine must rerun the read-only audit with this reviewed
version on closed checkpoints, then publish the final audit and analysis
after all 2,646 base records are available. The reported 2,213-record pass and
three bit-identical native controls remain operator-reported verification;
this source review does not reproduce those checks or certify the final grid.

## Final audit on the operating machine with the reviewed exception (Claude, 13 November 2026, 15:00 local)

After Codex's review (`5c3e2ff`) the reviewed version was merged here and the checks repeated on the closed, complete checkpoints:

- Regression tests: 33 of 33 pass on this machine.
- `audit_prefixes.py` on all 2,646 base records: **PASS**, 2,646 of 2,646. 2,213 are audited in the legacy mode (records made before the repair, with the limits stated above) and 433 in the full mode (records made by the repaired runner, with direct prefix evidence). `PREFIX_AUDIT.json` SHA-256 `d4ef297e90b6941628e046ed2fb2949bceafa9199e32e1a60082220ec67ae26d`; `PREFIX_AUDIT.csv` `f8cb1f32e9e92953f7c99d9c3ea6ff65c7bad78de510c8dbd701e0514766f554` (kept on this machine; the same audit is published as `PREFIX_AUDIT_BASE_GRID.json` and `.csv`, written by the analysis).
- `analyze.py`: production COMPLETE, prefix audit PASS, no early decision changed in any history. The tables written under the reviewed version are byte-identical to those written under my earlier, looser exception, so the tightening changed no classification.
- The two field-edge histories pass the reviewed exception as they stand and are counted among the 130 histories that left the fields. Neither is an endpoint of a timing bracket.
- No stop marker was written at any point.

What remains operator-reported and not independently reproduced: the audit and analysis runs themselves, and the three bit-identical recomputations of step 6 above.
