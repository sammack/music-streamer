# Audio streaming experiment matrix

Date: 2027-01-01. Status: Proposed definitions only; every experiment below is planned and none has run. Hardware work is paused. See the [streaming design](audio-streaming-design.md) and proposed [ADR-008](decisions/0008-audio-streaming-experiments.md).

## Scope and gates

Design/review can proceed without a DAC. New simulators, parsers, firmware or test tools still require approved implementation scope and operative licences under [AGENTS.md](../AGENTS.md). These experiment IDs are not additions to the approved backlog or authority to execute network/hardware operations. The [HIL plan](hil-implementation-plan.md) remains the implementation dependency/gate record; related W-package references below indicate integration points only.

Preserve its unsynchronized TCP baseline. Each alternative names a separate transport/timing/policy revision and an approved experiment definition. Linux/Windows simulation, physical MCU output and shared-clock analogue capture are distinct evidence classes. A virtual pass cannot close physical G3/G4/G6 gates.

## Proposed experiments

| ID | Question and controlled method | Required evidence | Dependency/scope |
|---|---|---|---|
| ST-01 | Does framing preserve samples/channels across arbitrary TCP read boundaries? Split/coalesce blocks; vary valid formats; reject lengths inconsistent with the descriptor | Known-answer vectors; exact decoded frame ranges; malformed/truncated/overflow rejection before allocation | Offline; related W03/W07/W17; binary layout review needed before code |
| ST-02 | Are timeline positions unambiguous across seeks, restarts and descriptor changes? Replay stale/duplicate/out-of-order messages and test counter boundaries | Epoch/representation transition traces; no stale frame crossing; explicit overflow/wrap policy | Offline; session/control policy review |
| ST-03 | How do bounded queues behave? Sweep source blocks, render buffers, receiver capacity and source pacing; stall one recipient | Queue occupancy/bytes/age, drops, disconnect reason, source progress and memory bounds; no implicit group stall | Virtual; related W06/W18/W19 |
| ST-04 | Does TCP recovery keep data useful? Apply repeatable delay/loss to the transport path, force slow reads and disconnect/reconnect | Delivered sample age, late frames, head-of-line delay, queue bounds, teardown/rejoin behavior and all failed runs | Virtual trace then scoped bench network; related W17-W20; G5 for traffic |
| ST-05 | What is the deadline-based datagram tradeoff? Use matched audio with delay/reorder/duplication/loss and bounded pacing | Missing versus late frames, concealment/silence duration, reorder window, observed packet sizes, congestion response and resource cost | UDP/RTP candidates after exact profile/security-scope review; no physical execution during pause |
| ST-06 | Can timing logic distinguish group-time offset from actual media-position drift? Inject known clock relationships, uncertainty, asymmetric delay and resets; include a non-rendering coordinator | Separate timer-mapping/output-position error against ground truth, correction history, residual drift and clock-loss response; no wall-clock/DAC-reference assumption | Virtual only initially; candidate clock/correction mechanisms need separate review |
| ST-07 | Are pause, seek, resume, EOF and source failure coherent? Script transitions and reconnect during partial blocks/priming | State/epoch/output traces, gaps versus intended silence, transition policy compliance and bounded recovery | Offline/virtual; source/group policy needed; no gapless claim from transport alone |
| ST-08 | Can channel routing scale beyond stereo? Deliver distinct synthetic channel markers to mono/stereo/8-channel virtual renderers; reject unsupported profiles | Channel identity, frame-position mapping, declared conversions and output sample comparison | Virtual; no assertion of physical 8-channel capture or universal MCU support |
| ST-09 | Does late join or one slow/offline node affect others? Vary membership and readiness around a scheduled start | Explicit join position/anchor, accepted/rejected readiness, per-node continuity and bounded coordinator state | Virtual; review ownership/failover assumptions before a product protocol |
| ST-10 | What does the actual C5/S3 implementation cost? Match workloads, pin SDKs and record intentional profile differences | Free/minimum heap, stack, DMA/socket queues, CPU load, packet rate, resource rejections and resets | Related W11/W18/W21; physical work deferred, real build/licensing gates required |
| ST-11 | Do transport/timing strategies change real relative output? Compare free-running baseline, scheduled start and one reviewed correction strategy with matched fixtures | Immutable WAV/log bundles, applicable calibration, relative skew/drift distributions, uncertainty and invalid windows | After DAC wiring, W08-W10/W15/W19-W21; scoped G3/G4/G5; two simultaneous channels initially |
| ST-12 | Can live/theatre limits be met? Include a physically observed source-event reference, matched processing and channel routing | End-to-end latency budget, channel skew after DSP/DAC, discontinuities, resource limits and declared network conditions | Later hardware/reference/capture expansion and approved product thresholds; not answerable from current USB board |
| ST-13 | Can different correction methods coexist? Mix clock-trim and adaptive-resampling renderers under one logical reference, including a rendering coordinator | Source-position error, accounted filter/output delay, smooth correction, channel response/fidelity and controller interaction; do not demand identical resampled PCM | Virtual first, then calibrated physical output after pause/gates; actual runtime clock adjustment must be supported and qualified |
| ST-14 | Does coordinator/reference loss preserve declared behavior? Test handover, conflicting authority, stale timing messages and bounded holdover | Authority/epoch traces, monotonic mapping continuity or declared discontinuity, uncertainty growth and deterministic rejoin/stop; no split-brain playback claim | Virtual; explicit election/handover/authority policy needed before implementation |
| ST-15 | Can distinct media protocols share timing/control semantics? Negotiate buffered/live capabilities, reject unsupported modes and switch with flush/re-prime | Independent protocol/version mappings to the same media timeline, no stale/duplicate output across the transition and explicit readiness/deadline result | Virtual first; exact protocols/control transition and ADR-006 clarification pending |

