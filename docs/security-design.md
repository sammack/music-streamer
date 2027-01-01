# Device and installation security proposal

Date: 2027-01-01. Status: Detailed hardening/threat-model proposal; no security implementation, audit or penetration test has been performed. [ADR-009](decisions/0009-private-network-playback-access.md) records accepted private-network playback policy and the direction to use established open-source IoT practices by default. Exact mechanisms remain pending. [ADR-008](decisions/0008-audio-streaming-experiments.md) remains proposed.

## Physical use and trust boundary

Treat the installation as a replacement for whole-home wiring/switching: designated private-network clients can use ordinary playback by default. Access to administration, credentials and code execution is a different boundary. Audible speaker media does not automatically require confidentiality; reducing media secrecy requirements does not remove the need to protect the device and surrounding network.

The principal engineering concern is that a reachable speaker/source/coordinator could become an entry point or foothold for unauthorized access. Scope the design around exposed interfaces, handled inputs, stored credentials, software provenance, update paths and privileges. Do not assume every device on the playback network supplies benign data, even when it is allowed to issue playback requests.

Open source supports inspection, patching, independent maintenance and reproducible build review. Local-first operation avoids a mandatory vendor-cloud control dependency. Neither property proves parser correctness, dependency safety or isolation in a shipped binary. Source availability and firmware provenance should be independently verifiable. Establish a vulnerability-reporting and maintenance process before releases; no support lifetime is promised here.

## Reference-driven baseline

Maintainer direction: default to established practices from maintained open-source IoT projects. Reuse upstream SDK/library implementations and documented hardening options where applicable; identify a concrete requirement and record a reviewed rationale for deviations. Do not create a bespoke security framework. This does not select ESPHome, Home Assistant or Zephyr as the product runtime or copy their complete authorization models.

| Reference | Relevant published practice | Application here |
|---|---|---|
| [ESPHome security best practices](https://esphome.io/guides/security_best_practices/) | Protect API/OTA access, disable unnecessary web services, review external components and maintain updates | Reference for ESP-class device/admin/update hardening and component provenance |
| [Home Assistant security guidance](https://www.home-assistant.io/docs/configuration/securing/) | Protect secrets, update software, limit administrative access and use deliberately secured remote access | Apply to administrative/source/coordinator hosts and optional remote access |
| [Zephyr security overview](https://docs.zephyrproject.org/latest/security/security-overview.html) | Secure design, reviewed code, reused components, static analysis, execution protection and vulnerability handling | Reference for embedded development/maintenance and supported platform protections |

The references do not all share our playback policy. ESPHome recommends encrypted native API/OTA access; Home Assistant uses authenticated accounts. We adopt relevant administrative, update, implementation and maintenance practices without claiming those projects endorse unauthenticated playback or treating their API encryption as a settled requirement for our audible media. Preserve ADR-009's explicit ordinary-playback/admin distinction. Where a proposed deviation affects a security guarantee, review and document it rather than silently disabling an upstream protection.

During implementation, pin supported dependency versions, check applicable upstream guidance/advisories, map exposed interfaces to the chosen controls, and record actual verification. Use ordinary review, static analysis and defensive robustness tests appropriate to the component. Do not describe our project as hardened, audited or certified merely because it cites these projects.

## Proposed controls and review questions

| Area | Proposed direction | Verification to define |
|---|---|---|
| Network surface | Expose only necessary playback/discovery services; no general-purpose shell or arbitrary-command API as a playback feature; no automatic WAN/router opening | Enumerate intended listeners and test reachability against the installation boundary |
| Playback versus administration | Distinct permissions and handlers for ownership, network settings, updates, debug and credentials | Playback operations cannot invoke administrative actions or read secrets |
| Input handling | Bounded lengths, frame/format validation, resource limits, timeouts and maintained parsing/codec libraries | Malformed/truncated/oversized input and excessive request load yield bounded failures; use standard defensive robustness testing |
| Source acquisition | Separate source fetching/decoding from renderer control; define supported URL schemes, destinations and credential scope | A playback URL cannot become arbitrary file access, credential disclosure or an unrestricted proxy to other services |
| Privilege and isolation | Least privilege and process/OS isolation where available; MCU protections and component boundaries qualified separately | Record actual enforceable boundaries; do not claim an RTOS task is an OS security sandbox |
| Credentials | Keep installation/provider/admin secrets out of playback responses and logs; use established storage mechanisms | Inspect interface/log behavior and reset/transfer lifecycle without publishing credentials |
| Updates and provenance | Authorized update installation, integrity verification, pinned dependencies, rollback/recovery policy and component inventory | Verify authorization/signatures through established implementations, rejection of invalid updates, interrupted update recovery and reproducible source/build identity |
| Network effects | No unrestricted forwarding/proxy service implied by a dual-interface hub; define ingress/egress needs for each role | Review actual routing and source-fetch policy; limit a compromised role's available privileges where technically possible |
| Availability | Bound queues/sessions/CPU/memory; define recovery and administrative diagnostics | Excess load or invalid input does not silently consume unlimited resources or grant broader privileges |

These are proposed implementation requirements, not evidence that the platform already provides them. Prioritize interface separation, input/resource validation, updates/dependency maintenance and secret handling before product exposure. Hardening needs to start with the first network implementation, not be postponed until a finished product; no large compliance programme or custom security protocol is implied.

NIST's IoT baseline separates logical-interface access, configuration, updates, device security and data protection; it addresses risks to the surrounding ecosystem as well as device data. Use it as a checklist source, not a certification claim. See the [NIST technical capability catalog](https://pages.nist.gov/IoT-Device-Cybersecurity-Requirement-Catalogs/technical/). Actual ESP32-C5 protection choices need platform-specific review against the installed SDK; see [Espressif's overview](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c5/security/security.html). Those sources do not establish conformance or runtime isolation for our firmware.

## Openness and owner control

No first-party-only control API, proprietary trust service or mandatory platform account. Independently manufactured compatible devices/controllers must be supported under the same public interfaces. Owner-authorized modified firmware, recovery and ownership transfer need an explicit design; authenticated updates must not silently become a vendor-only firmware lock. Secure boot, flash protection and debug/eFuse policy are separate hardware decisions. Do not burn fuses, lock debug or alter the bench during this discussion.

Ordinary local playback may be open under ADR-009 while administrative connections use stronger authentication/protection. The exact media authentication/encryption profile remains open; use supported established mechanisms rather than weakening a library configuration or inventing an authentication scheme. Coordinator messages need a reviewed authority/freshness policy consistent with open local playback. Group membership or coordinator selection must not confer administrative authority.

Remote agent access to the development laptop uses the separately authorized SSH/desktop arrangement. It is not a product playback API, and its broad development privileges must not be exported to speakers or ordinary LAN controllers. The HIL runner's flashing/power privileges remain separate from product playback permissions.

## Next design work

Map an interface/permission inventory and small threat model for renderer, source, coordinator and administrator roles to the reference baseline. Name supported installation-network boundaries and source-fetch rules. Select existing commissioning/update/admin mechanisms and review their lifecycle and library support; document deliberate departures from upstream practice. Add defensive functional/robustness tests once implementation scope/licences are approved. This work does not include cryptanalysis, custom cryptography, scanning unrelated devices or changing household network settings. Hardware pause and implementation gates remain in effect.
