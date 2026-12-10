# Remove Duplicates from Sorted Array — answer outline

**Prompt:** `nums` is sorted **non-decreasing**. In-place, keep each distinct value **once** (stable order) in the prefix; return `k` = that length. The tail after `k` may be anything. (LeetCode 26)

This is **read/write two pointers on a sorted run**, not [coding-move-zeroes.md](coding-move-zeroes.md) (stable partition of zeros) and not [coding-merge-sorted-array.md](coding-merge-sorted-array.md) (merge two runs from the back). Wikipedia [in-place algorithm](https://en.wikipedia.org/wiki/In-place_algorithm): extra memory is O(1). Top Interview 150 arrays; NeetCode two-pointers.

## Probes

- Sorted is a **gift**: duplicates are adjacent. Unsorted would need a set (O(n) extra) or a sort first.
- Return `k`; do **not** `pop` / resize. Judge only reads `nums[:k]`.
- `k = 1` on a single element; all equal → `k = 1`; already unique → `k = n`.
- Follow-up: at most **two** copies (LC 80) — same write pointer, count a run.

## Strong answer skeleton — write pointer

1. **Clarify:** in-place; first `k` unique and sorted; extra space O(1).
2. **Brute:** `sorted(set(nums))` then copy back — extra O(n), wastes adjacency.
3. **Optimal:** `w = 1`. Scan `r` from 1. If `nums[r] != nums[r-1]` (or `!= nums[w-1]`), write at `w` and `w += 1`.
4. First index is always kept, so `w` starts at 1.
5. **Complexity:** O(n) time, O(1) extra.

## Sketch

```
w = 1
for r in 1..n-1:
  if nums[r] != nums[r - 1]:
    nums[w] = nums[r]
    w += 1
return w
```

`[1,1,2]` → `k=2`, prefix `[1,2,_]`. `[0,0,1,1,1,2,2,3,3,4]` → `k=5`, prefix `[0,1,2,3,4,…]`.

## Mock narration (30 sec)

> “Sorted means duplicates sit in a run. I keep index 0, then walk a read pointer. Whenever I see a value different from the previous, I write it at the next unique slot and step the write pointer. Return that write index as k.”

## Common mistakes

- Allocating a new list / set and calling it in-place.
- Comparing to `nums[w]` instead of the last **kept** value after you already advanced `w`.
- Returning `n` or `len(set)` without mutating `nums`.
- Shrinking the array (Python `del`) — the judge does not require that.
- Forgetting `n = 1` (loop never runs; `w` stays 1).

## Follow-ups

- **Remove duplicates II (80):** allow two copies — count the run or `nums[r] != nums[w-2]`.
- **Move zeroes (283):** same write pointer, different predicate — [coding-move-zeroes.md](coding-move-zeroes.md).
- **Remove element (27):** write when `!= val` (unsorted OK).

## Sources

- [26. Remove Duplicates from Sorted Array — LeetCode](https://leetcode.com/problems/remove-duplicates-from-sorted-array/) — accessed 2026-12-10
- [Remove Duplicates From Sorted Array — NeetCode](https://neetcode.io/solutions/remove-duplicates-from-sorted-array) — accessed 2026-12-10
- [In-place algorithm — Wikipedia](https://en.wikipedia.org/wiki/In-place_algorithm) — accessed 2026-12-10
