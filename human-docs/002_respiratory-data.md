# 002: Respiratory Data

**Notebook:** [`analysis/002_respiratory-data.ipynb`](../analysis/002_respiratory-data.ipynb)
**Rule it produces:** [Cleaning Protocol, Rule 2](Cleaning-Protocol.md#rule-2-respiration)

## What This Notebook Is For

HRV is only interpretable when breathing is in a normal range (9–24 breaths per minute), because breathing itself changes the heart rhythm. This notebook uses the respiration belt's readings to label every moment of the session as **Acceptable**, **Shaky** or **Unacceptable** for breathing, and produces a **respiratory mask**.

## Inputs & Outputs

| | File | Contents |
|---|---|---|
| In | `unofficial-data-files/2.1_respiratory_data_0.csv` | Belt stretch (`force`, N) and breathing rate (`RR`, breaths/min) |
| In | `data-files/2.1_G1_biometrics.csv` | Phase markers |
| **Out** | `processed-data/2.1_G1_respiratory_mask.csv` | One row per belt sample: `timestamp_unix`, `RR`, `resp_quality`, `keep` |

The mask is used by [999](999_hrv-cleaning.md).

## How The Belt Works

These points come from the belt's specs and are taken as given:

| Spec | Value |
|---|---|
| Force range | 0–50 N |
| Force resolution | 0.01 N |
| Force response time | 50 ms |
| RR window | 30 s |
| RR advance interval | 10 s |

- `force` is measured continuously. It is the raw stretch signal.
- `RR` is calculated from `force` over a 30 s window, and a new reading is made every 10 s. **A row with an `RR` value is a reading. An empty `RR` cell just means no reading was made at that row. It is not missing data.**
- Consecutive windows overlap by 20 s, so each moment is covered by up to 3 readings.

## Thresholds

From [doi:10.3389/fpsyg.2017.00213](https://doi.org/10.3389/fpsyg.2017.00213): **9–24 breaths/min** is the acceptable range. A 3 breaths/min margin inside each edge is marked Shaky.

| Breathing rate | Label |
|---|---|
| 12–21 | Acceptable |
| 9–12 or 21–24 | Shaky |
| below 9 or above 24 | Unacceptable |

## Assumptions

1. **Each reading describes the 30 s *before* it.** The specs give the window length but not its position. The belt calculates breathing rate live, so it can only use data it has already received.
2. **A reading of 0 is a real measurement.** It means the belt counted no breaths in its window. That is below 9, so it is Unacceptable like any other low reading.
3. **The respiration file uses the same clock as the biometrics file.** This is supported by the agreement check in step 2.

## Step By Step

The headings match the notebook's section headings.

### 1. Loading & Dropping Columns
Keeps `timestamp_unix`, `force` and `RR`. These columns are dropped:
- `timestamp`: a text copy of `timestamp_unix`
- `event_marker` and `condition`: phases come from the biometrics file instead, so every notebook uses one source

No rows are removed.

**Completeness check:** the file has 508 readings over 84.65 min, which is exactly what one reading every 10 s gives.

### 2. Attaching Experiment Phases
Gives every sample the most recent biometrics phase marker, the same way as the other notebooks. As a check, this is compared with the respiration file's own marker column:
- They agree on **99.95%** of samples.
- The 27 that differ are all within 0.21 s of a phase change.

This supports Assumption 3. The respiration recording starts 12.2 s after the first biometrics marker.

### 3. Classifying RR Readings
Labels every reading using the table above.

| Label | Readings | Share |
|---|---|---|
| Acceptable | 281 | 55.3% |
| Shaky | 92 | 18.1% |
| Unacceptable | 135 | 26.6% |

Of the 135 Unacceptable readings:
- 53 are exactly 0
- 69 are between 0 and 9
- 13 are above 24

### 4. Checking Force Against The Specs
Checks whether the belt hardware limits the data:

| Spec | Check | Result |
|---|---|---|
| Response time (50 ms) | Is the time between samples longer? | Yes, ~90 ms. Each sample is a settled reading. |
| Resolution (0.01 N) | How far does the belt move in a typical 30 s window? | ~11.8 N, over 1000× the resolution. |
| Range (0–50 N) | Does the signal hit the ceiling? | Only 4 samples come within 1 N, all at ~45.35 min in `break_1`. The 3 readings covering them are all RR = 0, so already Unacceptable. |

### 5. Belt Disturbances
Tests whether zero and slow readings coincide with jolts to the belt.
- For each reading, it finds the **largest excursion**: the biggest distance between `force` and its 30 s median within the reading's window.
- Anything above 10 N is treated as a disturbance. That is ~1.5× the typical excursion of Acceptable readings.

| Readings | Median largest excursion | Share with excursion > 10 N |
|---|---|---|
| Acceptable | 6.73 N | 17% |
| Shaky | 8.23 N | 38% |
| Unacceptable, RR > 0 | 12.91 N | 71% |
| Unacceptable, RR = 0 | 21.73 N | **100%** |

The same comparison by block:

| Block | Acceptable | Unacceptable | RR = 0 | Median excursion |
|---|---|---|---|---|
| task_1 / prs_1 | 58% | 19% | 3% | 10.14 N |
| task_2 / prs_2 | **17%** | **62%** | **28%** | 15.05 N |
| Everything else | 61% | 22% | 9% | 7.02 N |

### 6. Plots & Quality By Phase
- Breathing rate over time, coloured by label.
- A histogram of all readings.
- A stacked bar per phase showing the share of readings in each label, with a matching table.

### 7. Respiratory Mask For HRV Cleaning
**The rule:** each moment takes the label of the **first reading at or after it**. By Assumption 1, that reading's window always covers the moment.
- `keep` is True for Acceptable and Shaky.
- `keep` is False for Unacceptable, and for *No reading* (the last ~10 s, after the final reading, which no window covers).

| Share of recording time | |
|---|---|
| Acceptable | 55.3% |
| Shaky | 18.1% |
| Unacceptable | 26.4% |
| No reading | 0.2% |
| **Kept** | **73.4%** |

**For comparison:** the stricter rule (keep a moment only if *every* reading covering it is usable) would keep **56.7%**.

## What Was Found

- **The file is complete and lines up with the biometrics file.** It has 508 of 508 expected readings, and 99.95% marker agreement.
- **The belt hardware isn't a limit.** Resolution, response time and range are all comfortably within spec. The ceiling is reached once, inside readings that are already Unacceptable.
- **73% of readings are usable.** Unacceptable readings are mostly too slow.
- **Zero and slow readings happen when the belt is disturbed.** Every RR = 0 reading has a jolt above 10 N in its window, as do 71% of the other Unacceptable readings, against 17% of Acceptable ones. A disturbance alone doesn't make a reading Unacceptable, though: some Acceptable readings have large disturbances too.
- **Breathing slows over the session.** Phase medians are ~18–19 breaths/min early on (`sart_1` 17.91, `stressor_test_1` 18.91) and ~11 by the end (`sart_6` 11.19, `break_2` 11.27). Shaky and Unacceptable readings become more common in the second half.
- **`task_2` / `prs_2` is the worst block.** Only 17% of its readings are Acceptable, and all 5 readings under the `prs_2` parent marker are Unacceptable. [001](001_movement-artifacts.md) found small, frequent rotations during the `prs_2` items, which fits the higher belt disturbance here.
- **Fast readings (above 24) are rare.** There are 13 in total: 6 between minutes 5 and 23, and 7 in the final ~3 minutes.
- **The first reading (8.8, Unacceptable)** is at the recording's very first sample. Its window falls entirely before the recording, so it can't be checked against `force`. In the mask it only labels that one sample.

## Conclusions & Reasoning

| Conclusion | Reasoning |
|---|---|
| **Use the belt's own RR, and drop Unacceptable moments from HRV.** | The checks show nothing wrong with the belt's measurement. RR = 0 is a measurement, not a gap to fill. The zero and slow readings come with large belt disturbances, so this data can't tell real slow breathing from a jolt confusing the breath count. Either way the window is outside 9–24 or isn't steady breathing, so HRV from it shouldn't be trusted. |
| **Expect little usable HRV in `task_2` / `prs_2`.** | That block has the fewest Acceptable readings and the largest disturbances. Comparisons involving it should note the reduced coverage. |
| **The first 12.2 s of the biometrics recording has no breathing context.** | The respiration recording starts 12.2 s after the first biometrics marker. |
| **The mask rule is still a decision to make.** | The simpler rule (73.4% kept) is used because the moment is always inside the reading's window. The stricter rule (56.7%) is more cautious, since each moment is covered by up to 3 windows, but it drops a further ~17% of the session. |

## Still Open

- Which mask rule to adopt: first-reading-after (current) or all-covering-readings (stricter).
