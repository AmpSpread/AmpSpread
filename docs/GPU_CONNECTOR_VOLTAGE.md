# GPU 12VHPWR voltage in v9.9.0

**Sensors → GPU input** shows the dedicated auxiliary GPU input voltage
(12VHPWR / 12V-2x6). The PSU rail has a separate row. PCIe slot and GPU
core voltages are excluded. Values show three decimals. Actual sensor
accuracy depends on the hardware.

## Backend and guardrails

- Existing System32 nvapi64.dll and the already-matched physical GPU handle.
- Only read-only PowerMonitorGetInfo (0xC12EB19E; v3, 3240 bytes) and
  PowerMonitorGetStatus (0xF40238EF; v1, 1436 bytes) are newly loaded.
- Initially restricted to desktop GeForce RTX 5090/5080. The auxiliary rail
  identity 218 (0xDA), class 8, is corroborated by public Blackwell metadata
  research. Rail 218 by itself does not prove a 16-pin connector on every GPU.
- Discover the mask from metadata instead of assuming a channel index. Reject
  absent or ambiguous auxiliary channels. Read only that status entry's
  microvolt value and divide by 1,000,000. Never read the PCIe-slot rail instead.
- The metadata lookup runs once per reader unless a malformed status requires
  rediscovery. One extra read-only status query per configured GPU poll.
  Unsupported interfaces stay disabled for the reader; transient failures
  retry after 30 seconds. GPU tools shows the diagnostic and allows retry.
- Independent validity, current timestamp, cadence-aware freshness and
  session extrema. Missing/invalid samples do not create zero-voltage
  readings or alter the extrema. Reset session clears the voltage extrema.
- No new process, service, external app, driver install, elevation or write
  interface. Voltage drop uses the existing PSU and NVIDIA reads. Fan
  control and alarm behavior are unchanged. New CSV columns and the
  pairing rules are described in VOLTAGE_DROP.md.
- Very short windows omit the optional GPU footer rather than clip the six
  rows; the same status remains in GPU tools.

Protocol and rail-identification research (interface facts only; no external
source code or binaries are incorporated):
- https://github.com/JustAMan/pynvraw/blob/main/src/pynvraw/nvapi_api.py
- https://github.com/nohuto/nvapi-cli/blob/main/docs/gpu.md
- https://github.com/Panchovix/nvidia-vbios-vix-editor/blob/main/src/nvidia_vbios/rom/blackwell.py

The interface is private, not a guaranteed public NVIDIA API. The build host
has no Windows/NVIDIA device. Confirm that GPU tools reports a valid reading
on your MSI RTX 5090, and compare it against HWiNFO's GPU 12VHPWR Voltage
at steady idle and load (not PCIe +12V Input Voltage). Polling differences
can cause differences between live readings. If it is unavailable, send
the GPU tools diagnostic; do not infer a cable voltage from another rail.
