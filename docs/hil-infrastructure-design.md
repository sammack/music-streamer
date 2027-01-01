# Agent-accessible HIL infrastructure design

Date: 2026-12-30

Status: Proposal for maintainer review. No project runner, firmware or network protocol has been implemented or tested. A separate [Windows USB vendor-example smoke test](hil/results/2027-01-01-windows-c5-usb-smoke.md) records preliminary board bring-up; the proposed wired audio bench remains unqualified. This document does not approve a product architecture, toolchain or numerical product requirement.

## Purpose and boundaries

Turn the [ordered hardware](hardware/inventory.md) into a bench that humans and agents can operate through the same documented interface. Every experiment should produce enough evidence to repeat it, identify invalid measurements and compare alternatives. This develops the accepted direction in [ADR-005](decisions/0005-experimental-infrastructure.md); the proposed architecture is recorded in [ADR-007](decisions/0007-agent-accessible-hil.md).

The [implementation plan](hil-implementation-plan.md) expands this design into milestones, review gates, verification evidence and a dependency-ordered backlog. It authorizes planning only; implementation and adoption statuses remain separate.

The initial scope is line-level playback, simultaneous capture of two nodes, C5/S3 comparisons, logs and reproducible results. Separate Pi ADC/codec experiments, custom PCBs, dedicated theatre networking and production firmware are outside the first milestone. Keep the [product timing targets](requirements.md) provisional. A successful bench experiment is not a compatibility certification.

## What is established and what is proposed

| Established input | Consequence for this proposal |
|---|---|
| Repository is the engineering source of truth | Definitions, profiles, procedures and result summaries belong here |
| One Pi Zero 2 W, four C5 boards, one S3 and five DACs are ordered | Allocate stable physical IDs when received; do not assume current availability |
| Solo Gen 3, USB hub/cables and Pi accessories are available | Start with two-channel capture; no new interface purchase required |
| UMC404HD is owned but missing | Four-channel capture is an optional later profile |
| Maintainer wants to swap C5/S3 in a breadboard fixture | Separate physical fixture identity from board identity and firmware pin mapping |
| Applicable implementation licences remain pending | Complete design now; approve operative terms before writing new bench tooling or experimental firmware under repository rules |

## Proposed topology

```mermaid
flowchart LR
    Agent[Human or agent] --> Runner[Local bench runner on development PC]
    Runner -->|USB control and logs| Nodes[C5 or S3 test nodes]
    Runner -->|SSH control| Pi[Pi source or coordinator]
    Pi -->|Home LAN test traffic| Nodes
    Nodes -->|Independent I2S clocks per node| DACs[PCM5102 fixtures]
    DACs -->|One analogue channel per node| Capture[Scarlett Solo Gen 3]
    Capture -->|Single two-channel USB capture stream| Runner
    Runner --> Artifacts[Run records and raw evidence]
```

The development PC owns the capture interface and node USB connections. It orchestrates builds, flashing, capture and analysis. The Pi is a target/source appliance rather than the default build farm or analysis host. The maintainer has installed Ubuntu on the dedicated MSI PS42, superseding the earlier Windows host assumption. Follow the [Linux setup guide](development/linux-laptop-setup.md) and [remote setup](development/windows-to-linux-remote-setup.md) for the selected Windows-to-Ubuntu SSH arrangement. Exact OS versions, Codex/SSH readiness and device/backend qualification remain pending; the reported installation does not establish G0/G2 or approve ADR-007. Do not install or change host software merely because it appears in this design proposal.

The runner is a local command-line program with structured input/output. It does not require a cloud service, a particular agent provider, an HTTP server or a resident privileged agent. A future CI adapter should call the same interface after bench access is explicitly configured. Host-specific USB and audio backends remain behind the local interface.

The first renderer experiment uses locally generated deterministic PCM on one node to separate DAC/I2S problems from networking. A later experiment sends PCM from the Pi to two renderers with independent clocks. The experimental transport must be described by each experiment; it is not the platform's adopted audio protocol.

## Identity and configuration

Assign human-readable IDs such as `c5-01` through `c5-04`, `s3-01`, `pi-01`, `dac-01` through `dac-05`, and `solo-01` on receipt. These are proposed labels, not evidence that devices have been enumerated. Label breadboard fixtures independently (`fixture-a`, `fixture-b`).

