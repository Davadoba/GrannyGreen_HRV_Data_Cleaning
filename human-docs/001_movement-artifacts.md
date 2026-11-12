# 001: Movement Artifacts

**Notebook:** [`analysis/001_movement-artifacts.ipynb`](../analysis/001_movement-artifacts.ipynb)
**Rule it produces:** [Cleaning Protocol, Rule 1](Cleaning-Protocol.md#rule-1-movement)

## What This Notebook Is For

Arm movement corrupts the optical pulse signal that heartbeats are detected from. This notebook uses the EmotiBit's motion sensors to find when the participant was moving, and produces a **movement mask** that marks those moments to be dropped.

## Inputs & Outputs

| | File | Contents |
|---|---|---|
| In | `data-files/2.1_G1_ground_truth_AX.csv`, `_AY`, `_AZ` | Accelerometer, one axis per file (g) |
| In | `data-files/2.1_G1_ground_truth_GX.csv`, `_GY`, `_GZ` | Gyroscope (rotation speed), one axis per file (deg/s) |
| In | `data-files/2.1_G1_biometrics.csv` | Phase markers |
| **Out** | `processed-data/2.1_G1_movement_mask.csv` | One row per motion sample (25 Hz): `LocalTimestamp`, `EmotiBitTimestamp`, `keep` |

The mask is used by [999](999_hrv-cleaning.md). [004](004_ppg-peak-detection.md) also reads it for a cross-check.

## Assumptions & Choices

- **The three axis files of a sensor are the same samples, row for row.** They have identical row counts, and the timestamps match except for a rounding difference of under 1 ms in 4 rows. The code stops with an error if this ever stops being true.
- **Rotation is the movement signal, not acceleration.** The reason is explained under [step 5](#5-orientation-dependence-of-acceleration-magnitude) below.
- **The burst threshold (30 deg/s) and the padding (5 s) are provisional.** They were chosen from this data, not from a published source. A sensitivity table shows how much they matter.

## Step By Step

The headings match the notebook's section headings.

### 1. Combining The Axes Into Magnitudes
- Loads the three accelerometer files and the three gyroscope files.
- Lines each sensor's three axes up row by row.
- Combines each sensor's axes into one **magnitude**, √(x² + y² + z²).

This gives one number per sample for "how much acceleration" and one for "how fast it's turning", whatever the direction. A summary table then shows the spread of both, including the rare extreme values.

### 2. Data Quality Checks
Checks each raw file on its own:
- the number of rows
- missing values
- the device's reliability flag
- timing gaps
- timestamp agreement between axes

**Result:** all six files have 127,193 samples at 25 Hz (84.8 min). There are no gaps (samples are 33–47 ms apart), no missing values, and reliability is 100 throughout.

### 3. Attaching Experiment Phases
Gives every motion sample the most recent phase marker from the biometrics file. Sub-phases (e.g. individual questionnaire items) are kept separate. The motion recording starts 5.3 s before the first marker, so those 134 samples are labelled `unlabeled`.

### 4. Movement Over Time, Bursts, Distribution, By Phase
Several ways of looking at the movement:
- **Over time:** both magnitudes across the whole session, raw and smoothed, with phases shaded.
- **Largest bursts:** every stretch where the 5 s average rotation is above 30 deg/s, listed with its timing, phase and peak values.
- **Distribution:** histograms of every sample. These show whether movement falls into natural levels (it doesn't).
- **By phase:** box plots and a table per phase.

### 5. Orientation Dependence Of Acceleration Magnitude
This section investigates an oddity found in step 4. During the two physical task blocks, the accelerometer's resting reading drops from ~1.078 g to ~1.061–1.066 g, even though rotation is at its lowest then.

The check:
1. Split the session into 5 s blocks.
2. Keep only the calm blocks.
3. Compare the direction gravity pulls in each period.

| Period | Magnitude | Tilt vs. first period |
|---|---|---|
| Before task 1 (0–28 min) | 1.080 g | 0° |
| task_1 / prs_1 (28–39 min) | 1.066 g | 31° |
| Between tasks (40–61 min) | 1.078 g | 8° |
| task_2 / prs_2 (61–70 min) | 1.061 g | 33° |
| After task 2 (72–85 min) | 1.078 g | 5° |

**What this shows:**
- During the tasks, the device was held at a different, steady angle.
- Across calm blocks, the reading correlates strongly with which axis gravity falls on (−0.97 with AX, +0.98 with AY). A perfect sensor would read 1 g at any angle, with no correlation.
- Correcting each axis with a constant offset and scale makes every calm period read 1.000 g, and the step disappears.
- **Sensitivity:** across every calm-block cut-off tested (including no filtering at all), the correlation stays at −0.97 to −0.98 and the gap stays at 0.014–0.015 g.

**Alternatives ruled out:**
- *Real sustained acceleration.* It would mean steadily speeding up in one direction for 10 minutes.
- *Temperature drift.* It would be gradual, not a step that reverses exactly when the angle reverses.

**Conclusion:** the accelerometer has small per-axis calibration errors, so its resting reading depends on how it's facing. Measuring movement as "distance from 1 g" would wrongly flag calm, steady postures. The gyroscope has no such problem, so the mask uses rotation.

> The fitted offsets/scales **must not be used as a calibration.** The calm postures only cover a narrow range of angles, so the values aren't pinned down. A real calibration would need the device held still in six orientations.

### 6. Movement Mask For HRV Cleaning
**The rule:** drop a sample if the 5 s rolling average of rotation speed is above **30 deg/s**, or if it is within **5 s** of such a stretch. The padding covers raw spikes beyond the smoothed stretch, and gives the heart signal time to settle.

A sensitivity table shows how much each combination would drop:

| Threshold | No padding | 5 s | 10 s |
|---|---|---|---|
| 10 deg/s | 1.34% (6 bursts) | 2.52% | 3.70% |
| 20 deg/s | 1.04% (4 bursts) | 1.83% | 2.61% |
| **30 deg/s** | 0.90% (4 bursts) | **1.68%** | 2.47% |
| 50 deg/s | 0.63% (4 bursts) | 1.41% | 2.20% |

The chosen values drop 85.6 s (2,140 samples), split across phases like this:

| Phase | Dropped |
|---|---|
| `sart_2` | 21.5 s |
| `sart_3` | 19.0 s |
| `sart_5` | 22.7 s |
| `sart_6` | 22.4 s |

## What Was Found

- **The participant is still for most of the session.** Median rotation is ~0.6 deg/s, and 95% of samples are under ~3 deg/s. 98% of acceleration readings are within ~0.02 g of the median.
- **Movement comes in short bursts, not sustained periods.** There is one main peak in the distribution with a long tail, and no separate clusters, so low/medium/high levels wouldn't fall out of the data naturally.
- **The four biggest bursts are at the transitions into and out of the physical tasks**, at ~27.4, ~39.7, ~60.1 and ~71.8 min. Each lasts under 15 s, with rotation of 138–154 deg/s and acceleration swinging between 0.75 and 1.68 g.
- **The physical tasks themselves are among the calmest phases.** `task_1` and `prs_1` have the lowest values in the session on both sensors.
- **The questionnaire items involve small, frequent rotations**, especially in `prs_2` (item medians ~0.8–1.7 deg/s, against ~0.5–0.6 at rest). This fits answering on a device, or turning the head between items.
- **The gyroscope is the cleaner movement signal.** It sits near 0 at rest whatever the angle, and rises in every burst that also appears in the accelerometer.

## Conclusions & Reasoning

| Conclusion | Reasoning |
|---|---|
| Drop bursts and keep everything else, rather than grading movement into levels. | The session is mostly still, with short isolated bursts and no natural clusters. |
| Use rotation speed (gyroscope), not acceleration. | The accelerometer's resting reading changes with posture, so it would flag calm, held postures as movement. |
| Pad each burst by 5 s. | Raw spikes extend past the smoothed stretch, and the heart signal needs a few beats to settle. |
| The result is robust to the threshold, less so to the padding. | Going from 30 to 10 deg/s adds only 2 small bursts. Padding from 0 to 10 s moves the dropped share from 0.9% to 2.5%. |

## Still Open

- Both thresholds (30 deg/s and 5 s) are provisional and data-derived. A published source for either would make them firmer.
