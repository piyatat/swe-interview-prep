# DNS — system design outline

**Prompt:** Design **DNS**: clients resolve names to addresses at huge QPS, with cache hits in milliseconds, and operators able to **publish** zone changes that become visible after TTLs.

**Not** [system-design-cdn.md](system-design-cdn.md) (HTTP object cache — DNS is how many CDNs *steer*). **Not** [system-design-load-balancer.md](system-design-load-balancer.md) (L4/L7 on a VIP). Company flavor: [../companies/cloudflare.md](../companies/cloudflare.md). Wikipedia [DNS](https://en.wikipedia.org/wiki/Domain_Name_System); [RFC 1034](https://www.rfc-editor.org/rfc/rfc1034).

**First minute:** recursive **resolver** (what `8.8.8.8` / `1.1.1.1` are) vs **authoritative** nameserver (what Route 53 / Cloudflare DNS sell). Mixing them is the usual fail.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| A/AAAA/CNAME/MX/NS/TXT lookup | Warm-cache p99 in low ms; miss still tens of ms |
| Recursive: walk root → TLD → auth | Availability like “the internet is down” if you fail |
| Authoritative: answer owned zones; else referral | Eventual consistency bounded by **TTL** |
| Cache positive **and** negative (NXDOMAIN) | UDP first; TCP on truncate / AXFR / DNSSEC |

Out of v1 unless asked: full DNSSEC chain, DoH/DoT deep-dive, dynamic DNS UPDATE.

## Name the jobs (do not mash the layers)

| Piece | Job |
| --- | --- |
| **Stub** | OS / browser; one recursive query, then done |
| **Recursive resolver** | Walks the tree, caches, returns the answer |
| **Root / TLD** | Referrals only (who owns `.com` / `example.com`) |
| **Authoritative NS** | Final RRset for a zone + SOA serial |
| **TTL** | How long a cache may reuse that RRset |

Stub asks recursively; the resolver asks **iteratively** (referrals). Cloudflare [recursive DNS](https://www.cloudflare.com/learning/dns/what-is-recursive-dns/).

## High-level — two products

```
# Recursive (public resolver)
Client → anycast VIP → PoP resolver
  cache HIT  → answer (honor TTL)
  cache MISS → coalesce identical in-flight
               → root → TLD → auth NS (RTT-pick + retry)
               → cache + return

# Authoritative
Control plane: zone DB + SOA serial
Publisher → snapshot / IXFR → anycast NS fleet (RAM)
Query plane: UDP/TCP answer only owned zones
```

Wikipedia [anycast](https://en.wikipedia.org/wiki/Anycast): one NS IP, BGP picks a nearby PoP. Fail a PoP → withdraw the route.

## Deep dives

### Cache is the product

Key = `(qname, qtype, qclass)`. Honor the **authoritative TTL**; do not invent a longer one. [RFC 2308](https://www.rfc-editor.org/rfc/rfc2308): cache NXDOMAIN / NODATA too (SOA MINIMUM as a bound) or typos hammer origin. Prefetch hot names before expiry; **stale-while-revalidate** caps tail latency when upstream is slow — never for emergency takedowns if they want an instant cut.

Cloudflare [upstream resolution](https://developers.cloudflare.com/1.1.1.1/upstream-resolution/): pick NS by measured RTT; retry another NS on timeout/`SERVFAIL`; **dedupe** concurrent identical questions so TTL expiry is one upstream query, not a thundering herd ([BigPineapple](https://blog.cloudflare.com/big-pineapple-intro/)).

### Authoritative publish

Bump SOA serial; push a **frozen snapshot** (or IXFR) to the NS fleet. Clients keep old answers until TTL — that is the contract, not a bug. Dual NS on different networks. Do not design “every resolver on earth flips at t=0.”

### Abuse

Open recursion + spoofed source = **amplification**. Rate-limit clients; response-rate-limit identical answers; cookies / TCP fallback. Cache poisoning: 16-bit ID is not enough — random ports, DNSSEC as hardening, 0x20 bit encoding if they ask.

## Common mistakes

- One box that is both recursive and authoritative “for simplicity.”
- No negative cache; no query coalescing.
- GeoDNS as the only global LB without saying resolver-location vs true client.
- Treating DNS like strongly consistent KV (ignore TTL).
- Designing only HTTP/JSON APIs — the wire is still DNS messages over UDP.

## Sources

- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — accessed 2026-12-16
- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — accessed 2026-12-16
- [RFC 2308 — Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308) — accessed 2026-12-16
- [Domain Name System — Wikipedia](https://en.wikipedia.org/wiki/Domain_Name_System) — accessed 2026-12-16
- [Anycast — Wikipedia](https://en.wikipedia.org/wiki/Anycast) — accessed 2026-12-16
- [What Is Recursive DNS? — Cloudflare](https://www.cloudflare.com/learning/dns/what-is-recursive-dns/) — accessed 2026-12-16
- [Upstream resolution — Cloudflare 1.1.1.1 docs](https://developers.cloudflare.com/1.1.1.1/upstream-resolution/) — accessed 2026-12-16
- [How Rust and Wasm power Cloudflare's 1.1.1.1](https://blog.cloudflare.com/big-pineapple-intro/) — accessed 2026-12-16