QUIC DATAGRAM is an optional adapter in ST-04/ST-05 once a reviewed target library/build is available. Unavailable support is a recorded limitation, not evidence that the transport loses. Multicast and larger fan-out are separate extensions to ST-03/ST-08/ST-09; do not imply they have already been tested.

## Initial conditions and parameter sweeps

Use synthetic instrumentation signals only: versioned deterministic markers, impulses/ramps or seeded test noise with explicit channel assignment, gain and PCM hash. No music-library dependency or downloaded protected recordings. Signal generation/analysis implementation remains behind the existing licence/scope gates.

Start with 48 kHz stereo S16LE. Candidate block durations are 1, 2.5, 5 and 10 ms (48, 120, 240 and 480 audio frames at that rate). Preserve the HIL plan's candidate 20/50/100/250 ms render-buffer sweep only within validated memory limits. Keep application block size, datagram-size cap, socket buffers and DMA buffers distinct. Record rejected combinations instead of silently shrinking them. Higher precision/channel counts are separate profiles with recalculated sizes/rates.

That sweep is a HIL baseline, not the live-audio buffer requirement. Live UDP experiments need separately reviewed smaller candidate buffers and packetization, derived from the full source-to-output budget and measured delivery variation. Compare ordinary/dedicated network conditions separately from protocol changes so the effect of each is attributable. No household/router changes are authorized during the hardware pause.

Timing tolerance follows listening topology, not just source type: include buffered music feeding a stereo pair and live audio feeding separate rooms. Coordinator rendering/non-rendering status, logical reference ID, local timer mapping, effective source position, correction method, resampler delay and output-delay calibration are explicit parameters. For drift cases use declared synthetic rate offsets; the design's 20 ppm example is not a hardware rating.

Proposed virtual cases include ideal delivery, constant delay, variable delay, isolated/burst loss, reordering, duplicates, sender/receiver stalls, source restart and independently offset/drifting clocks. Fix units, distributions, seeds, burst definitions and impairment layer in each experiment before running. Sweep one factor first, then selected interactions; do not use an unexplained all-combinations run as the initial task. A simulated packet drop before a TCP adapter differs from dropping PCM blocks after decoding.

For controlled transport comparisons use the same PCM, source/sink profiles, membership, trace/seed, render-buffer policy and clock strategy. First use shared application-level traces to isolate logic. Then qualify real network behavior separately: identical injected loss settings do not guarantee identical realized packet loss across TCP/UDP retransmission patterns. Report delivered traces and actual overhead. Prefer repeated paired trials with randomized order and declared warm-up/duration; reuse W20's proposed five 120-second trials only when the compared workload and validity method justify it.

Nominal payload calculations are not link throughput, and requested impairment is not observed impairment. Never impair the household network broadly; later physical traffic/faults must be scoped to the bench and reversible. Do not change Wi-Fi channels/router configuration while the maintainer is away.

## Evidence and interpretation

Every run records experiment revision, media protocol/version and timing-profile version, source/tool/SDK/firmware identities, dirty-source patch hash if applicable, exact parameters, seeds, channel maps, transport/security mode, queue limits, coordinator/reference identity, clock mappings and correction state. Save raw events/PCM and actual runtime counters with units. Physical runs additionally require device identities, network conditions, gain/cabling/capture settings and calibration provenance under the HIL artifact model.

Report application correctness separately from timing and audio fidelity:

- Source/emitted/received/rendered frame counts and ranges, stale/late/lost/duplicate/reordered frames, underrun/concealment counts and actual output gaps.
- Packet/message rate, bytes on wire where measured, retransmissions where observable, queue depth/age, CPU/memory usage and rejected resource configurations.
- Startup/rejoin time with an explicit event boundary, relative output skew/drift, absolute latency only with a valid physical reference, and conversion/correction fidelity evidence.
- Valid/invalid windows and sample counts, per-run distributions, tail/worst observations and estimator/capture uncertainty. Report unavailable counters as null with reason, not zero.

Correctness cases can have reviewed exact expectations (for example byte-for-byte unchanged samples in ST-01). Performance remains descriptive until measurement boundaries, network envelope, duration, percentile/max limits and approval provenance exist. Do not score a candidate against provisional product targets or average invalid intervals into a pass.

## Review and delivery sequence

1. Review ST-01/ST-02 semantics, the coordinator logical-reference proposal, distinct buffered/live contracts and bounded-resource policies. Review ST-13/ST-14/ST-15 before claiming correction-method compatibility or handover/mode-switch behavior; retain proposed status until explicit acceptance.
2. Resolve implementation licences/scope and exact versioned vectors/layout before writing parser/simulator code. Approve each new timing/security design separately where material.
3. Implement a small offline slice once authorized, then compare virtual adapters using retained traces; document what the model omits.
4. Resume hardware qualification only when the maintainer is available and fixture/capture gates are satisfied. Retain the unsynchronized baseline even if it misses a product hypothesis.
5. Make transport/clock/product-profile selections through evidence-backed ADR updates. No schedule, winning transport or certification is established by this matrix.
