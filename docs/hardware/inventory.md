# HIL hardware inventory

Updated: 2027-01-01

Status records distinguish ordered, available and missing equipment. An order does not establish receipt, validation or a production hardware decision. Quantities below are maintainer-reported.

## Ordered

| Qty | Item | Intended experimental role | Status |
|---|---|---|---|
| 1 | Raspberry Pi Zero 2 W | Linux source/coordinator and optional analogue reference with an external DAC | Ordered; receipt unconfirmed |
| 4 | DFRobot DFR1222 FireBeetle 2 ESP32-C5 | Renderer candidates and optional theatre-network coprocessor | One ESP32-C5 available and USB-probed; expected PCB SKU/revision and remaining receipt unconfirmed |
| 5 | Adafruit PCM5102 DAC boards | Interchangeable line-output fixtures for nodes or the Pi | Ordered; receipt and board revision unconfirmed |
| 1 | DFRobot DFR1145 FireBeetle 2 ESP32-S3 | Comparison against ESP32-C5 | Ordered; receipt unconfirmed |

The [DFR1145 manufacturer reference](https://www.dfrobot.com/product-2836.html/) identifies an ESP32-S3-WROOM-1-N4 board with 4 MB flash and 512 KB SRAM. This is distinct from the earlier proposed 8 MB PSRAM S3 board; do not assume that candidate's memory configuration applies to the ordered part.

The maintainer reports that the DFR1145 and DFR1222 share a pinout, permitting a breadboard swap. Plan a reusable DAC/power/capture fixture for the comparison, with board-specific GPIO mappings documented before use. Verify the selected header pins, supply connections and board revisions against the board references when preparing the wiring plan. Keep the same DAC, capture channel, test signal and network conditions where applicable so measured differences can be attributed to the node under test. Role allocations remain experimental proposals.

## First connected C5

The maintainer connected one ESP32-C5 to Windows by USB-C with no DAC wired. A USB/ROM probe identified an ESP32-C5 revision 1.0 with 4 MiB flash, using the Espressif USB Serial/JTAG interface on COM11 at observation time. The expected ordered board is a DFR1222; its physical PCB revision/SKU has not been visually verified. Other ordered quantities are not treated as received. See the [Windows USB smoke-test record](../hil/results/2027-01-01-windows-c5-usb-smoke.md) for actual build/flash/runtime evidence and limitations. This is not a wired audio fixture or a passed HIL calibration.

## Available or previously owned

| Equipment | Availability | Notes |
|---|---|---|
| MSI PS42 laptop: Core i7-8550U, 16 GB RAM, 256 GB SSD | Available; Ubuntu, Git and GitHub CLI installed, maintainer-reported | Codex/SSH, capture/USB qualification and overnight scheduling pending; see [setup guide](../development/linux-laptop-setup.md) and [remote setup](../development/windows-to-linux-remote-setup.md) |
| Focusrite Scarlett Solo 3rd Gen | Available | Two mono capture inputs: microphone and line/instrument; input conditioning and capture calibration remain to define |
| Behringer UMC404HD | Owned, not located | Maintainer will continue looking; four inputs fit the original capture plan |
| USB hub and USB data cables | Available | Confirm hub supply capacity and connector compatibility during fixture design |
| Headers and soldering supplies | Available | Maintainer can solder; no additional headers required |
| Pi accessories: microSD, power supply and OTG adapter | Available | Maintainer confirms the previously listed Pi accessories are covered; verify ratings and connector fit during setup |

The [Solo 3rd Gen specifications](https://userguides.focusrite.com/hc/en-gb/articles/23031457381138-Scarlett-Solo-3rd-Gen-specifications) list 24-bit capture up to 192 kHz and maximum input levels at minimum gain of +9 dBu for microphone and +22 dBu for line. Plan low-level test signals initially, disable phantom power when connecting DAC outputs, and calibrate the different capture paths. Final cabling and any attenuation remain part of fixture design; no capture tests have been run.

## Unconfirmed or deferred

- Analogue capture cables/adapters: choose for the available capture interface.
- Separate ADC/codec and oscillator: not reported as ordered; earlier deferral remains in place. Later WM8782 discussion is candidate evaluation only.
- Programmable reset/power control, dedicated network equipment and bench mounting: design/selection pending.

See the [bench plan](../hil-test-bench.md) for experiment goals and [procurement research](hil-order-draft.md) for historical candidate parts. This inventory takes precedence over older proposed BOM quantities and availability assumptions.
