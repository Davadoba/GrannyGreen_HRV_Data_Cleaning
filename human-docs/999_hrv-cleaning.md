# 999: HRV Cleaning (Combining The Masks)

**Notebook:** [`analysis/999_hrv-cleaning.ipynb`](../analysis/999_hrv-cleaning.ipynb)
**Rule it produces:** [Cleaning Protocol, Rule 4](Cleaning-Protocol.md#rule-4-combining-the-masks), and the final cleaned file.

## What This Notebook Is For

This is the last step. It takes every heartbeat detected in [004](004_ppg-peak-detection.md), looks up what each of the three masks says about the moment it happened, and gives the beat a single label: **Acceptable**, **Shaky** or **Unacceptable**. It also finds the unbroken runs of usable beats and summarises how much usable data each experiment phase has.

**No beats are deleted.** Every beat stays in the output with its flags, so later analysis can use the default rule, a stricter one, or its own.

## Inputs & Outputs

| | File | From |
|---|---|---|
| In | `processed-data/2.1_G1_ppg_beats.csv` | [004](004_ppg-peak-detection.md): the beats (HRV is calculated from these, not the device's `BI`) |
| In | `processed-data/2.1_G1_movement_mask.csv` | [001](001_movement-artifacts.md) |
| In | `processed-data/2.1_G1_respiratory_mask.csv` | [002](002_respiratory-data.md) |
| In | `processed-data/2.1_G1_ppg_peak_mask.csv` | [004](004_ppg-peak-detection.md) |
| In | `data-files/2.1_G1_biometrics.csv` | Phase markers |
| **Out** | `processed-data/2.1_G1_hrv_clean.csv` | One row per beat. Columns are listed in the [Cleaning Protocol](Cleaning-Protocol.md#rule-4-combining-the-masks). |

## How The Masks Are Combined

| Mask | Unacceptable if | Shaky if |
|---|---|---|
| Movement (001) | Inside a movement burst or its 5 s padding | — |
| Respiration (002) | Breathing rate outside 9–24, or no reading | Breathing rate 9–12 or 21–24 |
| Pulse quality (004) | The beat's 10 s window fails any of the 4 checks | — |

- **Unacceptable** if *any* mask says Unacceptable. One artifact is enough to make an interval untrustworthy.
- **Shaky** if nothing is Unacceptable but respiration is Shaky. Respiration is the only mask with a Shaky level.
- **Acceptable** otherwise.

`keep` is True for Acceptable and Shaky.

## Assumptions

1. **Each beat takes each mask's value at the beat's own timestamp.**
   - A beat's timestamp is the *end* of its interval, so the interval itself starts up to ~1 s earlier.
   - This is enough here: the movement mask already pads bursts by 5 s, each breathing reading covers 30 s, and a pulse-quality window's checks include every interval overlapping it.
   - Movement and respiration use the nearest mask row. Pulse quality uses the window the beat falls in.
2. **A beat with no mask data near it fails that mask.** If its quality can't be confirmed, it isn't trusted. "Near" means within 0.1 s for movement (rows are ~0.04 s apart) and 0.5 s for respiration (rows are ~0.09 s apart, at most ~0.21 s).
3. **HRV measures that use successive intervals need both intervals kept.** RMSSD and similar measures use the difference between neighbouring intervals, so they're only valid inside an unbroken run of kept beats. `segment_id` numbers these runs.

## Step By Step

The headings match the notebook's section headings.

### 1. Loading Beats & Phases
Loads the 6,332 beats (84.8 minutes of intervals) and gives each one its phase. The first 5 beats come before the first phase marker and are `unlabeled`.

### 2. Checking Mask Coverage
Checks each mask is in time order, how far apart its rows are, and how many beats fall outside it:
- Movement and pulse-quality masks cover every beat.
- The respiration recording starts after the first **23** beats.

### 3. Attaching The Masks
Adds each mask's value to every beat. Only respiration has unmatched beats: the first 23, which fall before the respiration recording. The last 3 beats come after the final breathing reading. All 26 are respiration *No reading*, and so Unacceptable (Assumption 2).

The first 23 also fail the pulse-quality mask, so this rule only changes the outcome for the last 3.

### 4. Combining Into One Category

| Label | Beats | Minutes | Share of beats | Share of time |
|---|---|---|---|---|
| Acceptable | 3,197 | 43.0 | 50.5% | 50.7% |
| Shaky | 953 | 13.0 | 15.1% | 15.3% |
| Unacceptable | 2,182 | 28.9 | 34.5% | 34.0% |

**Share of beats each mask fails on its own:**

| Mask | Beats failed |
|---|---|
| Respiration | 26.4% |
| Pulse quality | 9.8% |
| Movement | 1.9% |

**Which masks are responsible for the 2,182 Unacceptable beats:**

| Failing masks | Beats |
|---|---|
| Respiration only | 1,488 |
| Pulse quality only | 465 |
| Respiration + pulse quality | 109 |
| All three | 44 |
| Movement only | 40 |
| Movement + respiration | 31 |
| Movement + pulse quality | 5 |

**Overlap between respiration and pulse quality:** of the 5,709 beats that pass pulse quality, 1,519 (26.6%) are then removed by respiration. Respiration fails about the same share (24.6%) of beats that *fail* pulse quality. The two masks pick up different problems. Using only movement and respiration would keep 72.9% of beats, so adding the pulse-quality mask costs 7.4 percentage points.

### 5. Continuous Runs Of Kept Beats
Numbers each unbroken run of kept beats (`segment_id`).

| | |
|---|---|
| Runs | 58 |
| Median run | 30.4 s |
| 90th percentile | 149.2 s |
| Longest | 259.9 s (starts in `sart_4`) |
| Kept time in runs of at least 30 s | 88.0% |

### 6. Quality Over Time
A strip chart showing each mask's label and the combined label for every beat across the session.

### 7. Usable Data By Phase
Kept time per phase, with sub-phases grouped under their parent:

| Phase | Total | Kept | Kept % | Notes |
|---|---|---|---|---|
| `unlabeled` | 4.2 s | 0 s | 0% | |
| `startup` | 19.1 s | 0 s | 0% | |
| `biometric_baseline` | 120.3 s | 24.8 s | 20.6% | Longest run 20.3 s |
| `subject_idle` | 597.4 s | 282.7 s | 47.3% | Many short idle periods |
| `ser_baseline` | 165.6 s | 84.6 s | 51.1% | Longest run 40.4 s |
| `sart_1` | 441.7 s | 362.9 s | 82.2% | |
| `practice_stressor_test` | 57.2 s | 57.2 s | 100% | |
| `stressor_test_1` | 304.7 s | 275.1 s | 90.3% | |
| `sart_2` | 305.5 s | 216.6 s | 70.9% | |
| `task_1` | 353.8 s | 323.1 s | 91.3% | |
| `prs_1` | 312.7 s | 192.7 s | 61.6% | |
| `sart_3` | 208.6 s | 122.5 s | 58.7% | |
| `break_1` | 299.7 s | 260.9 s | 87.1% | |
| `sart_4` | 187.7 s | 118.7 s | 63.2% | |
| `stressor_test_2` | 304.5 s | 273.8 s | 89.9% | |
| `sart_5` | 253.6 s | 165.1 s | 65.1% | |
| `task_2` | 346.1 s | 196.6 s | 56.8% | |
| `prs_2` | 310.0 s | 60.5 s | **19.5%** | Breathing problems |
| `sart_6` | 194.8 s | 117.7 s | 60.4% | |
| `break_2` | 300.5 s | 220.8 s | 73.5% | |

The notebook also has a version with every sub-phase listed separately, including the longest run starting in each. A run that starts in one phase and continues into the next is counted under the phase where it starts.

## What Was Found

- **All three masks line up with the beats.** Only 26 beats lack breathing data, and for 23 of them the outcome is the same either way.
- **65.5% of beats are kept**: 55.9 of 84.8 minutes (66.0% of interval time).
- **Respiration now removes the most data.** It is the only failing mask for 1,488 beats. With beats re-detected from PPG Green, the beat-quality problem that used to dominate has mostly gone.
- **Respiration and pulse quality fail mostly different beats**, so each removes its own share.
- **Movement adds little.** Only 40 beats fail movement alone.
- **Most kept time is in usable lengths**: 88% is in runs of at least 30 s.
- **The two baselines have some data, but not much.** `unlabeled` and `startup` have none.
- **`prs_2` is the only other nearly empty phase** (19.5% kept). 004 shows 96.8% of its pulse-quality windows pass, so breathing is the cause, as 002 also found.
- **The best-covered phases span the whole session**: `task_1` (91.3%), `stressor_test_1` (90.3%), `stressor_test_2` (89.9%), `break_1` (87.1%) and `sart_1` (82.2%).

## Conclusions & Reasoning

| Conclusion | Reasoning |
|---|---|
| **The cleaned output keeps every beat, with its flags, a combined label and a run number.** | Later analysis can use `keep`, use only Acceptable, or apply a different rule, and can always see which mask dropped a beat. This fits the goal of documenting what is usable, questionable and missing, rather than throwing data away. |
| **Breathing, not beat detection, is now the main limit on usable HRV.** | Respiration removes 26.4% of beats, and is the only failing mask for 1,488 of them. Pulse quality removes 9.8% and movement 1.9%. |
| **`ser_baseline` is the only realistic baseline, and only if a minimum-duration rule allows it.** | It has 84.6 s kept, with a longest run of 40.4 s. `biometric_baseline` has only 24.8 s, because pulse quality is poor in the first ~10 minutes. `break_1` (260.9 s kept) remains an alternative reference. |
| **HRV measures must be calculated within runs, not across them.** | The kept data is broken into 58 runs. Differences between intervals on either side of a dropped stretch don't represent consecutive heartbeats, and would distort RMSSD-type measures. |
| **`keep` means the data passed the cleaning rules. It doesn't mean RMSSD is accurate.** | 004 shows RMSSD from green and infrared disagrees even in passing windows (correlation 0.20). The source found RMSSD insufficient against ECG in windows passing the same checks. Heart rate is much better supported. |
| **Deciding which phases are "usable" needs a minimum-duration rule, which hasn't been chosen.** | How many seconds of clean data an HRV measure needs depends on the measure, and should come from a source, as the other thresholds do. |

## Still Open

- **A minimum amount of kept data for a phase to count as usable.** This should come from a published source.
