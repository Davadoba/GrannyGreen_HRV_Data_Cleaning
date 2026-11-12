# HRV Data Cleaning: Guide For Readers

This folder explains the HRV (heart-rate variability) cleaning work for **Case Study 2.1, participant G1** in plain language. It is written for people reading, reviewing or continuing the work, not for running code.

- The **notebooks in [`/analysis`](../analysis/)** are the source of truth. Every number in these docs comes from a notebook output, and each claim names the notebook section that supports it.
- **[`/claude-docs`](../claude-docs/)** holds short working notes used by the AI assistant. [`Cleaning-Rules-v0.md`](../claude-docs/Cleaning-Rules-v0.md) there is the condensed version of the protocol described here.

## What We're Trying To Do

The experiment has a series of phases (baselines, tasks, stressors, questionnaires, breaks). Later analysis will compare HRV between those phases. HRV is calculated from the exact time between consecutive heartbeats, so a handful of missed or false beats can distort it badly.

This stage is **cleaning, not hypothesis testing**. The question is:

> Can this data stream be prepared reproducibly, so we know what is usable, what is questionable, what is missing, and why?

Nothing is deleted. Every heartbeat stays in the final file with a label saying whether it can be trusted and, if not, which check it failed.

## The Three Things That Can Spoil HRV

| Problem | Why it matters | How we detect it | Notebook |
|---|---|---|---|
| **Movement** | Moving the arm shifts the optical sensor against the skin and corrupts the pulse signal. | Bursts of fast rotation in the EmotiBit's gyroscope. | [001 Movement Artifacts](001_movement-artifacts.md) |
| **Unusual breathing** | HRV is only interpretable when breathing is between 9 and 24 breaths per minute, because breathing itself changes heart rhythm. | The respiration belt's breathing-rate readings. | [002 Respiratory Data](002_respiratory-data.md) |
| **Poor pulse signal** | Noise in the pulse waveform makes the detector miss beats or invent extra ones. | Four quality checks from a published validation study, run on each 10-second window. | [004 PPG Peak Detection](004_ppg-peak-detection.md) |

Each of these notebooks produces a **mask**: a file that marks every moment of the recording as usable or not for that one problem. A final notebook combines them:

| Step | Notebook |
|---|---|
| Combine the three masks into one label per heartbeat | [999 HRV Cleaning](999_hrv-cleaning.md) |

## How The Pieces Fit Together

```
 EmotiBit accelerometer + gyroscope ──► 001 ──► 2.1_G1_movement_mask.csv ───────┐
                                                     │                          │
 Respiration belt ──────────────────► 002 ──► 2.1_G1_respiratory_mask.csv ──────┤
                                                     │ (cross-check only)       │
 EmotiBit PPG Green ────────────────► 004 ◄──────────┘                          ├──► 999 ──► 2.1_G1_hrv_clean.csv
                                       ├──► 2.1_G1_ppg_beats.csv  (the beats) ──┤
                                       └──► 2.1_G1_ppg_peak_mask.csv ───────────┘

 Biometrics file (phase markers) ──► used by every notebook to label phases
```

The beats themselves come from notebook 004. The EmotiBit reports its own beat intervals (`BI`), but those miss many beats in this recording (see [004](004_ppg-peak-detection.md)). The beats are therefore re-detected from the raw pulse signal.

## Headline Result For 2.1_G1

- **4,150 of 6,332 heartbeats are kept (65.5%)**, covering 55.9 of the 84.8 minutes.
  - 3,197 are *Acceptable*.
  - 953 are *Shaky*: kept, but breathing was near the edge of the healthy range.
- **Breathing is the main limit.** On its own it rules out 26.4% of beats, against 9.8% for the pulse-quality checks and 1.9% for movement.
- The kept beats form **58 unbroken runs** (median 30 s, longest 4.3 min). HRV measures should be calculated inside a run, never across a gap.
- **The two baselines are thin.**
  - `biometric_baseline` has 25 s of usable data.
  - `ser_baseline` has 85 s.
  - `prs_2` (the second questionnaire) is almost empty because of breathing.
- **Heart rate from these beats is well supported. RMSSD (a common HRV measure) should be treated as low confidence**, even on kept data.

The full rules and their reasoning are in **[Cleaning-Protocol.md](Cleaning-Protocol.md)**.

## Documents In This Folder

| Document | What's in it |
|---|---|
| [Cleaning-Protocol.md](Cleaning-Protocol.md) | **Start here.** Every cleaning rule, why it exists, what it removed, how confident we are, and what's still open. |
| [Glossary.md](Glossary.md) | Plain-language definitions of the terms and abbreviations used (PPG, RMSSD, RR, mask, window, and so on). |
| [001_movement-artifacts.md](001_movement-artifacts.md) | Walkthrough of the movement notebook. |
| [002_respiratory-data.md](002_respiratory-data.md) | Walkthrough of the respiration notebook. |
| [004_ppg-peak-detection.md](004_ppg-peak-detection.md) | Walkthrough of the beat detection and pulse-quality notebook. |
| [999_hrv-cleaning.md](999_hrv-cleaning.md) | Walkthrough of the notebook that combines everything. |
| [reusability.md](reusability.md) | What would need to change to run this pipeline on another case study: what breaks, what quietly misleads, what needs re-checking, plus a checklist. |

Each notebook walkthrough follows the same structure:
1. What the notebook is for
2. What goes in and what comes out
3. The assumptions made
4. A step-by-step account of what each section does
5. What was found, and the conclusions drawn from it
6. What's still open

## Running The Notebooks

1. **Data files.** Put the data in these folders at the project root. None of them are tracked by git.
   - EmotiBit files for 2.1_G1 go in `data-files/`.
   - The respiration file `2.1_respiratory_data_0.csv` goes in `unofficial-data-files/`.
   - `processed-data/` is created automatically for the outputs.

   Where to get the files is described in the project [README](../README.md).
2. **Environment.** Use the Python environment in `venv/`. Notebook 004 needs NeuroKit2 (version 0.3.0 was used).
3. **Order.** Run **001 → 002 → 004 → 999**. Notebook 004 reads the movement mask from 001, and 999 reads all the masks.

A fresh run reproduces the saved outputs exactly. This was last checked on 2026-11-12, after the notebooks were tidied for readability.

## Note On The Respiration Data

The respiration recording is from the same participant and session, but it wasn't part of the official data assigned for this task. It is used because breathing rate is essential for judging HRV quality.
