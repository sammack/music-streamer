# ADR-008: Shared playback timeline and distinct media-delivery experiments

Date: 2027-01-01.

Status: Proposed; maintainer approval pending. Permission to draft this record is not acceptance of its recommendations or permission to implement them.

## Context

The first C5 has passed a vendor USB-only smoke test. DAC wiring and physical audio work are paused while the maintainer is away. The platform still needs a streaming design supporting MCU renderers, multi-room playback and surround without accidentally standardizing the first HIL transport. The existing HIL plan proposes a deliberately unsynchronized TCP baseline; its implementation and traffic gates remain open.

The maintainer wants a coordinator whenever a group plays. Discussion favors every renderer following a shared logical reference rather than automatically following the coordinator's DAC oscillator. It also distinguishes generously buffered music from live TV sufficiently to consider separate public media protocols. Those mechanisms remain proposals, and the accepted ADR-006 wording needs review before amendment.

## Proposed decision

Review the [logical streaming contract](../audio-streaming-design.md): one coordinator-owned monotonic logical timeline per synchronized group/epoch, followed by all renderers including a rendering coordinator. Do not require UTC or a physical DAC reference. Separate local-timer synchronization from actual output-media-position control. Define bounded playback offset/drift and profile-dependent fidelity rather than requiring coincident DAC sample edges for ordinary multi-room playback.

Allow clock trimming and adaptive resampling on different renderers behind the same timing/fidelity contract, conditional on smooth correction, source-position reporting and accounted processing/output delay. Verify mixed methods rather than assuming equivalent analogue output. Live-input clock mapping, reference uncertainty and coordinator handover require explicit policies.

Evaluate distinct buffered-music and live-audio protocols, with their own framing/pacing/recovery and capability identifiers, sharing public timing/control semantics. Reliable read-ahead is a buffered candidate; paced UDP with small bounded jitter buffers is a live candidate. Neither is an adopted wire protocol. Dedicated Wi-Fi is an optional topology, not a guarantee or a protocol selector. Review the relationship to ADR-006 explicitly. Use the [experiment matrix](../audio-streaming-experiments.md) to compare implementations with reproducible evidence.

Preserve the HIL TCP/S16LE baseline as an experimental comparator. Consider TCP, UDP/RTP-family and optionally QUIC DATAGRAM adapters without selecting a product transport. Begin with offline definitions and virtual cases; add physical output/capture evidence only after the corresponding approvals, licensing and fixture qualification. Keep security integration with established libraries in a separate reviewed design; invent no cryptographic protocol.

## Alternatives and consequences

| Alternative | Reason to defer |
|---|---|
| Adopt the HIL stream as the product protocol now | Its diagnostic framing and free-running clocks do not settle product interoperability or playback behavior |
| Pick UDP or TCP from nominal latency/reliability descriptions | Transport descriptions do not establish actual output timing, memory limits or recovery behavior |
| Wait for DAC wiring before any design work | Logical contracts and virtual experiment definitions can be reviewed now without physical accuracy claims |
| Adopt a complete existing stack without comparison | Its footprint, interoperability scope and fit to the project's requirements need evidence; standards remain useful comparators |
| Automatically make the coordinator's DAC the reference | Valid alternative, but couples reference selection to rendering hardware; logical time allows non-rendering coordinators and uniform followers |
| Require one media wire protocol with only different buffer sizes | Buffered completeness and live deadlines can justify distinct framing/recovery contracts; a shared timeline does not require identical packets |

This adds proposed reviewable semantics and experiments, not a second approved implementation backlog. Exact encoding, mandatory profiles, loss/gapless/group policies, clock-sync algorithm, correction implementations, live-input relationship, security, operative licences and numerical acceptance thresholds remain unresolved. No unconditional always-synchronized guarantee is asserted: timing uncertainty, output-delay qualification and buffer readiness bound any claim. A simulator cannot establish DAC/RF/analogue accuracy. Hardware work stays paused; no active firmware, network or host changes are required by this record.

## Verification before acceptance

Review terminology/timelines against requirements/ADR-004/ADR-006, check channel/resource/drift arithmetic, define expected outcomes for logical-reference, mixed-correction, handover and media-protocol transition cases, and name implementation/licensing dependencies. Explicitly resolve the proposed clarification of ADR-006 before claiming multiple media protocols are accepted. Record maintainer identity, date, approved revision and conditions before changing this ADR's status. Later technology selections require measured results and their own explicit decision updates.
