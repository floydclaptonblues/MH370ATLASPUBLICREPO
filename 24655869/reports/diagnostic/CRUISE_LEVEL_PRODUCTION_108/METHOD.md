# Cruise level after 19:41 for all 108 accepted arrivals: method

13 November 2026. Fixed for review before any code is run. This commit holds the method, the complete manifest and the reporting definitions. **Nothing has been computed: no gate, no search.** The runner and its offline tests will be committed and reviewed next, and the gate is run only after that.

## Purpose

To catalogue, for every accepted arrival at 19:41:03 and every tested cruise level, whether the declared search returns a flight that is supported by the performance model, meets the timing measurements at 20:41:05, 21:41:27 and 00:11:00, and still has engines running at 00:11:00.

How to read the catalogue:

- **A returned flight is an example that works** under the model and the stated assumptions.
- **A completed search that returns none describes that search.** It does not establish that every possible flight would fail.
- The comparison of interest is each arrival's climbs against **its own unchanged-level control**.

## Scope

| Part | This run |
|---|---|
| Starting states | All 108 accepted arrivals, each from its own exported record, with its own fuel and mass |
| Levels | The unchanged-level control at the arrival's own pressure, plus climbs to 300, 275 and 250 hPa where the target is at least 5 hPa lower in pressure than the incoming level |
| Speed | The arrival's own commanded Mach (0.67, 0.75 or 0.78), held from 19:41:03 to the end |
| Climb | Begins at 19:41:03; quintic pressure transition lasting the pressure-altitude difference divided by 300 ft/min |
| First turn | Two independent one-sided searches: 0 to 20 degrees left and 0 to 20 degrees right, each with its own full allowance |
| Second turn | Start 4,500 to 6,300 s after 19:41:03; course change 0 to 32 degrees (signed -32 to 0); unchanged |
| Accepted flight | All three timing residuals within 43 microseconds; supported throughout by the performance model and the experiment's rules; fuel remaining at 00:11:00 |
| Continuation | Every accepted flight continued until the fuel runs out or 00:40:00 |
| Other settings | Fuel-flow multiplier 1.000; realised Mach at or above 0.55, bank at or below 35 degrees, crab at or below 30 degrees; aircraft model, calibration and weather as in the pilot |

**424 configurations**: 100 arrivals with four and 8 with three. For the 8 arrivals at 300.9 hPa the 300 hPa target is excluded by the 5 hPa rule; it is not run and not counted as a result. **848 one-sided searches.**

Not in scope: climbs beginning later than 19:41; levels other than these; any change of speed; the response after fuel exhaustion; the final transmissions.

## Manifest and order

`build_manifest.py` writes, from the exported 19:41 records:

- `ARRIVALS_108.csv`: the 108 arrivals in execution order, with group, state, fuel and mass.
- `PRODUCTION_MANIFEST.csv`: the 848 searches in execution order, with every input.
- `MANIFEST_SUMMARY.json`: counts and hashes.

The manifest and its inputs are hashed into the run's revision, and the resolved configurations are compared with the manifest every time they are loaded. A changed input invalidates the gate.

**Order.** Arrivals are taken round-robin from the six incoming pressure-and-speed groups (30, 30, 20, 20, 4 and 4 arrivals), so that a run stopped early leaves a subset balanced across groups. Within a group the pilot's arrival is first, then the others in sorted order of identifier. Within an arrival: control, then 300, 275, 250 hPa. Within a configuration: left, then right. The order does not use any result.

**Two tranches.** Tranche 1 is the six pilot arrivals (22 configurations, 44 searches). Tranche 2 is the other 102. Tranche 2 is dispatched only after tranche 1 has finished and passed its regression (below).

**Two processors.** Each takes the next arrival in the list when it is free. An arrival is computed whole on one processor. No result depends on which processor computed it.

## Search, per side

The pilot's search, unchanged, as run in the two-direction experiment:

- **First turn.** Flights to 20:41 at five samples (left: 20, 15, 10, 5, 0 degrees; right: 0, 5, 10, 15, 20), then bisection wherever neighbouring samples have 20:41 residuals of opposite sign, to 0.1 microsecond. At most 96 short flights per side. A starting point is a bisected value, or a sample within 1 microsecond; if there is none, the best sample within 43 microseconds is used. With no starting point the side ends there.
- **Second turn.** From each starting point: a grid of 3 start times by 9 angles (25 distinct flights), then up to 8 local refinements. At most 160 full flights to 00:11 per side.
- **Starting values carried over.** As in the pilot, a search may take up to two extra starting values from finished configurations of the same arrival, nearest level first. Here they are taken from the same side only. Nothing is carried between arrivals or between sides. Each record lists the starting values it was given.
- A flight needed by both sides (zero first turn) is computed once and counted in each side's limit.

