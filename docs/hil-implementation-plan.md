# HIL implementation plan

Date: 2026-12-30

Status: Complete proposed work breakdown for maintainer review; implementation has not started. Approval to develop this plan does not adopt pending licences, product protocols or unreviewed architectural decisions. [ADR-007](decisions/0007-agent-accessible-hil.md) remains proposed. All work packages below are planned, not completed.

## Outcome and scope

Deliver a reproducible bench that an agent or person can inspect, reserve, build for, flash, operate, capture and analyse through one local interface. Demonstrate the result with the actual [inventory](hardware/inventory.md): Pi Zero 2 W, four DFR1222 C5 boards, one DFR1145 S3, five PCM5102 DACs and the available Scarlett Solo Gen 3. The missing UMC404HD is optional. Parts ordered are not treated as received.

This plan implements the [infrastructure design](hil-infrastructure-design.md) and [wiring proposal](hardware/hil-wiring-plan.md). It includes experimental fixture firmware and a minimal Pi test source, solely to exercise the bench. It does not start the production audio platform, adopt its discovery/transport/synchronization design, build a consumer controller, implement commercial sources, or release product hardware. ADC/codec procurement remains deferred.

Two deliverable levels must be named distinctly:

- **Initial usable bench:** reproducible two-node captures, offline analysis, C5/S3 comparison and explicitly recorded manual steps.
- **Extended unattended bench:** verified programmable recovery, bounded fault injection and qualified CI access. This is optional follow-on work, not an implied property of the initial bench.

The [machine-readable backlog](hil/implementation-backlog.csv) is the task/dependency/status index. The tables here define the work and its acceptance evidence. Proposed file paths are future deliverables, not claims that implementation files exist. Keep task IDs stable and update both documents together when scope changes.

## Review gates

Planning and read-only research can continue while a gate is pending. Implementation tasks must not infer approval from this document. Record approval with maintainer identity, date, exact document revision/commit and any conditions in the relevant decision record; do not check off a gate because it was merely discussed.

| Gate | Required record | What it enables |
|---|---|---|
| G0 Architecture and experiment scope | Review ADR-007, host ownership, local CLI contract and separation of bench firmware from product code | Work within the agreed experimental architecture |
| G1 Licensing | Actual approved licences/notices for host tooling, bench firmware and test-source code; review dependency/vendor redistribution boundaries | New implementation under [repository rules](../AGENTS.md); a candidate licence name is insufficient |
| G2 Host and capture | Named host OS, driver/backend, actual two-input map, storage root and supported tool versions | Installation/setup and capture backend work on that host; changes remain within the approved setup scope |
| G3 Fixture readiness | As-built board/DAC revisions, power budget, continuity and capture cable/pad review | Power-up and experimental firmware playback on that fixture |
| G4 Measurement validity | HIL-00 evidence and approved validity gates, calibration applicability and uncertainty limits | Timing comparisons within the validated measurement scope |
| G5 Experimental traffic | Versioned test-only framing, bounded rate/buffers and bench network profile | Pi-to-renderer test traffic; no product transport adoption |
| G6 Expanded automation | Explicit decision on recovery hardware and any CI/device-access expansion | Optional unattended operation or remote CI access |

G2 is a technical qualification gate, not permission to change unrelated system settings. G3 and G4 require physical evidence. G0/G1 are not prerequisites for a person to label delivered boards or check passive wiring, but are prerequisites for new project code. No custom licensing language, security mechanism or manufacturing release is part of this plan.

Gates are scoped: a capture-cable fixture can satisfy G3 without any MCU board, while each powered renderer fixture needs its own G3 record. W10 creates G4 after calibration rather than requiring an already-passed calibration. W17 must resolve G5 by reviewing its framing/profile before its first traffic test. In the backlog, `entry_gates` are required before the gated work and `establishes_gates` identifies records produced within the package; they are separate from task dependencies. Gate validity must be rechecked when its hardware/configuration scope changes.

## Proposed implementation boundaries

Use Python for the host runner, offline analysis and initial Pi source, and C/C++ with a common pinned ESP-IDF baseline for C5/S3 bench firmware. These are concrete planning recommendations under G0/G1, not adopted product-language decisions. Record exact supported versions and dependency hashes in W02/W11 after compatibility review. Do not choose a moving `latest` SDK or image.

