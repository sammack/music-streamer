# Initial HIL fixture and capture wiring plan

Date: 2026-12-30

Status: Proposed wiring revision 0.1 for review and receipt inspection. This is a design, not an as-built or electrically validated fixture. Do not mark a fixture ready until the checks below are recorded against its actual board revisions.

## Fixture layout

Build two independently powered renderer fixtures first. Each has one C5 or S3 board, one PCM5102, short I2S wiring and a labelled analogue output. USB supplies/control stay on the development PC's existing hub. The Pi uses its own suitable supply and joins the test LAN. Never share the renderers' I2S clocks: independent sample clocks are part of what this bench measures.

Label boards, DACs, USB cables and capture paths using the [inventory design](../hil-infrastructure-design.md). Photograph board orientation before inserting headers. Swap a board only with that fixture powered down; resume after identity/profile/power checks. A shared outline or header label does not establish that all pins have identical electrical functions.

## Proposed C5/S3 DAC connections

These are selected header positions for a reusable fixture. Firmware configures them as I2S outputs, even though the board silkscreen uses SPI names. This does not use an SPI audio protocol. Header labels below are safer identifiers than counting unlabelled breadboard rows; record physical rows in the as-built manifest.

| DAC connection | Fixture board header | DFR1222 C5 GPIO | DFR1145 S3 GPIO |
|---|---|---:|---:|
| `BCK` | `SCK` | 23 | 17 |
| `WSEL` | `MISO` | 25 | 16 |
| `DIN` | `MOSI` | 24 | 15 |
| `GND` | Verified board `GND` | Ground | Ground |
| `VIN` | Verified always-on board `3V3` output | 3.3 V supply candidate | 3.3 V supply candidate |