Every accepted flight is continued to fuel exhaustion or 00:40:00. "Powered to 00:40" is stated only when the recorded times reach 17,937 s.

## What is reported

The tables keep the following as **separate fields**. No single label stands in for them.

**Per direction of a configuration:**

| Field | Values |
|---|---|
| Coverage | Finished; partly executed (with the phase and the reason it stopped); not started; blocked |
| Ending | Accepted flight found; accepted flight only on an end of the searched range; no starting point (samples supported, none within 43 microseconds at 20:41); starting point found, no accepted flight (supported full flights, none within the band); fuel exhausted before the fit time on every trial flight; stopped at an aircraft limit of the performance model; stopped at a rule of the experiment; left the weather area; failed to execute; mixed (listed) |
| Stage of the ending | First turn, or full search |
| Limits | Whether the short-flight or full-flight limit was reached; grid points not evaluated, refinements not started, starting values not used |
| Samples | The 20:41 residual at each first-turn sample; the starting points |
| Trial-flight detail | Earliest and latest fuel exhaustion among trial flights that ran out before 00:11; for stops at a limit, the time, height, mass, Mach and margin at the first rejected stage |

**Per configuration:**

| Field | Meaning |
|---|---|
| Accepted flight exists | At least one accepted flight was returned by either direction |
| Accepted flight not on a range end exists | At least one of them lies on no end of the searched range |
| Both directions finished | From the coverage log, not from the presence of a record |
| Summary | One of: accepted flight found; accepted flight only on a range end; no accepted flight in the completed search; coverage incomplete; blocked. Each direction's ending is shown beside it. |
| Numerical check | Per direction: resolved, unresolved (with reason), incomplete, not performed, none owed |

A direction's useful result stays visible whatever the other direction does. In particular "no starting point on the left; fuel exhausted on every trial flight on the right" is reported as exactly that, under the summary "no accepted flight in the completed search". This replaces the label "directions end differently" used in the two-direction experiment, and is a declared change of reporting, not of computation.

**Ends of the searched range:** a first turn of 20 degrees left or right; a second turn of 0 or 32 degrees; a second-turn start of 4,500 or 6,300 s. Zero first turn is interior when both directions of the configuration are finished.

**Per accepted flight** (`solutions` table, every returned flight kept): direction; turn values; which range ends it lies on; three timing residuals; state and reported frequency residual at the three fitted times; fuel at 00:11; how the continuation ended; fuel exhaustion time, relative to 00:11:00 and to 00:19:29, and position; whether it was the flight repeated at half step and the result.

**Distinct flights.** The existing numerical-equivalence rule is applied inside one side's search only: two converged solutions are one flight when their turn values agree within 0.00001 degrees and 0.01 s, and their states at the three fitted times and at fuel exhaustion agree within 0.1 m, 0.001 m/s, 0.01 kg, 0.01 s and 0.01 microseconds. Across the two sides, flights are the same only when their commands are identical, which happens for a zero first turn. Every other accepted flight is kept as its own history, including zero-turn variants.

**Fuel exhaustion times are reported outcomes.** Closeness to 00:19:29 is not used to select, rank or reject anything in this run. Compatibility with the final transmissions needs the aircraft-response and measurement tests, which are separate.

## Measurements

- Timing at 20:41:05, 21:41:27, 00:11:00: fitted.
- Frequency at those times: reported, not used.
- 22:41: not a measurement epoch. No prediction is evaluated there; the integration boundary at that time is kept; a guard refuses a request, and its count must be zero in the gate, in every finished search and in the checks. No record holds a 22:41 entry. The status of that measurement is in `../HOLDOUT_2241_DISCLOSURE/DISCLOSURE.md` and is unchanged by this run.

## Regression against earlier work

Enforced, not only reported.

| Compared | With | Criterion |
|---|---|---|
| Left-side search of each of the pilot's 22 configurations | The pilot's committed tables | Every compared value equal: search status, numbers of short and full flights, number of returned flights, and for every returned flight its turn values, timing residuals, states at the three fitted times, fuel at 00:11 and fuel exhaustion time and position |
| Right-side search of the five configurations of the two-direction experiment | That experiment's committed tables | The same, where the starting values carried over are the same as in that experiment; where they differ, the comparison is reported with its differences and is not a pass condition |

Each comparison is made when its search finishes, and the audit is saved. A failed comparison blocks its configuration (records kept, rows in tables marked as blocked) and **stops tranche 2 from being dispatched** until it has been investigated and reported.