The initial capture backend must expose both Solo inputs in one stream, preserve channels, use a fixed actual sample rate and expose acquisition failures. The maintainer intends to use the MSI PS42 Ubuntu laptop, superseding the earlier Windows host assumption; see the [bootstrap guide](development/linux-laptop-setup.md) and [overnight workflow](development/overnight-agent-workflow.md). Qualify the actual Linux driver and candidate ALSA/capture backend before selecting a Python binding. Do not presume enumeration or a generic default recording API is sufficient. Exact OS/backend versions and G0/G2 evidence remain pending. Record failures and review alternatives rather than silently migrating hosts or buying another interface.

| Future area | Responsibility | Excluded responsibility |
|---|---|---|
| `tools/hil/` | Host CLI, adapters, process/lease control, artifact storage and offline analysis | Production renderer/control protocols |
| `firmware/hil/` | Target identity, test control, deterministic I2S output, bounded experimental receive buffers and instrumentation | Consumer device features or product certification |
| `tools/hil/pi/` | Managed Pi source process and status/artifact transfer | Mandatory product server |
| `specs/hil/` | Versioned request/result, bench, experiment, calibration, artifact and metric schemas | Unapproved public platform standard |
| `configs/hil/` | Redacted examples, target profiles and approved experiment definitions | Credentials, assumed physical inventory or private home-network data |
| `tests/hil/` | Fake adapters, deterministic analysis fixtures and orchestration failure cases | Fabricated hardware results |
| `docs/hil/results/` | Small measured summaries with provenance and artifact references | Raw multi-gigabyte captures |
| Configured external artifact root | Immutable successful/failed run bundles and calibration evidence | Automatic publication or unapproved deletion |

Package the CLI as a normal locally installed entry point, with JSON-only machine output on stdout and diagnostics on stderr. A human-readable mode may render the same response. Core operations must not depend on a browser, GUI automation or a particular agent provider. Long-running jobs expose status/cancellation IDs and durable state rather than requiring a chat turn to remain alive.

Propose exit codes 0 for a successful operation or accepted running job, 2 for request/schema validation errors, 3 for blocked preconditions, 4 for operation failure, 5 for cancellation and 6 for incomplete cleanup/quarantined resources. The structured status/job ID remains authoritative for asynchronous completion. An exit code of 0 is never a product-performance pass. W03/W06 must specify and test this mapping consistently, including errors before a run exists.

## Milestones and critical path

No calendar dates are promised: hardware receipt, capture backend qualification and calibration determine the schedule. Track progress by evidence, not elapsed time. Each milestone is reviewable independently; a failed gate creates a documented blocker rather than a false pass.

| Milestone | Packages | Exit evidence |
|---|---|---|
| M0 Decisions and environment | W00-W02 | G0/G1 records, named host/backend evaluation and reproducibility baseline |
| M1 Offline infrastructure | W03-W07 | Valid schemas, atomic artifacts, exclusive leases, fake-adapter runs and known-answer analysis |
| M2 Capture and fixture qualification | W08-W10 | Independent Solo channels, reviewed as-built fixture and HIL-00 calibration |
| M3 Single-node bench | W11-W15 | Both target builds and a C5 HIL-01 run with raw capture, logs and restart results |
| M4 Network experiment | W16-W20 | Managed Pi source, bounded receiver, complete HIL-02 and replayable comparative reports |
| M5 Comparison and robustness | W21-W23 | HIL-03, fault/recovery records and HIL-05 longer-run evidence with limitations |
| M6 Initial handover | W27 | Clean-machine reproduction procedure, capability report and review of all core evidence |
| Optional expansion | W24-W26 | Separately qualified four-channel capture, programmable recovery and/or approved CI access |

The critical path to a measured two-node result is G0/G1 -> schemas/artifacts/runner -> capture qualification and target output -> Pi source/receiver -> orchestration -> HIL-02. Hardware receipt/fixture readiness and offline/capture work can progress independently until they join at W15. Analysis work does not wait for a physical node. CI access and programmable power are not dependencies of the initial usable bench.

## Work packages

Every package starts by reading its dependencies' evidence and relevant repository instructions. The owner field in the backlog is a role, not an assignment to an agent or an instruction to delegate. A package is complete only when the specified verification and review records exist; links to test output or run IDs must replace future-tense assertions.

