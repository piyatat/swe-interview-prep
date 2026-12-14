# Load balancer — system design outline

**Prompt:** Design a **network load balancer**: clients hit a stable virtual IP (or hostname), traffic spreads across **healthy** backends, and losing one balancer or backend must not reshuffle every connection.

**Not** [system-design-cdn.md](system-design-cdn.md) (cache objects at the edge). **Not** [system-design-rate-limiter.md](system-design-rate-limiter.md) (throttle a key — often **sits on** the L7 proxy). Company flavor: [../companies/cloudflare.md](../companies/cloudflare.md) (anycast edge), [../roles/devops-sre.md](../roles/devops-sre.md).

Wikipedia [load balancing](https://en.wikipedia.org/wiki/Load_balancing_(computing)): distribute work across resources. Wikipedia [ECMP](https://en.wikipedia.org/wiki/Equal-cost_multi-path_routing): several equal-cost next hops; hash a flow so TCP stays on one path. Google [Maglev](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/): software L4 on commodity boxes behind ECMP, plus consistent hash + connection tracking.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| VIP / DNS name; L4 (TCP/UDP) and/or L7 (HTTP) | Balancer added latency stays small vs app p99 |
| Health checks; remove a dead backend in seconds | Survive loss of one box / zone; backends churn |
| Drain + slow-start for deploys | Adding/removing one backend must not remap **all** flows |
| Optional: TLS terminate, path/host routing, sticky | Horizontal scale by adding balancers, not a bigger appliance |

Out of v1 unless asked: full WAF, DDoS scrubbing, CDN cache, service mesh dataplane deep-dive.

## Estimation sketch (example)

1M RPS HTTP, 4 regions, mean 8 KB → ~8 GB/s. L4 is packet forward (µs); L7 is TLS + parse (ms). One Maglev-class box saturates a 10 Gbps NIC with small packets (NSDI’16) — capacity is **more boxes**, not a hardware pair in active/standby.

## High-level — ECMP L4, then L7 proxies

```
Client → DNS → anycast VIP
         edge routers ECMP-hash 5-tuple → Maglev / NLB fleet
           L4: consistent hash + conntrack → backend *or* L7 proxy
         L7 (Envoy / nginx / ALB): TLS, host/path, retries, /healthz
Control plane: pool membership, weights, certs, health (not on every packet)
```

Google SRE [Managing Load](https://sre.google/workbook/managing-load/): unicast VIP failover resets TCP when BGP flaps; anycast + health-aware announcement is the grown-up front door. DNS is for **planned** moves (drain a region, residency), not the only failover.

## Deep dives

### L4 vs L7 (say both)

**L4** sees IP/port (5-tuple). Cheap, per-connection. Cannot read a URL. **L7** terminates the socket, routes on host/path/header, retries idempotent GETs, richer `/healthz`. Production answer: **L4 edge in front of L7 proxies**, not “pick one.”

### Maglev hash + connection tracking

ECMP to the Maglev fleet is **stateless** at the router — if the Maglev set changes, a flow can land on a new box with an empty table. Maglev: (1) local **connection tracking** (5-tuple → backend) for the common case; (2) **Maglev consistent hashing** so a new box, looking only at the packet, still picks the **same** backend for most flows when the backend set is stable. Backend add/remove remaps ~1/N, not everything. Do **not** stop at “round robin + sticky cookie” as the only affinity story.

### Health, drain, slow-start

Active probe (TCP or HTTP `/healthz`) **and** passive eject on error/latency. Deploy: **drain** (no new flows, let in-flight finish) then remove. New instance **slow-starts** so it is not handed a full share while caches are cold. Fail a region by withdrawing/prepending BGP, not by waiting on a 300 s DNS TTL.

## Common mistakes

- Drawing a CDN or an application and calling it a load balancer.
- Single active/standby hardware pair as the only HA story at 1M RPS.
- Round-robin with no health checks; or health checks with no drain.
- “Consistent hashing” without saying **what** is hashed (5-tuple vs cookie) and what happens when the **balancer** set changes.
- Instant global stickiness / never-reshuffle after a backend dies.

## Sources

- [Load balancing (computing) — Wikipedia](https://en.wikipedia.org/wiki/Load_balancing_(computing)) — accessed 2026-12-14
- [Equal-cost multi-path routing — Wikipedia](https://en.wikipedia.org/wiki/Equal-cost_multi-path_routing) — accessed 2026-12-14
- [Maglev: A Fast and Reliable Software Network Load Balancer — Google Research](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/) — accessed 2026-12-14
- [Managing Load — Google SRE Workbook](https://sre.google/workbook/managing-load/) — accessed 2026-12-14
- [See the software network load balancer design — Google Cloud Blog](https://cloud.google.com/blog/products/gcp/google-shares-software-network-load-balancer-design-powering-gcp-networking/) — accessed 2026-12-14