## Gate, before any search

Each attempt uses its own empty ledger, tested before any gate flight.

1. Pinned hashes of the search and engine files and of the earlier experiments' tables; the resolved configurations equal the manifest.
2. The four historical controls of the 12 November campaign are reproduced exactly.
3. The preserved Mach 0.78 zero-turn flight is reproduced exactly from its commands.
4. **Each of the 108 arrivals**, started in the later-flight engine, reproduces the state, mass and acceptance decision recorded for it in the handoff qualification: latitude and longitude equal; height within 0.1 m; velocity within 0.001 m/s; predicted timing within 0.01 microseconds; predicted frequency within 0.001 Hz; mass within 0.000001 kg.
5. **The first flight of each of the 424 configurations** (zero first turn, to 20:41) is accepted by the input checks. A stop at an aircraft limit is an outcome and is recorded; an input refusal or technical failure fails the gate.
6. The guard refuses a prediction at 22:41 and its count is zero.

## Numerical check

Fixed before production. For every finished direction whose ending is "accepted flight found", the first distinct returned flight that is not on a range end (ordered by first-turn angle, second-turn time, second-turn angle) is repeated at half the integration step: to 00:11:00, where the position must agree within 1 m; and to 00:40:00, where both runs must end in the same computed way, with fuel exhaustion times within 1 s.

The list of owed checks is drawn up before any is run, in manifest order. Every owed check gets an entry: resolved; unresolved with its reason; no selectable flight; incomplete at the ceiling, with the leg; not performed. Checks of a blocked configuration are recorded as not performed.

Scope: one flight per direction with an accepted flight. The other returned flights are not repeated.

## Computation

One account for the gate, the searches, the continuations and the numerical checks. Every flight is reserved before it is computed and charged afterwards; an interrupted flight is charged its full reservation and repeated.

| Ceiling | Seconds |
|---|---:|
| Gate | 3,000 |
| Searches and continuations | 372,000 |
| Numerical checks | 25,000 |
| **Total, not raised** | **400,000** |

400,000 s is 55.6 hours on two fully occupied processors. It is a ceiling, not a forecast.

Assumptions behind it:

- The pilot's left-only searches averaged 445 s per configuration (22 configurations).
- In the two-direction experiment the right side added 415 s per configuration on average (5 configurations). Those five were chosen because their first turns were near zero or to the right, so that figure is likely high for the population; a right side with no starting point costs about 12 s.
- 424 x (445 + 415) = 364,640 s for searches and continuations if every configuration cost as much as that sample. The expectation is lower. Neither figure is a measurement of the population.
- A numerical check cost about 31 s in the two earlier experiments; 25,000 s allows about 800, against at most 848 directions.

**If a ceiling is reached:** the search ceiling stops dispatch; the arrival in progress is recorded as partly executed with its phase, and the arrivals after it as not started. Because of the round-robin order the finished arrivals are balanced across groups. Numerical checks not reached are recorded as not performed. The findings then report what was finished, what was partly executed and what was not started, by group. Nothing is relaunched beyond the ceiling.

## Durability

The run will take one to two days and this machine restarts without notice. Finished work is therefore saved off the machine as the run proceeds: when an arrival finishes, its search records and flight ledger are compressed into one file under `checkpoint/` and committed and pushed. After a restart, or on another machine, the run resumes from those files; a flight in progress at the interruption is repeated and charged.

These files are machine records, about 25 MB in total when the run is complete. They hold no 22:41 entry. They are committed because without them a restart could lose days of computation; this is the practice of the 11 to 13 November campaigns.

Every stored evaluation carries the revision, a hash of the runner, the pinned files, the manifest and the inputs. Nothing computed by another revision, including the pilot and the two-direction experiment, is reused: the six pilot arrivals are computed again.

## Stop rules

- Limits per side: 96 short flights, 160 full flights.
- Ceilings as above.
- A failed regression in tranche 1 stops tranche 2.
- A request for a prediction at 22:41 stops the run.
- No arrival, level, speed, range or rule is added or changed after results are seen. Anything of that kind is a new, separately declared experiment.

## What this will not show

- That a configuration with no accepted flight has none outside the searched turns.
- Anything about later climbs, intermediate levels or changes of speed.
- Where a flight ends: positions are airborne model states, not impact positions.
- Compatibility with the final transmissions, or with the 22:41 measurement.
- A probability for any flight. The number of accepted flights in a region of the catalogue is not a probability.

## After this run

Intermediate levels and later climbs are to be chosen from the population results: from the accepted flights and from the clearly described endings of the searches that returned none. They will be separately declared, with their own questions stated (survival to 00:11, and fuel exhaustion near 00:19, are different questions).

