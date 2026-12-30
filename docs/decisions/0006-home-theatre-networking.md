# ADR-006: Home theatre networking

Status: Accepted design direction; implementation pending experiments

Home theatre and multi-room music are operating profiles of the same interoperable platform. Ordinary playback defaults to the existing home network; Ethernet, Wi-Fi and hybrid networks must be supported. Theatre shall accommodate an optional dedicated wireless link, with automatic provisioning rather than user-managed SSIDs. Network topology must not alter the public audio protocol or require duplicate radios in renderers.

Evaluate a Linux host plus ESP32-C5 dedicated audio-network coprocessor for a theatre hub. Compare a conventional second Wi-Fi interface with an intelligent transport coprocessor handling packetization, timing and scheduling. Measure RF latency, loss, sync, host link bandwidth, buffering and clock-domain behaviour before choosing. The C5 has one RF path and cannot operate on 2.4 and 5 GHz simultaneously; single-radio AP/STA shares a channel. The Pi Zero 2 W onboard radio supports 2.4 GHz; an independent second radio or wired uplink is needed for isolated 5 GHz audio. Do not require a second radio for ordinary music playback.
