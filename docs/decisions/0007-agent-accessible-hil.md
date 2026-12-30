# ADR-007: Agent-accessible HIL runner and evidence model

Date: 2026-12-30

Status: Proposed; maintainer approval pending. No implementation authorized by this record.

## Context

[ADR-005](0005-experimental-infrastructure.md) accepts early agent-accessible HIL. Hardware is now ordered and a two-input Scarlett Solo is available, but a common control interface, recovery model and reproducible evidence format are undefined. The bench must support incremental automation without claiming manual hardware actions are autonomous.

## Proposed decision

Use a local development-PC runner with a CLI and versioned structured request/result contract. The same interface serves humans, agents and a later CI adapter. Connect target USB control/logs and one simultaneous multichannel capture stream to that PC; control a Pi source/coordinator through an established local SSH connection. Keep board-specific firmware profiles behind a common fixture/control interface.

Require stable device identity, an exclusive bench lease, bounded operations, explicit manual blockers, immutable raw artifacts and offline repeatable analysis. Separate capture validity from product pass/fail. Preserve failed and partial runs. Start with the Solo for two-node comparisons; support the UMC404HD if located through a separately calibrated capture profile.

The detailed proposal is in the [infrastructure design](../hil-infrastructure-design.md), with a [fixture/wiring plan](../hardware/hil-wiring-plan.md). Numerical gates, exact SDK/language/backend versions, operative licences and recovery hardware remain subject to review.

The [implementation plan](../hil-implementation-plan.md) specifies work packages, dependencies and staged evidence. Creating or committing that plan does not change this ADR's proposed status.

## Alternatives considered

| Alternative | Reason to defer |
|---|---|
| Put all control, capture, builds and analysis on the Pi | Couples test-source load to measurement operations and constrains the small host; can be reconsidered after resource measurements |
| Use interactive GUI-only tools | Difficult to replay, compose and inspect consistently across agents and humans |
| Require programmable power/reset before any experiment | Delays useful first measurements; instead disclose manual recovery and qualify it separately |
| Introduce a remote lab service immediately | Adds access/governance work before local operations and evidence quality are proven |
| Aggregate independent USB interfaces for more channels | Adds capture-clock alignment uncertainty; prefer one shared-clock multichannel interface |

## Consequences

The first bench will be partly automated. Hardware access and capture backend compatibility must be qualified on the actual host. The Solo's different input paths require calibration and may limit timing accuracy. Initial two-channel evidence cannot establish simultaneous four-node behavior. Local artifacts need an explicit retention/sharing location before long or unattended runs.

This decision concerns experimental infrastructure; it does not choose the product's coordination, transport or synchronization protocols, or adopt a software licence.

## Verification before acceptance and implementation

Review inventory/wiring assumptions and host ownership, agree to the proposed operation contract and validity gates, and select applicable licences before new tooling/firmware. Later verification must exercise fake-adapter failure cases, qualify real capture channels and calibration, and demonstrate single-node then two-node evidence with no unsupported accuracy or recovery claims. Record actual outcomes in the repository.