## Amendment 1: the runner package (14 November 2026, before any gate)

After Codex's review of `d270e79`. The scope, the checkpoint exception and the ceilings (3,000 s gate, 372,000 s searches and continuations, 25,000 s numerical checks) are as stated above and were confirmed. **Nothing has been run.** This amendment adds the runner, its rules and 33 offline tests, and corrects three things.

### Corrections

1. **Manifest hash.** The first summary recorded a hash of `PRODUCTION_MANIFEST.csv` taken while the file was still being written. The builder now closes every file before hashing, then re-reads the files and refuses if any hash or any row differs. The manifest itself is unchanged; its hash is `16538da5...e0fc`. `build_manifest.py --verify` repeats the check, and the runner runs it every time the manifest is loaded.

2. **Charges of unfinished arrivals.** A record file written only when an arrival finishes would lose the account of flights already computed inside an unfinished arrival. The run now keeps a second, conservative account that is committed and pushed (`checkpoint/<revision>/ACCOUNT.json`):
   - before the gate, before each arrival and before the numerical checks, a reservation for that block of work is published;
   - no flight is computed unless the published reservation of its block covers everything charged to the block so far plus that flight's own reservation, including its one permitted retry; when it would not, the reservation is extended by 6,000 s and published first;
   - when a block ends, its reservation is replaced by what it used, published with its compressed records. An arrival stopped by the ceiling is settled the same way and keeps its incomplete status;
   - if the local records are found missing at a restart, every outstanding reservation is charged in full as lost, the published records are restored, and the local account restarts from the durable total.

   The durable total is therefore never less than what was used, and a restart cannot give budget back. If a reservation cannot be published, the block does not start.

3. **Gate references for the 108 arrivals.** The gate compares each arrival with the state, measurement predictions and acceptance decision recorded for it **in the later-flight engine** by the handoff qualification. Those are the right references for tolerances of 0.1 m and 0.001 m/s; the upstream height differs from them by several metres, which that qualification documented. `HANDOFF_REFERENCE_108.json` is an extract of the existing records (no new computation), hashed into the revision. The extract reproduces the pilot's six references value for value and agrees with the committed comparison table for all 108.

### Wording made exact

- **Order.** Round-robin dispatch spreads the work across the six groups. It does not guarantee that the arrivals finished at an early stop are a representative sample: groups differ in size (30, 30, 20, 20, 4, 4), the two small groups are exhausted after four rounds, and arrivals take different times. An early stop is reported by group with what finished, what was partly executed and what was not started, and no claim of representativeness is attached.
- **Flights on a range end.** An accepted flight that lies on an end of the searched range stays in the tables with its flag and counts toward "accepted flight exists". It is outside the numerical-check selection rule: a direction whose accepted flights all lie on range ends owes no check, and none of those flights is repeated at half step.
- **Guard self-test.** The gate makes one deliberate request for a prediction at 22:41 before any flight, to show that the guard refuses it. That request is counted on its own and the counter is then set to zero. The requirement on the computation (no request at 22:41 in any gate flight, search or check) is evaluated on the counter after that.

### How the package enforces the method

- `PINNED.json` holds the hashes of the earlier experiments' files this run uses. The revision is a hash of those, the runner, the rules, the durable-account code, the manifest builder, the manifest, the arrival table and the handoff references. A change to any of them invalidates the gate.
- Each gate attempt has its own numbered ledger, tested to be empty before any gate flight. Earlier attempts and their charges are kept.
- The right side of a configuration is dispatched only after its left side has finished and, where it has a reference, reproduced it. Tranche 2 is dispatched only when all 44 searches of tranche 1 have finished with no required comparison failed or missing.
- Starting values are carried over as in the pilot, within one side of one arrival; each record lists what it was given. The comparison with the two-direction experiment is a pass condition only where that list is empty, as it was there.
- The numerical checks are listed before any is run and each gets one entry: performed (resolved or unresolved), no selectable flight, blocked, incomplete at the ceiling with its leg, not performed, or not yet performed after a pause.
- Tables: `PROD_CONFIGURATIONS.csv`, `PROD_DIRECTIONS.csv`, `PROD_SOLUTIONS.csv`, `PROD_SUMMARY_BY_GROUP_AND_LEVEL.csv`. A configuration with a failed required comparison goes to `PROD_BLOCKED_DIAGNOSTIC_*` instead. Trial-flight fuel exhaustion times and limit-stop details are columns of the direction table from the start.

### A fact about the population, recorded before the run

