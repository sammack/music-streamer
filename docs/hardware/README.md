# Hardware reference library

Keep hardware documentation alongside the [HIL bench plan](../hil-test-bench.md) so humans and agents can work from the same reference versions. Archiving a document does not approve a component, confirm a purchase or validate performance.

## Datasheets

The [HIL inventory](inventory.md) records confirmed orders and available/missing equipment. The [DigiKey HIL procurement research](hil-order-draft.md) retains candidate parts and unresolved cable/host dependencies; older proposals do not override the inventory.

The [fixture/wiring plan](hil-wiring-plan.md) and [infrastructure design](../hil-infrastructure-design.md) are review proposals; actual board revisions, power budgets and capture calibration are not yet verified.

| Document | Publisher | Version | Local copy |
|---|---|---|---|
| ESP32-C5-WROOM-1 / ESP32-C5-WROOM-1U module datasheet | Espressif Systems | 1.0 | [PDF](datasheets/espressif-esp32-c5-wroom-1-1u-v1.0.pdf) |

### ESP32-C5-WROOM-1 / WROOM-1U

- Source: [user-supplied DigiKey PDF](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/8938/ESP32-C5.pdf).
- Retrieved: 2026-12-30.
- File size: 1,538,430 bytes; 62 pages.
- SHA-256: `39d78c39ad60e7c9d7b2f37aa5da9450ffcc5b4522cece921398a797e623aca3`.
- Verification: opened with a PDF parser; checked the cover title and version visually, page count and embedded copyright notice. Stored the downloaded bytes without modification.
- Scope: module electrical, mechanical and interface reference. This is not a FireBeetle board datasheet or the bare ESP32-C5 SoC datasheet. Family maximum memory capacities do not establish the memory fitted to a particular board.
- Related board reference: [DFRobot DFR1222 FireBeetle 2 ESP32-C5 documentation](https://wiki.dfrobot.com/dfr1222/). Board schematics and pinouts still need their own archived references before wiring is finalized.
- Rights: the PDF retains Espressif's embedded copyright and disclaimer, including its all-rights-reserved notice. No redistribution licence has been established by this archive; the project's proposed documentation licence does not apply to it. Review applicable redistribution terms before publishing this third-party PDF.

## Adding references

Store unmodified PDFs under `datasheets/` with publisher, part number and document version in the filename. Add the original URL, retrieval date, version, SHA-256, scope and rights status here. Keep newer revisions as separate files and record which revision an experiment used. Keep board pinouts/schematics, module datasheets and chip datasheets distinct. If redistribution permission is unresolved, retain a source link and provenance record in published documentation until terms are established.

## Bench assembly preferences

The maintainer already has headers and is comfortable soldering. Unsoldered boards are acceptable; additional headers and pre-soldered variants are not required purchases. Confirmed orders are listed in the [inventory](inventory.md).