Maintain a versioned bench manifest containing:

- Physical ID, board SKU/revision, chip identifier, observed flash/RAM and photographed orientation.
- USB identity, serial number where present, topology/location fallback and current enumerated port. A COM number or ALSA card number alone is not a stable identity. Ambiguous matches stop the operation.
- Fixture/DAC assignment, selected header labels, GPIO profile and [wiring revision](hardware/hil-wiring-plan.md).
- Available recovery capabilities: software reset, serial bootloader entry, operator BOOT/RESET, power-cycle controller. Unverified capabilities are unavailable.
- Capture device identity, driver/backend version, physical channel map, actual rate/format, gain/mode settings, calibration ID and readiness attestation.
- Pi OS/image identifier, host OS, build-tool versions, network profile and inventory revision.

Keep local credentials outside Git. Commit a redacted manifest template; resolve Wi-Fi credentials and SSH credentials through local configuration. Record non-secret network conditions without capturing unrelated household traffic. Limit impairment operations to identified bench interfaces/nodes, with a restore plan.

## Agent operation contract

Names below describe a proposed API, not executable commands. The eventual CLI should expose these operations to both humans and agents. Use schema version 1 for the first implementation; reject unknown major versions and invalid fields before touching hardware.

| Operation | Required input | Required evidence or behavior |
|---|---|---|
| `inventory.inspect` | bench ID | Discovered identities and missing/ambiguous devices; no mutations |
| `bench.acquire` / `bench.release` | owner, request ID, expiry | Exclusive lease covering capture, flashing and network changes |
| `bench.preflight` | lease, experiment, manifest revision | Capabilities, wiring/calibration checks and explicit blockers |
| `build.prepare` | source revision, target profile, build configuration | Toolchain/dependency identity, logs, image hashes and licence metadata |
| `node.flash` | lease, physical ID, expected chip, image hash | Identity check, bounded bootloader sequence, flash verification and boot identity |
| `node.reset` | lease, physical ID, reset method | Actual method and observed new boot ID; unsupported methods return a blocker |
| `logs.start` / `logs.stop` | lease, node IDs, run ID | Raw serial bytes and parsed events; exclusive serial-port ownership |
| `capture.start` / `capture.stop` | lease, device, physical channels, settings, run ID | Actual settings, stream-ready event, frames written and overflow/error counters |
| `source.prepare` / `source.start` / `source.stop` | lease, signal hash, source profile, run ID | Prepared signal, observed start/stop events and delivery counters |
| `experiment.run` / `experiment.cancel` | lease, definition revision, parameters | Ordered lifecycle, bounded duration and cleanup even on interruption |
| `analysis.run` | complete or partial artifact manifest, analysis revision | Offline metrics, uncertainty/quality status and report; never rewrites raw evidence |
| `bench.status` / `bench.recover` | request/run ID; lease for recovery | Observable state and bounded, explicitly supported recovery actions |

All responses carry `schema_version`, `request_id`, `operation`, `bench_id`, `run_id` where relevant, `status`, timestamps, artifact references and structured errors. Use statuses `ok`, `running`, `blocked`, `failed`, `cancelled`; `ok` means the requested operation completed, not that a product requirement passed. A `blocked` response identifies the unmet precondition and whether a person is needed.

Each error includes a stable code, target ID, stage, evidence and a retryability flag. Initial codes should include `device_missing`, `identity_ambiguous`, `lease_busy`, `wiring_unverified`, `manual_action_required`, `capture_overrun`, `calibration_stale`, `timeout` and `cleanup_incomplete`.

Mutating operations require a valid lease and are serialized per bench. Repeating a request ID with the same payload returns its prior state; reusing it with different input is rejected. Recover durable run state after a runner restart instead of starting playback or flashing again blindly. Read-only status inspection remains available during a run. Cancellation is idempotent.

Every lease has an increasing generation token checked by adapters immediately before a hardware action. Expiry invalidates the owner but does not make hardware free: mark the bench unavailable until the prior processes, serial/audio handles and remote playback have stopped or been reconciled. Cleanup may use the expired owner's fenced cleanup path, but cannot start new work. A new owner must never overlap an orphaned run. Store manifests/results by atomic replacement and use an OS-level lock as well as the durable lease record. These mechanisms remain to be implemented and tested.