Measured from the manifest, not from any flight: within each of the six groups the arrivals at 19:41:03 differ by about 30 kg of fuel (about 20 seconds of flight), about 0.3 degrees of latitude, 0.02 to 0.03 degrees of longitude and about 0.5 degrees of course. All were steered onto the 19:41 timing ring at the same speed and level. The expectation is therefore that most arrivals will repeat their group's pilot result closely, with the configurations that were marginal in the pilot the likeliest to differ. This is stated so that such a result, if it appears, is not presented as 108 independent confirmations. It does not change the scope, which is all 108.

## Amendment 2: accounting, restart and stop enforcement (14 November 2026, before any gate)

After Codex's review of `68baf56`. **Nothing has been run: no gate, no flight.** The scope (all 108 arrivals, both first-turn directions), the ceilings (3,000 s gate, 372,000 s searches and continuations, 25,000 s numerical checks) and the permission to commit this experiment's compressed records are unchanged. The search, the acceptance rule, the regression conditions and the numerical-check rule are unchanged.

The review confirmed the manifest and handoff-reference corrections of Amendment 1, and showed by offline reproduction six ways in which the runner did not enforce what this method promises about the account, restarts and the 22:41 stop. Each is repaired below and has offline tests in `test_prod.py` (55 tests; the tests of the six repairs and the two reporting corrections were also run against the code with each defect put back, and fail there). Two reporting corrections and a correction to the population paragraph of Amendment 1 follow.

### Six repairs

1. **One account transaction at a time.** Two processors could each read the published account, add a reservation and write it back, and one reservation would be lost. Reading the account, changing it, publishing exactly that state and confirming it now happen under one lock shared by all processes. This covers opening the account, reserving, settling, recovering after a loss of local files and recording a stop. Test: two processes making five reservations each at the same moment leave all ten in the account.

2. **Only a state confirmed on the remote counts.** If a push failed, the new reservation stayed in the local file and a resumed run could compute on it. A change whose publication failed is now pending: every later operation first confirms it (the local file is identical to the remote copy, or it is published now) and refuses if it cannot. A block cannot be opened, extended or resumed on an unconfirmed state. A settlement whose publication failed is confirmed together with its record file and is not added a second time.

3. **Every flight attempt is charged by its own identity.** An attempt that timed out was charged to the local account, but if its one retry could not be reserved the durable account never received it. Each attempt, including a retry, is now admitted against the block's published reservation before it is computed, recorded as started, and recorded as ended with what it used, under its own identifier; nothing is derived from differences of shared totals. An attempt in progress when a process stops is charged what was reserved for it when the block is next opened.

4. **Stage allowances and lost reservations are in the account.** The three allowances (3,000 / 372,000 / 25,000 s) are stored in the published account, and a reservation is granted only from what remains of its stage: settled, lost and still-reserved seconds all count. They no longer depend on any local file. Every command that can compute (gate, launch, checks) first reconciles a loss of local files: every outstanding reservation is charged in full to its own stage, and only then can anything new be reserved. So losing the local files cannot renew the 25,000 s of the checks, and a repeated gate cannot leave out what an interrupted gate had reserved.

5. **Every file the flight calculation loads is part of the revision.** The engine imports `POST_1941_MACH_SCHEDULE_0011/schedule_runner.py`, which supplies the fuel-flow scale (1.0), and that file was not hashed. `engine_deps.py` now records, in a fresh process and without computing a flight, every module imported and every data file opened while the engine, its performance tables and its weather fields are loaded: 21 code files and 14 data files (248.8 MB), listed with their hashes in `ENGINE_DEPENDENCIES.json`. All of them are hashed into the revision each time it is computed, so a change to any of them invalidates the gate. The gate, each processor and the checks also refuse to compute if a module is in use that is on no frozen list. That list is made without computing a flight, so it cannot contain a file that is first opened during one. The gate therefore records every file read while each of its flights is computed, and fails if any of them, or any module imported by the end of the gate, is on no frozen list. The frozen list names ten of the code files by their absolute location in the read-only flight-model checkout on this machine; on a machine where that checkout is elsewhere the revision would differ and the gate would have to be repeated.

6. **A request at 22:41 is a shared, durable stop.** The guard refused the request, but the stop reached only the processor that made it, did not survive a restart, and could be absorbed by the inherited code as an ordinary failed flight. Now, as soon as the guard has counted a request, a fatal stop is written locally and into the published account. It is raised in a form the inherited error handling cannot absorb. Every processor checks for it before each flight attempt, so the other processor stops at its next attempt even when its own reservation has room. The gate, launch and check commands refuse to start while it stands. It is a different record from the ordinary pause file and is not removed by a relaunch. Only `prod.py --resolve-fatal "what was found and decided"` lifts it, and that decision is written into the published account beside the stop.

