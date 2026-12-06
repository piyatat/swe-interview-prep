# Longest Common Prefix — answer outline

**Prompt:** Given an array of strings `strs`, return the **longest prefix shared by every string**. If they share nothing at the start, return `""`. (LeetCode 14)

This is **column-by-column agreement**, not a substring search and not [coding-trie.md](coding-trie.md) unless they ask for many queries. Wikipedia [Trie](https://en.wikipedia.org/wiki/Trie): a prefix tree *is* the generalization; for one shot, a vertical scan is enough. High-frequency easy (crackedprep 2026: ~60 companies) that NeetCode 150 leaves out. Sibling of [coding-valid-anagram.md](coding-valid-anagram.md) (fingerprint the whole string) — here order **and** position 0 matter.

## Probes

- Empty string in the list → `""` immediately (a prefix cannot be longer than the shortest word).
- One string is a prefix of the others (`["ab","a"]`) → `"a"`, not `"ab"`.
- No shared first letter (`["dog","racecar","car"]`) → `""`.
- Sorting then comparing **first vs last** is correct; say the extra O(n log n).
- Trie is the follow-up for **repeated** prefix queries, not the default.

## Strong answer skeleton — vertical scan

1. **Clarify:** prefix (start of every string), not longest common **substring**; charset; empty entries.
2. Walk index `i` from 0. Character `c = strs[0][i]`. If any string is shorter than `i+1` or `strs[j][i] != c`, return `strs[0][:i]`.
3. If the loop finishes, `strs[0]` itself is the prefix (it was shortest or tied).
4. **Complexity:** O(S) time where S is total characters compared (≤ n · min-len); O(1) extra space.

Horizontal variant: start with `prefix = strs[0]`; shrink while the next string does not start with it. Same bound; early-out when prefix becomes empty.

Sort variant: after lex sort, only first and last can disagree the most — compare those two. Extra sort cost.

## Sketch

```
def longestCommonPrefix(strs):
  if not strs: return ""
  for i, c in enumerate(strs[0]):
    for s in strs[1:]:
      if i == len(s) or s[i] != c:
        return strs[0][:i]
  return strs[0]
```

`["flower","flow","flight"]` → `"fl"`. `["dog","racecar","car"]` → `""`. `["a"]` → `"a"`.

## Mock narration (30 sec)

> “A common prefix is the same character in the same column of every string. I’ll walk index 0, 1, 2… and stop at the first mismatch or the end of the shortest word. Linear in the characters I actually look at; no extra structure unless they want many queries.”

## Common mistakes

- Returning a **substring** that appears in the middle (`"flow"` / `"low"` is not a prefix).
- Forgetting the empty-string / shortest-word stop (`["ab","a"]` → `"ab"`).
- Building a trie for a one-shot query and claiming it is asymptotically better (still O(S)).
- Comparing every pair instead of one column (or first vs last after sort).
- Assuming NeetCode 150 coverage — this one is often asked anyway.

## Follow-ups

- **Trie (208):** [coding-trie.md](coding-trie.md) — insert all, walk while a node has exactly one child and is not a word end.
- **Implement strStr / find index:** first occurrence of a *pattern*, not a shared prefix.
- **LCP of two strings after sort:** only the extremes; still prove the others sit in between.

## Sources

- [14. Longest Common Prefix — LeetCode](https://leetcode.com/problems/longest-common-prefix/) — accessed 2026-12-06
- [Longest Common Prefix — NeetCode](https://neetcode.io/solutions/longest-common-prefix) — accessed 2026-12-06
- [Trie — Wikipedia](https://en.wikipedia.org/wiki/Trie) — accessed 2026-12-06
- [NeetCode 150 list (company counts) — crackedprep](https://crackedprep.com/dsa-sheets/neetcode-150-questions) — accessed 2026-12-06
