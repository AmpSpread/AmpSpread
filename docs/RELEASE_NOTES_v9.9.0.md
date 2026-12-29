# AmpSpread v9.9.0

Windows x64 for MSI MPG Ai1300TS PCIE5 and MPG Ai1600TS PCIE5 power supplies connected over USB. This covers the changes since the previous public desktop release, **v9.8.78**, including the work in v9.8.79 through v9.8.89 and the final v9.9.0 revision.

### Monitor and timeline

- The top row shows highest pin, total current, NVIDIA GPU power, estimated voltage drop, **Peak spread** and **Current spread**. The last two stay on the right. Peak spread keeps the first timestamp of the largest gap since Start or Reset. Reviewing history leaves both the peak and latest reading visible, with the selected spread underneath.
- The six pin currents and raw spread now share a cursor and time axis. Pin balance shows each current’s difference from the six-pin mean. Limit markers, the raw range and inspection values use the original polls. Amber ticks mark interruptions and red dots mark qualified alerts.
- **Smooth** uses time-weighted lines with the raw range underneath. **Raw** shows the original currents. The spread plot always uses raw readings. Anti-aliased traces, fractional time labels, **Fit Y** and updates at the pin polling rate make 100 ms recordings easier to read.
- Hover to inspect the nearest poll, click to select, use the arrows to step and press Space to play or pause. Scrub through retained readings or choose **15 s**, **1 m**, **5 m** or **All**. Review retains up to 144,000 polls. Monitoring continues during review.
- Left-drag either chart to pan in time. Drag vertically on the upper chart to move the current scale. Use the wheel or Shift-drag a box to zoom. Esc or right-click cancels a drag. Double-click, Live or Reset returns to the latest data. The first drag preserves the time on screen as review opens.
- Click a pin label to focus it or right-click to hide it. Hiding the last visible trace restores all six. Hidden pins still count in limits, statistics and the raw range. Toggle **GPU W** with G, **Drop mV** with V and full screen with F11. Esc exits full screen.
- **Top spreads** lists peak time, high and low pins and spread. Click a row to inspect a 15-second window or its arrow to open the full event replay. Light and dark themes cover Monitor and Sensors. Compact mode and the bar view remain available.
- Ctrl-drag either plot to open **Sessions → Range**. Endpoints snap to recorded polls. Review raw statistics, interruptions and alerts, then export the selection as CSV. The selection stays in memory until it is replaced or the app exits.

### Pin analysis

- **Pin balance** tracks the whole session and last 60 seconds for both All loads and 350–600 W. All four views update together. Changing the filter leaves logging and alarms alone. Export CSV writes six rows per nonempty live view.
- See each pin’s mean, sampled RMS, minimum, maximum, current share and distance from an equal one-sixth share. High and low percentages divide tied readings equally. The summary separates average and peak instantaneous spread from the gaps between pin means and RMS values. It also identifies the highest pin.
- **Thresholds** reports P99 and P99.9 spread, sample counts, total measured time and longest runs above 1, 2 and 4 A spread and 9.0 and 9.2 A per pin. One isolated poll adds a count with no measured duration. Sampled RMS and percentiles can miss changes between polls.
- **Load coverage** shows the latest connector estimate, total and selected counts, last match and whether a reading is below, inside or above the band. It distinguishes a stopped session or unavailable PSU from a filter waiting for a match. The 60- and 180-second charts work independently of the statistics window.
- **Events** separates excursions from individual above-limit polls. Inspect the latest 16 events per threshold and the session peak with up to 15 seconds on either side. Custom pin and spread limits appear alongside the fixed tracks. A raw crossing can precede an alert when a delay is set.
- **Events** and **Voltage drop** can open a completed LiveSession CSV or return to live readings together. File analysis runs in the background, isolated from live alerts. The final layout focuses on one session at a time. The interim comparison, baseline and saved-range controls have been removed.

### Sensors, GPU power and voltage

- **Sensors** groups PSU, rails, GPU and connector readings with current, average, minimum and maximum values. Watts are highlighted. Stopping preserves session statistics and shows averages first. Click a row label to move it to the top or the top label to move it to the bottom. The order is saved.
- **GPU power** uses the NVIDIA driver’s NVML reading. Missing readings stay blank. Total PSU output and estimated connector load remain separate. The chart holds the most recent available driver observation, while session statistics count each timestamped reading once.
- Supported RTX 5090 and 5080 desktop configurations can show dedicated 12VHPWR input voltage from the read-only NVIDIA interface. GPU tools includes diagnostics and retry. Unsupported channels stay unavailable. The app never substitutes PCIe slot or GPU core voltage.
- **Estimated voltage drop** uses time-matched PSU rail and GPU connector readings. Monitor and Sensors show mV and session extrema, with percentages, averages and timing details in Sensors, GPU tools and Pin analysis. Inspect a minute of individual pairs, timestamps, load groups, pair counts and timing offsets.
- Each eligible reading is used once. Missing pairs stay blank and signed differences are preserved. Timing and sensor offsets affect the estimate. It cannot isolate a contact, measure its temperature or trigger a hardware action.

