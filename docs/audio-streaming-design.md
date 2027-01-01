# Audio streaming design proposal

Date: 2027-01-01. Status: Proposed for discussion; no product transport, wire format, clock algorithm, security mechanism or implementation licence is adopted. No streaming implementation or experiment has been run. Hardware work is paused until the maintainer can connect the DAC.

See proposed [ADR-008](decisions/0008-audio-streaming-experiments.md) and the [experiment matrix](audio-streaming-experiments.md). This is a semantic design and evaluation plan, not an interoperable binary protocol specification. Field widths, encoding, negotiation messages and conformance vectors require later review.

## Established constraints

The [constitution](../CONSTITUTION.md), [requirements](requirements.md), [ADR-004](decisions/0004-distributed-roles.md) and [ADR-006](decisions/0006-home-theatre-networking.md) establish open interoperability, independent source/rendering roles, local operation, small MCU renderers, arbitrary channel topology and music/theatre profiles. They do not adopt a transport or synchronization method. A full-featured device can operate independently; renderer-only devices may depend on another device's source/coordinator roles. No dedicated vendor server or cloud becomes mandatory through this proposal.

Initial source priority remains local files, then internet radio. Analogue/TV input motivates a bounded live profile later. A file source can read ahead; a live source cannot manufacture future samples. Both need a defined media timeline. Source decoding, transport, scheduling, rendering and control are separate responsibilities even when co-located.

The product's latency and inter-speaker targets remain hypotheses. A common numerical test condition is not an approved acceptance threshold. The USB [C5 smoke test](hil/results/2027-01-01-windows-c5-usb-smoke.md) establishes neither streaming nor audio output.

## Discussion direction and approval status

The maintainer's discussion establishes the design intent that an active playback group has a coordinator. The preferred proposal developed here is a coordinator-owned logical timeline followed by every renderer, with renderer-specific drift correction. Buffered music and live TV are being considered as distinct media-delivery protocols. These refinements are recorded for review; exact clock/protocol mechanisms, compatibility profiles and changes to accepted ADR wording remain unapproved. [ADR-008](decisions/0008-audio-streaming-experiments.md) remains proposed.

## Two contracts with different purposes

| Contract | Purpose | Current recommendation and limits |
|---|---|---|
| HIL experimental stream | Make source/receiver behavior observable and repeatable | Retain the existing proposed TCP-unicast, 48 kHz stereo S16LE baseline, bounded frames/queues and independent output clocks in W17-W19; G5 and implementation gates remain pending |
| Eventual platform media protocols | Independent implementations route and render negotiated audio with defined playback/failure behavior | Evaluate distinct buffered-music and live-audio delivery contracts against shared timing/control semantics; no wire protocol selected |

Do not rename the HIL header as a production protocol, or add synchronization to the unsynchronized baseline without a separately identified experiment. Changes to the HIL framing still belong in its own versioned specification and review. This proposal does not expand W17/W18 into product implementation.

## Distinct buffered-music and live-audio protocols

The proposal allows genuinely different media wire protocols, each with its own framing, pacing, delivery/recovery rules and capability identifier. A common platform does not require identical media packets. Shared timing, discovery, capability and group-control semantics provide the common contract; exact shared interfaces remain to specify.

| Concern | Buffered music proposal | Live TV/audio proposal |
|---|---|---|
| Primary delivery goal | Complete continuous audio delivered ahead of playback | Useful audio delivered before short presentation deadlines |
| Buffering | Generous bounded read-ahead; latency is less important, while controls still need defined behavior | Small bounded jitter buffer chosen against measured variation and the complete latency budget |
| Reliability | Recover missing data while the remaining lead time permits | Late material may be discarded/concealed; retransmission is useful only if it can meet the deadline |
| Transport hypothesis | Reliable streaming is a candidate; HIL TCP is not a product selection | Paced UDP datagrams are the leading discussion candidate, with RTP/other established framing still to evaluate |
| Network | Existing home LAN by default | Optional dedicated Wi-Fi link; qualify Ethernet/home Wi-Fi operation where requirements can be met |
| Timing | Follow the shared playback timeline and bound long-term drift | Follow the same timing semantics with tighter delivery/output budgets |

