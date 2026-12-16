# Swap Nodes in Pairs — answer outline

**Prompt:** Singly linked list. Swap every two adjacent nodes and return the new head. You **must not** change node values — only `next` pointers. Odd leftover node stays. (LeetCode 24)

This is **k = 2** of [coding-reverse-k-group.md](coding-reverse-k-group.md), but they usually want the **three-pointer dummy dance**, not a generic reverse-k helper. Cousin of [coding-linked-list.md](coding-linked-list.md) (whole-list reverse). Wikipedia [linked list](https://en.wikipedia.org/wiki/Linked_list).

## Probes

- Empty / one node / odd tail: identity on the leftover.
- Swapping **values** is a fail if they said “nodes themselves.”
- Recursion is O(n) stack; iterative O(1) extra is the usual bar.
- Dummy so the first pair has a predecessor — same reason as reverse-k.

## Strong answer skeleton

1. **Clarify:** singly linked; `n` in `[0, 100]` on LC; values stay on nodes.
2. Dummy → `head`. `prev` = dummy (node **before** the unswapped pair).
3. While `prev.next` and `prev.next.next` exist:
   - `a = prev.next`, `b = a.next`, `rest = b.next`.
   - Relink: `a.next = rest`, `b.next = a`, `prev.next = b`.
   - Advance: `prev = a` (now the tail of the swapped pair).
4. **Complexity:** each node visited once → O(n) time, O(1) extra space.

Order of the three assignments matters. Save `rest` (or set `a.next = b.next`) **before** `b.next = a`, or you cycle.

## Sketch

```
# dummy -> 1 -> 2 -> 3 -> 4
#          a    b
# after: dummy -> 2 -> 1 -> 3 -> 4
#                      prev

def swapPairs(head):
  dummy = ListNode(0, head)
  prev = dummy
  while prev.next and prev.next.next:
    a = prev.next
    b = a.next
    a.next = b.next
    b.next = a
    prev.next = b
    prev = a
  return dummy.next
```

Recursive shape (mention, don’t lead with it): if no pair, return `head`; `nxt = head.next`; `head.next = swapPairs(nxt.next)`; `nxt.next = head`; return `nxt`.

## Mock narration (30 sec)

> “Dummy in front of head so every pair has a predecessor. While two nodes remain I point the first at the rest of the list, the second at the first, and the predecessor at the second, then walk prev to the old first. Odd tail stays. Linear time, constant extra space.”

## Common mistakes

- Swapping `.val` and calling it done.
- Forgetting dummy → first head change is a special case that breaks.
- Setting `b.next = a` before saving `b.next` (cycle on 1–2).
- Advancing `prev` to `b` instead of `a` → infinite loop or skip.
- Recursing without stating the stack cost.

## Follow-ups

- **Reverse k-group:** probe a full group first — [coding-reverse-k-group.md](coding-reverse-k-group.md).
- **Swap in pairs of values** is a different (easier) problem; don’t volunteer it.
- **Odd-even list** (328): partition by index, not adjacent swaps.

## Sources

- [24. Swap Nodes in Pairs — LeetCode](https://leetcode.com/problems/swap-nodes-in-pairs/) — accessed 2026-12-16
- [Linked list — Wikipedia](https://en.wikipedia.org/wiki/Linked_list) — accessed 2026-12-16
- [Swap Nodes in Pairs — NeetCode](https://neetcode.io/solutions/swap-nodes-in-pairs) — accessed 2026-12-16
