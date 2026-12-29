<p align="center">
  <img src="https://raw.githubusercontent.com/AmpSpread/AmpSpread/main/assets/AmpSpread-Logo.png" width="80" alt="AmpSpread logo">
</p>

# AmpSpread

**See how current is shared across your six 12V-2×6 power pins.**

Two Windows tools: a complete monitoring app and a plugin that brings spread readings into MSI Afterburner.

## Choose your edition

| Edition | Best for | Download |
| --- | --- | --- |
| **[AmpSpread desktop app](https://github.com/AmpSpread/AmpSpread)** | Live pin currents, alarms, event replay and log analysis | **[v9.9.0 — latest release](https://github.com/AmpSpread/AmpSpread/releases/latest)** |
| **[AmpSpread Afterburner Edition](https://github.com/AmpSpread/AmpSpread-Afterburner-Edition)** | Spread graphs inside MSI Afterburner, without running the desktop app | **[v1.0.4 — latest release](https://github.com/AmpSpread/AmpSpread-Afterburner-Edition/releases/latest)** |

**Compatibility:** The desktop app supports **MSI MPG Ai1300TS PCIE5 and MPG Ai1600TS PCIE5** power supplies connected through USB telemetry. Afterburner Edition requires MSI's `PSU.dll` to expose six pin currents; it was developed using the Ai1600TS. Both run on Windows.

## AmpSpread desktop app

- **Monitor** shows all six currents and raw spread on a shared timeline. Review peaks, drag to pan or Ctrl-drag to export a time range.
- **Pin analysis** tracks current shares, sampled RMS, threshold events and estimated voltage drop for all loads and 350–600 W.
- **Sensors** separates NVIDIA driver power, estimated connector load and total PSU output. Supported GPUs also report input voltage and temperatures.
- **Sessions** saves summaries and local PNG reports. Review alert responses, check recording health, set delays and manage profiles.
- **Everyday controls** include fan control, optional Windows sign-in startup, minimize to tray and process diagnostics.

PSU pin polling is adjustable from **100–1000 ms**. GPU support depends on the installed driver and permissions.

[Full app guide](https://github.com/AmpSpread/AmpSpread/blob/main/docs/APP_GUIDE.md) · [What's new in v9.9.0](https://github.com/AmpSpread/AmpSpread/releases/tag/v9.9.0)

## AmpSpread Afterburner Edition

Adds **Current Spread, Average Spread, Maximum Spread, Active Port and Data Complete** graphs to Afterburner's hardware monitor.

The plugin reads values already published by MSI's `PSU.dll`. It needs **no separate AmpSpread app or additional PSU polling**.

[Plugin setup and details](https://github.com/AmpSpread/AmpSpread-Afterburner-Edition#installation) · [Plugin changelog](https://github.com/AmpSpread/AmpSpread-Afterburner-Edition/blob/main/CHANGELOG.md)

## Get started

**Desktop:** download the Windows x64 ZIP, close the older app, extract the complete ZIP and run `AmpSpread.exe`. Monitoring starts automatically. Existing settings and recordings are retained.

**Afterburner:** download `ampspread.dll` from the plugin release, close Afterburner, and follow the [installation steps](https://github.com/AmpSpread/AmpSpread-Afterburner-Edition#installation).

Current balance alone cannot establish connector condition. The desktop updater checks an Ed25519 signature. The downloads have no Windows Authenticode certificate. See [Windows security and installation notes](https://github.com/AmpSpread/AmpSpread/blob/main/docs/INSTALLATION.md).

<details>
<summary><strong>Documentation and technical details</strong></summary>

- [Timeline](docs/TIMELINE.md) · [Pin analysis](docs/PIN_ANALYSIS.md) · [Sessions](docs/SESSION_GUIDE.md) · [Voltage drop](docs/VOLTAGE_DROP.md)
- [Desktop installation and updates](https://github.com/AmpSpread/AmpSpread/blob/main/docs/INSTALLATION.md)
- [GPU readings](https://github.com/AmpSpread/AmpSpread/blob/main/docs/GPU_TELEMETRY.md) · [PSU fan controls](https://github.com/AmpSpread/AmpSpread/blob/main/docs/PSU_FAN_CONTROL.md)
- [Windows startup and GPU polling](https://github.com/AmpSpread/AmpSpread/blob/main/docs/STARTUP_AND_GPU_POLLING.md)
- [Data and recordings](https://github.com/AmpSpread/AmpSpread/blob/main/docs/DATA_AND_UPDATES.md) · [Performance](https://github.com/AmpSpread/AmpSpread/blob/main/docs/PERFORMANCE.md)
- [Desktop changelog](https://github.com/AmpSpread/AmpSpread/blob/main/CHANGELOG.md) · [Build validation](https://github.com/AmpSpread/AmpSpread/blob/main/docs/VALIDATION_v9.9.0.json)

Completed desktop logs can be analyzed offline without a connected PSU. This repository distributes the desktop app and documentation; its Go source is private. Afterburner Edition has its own public source repository.

</details>

[Report a desktop issue](https://github.com/AmpSpread/AmpSpread/issues) · [Report a plugin issue](https://github.com/AmpSpread/AmpSpread-Afterburner-Edition/issues) · **[Support AmpSpread on Patreon](https://patreon.com/AmpSpread)**