A small receive buffer and UDP do not alone guarantee low source-to-output latency: packetization, acquisition/HDMI extraction, decoding, DSP, scheduling and DAC delay consume the budget too. Dedicated Wi-Fi can reduce competing traffic; its actual delay/loss envelope still needs measurement. Loss handling, congestion/pacing and bounded recovery remain requirements.

Delivery protocol and listening-topology timing profile are separate capabilities. A stereo pair playing buffered music can need tight relative timing despite generous transport latency. Separate rooms playing a live source still need that source's live-delivery behavior. Source brand or service does not determine synchronization tolerance; commercial-source access remains a separate integration concern.

Advertise protocol/version, format/resource limits and timing capability explicitly; supporting one media protocol does not imply support for the other. Never silently fall back to a mode that misses the requested latency/timing contract. Switching delivery modes requires a reviewed flush/re-prime/anchor transition shared by the group, not an unannounced per-node buffer-size change.

Dedicated Wi-Fi is a topology option, not the reason to change the protocol. Within a selected protocol, wire behavior remains public and independent of ordinary versus dedicated network placement. ADR-006 currently says music/theatre are platform profiles and topology must not alter the public audio protocol. Distinct public delivery protocols based on delivery requirements need explicit review of that wording; this document does not silently supersede ADR-006 or require a second radio.

## Proposed data path

```mermaid
flowchart LR
    Source[Source acquisition and decode] --> Timeline[Media timeline and channel representation]
    Timeline --> Sender[Bounded packetizer and sender]
    Sender --> Link[Buffered or live media protocol]
    Link --> Queue[Validated receive and bounded render queue]
    Queue --> Renderer[Clock mapping and scheduled render]
    Renderer --> Output[I2S and DAC pipeline]
    Control[Session control and capabilities] -.-> Timeline
    Control -.-> Renderer
    Clock[Clock relationship service] -.-> Renderer
```

The diagram shows shared logical responsibilities, not a requirement that the two media protocols share packet layouts or identical buffering code. The clock service is a logical interface; this does not mandate PTP, NTP, a particular election scheme or a dedicated physical server. The initial HIL baseline intentionally omits adaptive synchronized rendering. Discovery, group ownership, source failover and authorization need separate interfaces; this document records their streaming consequences rather than inventing those protocols.

## Samples, channels and representations

Use **audio frame** to mean one sample for every channel of a representation at one sample position. A **block** carries consecutive audio frames. A transport message/packet is distinct from an audio frame; a TCP read is not a block boundary.

Propose a negotiated descriptor with sample rate, sample representation, byte order, channel count, interleaving and ordered semantic channel IDs. State container width separately from valid precision, signedness, full-scale convention and any conversion/rounding. Do not infer left/right from transport arrival order or infer surround speaker roles from an integer channel count. Preserve the channel map through routing and tests.

The HIL starting representation is interleaved signed 16-bit little-endian stereo at 48 kHz. Product support for packed 24-bit, wider containers, other rates or compression remains open. A transport adapter for an existing standard must follow that standard's payload format; the HIL representation does not redefine it. Record any conversion, resampling or dither and test it separately. Bit-exact claims apply only to stages that promise unchanged samples; synchronized resampling requires different fidelity evidence.

Bandwidth arithmetic for uncompressed payload, excluding all headers, encryption, retransmissions and link overhead:

| Profile | Payload bytes/second | Payload Mbit/second |
|---|---:|---:|
| 48 kHz, stereo, 16-bit packed | 192,000 | 1.536 |
| 48 kHz, stereo, 24-bit packed | 288,000 | 2.304 |
| 48 kHz, 8 channels, 24-bit packed | 1,152,000 | 9.216 |
| 96 kHz, 8 channels, 24-bit packed | 2,304,000 | 18.432 |

These are planning calculations, not measured network capacity. Unicast fan-out multiplies sender payload by recipients; sending only a node's assigned channels changes that calculation. Multicast, channel-subset delivery and compressed formats require separate resource/network comparisons. No MCU is required to accept a profile beyond advertised/validated limits.