### M0: decisions and environment

| ID | Deliverable | Completion evidence |
|---|---|---|
| W00 | Review record for ADR-007, initial host, operation contract, scope and manual steps; record unapproved conditions separately | Maintainer-approved revision is named; no silent acceptance of numerical targets or production transport |
| W01 | Approved per-area licence texts/notices, contribution boundaries and dependency/vendor distribution inventory | G1 resolved for each implementation area; third-party PDFs and vendor binaries retain separate rights status |
| W02 | `docs/hil/host-qualification.md`, immutable environment/driver/dependency selections and storage-location record | Host can identify the Solo and candidate recording backends; report supported rates/formats and unresolved limitations; document setup rollback without changing unrelated devices |

W02 includes a reproducible setup specification and third-party licence review before installation. Distinguish driver discovery from recording verification, which occurs in W08/W10. Version selection is an evidence-backed task, not an excuse to leave runtime dependencies unpinned.

### M1: offline infrastructure

| ID | Deliverable | Completion evidence |
|---|---|---|
| W03 | `specs/hil/` schemas and valid/invalid examples; redacted bench/experiment/profile templates | Reject malformed/unknown-major-version input before side effects; validate units, physical channel maps, null-with-reason values and required artifact fields |
| W04 | Artifact writer/reader, disk-space preflight, hashing and completion manifests | Kill during each write stage; preserve partial files; distinguish complete/incomplete bundles; refuse path escape or overwrite of completed raw data; corruption is detected on reread |
| W05 | Local lock, lease generation, resource ownership and restart reconciliation | Competing processes cannot flash/capture simultaneously; expiry cannot release a still-active bench; stale owners are fenced; repeated cleanup/cancel is safe |
| W06 | CLI/router, durable jobs, operation adapter interfaces, fake bench and offline CI checks | Exercise every operation's argument validation and status/error envelope; duplicate request is idempotent, changed-payload reuse fails, interrupted jobs resume status rather than repeat mutations |
| W07 | Synthetic signal specification/generator, offline lag/drift analysis and known-answer fixtures | Detect zero/positive/negative lag, polarity/gain changes, fractional lag where supported, known drift, clipping, missing markers and acquisition gaps; report invalid windows and estimator limits |

Implement synthetic instrumentation signals only. Specify generator version, seed, channel assignment, gain, quantisation and marker positions; hash generated PCM. Tests must distinguish deterministic generator identity from estimator tolerance. Never use copyrighted recordings or music as a benchmark dependency.

### M2: capture and fixtures

| ID | Deliverable | Completion evidence |
|---|---|---|
| W08 | Solo capture/playback adapter with readiness events, actual settings and error counters | Record each isolated analogue input and a simultaneous split signal; verify no mixing/automatic processing; injected writer/backend failures produce incomplete/invalid evidence and bounded shutdown |
| W09 | Receipt register, labelled boards/DACs, manifest and `docs/hil/fixtures/<fixture-id>.md` as-built records | Reconcile counts/revisions, inspect supply/cable continuity, record current budget and observed power-up; verify actual C5/S3 header mappings; explicitly report missing instruments/manual steps |
| W10 | Calibration operation, applicability fingerprint, HIL-00 bundle and channel-quality report | Three proposed 30-second captures plus channel/path swaps; signed correction is reproducible; changed rate/gain/cable/pad/profile invalidates calibration; G4 has measured uncertainty or a declared limitation |

W10 can start using the Solo's own low-level analogue output and reviewed split/capture cables, without waiting for the Pi or MCU boards. W09 is required before using a delivered renderer/DAC fixture. Review phantom-off, mic-path attenuation/adapter, line mode and physical gain settings under G3; record operator attestations when hardware settings cannot be read programmatically.

W09's capture-cable G3 record can be completed as an independent subrecord before delivered-node inspection is possible. W10 depends on that scoped record, not closure of the whole W09 package; the remaining W09 status must still show incomplete work. This preserves early capture qualification without weakening renderer power-up checks.

### M3: single-node bench

