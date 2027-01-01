# Windows ESP32-C5 USB smoke test

Date: 2027-01-01 UTC.

Status: Passed USB-only identification, backup, vendor-example build, flash verification and runtime serial checks. No DAC is connected and no project firmware has been implemented.

## Scope and authority

The maintainer connected an ESP32-C5 by USB-C and asked to start setup on Windows while the Linux setup progresses. This is a temporary Windows diagnostic path; the [Ubuntu host and remote arrangement](../../development/windows-to-linux-remote-setup.md) remains the intended dedicated environment. It does not move the permanent HIL runner back to Windows or accept proposed [ADR-007](../../decisions/0007-agent-accessible-hil.md).

The test uses the existing Espressif `examples/get-started/hello_world` source without source-code changes, built with USB Serial/JTAG console output. The installed example declares CC0-1.0; ESP-IDF has an Apache-2.0 root licence and component-specific third-party terms. Vendor sources/notices remain in their existing installation, outside this repository. This does not adopt licences for new project code or close G0/G1/W11.

## Observed configuration

| Item | Observation |
|---|---|
| Host | Current Windows development machine; temporary USB bring-up |
| Board | Maintainer reports ESP32-C5; chip probe confirms ESP32-C5 revision 1.0 |
| PCB SKU/revision | Expected ordered DFR1222; visual identification/revision not verified by this session |
| USB interface | VID 303A, PID 1001; serial number present and recorded privately |
| Port | COM11 at observation time; do not treat the COM number as permanent identity |
| Flash | 4 MiB detected by esptool |
| Crystal | 48 MHz reported by esptool |
| Initial observation | No serial output during eight seconds of passive listening at 115200 baud, without requesting reset; not proof of blank flash |
| Existing SDK | ESP-IDF v6.0.2; commit `7101770dc6db2667b3c477cc31365dd1acd6db4e`; clean SDK working tree before build |
| SDK Python | Python 3.14.0; SDK export dependency check passed |
| Probe utility | Existing esptool 5.1.0 from another local environment; SDK environment provides esptool 5.4.0 |
| DAC and capture | No DAC wiring; no audio/capture tests attempted |

The first generic esptool help invocation hit a Windows cp1252 Unicode-output error. Setting `PYTHONIOENCODING=utf-8` for the process corrected output for the probe/backup. This is a terminal encoding issue, not a failed board-identification result. No new SDK, driver or global Python package was installed.

## Local paths and preservation

These are actual Windows paths, not Linux setup defaults:

- Checkout: `C:\projects\music-streamer`.
- SDK source: `C:\esp\v6.0\esp-idf`.
- Installed SDK tools: `C:\Espressif\tools`.
- SDK Python: `C:\Espressif\tools\python\v6.0\venv\Scripts\python.exe`.
- Ignored local evidence/build root: `C:\projects\music-streamer\.local\windows-c5-bringup`.
- Original flash backup: `C:\projects\music-streamer\.local\windows-c5-bringup\original-flash.bin`.
- Private USB identity: `C:\projects\music-streamer\.local\windows-c5-bringup\device-private.json`.
- Build/configuration: `build`, `sdkconfig` and `sdkconfig.defaults` beneath that evidence root.

The backup contains 4,194,304 bytes read from flash address zero before writing any firmware. Its SHA-256 is `f213cb23846c09170d0a3afcd3ae39d7077d4672664e6bd61acd5e5541ebd88e`. Keep it private: firmware flash can contain device-specific data. The backup is not an eFuse snapshot and restoration has not been tested. Do not clone it to another board or use force/security overrides to restore it.

The repository ignores `.local/`; raw flash, logs and generated binaries are not intended for Git. This local backup is not yet an independently backed-up durable archive. Preserve it until retention/backup is agreed.

## Results and evidence

| Check | Observed result |
|---|---|
| SDK activation | Export/dependency checks passed; `idf.py --version` reports v6.0.2 |
| Build | Exit 0; target `esp32c5`, USB Serial/JTAG console, 4 MB flash; source files unchanged |
| Identity before flash | VID/PID/USB serial compared with the saved private record; match required before write |
| Flash | SDK esptool 5.4.0 exit 0; bootloader, partition table and application writes hash-verified |
| Flash map | Generated SDK arguments: bootloader `0x2000`, partition table `0x8000`, application `0x10000`; DIO, 80 MHz, 4 MB |
| Runtime | 22-second capture at 115200 baud contains two `Hello world!` messages, C5 revision/flash details, countdown and `Restarting now.` |
| Reset | Tool-requested reset after flash and application software restarts observed; true power-cycle recovery not tested |
| Final state | Vendor sample left running; its periodic restart is intentional; serial reader closed and no persistent monitor left holding COM11 |
| SDK preservation | SDK working tree remained clean after build |

