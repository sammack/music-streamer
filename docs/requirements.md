# Initial product requirements

Status: Planning baseline. The product principles and source priorities are accepted; detailed playback behavior and numerical thresholds are proposals pending verification and approval.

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

## Architecture and networking

Support renderer-only low-cost devices, independent full-featured devices, optional service hosts, interoperable capabilities and ordinary home LAN operation without a mandatory server or cloud. Support mixed Ethernet and Wi-Fi, plus optional dedicated theatre links. Channel and speaker topology must not be hardcoded. Surround requires channel mapping, calibration, bass management, source-to-speaker latency and lip sync. HDMI eARC and decoding are candidate hub duties, subject to interface and licensing requirements.

## Performance hypotheses (not acceptance criteria yet)

| Metric | Music | Theatre |
|---|---|---|
| Transport/playback latency | 100–500 ms | Ideally below 20 ms |
| Inter-speaker timing error | Below 1 ms | Ideally below 100 us |

Establish precise measurement boundaries, percentile/max thresholds, network conditions, duration, loss and recovery criteria before approval. Theatre requires an end-to-end latency budget including input/decoding, DSP and DAC. Distinguish synchronization error from absolute latency. Validate experimentally.
