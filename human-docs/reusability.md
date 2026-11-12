# Reusing The Pipeline For Other Case Studies

**Last reviewed:** 2026-11-12, against the notebooks in [`/analysis`](../analysis/).

**Short answer:** the *method* carries over, but the notebooks are **not ready to run on another case study as they are**. Some things would stop them running. Others would let them run but give misleading results without any error. Several thresholds were tuned on 2.1 and need re-checking on new data.

This page lists each issue, why it matters, and what to do about it. Unfamiliar terms are explained in the [Glossary](Glossary.md).

---

## 1. Things That Would Stop The Notebooks Running

| Where | Problem | Fix |
|---|---|---|
| All notebooks | **File names are hardcoded.** There are 47 references to `2.1_G1_…` in the notebooks, plus the respiration file `2.1_respiratory_data_0.csv`. Inputs and outputs would all need renaming. | Move all paths into one configuration cell per notebook. |
| [002](002_respiratory-data.md), "Attaching Experiment Phases" | The phase agreement check reads the respiration file's own `event_marker` column, and fixes the 2.1 spelling `start_up`. A respiration file without that column would crash. | Run the check only when the column exists. Make the spelling fix configurable. |
| [004](004_ppg-peak-detection.md), Cross-Check 3 | The first plot looks for the longest run of failing windows in the first 20 minutes. **If a recording has none, the cell crashes** (`TypeError`). 2.1 only works because its first 10 minutes happen to be poor. | Skip that plot with a message when there's no such run. |
| [004](004_ppg-peak-detection.md), Cross-Check 4 | If no window passes for both the device and the derived beats with equal beat counts, the offset summary crashes (`IndexError`). | Skip the offset summary with a message when there are no matching windows. |

Both crashes in 004 were confirmed by testing the same code on an empty input.

---

## 2. Things That Would Run But Mislead

These don't raise errors, which makes them more dangerous than the crashes above.

### The written observations are about 2.1 only
Every **Observations** and **Conclusions** cell in the notebooks, and every page in `/human-docs`, contains hardcoded 2.1 numbers and findings. Examples are "91.0% of windows", "the first ~10 minutes" and "`prs_2` is nearly empty".

If the notebooks are re-run on another participant, the tables update but the text doesn't. A reader would then be looking at prose that contradicts the outputs right above it. **This is the biggest practical risk.**

*Fix:* keep the 2.1 write-up as a per-case-study report, separate from the method. The in-notebook text should either describe the method only, or build its sentences from the outputs, as the cross-check **Result** lines in 004 already do.

### No respiration data means every beat is dropped
In [999](999_hrv-cleaning.md) (Assumption 2), a beat with no mask data nearby fails that mask. This is the cautious choice. But respiration was only available for 2.1 unofficially. For a case study without respiration data, 999 would mark **every beat Unacceptable**.

*Fix:* decide whether respiration is **required** (no respiration means no usable HRV) or **optional** (a separate "no breathing context" label rather than Unacceptable). This changes the protocol, so it should be logged in [`claude-docs/Cleaning-Rules-v0.md`](../claude-docs/Cleaning-Rules-v0.md).

### The motion sampling rate is hardcoded
[001](001_movement-artifacts.md) assumes the motion sensors sample at 25 Hz (`SAMPLE_RATE_HZ`). That number is used to turn seconds into samples for both the 5 s rolling window and the 5 s burst padding. If another session's EmotiBit ran at a different rate, the smoothing and padding would silently be the wrong length.

The PPG side doesn't have this problem, because 004 measures the real sampling rate and resamples.

*Fix:* calculate the rate from the timestamps instead of hardcoding it.

### The phase names are assumed
The code expects the 2.1 marker names:
- `task_N` and `prs_N` blocks
- exactly two task blocks (in 001 and 002)
- a single digit after `task_` / `prs_` when grouping sub-phases under their parent

A study with differently named or numbered phases would group them wrongly. In 001 and 002 that only affects descriptive tables. In 999, though, the per-phase usable-data summary depends on it.

*Fix:* put the phase-naming pattern in the configuration cell, and check the grouped phase list by eye for each new case study.

### All files are assumed to share one clock
Masks are attached to heartbeats by timestamp, so all files must share a clock. 002 *checked* this for 2.1: the respiration file's markers agree with the biometrics markers on 99.95% of samples. The check needs repeating for every new respiration file, but nothing currently stops the notebook if agreement is poor.

