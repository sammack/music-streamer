# Initial DigiKey HIL order draft

Date: 2026-12-30

Status: Historical procurement research and remaining proposals. The maintainer has now ordered one Pi Zero 2 W, four DFR1222 C5 boards, five Adafruit PCM5102 boards and one DFR1145 S3 comparison board. The [inventory](inventory.md) is authoritative for these quantities and delivery status. Older candidate parts, quantities and subtotals below are retained as research, not a current cart or actual order cost. Prices are indicative CAD catalogue results; taxes and shipping are excluded.

## First experiment parts

| Qty | Item | DigiKey part number | Indicative unit CAD | Purpose |
|---|---|---|---:|---|
| 4 | [Adafruit 6250 PCM5102 stereo line-output DAC breakout](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/6250/26249971) | 1528-6250-ND | 7.25 | Identical DACs for renderers or a source/reference output |
| 1 pack | [Adafruit 794, forty 75 mm female-to-female jumper wires](https://www.digikey.ca/en/products/detail/adafruit-industries-llc/794/5353619) | 1528-1159-ND | 5.79 | Short DAC connections, if equivalent wire is not already owned |

The above totals approximately CAD 34.79, excluding the DFR1222 boards, Linux host and analogue capture cables. The maintainer confirms that a USB hub and USB data cables are already available; omit these from the order. The hub's power capacity and suitability still need verification.

The [Adafruit wiring reference](https://learn.adafruit.com/adafruit-pcm510x-i2s-dac/pinouts) specifies 3.3-5 V DAC VIN, 3.3 V data logic, BCK/WSEL/DIN signals and optional MCK. Five basic connections per DAC (power, ground and three I2S signals) use twenty jumpers for four DACs. Final DFR1222 GPIO and supply wiring still need schematic review. Do not connect regulator outputs together. The DAC output is line-level, not a speaker or headphone driver.

Four DAC boards allow four-renderer tests, or three renderers and a source/reference DAC when the fourth C5 is used as a network coprocessor. A fourth DAC alone does not establish an absolute-latency reference; its relationship to the source event must be specified and calibrated. Four capture inputs accommodate one analogue channel from each of four nodes, not four stereo pairs simultaneously.

## Conditional equipment

| Qty | Item | Order condition |
|---|---|---|
| 4 | DAC-to-interface analogue cable paths | Exact parts pending the Behringer model. For independent balanced 6.35 mm line inputs, use 3.5 mm TRS stereo breakout to two 6.35 mm TS plugs, capturing one branch from each DAC initially. Do not use a straight stereo TRS cable as though it were balanced mono. |
| As needed | Insulated mounting base, standoffs, hookup wire or perfboard | Use existing workshop stock where possible; keep I2S wires short and each antenna clear of metal and wiring. No additional headers required. |

Reuse the existing hub. Its programmatic per-port power switching capability is not established. Prefer a direct host USB connection for the capture interface when available; a Zero-family host has one USB OTG data port and will need a hub for multiple USB devices.

## Linux host selection

The maintainer selected the Raspberry Pi Zero 2 W for purchase. Receipt and bench validation are not yet confirmed. This selects the experimental host, not production hardware.

Prefer the [Raspberry Pi Zero 2 W](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) over the [original Zero W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) / Zero WH for the experimental source/coordinator role. Both generations have 512 MB RAM and 2.4 GHz Wi-Fi; the Zero 2 W has a quad-core 64-bit Cortex-A53 CPU, while the original Zero W is single-core. The extra CPU headroom is useful for concurrent audio streaming, logging and bench services; this is an engineering recommendation, not a measured capacity claim. Neither onboard radio supplies 5 GHz theatre networking. Zero WH is the original Zero W with a fitted GPIO header, not a Zero 2 W.

For the selected Zero 2 W, add one microSD card (32 GB or larger suggested), a suitable micro-USB supply (official 5.1 V / 2.5 A supply is an option), and a micro-USB OTG host adapter compatible with the existing hub's upstream cable, unless already owned. Existing USB-C board cables do not replace these micro-USB accessories. A headless setup does not require an HDMI cable. Exact accessory SKUs remain pending.

## Pi audio input/output expansion (proposal)

Current status: deferred by the maintainer. The codec, ADC and oscillator research below is retained for reference; omit these parts from the current order. The previously owned Behringer capture interface cannot be located, so USB bench capture equipment is now an unresolved purchase.

The Pi does not need an I2S DAC to source files over the network or coordinate tests. An analogue output is useful when testing it as a renderer or creating a calibrated source/reference path. One of the four PCM5102 boards can be reassigned to that role; a fifth DAC is not mandatory.

A separate stereo ADC/DAC codec board is a useful proposed addition for analogue-input acquisition and full-duplex experiments. Prefer accessible stereo line input and line output, simultaneous capture/playback at 48 kHz, documented levels and clocking, open schematics, and a reproducible driver/device-tree configuration for the chosen Raspberry Pi OS/kernel. Keep the identical renderer DACs for comparative measurements. The existing Behringer may also provide USB input/output for initial experiments, pending its exact model; this exercises a different hardware interface from I2S.

No codec board is selected yet. The [Waveshare WM8960 HAT](https://www.waveshare.com/wm8960-audio-hat.htm) advertises microphone capture and headphone/speaker playback, which does not establish convenient stereo line-in/out access. The [Teensy audio adapter sold by DigiKey](https://www.digikey.ca/en/products/detail/sparkfun-electronics/15845/11205992) offers an SGTL5000 codec, but is not a plug-in Pi HAT; its [documented interface](https://www.pjrc.com/store/teensy3_audio.html) requires MCLK as well as I2S and I2C, so Pi clocking and driver integration must be checked before recommending it for purchase. Neither is currently an approved order line.

### Codec sourcing review

The [Raspberry Pi Codec Zero](https://www.raspberrypi.com/products/codec-zero/) is a suitable integration candidate for the Zero 2 W: the manufacturer specifies compatibility with Pi computers with a 40-pin GPIO header, bidirectional I2S and stereo AUX IN/OUT. The [official audio documentation](https://www.raspberrypi.com/documentation/accessories/audio.html) provides stereo AUX capture/playback mixer settings, revision-dependent OS configuration and identifies P1/P2 as AUX IN/OUT connection pads. Both AUX paths are nominally 1 V RMS; higher-level sources require level matching/attenuation. These are auxiliary-level connections, not balanced professional line I/O. The unpopulated Pi GPIO header and external audio connectors will need soldering/wiring.

DigiKey lists this board as [SC0931, 2648-SC0931-ND](https://www.digikey.ca/en/products/detail/raspberry-pi/SC0931/13624791), but the listing checked during this review shows discontinued at DigiKey, zero stock and no backorders. This is a distributor availability limitation, not evidence that Raspberry Pi has discontinued the board. It is not an orderable line in this DigiKey draft. No affordable, available DigiKey board with equally well-documented Pi integration was verified in this search. The Codec Zero remains a candidate to source separately; no codec purchase has been confirmed and no hardware tests were performed.

## Deferred purchases and unresolved dependencies

### Separate ADC candidate

[TI PCM1808EVM at DigiKey](https://www.digikey.ca/en/products/detail/texas-instruments/PCM1808EVM/15856747), **296-PCM1808EVM-ND**, is a candidate at an indicative CAD 104.85; the catalogue result lists stock, but checkout must confirm availability. It is an evaluation board, not a low-cost hobby breakout.

The [TI guide](https://www.ti.com/lit/pdf/SBAU349) documents stereo RCA inputs, 5 V power, 3.3 V digital supply and a populated 12.288 MHz clock circuit. Proposed 48 kHz operation uses ADC clock-master mode at 256 fs, supplying BCK/LRCK to both Pi and DAC. ADC DOUT connects to Pi input; Pi output connects to DAC DIN. Common ground and input-level matching are required.

This is a compatibility inference, not a tested combination. The [Pi I2S white paper](https://pip-assets.raspberrypi.com/categories/1259-audio-camera-and-display/documents/RP-009699-WP-1-Using%2520the%2520I2S%2520peripherals%2520on%2520Raspberry%2520Pi%2520SBCs.pdf) documents external-clock operation and separate receive/transmit pins. A full-duplex ALSA/device-tree configuration remains to be designed and verified; the DAC-only overlay is insufficient. No purchase is confirmed.

### Lower-cost ADC breakout and external clock (proposal)

The maintainer supplied [Amazon ASIN B09BPXBSWC](https://www.amazon.ca/dp/B09BPXBSWC), a PCM1808 breakout listed around CAD 10. Listing photographs show no oscillator on either side. The maintainer confirms exposed RIN, LIN, BCK, OUT, LRC, SCK, GND, 3v3, +5V, MD0, MD1 and FMT connections. Actual board power routing and input circuitry need inspection before wiring; no hardware test has been performed.

For one such ADC, the proposed DigiKey additions are:

| Qty | Part | DigiKey ordering code | Indicative unit CAD |
|---|---|---|---:|
| 1 | [Fox FT5HNBPK12.288-T1, 12.288 MHz, 3.3 V HCMOS TCXO](https://www.digikey.ca/en/products/detail/fox-electronics/FT5HNBPK12-288-T1/1024661) | 631-FT5HNBPK12.288-T1CT-ND | 4.73 |
| 1 | [TDK FG18X7R1H104KNT06, 100 nF, 50 V, X7R radial ceramic capacitor](https://www.digikey.ca/en/products/detail/tdk/FG18X7R1H104KNT06/5802879) | 445-173265-1-ND | 0.40 |

Use cut-tape ordering codes for small quantities. Price/stock must be confirmed at checkout; one capacitor is required and workshop stock of an equivalent part can be used.

The [oscillator manufacturer datasheet](https://abracon.com/datasheets/Fox/FT5HN.pdf) specifies a 5.0 x 3.2 mm surface-mount package, 3.3 V supply, HCMOS output and 15 pF output load. This is a powered oscillator, not a bare crystal. Mount on a suitable adapter or hand-wire with short connections; place the capacitor directly across oscillator VDD/GND. Feed the oscillator output only to ADC SCK, keeping the clock lead short. Verify pad orientation against the datasheet before soldering. Output load includes the ADC input and wiring capacitance.

The [PCM1808 datasheet](https://www.ti.com/lit/ds/symlink/pcm1808.pdf) supports 48 kHz with a 12.288 MHz system clock in 256-fs master mode (MD1 and MD0 high, FMT low for I2S). The ADC then supplies the Pi and PCM5102 with shared bit/frame clocks. Do not configure the Pi to drive these same clocks. A custom full-duplex Linux configuration and measured validation remain outstanding.

### WM8782 ADC alternative under evaluation

The maintainer supplied [Ejoyous ASIN B0GN2Z6MWG](https://www.amazon.ca/Ejoyous-Capture-Development-Digital-Conversion/dp/B0GN2Z6MWG). The live listing was inspected on 2026-12-30 and showed CAD 38.12. Photographs show an onboard oscillator, 24.576 MHz marking, master/slave selection, RCA and 3.5 mm analogue inputs, and exposed MCLK/BICK/DATA/LRCK connections. The listing advertises 24-bit 96/192 kHz master operation; 48 kHz is listed only in slave modes. It also claims 6 dB analogue gain. These are listing/photo observations, not verified hardware measurements or a vendor schematic review.

The [WM8782 datasheet](https://www.cirrus.com/docs/ds/wm8782-datasheet.pdf) documents master-mode clock ratios of 256 fs or 128 fs. Thus 24.576 MHz supports 96/192 kHz master operation; 48 kHz master operation should not be assumed. Proposed Pi/PCM5102 use is shared-clock 96 kHz with the ADC providing bit/frame clocks. The separate 12.288 MHz oscillator/capacitor would not be needed for that configuration. A 48 kHz slave configuration still needs coherent MCLK and bit/frame clocks. Validate board supply/jumpers, input headroom and full-duplex Linux configuration before use. No purchase is confirmed; the Solo remains the available initial capture fallback.

### Remaining dependencies

- Select replacement USB capture equipment and corresponding cables; the previously owned Behringer is not currently available. Use line inputs at suitable levels with phantom power disabled; consult the chosen interface manual before connection.
- USB hub and data cables are owned. Raspberry Pi Zero 2 W is selected for purchase; receipt has not been confirmed.
- Include the Pi's microSD card, appropriate power supply and USB OTG host adapter unless already owned; these are not included in the above subtotal.
- ESP32-S3 comparison boards, a dedicated AP, second Wi-Fi adapter, logic analyser and reset/power-control hardware remain later selections. Unattended boot/reset recovery still requires infrastructure design; ordinary USB connectivity is insufficient evidence of recovery capability.
- No amplifier, speakers, batteries or microSD module for the C5 is required by the initial streamed-I2S output experiment. The proposed PCM1808 input expansion does require the external oscillator described above. These are experimental scope choices, not product architecture decisions.

## Replacement USB capture options (proposal)

Update: the maintainer has a Focusrite Scarlett Solo with two mono inputs. Reuse it for initial pairwise capture; no replacement interface is currently recommended for purchase. Generation is unconfirmed. Its microphone and line/instrument input paths need appropriate level matching and calibration; do not assume two identical line inputs. Confirm generation before specifying adapters or attenuators. Four simultaneous node/reference channels remain a later expansion. The shopping options below are retained for reference.

Inventory clarification: the missing Behringer is specifically a **UMC404HD**. The maintainer will keep looking for it. If located, it supplies the originally planned four capture inputs; keep the Solo as the available fallback and hold replacement-interface purchases.

| Option | Capability | Indicative CAD / sourcing |
|---|---|---|
| [Behringer UCA222](https://www.behringer.com/en/products/0805-AAG) | Stereo RCA line capture, 16-bit, up to 48 kHz. Compare two nodes in mono, or one node with a reference. | Canadian catalogue examples span roughly CAD 50-75; the [CAD 49.99 Rainbow Music listing](https://rainbowmusicshop.com/products/behringer-uca222-pc-interface) is marked sold out. Confirm a seller's stock/delivered price. |
| [Behringer UMC404HD](https://behringer.com/en/products/0805-AAT) | Four mic/line inputs, 24-bit, up to 192 kHz. Fits three renderers plus one reference, or four renderers in mono. | [Long & McQuade lists CAD 159](https://www.long-mcquade.com/67988); fulfilment still needs confirmation. |

Prefer one multichannel interface over aggregating separate USB sound cards with independent clocks. A stereo interface is enough to begin pairwise synchronization/drift/dropout experiments, but does not replace four-channel simultaneous coverage. At 48 kHz samples are spaced 20.83 microseconds apart; this does not itself establish measurement accuracy. Calibrate channel skew and check clipping/crosstalk/noise before using measurements as evidence. The UCA222's specified maximum input is +2 dBV, so start with attenuated test signals and establish headroom. Neither candidate has been tested on this bench, and neither purchase is confirmed.