| ID | Deliverable | Completion evidence |
|---|---|---|
| W11 | Common ESP-IDF source layout, pinned SDK/toolchains, per-board GPIO/memory profiles and repeatable build records | Build C5 and S3 from the same source revision; record all intentional differences, image/partition hashes, warnings and actual configured resource budgets |
| W12 | Bench-only target control protocol, identity/boot IDs, state machine, counters and playback watchdog | Test bounded command parsing, malformed/oversized input, duplicate requests, cancellation, reboot and lost-controller watchdog; raw boot logs remain available |
| W13 | Deterministic local I2S output using the shared DAC fixture | Known channel pattern has correct polarity/rate/scale; left/right and bit alignment verified; track emitted frames and underruns; no implicit use of shared clocks between nodes |
| W14 | Stable USB mapping, flash/reset adapters and raw/decoded serial log capture | Confirm expected chip before flash; re-enumeration updates the port; mismatches/ambiguity block; boot hash/ID verified; flash/log ownership does not race; unsupported recovery returns manual blocker |
| W15 | Integrated HIL-01 definition and five proposed 60-second cold-start runs | Full bundles and restart logs; capture validity evaluated; output errors distinguished from acquisition failures; no network synchronization claim |

A cold start means observed power removal/reapplication or another explicitly defined reset class, not merely a host command named reset. If true power cycling is manual, record the operator step and distinguish it from software reset. Do not keep retrying a failing board to obtain a green run without retaining prior failures.

### M4: Pi source and two-node experiment

| ID | Deliverable | Completion evidence |
|---|---|---|
| W16 | Pi image/setup specification, SSH target identity, supervised source-job lifecycle and artifact transfer | Rebuild setup on the selected image; stop/reconnect/reboot behavior recorded; remote job is reconciled after controller loss; credentials remain outside artifacts/Git |
| W17 | Test-only PCM framing specification, bounded Pi source and traffic profile | G5 reviewed; encode/decode round trips preserve samples; length/rate/sequence validation, partial reads, backpressure and disconnect behavior tested; source counters agree with emitted frames |
| W18 | MCU network receiver, bounded ring buffers and clock/buffer/resource instrumentation | Handle fragmented input, malformed frames, finite buffer capacity, source stop/reconnect and underruns deterministically; all C5/S3 profile differences are reported |
| W19 | End-to-end `experiment.run` lifecycle connecting runner, Pi, two targets and capture | Capture-ready precedes playback; cancel/timeouts/host restart retain partial evidence; cleanup releases or quarantines every resource; complete unsynchronized HIL-02 baseline is reproducible |
| W20 | Parameter sweeps, offline reanalysis, comparative reports and concise Git result summaries | Repeat five proposed 120-second runs; expose distributions, count of valid windows, lag/drift/underruns and confounders; rerunning analysis leaves raw evidence untouched |

Start with a deliberately simple unsynchronized streaming baseline. Measuring drift or start skew is a valid result. The bench is not incomplete because that baseline fails a proposed product synchronization target. W20 makes future timing strategies pluggable and comparable; implementing a new synchronization algorithm requires its own reviewed experiment design.

### M5: comparison, recovery and longer runs

| ID | Deliverable | Completion evidence |
|---|---|---|
| W21 | HIL-03 C5/S3 swap protocol and report | Same DAC/fixture/capture path and 2.4 GHz conditions; alternate run order; identify chip/build differences; update identity/profile and recalibrate when required; separate 5 GHz trials |
| W22 | HIL-04 fault matrix and bounded recovery adapters | Exercise source interruption, target reboot, USB loss, capture failure, lease loss and disk failure; log detection/recovery/manual steps; no automatic replay of unknown-state mutations |
| W23 | HIL-05 30-minute initial soak profile, storage/resource monitoring and repeatability report | Preserve complete and interrupted runs; report clock drift, resource trends and environmental observations; no long-term reliability or thermal-performance claim without adequate instrumentation |

Recovery success requires evidence that the target returned to the expected boot/profile and playback state. A serial port appearing again is not sufficient. A deliberate fault's expected disruption is not a capture-quality failure unless acquisition itself was lost; label these separately.

### Optional expansion and initial handover