*Fix:* stop with an error (or a clear warning) if marker agreement falls below a set level.

---

## 3. Decisions Tuned On 2.1 That Need Re-Checking

These aren't bugs. They are choices that were justified by what the 2.1 data showed, and that justification may not hold for another participant or setup.

| Decision | Why it might not carry over | How to re-check |
|---|---|---|
| **Movement rule:** drop bursts above 30 deg/s, plus 5 s padding ([001](001_movement-artifacts.md)) | "Drop bursts and keep everything else" was chosen because *this* participant was still almost all the time. Someone who moves more might need graded movement levels, or would lose far more data. Both values are provisional and data-derived. | Re-run the sensitivity table in 001, and look at the movement distribution and the over-time plot. |
| **PPG quality thresholds**, including the 0.86 template threshold ([004](004_ppg-peak-detection.md)) | They come from a study with the sensor on the **upper arm**. 2.1 was also on the arm. If other case studies used the wrist, there is no evidence the 0.86 threshold still separates good and bad windows. | Re-run Cross-Check 5 (other colours and cleaning settings) and Cross-Check 5b (negative control), and record where the sensor was worn. |
| **Using derived beats instead of the device's `BI`** ([004](004_ppg-peak-detection.md)) | This was decided because the device missed many beats *in 2.1*. It's probably general, but it hasn't been shown for other sessions. | Re-run Cross-Checks 1 and 2. |
| **Respiration mask rule and matching tolerance** ([002](002_respiratory-data.md), [999](999_hrv-cleaning.md)) | The 0.5 s tolerance is based on how often this belt writes a row. A different belt or setting may need a different value. | Check the row spacing in 999's "Checking Mask Coverage" table. |
| **Beats come from PPG at all** | Case studies with an ECG (Polar H10) should take beats from the ECG. Most of 004 then becomes a fallback rather than the main path. | Decide per case study which source is primary. |

---

## 4. What Already Carries Over Well

- **The overall structure:**
  - one mask per problem (movement, breathing, pulse quality)
  - a beat fails if any mask fails it
  - no beats are ever deleted
- **Thresholds from published sources:** the 9–24 breaths/min range and the four PPG quality checks don't depend on 2.1.
- **Built-in safety checks:** 001 stops with an error if the axis files don't line up. Each notebook reports missing values, timing gaps and coverage.
- **PPG resampling** uses the measured sampling rate, not an assumed one.
- **The cross-checks in 004** re-test the key decisions on whatever data they're given, and their **Result** lines are calculated from the outputs.

---

## Recommended Changes

| # | Change | Type | Changes 2.1 results? |
|---|---|---|---|
| 1 | One configuration cell at the top of each notebook: case-study ID, file paths, sensor placement, whether respiration and ECG are available, and the phase-name pattern | Mechanical | No |
| 2 | Measure the motion sampling rate from the timestamps instead of hardcoding 25 Hz | Mechanical | No |
| 3 | Make Cross-Checks 3 and 4 skip with a message instead of crashing | Mechanical | No |
| 4 | Decide how missing respiration is handled: required, or a separate label | **Protocol decision.** Log it in `Cleaning-Rules-v0.md`. | No for 2.1, but yes for case studies without respiration |
| 5 | Separate the 2.1 write-up from the method text | Documentation decision | No |

---

## Checklist Before Running On A New Case Study

1. [ ] Update all file paths and output names for the new case study.
2. [ ] Confirm which sensors exist (EmotiBit motion, PPG, respiration belt, ECG), and where the EmotiBit was worn.
3. [ ] Check the motion sampling rate matches `SAMPLE_RATE_HZ` in 001, or apply change 2.
4. [ ] Check the phase marker names match the patterns the code expects.
5. [ ] In 002, confirm the respiration file's markers agree with the biometrics markers.
6. [ ] Re-run 001's sensitivity table and decide whether the movement thresholds still make sense.
7. [ ] Re-run 004's Cross-Checks 1, 2, 5 and 5b, and confirm the derived beats and PPG thresholds still hold.
8. [ ] Rewrite the Observations and Conclusions cells, and the matching `/human-docs` pages, from the new outputs.
9. [ ] Record any rule changes in [`claude-docs/Cleaning-Rules-v0.md`](../claude-docs/Cleaning-Rules-v0.md).