### Saved sessions, alert response and profiles

- **Sessions** opens from Monitor or Sensors with six pages. **Runs** saves local summaries on Stop or Reset after measured activity. Capture a live snapshot, import a completed recording, edit names and notes or save a PNG report. The PNG includes the saved name and omits private notes. Sharing stays under your control.
- New summaries cover all loads and the inclusive 350–600 W band. Older summaries stay readable and editing their notes preserves additional entries. Full recording is a separate option.
- **Response** retains the latest 128 qualified alerts. Inspect the preceding GPU power, minimum and last subsequent readings, first reading below 100 W, highest pin before and after, and when both limits cleared. The ten-second window ends at a data gap. Simultaneous signals share a row. Imported recordings use the current settings. A power change alone cannot establish why the GPU reduced power.
- **Alerts** adds independent delays from 0 to 29,000 ms. Each pin and the spread are timed separately. Different pins, gaps and polling changes cannot complete a previous timer. Zero qualifies on the first eligible reading. Firmware alarms bypass software delays.
- Low-pin and signal-loss warnings help identify one unusually low pin under load or missing telemetry. Optional Windows notifications and a sound at qualification are separate from the saved-incident sound. **Test alarm** creates an isolated synthetic incident and leaves measured pin statistics unchanged.
- **Profiles** saves limits, timing, recording and GPU sensing options. Apply while stopped. The port, folders, startup, fan and tray settings remain independent. Minimize to tray and hidden startup are optional. Click the tray icon to restore the app. Closing the window still exits.

### Recordings, replay and analysis

- The 350–600 W filter and the recorded connector-power field now use each poll’s six fresh currents multiplied by the latest PSU +12 V reading. Both endpoints are included using unrounded inputs. GPU power and voltage-pair timing do not determine eligibility.
- Full recordings retain higher precision, exact pin timestamps, the applied polling interval, band membership, timestamped GPU power and test flags. Voltage-pair data is included in full and incident CSVs, incident JSON, summaries and offline analysis. A range export may repeat the displayed GPU value. Use a complete recording for separate driver observations.
- **Analyze** reports matching polls, mean connector watts, average and peak spread and RMS gap for 350–600 W. Match the port and snapshot time bounds when checking a live export against a longer recording. Existing files remain readable where the required fields are available.
- **Recorder** shows queue depth, rows, buffered bytes, write and sync timing, target and actual cadence, P99 interval, jitter and estimated missed polls. The CSV writer queues up to 256 polls and drains on Stop. A full queue or write error stops logging with a warning while monitoring continues.
- Optional file rotation and archiving apply at the next monitoring start. Each part has a header and imports separately. The session summary spans the run. Buffered data can be lost on sudden power loss. Archived files continue using disk space.

### Performance, fan controls and compatibility

- Alarm history now uses a circular buffer. Simultaneous reasons share local storage and pre-trigger samples transfer directly into incidents. Long captures and replays reuse storage while retaining peaks and edges.
- The graph exchanges reusable drawing buffers, copies wrapped history in contiguous blocks and caches review bounds while dragging. A replaced display frame does not skip alarm processing. Hidden graphs release drawing buffers. Review keeps ordinary pin readings in a compact lossless format with a full-precision fallback.
- Replay saving merges ordered data in one pass with a fallback for duplicate or out-of-order input. CSV writing and offline reading reuse storage. Pin analysis uses bounded histograms and a rolling window. Sensors avoids repeated font measurement and limits routine refresh requests to twice per second. Alarm and status changes bypass that limit.
- PSU fan control caches the device identifier per connection, avoids duplicate warning updates and redraws less during slider movement. Apply, acknowledgement, readback, cooldown, fan recovery, guards and USB commands retain their existing behaviour.
- Built with Go 1.27.5. No Go installation is required. Pin polling remains 100–1000 ms and GPU polling 1000–10000 ms. Existing settings, recordings and fan recovery files retain their locations. The new analysis features send no GPU power commands and do not change PSU firmware limits.

### Download and update

Download **AmpSpread-v9.9.0-Windows-x64.zip**, close the old copy, extract the whole folder and open **AmpSpread.exe**. The separate EXE contains the same program. If you already run a 9.9.0 preview, replace it manually. If you moved the app and use Windows sign-in startup, save Settings again from the new location.

The ZIP includes an Ed25519 signature for AmpSpread’s updater. The EXE has no Windows Authenticode certificate. Use **SHA256SUMS.txt** to check the downloads. Keep your normal Windows security settings.

### Verification

The Windows x64 executable reproduced byte for byte from the revised source. Portable tests with race detection, Windows cross-compilation, static executable checks, updater authentication and rejection of a modified executable passed. Native Windows desktop and physical PSU/GPU testing were outside the build environment. See the included Windows checklist. Monitoring data cannot certify connector condition.

**Windows ZIP SHA-256**

`94d215ca053177bd2d59369624d63c9f2858db097455936bc8e8931d4006d174`

### Support AmpSpread

If AmpSpread is useful to you, you can [support its development on Patreon](https://patreon.com/AmpSpread).
