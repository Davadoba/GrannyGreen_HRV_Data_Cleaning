# HRV Cleaning Protocol (v0.1)

**Applies to:** Case Study 2.1, participant G1 (EmotiBit worn on the arm, no ECG chest strap).
**Status:** provisional. Thresholds marked *provisional* below may change. Anything that changes is recorded in [`claude-docs/Cleaning-Rules-v0.md`](../claude-docs/Cleaning-Rules-v0.md).

This document explains each cleaning rule: why it exists, how it works, what it removed, and how much to trust it. Unfamiliar terms are explained in the [Glossary](Glossary.md).

---

## At A Glance

| # | Rule | What it removes | Removed in 2.1_G1 | Source of the threshold | Notebook |
|---|---|---|---|---|---|
| 1 | **Movement** | Bursts of fast arm rotation, plus 5 s either side | 1.7% of the recording (1.9% of beats) | Chosen from this data (provisional) | [001](001_movement-artifacts.md) |
| 2 | **Respiration** | Moments where breathing rate is outside 9–24 breaths/min | 26.6% of the recording (26.4% of beats) | Published range ([doi:10.3389/fpsyg.2017.00213](https://doi.org/10.3389/fpsyg.2017.00213)) | [002](002_respiratory-data.md) |
| 3 | **Pulse quality** | 10 s windows whose heartbeats fail any of 4 checks | 9.0% of windows (9.8% of beats) | Published checks ([Vorreuther et al., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12213893/)) | [004](004_ppg-peak-detection.md) |
| 4 | **Combine** | A beat is dropped if *any* rule above drops it | 34.5% of beats | — | [999](999_hrv-cleaning.md) |

The masks overlap, so the percentages for rules 1–3 don't add up to the total for rule 4.

**Result:** 4,150 of 6,332 beats kept (65.5%), covering 55.9 of 84.8 minutes.

### The Three Quality Labels

Every heartbeat ends up with one of these labels:

| Label | Meaning | Kept? |
|---|---|---|
| **Acceptable** | Passed every rule. | Yes |
| **Shaky** | Passed every rule, but breathing was close to the edge of the healthy range (9–12 or 21–24 breaths/min). Worth a closer look. | Yes, but flagged |
| **Unacceptable** | Failed at least one rule. | No |

Only the respiration rule has a Shaky level. The movement and pulse-quality rules are pass/fail. The pulse-quality source gives no margin around its thresholds, so adding a Shaky band there would mean inventing a threshold.

---

## Before Any Rule: Where The Heartbeats Come From

**The EmotiBit's own beat intervals (`BI`) are not used.** The beats are detected again from the raw green-light pulse signal (PPG Green), using the method from the validation study ([Vorreuther et al., 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12213893/)). That study found this method gave the best agreement with an ECG. The method:
1. Puts the signal on an even 100 Hz time grid (the real rate is 99.57 Hz).
2. Filters it to 0.7–3.5 Hz (NeuroKit's `langevin2021` cleaning).
3. Finds one peak per heartbeat (NeuroKit's `elgendi` detector).

Each beat's interval (`PPI`, in ms) is the time since the previous peak.

**Why not use the device's beats:**
- The device's beats pass the published quality checks in only **31.4%** of 10 s windows. The re-detected beats pass in **91.0%**.
- The device's heart rate is more than 10 BPM *too low* in 45.8% of windows, compared with an estimate that uses no beat detection at all. It is never more than 10 BPM too high. That one-sided error is the signature of **missed beats**.
- The re-detected beats agree with that independent estimate within 5 BPM in 83.7% of windows. The device's beats agree in 37.5%.

**Caveat:** there's no ECG in this study, so the re-detected beats are *more plausible*, not proven correct.

*Evidence: [004](004_ppg-peak-detection.md), Cross-Checks 1 and 2. The first attempt, which applied the checks to the device's own beats, is described under [Discarded Approaches](#discarded-approaches).*

---

## Rule 1: Movement

**Why:** moving the arm shifts the optical sensor against the skin, which corrupts the pulse signal. The heart rhythm also takes a few beats to settle after a movement.

**The rule:** drop any moment where the arm is rotating quickly, plus 5 seconds either side.
- *Rotating quickly* means the 5-second rolling average of the gyroscope's rotation speed, √(GX² + GY² + GZ²), is above **30 degrees per second**.
- The 5 s padding covers raw spikes that start before and end after the smoothed stretch, and gives the heart signal time to settle.

**Why the gyroscope and not the accelerometer:**
- The accelerometer's resting reading changes with how the device is facing. This is a small calibration error in each axis. During the physical tasks the device was held at a steady angle about 31–33° different from the rest of the session, and its resting reading dropped from about 1.078 g to about 1.063 g. The participant wasn't moving more.
- A rule based on "distance from 1 g" would wrongly flag those calm, steadily held postures as movement.
- The gyroscope reads about zero at rest whichever way the device faces.

**Why "drop bursts" rather than grading movement low/medium/high:**
- The participant is still for most of the session (median rotation ~0.6 deg/s, and 95% of samples are under ~3 deg/s).
- Movement comes in short, isolated bursts, with no natural clusters that would define levels.

**What it found in 2.1_G1:**
- 4 bursts, removing 85.6 s (1.68% of the recording).
- All 4 are at the transitions into and out of the physical tasks (in `sart_2`, `sart_3`, `sart_5` and `sart_6`). Each lasts under 15 s, with rotation peaking at 138–154 deg/s.
- The physical tasks themselves are among the calmest parts of the session.

**How sensitive is it:**

| Gyro threshold | No padding | 5 s padding (used) | 10 s padding |
|---|---|---|---|
| 10 deg/s | 1.34% | 2.52% | 3.70% |
| 30 deg/s (used) | 0.90% | **1.68%** | 2.47% |
| 50 deg/s | 0.63% | 1.41% | 2.20% |

The threshold matters little: going down to 10 deg/s adds only 2 small bursts. The padding matters more.

**Status:** both values (30 deg/s, 5 s) are **provisional**. They were chosen from this data, not from a published source.

**Output:** `processed-data/2.1_G1_movement_mask.csv`. One row per motion sample (25 Hz) with `LocalTimestamp`, `EmotiBitTimestamp` and `keep`.

*Evidence: [001](001_movement-artifacts.md).*

---

## Rule 2: Respiration

**Why:** HRV is only interpretable when breathing is within a normal range. Very slow or very fast breathing changes the heart rhythm directly, and that would be mistaken for a change in HRV.

**The rule:** use the respiration belt's own breathing-rate reading (`RR`, breaths/min). The belt makes a new reading every 10 s, each calculated over a 30 s window. Each reading is labelled:

| Breathing rate | Label |
|---|---|
| 12–21 breaths/min | Acceptable |
| 9–12 or 21–24 breaths/min | Shaky |
| below 9 or above 24 breaths/min (including 0) | Unacceptable |

The 9–24 range comes from [doi:10.3389/fpsyg.2017.00213](https://doi.org/10.3389/fpsyg.2017.00213). The Shaky band is a 3 breaths/min margin inside each edge.

**How a reading is matched to a moment in time:**
- Each reading describes the **30 seconds before it**. The belt calculates breathing rate live, so it can only use data it has already received.
- Each moment therefore takes the label of the **first reading at or after it**. That reading's window always covers the moment.
- The last ~10 s of the recording come after the final reading and aren't covered by any window. They are labelled *No reading* and dropped.

**Key decisions:**
- **A reading of 0 is a real measurement, not missing data.** It means the belt counted no breaths in its window, so it is Unacceptable.
- **An empty `RR` cell is not missing data.** It just means no calculation was made at that row. Only one row in roughly every 10 s carries a reading.

**What it found in 2.1_G1:**
- **73.4% of the recording is kept:** 55.3% Acceptable, 18.1% Shaky, 26.4% Unacceptable and 0.2% No reading.
- Unacceptable readings are mostly **too slow**. Of 135:
  - 53 are exactly 0
  - 69 are between 0 and 9
  - 13 are above 24
- **Zero and very slow readings happen when the belt is disturbed.** Every RR = 0 reading has a large jolt (> 10 N) in its window, against 17% of Acceptable readings. The data can't tell real slow breathing apart from a jolt confusing the belt's breath count. Either way, HRV from that window shouldn't be trusted.
- Breathing **slows over the session**, from ~18–19 breaths/min early to ~11 by the end. Shaky and Unacceptable readings therefore become more common in the second half.
- **The `task_2` / `prs_2` block is the worst**: only 17% of its readings are Acceptable, against 58% in the first task block.
- The belt hardware isn't a limit:
  - its resolution is ~1000× finer than a typical breath
  - samples arrive more slowly than the sensor's response time
  - the 50 N ceiling is reached once, inside readings that are already Unacceptable
- The respiration recording starts 12.2 s after the first biometrics phase marker, so those first seconds have no breathing context.

**How sensitive is it:** each moment is covered by up to 3 overlapping 30 s windows. A stricter rule that requires *all* covering readings to be usable would keep **56.7%** instead of 73.4%. The simpler rule is used for now.

**Status:** the 9–24 range is from a source. The mask rule (first reading at or after each moment) is **provisional**.

**Output:** `processed-data/2.1_G1_respiratory_mask.csv`. One row per belt sample with `timestamp_unix`, `RR`, `resp_quality` and `keep`.

*Evidence: [002](002_respiratory-data.md).*

---

## Rule 3: Pulse Quality

**Why:** even without movement, the pulse waveform can be too noisy for reliable beat detection. Beats are then missed or invented, which distorts every interval-based HRV measure.

**The rule:** cut the recording into back-to-back 10-second windows. A window is **Acceptable only if it passes all four checks** from the validation study:

| Check | Passes if | What it catches |
|---|---|---|
| Plausible heart rate | 60 / mean interval is 30–180 BPM | Windows giving impossible heart rates |
| Largest gap | Longest interval ≤ 3 s | Several beats missed in a row |
| Interval ratio | Longest interval ÷ shortest < 2.2 | A single missed or extra beat |
| Pulse-shape similarity | Average correlation of each pulse wave with the window's average wave ≥ 0.86 | A waveform that doesn't look like a repeating pulse |

A window's intervals include the one that runs across the window's end, so a gap sitting on a window edge is still caught.

**What it found in 2.1_G1:**
- **463 of 509 windows pass (91.0%)**, containing 90.2% of beats.
- Failures are from the ratio check (6.9% of windows) and the shape check (7.5%), often both together. No window fails heart rate or gap.
- **Quality is only low in the first 10 minutes**: 40% Acceptable there, and at least 93% in every later 10-minute block. This is why the baselines are weak:

  | Phase | Windows Acceptable |
  |---|---|
  | `biometric_baseline` | 25% |
  | `ser_baseline` | 59% |

  The waveform there is genuinely irregular, and movement isn't the cause.
- **Movement explains few failures:** 42 of the 46 failed windows contain no movement burst.

**How much to trust a pass:**
- *Negative control.* Signals with no heartbeat at all rarely pass:

  | Signal | Windows passing |
  |---|---|
  | White noise | 0.2% |
  | Pulse signal with its timing scrambled | 11.2% |

  A pass is good evidence of a clean pulse, but not a guarantee.
- *Thresholds.* Moving the ratio threshold between 2.0 and 3.0 changes the pass rate by only 2 percentage points (90.4% to 92.3%). Tightening the shape threshold to 0.90 drops it to 82.1%.
- *The 0.86 shape threshold is tied to the filter.* With NeuroKit's default, wider filter (0.5–8 Hz), only 23.0% of windows pass. If the filter ever changes, the threshold needs a new source.

**What this rule can't guarantee: RMSSD accuracy.**
- The validation study found that heart rate from PPG agreed excellently with ECG, but RMSSD agreed *insufficiently*, even in windows that passed these same checks.
- This data shows the same pattern. Green and infrared light record the same heartbeats, yet their RMSSD values correlate at only 0.20 across passing windows.
- **Heart rate from kept data can be used with confidence. RMSSD should be treated as low confidence.**

**Status:** all thresholds are from the source. The study used the average of three light colours, and green alone is used here because it's the recommended HRV channel. Infrared gives a similar pass rate (92.1%).

**Outputs:**
- `processed-data/2.1_G1_ppg_beats.csv`: one row per beat with `LocalTimestamp`, `EmotiBitTimestamp` and `PPI`.
- `processed-data/2.1_G1_ppg_peak_mask.csv`: one row per 10 s window with each check's value, pass/fail, `ppg_quality` and `keep`.

*Evidence: [004](004_ppg-peak-detection.md).*

---

## Rule 4: Combining The Masks

**The rule:** each heartbeat looks up all three masks at its own timestamp:
- movement: the nearest mask row within 0.1 s
- respiration: the nearest mask row within 0.5 s
- pulse quality: the 10 s window it falls in

| If… | the beat is… |
|---|---|
| any mask says Unacceptable (or has no data for that moment) | **Unacceptable** |
| no mask says Unacceptable, but respiration is Shaky | **Shaky** |
| otherwise | **Acceptable** |

**Why "any failure fails the beat":** a single artifact is enough to make an interval untrustworthy. A beat with no mask data nearby counts as failing that mask, because its quality can't be confirmed.

**What it found in 2.1_G1:**
- **4,150 of 6,332 beats kept (65.5%)**: 3,197 Acceptable and 953 Shaky. That is 55.9 minutes, 66.0% of interval time.
- **Respiration is the main limit.** It is the *only* failing rule for 1,488 of the 2,182 dropped beats. The respiration and pulse-quality rules mostly fail *different* beats, so each removes its own share.
- Kept beats form **58 unbroken runs**. The median is 30.4 s, the longest 259.9 s, and 88% of kept time is in runs of at least 30 s.
- By phase:

  | Phase | Kept | Notes |
  |---|---|---|
  | `unlabeled`, `startup` | 0 s | No kept data at all. |
  | `biometric_baseline` | 24.8 s (20.6%) | Longest run 20.3 s. Limited by pulse quality early in the session. |
  | `ser_baseline` | 84.6 s (51.1%) | Longest run 40.4 s. |
  | `prs_2` | 60.5 s (19.5%) | Nearly empty, because of breathing. |
  | `task_1` | 323.1 s (91.3%) | Best-covered of the longer phases. |
  | `stressor_test_1` | 275.1 s (90.3%) | |
  | `stressor_test_2` | 273.8 s (89.9%) | |
  | `break_1` | 260.9 s (87.1%) | |

**Output:** `processed-data/2.1_G1_hrv_clean.csv`, one row per beat (**no beats removed**):

| Column | Meaning |
|---|---|
| `LocalTimestamp`, `EmotiBitTimestamp` | When the beat happened (Unix seconds / device clock in ms) |
| `PPI` | Interval ending at this beat, in ms |
| `phase` | Experiment phase |
| `movement_ok` | Passed the movement rule |
| `RR`, `resp_quality` | Breathing rate and its label |
| `ppg_quality` | Pulse-quality label of the beat's 10 s window |
| `hrv_quality` | Combined label: Acceptable / Shaky / Unacceptable |
| `keep` | True for Acceptable and Shaky |
| `segment_id` | Which unbroken run of kept beats this belongs to (−1 if dropped) |

*Evidence: [999](999_hrv-cleaning.md).*

---

## How To Use The Cleaned Data

1. **Filter on `keep`.** For a stricter analysis, use `hrv_quality == "Acceptable"` only.
2. **Calculate HRV inside each `segment_id`, never across them.** Measures like RMSSD use the difference between neighbouring intervals. Neighbours on either side of a dropped stretch aren't consecutive heartbeats.
3. **Report heart rate with confidence, and RMSSD with caution.** See [Rule 3](#rule-3-pulse-quality).
4. **Check how much data a phase has before comparing it.** The baselines and `prs_2` are thin. For a baseline reference:
   - `ser_baseline` is the more realistic choice, if a minimum-duration rule allows it.
   - `break_1` (261 s kept) is an alternative.

---

## Open Questions

- **Minimum usable duration.** How many seconds of clean data a phase needs before its HRV can be reported hasn't been decided. It should come from a published source, like the other thresholds.
- **Movement thresholds.** 30 deg/s and 5 s padding are provisional and data-derived.
- **Respiration mask rule.** The simpler rule keeps 73.4%. The stricter "all covering windows usable" rule keeps 56.7%.
- **Device beats.** Why the device's beats don't line up with the re-detected peaks is unknown. The documentation doesn't say how the device detects beats or which light channel it uses.
- **Green vs infrared.** Which gives the more accurate RMSSD can only be settled with an ECG.
- **Sensor location.** The EmotiBit was worn on the arm, as in the validation study, which used the inner upper arm. Whether this session used the same spot hasn't been confirmed, and the study's results may not carry over exactly to a different placement.

---

## Discarded Approaches

### Quality checks on the device's own beats (`discarded/003_IBI-filtering.ipynb`)

**What it did:** applied the same 10 s window checks (heart rate, gap, ratio; not pulse shape) to the EmotiBit's own beat intervals (`BI`).

**Why it was discarded:**
- Only 31.4% of windows passed (37.5% of beats). The failures were almost all **missed beats**:
  - 313 of 340 ratio failures contain an interval more than 1.5× the window's median.
  - Every heart-rate failure is below 30 BPM.
- Movement accounted for only 10 of 349 failures.
- Every window in both baselines failed, which would have left no usable baseline HRV.
- The failures were far from the thresholds. Loosening the ratio limit to 3.0 would only have raised the pass rate to 44.4%.

This pointed to the beat detection, not the signal, as the problem. That led to re-detecting beats from the raw pulse signal in notebook 004. With the device's beats and that discarded mask, only 27.8% of beats would have been kept overall, against 65.5% now.
