# Voltage drop in AmpSpread v9.9.0

## Get a reading

1. In **Settings**, enable **GPU power, temps & voltage**. For a detailed recording, also enable **Record complete session to CSV**. Choose **Save Settings**.
2. Start monitoring. If monitoring was already active when you enabled full recording, stop and start it again. Save any previous results first.
3. On **Monitor**, look at **Est. voltage drop**. Allow a GPU polling cycle and a pin poll for the first pair. **Sensors** shows the PSU rail, GPU input and estimated drop in mV and percent. In review the cursor can show a nearby valid pair within 550 ms. Its displayed timestamp identifies the GPU read. The original pairing rules below still apply.
4. Open **Pin analysis → Voltage drop**. Select **Session** or **Last 60 s** and **All loads** or **350–600 W**. Filters affect the view only. The table groups pairs by their own estimated connector watts. The bottom row summarizes the selected scope. The graph always covers the last minute of the data.
5. Click a graph point to inspect its timestamps, voltages, mV, percent, power and current. Click it again to follow the latest pair. **GPU tools** also gives the latest pair, count and average time separation.

For example, paired readings of 12.078 V and 11.848 V give **230 mV** or **1.90%**. AmpSpread uses the original values before display rounding. Each valid pair contributes once to the average. The two voltage extremes displayed elsewhere may have occurred minutes apart. They cannot be used to reconstruct a drop.

## What the estimate measures

AmpSpread subtracts the GPU auxiliary input voltage from the PSU +12 V reading. A positive result means the GPU reading was lower. Small negative results at idle can come from independent sensor offsets or timing. They are kept in the statistics. A missing pair stays blank in the recording. A measured zero is a real value.

The estimate includes everything between the two sensing points and any difference in sensor calibration, averaging or timing. It cannot isolate an accessory, one pin, a crimp or a contact. It cannot determine connector temperature, resistance, power dissipated in one component or connector safety. It never triggers alarms, fan control or shutdown. The GPU reading is the dedicated auxiliary input. PCIe slot and GPU core voltages are excluded.

## Timing

- Each GPU voltage reply and each PSU pin packet receive their own software timestamp. These are read completion times. The physical sensors have independent sampling clocks.
- Each new GPU reading can match the nearer unused valid PSU pin packet from the current or previous poll. No extra hardware reads are issued. The matched packet supplies both +12 V and the six currents.
- Maximum separation is half the pin polling target plus 50 ms. This gives 100 ms at a 100 ms target, and 550 ms at 1,000 ms. A voltage query taking over 100 ms is ineligible. Session boundaries, reconnects, duplicate readings and over-age readings are checked.
- At 100 ms pin polling and 1,000 ms GPU polling, expect approximately one voltage pair per second when both sensors respond. Gaps can occur. Pair count and **Gap ms** show coverage and average absolute separation. Widely spaced readings or rapid changes in load make comparisons less reliable.
- The chart breaks the line between pairs more than 1.5 seconds apart and across excluded loads. A slow GPU polling rate may produce isolated dots. With a filter or stopped recording, the last eligible pair retains its timestamp. An unavailable live value can still have earlier session extrema.

## Save a voltage summary

**Export CSV** saves live Pin analysis summaries, including mean, min and max mV, mean percent, mean PSU and GPU volts, paired watts, pair count, and mean and maximum separation. Voltage fields describe the entire connector and repeat across the six pin rows. Read them once per view. Export CSV uses the live session even when you are viewing a file.

**Open CSV** on Voltage drop and Events opens a complete LiveSession recording. These two views share the selected file. **Live** switches both back. The session summary covers the imported data and its graph ends at the last recorded poll. Earlier files without paired voltage data retain their pin analysis. They cannot supply missing GPU voltages. **Analyze** also reads paired data in supported recordings.

## Raw files

LiveSession and incident files retain their original column order up to and including the nine voltage fields below. In v9.8.88 the earlier 12V-2x6 Power W field uses the fresh six-pin calculation for each poll. Its sampling rate changed. The five columns after the voltage fields are documented in PIN_ANALYSIS.md.

| Column | Meaning |
| --- | --- |
| GPU 12VHPWR V | Fresh GPU auxiliary voltage, once per new reading |
| GPU Voltage At | GPU reply time, with zone |
| Paired PSU +12V V | Fresh +12 V from the matched PSU pin packet |
| Paired PSU At | PSU reply time, with zone |
| Paired Connector A | Sum of six currents in that packet |
| Paired Connector W | Matched PSU volts × matched amps |
| GPU minus PSU Time ms | Signed timing difference. Positive means GPU was read later |
| Voltage Drop mV | 1,000 × (PSU volts − GPU volts) |
| Voltage Drop % | 100 × (PSU volts − GPU volts) / PSU volts |

A row may contain a GPU observation with no valid match. Never fill blank cells from previous rows. A match can refer to the preceding PSU poll. Use the paired columns for voltage studies. The older supply column retains the dashboard refresh rate. Pin statistics use every eligible pin poll and the latest displayed supply voltage. Their load bands can differ slightly from the voltage bands near a boundary. Incident JSON stores the observed inputs under `voltage_pair`.