Use named operations with validated arguments and approved artifact roots, not arbitrary shell text supplied by a remote agent. Flash only explicit physical targets. Preserve existing SSH host verification and use established authentication tools; no new authentication protocol is proposed.

## Lifecycle and recovery

Normal progression is `created -> reserved -> preflighted -> prepared -> capture_ready -> running -> stopping -> evidence_saved -> analysed -> closed`. Failure/cancellation from any stage enters cleanup; evidence already collected is retained with a failure/partial status. Invalid evidence may be saved and analysed diagnostically without passing measurement validity gates.

1. Acquire the lease, resolve physical identities and snapshot configuration.
2. Check wiring, operator readiness, recovery availability and calibration applicability.
3. Build/verify images and signals, flash only requested targets, then confirm boot identities.
4. Attach serial logging after the flashing process releases each port. Record missing log intervals.
5. Open one multichannel capture stream, confirm actual settings and obtain a ready acknowledgement before commanding playback. Host command timestamps are not acoustic or electrical source timestamps.
6. Start the defined source/nodes; observe run IDs and counters. A synchronized USB command is not evidence of synchronized DAC outputs.
7. Stop source/nodes, retain the capture tail, close capture/logs and record cleanup results.
8. Hash artifacts, run offline analysis, restore network changes, release resources and close the lease.

Proposed orchestration bounds are 10 seconds for ordinary control acknowledgement, 60 seconds for boot readiness, 180 seconds for flashing and 15 seconds for cleanup. Experiment definitions may override them with a reason. A timed-out flash has unknown target state until re-enumeration and verification; do not claim a successful rollback. On lease loss or controller crash, stop controllable playback/capture and retain partial evidence; target firmware should eventually enforce a bounded playback watchdog.

A dead controller cannot perform its own cleanup. On restart, quarantine that bench until device/process state is reconciled; without a tested target watchdog or independent recovery mechanism, remote playback may continue and operator action may be necessary. An interrupted run is never reported as cleanly stopped merely because its lease expired.

The existing hub is not established as a programmable power controller. Initial BOOT/RESET presses, cable reconnection and board swaps can require a person. Return `blocked/manual_action_required` and preserve the run context. Allow at most one configured software reset/re-enumeration attempt before blocking. Do not label the first bench fully unattended. Later hardware recovery must be independently verified, including power paths that could prevent a true reset.

## Measurement model

The Solo supplies one simultaneous two-channel capture stream. Use one analogue output channel from node A and one from node B, or one node plus a defined reference. Keep physical channel numbers distinct from left/right content channels. Four-output simultaneity requires the UMC404HD or another qualified multichannel capture path; sequential pairs cannot prove a four-node transient.

Define timing error as `t_B - t_A` at named DAC analogue output connectors, after subtracting signed capture-path calibration. Store lag in samples and seconds. Estimate drift from lag versus elapsed time, report slope in microseconds/second or ppm, plus distribution and worst observed lag. Retain the uncorrected series; resampling/time-warping must not hide the drift being measured.

Use versioned, deterministic synthetic test signals with a known seed, leading silence, distinguishable markers and repeated analysis windows. Avoid a lone periodic tone as a lag estimator because its correlation peaks are ambiguous. Proposed starting signal is a broadband chirp/marker sequence at 48 kHz, stereo PCM with the tested output channel explicitly assigned, initially -24 dBFS peak. Its exact generator definition and signal hash must be recorded before runs are compared.

Capture-path calibration feeds the same low-level analogue signal into both capture paths using a reviewed splitter/cable arrangement. Measure polarity, relative gain, lag and variation across repeated windows and after swapping paths. Do not connect two DAC outputs together. Recalibrate after device/rate/backend/gain/cable/pad changes, after a board swap affects the path, or when the channel check fails. A simple constant correction is insufficient if mic/line response differences cause signal-dependent delay; preserve that residual as measurement uncertainty.

