# A/B testing / experimentation platform — system design outline

**Prompt:** Design an **A/B testing** platform: create experiments, assign users to variants, log exposures/conversions, and decide whether to ship. Optimizely / Google Experiments shaped.

**Not** [system-design-feature-flags.md](system-design-feature-flags.md) (toggle **eval** in microseconds). Flags can **deliver** a variant; this hour is **assignment + inference**. Wikipedia [A/B testing](https://en.wikipedia.org/wiki/A/B_testing): a randomized experiment plus a two-sample test, not “50% random() on each pageview.”

## Requirements (clarify first)

| Functional | Non-functional |
| --- | --- |
| Create experiment: hypothesis, variants, % traffic, primary + guardrail metrics | Assignment **< ~5 ms**, sticky, no Kafka on the read path |
| Deterministic variant for a user | Analytics can lag minutes; assignment cannot flicker |
| Exposure + conversion events; results (lift, CI, p / sequential bound) | 100s of concurrent experiments; events in the billions/day |
| Overlap policy: layers / mutual exclusion | Fail assignment → cached last variant or **control**, never 500 the product |
| Guardrail auto-pause; SRM alert | Peeking policy named up front |

Out of v1 unless asked: full UI builder, CUPED, heterogeneous treatment effects.

## Estimation sketch (example)

500M users, 1k experiments, ~500k assignment QPS: the hot path is **hash + in-memory config**, not a row per user. 50B events/day is an **async** log (see [system-design-pubsub.md](system-design-pubsub.md)), not the request path.

## High-level — split assignment from analytics

```
SDK / server
  → hash(user_id, experiment_id) → sticky variant   [sync, local]
  → emit exposure / conversion                      [async]
Admin: experiment config (Postgres) → snapshot to SDKs
Events → log / stream → warehouse (OLAP) → stats job + guardrail watcher
```

Trace a **page load** (hash, no network) and a **dashboard refresh** (batch aggregates) separately.

## Deep dives

### Sticky assignment

`bucket = hash(experiment_salt + unit_id) % 10000`. Gate on traffic %, then split variants with a **second** hash so adding a mutually exclusive neighbor does not reshuffle this experiment. Wikipedia: units must be **randomized**; `random()` per request is not an experiment. Salt change **reshuffles** — say that.

**Unit** is a product choice: user, device, account, or (marketplaces) **time×region**. DoorDash [switchback](https://careersatdoordash.com/blog/switchback-tests-and-randomized-experimentation-under-network-effects-at-doordash/): user-level A/B **leaks** when treatment and control share the same Dasher fleet.

### Layers (overlap)

Google [overlapping experiments](https://research.google/pubs/overlapping-experiment-infrastructure-more-better-faster-experimentation/): partition traffic **inside a layer** (at most one experiment per layer) so checkout-button and checkout-layout do not confound; **independent layers** (UI vs ranking) may overlap. Name the confound if two treatments share a user without a layer.

### Stats without peeking

Wikipedia: two-sample tests (Welch t / two-proportion z / Fisher) on a **pre-declared** metric. Checking p < 0.05 **every day** and stopping inflates false positives. Interview answers: fixed horizon, sequential bounds, or Bayesian decision rule — pick one. **SRM**: chi-square on assigned counts vs weights; a mismatch (bots, crashy treatment, bad redirect) **invalidates** the test — do not ship the lift.

## Common mistakes

- `GET /assign` on every request (you designed an outage magnet). Same fail as RPC-per-flag.
- `Math.random()` buckets (flicker; not a randomized **unit**).
- Treating this as [system-design-feature-flags.md](system-design-feature-flags.md) and skipping metrics / SRM / peeking.
- User-level tests on a **marketplace** dispatch change (use switchback / geo).
- Auto-shipping on a peeked p-value with no guardrails.

## Sources

- [A/B testing — Wikipedia](https://en.wikipedia.org/wiki/A/B_testing) — accessed 2026-12-08
- [Overlapping Experiment Infrastructure — Google Research](https://research.google/pubs/overlapping-experiment-infrastructure-more-better-faster-experimentation/) — accessed 2026-12-08
- [Switchback Tests … at DoorDash](https://careersatdoordash.com/blog/switchback-tests-and-randomized-experimentation-under-network-effects-at-doordash/) — accessed 2026-12-08
- [Design an A/B Testing Platform — The Design Round](https://thedesignround.com/system-design/problems/80-ab-testing-platform) — accessed 2026-12-08
- [Feature flags outline](system-design-feature-flags.md) — sibling, not a substitute