### Durability details changed with these repairs

This replaces the sentence of Amendment 1 that said a reservation is extended by 6,000 s.

- Reservation steps: 1,000 s for the gate, 3,000 s for an arrival, 3,000 s for the numerical checks.
- Whenever a block's reservation has to be extended, what the block has used so far is settled and its records so far are published first, then the next step is reserved. This applies to arrivals as well as to the gate and the checks. A loss of local files therefore costs, per block open at the time, at most one step charged as lost plus the repetition of the work done since that block's last settlement.
- A consequence that is accepted, not hidden: if a gate attempt is interrupted late and the local files are lost, what remains of the 3,000 s may not cover a complete repeat of the gate. The allowance is not raised by the runner. That case would come back for review.
- The run will add roughly 500 small commits to the branch (account states and compressed records). The records remain of the order of 25 MB in total.

### Two reporting corrections

- **A flight returned by both directions is one flight.** The two directions share the zero-turn flights, so both can return the flight with the same commands. The configuration table now counts each flight history once (identical first turn, second-turn time and second-turn angle), and reports how many were returned by both directions. Both directional records are kept, each direction keeps its own numerical-check obligation, and the solutions table names the identical flight of the other direction. A nearby variant with different commands remains a separate flight.
- **Stop details of a reused flight are reported for every direction that used it.** A flight computed for one direction and returned from the cache to the other has no ledger entry under the second direction, so its stop time, height, mass and lift margin were missing from that direction's row although its outcome had been used. The runner now records each such reuse, and the analysis attaches the flight's ledger entries to every direction that used it, with a count of the entries attached this way. No flight is recomputed for this.

### Correction to the population paragraph of Amendment 1

That paragraph gave one set of figures for all six groups. Measured from `ARRIVALS_108.csv` (largest minus smallest within each group, at 19:41:03):

| Incoming group | Arrivals | Fuel | Latitude | Longitude | Course |
|---|---|---|---|---|---|
| 25,700 ft, Mach 0.67 | 30 | 29.76 kg | 0.3096 deg | 0.0209 deg | 0.6250 deg |
| 25,700 ft, Mach 0.75 | 30 | 30.27 kg | 0.3090 deg | 0.0307 deg | 0.5625 deg |
| 27,800 ft, Mach 0.67 | 20 | 29.30 kg | 0.2893 deg | 0.0214 deg | 0.5000 deg |
| 27,800 ft, Mach 0.75 | 20 | 29.72 kg | 0.2887 deg | 0.0254 deg | 0.4688 deg |
| 30,000 ft, Mach 0.75 | 4 | 32.94 kg | 0.0261 deg | 0.0036 deg | 0.1250 deg |
| 30,000 ft, Mach 0.78 | 4 | 32.93 kg | 0.0265 deg | 0.0025 deg | 0.1250 deg |

The fuel span of about 30 kg holds in all six groups. The spans of about 0.3 degrees of latitude and about 0.5 degrees of course describe the four large groups only; the two groups of four arrivals are much narrower in position and course.

What this supports and what it does not:

- It makes it reasonable to expect many similar outcomes within a group. It does not establish that the other arrivals have the pilot arrival's outcome, least of all near a fuel or search boundary. The pilot's Mach 0.75 flight from 25,700 ft to 31,900 ft had about 33.5 kg of fuel at 00:11 and ran out about 18 seconds later; other arrivals of that group start with up to 28.05 kg less fuel than the pilot arrival. Their positions, courses and fitted commands differ as well, so this does not show that they fail; it shows that their classification cannot be assumed.
- The arrivals with the extreme fuel and the arrivals with the extreme positions are different arrivals, so a small selection would not bound the variation.
- The run catalogues the outcomes of these 108 related starting states under the declared search. Repeated outcomes describe how stable that catalogue is. They are not independent confirmations and will not be presented as such, and counts of arrivals are not probabilities.
- This package runs the 108-arrival manifest only. The builder, the runner and the gate require 108 arrivals, 424 configurations and 848 searches; a smaller selection would need its own selection rule and its own frozen manifest.

## Amendment 3: three confined repairs and one table count (14 November 2026, before any gate)

After Codex's review of `389296e`. **Nothing has been run: no gate, no flight.** Scope, ceilings, manifest, search and acceptance rules are unchanged. The review accepted the repairs of Amendment 2 in the cases it checked, and the three additions (in-progress settlements, the gate's file-read audit, the test of the real git publisher). It found three remaining gaps and one wrong count. Offline tests: 66, all passing. The tests of each repair in Amendments 2 and 3 were run against the code with that defect put back, and fail there; the change to how the dependency list is collected was checked by collecting without it, which leaves the seven files below off the list.