| ID | Deliverable | Completion evidence |
|---|---|---|
| W24 | UMC404HD or equivalent four-input adapter/profile if available | Independent four-channel recording, fresh calibration, three-node-plus-reference trial; no aggregation of unsynchronized USB devices |
| W25 | Reviewed programmable BOOT/RESET/power recovery hardware and adapter | G6 approval; measure actual power removal and backfeed paths; inject hung/offline states; enforce bounded actions; retain manual fallback |
| W26 | Offline/replay CI plus optional scheduled physical bench execution | CI secrets/device permissions explicitly configured; one bench owner, job cancellation and fail-closed unavailable-device behavior; external contributors cannot command private hardware automatically |
| W27 | Initial release/handover dossier, installation/run/recovery guides, capability matrix and known-issues list | A second clean environment can replay offline evidence and an operator can reproduce a physical experiment; all core package evidence reviewed; optional/unavailable capabilities remain labelled |

W26's offline checks can be introduced with W06 and extended incrementally. The work package covers the final workflow/review; optional physical CI access is not required by W27 and needs G6. Do not register a self-hosted runner or publish a network service merely to complete the local bench.

## Interface details to settle in W03/W12

The design's named operations remain the external contract. Specify exact schemas before adapters implement them. Every request has schema version, request ID, operation, bench/target IDs and validated arguments; mutating requests also carry an active lease generation. Responses/events identify run/job IDs, status, error code and artifact references. Native handles/ports are resolved internally from the manifest.

For target USB control, propose newline-delimited structured messages with a distinct protocol prefix, a maximum encoded line size of 4096 bytes and request correlation. Bootloader/vendor text is preserved as raw serial evidence, not treated as a control acknowledgement. Bound parser memory, log queues and command processing time. Telemetry has boot ID, monotonic device timestamp, event sequence and counters; host receive time is a separate field. Commands should minimally cover identity/status, prepare/start/stop local pattern, prepare/start/stop stream and reset when supported.

The target state machine must reject incompatible transitions, apply a maximum test-signal gain, support bounded playback duration and expose reset reasons. Counter wrap/reset and boot IDs must be specified. Refuse configurations exceeding measured free-memory budgets instead of assuming the entire advertised SRAM is available. Do not format verbose logs in a sample-critical interrupt path.

For experimental network traffic, propose TCP unicast for the first reliable-delivery baseline under G5. Define a versioned frame header with stream/session ID, monotonically increasing frame sequence, first sample index, sample rate, channel count, sample representation and bounded payload length. W17 must fix encoding, field widths, maximum frame size, reconnect rules and known-answer vectors in a specification before implementation. This is not an adopted product protocol, clock-sync method or claim that TCP meets theatre latency needs.

Use 48 kHz stereo signed 16-bit little-endian PCM as the initial benchmark profile; convert explicitly to the DAC's configured I2S slots with known-answer scale/bit-alignment checks. Formats/channels are metadata, not hardcoded into the runner contract. Higher precision and multichannel profiles are later experiments. A 16-bit signal does not validate a DAC's full dynamic range.

Specify buffer depth in frames/milliseconds and report actual bytes. Proposed starting sweep is 20, 50, 100 and 250 ms, only where each node's validated budget permits it. A 100 ms stereo 16-bit buffer at 48 kHz is 19,200 bytes before DMA/socket/SDK overhead. Distinguish protocol queueing, render queueing and DAC pipeline delay. Never let TCP backpressure or reconnection create unbounded queued audio; define flush/discontinuity rules and instrument them.

Do not invent cross-machine timestamp equivalence. Relative output timing comes from shared-clock analogue capture. Initially, node clocks remain independent and no adaptive synchronization is enabled. Later strategies must be identified and compared as separate revisions/profiles with the baseline retained.

## Artifact and storage implementation

W04/W20 must implement the design's run bundle, including source/firmware/tool identities, dirty-source patch hash, raw capture/logs, actual capture settings, calibration and signed corrections. Store schemas and analysis revisions alongside results so archived data remains interpretable. Seal completed bundles, write a completion manifest last and verify hashes before analysis/publication. Reruns get new IDs; reanalysis gets a new analysis record.

Preflight available disk capacity from duration, actual capture encoding, channels, signal artifacts and configured log limits. For planning, 30 minutes of two-channel 48 kHz capture is about 518.4 MB at packed 24-bit or 691.2 MB at 32-bit encoding, excluding logs/source data. The actual API encoding must be recorded; a float file is not proof of native converter precision. Reject insufficient-space runs before starting, and retain partial evidence if disk space disappears mid-run.

