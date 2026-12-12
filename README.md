# Zot Monitor Filter

A MATLAB filter that uses accelerometer data to find the parts of a sleep ECG that are messed up by movement, and cleans only those parts.

**Status:** finished class project (BME 130, Dec 2026). It needs DREAMT data from PhysioNet to run (not included).

![Four panels: original ECG, filtered ECG, time-aligned accelerometer, and disturbance scores, with flagged regions shaded](images/zmf-four-panel-output.png)

## The problem

When someone rolls over in their sleep, a wearable ECG picks up motion noise that can look like heartbeats or hide real ones. Heart rate algorithms then count beats that aren't there, or report heart rates that aren't physically possible. The usual fixes have problems. Filtering the whole recording also distorts the clean parts, and throwing out the noisy parts loses data.

Our idea was to use the accelerometer as a witness. If the wrist was moving, that stretch of ECG is suspect, so we filter it, and filter harder the worse it is. Everything else stays untouched.

This was our final project for BME 130 (Signals and Systems) at UC Irvine. We were a team of six.

**My part:** I helped with the research, analyzed the results, and proposed the future improvements (keeping the P and T waves by setting the R-peaks aside before a wider band-pass).

## How it works

1. **Score every 1-second window three ways:** ECG amplitude spikes, high-frequency ECG noise (25 to 45 Hz), and accelerometer motion.
2. **Put the scores on the same scale** with robust z-scores, which use the median and MAD so a few huge spikes don't throw off the scale.
3. **Line up the two sensors.** The ECG and accelerometer were recorded on different devices, so they can be off by several seconds. The script slides one score series against the other and picks the shift with the highest correlation.
4. **Flag and filter in two tiers:**
   - *Mild tier* (motion or ECG disturbance): baseline wander is removed with two median filters in a row, then a 40 Hz low-pass.
   - *Heavy tier* (the ECG itself looks disturbed): the same steps plus a 5 to 25 Hz band-pass.
   - Filtered sections are blended in with 0.25 s tapers so the edges don't create fake peaks.
5. **Compare before and after.** It detects R-peaks in both signals and reports beat count, average/min/max heart rate, implausible beats (below 40 or above 140 BPM), and the QRS-to-noise ratio inside the flagged regions.

## Results

Here are the results on the DREAMT recordings we analyzed:

| | Original | Filtered |
|---|---|---|
| QRS-to-noise ratio (flagged regions) | 6.1 | 13.7 |
| Implausible beats | 20 | 9 |
| Detected R-peaks | 25,666 | 25,651 |

The QRS-to-noise ratio more than doubled and the implausible beats dropped by more than half. The total beat count barely changed, which is what we wanted. The filter cleaned up the noise without deleting real heartbeats.

## Limitations

- **P and T waves are still lost** in the heavily filtered sections. The 5 to 25 Hz band-pass keeps the sharp QRS but cuts the slower P and T waves.
- **R-peaks shrink** in those sections, to about 250 µV compared with about 350 µV in clean sections.
- **Some big noise bursts survive** filtering.
- **Sleep only.** We only tested sleep recordings. Walking or exercise would cause much stronger motion artifacts.
- **The rhythm-based beat picker isn't wired in.** The script includes a `rhythmBeats` function (dynamic programming over candidate beats), but the main script never calls it. The "+ Rhythm" column just repeats the filtered results.

## What I'd improve next

Our idea for the P/T wave problem is to find each R-peak first and set it aside. Then filter what's left with a wider band-pass that keeps the slow P and T waves, and add the R-peaks back. That should keep both the timing and the shape of the beats.

## How to run it

**You'll need:** MATLAB with the Signal Processing Toolbox. The Wavelet Toolbox is only needed if you turn on `useWavelet`.

**Data:** The script expects a 100 Hz CSV from the [DREAMT dataset](https://physionet.org/content/dreamt/) with `TIMESTAMP`, `ECG`, `ACC_X`, `ACC_Y` and `ACC_Z` columns. DREAMT is restricted-access, so you need a PhysioNet account and you have to sign its data use agreement. That's why no data is included in this repo.

1. Get access to DREAMT on PhysioNet and download one subject's 100 Hz file, for example `S003_PSG_df.csv`.
2. Put it in the same folder as `src/zot_monitor_filter.m`, or just run the script and pick the file when it asks.
3. Run `zot_monitor_filter.m`. The stats print in the Command Window and the four-panel figure opens.
4. Settings like thresholds, filter corners, and the view window are at the top of the script.

## What I learned

- Using a second sensor as a reference for signal quality is a useful idea. The same trick could work for PPG or EEG.
- Robust statistics (median/MAD) matter when your data has huge outliers.
- Every filter is a tradeoff. The band-pass that rescued the QRS also wiped out the P and T waves.

## Team and credits

Jeremy Cortez, Nami Ducatt, Samantha Guardado, Nick Ciccone, Michael Henning, MarcAnthony Paolieri. BME 130, UC Irvine, Fall 2026.

The team's main repo is [JeremyCortezz/Zot-Monitor-Filter](https://github.com/JeremyCortezz/Zot-Monitor-Filter). This repo has the version of the script from our final submission, without any data.

**Data:** Wang, K., et al. *DREAMT: Dataset for Real-time sleep stage EstimAtion using Multisensor wearable Technology* (v2.2.0). PhysioNet (2026). https://doi.org/10.13026/3f7y-2d80

**Small fixes since the submission:** the plot window now centers on the worst flagged region (it was stuck at 0 to 30 s), and a print statement that was missing an argument is fixed.
