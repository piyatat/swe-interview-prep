# Sort List — answer outline

**Prompt:** Given `head` of a singly linked list, return the list sorted **ascending**. Keep every node (duplicates stay). Empty list → empty. Follow-up: **O(n log n) time and O(1) extra memory**. (LeetCode 148)

This is **merge sort on pointers**, not “dump to array and `sort`.” Array + sort is O(n) extra and usually a shrug, not the point. Reuse [coding-merge-two-lists.md](coding-merge-two-lists.md) as the combine step. Wikipedia [merge sort](https://en.wikipedia.org/wiki/Merge_sort): lists already give O(1) splices; the array-style “need extra buffer to merge” argument does **not** apply. NeetCode linked-list / Top Interview 150.

## Probes

- Why merge sort, not quicksort? No random access; partitioning a list is messy; merge is pointer rewires.
- Split: slow/fast so `slow` is the **last node of the left half** — cut `slow.next = None` or you recurse forever.
- Recursion uses **O(log n) stack**. The follow-up wants **bottom-up** (iterative) merge sort.
- Stable? Merge that prefers the left node on ties is stable.

## Strong answer skeleton — top-down merge sort

1. **Clarify:** non-decreasing; in-place pointer rewires; n up to ~5e4 so O(n²) insertion sort is a trap.
2. **Base:** `not head or not head.next` → return head.
3. **Mid:** `slow, fast = head, head.next`. While `fast and fast.next`: `slow = slow.next`; `fast = fast.next.next`. `slow` is the node **before** the second half.
4. **Cut:** `right = slow.next`; `slow.next = None`. Recurse both halves. Merge.
5. **Merge:** dummy + tail, same as merge-two-lists. O(n log n) time, O(log n) stack.

## Sketch (top-down)

```
def sortList(head):
  if not head or not head.next: return head
  slow, fast = head, head.next
  while fast and fast.next:
    slow, fast = slow.next, fast.next.next
  right, slow.next = slow.next, None
  return merge(sortList(head), sortList(right))
```

`[4,2,1,3]` splits `[4,2]` / `[1,3]` → `[2,4]` / `[1,3]` → `[1,2,3,4]`.

## Follow-up — bottom-up O(1) extra

Count `n`. Dummy in front of `head`. For `step = 1, 2, 4, …` while `step < n`: walk the list, repeatedly **split** the next `step` nodes as left, next `step` as right, merge, stitch onto `tail`. Each pass is O(n); `log n` passes. Extra memory: a handful of pointers (ignore the output list itself).

## Mock narration (30 sec)

> “Linked lists have no indexing, so I’ll merge-sort. Slow/fast finds the midpoint; I cut the list, sort each half, and splice with the same dummy-tail merge as merge-two-lists. That’s n log n with log n stack. If they want true constant extra, I’ll switch to bottom-up and merge adjacent runs of size 1, 2, 4.”

## Common mistakes

- Forgetting to **null-terminate** the left half (infinite recursion / cycle).
- Fast starting at `head` instead of `head.next` → uneven split on even n (still works, just unbalanced).
- Sorting values into a new list of nodes (identity / extra alloc).
- Insertion sort “it’s linked so n² is fine” — constraints say no.
- Bottom-up: losing the remainder when the last run is shorter than `step`.

## Follow-ups

- **Merge two sorted lists (21):** [coding-merge-two-lists.md](coding-merge-two-lists.md) — the combine.
- **Merge k sorted lists (23):** [coding-merge-k-lists.md](coding-merge-k-lists.md).
- **Sort an array:** you *can* use extra memory; different problem.
- **Insertion sort list (147):** O(n²); mention as the “I only know one sort” fallback.

## Sources

- [148. Sort List — LeetCode](https://leetcode.com/problems/sort-list/) — accessed 2026-12-12
- [Sort List — NeetCode](https://neetcode.io/solutions/sort-list) — accessed 2026-12-12
- [Merge sort — Wikipedia](https://en.wikipedia.org/wiki/Merge_sort) — accessed 2026-12-12
