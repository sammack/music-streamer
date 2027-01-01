# ADR-009: Private-network playback access and administrative separation

Date: 2027-01-01.

Status: Accepted product direction; implementation and detailed security mechanisms pending.

Approval basis: the maintainer proposed allowing playback control by default on a private network, explicitly agreed to the distinction between everyday use and changing the installation, and directed use of other open-source IoT projects' best practices by default. This record summarizes that conversation approval; it does not claim approval of an unreviewed authentication protocol or the proposed detailed hardening design.

## Context

The product replaces whole-home audio wiring and physical switches. Ordinary loudspeaker audio is deliberately audible in the space; confidentiality is not the primary requirement for that use. The owner controls access to the installation. Open software and public protocols should let compatible controllers provide everyday operation without a first-party account or per-controller enrollment ceremony.

Comparable published behavior: Sonos documents same-Wi-Fi guest playback/volume/grouping access enabled by default, excluding administration. Spotify Jam uses shared sessions with same-Wi-Fi invitations and host-controlled participation. These are UX precedents, not dependencies or claims about their internal security implementations. See [Sonos settings](https://support.sonos.com/en-us/article/adjust-connection-security-settings) and [Spotify Jam](https://support.spotify.com/uk/article/jam/).

## Decision

- By default, clients on the installation's designated trusted private network may discover and control ordinary playback without a platform account or individual controller enrollment.
- Ordinary operations include play/pause, queue changes, source selection, volume and everyday grouping, subject to available capabilities and configured limits.
- Ownership, credentials, firmware installation, network configuration and administrative policy changes require additional authority. Permission to control playback does not grant those powers.
- The installation network is selected/configured as part of setup; a private IP address alone is not sufficient evidence of membership. Guest/public/remote networks do not automatically inherit installation privileges.
- Owners may choose restricted playback access for shared/public deployments. The normal home default remains straightforward local use.
- Default device hardening and security maintenance to applicable established open-source IoT practice; reuse supported implementations and document justified deviations. Reference projects do not become mandatory runtime dependencies or override this playback-access policy.
- Ordinary audible media is not assumed confidential merely because it travels as packets. A universal media-encryption requirement is not adopted. Administrative credentials, private configuration and any sensitive source material still need suitable protection.

This policy concerns platform control, not access requirements imposed by a selected external source service. Neither an optional security profile nor a source integration may create a mandatory vendor cloud for ordinary local operation.

## Consequences and open mechanisms

Separate public playback APIs from administrative/debug/update interfaces. A group coordinator is a playback role, not automatically an installation administrator. Exact coordinator authorization, ownership enrollment/recovery, network-boundary enforcement, media integrity/replay handling, encryption profiles and administrative authentication remain to specify with established libraries/protocols. Permission to use the LAN API does not make its input safe to parse.

The proposed [device security work](../security-design.md) addresses devices as possible entry points or footholds on the network. Open-source visibility is valuable but is not evidence that a particular build is secure. This ADR does not mark any implementation secure, resolve implementation licences or authorize changing device security settings.

## Verification required before implementation claims

Define tests for allowed local playback, denied administration through playback APIs, denied access from outside the configured installation boundary, policy changes, third-party controller compatibility and separation of coordinator/admin authority. Review exact enrollment/update/transport mechanisms separately. Hardware work remains paused; no services, credentials or firmware are changed by this record.
