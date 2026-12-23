# Flight-state catalogue, version 1.1 (12 November 2026)

One queryable record of what the flight calculations already produced, built under `MH370 Flight-State Grid — Compilation Directive v1.0`. It joins planned configurations, their outcomes, every returned flight with its fitted turns, the states and fuel at the handshake epochs and at fuel exhaustion, every completed terminal response with the physics saved at the final transmissions (speed, mass, lift, drag, bank, temperature), the terminal-treatment flags and the numerical checks. It lists precisely which quantities were calculated but not saved.

**Version 1.1** (after Codex review) adds the campaign's record store, read through `safe_projection.py`, which steps over the withheld 22:41 content without decoding it.

**Population.** The whole declared grid and every imported record are the analysis population. A latitude–longitude box is an optional filter on the results (`box`, `geography --box`); it selects, ranks and excludes nothing.

**What it is not.** Rows are records of computations. Their density is not a probability distribution, the catalogue does not enclose every physically possible flight, and its states are airborne model states at 00:19:29 and 00:19:37 UTC, not impact positions. No value is interpolated.

## Use

```
python3 -I query_catalogue.py              # DEFAULT: whole-grid report (GLOBAL_REPORT.md + GLOBAL_*.csv); no geographic filter
python3 -I query_catalogue.py geography    # compatible extremes by experiment and terminal treatment (add --box --lat .. --lon .. for an optional region)
python3 -I compile_catalogue.py            # rebuilds flight_state_catalogue.sqlite from the pinned commit (about 10 s; needs git history containing 31b6b16)
python3 -I query_catalogue.py box --lat -33 -32 --lon 94 96 --epoch 00:19:37 --csv out.csv
python3 -I query_catalogue.py speed --arrival 3
python3 -I query_catalogue.py fuel --arrival 9
python3 -I query_catalogue.py failure --mach 0.65
python3 -I query_catalogue.py coverage
python3 -I query_catalogue.py lowmach
python3 -I query_catalogue.py gaps --field drag
python3 -I query_catalogue.py flight --id 'FPC|A03_M0.6550_CS14397.000#R0'
python3 -I safe_projection.py selftest
```

The database (27 MB) is generated output and is not tracked in git; rebuilding gives identical rows (content digest in `COMPILATION_VALIDATION.json`). It opens in any SQLite browser; every query can also write a CSV for LibreOffice.

## Files

| File | Content |
|---|---|
| `compile_catalogue.py`, `ingest_records.py`, `query_catalogue.py` | compiler (two stages) and queries |
| `safe_projection.py` | byte-level projector for mixed records, with its synthetic-sentinel self-test |
| `SOURCE_MANIFEST.json` | the sources read (15 summaries, 14 record files, 2 interpretation files, 1 declared kernel constant) (commit, path, git blob, SHA-256) and the sources deliberately not opened |
| `DATA_DICTIONARY.md` | tables, fields, units, conventions |
| `FIELD_AVAILABILITY.csv` | every field group: available, derivable, missing or blocked, with the remedy |
| `GLOBAL_REPORT.md`, `GLOBAL_*.csv` | the default analysis: all 5,750 configurations, all flights, compatible geography by treatment, stop reasons, what is uncomputed |
| `COVERAGE_REPORT.md` | what is in, what reconciles, what is not covered |
| `MISSING_DATA_AND_REPLAY_MANIFEST.csv` | per flight: missing fields and the smallest remedy. Nothing in it has been executed |
| `COMPILATION_VALIDATION.json` | 59 checks, table digests, reproducibility; the compiler exits non-zero if any fails |
| `EXAMPLE_BOX_32-33S_94-96E_0019_37*.csv`, `EXAMPLE_FLIGHT_*.txt`, `EXAMPLE_SPEED_ARRIVAL_03.csv` | example queries |

## What was and was not done

Read, all through `git show` at commit `31b6b16`: 15 allowlisted published summaries; 14 record files of the campaign (cell, extension and terminal-response records) through the projector, in which 278 withheld spans were stepped over undecoded; one constant from the kernel source text; two interpretation files (identity only). Not done: no flight propagated, no optimiser, no campaign code imported or run, no withheld value decoded, the per-evaluation ledger and the older stage archives not opened, no existing result, policy or published page changed, no glide or breakup modelling.
