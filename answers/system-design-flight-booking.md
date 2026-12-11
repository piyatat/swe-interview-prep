# Flight booking / airline CRS — system design outline

**Prompt:** Design an **airline booking** system: search origin → destination + date, see fare classes, hold a seat in a cabin, pay, ticket a **PNR**. The same physical seat / cabin slot must not be sold twice — except when **overbooking** is an explicit policy.

**Not** [system-design-ticketmaster.md](system-design-ticketmaster.md) (named concert **seats** + waiting room). **Not** [system-design-hotel-booking.md](system-design-hotel-booking.md) (room-**nights**). **Not** [system-design-ride-sharing.md](system-design-ride-sharing.md) (fungible geo match). Wikipedia [CRS](https://en.wikipedia.org/wiki/Computer_reservation_system): inventory + booking; often fronted by a [GDS](https://en.wikipedia.org/wiki/Global_distribution_system) (Sabre / Amadeus / Travelport). Wikipedia [PNR](https://en.wikipedia.org/wiki/Passenger_Name_Record): the itinerary record (name, contact, ticket time-limit, at least one segment, record locator).

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Shop: O&D + date → flights + **class** availability | Shop p95 ≪ 500 ms; browse ≫ book |
| Hold → pay → ticket; cancel / change | **No silent double sell**; holds expire |
| Multi-leg: all legs or none | Durable PNR; audit / history |
| Optional: seat map, SSR (wheelchair / meal) | GDS copies of the master PNR |

Out of v1 unless asked: full RM optimizer, interline/AIRIMP deep-dive, loyalty earn, DCS boarding.

**Cabin slot ≠ named seat.** Economy is a **nested class pool** (Y/B/M/… share the cabin). “12A” is a unique row — only if they ask. A connecting itinerary must hold **every leg**.

## Estimation sketch (example)

Shop QPS dominates. Booking TPS is modest except a fare sale. Inventory keys ≈ flights/day × cabins × ~10 classes — tiny compared to a social graph. Say the split: **AP shop cache**, **CP inventory + PNR**.

## High-level — shop vs inventory vs PNR

```
Client / GDS → API
  → Shop (cached schedules + derived availability)     [stale OK]
  → Inventory: flight-leg-cabin document (limits L[], booked b[], version)
         CAS / conditional update on sell
  → PNR store (SQL): hold → ticketed | expired | cancelled
  → Payments (idempotency key)
```

Two paths: **read-your-shop** vs **linearize sells**. Never cache “Y is open” as truth. Wikipedia CRS outages: one inventory plane going down **grounds the airline** — design for it.

## Deep dives

### Nested classes, not independent counters

Revenue management sets nested booking limits `L[i]` (highest class can take the whole cabin; each cheaper class is capped). Booked vector `b[i]`. Availability of class `i` is **derived**: `AVL(i) = min over j≤i of (L[j] − Σ_{k≥j} b[k])`. Selling one cheap seat ripples into every higher class. Independent `seats_left[class]` cannot express that. RM updates swap `L[]` via the same CAS; `b[]` stays.

### Hold, then ticket (PNR)

Wikipedia PNR minimum: name, contact, ticketing time-limit, ≥1 segment, received-from. State: `held → ticketed | expired | cancelled`. Decrement inventory on **hold**; a sweeper **idempotently** increments back if the ticket time-limit fires. Client **idempotency key** on `create_pnr`. Multi-leg: saga / single transaction per carrier; compensate if any leg fails. Seat map (if in scope) is a **second** unique-row lock, not a substitute for the class pool.

### Overbooking is policy, not a race

Wikipedia [overbooking](https://en.wikipedia.org/wiki/Overbooking): sell past physical capacity because of **no-shows**; denied boarding is **bump** + regulated compensation. Encode as `L[1] = capacity × factor` (or a separate authorized oversale). If everyone shows, **DCS** (departure control) + volunteer / involuntary bump — not “the cache was stale.” Default: ask whether overbooking is in scope.

## Common mistakes

- Treating this as Ticketmaster (bitmap of 180 unique seats, waiting room) without nested **classes**.
- One `available` integer for the whole aircraft (cabins / legs are not fungible).
- Caching shop availability as the booking authority.
- Skipping PNR time-limit / hold expiry (inventory leak).
- Multi-leg holds in separate commits (orphan segments).
- Designing the GDS (Amadeus) instead of **your** carrier inventory.

## Sources

- [Passenger name record — Wikipedia](https://en.wikipedia.org/wiki/Passenger_Name_Record) — accessed 2026-12-11
- [Computer reservation system — Wikipedia](https://en.wikipedia.org/wiki/Computer_reservation_system) — accessed 2026-12-11
- [Global distribution system — Wikipedia](https://en.wikipedia.org/wiki/Global_distribution_system) — accessed 2026-12-11
- [Overbooking — Wikipedia](https://en.wikipedia.org/wiki/Overbooking) — accessed 2026-12-11
- [Design an Airline Central Reservation System — Chirag Hasija](https://chiraghasija.cc/posts/design-airline-central-reservation-system-design/) — accessed 2026-12-11
- [Hotel booking outline](system-design-hotel-booking.md) — sibling (room-nights, not PNRs)
- [Ticketmaster outline](system-design-ticketmaster.md) — sibling (named seats)
