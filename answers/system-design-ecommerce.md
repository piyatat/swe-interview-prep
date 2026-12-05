# E-commerce cart + checkout — system design outline

**Prompt:** Design an **e-commerce** store: browse catalog, cart, checkout, pay, ship. The same **SKU unit** must not be sold twice.

**Not** [system-design-hotel-booking.md](system-design-hotel-booking.md) (multi-night **counters**). **Not** [system-design-ticketmaster.md](system-design-ticketmaster.md) (named **seats** + waiting room). **Not** [system-design-payment.md](system-design-payment.md) (you **call** a PSP). Wikipedia [E-commerce](https://en.wikipedia.org/wiki/E-commerce) / [Inventory](https://en.wikipedia.org/wiki/Inventory): catalog can lag; **inventory is truth**. The new work is **when to reserve stock** + a **checkout saga**.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Search / PDP; cart (guest + account); checkout | Browse p95 ≪ 300 ms; browse ≫ buy |
| Reserve SKU × warehouse; pay; cancel / return | **No oversell** of a unit; holds expire |
| Merchant: price, promotions, warehouse stock | Durable orders; idempotent Pay taps |

Out of scope unless asked: marketplace sellers, full fraud ML, returns network, every promotion type.

**Cart ≠ hold.** Adding to cart must not lock inventory for days. A flash SKU is a **counter per warehouse** (`available`). “Serial 412” is a unique row — only if they ask (phones with IMEI). Multi-line checkout must succeed on **all lines** or none.

## Estimation sketch (example)

PDP / search QPS dominates. Checkout TPS is modest except a drop. Catalog size is large but cacheable. Say the split: **AP catalog**, **CP inventory + orders**.

## High-level — split read from write

```
Client → API
       → Catalog / search  (index + CDN)                    [stale OK]
       → Cart (session or user_id; TTL; not a reservation)
       → Checkout saga:
              snapshot price → reserve stock (TTL) → authorize PSP
              → create order + commit reservation (local tx + outbox)
              → capture payment
Inventory: SQL/row per (sku, warehouse_id, available, reserved)
Media: S3 + CDN. Price/stock events → catalog read model.
```

Never cache “3 left” on the CDN as truth. Re-read inventory at reserve.

## Deep dives

### Reserve at checkout, not at add-to-cart

Authoritative row: `(sku, warehouse_id)`. Conditional decrement: `UPDATE … SET available = available - n, reserved = reserved + n WHERE available >= n`. Zero rows → 409, pick another warehouse or fail. Hold **expires** (~10–15 min); a sweeper **idempotently** releases. Wikipedia [Overbooking](https://en.wikipedia.org/wiki/Overbooking) is a **business policy** for restockable goods — default **off** unless they ask.

### Checkout as a saga (not 2PC)

Inventory, PSP, and orders do not share one ACID transaction. Wikipedia [saga](https://en.wikipedia.org/wiki/Saga_pattern): sequence of local commits + **compensating transactions**. Persist saga state after each step.

| Step | Action | Compensation |
| --- | --- | --- |
| 1 | Reserve stock (TTL) | Release reservation |
| 2 | Authorize payment (idempotency key) | Void auth |
| 3 | Create order + outbox in one local tx | Cancel order |

AWS [idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/): `Idempotency-Key` on checkout / pay so a double-tap is one order. PSP sees the **same** key. [system-design-webhook.md](system-design-webhook.md) for capture / fail.

### Hot SKU / drop

One row for a hyped SKU serializes writers. Options: pre-split stock into shards, a queue in front of reserve, or a waiting room (Ticketmaster-style) **only if they ask**. Say why you would not start there.

## Common mistakes

- Treating cart as a reservation (abandoned carts hide the warehouse).
- Read-then-write stock without a condition (two buyers, one unit).
- 2PC across the PSP (they will not join your transaction).
- Caching PDP availability as source of truth.
- Skipping idempotency on Pay.
- Copying hotel multi-night logic (SKUs are not consecutive dates).

## Sources

- [E-commerce — Wikipedia](https://en.wikipedia.org/wiki/E-commerce) — accessed 2026-12-05
- [Inventory — Wikipedia](https://en.wikipedia.org/wiki/Inventory) — accessed 2026-12-05
- [Saga pattern (long-running transaction) — Wikipedia](https://en.wikipedia.org/wiki/Saga_pattern) — accessed 2026-12-05
- [Compensating transaction — Wikipedia](https://en.wikipedia.org/wiki/Compensating_transaction) — accessed 2026-12-05
- [Overbooking — Wikipedia](https://en.wikipedia.org/wiki/Overbooking) — accessed 2026-12-05
- [Making retries safe with idempotent APIs — AWS Builders' Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) — accessed 2026-12-05
- [Design Amazon checkout — ByteAtlas](https://byteatlas.app/system-design-case-studies/design-amazon-checkout) — accessed 2026-12-05
- [Design an e-commerce cart and inventory system — InterviewKata](https://interviewkata.com/system-design/designs/36-ecommerce-cart.html) — accessed 2026-12-05