Choose the durable storage path and backup/share policy in W02. Include configuration and signal storage in the budget. Default to no automatic deletion until a retention policy is approved; storage exhaustion must not silently delete failed runs. Raw artifacts stay out of ordinary Git tracking. Git summaries include run ID, relative evidence location or stable archive reference, hashes, result scope and limitations. Do not commit an inaccessible machine-specific path as the only evidence reference for a published claim.

## Verification and acceptance traceability

All identifiers below are proposed infrastructure requirements. A task's tests may pass while a hardware experiment fails; report both. A product requirement remains `not_evaluated` until its thresholds and measurement boundary are approved.

| Requirement | Verification | Packages |
|---|---|---|
| IR-01 Stable, explicit target identity | Ambiguous/missing/wrong-chip tests block mutations; actual re-enumeration record | W03, W06, W09, W14 |
| IR-02 Exclusive ownership and fenced restart | Multi-process contention, expiry with active handles and crash/restart tests | W05, W06, W19, W22 |
| IR-03 Bounded and observable operations | Deadline, duplicate/cancel, malformed input and state-transition cases | W06, W12, W19, W22 |
| IR-04 Independent simultaneous capture | Isolated-channel and split-signal HIL-00 evidence with actual settings | W08, W10 |
| IR-05 Signed, applicable calibration | Known-delay sign tests, path swaps and stale-setting rejection | W07, W10, W20 |
| IR-06 Accurate qualification of conclusions | Known-answer estimator tests, missing-marker cases, uncertainty and invalid statuses | W07, W10, W20, W23 |
| IR-07 Reproducible evidence | Hash corruption/interrupted writer tests and offline replay on another environment | W03, W04, W20, W27 |
| IR-08 Repeatable builds and configurations | Pinned dependencies/profile/image metadata and clean build reproduction | W02, W11, W16, W27 |
| IR-09 Controlled C5/S3 comparison | Matched fixture/network/run-order records and explicit confounders | W09, W21 |
| IR-10 Recovery claims match physical capability | Observed boot/job state after faults; unsupported actions report manual blocker | W12, W14, W19, W22, W25 |
| IR-11 Bounded network and memory use | Fragmentation/backpressure/reconnect/resource-limit tests and counters | W17, W18, W19 |
| IR-12 No secrets or unrelated audio/traffic in results | Redacted manifest/artifact inspection and fixture-only traffic scope | W02, W03, W16, W22, W26, W27 |
| IR-13 Initial hardware readiness | Revision/power/continuity/settings record and appropriate capture-path conditioning | W09, W10, W15 |
| IR-14 No conflation with product acceptance | Metric schema requires threshold provenance or `not_evaluated`; report limitations | W03, W20, W27 |

