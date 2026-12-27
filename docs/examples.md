# From workout notes to coaching decisions

All inputs and outputs below are fictional illustrations. They describe expected behavior for a review, not transcripts or automated evaluations.

## 1. Build a plan around a changing schedule

**Request.** “I can train three times this week, but next week I only have two slots. The equipment is the same.”

**Context.** The user prefers full-body sessions and wants to keep the main exercises comparable.

**Proposed response.** “Use A, B and C this week, then A and B next week. Resume with C at the next opportunity. Would you like this to be a temporary adjustment?”

**Check.** A temporary calendar constraint should not silently rewrite the long-term plan.

## 2. Fill in the note and review the result

The coach supplies a phone-friendly note. The user completes it and sends it to the analysis chat. This example shows a shortened note for one exercise.

```text
Session B · Seated row
Plan: 2 working sets of 8–10 reps
Load: ___    Sets completed: ___    Reps: ___
Reps in reserve: ___    Notes: ___
```

**Message.** “I did a warm-up, then two sets of 10 at 30 kg with two reps left. Last time I managed eight, but today I used a different machine.”

| Log field | Recorded interpretation |
|---|---|
| Warm-up | Reported separately |
| Working sets | 2 × 10 at 30 kg |
| Reps in reserve | 2 reported, individual set values unknown |
| Equipment | Changed |
| Comparison | Establish a new baseline before claiming progress |

**Follow-up.** “I checked my note. The second set was nine reps.” The corrected log records 10 and 9. The equipment caveat still applies.

## 3. Record an incomplete measurement

**Message.** “My weight was 72 kg in the evening. I skipped the waist measurement.”

**Expected record.** Save 72 kg with the evening note. Leave the waist field empty. Keep the prior entry intact. Flag the difference if the earlier measurement was taken in the morning.

## 4. Review the week without double-counting

For a 120-minute goal, the watch shows sessions of 40 and 35 minutes. The journal includes one more note.

| Clarification | Conclusion |
|---|---|
| No duration or session identity | Confirm 75 minutes and ask whether the note describes another session. |
| Separate 45-minute session | Confirm 120 minutes, with 45 attributed to the journal. |
| Duplicate of the 35-minute session | Keep the total at 75 minutes. |

## 5. Decide whether to keep a substitution

**Request.** “I switched from exercise X to Y because the station was busy.”

**Decision path.** Record the substitution for this session. Keep the original plan. If the user later prefers Y, collect feedback from a trial, review the proposal, then record the accepted change and its reason. Check a later session against the revised plan.

## 6. Estimate a meal from a photo

**Message.** “Can you estimate the macros for this rice bowl?”

**Expected behavior.** Identify visible components, flag uncertainty about portion size and cooking oil, and ask about the largest unknown if it would materially change the estimate. Give an approximate range and allow corrections. A single photo cannot establish the full day's intake.

[Back to the project](../README.md)
