<p align="center"><img src="https://raw.githubusercontent.com/AmpSpread/AmpSpread/main/assets/AmpSpread-Logo.png" width="112" alt="AmpSpread logo"></p>

# AmpSpread desktop app — full guide

> **Hardware compatibility: Live monitoring works only with MSI MPG Ai1300TS PCIE5 and MPG Ai1600TS PCIE5 power supplies featuring GPU Safeguard+. The PSU must be connected through its USB telemetry interface. Other PSU models are not supported.**
>
> Previously recorded AmpSpread logs can still be analyzed offline without a connected PSU.

**See how current is shared across your six 12V-2x6 power pins.**

AmpSpread is a compact Windows monitoring application for compatible MSI power
supplies. It displays individual pin currents, current imbalance, PSU telemetry
and saved events.

**[Download the latest release](https://github.com/AmpSpread/AmpSpread/releases/latest)** ·
[Installation](https://github.com/AmpSpread/AmpSpread/blob/main/docs/INSTALLATION.md) · [Changelog](https://github.com/AmpSpread/AmpSpread/blob/main/CHANGELOG.md) ·
[Report a problem](https://github.com/AmpSpread/AmpSpread/issues)

## Desktop v9.9.0

The two rightmost **Monitor** cards keep the session peak and current spread in view as you inspect history. The six traces and the raw spread plot share a time axis. Use the wheel to zoom, left-drag to pan and Ctrl-drag to export a range. See [timeline controls](TIMELINE.md).

- **[Pin analysis](PIN_ANALYSIS.md)** tracks all loads and 350–600 W over the session and the last 60 seconds. Review mean and RMS currents, high and low shares, load coverage, threshold excursions and matched voltage pairs. Export CSV saves the live summaries.
- **Sensors** keeps separate statistics at each sensor’s cadence. Click a label to reorder rows. Session statistics remain after Stop.
- **[Sessions](SESSION_GUIDE.md)** saves summaries, notes and local reports. It includes response review, recorder diagnostics, optional alerts, profiles and raw range export. A summary does not contain every poll. For that, enable **Record complete session to CSV** in Settings before a run.
- **History** holds saved events and incidents. **Analyze** reads completed recordings without a PSU and exports reports. Match time bounds when comparing a file to a snapshot from a running session.

See [all changes since v9.8.78](RELEASE_NOTES_v9.9.0.md), the [build checks](VALIDATION_v9.9.0.json) and the [Windows checklist](NATIVE_CHECKS_v9.9.0.md).

## Connector power and optional GPU telemetry

`Estimated connector power (W) = sum of six pin currents (A) × measured PSU +12V voltage (V)`

The load filter uses each poll’s currents and the latest PSU rail voltage before rounding. It excludes PCIe slot power. GPU power comes from NVIDIA NVML. Total PSU output includes other system loads. Supported RTX 5090 and 5080 desktop configurations can also report the [dedicated connector input voltage](GPU_CONNECTOR_VOLTAGE.md). AmpSpread [estimates voltage drop](VOLTAGE_DROP.md) from matched readings. A missing driver value stays blank.

Optional GPU telemetry uses the installed NVIDIA driver through NVML/NVAPI on a
serialized worker inside AmpSpread. GPU board power is separate from PSU-measured
connector power. Missing sensors stay unavailable. The original automatic RTX 50
hotspot reader has a public hottest-die fallback; driver support and permissions
still apply. No admin-reader button, GPU helper process, extra sensor service or
kernel driver is used. A native NVIDIA fault can affect the app, and a permanently
stuck native call can hold its GPU worker until app exit. See
[GPU readings](https://github.com/AmpSpread/AmpSpread/blob/main/docs/GPU_TELEMETRY.md).

MSI Afterburner's GPU fan, clock and power-limit settings are outside AmpSpread's hardware path. Avoid simultaneous fan writes from MSI Center/Cooling Wizard or other software accessing the same PSU. AmpSpread does not modify case fans, GPU fans, voltage, firmware or hardware protection limits.

## Compatibility

| Requirement | Details |
|---|---|
| Platform | Windows x64 |
| PSU support in code | MSI MPG Ai1600TS and Ai1300TS USB HID interfaces |
| Live connection | Compatible PSU connected through its USB telemetry interface |
| Offline analysis | Completed supported AmpSpread CSV log; no PSU connection required |
| GPU readings | Optional supported NVIDIA GPU and installed driver; PSU monitoring works independently |

Ai1600TS operation, including 12V-2x6 port 2 readings, was reported by the author; Ai1300TS fan control was reported by an external tester. These reports do not certify every firmware revision or failure case. Simultaneous access to the same PSU by other software has not been validated.

## Resource use

PSU pin sampling is selectable from 100–1000 ms. Other PSU readings target one
second. GPU polling is independently selectable from 1000–10000 ms (default
1000 ms). Diagnostics samples process resources every five seconds, with optional
logs capped at four 8 MiB files. Minimized windows avoid live redraws and graph
copies. See [performance guidance](https://github.com/AmpSpread/AmpSpread/blob/main/docs/PERFORMANCE.md); no gaming FPS gain or
native leak repair is promised.

Enable **Open AmpSpread when I sign in to Windows** in Settings and save
to register the current portable EXE for your Windows user. Off by default.
Uncheck/save to remove it; moving the EXE requires saving from the new location.
See [startup and GPU polling](https://github.com/AmpSpread/AmpSpread/blob/main/docs/STARTUP_AND_GPU_POLLING.md).

## Top spreads and replays

Select a **Top spreads** row to inspect 15 seconds around the peak. The arrow opens the event replay. Peaks over 0.400 A qualify for the live list. A larger event can replace an older entry. The live list resets with the session. Replays preserve peak and edge samples when an event outlasts the available buffer.

The timeline retains up to 144,000 polls. Review holds a snapshot while monitoring continues. For a permanent record of individual readings, enable full CSV recording before the run.

## Saved event history

Since v9.7.4, qualified spread archives require an event peak of **0.850 A or
higher**. Existing lower-spread archives stay on disk but are hidden from the
history list. Alarm incidents remain available regardless of spread. This
history cutoff is separate from the configurable software alarm threshold;
live Top 5 qualification and full-session CSV behavior are unchanged.

## Installation and updates

Download `AmpSpread-v9.9.0-Windows-x64.zip` from the release's **Assets** list,
extract it, close any older AmpSpread instance and run `AmpSpread.exe`.
Monitoring starts when the app opens. Settings stay in
`%LOCALAPPDATA%\AmpSpread`. Recordings use that folder by default, or the local
folder selected in Settings. Existing settings and recordings are retained.

This EXE has **no Windows Authenticode publisher certificate**. The package's Ed25519 signature authenticates supported app updates and is a separate mechanism. Windows SmartScreen or Smart App Control may warn
or block it. Hosting it on GitHub does not remove that restriction or certify
the application. See [installation notes](https://github.com/AmpSpread/AmpSpread/blob/main/docs/INSTALLATION.md).

Starting with v9.7.5, choose **Settings → Check for updates**. Review the
changelog, then choose **Download update**. AmpSpread keeps monitoring during the
download. When it is ready, choose **Restart now** to install or **Close** to keep
using the app and install later. After restarting, the app shows the changelog
and a link to that release. Checks happen only when requested; there is no
background polling. Versions before v9.7.5 need one manual upgrade to the current release. Updaters from v9.8.50 onward also verify an Ed25519 signature bound to the version and EXE digest.

From v9.7.7, Restart now checks Windows launch in the background before stopping monitoring. A blocked check leaves the current app open. This does not grant Windows trust or guarantee permission at the final install path; rollback still applies. Older updaters cannot receive this safeguard until upgraded. See [Application Control guidance](https://github.com/AmpSpread/AmpSpread/blob/main/docs/INSTALLATION.md#windows-security-messages).

Press **Win+R** and enter `%LOCALAPPDATA%\AmpSpread` to see the data, or use
**Settings → Open app data folder**. `Spread Replays` holds archived
spread captures, `Alarm History` holds alarm incidents, and `Sessions` holds
optional full-session CSVs. Saved summaries live under Sessions-990 in the application data folder. Reports are saved under Reports in the recording folder. Lower-spread archives from earlier versions remain
in those folders even when hidden in the history list. See [storage details](https://github.com/AmpSpread/AmpSpread/blob/main/docs/DATA_AND_UPDATES.md).

## Before relying on a reading

AmpSpread is a monitoring tool, not a certified hardware protection system.
Periodic sampling cannot capture every brief electrical transient.
Automated tests and static build checks do not replace Windows and connected
hardware testing. See [validation](https://github.com/AmpSpread/AmpSpread/releases/latest).

This repository provides downloads, documentation and an issue tracker. The
application's Go source is not included in this distribution repository.
Third-party license notices accompany the download. Compatibility names belong
to their respective owners and do not imply endorsement.

## Support AmpSpread

If AmpSpread is useful to you, you can [support its development on Patreon](https://patreon.com/AmpSpread).