GPIO mapping is taken from the [DFR1222 pinout](https://wiki.dfrobot.com/dfr1222/) and [DFR1145 pin definitions](https://wiki.dfrobot.com/dfr1145). It remains to be checked on the received revisions and against the selected SDK's I2S routing. Leave SPI/GDI accessories disconnected during this fixture's use. Record which GPIO actually drives each waveform before the first comparative run.

Use the always-on `3V3` point only after confirming its available regulator current and voltage under combined board/radio/DAC load. Do not substitute C5 `3V3_C` or a pin labelled `VCC`/`VIN` merely because it occupies a similar position; the vendor references describe different switched/power functions. If the board's supply capacity cannot be established, stop and specify a separate DAC supply without backfeeding the board. Do not connect different regulator outputs together. Initial fixtures use USB power without batteries.

The [Adafruit pinout reference](https://learn.adafruit.com/adafruit-pcm510x-i2s-dac/pinouts) specifies 3.3-5 V VIN, 3.3 V digital signals, an optional MCK and line-level outputs. The DAC's `3V` terminal is a regulator output; leave it unconnected in this proposal. Leave MCK unconnected in the normal three-signal mode. Preserve identical format/filter/de-emphasis/mute settings across DAC fixtures; verify actual defaults and pin strapping on receipt. Do not attach speakers or headphones to the line outputs.

Aim for I2S wires no longer than 10 cm as an initial layout goal, with nearby ground returns. This is a proposed practical layout constraint, not a validated signal-integrity limit. Keep the Wi-Fi antenna region clear and document orientation/separation. Do not silently shorten wires or move antennas between comparative runs.

## Optional Pi DAC reference fixture

Reserve one of the five DACs for a Pi analogue reference or Linux-renderer comparison when an experiment needs it. Its signal-to-source-event relationship must be calibrated before it is called an absolute-latency reference.

| PCM5102 | Pi physical pin | BCM signal |
|---|---:|---|
| `BCK` | 12 | GPIO18 / PCM clock |
| `WSEL` | 35 | GPIO19 / PCM frame sync |
| `DIN` | 40 | GPIO21 / PCM data out |
| `GND` | 6 | Ground |
| `VIN` | 2 | 5 V, after verifying the Pi supply budget |

This mapping follows the [Raspberry Pi I2S reference](https://pip-assets.raspberrypi.com/categories/1259-audio-camera-and-display/documents/RP-009699-WP-1-Using%2520the%2520I2S%2520peripherals%2520on%2520Raspberry%2520Pi%2520SBCs.pdf). In this optional output-only fixture, the Pi produces clocks and the DAC consumes them. No ADC shares these pins in the initial plan. Exact OS/overlay selection remains pending; the mapping is not evidence that playback is configured. Connect/disconnect with power off.

## Scarlett Solo Gen 3 capture paths

The [Solo hardware guide](https://userguides.focusrite.com/hc/en-gb/articles/23031457294610-Scarlett-Solo-3rd-Gen-hardware-features) identifies input 1 as XLR microphone and input 2 as 6.35 mm line/instrument. Use line mode on input 2, AIR off, phantom power off and minimum input gains initially. Disable direct/software monitoring to avoid accidental feedback during calibration loopbacks. Record the actual settings; these physical controls are not assumed remotely readable or switchable.

Capture one analogue channel from each DAC, not a stereo pair into each mono input. Prefer accessible Lout and analogue ground pads for explicit mono paths; with a 3.5 mm stereo breakout, select one branch and leave the other output separate. Never short left/right DAC outputs together. A straight stereo-TRS-to-balanced-mono cable would measure a difference signal rather than two independent channels.

| Path | Proposed route | Remaining check |
|---|---|---|
| A | DAC A left output and analogue ground to Solo input 2 via mono TS line cable | Confirm continuity and line mode; record cable ID |
| B | DAC B left output and analogue ground to Solo input 1 through a correctly wired unbalanced-to-balanced XLR adapter, with attenuation if required | Select/review adapter or pad; phantom off; confirm connector pinout and input level before connection |
| Calibration | One low-level source split to both of the above paths | Reviewed passive split only; never join independent outputs |

Do not finalize the XLR adapter construction from a generic cable name. Confirm the adapter's hot/cold/shield wiring against the device manuals and chosen connector, document continuity, and ensure no phantom voltage reaches the DAC. A pad or isolation adapter changes gain/phase and must remain in the calibration path. Existing cable ownership is unconfirmed; no specific adapter is approved by this document.

The [Solo specifications](https://userguides.focusrite.com/hc/en-gb/articles/23031457381138-Scarlett-Solo-3rd-Gen-specifications) give +9 dBu mic and +22 dBu line maximum at minimum gain. The [PCM5102A datasheet](https://www.ti.com/lit/ds/symlink/pcm5102a.pdf) gives a typical 2.1 V RMS full-scale sine output, about +8.7 dBu. That leaves very little nominal mic-input margin at full scale. Start with synthetic signals at -24 dBFS peak and verify measured levels; use a reviewed pad if software gain cannot remain bounded or clipping/headroom checks fail. The DAC output specification is not a measurement of the received breakout.

Two different analogue front ends can have different gain, polarity and phase response. Before comparing node timing, measure their relative response with a split signal, repeat with paths swapped, and store residual uncertainty. If a stable correction cannot be established, the Solo is suitable for functional diagnostics only until the fixture improves. Finding the UMC404HD would allow a separate four-line-input profile and fresh calibration; it would not validate prior Solo results automatically.

## Receipt and readiness record

The first as-built record should contain these checks, with evidence and pass/fail rather than assumed completion:

1. Record SKUs/revisions, DAC chip markings and physical device IDs; reconcile quantities with inventory.
2. Check header orientation and continuity with power disconnected; confirm separate ground/power nets and no shorts. Identify the actual C5/S3 power pin used.
3. Establish supply current ratings/budget from board schematics or manufacturer data; measure voltage and current during staged power-up before enabling radio plus playback. Record any droop/reset behavior; numerical limits must follow component specifications.
4. Check USB enumeration, stable identity and BOOT/RESET recovery on each board; note manual dependencies.
5. Review I2S routing, DAC strapping and waveform clock/format when firmware is later authorized. Do not claim logic-analyser checks if no instrument is available.
6. Verify phantom off, AIR off, input 2 line mode, gain positions and cable continuity. The operator records settings before DAC connection.
7. Qualify independent capture channels and run calibration using the [infrastructure validity gates](../hil-infrastructure-design.md).
8. Save the manifest, photos, calibration bundle and readiness record. Any wiring or capture-setting change invalidates that readiness until checked again.

## Current unresolved items

- Received board revisions and actual regulator current budgets; those cannot be inferred from module datasheets alone.
- Approved Solo mic-path adapter/pad and available analogue cables.
- Host OS/driver/backend that exposes simultaneous independent input channels without processing/mixing.
- Calibration residuals and measurement uncertainty; no numerical accuracy claim yet.
- Toolchain, implementation licences and the proposed control architecture review.

No physical inspection, power-up, flashing or audio measurement has been performed. Keep this plan separate from any future as-built record.