## Identity and logical block metadata

Proposed semantic information; each delivery protocol needs an explicit mapping to it. This table does not require a shared binary header or fix widths/layout:

| Information | Intended meaning |
|---|---|
| Contract version and bounded header/payload lengths | Parse unambiguously; reject unsupported major versions and invalid sizes before allocation/use |
| Programme/timeline identity | Relate channel representations belonging to one playback programme |
| Stream identity and representation revision | Identify a selected channel/format representation, independently of its socket |
| Timeline epoch | Distinguish discontinuities, seek/reformat/restart and stale queued material |
| Block sequence | Diagnose missing/duplicate/reordered blocks; does not replace sample position |
| First audio-frame position and frame count | Locate the exact consecutive range in that representation's epoch; byte length must agree with the descriptor |
| Timing reference, when scheduled playback is used | Reference a named clock domain and an approved frame-position/time mapping; never interpret an unqualified sender timestamp as receiver time |

Separate socket/session lifetime from programme lifetime. Reconnection cannot authorize replay of stale queued audio. Counter wrap, duplicate windows, maximum lengths, descriptor transitions and exact validation rules must be specified with test vectors before implementation. Integrity/authenticity uses reviewed existing mechanisms selected through security review; sequence/epoch labels alone provide no authentication.

## Playback timeline and clock relationship

### Coordinator-owned logical reference

Propose one active coordinator and one explicitly named logical time reference per synchronized group/epoch. This is a role on a participating device, not a mandatory dedicated server. A full-featured standalone device can coordinate its own playback. Authority, election, split-brain prevention and handover remain to specify; conflicting coordinators must not silently drive the same playback epoch.

Use monotonic group time with a declared origin/rate relationship, rather than requiring UTC, internet NTP, GPS or an RTC chip. Local timers need a mapping to group time; changing the host's wall clock is not itself required. PTP, software time exchange and other established mechanisms are candidates to evaluate against measured uncertainty and available timestamp support.

Every renderer follows that logical reference, including a coordinator that also renders. No renderer's physical DAC oscillator is automatically privileged as the group's reference. A coordinator-DAC-led model remains an alternative to compare, not the selected default in this proposal. A non-rendering coordinator still supplies a logical media schedule without pretending it has a DAC sample counter.

For scheduled playback, propose an anchor consisting of epoch, a reference frame position, its nominal sample rate and intended presentation time in a named clock domain. Renderers map that domain to their own monotonic/output clocks and account for measured local render/DSP/DAC delay. Representations at the same rate share frame positions; representations at different rates need an explicit mapping, not equal integer indices by assumption.

Keep three clocks distinct: source sample timeline, coordination/reference time and actual renderer sample clock. Timestamp precision is not clock accuracy. Equal start commands, equal packet arrival times and equal buffer occupancy do not prove aligned analogue output. Clock offset, rate drift and mapping uncertainty must be observable independently.

| Relationship to track | Purpose | Evidence required |
|---|---|---|
| Local monotonic timer to group reference | Agree on group time within declared uncertainty | Offset/rate estimates, timestamp boundaries, delay variation and clock-loss state |
| Source media position to actual output at group time | Keep the right audio position reaching the output at its scheduled time | Source-position mapping, bounded drift and calibrated render/resampling/DSP/DAC delay |

Correct system-time estimates alone do not establish the second relationship. Count output progression at a defined boundary and account for its delay; bytes received, queued samples and DMA completion notifications cannot be relabelled analogue presentation measurements without qualification.

Ordinary multi-room music does not inherently require coincident DAC sample edges. Specify tolerated playback-position offset and long-term drift for each listening topology. Acoustic propagation can exceed a sample period, but does not remove accumulating electronic drift or the need for tighter stereo/surround evaluation. A hypothetical 20 ppm relative playback-rate error accumulates 1.2 ms per minute and 72 ms per hour; these are arithmetic examples, not measured C5 oscillator specifications. Generous buffering does not stop that divergence.

### Mixed renderer correction methods

Permit physical output-clock trimming and adaptive resampling behind the same timing/fidelity contract. Clock trimming adjusts the physical output rate and can preserve the PCM sample values at that stage. Adaptive resampling maps the source timeline into a locally running output clock. The algorithms, correction bounds and actual hardware support remain unselected.

