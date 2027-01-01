# music-streamer

An open, interoperable, distributed audio platform: free and open-source software, public protocols, and a family of repairable, source-available reference hardware products.

The goal is to make whole-home audio and surround sound easy to use without locking listeners into one manufacturer, application, account, or cloud service. Independent developers and manufacturers should be able to build compatible products, including proprietary ones.

The platform is being developed from the ground up, using established operating systems, libraries and hardware where appropriate, with agentic engineering as a first-class design requirement.

**Status:** Project foundation. No production implementation or compatibility certification is available yet.

## Project documents

- [Project constitution](CONSTITUTION.md) — governing principles and priorities.
- [Licensing policy](LICENSING.md) — intended licensing boundaries; specific licences are pending.
- [Agent instructions](AGENTS.md) — how humans and agents work on this repository.
- [Linux laptop setup](docs/development/linux-laptop-setup.md) — bootstrap instructions for the dedicated MSI PS42 Ubuntu host and a fresh agent session.
- [Windows-to-Linux remote setup](docs/development/windows-to-linux-remote-setup.md) — agent-executable Ubuntu steps, LAN SSH and phone/Mac handoff through the Windows desktop.
- [Overnight agent workflow](docs/development/overnight-agent-workflow.md) — bounded tasks, approval gates, recovery and morning-report templates.
- [Product direction and roadmap](ROADMAP.md) — initial scope, architecture proposals and milestones.
- [Product requirements](docs/requirements.md) — initial accepted capabilities and targets.
- [Audio streaming design proposal](docs/audio-streaming-design.md) — coordinator-owned logical time, mixed renderer correction, and distinct buffered/live delivery protocols under review.
- [Streaming experiment matrix](docs/audio-streaming-experiments.md) — planned offline, virtual and later physical comparisons; no results or transport selection yet.
- [Device security proposal](docs/security-design.md) — protect devices/network access while preserving accepted private-network playback defaults in ADR-009.
- [HIL test bench](docs/hil-test-bench.md) — initial experiments and candidate equipment.
- [HIL infrastructure design](docs/hil-infrastructure-design.md) — proposed agent controls, measurement procedure and review decisions.
- [HIL implementation plan](docs/hil-implementation-plan.md) — milestones, dependencies, review gates and acceptance evidence.
- [First Windows C5 USB smoke test](docs/hil/results/2027-01-01-windows-c5-usb-smoke.md) — observed board identity and vendor-example bring-up, without DAC wiring or audio qualification.
- [Decision records](docs/decisions/README.md) — accepted decisions and pending choices.
- [Foundation review](docs/foundation-review.md) — import verification, outstanding decisions and the next priority.

## Licensing

The intended software and protocol ecosystem is open to commercial and non-commercial participation. Complete first-party product designs are intended to be source-available for personal building and modification, with commercial reproduction requiring permission. Independent compatible product designs are welcome.

The licensing policy documents intent, not an operative licence grant. Applicable licence texts and notices must be approved before releasing implementation files.
