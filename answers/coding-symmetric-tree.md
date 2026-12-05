# Symmetric Tree — answer outline

**Prompt:** Given the `root` of a binary tree, return whether it is a **mirror of itself** (symmetric around the center). Corresponding mirrored positions must both be missing or hold the **same value**. (LeetCode 101)

This is **crossed lockstep DFS**, cousin of [coding-same-tree.md](coding-same-tree.md) (compare left with left, **not** mirrored) and [coding-invert-binary-tree.md](coding-invert-binary-tree.md) (mutate vs compare). Wikipedia [Binary tree](https://en.wikipedia.org/wiki/Binary_tree) / [Tree traversal](https://en.wikipedia.org/wiki/Tree_traversal). Blind 75 / NeetCode 150 trees box.

## Probes

- Empty / single-node tree → true (both sides missing).
- Mirror means **outer with outer, inner with inner**: `left.left` vs `right.right`, `left.right` vs `right.left`.
- `[1,2,2,null,3,null,3]` is **false** — both `3`s hang on the same side.
- Recursion vs explicit stack of **pairs** — same O(n); say the bound.
- Do **not** invert the tree then call `same(root, inverted)` unless you copied first (in-place invert destroys the original).

## Strong answer skeleton — mirrored DFS

1. **Clarify:** binary tree (not BST); null children matter; values may repeat.
2. Helper `mirror(a, b)`: both null → true; one null → false; `a.val != b.val` → false.
3. Recur `mirror(a.left, b.right) and mirror(a.right, b.left)`.
4. Start `mirror(root.left, root.right)` (null root → true).
5. **Complexity:** O(n) time; O(h) recursion or O(n) worst stack.

Iterative: stack of pairs; pop; skip both-null; fail on one-null or value mismatch; push `(left.left, right.right)` and `(left.right, right.left)`.

## Sketch

```
def isSymmetric(root):
  def mirror(a, b):
    if a is None and b is None: return True
    if a is None or b is None or a.val != b.val: return False
    return mirror(a.left, b.right) and mirror(a.right, b.left)
  return root is None or mirror(root.left, root.right)
```

`[1,2,2,3,4,4,3]` → true. `[1,2,2,null,3,null,3]` → false. `[1]` → true.

## Mock narration (30 sec)

> “A tree is symmetric if the left subtree is a mirror of the right. I’ll walk two nodes at once: same value, then left with the other’s right and right with the other’s left. Both missing is fine; one missing is not.”

## Common mistakes

- Using `same-tree` pairing (`left` with `left`) — that is LC 100.
- Checking only values on each level (ignores which child slot they occupy).
- Reading `.val` before the null check.
- Inverting in place, then comparing to the original (now gone).
- Claiming O(1) extra space while using recursion on a skew tree.

## Follow-ups

- **Same Tree (100):** [coding-same-tree.md](coding-same-tree.md) — no crossing.
- **Invert (226):** [coding-invert-binary-tree.md](coding-invert-binary-tree.md) — swap children, then this check is `same(left, inverted right)` on a **copy**.
- **Iterative BFS:** queue of pairs; same crossed enqueue.
- Return a witness pair that first broke the mirror.

## Sources

- [101. Symmetric Tree — LeetCode](https://leetcode.com/problems/symmetric-tree/) — accessed 2026-12-05
- [Symmetric Tree — NeetCode](https://neetcode.io/solutions/symmetric-tree) — accessed 2026-12-05
- [Binary tree — Wikipedia](https://en.wikipedia.org/wiki/Binary_tree) — accessed 2026-12-05
- [Tree traversal — Wikipedia](https://en.wikipedia.org/wiki/Tree_traversal) — accessed 2026-12-05