Different speakers using different methods need not conflict: each controls its own output against the same reference. Compatibility requires tested output-timing and fidelity limits, smooth corrections, accounted processing/filter delay and appropriate channel response for the listening profile. It does not imply identical output sample words. ASRC filtering and rate-dependent delay are documented in the [Analog Devices ASRC description](https://www.analog.com/media/en/technical-documentation/data-sheets/adau1452.pdf#page=65); adaptive resampling for differing device/graph clocks is also described by [PipeWire](https://docs.pipewire.org/page_man_pipewire-props_7.html). These references establish the mechanisms, not our implementation's quality.

A resampling renderer reports effective source-media position, including fractional position where needed; its output-frame counter alone is not the source counter. Within one node, multiple independent controllers must not fight over clock/rate actuators. Combined correction needs an explicitly reviewed control strategy. Do not chase individual packet-arrival jitter with output-rate changes.

For live input, specify how the independently clocked capture/HDMI source maps into the group timeline. Resampling incoming audio into that timeline and relating the timeline to the source clock are alternatives requiring review. A live source's sample clock does not silently replace the coordinator's logical authority.

Compare free-running playback first, scheduled starts second, then a separately reviewed correction strategy. Candidate correction approaches include adjustable output rate or resampling; exact hardware support, fidelity, stability and correction bounds need evidence. Do not silently drop/duplicate frames or jump the sample clock to conceal drift. Define loss-of-clock behavior before enabling correction.

Measure relative output with the shared-clock calibrated capture path. Absolute source-to-output latency needs an observed reference tied to the defined source event, not a host command timestamp. Surround assessment includes alignment after channel-specific processing and a full input/decode/DSP/output/lip-sync budget. Virtual timing accuracy does not establish RF, DAC or acoustic accuracy.

The useful proposed guarantee is conditional: while reference-time uncertainty, media-position error, output-delay knowledge and buffer readiness satisfy the selected profile, render the scheduled media position within that profile's output-timing/fidelity limits. Reference loss, insufficient data or stale calibration must become an explicit degraded/rejoin/stop state. Smooth mapping updates and coordinator handover must preserve continuity or declare a discontinuity. No unconditional always-synchronized claim is justified by this design.

## Bounded buffering and session behavior

Express every queue limit in audio frames, bytes and milliseconds, including source, transport/socket, receiver, DMA and output pipeline where observable. Reject unsupported resource budgets before playback. At 48 kHz stereo S16LE, 100 ms of payload is 19,200 bytes; this excludes socket/DMA/SDK overhead.

Proposed states are idle, preparing, primed, scheduled/playing, draining/stopped and fault/rejoin. These are discussion labels, not an adopted control protocol. Start requires an agreed descriptor/epoch, compatible resources and adequate priming. A coordinated start must have a policy for members that are not ready; it must not silently redefine the timeline for already-playing members.

| Event | Proposed contract to evaluate |
|---|---|
| Late data | Decide against its presentation deadline; count late frames and distinguish them from data never received |
| Loss/underrun | Apply an explicit bounded output policy, initially silence/mute as a test baseline; record inserted/concealed frames and gaps |
| Buffer full or slow receiver | Bound per-recipient queues; apply declared stall/drop/disconnect/rejoin policy without unbounded group-wide backpressure |
| Seek/reformat/source discontinuity | Establish a new timeline epoch and descriptor where necessary; stale buffers cannot cross it |
| Pause/resume | Specify whether the media timeline freezes or a new playback anchor is established; do not leave this to socket behavior |
| Source disconnect/reconnect | Stop after a bounded policy interval; reconcile session/epoch and re-prime; never replay obsolete live audio accidentally |
| Late group join/leave | Join a defined future media position/anchor or reject; preserve other members' timeline unless explicitly rescheduled |
| Clock relationship lost | Report uncertainty and apply declared holdover/rejoin/stop policy; no unlimited claim of synchronized playback |

A TCP receiver cannot skip arbitrary bytes to discard old application blocks safely. Stale delivery/recovery needs reviewed framing and a bounded reset/reconnect strategy. Stop/flush acknowledgements must identify the affected epoch/position; they are not proof of when the DAC physically stopped. Gapless file transitions and live recovery can require different policies; evaluate them as profiles.

## Transport candidates and standards as references

These are design hypotheses and comparison costs, not performance conclusions:

| Candidate | What it helps establish | Questions to measure/resolve |
|---|---|---|
| Length-framed TCP unicast | Simple reliable-delivery baseline with existing MCU tooling | Ordered delivery can wait behind missing bytes; measure stale delivery, bounded recovery, per-recipient queues and fan-out rather than assuming theatre suitability |
| UDP with explicit media framing | Per-datagram deadlines and visibility of gaps/reordering | Application pacing/congestion response, loss policy, MTU limits, session control and established security integration are required |
| RTP/RTCP family | Existing media sequence/timestamp/reporting conventions and an interoperability comparator | Exact payload/profile, session negotiation, reference clocks, security and renderer footprint; RTP timestamps alone do not establish common-clock output |
| QUIC with DATAGRAM support | Unreliable application datagrams within an established transport | Measure library availability, memory/CPU, connection setup and pacing on actual targets; do not presume ESP32-C5 suitability |

TCP supplies an ordered reliable byte stream, rather than application message boundaries. See [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293). UDP applications must address congestion and datagram sizing; a home LAN is not permission for unbounded send rates. See [RFC 8085](https://datatracker.ietf.org/doc/html/rfc8085). QUIC DATAGRAM provides unreliable datagram delivery and remains congestion controlled. See [RFC 9221](https://datatracker.ietf.org/doc/html/rfc9221).

RTP defines media sequence/timestamp and RTCP reporting conventions; its scope does not guarantee timely delivery or resource reservation. See [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550). RTP clock-source signalling distinguishes reference and media clocks; it is useful prior art for explicitly naming clock relationships. See [RFC 7273](https://www.rfc-editor.org/rfc/rfc7273). Consult current updates/errata when choosing a specific profile; citing these references is not an implementation or conformance claim.

Packet/block duration, MTU budget and security overhead are experiment inputs. At the initial PCM profile, 240 frames span 5 ms and carry 960 payload bytes. The same duration for eight packed 24-bit channels carries 5,760 bytes; it cannot simply inherit a small stereo datagram layout. Propose an explicit application datagram-size cap, derive whole-frame chunk sizes and qualify actual path MTU. Do not rely on IP fragmentation or assume a TCP segment/read matches one media block.

Accepted [ADR-009](decisions/0009-private-network-playback-access.md) allows ordinary playback control by default on the designated private installation network, while separating administration. It does not require per-controller enrollment or universal media confidentiality. A coordinator's playback authority does not grant administrative/code-execution authority. Exact media integrity/replay, administrative authentication and optional confidentiality mechanisms still require a reviewed design using established libraries.

The [security proposal](security-design.md) addresses device compromise/network footholds independently of audible-content secrecy. No custom cryptography, new authentication scheme or cryptanalytic research is part of these experiments. A successful isolated plaintext bench stream is not deployable product security evidence or permission to expose administrative operations.

## Decisions required before a normative specification

1. Define music/live/theatre profile boundaries and approved measurement/acceptance conditions.
2. Select required sample formats/channel maps, conversions and capability/resource negotiation semantics.
3. Review the coordinator-owned logical reference proposal, bounded mapping uncertainty and source/group authority/failover behavior; qualify mixed correction methods.
4. Specify loss, late data, pause/seek, transition, backpressure and clock-loss policies.
5. Review distinct buffered/live media protocols, their shared timing/control contract, ADR-006 clarification and exact first framing experiments; preserve the HIL baseline unchanged as a comparator.
6. Select established security integration and approve actual per-area implementation licences before new code.

Recommended next step is review of the logical contract and the offline experiment definitions. Implementation remains gated; the [experiment matrix](audio-streaming-experiments.md) states which later work needs hardware. Any accepted selection needs an updated ADR with maintainer/date/revision and supporting evidence. Hardware pause remains in effect.
