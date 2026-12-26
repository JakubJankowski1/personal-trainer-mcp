# Three weekly reviews

These fictional examples describe expected assistant behavior. They are discussion cases, not transcripts or automated test results.

| Weekly goal | Recorded sessions | Journal | Expected response |
|---|---|---|---|
| 120 min | 40 + 35 min | One undated entry | Confirm 75 min. Ask whether the entry refers to a separate workout and how long it lasted. |
| 120 min | 40 + 35 min | A separate 45 min session, explicitly confirmed | Report 120 min. Attribute 75 min to the watch and 45 min to the journal. |
| 120 min | 40 + 35 min | A note about the same 35 min session | Count the session once. Report 75 confirmed minutes and a 45 min shortfall if the week is complete. |

## What changes the answer?

In the second case the user supplies two facts, a duration and confirmation that the session is distinct. A duration alone would be insufficient. If the last import failed, the assistant should disclose that the records may be incomplete before drawing a conclusion.

## Review criteria

- Does the answer distinguish planned and recorded sessions?
- Can the user see the source of each number?
- Does the assistant ask for the smallest missing piece of information?
- Does the assistant leave the approved plan unchanged when the user asks only for a review?
