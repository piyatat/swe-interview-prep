# Intersection of Two Linked Lists — answer outline

**Prompt:** Given heads `headA` and `headB` of two singly linked lists, return the **node** where they intersect (same object), or `null` if they never share a node. Lists keep their original structure. No cycles. (LeetCode 160)

This is **identity, not value**. Two nodes with `val == 8` can be different objects — only a shared reference counts. Not [coding-linked-list.md](coding-linked-list.md) (reverse / Floyd cycle) and not [coding-merge-two-lists.md](coding-merge-two-lists.md) (splice by value). Wikipedia [linked list](https://en.wikipedia.org/wiki/Linked_list): a node is a pointer; intersection is a **Y**, not a value match. NeetCode linked-list / Top Interview 150.

## Probes

- Intersection means **same memory**, not equal `val`.
- Follow-up: **O(m + n) time, O(1) extra** — hash set of nodes is the easy O(n) space.
- No cycles (stated). If cycles were allowed, Floyd first.
- Do **not** mutate `next` (reverse one list to mark).

## Strong answer skeleton — two pointers switch heads

1. **Clarify:** return the node; lists may differ in prefix length; `null` if disjoint.
2. **Brute:** for each node in A, walk B — O(mn).
3. **Hash:** put every node of A in a set; walk B — first hit. O(m+n) time, O(m) space.
4. **Align lengths:** compute `lenA`, `lenB`; advance the longer by `|lenA-lenB|`; walk together until `a is b`.
5. **Switch-head (same idea, no lengths):** `a, b = headA, headB`. While `a is not b`: `a = a.next if a else headB`; `b = b.next if b else headA`. Each pointer walks `prefix + common + other_prefix`. They meet at the join **or** both become `null`.
6. **Complexity:** O(m+n) time, O(1) extra.

## Sketch

```
a, b = headA, headB
while a is not b:
  a = a.next if a else headB
  b = b.next if b else headA
return a   # node or None
```

`A = [4,1]→[8,4,5]`, `B = [5,6,1]→[8,4,5]` meet at the `8` object. Disjoint lists: both pointers hit `null` on the second pass and stop.

## Mock narration (30 sec)

> “Intersection is a shared node, not equal values. I’ll walk two pointers. When one hits null I send it to the other list’s head. That equalizes the prefix lengths without counting. They meet at the join, or both at null if there isn’t one. Linear time, constant space.”

## Common mistakes

- Comparing `a.val == b.val` (false join on duplicate values).
- Hashing values instead of **nodes**.
- Forgetting the `null` switch — pointers never equalize.
- Mutating `next` or reversing a list (structure must stay).
- Assuming the join value is unique (example 1: both lists have a `1` that is **not** the join).

## Follow-ups

- **Linked list cycle II (142):** Floyd, then from head — [coding-linked-list.md](coding-linked-list.md).
- **Merge two sorted lists (21):** splice by value, new chain — [coding-merge-two-lists.md](coding-merge-two-lists.md).
- **Get intersection of two arrays:** values + set, different problem.

## Sources

- [160. Intersection of Two Linked Lists — LeetCode](https://leetcode.com/problems/intersection-of-two-linked-lists/) — accessed 2026-12-11
- [Intersection of Two Linked Lists — NeetCode](https://neetcode.io/solutions/intersection-of-two-linked-lists) — accessed 2026-12-11
- [Linked list — Wikipedia](https://en.wikipedia.org/wiki/Linked_list) — accessed 2026-12-11
