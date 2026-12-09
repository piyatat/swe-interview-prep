# Food delivery / DoorDash — system design outline

**Prompt:** Design a **food-delivery** marketplace: diners browse nearby restaurants, place an order, the kitchen cooks, a courier is assigned, and all three parties track the dropoff. DoorDash / Uber Eats shaped.

**Not** [system-design-ride-sharing.md](system-design-ride-sharing.md) (two-sided, **no kitchen clock**). **Not** [system-design-ecommerce.md](system-design-ecommerce.md) (ship-later inventory). Wikipedia [online food ordering](https://en.wikipedia.org/wiki/Online_food_ordering): third-party platforms plus restaurant-owned apps; the new work is a **three-sided** marketplace whose perishable clock is **prep time**.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Browse nearby restaurants + menus | Browse / search may be **stale**; checkout may not |
| Place order, pay once, restaurant accept/reject | Order + payment: **strong consistency**, idempotent |
| Courier offer / accept; live map for diner + courier | Dispatch p99 of a few seconds **per market**, not global |
| Status: placed → accepted → preparing → ready → picked up → delivered | GPS pings **eventual**; a 5 s stale pin is fine |
| Cancel / refund with compensation (unassign courier) | Dinner-rush availability; fail closed on **double charge** |

Out of v1 unless asked: grocery shopper (Instacart), ghost-kitchen fleet, full courier routing TSP.

## Estimation sketch (example)

One metro: 50k online couriers × 0.2 Hz GPS ≈ **10k location writes/s** — **not** a Postgres row per ping. Orders are rarer (~tens to low hundreds/s city-wide, spikes at Friday dinner). Matching is **read-heavy on geo**, write-heavy on **order state**. Shard by **market**.

## High-level — split order (CP) from dispatch (approx)

```
Diner / merchant tablet / courier app
  → API / WebSocket
  → Order service     → Postgres state machine + outbox   [sync, exact]
  → Payment           → charge once under Idempotency-Key
  → Merchant          → accept + prep-time estimate
  → Dispatch          → Redis GEO + offer / timeout       [async, approx]
  → Location          → GEOADD with TTL (not the order row)
  → Notify            → push / WS
```

Trace **place order** (auth charge → row) separately from **assign courier** (geo + offer). DoorDash [dispatch platform (2026)](https://careersatdoordash.com/blog/how-doordash-built-a-next-generation-real-time-dispatch-platform/): production splits a **stateful coordinator** from **stateless compute** because VRP is O(N²) in density — name that as **scale color**, then draw the interview default above.

## Deep dives

### Order state machine

`PLACED → ACCEPTED → PREPARING → READY → PICKED_UP → DELIVERED`; any state → `CANCELLED` with refund + unassign. Each transition has **one actor** (diner, merchant, courier). Conditional update: `UPDATE … WHERE status = expected` so a double `PICKED_UP` is a **no-op**, not a skip. Idempotency key on `POST /orders` so a retry is one charge.

### Dispatch is not “match the nearest driver now”

Ride-hail offers at request time. Food has a **prep window**: offering a courier 8 min away when the kitchen needs 15 min **idles paid supply** at the counter. Interview answer: start search so ETA-to-store ≈ remaining prep; if the courier declines (~30 s), offer the next candidate. Atomic claim (`SETNX` / compare-and-set on `courier_id`) so two orders do not grab one person.

**Batching** (two nearby pickups, one courier) is the DoorDash [DeepRed](https://careersatdoordash.com/blog/using-ml-and-optimization-to-solve-doordashs-dispatch-problem/) optimization layer — mention **same-merchant or nearby merchants**, then stop unless asked to score travel vs wait.

## Common mistakes

- Treating this as [system-design-ride-sharing.md](system-design-ride-sharing.md) and skipping the kitchen / prep-time clock.
- `GET /assign` inside place-order (you designed a dinner-rush outage).
- Postgres for GPS pings (you designed a write storm).
- Caching “12 min” or “3 left” on the CDN as truth.
- Perfect global VRP in the hour — shard a **market**, then one offer loop.

## Sources

- [Online food ordering — Wikipedia](https://en.wikipedia.org/wiki/Online_food_ordering) — accessed 2026-12-09
- [How DoorDash Built a Next-Generation Real-Time Dispatch Platform](https://careersatdoordash.com/blog/how-doordash-built-a-next-generation-real-time-dispatch-platform/) — accessed 2026-12-09
- [Using ML and Optimization to Solve DoorDash's Dispatch Problem](https://careersatdoordash.com/blog/using-ml-and-optimization-to-solve-doordashs-dispatch-problem/) — accessed 2026-12-09
- [Food Delivery System Design Interview — SpaceComplexity](https://spacecomplexity.ai/blog/food-delivery-system-design-interview) — accessed 2026-12-09
- [Ride-sharing outline](system-design-ride-sharing.md) — sibling, not a substitute