Absolute end-to-end latency is not the interval between a host `start` command and a recorded impulse. It requires a physically observed reference tied to a defined source event in the same capture, and a budget for the reference path's own buffering/conversion. Until that is established, report relative timing or latency relative to an analogue reference only. The capture clock's nominal rate also does not establish traceable absolute clock accuracy.

Report capture overruns separately from device underruns and transport loss. A flat section may be silence, missing output or acquisition failure: cross-check signal markers, raw audio and device counters before classifying it. Separate injected-impairment scenarios from uncontrolled household traffic observations.

### Proposed measurement validity gates

These are infrastructure proposals for review, not approved product pass limits.

| Gate | Proposed check | On failure |
|---|---|---|
| Q1 Identity | Expected devices, image hashes and firmware boot IDs match | Block before playback |
| Q2 Acquisition | Actual rate/channels match definition; zero reported acquisition overruns; all expected markers accounted for or explicitly classified | Mark affected timing data invalid/partial |
| Q3 Headroom | No clipped samples; proposed captured peaks between -30 and -6 dBFS after setup | Adjust level, repeat calibration/setup |
| Q4 Calibration | Recorded calibration matches the exact capture path; proposed residual lag variation no more than one capture sample for coarse timing work | Limit claims or improve fixture; do not silently subtract a constant |
| Q5 Provenance | Raw evidence, configuration and tool/source revisions present with hashes | Mark result incomplete |
| Q6 Comparison | Changes between A/B runs are enumerated; identical DAC/fixture and 2.4 GHz network profile for initial C5/S3 comparison | Report confounders; no attributed performance conclusion |

At 48 kHz one sample is about 20.83 microseconds. Sample spacing is not measurement accuracy. Any later claim against the proposed 100-microsecond theatre target requires an uncertainty budget substantially smaller than that target; passing Q4 alone is not enough.

## Experiment sequence and evidence

Run lengths below are proposed starting points, not established reliability standards. Fixed-duration tests report observations within that duration only.

| ID | Experiment | Starting definition | Evidence and conclusion boundary |
|---|---|---|---|
| HIL-00 | Capture qualification and calibration | Three 30-second split-signal captures at 48 kHz; verify both physical inputs separately | Channel map, polarity, headroom, residual delay, backend errors; bench capability only |
| HIL-01 | One-node deterministic output | One C5 and one DAC, 60 seconds, five cold-start repetitions | Correct signal/channel, continuity and restart behavior; no network-sync claim |
| HIL-02 | Two independently clocked renderers | Pi source, two C5/DAC paths, five 120-second runs with fixed network conditions | Relative lag/drift, loss/underruns and capture validity; transport/timing design recorded per run |
| HIL-03 | C5/S3 comparison | Swap one board into the same fixture; repeat matched 2.4 GHz conditions and workload; alternate run order | CPU/heap/buffer metrics plus analogue evidence; hardware-specific SDK/compiler differences disclosed |
| HIL-04 | Recovery and impairment | One declared fault at a time: source interruption, target reset or bench-scoped network impairment | Fault injection observation, reacquisition, discontinuity duration and manual steps; no unscheduled home-network changes |
| HIL-05 | Extended drift and thermal observation | Proposed 30-minute runs after short runs qualify | Time series, conditions and uncertainty; longer soak duration remains to be agreed |

Add 5 GHz C5 trials as a separate profile; do not attribute a band change to the processor alone. The first experiment is not required to implement the entire future platform. Per-run metric criteria must be approved or explicitly `not_evaluated` rather than invented after seeing the data.

## Result bundle

Proposed artifact directory: `artifacts/hil/<run-id>/` on a configured local storage volume, outside ordinary Git tracking. Keep successful and failed evidence. Version-control concise reviewable summaries in a future `docs/hil/results/` directory, linking to the retained artifact location and hashes. Select shared storage and retention capacity before unattended long runs; an inaccessible local path is not durable shared evidence.

