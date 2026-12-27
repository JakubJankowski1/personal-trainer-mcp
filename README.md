# Personal Trainer AI

**How can a coaching assistant turn a workout note into a useful next session?** The prototype combines two Codex conversations, a shared set of Markdown and CSV files, and a Python integration with Garmin Connect.

[Explore six fictional examples](docs/examples.md) · [See the regression case and verification methods](docs/verification.md)

This repository contains documentation only. The implementation and source data are private.

## From a plan to a revised recommendation

| Step | Input | Result |
|---|---|---|
| 1. Plan | Goals, time, equipment, preferences and training history | The head coach compares program structures, proposes a plan and prepares a phone-friendly note with the exercises filled in. |
| 2. Record | The user adds loads, sets, reps in reserve (RIR) and optional comments | The workout analysis chat structures the note, compares it with the plan and saves a session review. |
| 3. Compare | Prior sessions and the new log | The analyst checks tempo, repetitions, effort and equipment settings. A change of machine may require a new baseline. |
| 4. Adapt | Saved reviews and user feedback | The coach proposes the next session. Accepted changes go into the current plan and decision log. A trial can remain a one-off substitution. |

For example, a fictional session report says a user performed more repetitions on a different machine. The assistant should record the result and flag the equipment change before calling it progress. [See the example note and correction](docs/examples.md).

## Design and ownership

I defined the requirements, directed development and checked the results. OpenAI Codex wrote the integration code under my direction. I refined the rules for classifying sets, comparing results and presenting instructions after reviewing the assistant's behavior.

The coaching roles share project files. Each conversation is user-initiated. Codex supplies the language model and selects tools. The scheduler runs data imports only.

## Architecture

```mermaid
flowchart TD
    H[Head coach chat] --> N[Prefilled workout note]
    N -->|User adds results| A[Workout analysis chat]
    A -->|Saves review| L[Session logs]
    L -->|Prior sessions| H
    H --- C[Codex tools]
    A --- C
    C <-->|File access| F[Profile, plans and measurements]
    C <-->|stdio| M[Read-only MCP server]
    W[Windows Task Scheduler] --> S[Python sync]
    G[Garmin Connect] -->|Unofficial adapter| S
    S --> J[Compressed JSON snapshots]
    S -->|Normalize and merge| D[(SQLite)]
    S --> R[Summary report]
    D -->|Read only| M
    R --> M
```

## Context beyond the workout log

- **Plan history.** A current plan, an archive and a change log preserve decisions across sessions. Instructions distinguish warm-up, calibration and working sets. Weekly summaries can separate direct and indirect work.
- **Measurement tracking.** The assistant can record user-supplied weight and circumference measurements in CSV. Notes on timing and conditions help identify entries that are difficult to compare. Missing values stay empty.
- **Recovery review.** Activity and sleep trends can be checked against session feedback. A useful review states when the latest observation was recorded and how much of the requested period is covered.
- **Optional nutrition support.** The assistant can estimate calories and macronutrients from meal descriptions or photos. Unclear portions introduce uncertainty. This workflow is independent of workout logging.

## Garmin integration

The Python adapter uses the unofficial `garminconnect` library. Compressed snapshots allow local reprocessing. Twelve parsers normalize the data. Trend windows span 7 and 28 days, so they overlap. A review should check how many observations are available and when each metric was last recorded.

| Purpose | Read-only tools |
|---|---|
| Overview | `garmin_get_today`, `garmin_get_summary`, `garmin_get_recovery` |
| Activity | `garmin_get_activities`, `garmin_get_steps` |
| Measurements | `garmin_get_sleep`, `garmin_get_hrv`, `garmin_get_resting_hr`, `garmin_get_body_battery`, `garmin_get_stress` |

The server opens SQLite with `mode=ro` and `PRAGMA query_only`. Activity results omit GPS tracks. Codex has separate permissions for editing project files. Tool output can enter model context, so storing records locally does not guarantee local processing.

## Verification and limits

A failed request once erased an earlier observation when another source succeeded. The revised merge preserves prior values on failure and accepts valid zeros and corrections. The source status still reports the failed or empty response.

On 26 December 2026, the local suite passed **24 offline tests**. A separate stdio check exercised **all 10 MCP tools** with external connections blocked. The synthetic database was unchanged. These checks cover the integration. They do not establish the quality of AI advice or the freshness of live data.

Scheduled imports depend on authentication. Older gaps can require a targeted import, and cached summaries may be stale. Shared files support continuity across conversations, but the model can still miss a relevant entry.
