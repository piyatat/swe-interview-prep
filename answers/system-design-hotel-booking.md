# Hotel booking — system design outline

**Prompt:** Design a **hotel booking** platform: search by city + dates + guests, see a listing, hold a room type for a date range, pay, confirm. The same **room-night** must never be sold twice.

**Not** [system-design-ticketmaster.md](system-design-ticketmaster.md) (named **seats** + waiting room). **Not** [system-design-ride-sharing.md](system-design-ride-sharing.md) (fungible geo match). **Not** [system-design-payment.md](system-design-payment.md) (you **call** a PSP). Wikipedia [PMS](https://en.wikipedia.org/wiki/Property_management_system): the hotel system of record for bookings; search can lag it. The new work is **multi-night inventory** + **search vs booking consistency**.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Search listings; view rooms / photos / price | Search p95 ≪ 500 ms; browse ≫ book |
| Reserve room-type × date range; pay; cancel | **No double sell** of a night; holds expire |
| Host/hotel: calendar, price, block dates | Durable confirmed bookings |

Out of scope unless asked: loyalty, full OTA/GDS mesh, dynamic upgrades, fraud ML.

**Room type ≠ named seat.** “2× queen, city view” is a **counter per night** (`available_count`). “Room 412” is a unique row — only if they ask. A 5-night stay must succeed on **all five nights** or none.

## Estimation sketch (example)

Search QPS dominates. Booking TPS is modest except New Year / a concert weekend. Inventory size ≈ listings × ~365 nights × room types — large but tabular. Say the split: **AP search index**, **CP booking DB**.

## High-level — split read from write

```
Client → API
       → Search (geo + dates)  Elasticsearch / listing index   [stale OK]
       → Booking: SQL inventory (listing_id, room_type, date, available_count, version)
              → hold rows for every night in one transaction
              → payments (idempotency key) → confirm / expire
Media: S3 + CDN. Listing edits → queue → reindex (Kafka-style).
```

Two paths: **read-your-catalog** vs **linearize holds**. Never cache “this type is free on Friday” as truth.

## Deep dives

### Multi-night atomic decrement

Authoritative row: `(listing_id, room_type, date)`. Booking a stay `[check_in, check_out)` updates **every** night. One SQL transaction: `UPDATE … SET available_count = available_count - n, version = version + 1 WHERE … AND available_count >= n AND version = :seen`. If any night fails, **rollback**. A `CHECK (available_count >= 0)` is a backstop, not the only lock. Postgres [transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html) / `SELECT … FOR UPDATE` if contention is hot.

Optimistic version is enough at average QPS; hot properties take row locks or a per-listing booking queue.

### Hold, then pay

State: `pending → confirmed | expired | cancelled`. Persist a **TTL hold** (e.g. 10 min) that already decremented inventory; a sweeper **idempotently** increments back if payment never confirms. Client **idempotency key** on `create_reservation` so a double-click is one hold. PSP webhooks: [system-design-webhook.md](system-design-webhook.md).

### Search vs truth

Index can drop a listing that is fully booked **eventually**. Checkout **re-reads** SQL. Overbooking (Wikipedia: selling past capacity, common in airlines) is a **business policy** — default **off** unless they ask; if on, it is a deliberate extra `available_count` buffer plus a compensation path, not a race you “fix” in cache.

## Common mistakes

- Treating this as Ticketmaster (bitmap of unique seats, waiting room) without saying why room-types differ.
- Storing one `available` integer for the whole listing (nights are not fungible).
- Decrementing nights one-by-one in separate commits (partial stay).
- Caching availability on the CDN as source of truth.
- Cassandra/ Dynamo for the booking row “because scale” — you wanted a transaction.
- Skipping idempotency on pay / cancel.

## Sources

- [Property management system — Wikipedia](https://en.wikipedia.org/wiki/Property_management_system) — accessed 2026-12-04
- [Overbooking — Wikipedia](https://en.wikipedia.org/wiki/Overbooking) — accessed 2026-12-04
- [ACID — Wikipedia](https://en.wikipedia.org/wiki/ACID) — accessed 2026-12-04
- [Transaction Isolation — PostgreSQL Docs](https://www.postgresql.org/docs/current/transaction-iso.html) — accessed 2026-12-04
- [Hotel Booking System Design — sdeoffer](https://sdeoffer.com/system-design/hotel-booking/) — accessed 2026-12-04
- [Design a hotel booking system — DEV Community](https://dev.to/gowthampotureddi/design-a-hotel-booking-system-the-system-design-interview-walkthrough-4alo) — accessed 2026-12-04
- [Hotel Reservation System Design — System Design Academy](https://www.systemdesign.academy/interview/design-hotel-reservation) — accessed 2026-12-04