| Artifact | Required content |
|---|---|
| `run.json` | Schema, run/experiment/request IDs, status, lease owner, source revisions, dirty-source diff hash where applicable, configuration and environment snapshots |
| `manifest.json` | Relative artifact paths, byte counts, SHA-256 values, completeness; written last with a completion marker |
| `capture.wav` | Original simultaneous channels and actual encoding/rate; no normalisation or edits |
| `signal.json` and signal PCM artifact | Generator definition/seed, gain, format, expected markers, hash |
| `serial/<node-id>.bin` and `.jsonl` | Raw serial evidence and decoded events with boot ID, node time and host receive time |
| `events.jsonl` | Ordered operations, acknowledgements, faults, timeouts and cleanup; monotonic intervals and UTC labels |
| `calibration.json` | Capture path identities/settings, correction sign, residuals, applicability and supporting raw calibration evidence |
| `metrics.json` | Units, method/version, analysis windows, raw/corrected lag, drift, counts, uncertainties and validity reasons |
| `report.md` | Human-readable outcome, plots/artifact references, limitations, confounders and next action |

Do not place credentials, raw unrelated network traffic or private audio in published results. Only synthetic test audio is planned. Node logs should include queue depth, underrun counters, sample/frame counters, clock estimate and correction events when supported; missing instrumentation is declared, not substituted with invented values. Host and node monotonic clocks are separate domains.

For each metric, store its requirement ID if any, the threshold definition/revision and evaluation status (`pass`, `fail`, `not_evaluated` or `invalid`). Missing data is null with a reason, never a zero measurement. Experimental values without an approved threshold remain `not_evaluated`; acquisition validity and experiment completion are separate fields. An overall report must preserve failures/invalid windows instead of reducing them to a single successful exit status.

## Reproducibility and verification plan

Prefer one pinned ESP-IDF baseline that supports both chips, with per-board configuration and recorded toolchain hashes. ESP-IDF, host runner language, Python/audio libraries if used, exact Pi OS and capture backend are candidates awaiting review. Pin versions by immutable release/commit and record dependency locks; avoid instructions based on moving `latest` images. Keep existing vendor binaries and their licences separate from new project code.

After implementation is authorized, verify the runner without hardware using fake adapters: duplicate requests, ambiguous identities, expired leases, cancellation, stale calibration, interrupted capture and partial artifacts. An offline analysis fixture should contain known lag/drift plus missing markers and clipping, verifying signed corrections and invalid-result handling. These would be infrastructure tests, not product conformance evidence.

Then qualify the actual host driver/backend for simultaneous independent Solo input capture, fixed-rate recording and overrun reporting. A successful stereo file alone does not prove the channels have not been mixed. Record each isolated-input test. Do not assume a named audio library's default backend on Ubuntu or any other host provides the required behavior. HIL-00 cannot pass without this check.

## Review decisions and next actions

| Review item | Proposed position | Remaining work |
|---|---|---|
| Runner placement and interface | Local PC runner; USB targets; SSH Pi; CLI/JSON contract | Confirm dedicated host OS/device access and approve ADR-007 |
| Implementation licences | Follow intended open tooling/firmware boundaries | Maintainer selects operative terms and notices before implementation |
| First fixture | Common header wiring, independent per-node clocks, Solo two-input capture | Receive boards; verify revisions/power and review the wiring plan |
| Initial benchmark | 48 kHz, deterministic signals, HIL-00 through HIL-03 | Approve validity gates/durations; record actual capture backend |
| Recovery | Bounded software actions with explicit manual blockers | Decide whether and when to purchase programmable recovery hardware |
| Artifact storage | Immutable local bundles plus Git summaries | Choose durable location, sharing and retention before long runs |

Next concrete step is review of this proposal and the [wiring plan](hardware/hil-wiring-plan.md), followed by receipt inspection and HIL-00 capture qualification. Product implementation remains out of scope. Hardware availability, licence approval and infrastructure design acceptance are separate gates.

## Verification performed for this draft

Reviewed repository requirements, inventory, governing documents and vendor references linked in the wiring plan. Documentation/link checks are appropriate to this change. No physical continuity checks, power measurements, GPIO routing trials, firmware builds, capture runs, timing analyses or recovery tests have been performed. All proposed acceptance results remain unmeasured.

At the initial design review, local checks passed across 21 Markdown documents: 67 exact-case local links, 24 consistent Markdown tables, balanced code fences and Git whitespace checks. This is a historical check snapshot; it does not validate the proposed electrical connections, runner behavior or timing accuracy.
