# Project constitution

Version: 0.2  
Status: Accepted project direction  
Date: 2026-12-29

## Mission

Create an open standard for distributed audio and a complete free and open-source reference software implementation. Enable ordinary listeners to enjoy whole-home music and surround sound using products from different manufacturers. Build the platform and its engineering workflow with human and agentic development in mind from the beginning.

Our business should succeed because we make good products, not because users cannot leave our ecosystem.

## 1. Software freedom and openness come first

- All project-developed platform software, firmware, official applications and development tooling shall be free and open source.
- Protocol specifications, standard interfaces and their conformance requirements shall be public, documented, versioned and independently implementable.
- Users shall be able to inspect, modify, build and redistribute software under its applicable free and open-source licences.
- Commercial proprietary silicon, components, associated firmware and drivers are acceptable. Prefer open alternatives where technically and economically practical. Proprietary components may enable the platform but must not control the ecosystem.
- Complete first-party physical product designs are a deliberate exception: publish their design sources for personal building, inspection, repair and modification; reserve commercial reproduction for separately authorized parties. These are source-available designs, not unrestricted open-source hardware.
- The project shall not require any particular AI provider or agent to develop or maintain it.

## 2. Interoperability, not manufacturer lock-in

- Independent third parties may create and sell compatible hardware and software, including closed-source products.
- Products claiming compatibility shall interoperate with other compliant implementations for the standard capabilities they share, regardless of manufacturer.
- First-party products and controllers shall use the same public interfaces as independent implementations; no privileged private API shall be required for ordinary standardized functionality.
- Proprietary value-added features are welcome, provided they do not prevent standardized functionality from working across manufacturers.
- Compatibility must be evaluated through documented, objective conformance criteria, with an accessible test suite and an eventual compatibility-mark policy.
- The reference implementation must be replaceable. The protocol is a specification in its own right, not merely a description of our code.

## 3. User experience is the next priority

Software freedom and interoperability must not mean a compromised user experience. Ordinary users should be able to power on a device, connect it to a network, assign it to a room and play music without expertise in networking, Linux or audio engineering. Standard playback, grouping, control, and recovery should be straightforward. Advanced configuration should be optional.

## 4. Local-first ownership and longevity

- No mandatory vendor account, subscription, cloud service or first-party controller for ordinary local functionality.
- Users should retain control of their devices, configuration and local music libraries.
- Optional internet sources and integrations are permitted; their availability must not determine the viability of the core platform.
- Prefer maintainable, repairable designs, replaceable components where practical, documented upgrade paths and reliable operation beyond the life of a particular vendor or service.

## 5. Hardware flexibility and audio integrity

Sound quality is principally a hardware-design choice. The platform must support a range of products from affordable speakers to high-end systems, allowing manufacturers to differentiate hardware, acoustics, DSP and industrial design.

Software must preserve audio integrity and avoid unnecessary quality loss. The architecture must support synchronized multi-room music and surround sound without hardcoding stereo, a particular speaker topology or a particular manufacturer's device. Surround support is an architectural requirement even if it is delivered after the initial music release.

## 6. Extensibility and commercial sustainability

Independent implementations, integration libraries, third-party controllers and compatible products are encouraged. Commercial manufacture and sale of independently designed interoperable products must remain possible.

The project may sell finished devices, kits, accessories, commercial reference-design licences and optional services. Protection of first-party full product designs shall not extend to the open software and protocols or be used to restrict independent compatible designs. See [licensing policy](LICENSING.md).

## 7. Agent-native engineering

- Treat the repository as the durable source of engineering truth. Record requirements, design intent, decisions, interfaces, verification results and unresolved questions alongside implementation.
- Prefer clear modular boundaries, machine-readable specifications and reproducible tooling. Document the reasons for architectural choices.
- Design for simulation, automated tests, structured observability and hardware-in-the-loop verification.
- Require measurable acceptance criteria; test claims against evidence rather than assumptions.
- Prefer the simplest architecture that meets requirements. Use first-principles engineering and comparative experiments to select designs; established standards are references and benchmarks, not mandatory architectural constraints. Reuse reviewed security primitives and commodity infrastructure where appropriate.
- Humans and agents may contribute on equal technical terms. Human maintainers retain approval of significant product or architectural changes, licensing, security-sensitive decisions and hardware manufacturing releases.

## Governance

This constitution records the agreed direction, not a claim that features are implemented. Supporting decisions live in [the decision log](docs/decisions/README.md). Material changes to these principles require explicit maintainer approval and a recorded rationale. Detailed technology choices and acceptance thresholds remain to be decided.
