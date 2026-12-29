# Using the Monitor

Choose **Monitor**. If you see gauges, select **Show timeline**. Normal mode shows both charts, pin balance and Top spreads. Compact mode gives both charts more space. The **Light** or **Dark** button changes the Monitor and Sensors colours. Other pages retain their original styling.

## Inspect a reading

1. Click a **Top spreads** row to centre a 15-second view on the event peak. The arrow at the end of the row opens the detailed event replay. If the peak predates the review buffer, AmpSpread opens the event archive when available.
2. Click either chart. Both charts share the same time axis. Read the selected poll's timestamp to the millisecond and its six raw currents. The balance bars show each pin's signed difference from that poll's six-pin mean in amperes. Their common scale expands to fit the largest difference.
3. Use the left and right arrows to step one recorded poll, or use the buttons beside the timestamp. Drag the slider for larger moves. **Play** or Space uses the recorded timing. Play at the end restarts at the first retained sample. Click the chart first to give it keyboard focus.
4. Select **Live** during monitoring, or **Reset** in the chart footer after stopping. Double-clicking either plot also resets the view. Escape clears the pin focus and returns to the latest data. The separate **Reset session** command clears session statistics.

The first four large values, pin balance and dot markers follow the selected poll. The two rightmost cards retain the session peak and latest spread. The smaller caption below Current spread identifies the cursor value. The Top spreads list, alarm state and footer describe the session. While you review, new measurements continue to arrive. The review view holds a snapshot until you return to the latest data. Click **All** again to refresh it. Leaving for Sessions, Pin analysis or Sensors pauses playback and retains the selected poll.

## Change the view

| Control | Behaviour |
| --- | --- |
| Hover | Read the nearest raw poll with a shared crosshair and millisecond timestamp. |
| Ctrl-drag either plot | Inspect a range and export its raw polls in Sessions. |
| Right-click a pin label | Hide or restore that trace. The raw range and alarm calculations still use all six pins. |
| GPU W or G | Toggle the latest available driver power trace. Display range is 0–650 W. |
| Drop mV or V | Toggle estimated matched voltage drop dots. Display range is −100 to +500 mV. |
| Full or F11 | Use the whole monitor for the graph. Press Esc to leave full screen. |
| 15 s, 1 m, 5 m | Follow the most recent readings or centre on the selected poll. The default rolling window is one minute. |
| All | Show all retained readings in the current session. After the buffer fills, the label changes to Buf in review. |
| Smooth | Draw a time-weighted trend for each pin with the raw range shaded underneath. |
| Raw | Draw unsmoothed pin currents. The lower spread plot always uses raw values. |
| Fit Y | Fit all six raw currents in the visible window. Toggle off to restore the full vertical range. Manual zoom can put the limit line outside the plot. |
| Pin label or balance row | Focus that trace. Click again to show all six at full brightness. |
| Left-drag either plot | Pan both plots in time. Pull right for earlier readings or left for later readings. The window stays put when you let go. |
| Drag up or down on the upper plot | Move the current scale when there is room. A deliberate vertical drag takes manual control of Fit Y. The lower plot only pans time. |
| Shift + left-drag on the upper plot | Zoom into a rectangle. You can repeat this at any zoom level. |
| Esc or right-click while dragging | Cancel the gesture and restore the prior view. |
| Mouse wheel | Zoom the chart. Over the lower plot, zoom time and let the current scale fit. |
| Incident count | Open History. |

If you can see the full session, select a shorter time range or use the wheel to zoom in before dragging. The view stops at the first and last retained readings. At the latest reading, drag right to bring older polls into view. Press **Live** to see measurements collected since the start of review.

## What the display means

- Spread is highest minus lowest at the same poll. Red marks show per-pin readings above the configured per-pin limit. Amber marks show raw spread above the configured spread limit. Equality does not qualify. These markers use current display thresholds. Alarm capture also accounts for delay and hysteresis. PSU firmware state is separate.
- At a regular 100 ms cadence, Smooth uses a centred triangular average with a 600 ms radius in the one-minute view. Eleven polls have positive weight in a full window. At the right edge only existing readings contribute. Detail increases at shorter spans. At eight seconds or less the traces show raw detail. Sampling breaks split the lines.
- On very long views, several polls can fall into one screen pixel. The chart retains the first, last, minimum and maximum per pin and the spread extrema for each column. Click or zoom to inspect the original polls.
- GPU power uses the latest valid NVIDIA driver reading. When inspecting a poll, AmpSpread shows the driver value available at that poll. Several pin polls can share a single driver reading. A dash means the value was unavailable. The smaller peak caption covers driver readings during the session.
- In review the estimated drop uses the nearest valid voltage pair within 550 ms of the cursor, measured by its GPU timestamp. A dash means no qualifying pair. The displayed pair time can differ from the pin poll time. Reusing a pair for inspection never increases the statistical count. See VOLTAGE_DROP.md.
- Hardware polling, logs and alarms use the original samples. Smoothing only changes the drawing. Brief changes between polls can go unobserved.

## Retention and recordings

The live renderer uses a rolling ten-minute buffer. Review retains up to 144,000 raw six-pin polls in memory, releasing the oldest 1,000 at a time. At 100 ms this is about four hours. Elapsed time varies with polling and interruptions. The packed history uses about 7.7 MiB of record data at capacity for normal MSI input. An open review snapshot adds up to 11 MiB. Unusual values that need full precision use separate storage. Each of the two reusable chart pixel buffers is capped at 12 MiB. If the display driver rejects a bitmap, the upper chart falls back to raw GDI lines and the lower chart reports when it is unavailable.

Stopping preserves the session for inspection. A new session, reset or exit discards the retained history. To keep a full recording, enable **Settings → Record complete session to CSV** and save before starting the run. Use **Pin analysis → Events → Open CSV** for a previously saved recording.