1. **A fatal stop recorded on top of an unpublished settlement could publish the settlement without its records.** If a settlement failed before git had committed anything, and a fatal stop was recorded next, the stop was published with the settlement's charge but without the settlement's record archive, and the account then counted as confirmed. The list of record files that go with a state was kept beside the account and was overwritten by the stop. That list is now a field of the account state itself (`records`). Whoever publishes a pending state publishes the files it names in the same commit, and a change made on top of a pending state carries the list forward, so a state cannot reach the remote without its records. The stop still takes effect at once, published or not. If a named record file no longer exists when a pending state is published, that is written into the account's log instead of being passed over. Tests: the reviewer's case with the real publisher (a git index lock, then a fatal stop) now leaves the charge, the stop and the archive on the remote together; the same with a second failed publication; a missing record file.

2. **The historical control inputs and the gate's reference files were outside the frozen identity.** The four historical controls of the gate are computed from a historical population and stored control histories, and compared with two files of recorded fuel-exhaustion states. None of these was hashed, and the gate read the two reference files outside the window its audit watched.
   - The dependency list is now collected through the inherited runner's own input loading, not the engine alone. It adds seven files: `POST1941_SPEED_CLIMB_ENVELOPE/INCOMING_POPULATION.csv`, `NEW_BRANCHES_SCHEDULE_0011/raw/arrivals_0.jsonl` and `arrivals_1.jsonl`, `NEW_BRANCH_TWO_TURNS_0011/raw/histories_0.jsonl` and `histories_1.jsonl`, `POST_2041_SECOND_TURN_0011/raw/second_turn_inputs.jsonl`, and `TWO_TURN_TERMINAL_POWERED_CONTINUATION/CASE_MANIFEST.csv`. The list is now 21 code files and 21 data files (253.2 MB).
   - The two reference files, `NEW_BRANCH_TERMINAL/EVENT_STATES_NEW.json` and `TWO_TURN_TERMINAL_POWERED_CONTINUATION/EVENT_STATES.json`, are named explicitly in the list and hashed. The gate opens them through that list and through nothing else, and checks that they are the files the inherited code points to.
   - All of these are part of the revision: changing any one changes the revision and invalidates the gate.
   - The audit covers the gate function, including runner construction, historical input loading and flight computation. Every file read inside that window must be on a frozen list, belong to this package, or be third-party library code; otherwise the gate fails. (Wording corrected after Codex's review of `37199ce`: the watch starts at the first statement of the gate function, so the Python imports that precede it are outside it, as are the writing and publication of the gate result after the audit check. Imported code is covered separately by the list of modules in use, and the preamble check below starts its watch before the runner is imported.) `engine_deps.py --preamble` loads everything the gate loads before its first flight, without computing a flight, and reports any read outside the lists. It reports none (911 files read), and that is one of the offline tests.
   - These files are hashed, not inspected. `CASE_MANIFEST.csv` is one of the files named in the 22:41 disclosure; the inherited runner has always loaded it as its list of historical cases (turn commands only), and nothing about that changes here.
   - A limit that follows from this, stated plainly: four of the seven files (the two `arrivals_*.jsonl` and the two `histories_*.jsonl`, about 1.2 MB together) exist only on this machine; their directories are excluded from the repository. Like the weather and performance data, they would have to be restored byte for byte before the run could continue on another machine, because the revision now depends on them. They are not committed here: that is outside the checkpoint permission given for this experiment, and the histories may hold stored 22:41 predictions.

3. **A fatal stop during the numerical checks prevented the report from being saved.** The stop passed straight through the loop that performs the checks, so the entries already made were dropped and `HALF_STEP_CHECKS.json` was not written. The loop now handles a fatal stop as it handles the ceiling: completed entries are kept; the check that was interrupted is recorded as `INCOMPLETE_FATAL_STOP_DURING_<leg>`; every check after it as `NOT_PERFORMED_FATAL_STOP`; no further flight is requested. The report is then written before anything that can fail, what the checks used is settled, and the report and the checks' ledger are published. The command ends with a non-zero status, the stop is not cleared, and the block stays open for after the stop has been resolved. Tests: at the level of the loop, and through the runner with a stand-in request at 22:41 during the second flown check (four flights computed, none after; four owed checks, four entries; report and ledger on the remote; a further attempt refused).

4. **"Returned by both directions" counted two records of one direction.** Two records of the same direction can have identical commands (a grid point and the converged solution from it). The count now uses the distinct directions that returned a flight, so such a pair is one flight returned by one direction. The individual records and each direction's numerical-check obligation are unchanged. This is a reporting count; it does not touch acceptance.


## Amendment 4: reporting changes made after the run (16 November 2026)

After Codex's reviews of the interim reports of 15 November. **No flight was computed for this amendment, and no file of the frozen runner was changed:** revision `2a016b1294fa` is unchanged, as are the manifest, the search, the acceptance rule and the numerical-check rule. The changes are to the analysis script `analyze_prod.py` and its tests only, and they were made after the results had been seen. They are listed here for that reason.

**What was wrong.** The configuration and direction tables took their counts of trial flights that ran out of fuel, and the times at which they did, from the compact summaries inside each search record. The summary of the first (grid) stage of a search copies a flight's fuel-exhaustion time; the summary of the second (local) stage keeps the flight's timing residuals and its classification but not that time. The script counted only entries that carried a time. The detailed flight ledger holds every flight in full, including that time.

**Change 1: source.** Trial-flight counts and trial fuel-exhaustion times are now taken from the detailed flight ledger. A trial flight is a flight computed to 00:11:00 (the short first-turn flights and the continuations end at other times). A flight is identified by the key it was registered under, so a flight shared by the two directions of a configuration, which reaches the second direction through the reuse record, is counted once per configuration and once in each direction that used it.

**Change 2: what each count means.** The trial flights are split by what each one established:

| Column group | Meaning |
|---|---|
| With engine fuel at 00:11 | The flight reached 00:11:00 with the engines running; all three timing residuals exist |
| ... meeting the 20:41 and 21:41 bands | Both earlier residuals within 43 microseconds |
| ... meeting all three bands | The acceptance condition on timing; the range of engine fuel above the reserve among these flights is given |
| Out of fuel before 00:11 | The engines ran out of fuel before 00:11:00; **no timing residual at 00:11:00 exists for such a flight** |
| ... meeting the 20:41 and 21:41 bands | The only timing statement available for a fuel-exhausted flight |

The latest fuel-exhaustion time is given twice: over all fuel-exhausted trial flights, and over those meeting the two earlier bands. These can be different flights.

**Additions.**

- `engine_fuel_above_reserve_0011_kg` in the accepted-flight table: fuel at 00:11:00 less the 6.80388555 kg the model holds back for the auxiliary power unit. The modelled event is engine-fuel exhaustion with that reserve still on board.
- `PROD_NUMERICAL_CHECKS.csv`: one row per owed numerical check, naming the flight that was repeated and giving the compared quantities. A check speaks for that flight only.
- `PROD_GROUPS_WITH_MIXED_OUTCOMES.csv`: one row per arrival for every group and level whose arrivals do not all have the same computed outcome.

**Column names.** The configuration columns `trial_fuel_exhaustion_earliest_utc`, `trial_fuel_exhaustion_latest_utc` and `trial_exhaustion_minus_0011_00_latest_s`, and the direction columns `trial_flight_fuel_exhaustion_*` and `trial_flight_exhaustion_minus_0011_00_*`, are replaced by columns beginning `trial_flights_` and `trial_flights_of_direction_`. `trial_flights_out_of_fuel_before_0011` keeps its name and now has the ledger count.

**Effect on the numbers**, measured by building the tables both ways from the same records:

| Quantity | Before | After |
|---|---|---|
| Fuel-exhausted trial flights, all configurations | 3,385 | 3,442 |
| Configurations whose count changes | | 4 of 424: `A030_TO275` 21 to 42, `A034_TO275` 21 to 41, `A038_TO275` 23 to 38, `A078_TO275` 19 to 20 |
| Configurations whose latest exhaustion time changes | | 3: `A030_TO275`, `A034_TO275`, `A078_TO275` |
| Every other configuration and direction column | | identical |
| Accepted-flight rows | | identical apart from the added column |

**Tests.** 68 offline tests (`TEST_PROD.log`); two are new and one was rewritten to supply a ledger. Each of these defects was re-inserted in turn and is caught: local-stage fuel-exhausted flights dropped; a shared flight counted once per direction; continuations and short flights counted as trial flights; fuel-exhausted flights given no band split; the reserve not subtracted; unfinished configurations treated as outcomes; a check row not tied to its flight.

**Not changed.** `prod_rules.py` writes a text column, `trial_flights_without_residuals`, from the same compact summaries (for example `FULL FUEL_EVENT x42`); its counts were already complete, because it counts classifications and not times. The pinned analysis module of the pilot is not edited; the four columns it built from the compact summaries are dropped from the direction table and replaced as above.
