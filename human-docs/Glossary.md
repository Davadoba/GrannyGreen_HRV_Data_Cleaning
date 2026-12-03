# Glossary

Plain-language definitions of the terms used in these docs and the notebooks. The full list of EmotiBit file abbreviations is in [`claude-docs/Abbrev.md`](../claude-docs/Abbrev.md).

## Heart & Pulse

| Term | Meaning |
|---|---|
| **HRV** (heart-rate variability) | How much the time between heartbeats varies from beat to beat. It's the measure this project is preparing data for. |
| **PPG** (photoplethysmography) | An optical pulse sensor. It shines light into the skin and measures how much comes back, which rises and falls with each heartbeat as blood pulses through the tissue. The EmotiBit has three light colours: |
| &nbsp;&nbsp;**PPG Green** (`PG`) | Shallow penetration. The best suited to heart rate and HRV, and the least affected by movement. **This project's main HRV channel.** |
| &nbsp;&nbsp;**PPG Infrared** (`PI`) | Deep penetration, and less affected by skin tone. Picks up more noise from deeper tissue and from movement. Only used for one cross-check here (RMSSD agreement). |
| &nbsp;&nbsp;**PPG Red** (`PR`) | Moderate penetration. More affected by ambient light and movement. Not used here. |
| **Peak** | The highest point of one pulse wave in the PPG signal. One peak = one heartbeat. |
| **PPI** (peak-to-peak interval) | The time in ms from the previous peak to this one, i.e. one beat-to-beat interval. These are the intervals HRV is calculated from in this project. |
| **BI** (beat interval) | The EmotiBit's *own* beat-to-beat intervals, calculated on the device. **Not used for HRV** here, because it misses many beats in this recording. |
| **IBI** (inter-beat interval) | General term for the time between heartbeats. Used in the name of the discarded notebook `003_IBI-filtering`. |
| **BPM** | Beats per minute (heart rate). |
| **RMSSD** | *Root mean square of successive differences.* A common HRV measure: take the difference between each interval and the next, square them, average, and take the square root. It is very sensitive to a single missed or extra beat, and it only makes sense across beats that really are consecutive. |
| **ECG** | Electrocardiogram, the electrical gold standard for heartbeat timing. Case Study 1 has no ECG (the Polar H10 chest strap wasn't available), so the beats here can't be checked against ground truth. |
| **Template correlation** | One of the four pulse-quality checks. In each 10 s window, the pulse waves are averaged into a "template" wave. Then the check measures how closely each wave matches it (correlation, 1 = identical shape). A low value means the waveform doesn't look like a clean, repeating pulse. |
| **Spectral heart rate** | Heart rate estimated from the strongest repeating frequency in the signal, without detecting any individual beats. Used as an independent cross-check. |

## Breathing

| Term | Meaning |
|---|---|
| **RR** (in this project) | **Respiratory rate**, in breaths per minute, as reported by the respiration belt. *Careful:* in other HRV literature "RR interval" means the time between heartbeats, which is a different thing. |
| **Respiration belt** | A strap around the chest or abdomen that measures how hard it is being stretched (`force`, in newtons) as the person breathes. |
| **`force`** | The belt's raw stretch signal, measured continuously (about every 90 ms). |
| **RR window** | The 30 s of `force` data the belt uses to calculate one RR reading. A new reading is made every 10 s, so consecutive windows overlap by 20 s. |
| **Excursion** | How far `force` is from its own recent typical (30 s median) level. A large excursion (> 10 N) marks a jolt or disturbance of the belt, such as a posture change. |

## Movement

| Term | Meaning |
|---|---|
| **Accelerometer** (`AX`, `AY`, `AZ`) | Measures acceleration along three axes, in g. At rest it reads gravity (about 1 g total). |
| **Gyroscope** (`GX`, `GY`, `GZ`) | Measures how fast the device is rotating around three axes, in degrees per second. At rest it reads about 0. |
| **Magnitude** | The three axes combined into one number, √(x² + y² + z²), so the direction of movement doesn't matter. |
| **g** | Acceleration due to gravity. A still device reads about 1 g. |
| **Movement burst** | A short stretch where the 5 s rolling average of rotation speed is above 30 deg/s. |
| **Rolling mean / rolling standard deviation** | The average (or spread) over a short window that slides along the recording, e.g. "5 s rolling mean". Smooths out sample-to-sample noise. |

## Cleaning Concepts

| Term | Meaning |
|---|---|
| **Mask** | A file that marks every moment of the recording (or every window) as usable or not for one problem. There are three: movement, respiration and pulse quality. `keep` = True means usable. |
| **Window** | A fixed slice of time (10 s for the pulse-quality checks). Windows run back to back from the first PPG sample. |
| **Acceptable / Shaky / Unacceptable** | The three quality labels. See [Cleaning-Protocol.md](Cleaning-Protocol.md#the-three-quality-labels). |
| **`keep`** | True if the data is used (Acceptable or Shaky). |
| **Run / segment** (`segment_id`) | An unbroken sequence of kept beats. HRV should be calculated inside one run, because beats on either side of a dropped stretch aren't consecutive. |
| **Negative control** | A test with a signal known to contain *no* heartbeat (random noise, or the pulse signal with its timing scrambled). If such a signal often passes the quality checks, a pass means little. |
| **Sensitivity check** | Re-running a step with different threshold values to see how much the result depends on the exact value chosen. |
| **Provisional** | Chosen from this data or as a working default, not taken from a published source. It may change. |

## Data & Timing

| Term | Meaning |
|---|---|
| **Phase** | A segment of the experiment, e.g. `biometric_baseline`, `sart_1`, `task_1`, `prs_1`, `break_1`. Phase markers exist only in `2.1_G1_biometrics.csv` and are attached to every other stream by timestamp. |
| **Sub-phase** | A finer marker inside a phase, e.g. `task_1_1`, or a single questionnaire item like `prs_1_PRS-SHORT-3-HardToBeBored` (each ~22 s). Sub-phases are kept separate in the data, and grouped under their parent in some summaries. |
| **`LocalTimestamp` / `timestamp_unix`** | Real-world time in Unix seconds (seconds since 1 Jan 1970). All the files in this project share this clock, which is how they're lined up. |
| **`EmotiBitTimestamp`** | The EmotiBit's own internal clock, in ms since it was switched on. |
| **As-of match** | Matching each row to the most recent (or next) row in another table by time, rather than requiring an exact timestamp match. Used to attach phases and masks. |
| **Resampling** | Putting a signal onto an evenly spaced time grid (here 100 Hz) by interpolating between the real samples, because the analysis tools assume even spacing. |
| **Band-pass filter** | Removes frequencies outside a range. The 0.7–3.5 Hz filter used here keeps 42–210 BPM, the plausible range for a heartbeat. |
| **NeuroKit** | The Python library (NeuroKit2) used for PPG cleaning and peak detection. |

## Experiment Phases (as they occur)

The descriptions below are inferred from the marker names and durations in the data. Check them against the study protocol before citing them.

| Phase | Notes |
|---|---|
| `startup` | Setup at the very start. |
| `biometric_baseline` | First resting baseline (2 min). |
| `subject_idle` | Short idle periods. They occur many times between other phases. |
| `ser_baseline` | Second baseline (~2.8 min). |
| `sart_1` … `sart_6` | SART (Sustained Attention to Response Task) blocks. |
| `practice_stressor_test`, `stressor_test_1`, `stressor_test_2` | Stressor tasks. |
| `task_1`, `task_2` (and `task_N_1`, `task_N_2`) | Physical task blocks. |
| `prs_1`, `prs_2` (and item sub-phases) | PRS-short questionnaire blocks, one sub-phase per item. |
| `break_1`, `break_2` | Breaks. |
| `unlabeled` | Data recorded before the first phase marker. |
