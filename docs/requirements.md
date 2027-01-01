# Initial product requirements

Status: Planning baseline. Product principles, source priorities and the private-network access direction in ADR-009 are accepted; remaining detailed playback behavior, security mechanisms and numerical thresholds are proposals pending verification and approval.

## Sources

| Source | Priority |
|---|---|
| Local files / NAS | Essential; local files first implementation |
| Internet radio | Essential |
| Commercial services | High, subject to permitted integration |
| Analogue input | High |
| HDMI ARC/eARC | High for home theatre |
| USB audio, Bluetooth | Desirable |
| AirPlay and similar protocols | Optional |
| Third-party source plug-ins | Essential architecture capability |

Separate source acquisition from rendering. Any compatible source should be routable to any compatible zone, subject to format and latency constraints. No mandatory external service.

## Playback and controls (proposed detailed requirements)

Independent and synchronized rooms; dynamic grouping and ungrouping; play, pause, seek, skip, shuffle, repeat, queues, playlists, gapless playback, optional crossfade. Individual and group volume, preserve relative room volumes, mute, maximum volume and capability-dependent DSP. Multiple controllers, playback continuing when a controller disconnects, system-owned queues and playback state, public controls available to third parties.

## Local access and security

Accepted direction under [ADR-009](decisions/0009-private-network-playback-access.md): ordinary playback/discovery/control is available by default to clients on the designated private installation network without platform accounts or individual controller enrollment. Administration requires additional authority. Network designation is part of setup, not inferred solely from a private IP address. Restricted playback policy may be selected by the owner for other environments. Ordinary audible speaker media is not universally treated as confidential; exact media/admin security mechanisms remain pending.

Protecting devices and the surrounding network is distinct from hiding audio. The [security proposal](security-design.md) covers interface separation, robust input handling, source-fetch boundaries, privilege, credentials, updates and provenance; those controls remain to be reviewed and implemented. Open source/local-first operation supports visibility and maintenance but is not a security audit result.

## Architecture and networking

Support renderer-only low-cost devices, independent full-featured devices, optional service hosts, interoperable capabilities and ordinary home LAN operation without a mandatory server or cloud. Support mixed Ethernet and Wi-Fi, plus optional dedicated theatre links. Channel and speaker topology must not be hardcoded. Surround requires channel mapping, calibration, bass management, source-to-speaker latency and lip sync. HDMI eARC and decoding are candidate hub duties, subject to interface and licensing requirements.

## Performance hypotheses (not acceptance criteria yet)

| Metric | Music | Theatre |
|---|---|---|
| Transport/playback latency | 100–500 ms | Ideally below 20 ms |
| Inter-speaker timing error | Below 1 ms | Ideally below 100 us |

Establish precise measurement boundaries, percentile/max thresholds, network conditions, duration, loss and recovery criteria before approval. Theatre requires an end-to-end latency budget including input/decoding, DSP and DAC. Distinguish synchronization error from absolute latency. Validate experimentally.

The proposed [streaming design](audio-streaming-design.md) and [experiment matrix](audio-streaming-experiments.md) explore these requirements without adopting a product protocol or converting the hypotheses above into acceptance criteria. See proposed [ADR-008](decisions/0008-audio-streaming-experiments.md).

The clocking discussion distinguishes shared logical time from renderer sample clocks, permits mixed clock-trim/resampling implementations subject to testing, and considers separate buffered/live media protocols. Synchronization tolerances must be defined by listening topology as well as delivery profile: buffered music can feed a tightly aligned stereo pair. These ideas do not impose sample-edge coincidence for ordinary multi-room playback or revise the provisional numbers above. The coordinator role is explicit; clock algorithms, handover and output-timing guarantees remain to specify.
