# ADR-001: Openness and proprietary components

Date: 2026-12-29  
Status: Accepted

## Context

Software freedom is the project's highest priority. Requiring fully open silicon and firmware would unnecessarily constrain hardware availability and performance.

## Decision

All project-developed platform software, firmware, protocols and tooling will be free and open under appropriate licences. Proprietary commercially available hardware, associated firmware and drivers are permitted. Prefer open components where practical. Proprietary components must not become a means of controlling the interoperable ecosystem.

See [ADR-003](0003-reference-hardware-licensing.md) for the subsequently agreed, deliberate licensing exception for complete first-party hardware product designs.

## Consequences

Hardware and software selection must document proprietary dependencies, distribution restrictions and alternatives. Open alternatives are preferred but not mandatory. Actual licence choices remain pending.
