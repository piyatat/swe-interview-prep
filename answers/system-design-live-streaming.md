# Live streaming / Twitch — system design outline

**Prompt:** Design a **live** one-to-many broadcast: a creator goes on air, hundreds of thousands of viewers join with **seconds** of delay, optional live chat. Unbounded duration.

**Not** [system-design-video-streaming.md](system-design-video-streaming.md) (VOD: upload, then ABR catalog). **Not** [system-design-video-conferencing.md](system-design-video-conferencing.md) (small-N WebRTC / SFU). Company flavor: [../companies/twitch.md](../companies/twitch.md). Chat fan-out can point at [system-design-chat.md](system-design-chat.md) — keep it a **sidecar**, not the hour.

Wikipedia [HTTP Live Streaming](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) (RFC 8216): the stream is a **sliding playlist** of segments (`.m3u8` + chunks), not one file. Apple **LL-HLS** splits a segment into **parts** (sub-second) + blocking playlist reload so glass-to-glass can drop from ~10–30s toward ~2–5s.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Ingest from OBS/encoder; transcode a bitrate ladder | Glass-to-glass: say target (5s vs 2s vs sub-second) |
| Playback on phones / web; ABR mid-stream | Ingest is **stateful**; playback is HTTP-cacheable |
| Start/stop; optional DVR window / VOD after | One stream ≠ even load — affinity by `stream_id` |
| Optional: chat, clips | Failover the **origin**, not a single PoP |

Out of v1 unless asked: DRM deep-dive, full ads (SCTE-35), co-streams, Media over QUIC.

**Live ≠ VOD.** There is no complete object at t=0. The playlist **grows**. A cache that treats the media playlist as immutable will serve a **stale live edge**.

## Estimation sketch (example)

100k concurrent on a popular channel, 3 Mbps average rendition → ~**300 Gbps** egress — origin cannot hairpin that. Ingest is **one** (or a small redundant pair) of RTMP/WHIP sessions; fan-out is a **tree**, not a mesh. Chat QPS is chatters × messages, a different plane.

## High-level — ingest vs origin vs edge

```
Creator OBS → RTMP/WHIP → ingest PoP (terminate)
                 → backbone → Origin (transcode ladder)
                                → HLS/LL-HLS segments + playlists
Playback: Player → nearest edge → (miss) walk a replication tree → Origin
Chat:     separate pub/sub (do not put comments on the video GET path)
```

Twitch [Intelligest](https://blog.twitch.tv/en/2022/04/26/ingesting-live-video-streams-at-global-scale/): PoP **media proxy** terminates ingest; a **routing service** picks origin from compute + backbone, not “nearest PoP always.” Twitch [2023](https://blog.twitch.tv/en/2023/09/28/twitch-state-of-engineering-2023/): origin transcodes RTMP → HLS ladder; **replication tree** of DCs so a viewer request walks **up** toward origin, then media flows **down**.

## Deep dives

### Ingest is sticky

RTMP (Wikipedia [RTMP](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol)) is a long-lived TCP session. Re-home mid-stream = a **disconnect** for the creator. Put a protocol-agnostic proxy at the edge; pick origin with **capacity**, pin related feeds (primary + backup) to the **same** origin. Health: if origin compute dies, **reroute new** sessions; existing ones need an explicit reconnect story.

### Playlists are the live edge

Classic HLS: 6s segments must **finish** before they appear → multi-segment delay. LL-HLS: `EXT-X-PART` partials, blocking playlist reload, delta updates (Wikipedia HLS). Cache **segments** (immutable once written); cache **media playlists** with a **tiny TTL** or don’t cache the live edge at all. ABR still needs a ladder — transcode in **real time**, not a batch farm.

### Fan-out is a tree, not random LB

Random least-connections on **viewers** of one stream scatters them across gateways and destroys cache/fan-out. Hash `stream_id` onto a small set of edges; grow the set with audience; bound load so a mega-stream spills. Clips / VOD after the fact are a **separate** object-storage path (that is the other page).

## Common mistakes

- Designing YouTube upload + CDN and calling it live.
- Putting every viewer on the origin.
- Caching `.m3u8` like a VOD title.
- WebRTC mesh for 100k viewers (conferencing, not broadcast).
- Chat on the video origin.

## Sources

- [HTTP Live Streaming — Wikipedia](https://en.wikipedia.org/wiki/HTTP_Live_Streaming) — accessed 2026-12-12
- [Real-Time Messaging Protocol — Wikipedia](https://en.wikipedia.org/wiki/Real-Time_Messaging_Protocol) — accessed 2026-12-12
- [Ingesting Live Video Streams at Global Scale — Twitch](https://blog.twitch.tv/en/2022/04/26/ingesting-live-video-streams-at-global-scale/) — accessed 2026-12-12
- [Twitch State of Engineering 2023](https://blog.twitch.tv/en/2023/09/28/twitch-state-of-engineering-2023/) — accessed 2026-12-12
- [Distribution @ Twitch — Media over QUIC](https://moq.dev/blog/distribution-at-twitch/) — accessed 2026-12-12
