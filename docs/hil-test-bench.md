# Initial hardware-in-the-loop test bench

Status: Proposed BOM and experiments; no hardware performance claims or purchases implied.

## Equipment

| Equipment | Quantity | Notes |
|---|---:|---|
| Raspberry Pi Zero 2 W | 1 | Linux host/source/coordinator; onboard 2.4 GHz |
| ESP32-C5 development boards | 4 | Three renderer candidates plus a dedicated theatre-network coprocessor; Waveshare ESP32-C5-Pico-UM with external antenna is a candidate (4 MB flash, 384 KB SRAM; do not assume PSRAM installed) |
| ESP32-S3 development boards | 2 | Comparative DSP-capable 2.4 GHz platform; Freenove 8 MB flash/8 MB PSRAM variant candidate |
| PCM5102A I2S DAC breakouts | 4 | Identical line-level outputs; verify exact breakout strapping, logic and supply requirements |
| Four-channel Behringer USB interface | 1 (already owned) | Confirm model supports simultaneous independent capture, line levels and sample rate |
| Powered USB hub, USB data cables, jumper wires, line cables | As required | Flashing, serial logs, power, analogue capture |
| Configurable Wi-Fi access point | 1 | Existing router may suffice initially |
| Optional USB dual-band Wi-Fi adapter | 1 | Compare independent radio against coprocessor |

ESP32-C6 is a possible later cost-reduction candidate, not initial priority; STM32 is deferred unless a specific requirement justifies it. ESP-IDF with thin hardware abstractions is a candidate, not a final toolchain decision.

## Initial measurements

Use synthetic impulses or chirps and cross-correlation across shared-clock capture channels. Measure relative output timing, drift, dropouts and recovery; characterize capture channel skew and DAC delays. Three nodes plus a calibrated reference on the fourth channel can measure absolute latency if the reference represents a defined source event. Use line inputs, suitable levels and phantom power off; no loudspeakers required.

Start with one local file/synthetic PCM source, deterministic playback on one node, then two and three independently clocked renderers. Record data and compare one or more timing/transport designs on a common benchmark. Compare normal home Wi-Fi, shared radio AP/STA, independent radios and dedicated 5 GHz audio. Include reproducible controlled impairment tests where useful; hardware validates the real-world assumptions.

## Automation

Version-control board identifiers, wiring, firmware builds, network configurations, clock/reference method, calibration, test commands and result format. Automate flashing, reset, logs, simultaneous capture and analysis; add programmatic power cycling when useful. Capture actual resource use and percentile/worst-case timing, underruns, loss, recovery and environmental conditions. Store reproducible experiment summaries and distinguish simulation results from measured hardware results.

## Reference documentation

- [ESP32-C5](https://www.espressif.com/en/products/socs/esp32-c5)
- [ESP32-C5 Wi-Fi driver](https://docs.espressif.com/projects/esp-idf/en/v6.0.2/esp32c5/api-guides/wifi-driver/overview.html)
- [Waveshare C5 Pico](https://docs.waveshare.com/ESP32-C5-Pico)
- [ESP32-S3](https://www.espressif.com/en/products/socs/esp32-s3/)
- [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/)
