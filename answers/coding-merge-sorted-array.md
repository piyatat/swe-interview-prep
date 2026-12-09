# Merge Sorted Array — answer outline

**Prompt:** `nums1` length `m + n` holds `m` sorted values then `n` zeros. `nums2` holds `n` sorted values. Merge into `nums1` **in place**, still non-decreasing. Do not return a new array. (LeetCode 88)

This is **array merge from the back**, not [coding-merge-two-lists.md](coding-merge-two-lists.md) (splice list nodes) and not [coding-merge-k-lists.md](coding-merge-k-lists.md) (heap of k heads). Wikipedia [merge algorithm](https://en.wikipedia.org/wiki/Merge_algorithm): two sorted runs combine in linear time; the interview twist is the **tail buffer** so you need no extra O(m) copy. Top Interview 150 opener; NeetCode two-pointers.

## Probes

- `n = 0`: no-op. `m = 0`: copy `nums2` into `nums1`.
- Zeros in `nums1[m:]` are **capacity**, not data — never treat them as keys.
- Duplicates stay; `>` vs `>=` only changes which run wins a tie (either is fine).
- Follow-up: O(m + n) time, O(1) extra — sorting after copy is the brute they ding.

## Strong answer skeleton — three pointers from the end

1. **Clarify:** in-place in `nums1`; both prefixes already sorted; `m`/`n` are counts, not `len`.
2. **Brute:** `nums1[m:] = nums2`; `sort` — O((m+n) log (m+n)), wastes the sorted gift.
3. **Forward merge** into a new array is correct but **not** in-place.
4. **Optimal:** `i = m-1`, `j = n-1`, `write = m+n-1`. Repeatedly write the **larger** of `nums1[i]` / `nums2[j]` at `write`, then step that pointer and `write`.
5. When `j` exhausts, the leftover `nums1[0..i]` is already in place. When `i` exhausts first, drain `nums2` into the front.
6. **Complexity:** O(m + n) time, O(1) extra.

Filling from index 0 would overwrite unread `nums1` values. The open tail is the reason you walk **right to left**.

## Sketch

```
i, j, w = m - 1, n - 1, m + n - 1
while j >= 0:
  if i >= 0 and nums1[i] > nums2[j]:
    nums1[w] = nums1[i]
    i -= 1
  else:
    nums1[w] = nums2[j]
    j -= 1
  w -= 1
```

`[1,2,3,0,0,0]`, `m=3`, `[2,5,6]`, `n=3` → `[1,2,2,3,5,6]`. Empty `nums2` never enters the loop.

## Mock narration (30 sec)

> “nums1 already has a hole at the end, so I merge from the right. Three indices: last live nums1, last nums2, and the write head. Each step I write the larger value and step that source. When nums2 is drained, anything left in nums1 is already sorted.”

## Common mistakes

- Merging left-to-right in `nums1` (clobbers unread values).
- Looping `while i >= 0 and j >= 0` and forgetting to copy leftover `nums2` when `m = 0`.
- Using `len(nums1)` as `m` (the tail zeros are not part of the run).
- Returning a new list despite “modify `nums1` in place.”
- Calling `sort` and calling it optimal.

## Follow-ups

- **Merge two sorted lists (21):** same pick-smaller idea on nodes — [coding-merge-two-lists.md](coding-merge-two-lists.md).
- **Merge k lists (23):** heap or pairwise — [coding-merge-k-lists.md](coding-merge-k-lists.md).
- **Merge intervals:** sort + sweep, not this merge — [coding-merge-intervals.md](coding-merge-intervals.md).

## Sources

- [88. Merge Sorted Array — LeetCode](https://leetcode.com/problems/merge-sorted-array/) — accessed 2026-12-09
- [Merge Sorted Array — NeetCode](https://neetcode.io/solutions/merge-sorted-array) — accessed 2026-12-09
- [Merge algorithm — Wikipedia](https://en.wikipedia.org/wiki/Merge_algorithm) — accessed 2026-12-09
