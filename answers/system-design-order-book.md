# Order book / matching engine — system design outline

**Prompt:** Design a **matching engine**: clients submit limit / market orders and cancels; the venue produces **trades** and a public book. Price-time (FIFO) priority.

**Not** [system-design-payment.md](system-design-payment.md) (post-trade ledger / settlement). **Not** a brokerage UI. Company flavor: [../companies/robinhood.md](../companies/robinhood.md), [../companies/citadel-securities.md](../companies/citadel-securities.md). Wikipedia [order book](https://en.wikipedia.org/wiki/Order_book); CME [FIFO](https://www.cmegroup.com/education/articles-and-reports/overview-what-makes-ags-markets-work.html); LMAX [single-thread matcher](https://martinfowler.com/articles/lmax.html).

**First minute:** one **in-memory book per instrument**, **one writer thread** per book. Matching is **not** a distributed consensus problem inside the hot path.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Limit + market; cancel; optional amend | Deterministic: same command log → same trades |
| Partial fills; remainder rests (limit) or cancels (market / IOC) | Hot path: µs–ms, not RPC-per-order |
| Trades + market data (top of book / depth) | Crash: rebuild from snapshot + journal |
| Client order id for idempotent retry | Pre-trade risk **outside** the matcher |

Out of v1 unless asked: opening auction, pro-rata allocation, implieds, dark pools, clearing.

## Name the jobs (do not mash the layers)

| Piece | Job |
| --- | --- |
| **Gateway / session** | Auth, sequence per client, reject garbage |
| **Pre-trade risk** | Fat-finger, credit — **before** a sequence number |
| **Sequencer / journal** | Total order of commands for this instrument |
| **Matcher** | Mutate the book; emit trades |
| **Market data** | Snapshot + deltas; **never** block the matcher |

Wikipedia: **bids** (buys) vs **asks** (sells); **top of book** = highest bid / lowest ask; **spread**; a **crossed** book should not sit open (those orders already matched).

## High-level — journal then apply

```
Client → gateway → risk
  accepted → append command log (seq n)
Matcher thread (one per symbol):
  read n → match or rest → emit trade events + book deltas
Outputs: execution reports; market-data publisher (separate consumers)
Crash: load snapshot @ seq k, replay journal k+1…
```

Fowler on LMAX: **in-memory** business logic on **one thread**; durability is the **input event log** (plus snapshots). Scale by **partitioning instruments**, not by locking one book.

## Deep dives

### Book layout (price-time)

Per side: ordered price levels (tree / skip list, or tick-indexed array if the range is bounded). Bids high→low, asks low→high. Each level: **FIFO** queue (doubly linked list). Hash map `orderId → node` for O(1) cancel.

CME FIFO: at one price, **oldest resting order fills first**. Incoming **aggressor** walks the opposite side while prices **cross**. Trade price = **resting** order’s price (incoming limit is a cap/floor, not a “I pay my limit” promise). Market remainder: cancel (IOC-style) unless they ask otherwise.

Amend: **qty down** usually keeps time priority; price change / qty up = **cancel + new** (CME: qty increase, price change, or account change **re-queues**).

### Why one thread

Two threads matching one symbol still need a total order of arrival — that **is** the sequencer. Locks on every level buy you nothing if time priority is the product. Busy symbol: pin a core; do not shard one ticker without changing fairness.

### Outputs and recovery

Journal **before** (or atomically with) apply. Snapshot periodically. Hot standby replays the same log. Client retries use **client order id**. Market data is a **downstream consumer** of the output log so a slow ticker plant cannot stall matching. CME: while a match event runs, the book is **locked**; cancels wait until that aggressor finishes.

## Common mistakes

- SQL / Redis as the live book.
- Matching at the incoming limit when a better rest is there.
- No `orderId` map → cancel scans the book.
- Sharding one symbol’s book across nodes and hand-waving time priority.
- Putting market-data fanout on the matcher thread.

## Sources

- [Order book — Wikipedia](https://en.wikipedia.org/wiki/Order_book) — accessed 2026-12-18
- [How CME Group Ag Markets Operate — FIFO / CLOB](https://www.cmegroup.com/education/articles-and-reports/overview-what-makes-ags-markets-work.html) — accessed 2026-12-18
- [Supported Matching Algorithms — CME Globex (FIFO)](https://cmegroupclientsite.atlassian.net/wiki/spaces/EPICSANDBOX/pages/457218479/Supported+Matching+Algorithms) — accessed 2026-12-18
- [The LMAX Architecture — Martin Fowler](https://martinfowler.com/articles/lmax.html) — accessed 2026-12-18
