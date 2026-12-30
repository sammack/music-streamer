# Initial hardware-in-the-loop test bench

Status: Experimental bench plan with maintainer-confirmed orders; no hardware performance claims. See the [inventory](hardware/inventory.md) for procurement and availability status.

## Equipment

| Equipment | Quantity | Notes |
|---|---:|---|
| Raspberry Pi Zero 2 W | 1 ordered | Linux host/source/coordinator; onboard 2.4 GHz |
| DFRobot DFR1222 ESP32-C5 boards | 4 ordered | Renderer candidates and optional dedicated theatre-network coprocessor; role allocation remains proposed |
| DFRobot DFR1145 ESP32-S3 board | 1 ordered | Comparison node; reusable breadboard/DAC fixture planned with the DFR1222 |
| Adafruit PCM5102 DAC breakouts | 5 ordered | Line-level outputs for nodes or Pi reference; verify board revision, strapping, logic and supply requirements |
| USB audio capture interface | 1 Scarlett Solo 3rd Gen (available); 1 UMC404HD (owned, not located) | The maintainer will continue looking for the UMC404HD, which fits the original four-channel plan. The Solo is a two-mono-input fallback; define microphone/line conditioning and calibration before use. No replacement purchase selected. |
| Powered USB hub, USB data cables, jumper wires, line cables | As required | Flashing, serial logs, power, analogue capture |
| Configurable Wi-Fi access point | 1 | Existing router may suffice initially |
| Optional USB dual-band Wi-Fi adapter | 1 | Compare independent radio against coprocessor |

ESP32-C6 is a possible later cost-reduction candidate, not initial priority; STM32 is deferred unless a specific requirement justifies it. ESP-IDF with thin hardware abstractions is a candidate, not a final toolchain decision.

## Initial measurements

Use synthetic impulses or chirps and cross-correlation across shared-clock capture channels. Measure relative output timing, drift, dropouts and recovery; characterize capture channel skew and DAC delays. Three nodes plus a calibrated reference on the fourth channel can measure absolute latency if the reference represents a defined source event. Use line inputs, suitable levels and phantom power off; no loudspeakers required.

If starting with a stereo USB line-input interface, capture one output channel from each of two renderers together, or one renderer plus a reference. This reduces simultaneous coverage; pairwise captures cannot establish all-node timing during the same transient event. Do not assume multiple independent USB interfaces share a sample clock. Candidate replacement interfaces are recorded in the [order draft](hardware/hil-order-draft.md). Separate Pi ADC/codec development is deferred by the maintainer; bench capture remains a distinct requirement.

Start with one local file/synthetic PCM source, deterministic playback on one node, then two and three independently clocked renderers. Record data and compare one or more timing/transport designs on a common benchmark. Compare normal home Wi-Fi, shared radio AP/STA, independent radios and dedicated 5 GHz audio. Include reproducible controlled impairment tests where useful; hardware validates the real-world assumptions.

## Automation

The [agent-accessible infrastructure design](hil-infrastructure-design.md) and [fixture/wiring plan](hardware/hil-wiring-plan.md) expand this baseline as proposals under [ADR-007](decisions/0007-agent-accessible-hil.md). They define control operations, partial automation, measurement validity and an initial experiment sequence; they are not implemented capabilities.

The [complete HIL implementation plan](hil-implementation-plan.md) and [machine-readable backlog](hil/implementation-backlog.csv) define the proposed delivery order and evidence required before tasks can be marked complete.

Version-control board identifiers, wiring, firmware builds, network configurations, clock/reference method, calibration, test commands and result format. Automate flashing, reset, logs, simultaneous capture and analysis; add programmatic power cycling when useful. Capture actual resource use and percentile/worst-case timing, underruns, loss, recovery and environmental conditions. Store reproducible experiment summaries and distinguish simulation results from measured hardware results.

## Reference documentation

Archived references and their provenance are indexed in the [hardware reference library](hardware/README.md). The maintainer has headers and can solder them; unsoldered development boards are acceptable.

- [ESP32-C5](https://www.espressif.com/en/products/socs/esp32-c5)
- [ESP32-C5 Wi-Fi driver](https://docs.espressif.com/projects/esp-idf/en/v6.0.2/esp32c5/api-guides/wifi-driver/overview.html)
- [Waveshare C5 Pico](https://docs.waveshare.com/ESP32-C5-Pico)
- [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3/)
- [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
