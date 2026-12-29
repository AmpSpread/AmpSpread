# AmpSpread 9.9.0 session guide for Windows x64

Pin analysis has four views. Sessions has six tabs. Each new session summary tracks all loads and 350–600 W. Existing session files, recordings, notes and profiles stay in their original folders. The application reads older summaries and preserves any extra load entries when you edit notes.

## Getting started

Close the previous copy, extract the Windows ZIP into a new directory and open **AmpSpread.exe**. Existing settings and recordings use their previous locations. For startup at sign-in, open Settings in this copy, verify the startup checkbox and save. Keep your older executable for rollback. The updater verifies an Ed25519 signature. The Windows executable has no Authenticode signature.

The last two cards on the Monitor timeline are **Peak spread** and **Current spread**. Peak spread records the largest individual high-minus-low difference since Start or Reset and the time it was first recorded. It stays fixed during review. The last card keeps the live spread or the last measured spread after Stop. A smaller line shows the selected poll when inspecting history. In the bar view, the same two measurements occupy the right column.

## Review a spike

- Hover over either plot to see the nearest raw poll and millisecond timestamp.
- Left-drag to pan. Shift-drag on the upper plot to zoom. Ctrl-drag in either plot to open **Range** with raw statistics, gaps, alerts and CSV export. The chosen endpoints snap to the nearest visible polls.
- Right-click a pin label to hide or show its trace. Left-click to focus. Hiding the sixth trace restores all six. Hiding a trace never removes that pin from the limits, statistics or raw envelope.
- Toggle **GPU W** with G and **Drop mV** with V. **Full** or F11 fills the monitor. Esc exits full screen. To use the other shortcuts, give the graph keyboard focus first.
- Red dots on the spread strip mark qualified signals. Amber ticks at the top mark interruptions. Existing raw threshold markers can appear before a delay expires.
- The optional GPU line shows the last available NVIDIA reading at each pin poll. The voltage dots use matched pairs. Display scales are fixed at 0–650 W and −100 to +500 mV. Values outside those ranges are clipped visually. A range export includes the displayed driver values, which can repeat, and the individual paired drop values with their timestamps. Use a full recording for independent driver observations.

## Save and review a session

Open **Monitor → Sessions** or **Sensors → Sessions**. Session summaries save locally when you stop or reset an active measured run. A summary contains aggregates and the latest 128 alert responses. Full CSV logging is optional and remains a separate setting.

| Page | What to do |
| --- | --- |
| Runs | Capture a snapshot while playing, import a completed LiveSession CSV or browse saved summaries. Enter a session name and notes, then choose Save notes. Share PNG writes a local report with the saved name. It omits the private notes and never posts online. |
| Response | Inspect the preceding NVIDIA power, the lowest and last later reading, the first reading below 100 W, current recovery and the highest pin before and after. Capture again to refresh a live run. |
| Recorder | Check the CSV queue, row count, buffered size, last sync, write time, target and actual polling, P99 interval, jitter and estimated missed polls. Open sessions shows the folder. |
| Alerts | Save independent timers, a qualification sound and Windows notifications. Choose Pin and spread limits to edit the thresholds in Settings. |
| Profiles | Save the current limits, timing, recording and GPU sensing settings under a new name. Apply a profile while stopped. Port, startup, folders, fan control and tray options stay separate. |
| Range | Inspect the most recent Ctrl-drag selection and export its raw polls. This selection stays in memory until replaced or the app exits. |

The **Sensors** page also remembers row order within each table. Click a row label to bring it to the top. Clicking the first row label sends it to the bottom.

## Reading the results

GPU power comes from NVIDIA NVML. An unavailable driver reading stays blank. Connector load is the sum of the six pin readings in one sample multiplied by the PSU rail reading for that poll. The program does not infer the timing of individual hardware conversions. GPU power, connector load and paired voltage have distinct sources and timing. The 350–600 W filter includes both endpoints. The All loads view also includes estimates above 600 W.

**Events and time.** An excursion starts at the first sample strictly above the configured spread limit. A new excursion starts after a clear, gap or exit from the band. Over % uses elapsed time between consecutive eligible polls above the threshold. One isolated poll has no known duration. High and low percentages split ties. P99 and P99.9 use the 1 mA histogram. RMS is calculated over sampled currents and can miss faster changes.

**Response.** The ten-second window starts when an alert qualifies. It uses each timestamped driver observation once. The first sub-100 W observation is a reporting marker. It does not prove that a power limit executed. Both limits clear means the first later pin sample at or under both current limits. Incident closure also requires hysteresis and the post-alarm interval. A gap interrupts the response window. Coincident signals share one row. Imported recordings are evaluated under the current settings. Earlier CSVs can lack driver power entirely.

## Recording and notifications

The CSV writer queues up to 256 polls and drains on Stop. A full queue or write error stops CSV logging and shows an error. Monitoring continues. Buffered rows can be lost on an unexpected power interruption. Sync runs about once a minute, at rotation and on Stop. Recorder settings apply on the next monitoring start.

Rotation and archiving start disabled. For example, set **Rotate at MB** to 100 and **Keep active parts** to 3 to rotate near 100 MiB and move the oldest parts of this run to **Sessions / Archive**. Each file has its own header. Importing one part covers that part alone. The summary spans the entire monitored run. The archive uses disk space until you remove files.

Independent timers accept 0–29000 ms. Zero qualifies at the first eligible reading. Each pin and spread are timed separately. A change of pin, interruption or a new polling interval cannot complete another timer. Firmware alarms bypass the software delay. A low-pin warning checks for one very low current while the other five are loaded. Signal loss is checked every quarter second after 1.5 polling intervals plus the chosen delay. Signal loss can notify without a pin sample or a response row. The original sound after an incident is saved remains independent.

**Test alarm** creates an isolated synthetic incident. It cannot validate firmware protection. Optional Windows notifications and sounds depend on your system settings. **Profiles → Save tray** saves minimize-to-tray and hidden startup preferences. Click the tray icon to restore the window. The window close button still exits.

## Files and limits

Summaries live in Sessions-990 under the AmpSpread application data directory. Session preferences live in session_preferences.json there. Report images and time selection CSVs go in Reports under your recordings directory. Full CSV files go in Sessions. Share PNG includes the saved run name, so review it before sharing.

No new PSU control commands or GPU power changes are issued by these features. Existing manual PSU fan controls are unchanged. This software cannot measure contact temperature or guarantee protection. See NATIVE_CHECKS_v9.9.0.md for the remaining Windows and hardware checks.
