# Understanding Pin analysis

## Choose a view

**Pin balance**, **Load coverage** and **Voltage drop** share their session and load filters. The chart length controls only the displayed timeline. **Events** and **Voltage drop** can read the live session or a saved LiveSession. Open CSV and Live switch both views together. All power figures on this page refer to the estimated PSU connector load.

## Custom events

**Events** adds a tile for a configured spread or pin threshold when it differs from the fixed choices. A spread limit of 1.25 A, for example, counts consecutive polls strictly above that value. Event clips use raw crossings. The separate alarm timer determines when to notify. Changing a custom threshold restarts that custom event track. Fixed reference tracks remain available.

## When the numbers hold steady

On Pin balance, the first row tracks every valid pin sample in the session, regardless of your selection. The second row and the cards track the selected view. **Below 350 W** or **Above 600 W** means the latest reading falls outside the selected range. Check the first row for an advancing count and timestamp. Classification uses unrounded power, so the displayed watts can round to a boundary.

A filtered **Session** retains earlier matches and resumes as soon as another reading qualifies. In **Last 60 s**, older matches expire as new readings arrive, even when none qualify. Switch to **All loads** at any time. Changing views preserves the measurements. To save a summary, choose **Export CSV** before leaving the session. Full session recording is a separate setting.

## Current on individual pins

- **Share** divides the sum of one pin’s readings by the sum of all six pins’ readings. The center line is exactly one sixth, displayed as 16.67%. A pin carrying 17.00% is about 0.333 percentage points above equal share. A dash means the total is zero.
- **Mean A** is the arithmetic average of the sampled current.
- **RMS A** is the square root of the average of each current reading squared. At a constant resistance, 6 A and 10 A for equal times produce the same average resistive heating as a steady 8.246 A, even though their arithmetic mean is 8 A.
- **Min A** and **Max A** track each pin independently.
- **High %** and **Low %** show the share of readings where the pin ranked highest or lowest. Two tied pins each get half a credit. Six equal readings give each pin one sixth of a credit. The six percentages in each column sum to 100% before rounding.
- **Thresholds** gives per-pin counts and measured time above 9 and 9.2 A. The five numbers under the table count qualifying polls. Multiple pins above a limit in the same poll count once there. A single hit has unknown duration. The original CSV represents an isolated hit with a positive count and zero measured milliseconds.

## Four headline numbers

- **Average spread** averages the difference between the highest and lowest current within each sample.
- **Peak spread** is the largest of these differences.
- **Mean gap** is the highest per-pin mean minus the lowest per-pin mean.
- **RMS gap** is the highest per-pin RMS minus the lowest per-pin RMS.

If pins trade places often, average spread can be substantial while mean gap stays close to zero. Check the highest individual RMS as well as the gap. A small gap can coincide with high current on all six pins.

## Distinguish isolated peaks from persistent differences

P99 and P99.9 use the nearest rank on sampled spreads rounded to 0.001 A. With fewer than 100 or 1,000 readings respectively, they equal the rounded maximum. At 1,000 ms polling the last minute contains about 60 samples, so use the session view to estimate these percentiles.

The Thresholds dialog reports sample counts, total elapsed time and longest run strictly above 1, 2 and 4 A. A run starts at the first qualifying sample and ends at the last consecutive qualifying sample. A lone reading has no measured duration. Time is excluded across poll-rate changes, error-counter changes, rejected samples, test alarms, missing intervals over 1.5 times the polling target, and samples outside the selected filter. Observed time uses the same continuity rule across eligible samples. These durations are estimates from discrete readings. The analysis thresholds never trigger an action.

## Voltage drop

**Voltage drop** groups fresh PSU and GPU auxiliary readings by paired connector power. **Gap ms** reports the average absolute time difference. **Avg mV** is the average signed PSU-to-GPU difference. Click a point to inspect the readings and the time difference. See VOLTAGE_DROP.md for the timing rules and file format.

## Event replay