The [design's Q1-Q6 validity gates](hil-infrastructure-design.md) are applied at acquisition/analysis time: identity in W14/W19, acquisition in W08/W19, headroom in W09/W10, calibration in W10/W20, provenance in W04/W20 and comparison controls in W21. Any revised numerical gate must name its rationale and approval revision. Q4 alone cannot establish sub-100-microsecond system accuracy.

Known-answer analysis fixtures need both easy and adversarial cases: low correlation, polarity inversion, clipped markers, offset plus drift, abrupt reset/discontinuity and capture loss. Do not interpolate across missing intervals or pool invalid windows into percentiles. Reports state the number/duration of valid windows, per-run distributions, worst observations and sample-clock/analogue-path uncertainty. Timing recovery after a source stop is distinct from host-command scheduling delay.

## Delivery sequence and review discipline

Use small pull requests/commits aligned to these slices; combine only when the result remains reviewable:

1. Gate records, schemas and redacted examples (W00-W03).
2. Evidence storage plus lease/restart core (W04-W05).
3. Operation router, fake bench and offline test workflow (W06).
4. Deterministic signals and analysis tests (W07).
5. Capture adapter and calibration report (W08/W10); receipt/as-built records independently (W09).
6. Both-target reproducible builds and bounded control firmware (W11-W12).
7. I2S output, flash/log adapters and HIL-01 evidence (W13-W15).
8. Pi setup, experimental framing and source (W16-W17).
9. Receiver/resource behavior and integrated HIL-02 (W18-W19).
10. Sweep/replay reports, HIL-03, fault/soak evidence and handover (W20-W23/W27).
11. Optional expansion as separate reviews (W24-W26).

Each implementation change names work/requirement IDs, changes interfaces/specs together, records versions and gives actual verification outcomes. Product code must not appear in these infrastructure slices. Before merging a schema-breaking change, provide migration/reanalysis handling for stored artifacts; never relabel old data as a newer schema without conversion records. Preserve previous experiment revisions and negative results.

If an experiment fails, retain its bundle, classify infrastructure versus device/algorithm failure, fix the responsible package and repeat only affected downstream qualification. Fixture changes require W09/W10 requalification; driver/rate changes require W08/W10; firmware/profile changes require relevant build/control/output checks. Do not rerun the entire suite without a reason, or substitute a passing simulator for failed physical evidence.

## Risks and explicit fallback paths

| Risk/blocker | Detection | Response |
|---|---|---|
| Solo mic/line differences prevent stable timing calibration | HIL-00 residual/phase response fails the proposed gate | Use it for functional diagnostics; locate UMC404HD or propose another calibrated interface; do not claim timing accuracy |
| Capture backend mixes channels or hides overruns | Isolated-input and stress qualification | Reject backend, qualify another under G2; do not silently accept unobservable loss |
| Fixture power/GPIO assumptions do not match received revision | W09 inspection and staged measurements | Update wiring/profile and record evidence before output; no blind board substitution |
| Software reset cannot recover a target | W14/W22 fault tests | Explicit manual blocker; W25 optional hardware recovery requires G6 |
| Shared SDK baseline does not support both targets adequately | W11 build/output qualification | Document separate pinned profiles and comparison confounders; do not silently compare different workloads |
| Pi or host load disturbs the experiment | Resource counters and matched-load repeats | Reduce unrelated services or move orchestration under reviewed host change; preserve original evidence |
| Loss of logs/capture/disk invalidates evidence | Sequence/overrun/space/hash checks | Mark partial/invalid, save remaining artifacts and block unsupported conclusions |
| Four-channel interface remains unavailable | Inventory status | Complete two-node scope; W24 remains optional and four-node claims remain absent |
| Protocol or synchronization experiment expands into product implementation | Review of task boundaries and ADR scope | Split into a new approved design/workstream; keep the bench baseline intact |

## Definition of done and next executable work

The initial usable bench is complete when W00-W23 and W27 have reviewed evidence, HIL-00 through HIL-05 outcomes and limitations are recorded, offline replay works from an archived bundle, and a person can reproduce setup/run/recovery without conversation memory. Failed product hypotheses do not block completion if the bench validly measures them. Failed acquisition/calibration gates do limit the delivered capability and must be resolved or explicitly accepted as a reduced scope by the maintainer.

Manual-only recovery may remain in the initial capability report. Four-channel capture, new ADCs, programmable power and physical CI are optional. Do not mark them complete through mocks or planning documents. An unattended release requires the additional G6 review and measured recovery evidence.

The next package is **W00**, resolving the exact design/host review record. **W01** then establishes operative implementation terms. After that, W02/W03/W07 foundation work and physical receipt preparation can proceed according to dependencies. This planning delivery does not itself resolve those gates. No further purchases or hardware actions are required to finish the plan.

At present, receipt of the ordered boards is unconfirmed, the Solo is available, Pi accessories/hub/USB cables/headers are covered, and analogue capture adapters remain unspecified. W09/W10 must produce a concrete cable/pad list from the actual fixture before connection. Programmable recovery hardware and an additional capture interface remain optional procurement decisions; do not add them to the current order automatically.

## Planning verification

This document and the backlog are planning artifacts only. Validate all local links, table/fence structure, work-package IDs and the backlog dependency graph. No implementation tests, builds, installations, firmware flashing, recordings or hardware qualification have been performed for this delivery. Record the actual documentation verification result when committing the plan.

Planning checks passed: 22 Markdown documents, 80 exact-case local links, 36 consistent tables and balanced code fences. The CSV has 28 unique packages (25 core and 3 optional), matching the detailed plan; task dependencies are acyclic, gate identifiers are valid, and no core package depends on an optional expansion. Git whitespace checks passed. These results validate the planning documents, not hardware or implementation behavior.
