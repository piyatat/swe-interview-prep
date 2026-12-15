# Random Pick with Weight — answer outline

**Prompt:** Positive weights `w`. `pickIndex()` returns index `i` with probability `w[i] / sum(w)`. Constructor once; many picks. (LeetCode 528)

This is **prefix sums + lower bound**, not [coding-randomized-set.md](coding-randomized-set.md) (uniform over a live set). Same binary-search shape as [coding-first-last.md](coding-first-last.md). Wikipedia [prefix sum](https://en.wikipedia.org/wiki/Prefix_sum).

## Probes

- Uniform `random()` then scan is O(n) per pick — constraints (`n` and calls up to 1e4) want **O(log n)** picks.
- Weights are **positive**; prefix is strictly increasing — that is why binary search is valid.
- Integer dart in `[1, total]` vs float in `[0, 1)` — floats invite off-by-eps at boundaries.
- Follow-up: **updates** to `w[i]` → Fenwick / segment tree, or rebuild if rare.

## Strong answer skeleton

1. **Clarify:** `w[i] >= 1`; independent picks with replacement; no updates in v1.
2. **Picture:** lay weights on a number line. `w = [1, 3, 2]` → prefix `[1, 4, 6]`. Index `i` owns `(prefix[i-1], prefix[i]]` (length `w[i]`).
3. **Dart:** uniform integer `t` in `{1, …, total}`. Owner is the **first** prefix `>= t` (`lower_bound` / `bisect_left`).
4. **Why exact:** `|slot i| = w[i]`, so `P(i) = w[i] / total` with no approximation.
5. **Complexity:** construct O(n) time / O(n) space; each pick O(log n).

## Sketch

```
# prefix[i] = w[0] + … + w[i]
# pick: t ~ Uniform{1, …, prefix[-1]}
# return smallest i with prefix[i] >= t

w = [1, 3, 2]   # prefix [1, 4, 6], total 6
t = 1        → 0
t in {2,3,4} → 1
t in {5,6}   → 2
```

If they draw `r` in `[0, total)` instead, search **first prefix `> r`** (`bisect_right`) — mixing the two conventions is the usual off-by-one.

## Mock narration (30 sec)

> “I precompute prefix sums so each index owns a segment of length equal to its weight. Each pick I draw an integer from 1 through the total and binary-search the first prefix at least that dart. Construction linear, pick log n, probabilities exact.”

## Common mistakes

- `random() * total` as a float, then `<= prefix[i]` with a fencepost.
- Linear scan after building prefix (works, fails the scaled bar).
- `randint(0, total)` inclusive of 0 **and** `>= prefix[i]` without shifting — index 0 never fires, or `total` is unreachable.
- Assuming weights can be zero / negative without restating the prefix invariant.
- Building a full alias table unprompted and then failing the lower-bound question.

## Follow-ups

- **Alias method (Vose):** O(n) preprocess, **O(1)** pick — mention if they ask “faster than log.”
- **Updates:** Fenwick on weights; pick becomes prefix-sum search on the tree.
- **Weighted random in a mutable set:** not 380 — see [coding-randomized-set.md](coding-randomized-set.md) follow-up.
- **Discrete distribution sampling** in libraries: still explain the prefix picture.

## Sources

- [528. Random Pick with Weight — LeetCode](https://leetcode.com/problems/random-pick-with-weight/) — accessed 2026-12-15
- [Prefix sum — Wikipedia](https://en.wikipedia.org/wiki/Prefix_sum) — accessed 2026-12-15
- [Binary search algorithm — Wikipedia](https://en.wikipedia.org/wiki/Binary_search_algorithm) — accessed 2026-12-15
- [Alias method — Wikipedia](https://en.wikipedia.org/wiki/Alias_method) — accessed 2026-12-15