Choose one of the three spread limits or two maximum-pin limits. Adjacent qualifying readings form an event. The number of events can be much smaller than the number of above-limit samples. Each track stores the latest 16 events and counts all events. Peak spread provides a separate view of the largest spread in the entire run even when no threshold was exceeded.

The 30-second chart shows up to 15 seconds before and after the highest reading in an event. Blank areas can occur at the start or end of a recording. For a long event, the header covers the whole event and the chart stays centered on its peak. Use the Poll controls to inspect adjacent samples. A single sample cannot establish how long a spike lasted. An event is an analysis result, independent of the configured alarm actions.

Open CSV uses a complete LiveSession file. Pin analysis summaries lack individual polls. Older files without a polling target use an estimated interval from timestamps. The importer restores known PSU increments where rounding allows. Test and disconnected rows are excluded. Timing near gaps can differ slightly from live analysis. An invalid file, a mix of active ports or out-of-order timestamps can prevent import.

## Data and limits

Only the active Safeguard+ PSU connector is analysed. Starting a new session, using Reset session or changing the measured port clears live analysis data. A replay stays available until you choose Live, open another file or close the app. Synthetic alarm readings are excluded. Rolling windows cover the 60 seconds ending at the latest valid sample, excluding the left boundary. Readings freeze when monitoring stops or the PSU is unavailable. Look at the last qualifying timestamp when using the load filter.

Means, RMS, occupancy and percentiles weight each sample equally. Keep polling intervals consistent across runs. Export includes minimum and maximum poll targets, sample timestamps and the actual port. Each file contains six rows per nonempty view. The common spread columns repeat on each pin row. Use the full LiveSession CSV when you need individual polls.

For pin statistics the 350–600 W filter includes both endpoints and uses the sum of fresh pin currents multiplied by the latest PSU-side voltage, refreshed about once a second. The estimate excludes PCIe slot power. AmpSpread obtains GPU power separately from the NVIDIA driver.

## Match a full recording to a summary

For recordings from v9.8.88 onward, the importer uses the full timestamp, polling target and unrounded currents and voltage. It checks the calculated load and range flag. A summary can cover only part of a file if you exported while recording, reset the session or started full recording at a different time.

For manual checks, take the **all / session** row of the Pin analysis summary and keep the matching port from **first_sample** through **as_of**, inclusive. In new LiveSession files use **Pin Sample At** to select those rows. Count rows where **Pin Analysis 350-600 W** is 1 and average their **Pin Gap A** values. A mean absolute deviation is a separate statistic. The Analyze summary covers the file as a whole and has a dedicated section for this load band.

| Field | Meaning |
| --- | --- |
| 12V-2x6 Power W | Sum of the six currents times the latest PSU +12 V reading, recalculated every pin poll. |
| Pin Sample At | Timestamp with UTC offset and sub-millisecond precision when available. Timestamp remains available at local millisecond precision. |
| Pin Poll ms | Poll target that the engine applied to the reading. |
| Pin Analysis 350-600 W | 1 inside the inclusive band, 0 outside it. Blank identifies excluded readings such as test samples. |
| GPU Power W | NVIDIA board watts for each distinct driver observation seen by the pin worker. A zero is a reading. A blank means there is no new valid value. |
| GPU Power At | Driver observation time with UTC offset. Independent of GPU Voltage At. |

When finding average GPU power, average only the populated GPU Power W cells. A driver observation can be missed if it is replaced between pin polls. The Sensors page uses the driver's own cadence. The voltage filter uses the matched packet's voltages and currents independently.

In older LiveSession files the 12V-2x6 Power W field may repeat for about one second. AmpSpread reconstructs the pin load from the recorded currents and supply, restoring known ADC steps where possible. The importer estimates polling cadence from the recorded timestamps. The original files lack sub-millisecond pin timestamps and generally lack GPU power. Elapsed times can differ slightly, especially across many separate intervals.

This software cannot reconstruct brief events missed by the PSU or measure resistance, connector temperature or the six ground currents. A lower spread alone does not establish lower heat or risk.
