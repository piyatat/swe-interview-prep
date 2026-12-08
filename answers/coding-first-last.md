# First and last position in a sorted array — answer outline

**Prompt:** Array `nums` sorted **non-decreasing**. Return the **first and last** index of `target`, or `[-1, -1]` if missing. Must be **O(log n)**. (LeetCode 34)

This is **two binary searches** (lower bound + upper bound), not “find one hit and scan out.” Sibling of [coding-binary-search.md](coding-binary-search.md) (rotated / search-on-answer) and [coding-find-min-rotated.md](coding-find-min-rotated.md) (one extremum). Duplicates are **consecutive** — that is the gift. NeetCode 150 binary-search box.

## Probes

- Empty array / missing target → `[-1, -1]`, not an exception.
- Single hit: `[i, i]`, not `[i, i+1]`.
- Whole array is `target`: still O(log n) — linear expand from mid is **O(n)** and fails the bar.
- “Non-decreasing” means duplicates; `lo < hi` vs `lo <= hi` mix-ups are the usual off-by-one.

## Strong answer skeleton — lower + upper bound

1. **Clarify:** sorted ascending; duplicates OK; missing → `[-1,-1]`; O(log n) required.
2. **Linear scan** is the fallback they will ding. Name it, then drop it.
3. **Lower bound:** first index `i` with `nums[i] >= target` (or `n`).
4. If `i == n` or `nums[i] != target`, return `[-1, -1]`.
5. **Upper bound:** first index `j` with `nums[j] > target`. Last hit is `j - 1`.
6. Return `[i, j - 1]`. Time O(log n), extra space O(1).

Same loop, different predicate: `>= target` vs `> target`. Do not copy-paste and forget to change the compare.

## Sketch

```
def bound(nums, target, strict):
  lo, hi = 0, len(nums)          # hi is exclusive
  while lo < hi:
    mid = lo + (hi - lo) // 2
    if nums[mid] > target or (not strict and nums[mid] >= target):
      hi = mid
    else:
      lo = mid + 1
  return lo

def searchRange(nums, target):
  i = bound(nums, target, strict=False)   # first >=
  if i == len(nums) or nums[i] != target:
    return [-1, -1]
  j = bound(nums, target, strict=True)    # first >
  return [i, j - 1]
```

`[5,7,7,8,8,10]`, target `8` → `[3,4]`. Target `6` → `[-1,-1]`.

## Mock narration (30 sec)

> “All copies of the target sit in one run. I binary-search the first index that is at least the target. If that cell is not the target, it is missing. A second search finds the first index strictly greater, so the last hit is one before that. Two log passes, no linear expand.”

## Common mistakes

- Find any `mid == target`, then walk left/right — O(n) when the array is all target.
- Using the same loop for both ends and returning `[mid, mid]`.
- Inclusive `hi = n-1` plus `mid+1` without a clear invariant (infinite loop or skipped ends).
- Returning `[i, j]` instead of `[i, j-1]` after an exclusive upper bound.
- Forgetting the empty-array case (`len == 0`).

## Follow-ups

- **Search insert position (35):** lower bound only; return `i` even if missing.
- **First Bad Version (278):** same lower-bound shape on a monotone `isBad`.
- **Koko / ship-in-D-days:** search **on the answer**, not the array — [coding-binary-search.md](coding-binary-search.md) Prompt B.
- **Count occurrences:** `(j - i)` after the two bounds.

## Sources

- [34. Find First and Last Position of Element in Sorted Array — LeetCode](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) — accessed 2026-12-08
- [Find First and Last Position — NeetCode](https://neetcode.io/solutions/find-first-and-last-position-of-element-in-sorted-array) — accessed 2026-12-08
- [Binary search algorithm — Wikipedia](https://en.wikipedia.org/wiki/Binary_search_algorithm) — accessed 2026-12-08
