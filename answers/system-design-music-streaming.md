# Music streaming / Spotify — system design outline

**Prompt:** Design a **music-streaming** service: play a track in ~200 ms, gapless queue, playlists, country/tier entitlements. Spotify-shaped.

**Not** [system-design-video-streaming.md](system-design-video-streaming.md) (GOP / HLS ladder / transcode farm as the hour). **Not** [system-design-recommendation.md](system-design-recommendation.md) unless they ask Discover Weekly. Wikipedia [streaming media](https://en.wikipedia.org/wiki/Streaming_media): bytes render while still arriving — **not** download-the-file-then-play.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Play / pause / seek; queue + next | Click-to-sound ~200 ms; rare **stutter** (buffer underrun) |
| Playlists create / edit / follow | Catalog 10⁸ tracks; reads dominate |
| Encrypted bytes; Free vs Premium; country rights | Egress is **CDN**, not your API |
| Optional: offline download, lyrics, Connect speakers | Cost: storage × bitrates + CDN |

Out of v1 unless asked: live radio, full social, podcasts as a second catalog.

## Estimation sketch (example)

Official Spotify engineering (2018): each encoded track is a **file** on HTTP servers; the app fetches **chunks** with HTTP **GET range** (~**512 kB**). Metrics they name: **playback latency** (click → sound) and **stutter**. 2020 CDN post: audio was already multi-CDN (Akamai / AWS / Fastly); do not put origin object storage on the hot path.

Control-plane QPS (resolve play, playlist read) is tiny vs **audio bits**. Shard metadata by user / playlist; cache hot tracks at every edge.

## High-level — control plane vs data plane

```
App
  → API  (session, country, tier)
  → Playback service  → rights check → signed URL + decrypt key
  → CDN edge  GET range  (head, then body)   [data plane]
       miss → shield → object origin (immutable hash-named files)
  → Playlist / catalog  → DB + cache        [not on the audio path]
  → Play events → log  → royalties / recs
```

Trace **Play** (auth → signed URL → first range) separately from **playlist edit** (small JSON). Spotify (Immerse 2026 talk, public summary): client asks backend for a track; backend returns **URL + decryption key**; client fetches from **CDN** and decrypts locally. First fetch is a small **head** so the first seconds start before the rest of the file.

## Deep dives

### Audio delivery (this is the round)

Pre-encode a few rungs (e.g. 96 / 160 / 320 kbps). Immutable object names. CDN cache key **ignores** the signature so every listener shares one copy; the edge only checks expiry. **Prefetch** the next track’s head before the current track ends → gapless. Seek = range request into the file (no video GOP story unless they ask). Offline = same encrypted chunks on disk.

Official BBR post: stutter vs bitrate is the usual tradeoff; congestion control is how they moved stutter **without** dropping quality — mention as color, then stay on signed URL + CDN.

### Playlists are a document, not a stream

Small shared list: snapshot + ops (insert / move / remove) with a **revision**. Conditional write; rebase if stale. Mega followed playlists: **pull** immutable revisions, do not push to 50M devices. Recs batch-write through the same API ([system-design-recommendation.md](system-design-recommendation.md)).

## Common mistakes

- Designing HLS/DASH video and calling it Spotify.
- Proxying audio through the API (you designed an egress outage).
- Caching entitlements on the CDN as truth (signed URL **expiry** is the gate).
- Last-write-wins collaborative playlists (silent lost tracks).
- Spending the hour on Discover Weekly models.

## Sources

- [Streaming media — Wikipedia](https://en.wikipedia.org/wiki/Streaming_media) — accessed 2026-12-10
- [Smoother Streaming with BBR — Spotify Engineering](https://engineering.atspotify.com/2018/08/smoother-streaming-with-bbr) — accessed 2026-12-10
- [How Spotify Aligned CDN Services — Spotify Engineering](https://engineering.atspotify.com/2020/02/how-spotify-aligned-cdn-services-for-a-lightning-fast-streaming-experience) — accessed 2026-12-10
- [Design Spotify (Music Streaming) — SysDesignPrep](https://sysdesignprep.com/q/spotify) — accessed 2026-12-10
- [Video streaming outline](system-design-video-streaming.md) — sibling, not a substitute
