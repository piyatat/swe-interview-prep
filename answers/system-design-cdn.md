# CDN — system design outline

**Prompt:** Design a **content delivery network**: users fetch the same objects (HTML, images, JS, video segments) from **many edges**, with cache hits in single-digit milliseconds of edge work, origin offload, and a way to **purge** a changed object worldwide in seconds.

**Not** [system-design-video-streaming.md](system-design-video-streaming.md) (ABR catalog + origin packager). **Not** [system-design-object-storage.md](system-design-object-storage.md) (the origin’s bytes). **Not** [system-design-live-streaming.md](system-design-live-streaming.md) (growing live playlist). Company flavor: [../companies/cloudflare.md](../companies/cloudflare.md), [../companies/akamai.md](../companies/akamai.md).

Wikipedia [CDN](https://en.wikipedia.org/wiki/Content_delivery_network): replica caches close to users. Wikipedia [anycast](https://en.wikipedia.org/wiki/Anycast): one IP, BGP picks a nearby PoP.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| GET cacheable objects; PUT/POST usually bypass or private | Hit path stays **inside the PoP** |
| TTL from origin (`Cache-Control` / `s-maxage`) | Purge by URL and by **tag** within seconds, not instant-global-linearizability |
| Purge / surrogate-key invalidation | Origin never sees the full viewer QPS |
| Optional: signed URLs, range requests | Two PoPs may disagree briefly; TTL + purge bound staleness |

Out of v1 unless asked: full WAF, image resizer, Workers, signed cookies deep-dive.

## Estimation sketch (example)

10k QPS globally on a news homepage + assets, 2 MB 95th object, 90% edge hit → origin sees **~1k QPS** not 10k, and egress is mostly **edge-to-user**. A miss storm without collapsing or a shield is how you knock the origin over. Popular objects live in **memory**; the tail on disk.

## High-level — anycast edge vs shield vs origin

```
Client → (DNS) Anycast IP → nearest healthy PoP
            cache HIT  → bytes + Age
            cache MISS → request collapse per key
                         → regional / origin shield
                         → origin (conditional GET)
Control plane: configs, certs, purge fan-out (not on the GET path)
```

Cloudflare [CDN reference architecture](https://developers.cloudflare.com/reference-architecture/architectures/cdn/): anycast PoPs; DNS-unicast CDNs steer by **resolver location**, which is the wrong client. Cloudflare [Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/): lower-tier miss asks an **upper-tier**; **only the upper-tier** may ask origin — fewer connections, higher hit ratio.

## Deep dives

### Anycast is the load balancer

One anycast address, many PoPs announce it. Fail a PoP → BGP withdraws → traffic shifts. Do **not** design “GeoDNS + unique IP per city” as the only answer unless they want Akamai-style mapping; say the tradeoff (resolver vs true client, TTL lag vs flap). Long-lived TCP can rarely rehome; HTTP objects are short.

### Cache key, freshness, stale

Default key = scheme + host + path + **selected** query args — not every header (that shatters the cache). Honor `s-maxage`; revalidate with `If-None-Match` / `304`. `stale-while-revalidate` and `stale-if-error` keep the edge answering while origin is slow or down. Never stale-serve **authz, prices, or emergency takedowns**.

### Shield + collapse, then purge

N edges missing the same object must not become N origin GETs: **collapse** waiters on one leader; **shield** so the leader is a handful of upper-tiers. Purge is a **control-plane fan-out** (Cloudflare [purge](https://blog.cloudflare.com/part1-coreless-purge/): URL / prefix / hostname / **cache tag**). Mark stale, don’t promise every PoP flipped at t=0; a generation number or “must-revalidate” beats scanning disks.

## Common mistakes

- Drawing YouTube ingest or S3 multipart and calling it a CDN.
- Every miss hits origin (no collapse, no shield).
- Caching personalized / `Set-Cookie` HTML as public.
- Instant consistent global purge.
- Putting purge RPCs on the user GET path.

## Sources

- [Content delivery network — Wikipedia](https://en.wikipedia.org/wiki/Content_delivery_network) — accessed 2026-12-13
- [Anycast — Wikipedia](https://en.wikipedia.org/wiki/Anycast) — accessed 2026-12-13
- [CDN Reference Architecture — Cloudflare](https://developers.cloudflare.com/reference-architecture/architectures/cdn/) — accessed 2026-12-13
- [Tiered Cache — Cloudflare Docs](https://developers.cloudflare.com/cache/how-to/tiered-cache/) — accessed 2026-12-13
- [Rethinking Cache Purge — Cloudflare Blog](https://blog.cloudflare.com/part1-coreless-purge/) — accessed 2026-12-13