Representative observed output:

```text
Hello world!
This is esp32c5 chip with 1 CPU core(s), WiFi/BLE, 802.15.4 (Zigbee/Thread), silicon revision v1.0, 4MB external flash
Minimum free heap size: 345124 bytes
Restarting in 10 seconds...
Restarting now.
```

The sample reports capabilities; this is not a Wi-Fi/BLE/802.15.4 functional test. A startup warning states that encrypted flash writes at a 240 MHz CPU clock would be limited to 80 MHz; no encrypted-write test was performed. No panic was observed in the short captured interval; this is not a stability/soak result.

Local evidence files under the root above are `flash-backup.log`, `build.log`, `flash.log`, `runtime.bin`, `runtime.log`, `device-private.json`, `project_description.json` inside `build`, and `evidence-manifest.json`. The manifest hashes the local input/configuration/output files. Raw logs/private identity are not committed.

| Generated binary | SHA-256 |
|---|---|
| `build/hello_world.bin` | `d8f2755c1a45171bbe9bef64f0872203b5ee0078a7a8ae5b9ee86c981f48d327` |
| `build/bootloader/bootloader.bin` | `d17c2d46c2b4eac0a1c61c3a48da2a667cb2877102c78d4f876b32141e3e537f` |
| `build/partition_table/partition-table.bin` | `7f00b6c042a89b15b0cac534f82ed988caf29278ff5700b0c511eb1b5bb7c820` |

## Reproduction

Inspect current port identity and ownership first. The USB interface must be the recorded board, not whichever device later receives COM11. Stop other serial monitors before probing/flashing. Commands below describe the observed local installation; do not install or adopt a different SDK automatically.

In PowerShell, activate the existing SDK in the current process:

```powershell
$env:IDF_PATH = 'C:\esp\v6.0\esp-idf'
$env:IDF_TOOLS_PATH = 'C:\Espressif\tools'
$env:IDF_PYTHON_ENV_PATH = 'C:\Espressif\tools\python\v6.0\venv'
$env:PYTHONIOENCODING = 'utf-8'
. C:\esp\v6.0\esp-idf\export.ps1
idf.py --version
```

Use a new local build/evidence directory for each later run; never overwrite this run's backup. The observed `sdkconfig.defaults` selects:

```text
CONFIG_ESP_CONSOLE_USB_SERIAL_JTAG=y
CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y
```

Build the vendor example out of its source tree, with target and generated configuration explicitly redirected:

```powershell
$bringupRoot = 'C:\projects\music-streamer\.local\windows-c5-bringup'
idf.py -C C:\esp\v6.0\esp-idf\examples\get-started\hello_world -B "$bringupRoot\build" -D IDF_TARGET=esp32c5 -D "SDKCONFIG=$bringupRoot\sdkconfig" -D "SDKCONFIG_DEFAULTS=$bringupRoot\sdkconfig.defaults" build
```

Only after a successful build, confirmed target identity and preserved original flash, use the build's generated `flash_args`/SDK flash command. Never copy offsets from another ESP32 model. Flashing replaces the affected flash sectors; no erase-all or eFuse operation is needed. The observed flash command, run from the generated build directory, was:

```powershell
Set-Location "$bringupRoot\build"
python -m esptool --chip esp32c5 --port COM11 --baud 460800 --before default-reset --after hard-reset write-flash '@flash_args'
```

Runtime verification must capture actual `Hello world!`, chip details and restart output; a successful write alone is insufficient.

For later interactive monitoring from the activated SDK environment, use its installed `esp_idf_monitor` with the current port and the built ELF, after verifying `python -m esp_idf_monitor --help`:

```powershell
python -m esp_idf_monitor --port COM11 --no-reset "$bringupRoot\build\hello_world.elf"
```

Close the monitor before another flash. The unmodified example intentionally counts down and restarts; that is sample behavior, not a measured product recovery feature.

## Remaining boundaries

No Wi-Fi connection, I2S signal, DAC output, analogue capture, latency/synchronization metric, S3 comparison, autonomous power recovery or unattended hardware qualification has been demonstrated by this test. G3 for a wired renderer fixture, G4 calibration and other implementation gates remain pending. Record only this board as observed; receipt of the other ordered boards/DACs is unconfirmed.
