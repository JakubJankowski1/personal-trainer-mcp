# A failed request should not erase a measurement

The first test suite checked that data from successful sources reached SQLite. It missed a second question. If one source fails during a later import for the same day, what happens to its previously stored measurement?

## Regression case

The offline test started with 420 minutes of synthetic sleep data. In separate runs, the next import encountered a transport error, a parser error or an empty response. The steps source continued to work.

| Same-day update | Before the fix | After the fix |
|---|---|---|
| Sleep request or parser fails | Sleep becomes NULL | Keep 420 minutes and report `failed` |
| Empty sleep response | Sleep becomes NULL | Keep 420 minutes and report `no_data` |

A separate check confirmed that a step count of zero is saved. The import now replaces a field when the parser returns a value, including zero and subsequent corrections. Reprocessing stored snapshots follows the same rule.

The tests also covered the first incomplete import, recovery of a source, repeated imports and isolation between dates. The merge protects a fresh daily Body Battery maximum from older samples when neither samples nor sleep stages were refreshed.

## Checking the assistant’s decisions

I also reviewed the assistant’s recommendations against earlier sessions. These checks were manual.

| Problem | Change | Follow-up |
|---|---|---|
| An earlier result was missing from a recommendation | Revisit the relevant log and set a limit for the next attempt | Compare the next session with the revised limit before changing the baseline |
| Calibration sets made the planned workload ambiguous | Define warm-up, calibration and working sets separately | Check later logs against the working-set limit |
| A trial exercise could be mistaken for a permanent substitution | Keep a trial distinct from an accepted program change | Review the trial and check the equipment settings on the next attempt |

## Integration checks · 26 December 2026

- **24 Python tests passed offline.** The regression reproduced the original loss before the change.
- **10 of 10 MCP tools responded correctly over stdio.** This separate check used a synthetic database with external connections blocked. The file stayed byte-for-byte identical.
- **Read-only access.** In an earlier check SQLite rejected a write through the query connection. Ingestion uses a separate connection that can write.

The checks do not validate a live scheduled import or fill historical gaps. A retained measurement can be older than the latest import attempt.

[Back to the project](../README.md)
