# AmpSpread 9.9.0 Windows acceptance checks

The Windows x64 executable and Windows test binary were cross-compiled. The release validator inspected the executable, resource manifest, icons and imports. The items below still require a Windows desktop or physical hardware. They are not recorded as passed.

1. Keep the old folder. Start the new copy and verify the saved port, limits, polling, selected recording directory and startup path. Confirm that an unplugged PSU leaves the UI accessible.
2. Open Monitor at 100%, 150% and 200% scaling. Check both themes, bars, compact mode, smallest window and maximized view. During review, compare the two spread cards with a known raw poll and the session maximum.
3. Pan and zoom. Toggle overlays. Hide and restore a pin. Use Ctrl-drag on both charts, export and compare raw endpoints. Enter full screen using F11, exit with Esc and verify the original window on a second display.
4. Record an ordinary workload. Compare Monitor and Sensors with the driver. Toggle GPU sensors off and confirm that GPU power is unavailable while connector analysis continues. Move sensor rows and restart to confirm their order.
5. Test recording in a spare folder. Set a small rotation size. Verify headers, row counts, archived parts, actual intervals and final sync. Verify that summaries survive restart and that older session notes still load.
6. Test the software alarm with the built-in Test alarm button. Verify a synthetic incident and unchanged measured session statistics. Test saved sounds, notifications, minimize, hidden startup, restoring from the tray and normal exit. Do not provoke a physical fault or defeat an existing protection.
7. Import a completed LiveSession, add notes, export a PNG and inspect a known recorded response. Check that old files without driver readings leave the driver rows blank.
8. Check resource use and responsiveness in a long live, review and minimized run. Check that normal shutdown completes and that prior fan recovery behaviour is unchanged.

9. Check all six Sessions tabs at minimum size and maximized. Open Profiles, then Recorder and Alerts. Hold Ctrl and drag on the chart to open Range. Export the selected polls and return to the timeline.
10. In Pin analysis check Pin balance, Load coverage, Voltage drop and Events. Open a LiveSession CSV in Events. Check the selected file in Voltage drop. Switch back to Live, then confirm that Export CSV saves one row per pin for each nonempty live view.
