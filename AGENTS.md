# Instructions for development agents

## Start here

Read [CONSTITUTION.md](CONSTITUTION.md), [LICENSING.md](LICENSING.md), [ROADMAP.md](ROADMAP.md) and relevant [decision records](docs/decisions/README.md) before proposing or implementing changes. Follow more specific repository instructions where present.

This is an early-stage project. Do not treat plans, candidate technologies or proposed licences as approved implementation specifications.

For the dedicated Ubuntu laptop or an overnight task, read the [Linux bootstrap guide](docs/development/linux-laptop-setup.md) and [overnight workflow](docs/development/overnight-agent-workflow.md) before acting. Verify the actual checkout, host, approved work order and applicable gates. Preserve a morning report with exact absolute worktree/evidence paths, including on failure. These guides do not adopt pending licences, approve ADR-007 or authorize unattended hardware operation. Delegate only when explicitly authorized; coordinator/worker/reviewer may be sequential roles.

## Working rules

For phone/Mac access through the Windows desktop to Ubuntu, follow the [remote setup guide](docs/development/windows-to-linux-remote-setup.md). Execute host changes only under a current setup request; distinguish Ubuntu checks from Windows/phone checks and preserve pending verification.

1. Preserve the project constitution: software freedom, cross-manufacturer interoperability, simple UX, hardware flexibility, multi-room and surround support, and local-first operation.
2. Check existing requirements and decisions before changing interfaces or architecture. Identify assumptions and unresolved requirements explicitly.
3. Use small reviewable changes. Write or update an ADR for material decisions; identify the rationale, alternatives, consequences and verification plan. Obtain human approval for significant architectural changes, licensing, security-sensitive decisions and hardware manufacturing releases.
4. Prefer machine-readable, versioned interface specifications and implementation-independent conformance tests. Never use first-party-only interfaces for standard functionality.
5. Provide measurable acceptance criteria and run applicable tests. Report actual results, failures and limitations; do not claim tests were run if they were not.
6. Keep builds, dependency versions, tooling, hardware generation inputs and verification procedures reproducible. Prefer commands usable by both humans and agents.
7. Build observability into systems, including structured logs, diagnostics, buffer/clock metrics and actionable errors. Treat user privacy and secrets appropriately.
8. Design for virtual multi-node simulation and hardware-in-the-loop testing. Document physical dependencies, instrumentation and manual verification that cannot yet be automated.
9. Respect licensing boundaries. No new implementation or protected complete-product design releases until applicable licences are approved. Preserve third-party notices and do not add proprietary mandatory platform services.
10. Keep documentation current with changes. Do not silently resolve major tradeoffs, invent compatibility claims or commit credentials. Record outstanding work and the next actionable step.

## Completion criteria

A change should include the relevant documentation or specification update, appropriate tests or a stated reason they cannot run, build/verification outcomes, and any new assumptions or decision proposals. Use the repository, not a particular conversation or agent's memory, as the source of truth.

## Experimental engineering

Use a common benchmark and documented test conditions to compare candidate implementations. Favor early hardware-in-the-loop experiments, repeatable automation and quantitative results. Reuse existing testing and impairment tools where useful. Treat performance targets as provisional until approved. Do not claim a platform or protocol meets a requirement without evidence.
