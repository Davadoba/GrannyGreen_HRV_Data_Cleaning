# 004: PPG Peak Detection

**Notebook:** [`analysis/004_ppg-peak-detection.ipynb`](../analysis/004_ppg-peak-detection.ipynb)
**Rule it produces:** [Cleaning Protocol, Rule 3](Cleaning-Protocol.md#rule-3-pulse-quality), plus the heartbeats themselves.

## What This Notebook Is For

This notebook does two jobs:

1. **Detects the heartbeats** from the raw green-light pulse signal (PPG Green). The EmotiBit's own beat intervals (`BI`) miss too many beats in this recording to be used.
2. **Checks the pulse quality** of every 10-second window with four checks from a published validation study, labelling each window **Acceptable** or **Unacceptable**.

It replaces the discarded `discarded/003_IBI-filtering.ipynb`, which applied the checks to the device's own beats. See [Cleaning Protocol, Discarded Approaches](Cleaning-Protocol.md#discarded-approaches).

## Inputs & Outputs

| | File | Contents |
|---|---|---|
| In | `data-files/2.1_G1_ground_truth_PG.csv` | PPG Green: the signal beats are detected from |
| In | `data-files/2.1_G1_ground_truth_PI.csv` | PPG Infrared: Cross-Check 3 only |
| In | `data-files/2.1_G1_ground_truth_BI.csv` | The device's own beat intervals: cross-checks only |
| In | `data-files/2.1_G1_biometrics.csv` | Phase markers |
| **Out** | `processed-data/2.1_G1_ppg_beats.csv` | One row per beat: `LocalTimestamp`, `EmotiBitTimestamp`, `PPI` (ms) |
| **Out** | `processed-data/2.1_G1_ppg_peak_mask.csv` | One row per 10 s window: each check's value and pass/fail, `ppg_quality`, `keep` |

Both outputs are used by [999](999_hrv-cleaning.md).

## The Source

**Vorreuther, Tagalidou & Vukelić (2025)**, *Validation of the EmotiBit wearable sensor for heart-based measures under varying workload conditions*. [PMC12213893](https://pmc.ncbi.nlm.nih.gov/articles/PMC12213893/).

- **What they did:** compared EmotiBit PPG with a reference ECG in 15 people. Their best pipeline was:
  1. Langevin et al. (2021) cleaning, a 0.7–3.5 Hz band-pass filter
  2. Elgendi et al. (2013) peak detection, in NeuroKit
  3. Four quality checks on 10 s windows:

| Check | Threshold | What it catches |
|---|---|---|
| Plausible heart rate | 30–180 BPM | Impossible heart-rate estimates |
| Largest gap between peaks | ≤ 3 s | Several missed beats in a row |
| Longest ÷ shortest interval | < 2.2 | A single missed or extra beat |
| Pulse-shape similarity (template correlation) | ≥ 0.86 | A waveform that isn't a clean repeating pulse |

- **What they found:** against ECG, PPG heart rate agreed **excellently**, the spread of intervals **moderately**, and RMSSD **insufficiently**. RMSSD failed even though most of its windows passed the checks. This matters for how the beats here can be used.

## Assumptions

1. **PPG Green is used alone**, although the paper averaged all three colours. The paper says green is best suited to HRV, and it's this project's main channel.
2. **The signal is resampled onto an even 100 Hz grid.** NeuroKit assumes even spacing. The real rate is 99.57 Hz, and treating it as exactly 100 Hz would drift by 22 s by the end of the session.
3. **NeuroKit's `langevin2021` cleaning is the paper's cleaning step.** NeuroKit's documentation cites this paper. The notebook uses NeuroKit 0.3.0, and the paper used 0.2.10. The 0.86 shape threshold was set with this filter, so the two are kept together: a different filter would need a new threshold from a source.
4. **Artifact correction is off.** The paper doesn't describe any, and correcting beats before the checks would hide the failures the checks are meant to catch.
5. **Each interval ends at its beat's timestamp**, as the device's `BI` rows do. The first peak has no interval, so 6,333 peaks give 6,332 beats.
6. **Windows run back to back from the first PPG sample.**
   - The last window is shorter than 10 s.
   - A window's intervals include every interval that overlaps it, so a gap on a window edge is caught.
   - Heart rate is 60 / mean interval.
7. **Template correlation is calculated per window, on the cleaned signal**, following the paper's description:
   - Each pulse wave is a slice as wide as the window's median interval, centred on its peak.
   - The template is the average of those waves.
   - The score is the average correlation of each wave with the template.

   This check uses only peaks *inside* the window, because a pulse wave belongs to the window its peak is in. The centring and edge handling are my choices, because the paper's text doesn't specify them.
8. **The detected beats are estimates, not ground truth.** There's no ECG in Case Study 1, so the cross-checks can only show which beats are *more plausible*.

## Step By Step

The headings match the notebook's section headings.

### 1. Loading PPG & Checking Timing
| Check | Result |
|---|---|
| Samples and length | 506,648 samples over 84.81 min |
| Missing values | None |
| Reliability flag | 100 throughout |
| Step between samples | Never more than 10.91 ms |
| Real sampling rate | 99.57 Hz, not exactly 100 Hz. Hence the resampling (Assumption 2). |

### 2. Resampling, Cleaning & Peak Detection
Resamples to 100 Hz, applies the 0.7–3.5 Hz filter, and detects peaks. **Result:** 6,333 peaks, an average of 74.7 BPM.

### 3. Building The Beat Table
Turns peaks into intervals (`PPI`, ms) and compares them with the device's beats:

| | Device (`BI`) | Derived (`PPI`) |
|---|---|---|
| Beats | 5,041 | 6,332 |
| Intervals over 1.5 s | 9.6% | 0.0% |
| Intervals under 0.5 s | 1.4% | 0.9% |

The device has ~1,300 fewer beats and many long intervals, the signature of missed beats.

### 4. Running The Checks
Runs all four checks on every 10 s window.
- **463 of 509 windows are Acceptable (91.0%).**
- The ratio check fails 6.9% of windows and the shape check 7.5%. 27 of the 46 failing windows fail both.
- No window fails heart rate or gap.

**Sensitivity to the thresholds** (share of windows Acceptable):

| | shape ≥ 0.80 | **shape ≥ 0.86** | shape ≥ 0.90 |
|---|---|---|---|
| ratio < 2.0 | 92.1% | 90.4% | 81.7% |
| **ratio < 2.2** | 92.7% | **91.0%** | 82.1% |
| ratio < 3.0 | 96.1% | 92.3% | 82.7% |

The ratio threshold matters little. Tightening the shape threshold matters more.

### 5. Cross-Checks
Three tests of whether the derived beats and the checks can be trusted:

| Cross-check | What it tests | Result |
|---|---|---|
| **1. Heart rate without peak detection** | Which source's heart rate is right, and are derived beats double-counting? Heart rate is estimated from the strongest frequency in the signal, with no beat detection. | Derived heart rate is within 5 BPM in **83.7%** of windows. The device's is within 5 BPM in 37.5%, and more than 10 BPM *too low* in 45.8% (never too high). Derived beats are off by more than 10 BPM in only 0.8% of windows each way, so they aren't double-counting. |
| **2. Negative control** | Does the filter make *anything* look like a pulse? | White noise passes **0.2%**, and green with its timing scrambled passes **11.2%**, against 91.0% for the real signal. Median shape score: real 0.944, noise 0.801, scrambled 0.783. |
| **3. RMSSD agreement** | Do sources agree on RMSSD in passing windows? | Green vs infrared (same heartbeats): medians 79.9 vs 50.5 ms, **correlation 0.20**. Green vs device: correlation 0.21. |

### 6. Attaching Phases, Quality Over Time & By Phase
- **Over time:** only the first 10 minutes are poor, and the shape score is lowest there.

  | Minutes | Windows Acceptable | Median shape score |
  |---|---|---|
  | 0–10 | 40.0% | 0.84 |
  | Every later 10-minute block | at least 93.3% | at least 0.93 |
- **By phase** (sub-phases grouped under their parent):

  | Phase | Windows Acceptable |
  |---|---|
  | `unlabeled`, `startup` | 0% |
  | `biometric_baseline` | 25.0% (3 of 12) |
  | `ser_baseline` | 58.8% |
  | `subject_idle` | 74.6% |
  | Every other phase | at least 93.2% |

### 7. Beat Table & Mask Outputs
Saves the beat table and the window mask. **Result:** 463 of 509 windows kept, containing **90.2% of beats**.

## Conclusions & Reasoning

| Conclusion | Reasoning |
|---|---|
| **Derived beats replace the device's `BI` for HRV.** | They have almost no long intervals (0.0% over 1.5 s vs 9.6% for the device). Their heart rate agrees with an independent estimate where the device's doesn't. The device's heart rate is only ever too *low*, which is what missed beats cause. The negative control shows their high pass rate isn't just the filter making everything look regular. |
| **These beats are more plausible, not proven true.** | There is no ECG. The cross-checks use the same signal or participant, so they show the device is worse without proving the derived beats are accurate. |
| **Heart rate can be used with confidence. RMSSD is low confidence.** | The source found excellent heart-rate agreement but insufficient RMSSD agreement in windows passing these checks. This data shows the same pattern: green and infrared see the same heartbeats yet their RMSSD correlates at only 0.20. Passing the checks is necessary for trusting HRV, but not enough. |
| **The first ~10 minutes have a real signal problem.** | 40% are Acceptable there and at least 93% afterwards. The shape score is lowest there (0.84 vs at least 0.93), so the pulse shape itself is poor, not just the intervals. The data doesn't show what the cause is. |
| **A pass is good evidence, not a guarantee.** | Scrambled green, which has no real beats, still passes 11.2% of the time. The checks are a filter that removes most bad data, not proof that a window is good. |

## Still Open

- **Whether green or infrared gives the more accurate RMSSD.** Only an ECG could settle it.
- **Sensor location.** The source used the inner upper arm. This study also used the arm, but whether it was the same spot hasn't been confirmed, and the source's results may not carry over to a different placement.
