# Flatten Binary Tree to Linked List — answer outline

**Prompt:** Given `root`, flatten the tree into a “linked list” **in place**: each node’s `right` is the next node in **pre-order**, and every `left` is `null`. Same `TreeNode` type — do not allocate a new list of nodes. Empty tree stays empty. (LeetCode 114)

This is **pre-order relink**, not invert and not serialize-to-string. Cousin of [coding-invert-binary-tree.md](coding-invert-binary-tree.md) (pointer rewires) and [coding-linked-list.md](coding-linked-list.md) (the result *is* a list). Wikipedia [tree traversal](https://en.wikipedia.org/wiki/Tree_traversal): pre-order is root → left → right. NeetCode 150 trees box.

## Probes

- Pre-order, not in-order. `[1,2,5,3,4,null,6]` → `1-2-3-4-5-6` with all lefts null.
- Extra O(n) array of nodes then rewire is correct but usually a shrug; they want **O(1) extra** besides the recursion stack, or true Morris O(1).
- You may **not** use the node’s `val` as a next pointer. Relink `left` / `right` only.
- Follow-up: O(1) extra memory (ignore output list).

## Strong answer skeleton — reverse post-order

Walk **right, then left, then node**. Keep `prev` = head of the list built so far (the already-flattened tail in reverse visit). At `node`: `node.left = None`; `node.right = prev`; `prev = node`.

Pre-order flattened is the reverse of a right-then-left walk, so this stitches the chain in one pass. Θ(n) time, O(h) stack.

## Sketch (prev pointer)

```
prev = None
def walk(node):
  nonlocal prev
  if not node: return
  walk(node.right)
  walk(node.left)
  node.left = None
  node.right = prev
  prev = node
walk(root)
```

## Strong answer skeleton — splice (explicit)

1. Flatten left subtree and right subtree.
2. If left is empty, done (right is already the tail).
3. Else: find the **rightmost** of the flattened left; hang the old right there; move left to `root.right`; `root.left = None`.

Same pre-order. Easy to draw; easy to blow O(n) finding the tail on every node if you scan from `root` each time — cache the tail or use the `prev` walk.

## Follow-up — Morris-style O(1) extra

While `cur`: if `cur.left` is null, step `cur = cur.right`. Else find the **rightmost** node in the left subtree (the pre-order predecessor of `cur.right`). Set `pred.right = cur.right`, then `cur.right = cur.left`, `cur.left = None`, `cur = cur.right`. Each edge is walked a constant number of times → Θ(n), extra pointers only. Same threading idea as Wikipedia’s Morris in-order, but the splice is pre-order flatten.

## Mock narration (30 sec)

> “I need pre-order as a right-only chain. I’ll walk right then left and prepend onto a `prev` pointer so each node’s right becomes the already-flattened suffix. That’s n time and height stack. If they want true constant extra, I’ll Morris-splice: hang the original right off the left subtree’s rightmost, then rotate left up to right.”

## Common mistakes

- In-order flatten (BST sort) — wrong order.
- Forgetting to null `left` (cycles, or “list” that is still a tree).
- Splicing but losing the original right pointer.
- Recursing after moving pointers and visiting the same nodes twice.
- Copying values into new nodes (identity / extra alloc).

## Follow-ups

- **Invert tree (226):** [coding-invert-binary-tree.md](coding-invert-binary-tree.md) — swap, don’t chain.
- **Serialize (297):** [coding-serialize-tree.md](coding-serialize-tree.md) — encode, don’t mutate into a list.
- **Populating next-right pointers (116):** level-order `next`, not pre-order `right`.

## Sources

- [114. Flatten Binary Tree to Linked List — LeetCode](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/) — accessed 2026-12-13
- [Flatten Binary Tree to Linked List — NeetCode](https://neetcode.io/solutions/flatten-binary-tree-to-linked-list) — accessed 2026-12-13
- [Tree traversal — Wikipedia](https://en.wikipedia.org/wiki/Tree_traversal) — accessed 2026-12-13
