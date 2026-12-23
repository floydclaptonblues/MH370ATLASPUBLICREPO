# Independent audit of the flight-histories data archive

Date: 2026-11-10 (UTC). Auditor: this session (Claude), which did not assemble the package. The archive itself
remains outside this repository per the repository rules; this record preserves its identity and the audit results.

## Archive identity

- File: `MH370_Flight_Histories_Data.zip` (delivered by the assembling agent; audited copy on the investigator's
  computer at `Downloads/MH370_Flight_Histories_Data.zip`).
- Size: **249,256,676 bytes** — matches the recorded delivery size.
- SHA-256: **3d3e5c3e0a4768c29abbed5baa3720cdf58fd0317a2420c068558a69eb8fe0ed** — computed independently here;
  matches the recorded delivery hash. The delivered bytes are unchanged.

## Environment and scope

Extraction and all checks ran in the local Linux workspace on the investigator's computer (Python 3.10.12,
standard library only). **No flight propagation, weather, aerodynamic or SATCOM evaluation was run**; this is a
reproducibility audit of retained records. The included reader was executed unmodified.

## Checks and results

| check | expectation | obtained | result |
|---|---|---|---|
| Archive bytes / SHA-256 | 249,256,676 / 3d3e…e0ed | identical | **pass** |
| File manifest (`FILE_MANIFEST.csv`) | 274 entries | 274/274 SHA-256 and size match; 0 missing; the only file outside the manifest is the manifest itself (275 files total) | **pass** |
| Table inventory (`TABLE_INVENTORY.csv`) | 101 tables with recorded row/column counts | 101/101 match on direct re-count | **pass** |
| Branch lineage | 424 branches: 332 CL_MODEL_SUPPORT, 68 TERMINAL_FLOOR_EXIT, 24 REACHED_MACH_089_CEILING | identical | **pass** |
| Joined terminal rows | 173,780 total; 107,339 in the 68 floor-ending branches | identical on direct count of `complete_terminal_paths_424.csv.gz` | **pass** |
| Sample export 1 (floor-ending): `TB\|PRODUCTION\|U_T0720_M0.75_C190_TM0.67_J1\|+60\|108\|ROLLOUT_10S\|PINNED_RISE\|NOMINAL` | 5,605 rows (4,034 powered + 1,571 terminal), 117 columns, 18:22:12.000000 → 00:25:43.160210 | identical, counted directly from the written CSV | **pass** |
| Sample export 2 (lift-support stop): `TB\|PRODUCTION\|U_T0600_M0.75_C191_TM0.67_J2\|+60\|102\|CONST_BANK\|PART3_RISE\|NOMINAL` | 4,215 rows (4,038 + 177), 117 columns, 18:22:12.000000 → 00:19:55.499519 | identical | **pass** |
| Powered-to-onset boundary audit | 98 comparisons, all compared native fields bitwise equal | 98/98; max time, position, velocity, fuel and C_L deltas all 0.0 | **pass** |
| Terminal join checks | 1,624 joins, identical times and positions; small velocity/lift-vector differences at 112 joins | 1,624/1,624 identical time+position; 1,512 bitwise; 112 with differences bounded by 2.8×10⁻¹⁴ m/s (velocity component) and 1.1×10⁻¹⁶ (lift-reference component) — last-bit floating-point level | **pass** |
| Cross-check against this repository | floor-ending sample endpoint vs `TERMINAL_PATH_TO_SURFACE_CATALOGUE/CONTINUATION_OUTCOMES.csv` (commit `95d1b5a`) | end time 00:25:43.160 and longitude identical; latitude agrees to the 15th significant digit (−33.09898002481627 vs …28, a decimal-printing difference at the 10⁻¹⁴ degree level, sub-micrometre) | **pass** |

Both exports also reported `parent_to_terminal_time_difference_s = 0.0` and `new_model_evaluations = 0`, and the
exporter's own summaries agree with the independent row counts.

## Interpretation limits carried over

- The 98 powered-to-onset boundaries matched exactly **for the compared native fields**; the archive's own audit
  lists the untested fields. The 112 terminal joins with last-bit velocity/lift-vector differences are preserved as
  differences, so "connected histories" is not upgraded to "every field at every boundary bitwise identical."
- The 68 TERMINAL_FLOOR_EXIT endpoints are terminal **reporting** endpoints: the last propagated states at the
  lowest strict-ERA5 weather level (187–200 m WGS-84 ellipsoidal height, i.e. 218–226 m above the native model surface), with the original event labels attached. All
  qualifications of the path-to-surface catalogue (commit `95d1b5a`) apply unchanged.

## Verdict

The delivered archive is byte-identical to the recorded delivery, internally complete against its own manifests,
and its reader reproduces the recorded sample exports exactly; the figures quoted in the assembly report
(populations 98/24/6 → 128, 196, 424; 68/332/24; row totals; join bookkeeping) were each re-derived here from the
archive contents and match. No discrepancies found.
