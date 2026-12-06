# Ad click aggregator — system design outline

**Prompt:** Design an **ad-click aggregation** pipeline: every click is counted; advertisers query counts (and top-N ads) at **1-minute** grain. Classic stream-processing hour.

**Not** [system-design-metrics.md](system-design-metrics.md) (gauges / cardinality police). **Not** [system-design-pubsub.md](system-design-pubsub.md) (you **use** a log). **Not** serving or targeting the ad. Wikipedia [Online advertising](https://en.wikipedia.org/wiki/Online_advertising) / [Click-through rate](https://en.wikipedia.org/wiki/Click-through_rate): a click is an **event**; billing needs a **correct count**, dashboards can lag a minute.

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Ingest `{event_id, ad_id, ts, user, ip, country}` | Peak ~10k clicks/s (ask); no silent drops |
| Per-ad count per minute; filter country / IP | Dashboard seconds-stale OK |
| Top-N ads in a window | **Billing** needs a reconciled total |
| Late events still land in the **click** minute | Dedup the same `event_id` |

Out of v1 unless asked: ad serving, bidding, fraud ML, conversion pixels, cross-device.

**Redirect vs log.** The user must leave for the advertiser **even if** the aggregator is slow — fire-and-forget the event (pixel / beacon / server log) **after** enqueue, not after the count is durable in OLAP.

## Estimation sketch (example)

10k peak clicks/s, ~1k average → ~100M events/day. Payload tens of bytes. Raw is cheap; **per-(ad, minute)** aggregates are the query store. 10M live ads × 1440 minutes is a large keyspace — do not put every raw click in the advertiser-facing SQL.

## High-level — two sinks

```
Click → beacon/log watcher → Kafka (partition by ad_id)
       → stream job (event-time 1-min tumbling window)
              → counts table  (ad_id, minute, count, dims)
              → top-N per minute (approx heap / count-min, then exact reduce)
Billing: same log → nightly / hourly batch reconcile (source of money truth)
```

Wikipedia [Apache Kafka](https://en.wikipedia.org/wiki/Apache_Kafka): the log is the **WAL**. Wikipedia [Stream processing](https://en.wikipedia.org/wiki/Stream_processing): windows on **event time**, not “when the worker woke up.”

## Deep dives

### Event time + watermarks, not processing time

A click at 12:00:59 that arrives at 12:01:20 still belongs to minute `12:00`. Hold the window open until a **watermark** says that minute is closed; late-but-allowed events update the minute; very-late go to a side output / next batch. Processing-time windows silently move billed clicks across the hour boundary.

### Map → aggregate → reduce

Wikipedia [MapReduce](https://en.wikipedia.org/wiki/MapReduce): Map cleans and routes by `ad_id`; Aggregate keeps an in-memory count per key for the open minute; Reduce merges partial top-N. Kafka partition-by-`ad_id` can skip a separate Map **if** the producer already keys correctly — say when you would still Map (dirty schema, re-key).

### Exactly-once vs “good enough”

Dashboard: at-least-once + **idempotent** sink on `(ad_id, minute, event_id)` or a HyperLogLog-free **count distinct of event_id** is enough. Billing: checkpoint source offset + operator state + sink in one commit, **or** accept duplicates in the stream and reconcile from the raw log at EOD. Do not claim exactly-once because “Kafka is durable.”

### Dedup

`event_id` (UUID from the client or edge) in a TTL cache / RocksDB state keyed by window. Retry of the pixel must not double-bill. Fraud (click farms) is a **different** filter — mention, do not design unless asked.

## Common mistakes

- Counting in the API request path (redirect latency, lost clicks on timeout).
- Processing-time 1-min buckets (late events billed to the wrong minute).
- One Postgres row per click at 10k/s with no log in front.
- Treating dashboard OLAP as the invoice.
- Skipping `event_id` (at-least-once consumer double-counts).
- Unbounded dimensions (`user_id` as a group-by) — that is metrics cardinality, worse here.

## Sources

- [Online advertising — Wikipedia](https://en.wikipedia.org/wiki/Online_advertising) — accessed 2026-12-06
- [Click-through rate — Wikipedia](https://en.wikipedia.org/wiki/Click-through_rate) — accessed 2026-12-06
- [MapReduce — Wikipedia](https://en.wikipedia.org/wiki/MapReduce) — accessed 2026-12-06
- [Stream processing — Wikipedia](https://en.wikipedia.org/wiki/Stream_processing) — accessed 2026-12-06
- [Apache Kafka — Wikipedia](https://en.wikipedia.org/wiki/Apache_Kafka) — accessed 2026-12-06
- [Design an Ad Click Aggregator — Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ad-click-aggregator) — accessed 2026-12-06
- [Design Ad-Click Aggregation — The HLD Handbook](https://hld.handbook.academy/curriculum/case-studies/ad-click-aggregation/) — accessed 2026-12-06
