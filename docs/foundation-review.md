# Foundation import and review

Date: 2026-12-30  
Status: Documentation baseline reviewed; no product implementation or hardware validation performed.

## Provenance and scope

Imported all 14 Markdown files from `music-streamer-foundation-v0.2.zip` into the repository, retaining their directory structure. The foundation README replaces the initial one-line repository README. No unrelated files were present or removed.

Read the constitution, licensing policy, agent instructions, roadmap, requirements, bench plan and all six decision records. Review corrections repair the decision-log table and make the ADR-001 reference to ADR-003 clickable. This review and the roadmap next-work clarification record the maintainer's immediate HIL design priority without adopting a technology or changing an accepted decision.

## Verification

- Passed checks across 15 Markdown documents: all 34 relative Markdown link targets exist with exact filename casing suitable for GitHub.
- All seven Markdown tables have contiguous headers and rows with consistent column counts.
- Staged Git whitespace checks passed with Markdown's intentional two-space hard breaks allowed; all seven trailing-space lines were verified as such breaks. The changes contain documentation only. Git also reports its configured LF-to-CRLF working-copy conversion.
- The five external manufacturer reference pages in the bench plan were accessible during review. Link availability is not hardware validation or confirmation that a candidate meets platform requirements.
- No software builds, playback tests, timing measurements, flashing or hardware experiments were run: the repository contains documentation only.

## Accepted direction and experimental proposals

The [constitution](../CONSTITUTION.md) and [decision log](decisions/README.md) govern accepted direction: open software and public interoperable protocols, local-first operation, multi-room and surround support, distributed roles, source-available complete first-party hardware designs, and early agent-accessible HIL. Decision statuses retain their original qualifications, including acceptance in principle and pending implementation or licences.

The [licence candidates](../LICENSING.md), [architecture proposals](../ROADMAP.md), [performance hypotheses](requirements.md) and [bench BOM and experiments](hil-test-bench.md) remain proposals. There is no operative licence grant, implemented protocol, conformance certification or measured performance claim in this baseline.

## Outstanding decisions

| Area | Still to resolve |
|---|---|
| Licensing and contributions | Actual per-component licences and notices, contribution terms, protocol implementation rights, complete-product design boundaries and commercial terms; required review and maintainer approval remain pending. |
| Governance and compatibility | Protocol governance, capability profiles, objective conformance criteria and compatibility-mark policy. |
| Architecture and technology | Coordination, failover, ownership, capability negotiation, transport, synchronization, toolchains and hardware selections. |
| Requirements and evidence | Measurement boundaries, latency budgets, timing thresholds, network conditions, run durations, recovery criteria, security and onboarding requirements. Numerical targets remain hypotheses. |
| HIL inventory | Exact owned Behringer interface model and simultaneous capture capabilities, development-board variants, DAC breakout wiring, power/reset access, host and network equipment. |
| HIL operation | Agent-facing control and observation interface, bench access and recovery, reproducible environments, clock/reference calibration, experiment definitions and result/artifact format. |

## Next actionable work

Design the agent-accessible HIL infrastructure as a reviewable proposal. Start by confirming the available physical inventory and capture interface, then specify how an agent reserves the bench, builds and flashes experimental firmware, resets and observes nodes, configures network conditions, captures calibrated simultaneous outputs and records reproducible results. Identify physical steps requiring a person and the evidence needed to approve the first experiment.

Keep infrastructure design separate from product implementation. Submit significant architecture, licensing and hardware-release decisions for maintainer approval under [AGENTS.md](../AGENTS.md); do not infer approval from the proposed BOM or roadmap.
