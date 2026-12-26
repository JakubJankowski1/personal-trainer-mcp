# Personal Trainer AI · Garmin MCP

A training plan, a watch and a workout journal can tell three different stories about the same week. I built this personal prototype with Codex to compare them without copying data between apps. The central question is how much the assistant can conclude when one source is incomplete.

This case study uses fictional examples. The implementation, personal records, raw snapshots and credentials stay private.

[More examples](docs/examples.md) · [Verification and regression case](docs/verification.md)

## A weekly review

> Did I meet my 120-minute goal?

The watch recorded 40 and 35 minutes. The journal contains one more entry without a duration. A useful answer should distinguish a missing measurement from a missed workout.

> I can confirm 75 minutes. Was the extra entry a separate session? If so, how long did it last? It would take another 45 minutes to meet the goal.

This is an illustrative response. The application does not enforce this wording.

## Architecture

```mermaid
flowchart TD
    W[Windows Task Scheduler] --> S[Python sync]
    G[Garmin Connect] -->|Unofficial adapter| S
    S --> J[Compressed JSON snapshots]
    S -->|12 parsers| D[(SQLite)]
    S --> R[Summary report]
    D -->|Read only| M[Garmin MCP server]
    R --> M
    M <-->|stdio| C[Codex]
    U[User request] --> C
    C <-->|Scoped file access| F[Markdown and CSV]
```

I defined how to compare plans with actual sessions, use the journal and flag uncertain conclusions. I used Codex for implementation and for running the assistant. Codex supplies the language model and tool selection. The project supplies the domain instructions, files, data pipeline and MCP tools. The scheduler triggers ingestion. A person initiates the review.

## Engineering decisions

- **Separate ingestion from queries.** The Python adapter uses the unofficial `garminconnect` library. Snapshots allow reprocessing without contacting the source again. SQLite stores normalized observations. Trends use 7-day and 28-day windows.
- **Limit access.** The MCP server uses the Python SDK and exposes ten read-only tools. SQLite opens with `mode=ro` and `PRAGMA query_only`. Codex has separate permissions for editing the project files. Tool output can enter model context, so a local database alone does not guarantee local processing.
- **Keep context inspectable.** Markdown stores the current plan and change history. CSV stores structured observations. A proposal and an approved plan are distinct.

## Tool reference

| Purpose | Tools |
|---|---|
| Overview | `garmin_get_today`, `garmin_get_summary`, `garmin_get_recovery` |
| Activity | `garmin_get_activities`, `garmin_get_steps` |
| Other measurements | `garmin_get_sleep`, `garmin_get_hrv`, `garmin_get_resting_hr`, `garmin_get_body_battery`, `garmin_get_stress` |

For a seven-day review, the assistant can request `garmin_get_activities(days=7)` and compare the results with the journal. An empty day alone cannot establish that the user skipped a session. The activities tool omits GPS tracks.

## What happens when one source fails?

A successful step update used to erase an earlier sleep measurement if the sleep request failed. The revised import updates each field only when its parser returns a value. A valid zero counts. The source status still reports a failure or an empty response, so a retained measurement must not be presented as a fresh reading.

The local offline suite passed **24 tests**. A separate stdio check exercised **all 10 MCP tools** on a synthetic database with external connections blocked. The database file was unchanged after that check. See the [regression case](docs/verification.md) for what changed.

## Limits

These tests do not establish live data freshness or the quality of coaching advice. Incremental imports can miss older gaps. A summary can come from an older report or a fallback with a different structure. A review should check the reporting period before drawing conclusions.
