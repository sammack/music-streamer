# Product direction and roadmap

Status: Initial planning baseline; proposed delivery sequence. No dates or technology selections are committed.

## Requirements established

- Free and open-source platform software with independently implementable public protocols.
- Ordinary consumer-friendly local onboarding and operation; no mandatory account, subscription or vendor cloud.
- Cross-manufacturer interoperability for shared standardized capabilities; proprietary independent products may participate.
- Multiple independently controlled rooms and synchronized multi-room playback.
- Surround sound as an architectural requirement, including separate channel routing, calibration and source-to-speaker latency/lip-sync considerations.
- Hardware flexibility, without unnecessary degradation of audio quality in software.
- Public source-available complete reference hardware designs for DIY use, with commercial reproduction separately licensed.
- Agent-native development across software, electronics, firmware and mechanical engineering.

## Architecture proposals to evaluate

A logical **node** is a physical rendering device with one or more outputs; a **zone** is a listening system (standalone speaker, stereo pair, or surround system); a **group** is multiple zones playing synchronized content. These terms are proposed, not yet normative protocol definitions.

Separate controller/UI, discovery and control, audio transport/clock synchronization, audio rendering and hardware interfaces. Investigate distributed coordination without a mandatory central server. Keep the transport channel- and topology-agnostic and evaluate buffered music and low-latency television modes. Open multichannel PCM is a candidate internal representation; proprietary codec support is not a core dependency. Target capability negotiation rather than requiring all devices to support the same outputs, formats, DSP or latency modes.

The core architecture and implementation should be our own, while reusing established operating systems, codecs, cryptography, libraries and drivers where appropriate. Candidate processor, language, transport, synchronization, PCB tooling and application stacks require separate evaluation and decisions.

## Proposed sequence

| Phase | Outcome |
|---|---|
| 0. Foundation | Constitution, governance, licensing decisions, requirements, architecture exploration, repository structure, verification strategy and tooling |
| 0a. Experimental infrastructure (parallel) | Establish automated HIL bench using commodity boards and a multichannel interface; compare transport, clock and network candidates |
| 1. Virtual platform | Simulated multi-node discovery, transport, playback, synchronization and observable tests on development computers |
| 2. Physical prototype | Development boards and DACs; measure audio integrity, synchronization and network reliability |
| 3. Music experience | Room/group control, queues, playback, provisioning, controller UI and persistence |
| 4. Custom reference hardware | Network streamer as a candidate first product; design, build, test and manufacturing validation |
| 5. Expand ecosystem | Surround/TV modes, additional hardware, integrations, updates, extensions and public conformance tests |

Surround requirements and interoperability must guide early design, even when complete implementations are delivered later.

## Experimental approach

Develop virtual and physical tests in parallel. Design from requirements and evaluate alternatives, including original audio transport and timing algorithms, against existing standards. See [HIL test bench](docs/hil-test-bench.md) and [requirements](docs/requirements.md).

## Next work

The immediate priority is designing the agent-accessible hardware-in-the-loop test infrastructure. Define the bench control interface, physical inventory and wiring, capture/calibration method, experiment lifecycle and reproducible result format before implementation. The [initial bench plan](docs/hil-test-bench.md) remains a proposal; equipment and technology choices are not approved by this priority. See the [foundation review](docs/foundation-review.md) for outstanding decisions.

A first [infrastructure design](docs/hil-infrastructure-design.md) and [wiring plan](docs/hardware/hil-wiring-plan.md) are now drafted for review under proposed [ADR-007](docs/decisions/0007-agent-accessible-hil.md). Confirmed hardware orders are recorded in the [inventory](docs/hardware/inventory.md); receipt, fixture validation and measurements remain pending.

The [HIL implementation plan](docs/hil-implementation-plan.md) provides the full proposed work breakdown and dependency backlog. Begin with explicit design/host review and operative implementation licences, then deliver offline infrastructure, capture qualification, single-node output, two-node experiments and C5/S3 comparison. Hardware recovery, four-channel expansion and physical CI are separate optional milestones; no implementation is complete yet.

The maintainer has installed Ubuntu, Git and GitHub CLI on the dedicated MSI PS42 (i7-8550U, 16 GB RAM, 256 GB SSD), with bounded overnight progress intended. Follow the [laptop bootstrap guide](docs/development/linux-laptop-setup.md), [remote setup guide](docs/development/windows-to-linux-remote-setup.md) and [overnight workflow](docs/development/overnight-agent-workflow.md). Phone/Mac access is intended through the always-on Windows desktop and LAN SSH to Ubuntu. Codex/SSH readiness, host/capture qualification, scheduling and unattended physical recovery are not yet demonstrated. This operational direction does not resolve G0/G1 or approve product implementation.

Define measurable functional and non-functional requirements, including synchronization, latency, reliability, recovery, security, onboarding, channel layouts and supported capabilities. Resolve actual licensing terms before implementation/design releases. Specify the initial virtual-node experiment and evaluate technology choices only against requirements.

A temporary [Windows USB bring-up](docs/hil/results/2027-01-01-windows-c5-usb-smoke.md) records the first connected C5 and an existing Espressif example. It does not implement project firmware, change the intended Ubuntu host, or qualify audio; no DAC is wired.

Physical hardware work is now paused until the maintainer can connect the DAC. In parallel, review the proposed [audio streaming design](docs/audio-streaming-design.md) and [experiment matrix](docs/audio-streaming-experiments.md) under proposed [ADR-008](docs/decisions/0008-audio-streaming-experiments.md). They separate the diagnostic HIL stream from the eventual product contract and define offline/virtual comparisons before later calibrated output measurements. No product transport, clock algorithm, wire format, security design or numerical acceptance threshold has been adopted; implementation gates remain open.

The discussion now proposes a coordinator-owned logical timeline followed by every renderer, mixed clock-trim/resampling methods behind a common output contract, and distinct buffered-music/live-audio delivery protocols sharing timing/control semantics. UDP and optional dedicated Wi-Fi are live candidates; small buffers alone do not establish end-to-end latency. ADR-006's protocol wording needs explicit review; accepted direction is not silently amended. Experiments include mixed correction, reference handover and protocol transitions. Hardware remains paused.

[ADR-009](docs/decisions/0009-private-network-playback-access.md) accepts open ordinary playback control on the designated private installation network by default, with administration requiring additional authority. The [device security proposal](docs/security-design.md) now separates audible-media confidentiality from protection against device compromise and unauthorized network access. Exact security mechanisms, source-fetch boundaries, update/provenance design and implementation verification remain pending; source availability alone is not evidence of a secure build.

Use applicable ESPHome, Home Assistant and Zephyr security practices as the default reference baseline; reuse supported upstream mechanisms and record deviations. This selects an engineering approach, not a new runtime stack or an exception to the accepted open-playback policy.
