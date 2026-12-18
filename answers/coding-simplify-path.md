# Simplify Path — answer outline

**Prompt:** Absolute Unix path (always starts with `/`). Return the **canonical** path: single slashes, no trailing slash except root, no `.` / `..` components. `//` collapses; `.` is stay; `..` is parent (root’s parent is root); `...` is an ordinary name. (LeetCode 71)

Stack models “undo last directory.” Cousin of [coding-valid-parentheses.md](coding-valid-parentheses.md) (stack of unmatched opens) and [coding-decode-string.md](coding-decode-string.md) (nested tokens). Wikipedia [Path (computing)](https://en.wikipedia.org/wiki/Path_(computing)): `/` delimiter, `.` working dir, `..` parent.

## Probes

- `/../` → `/` (never climb above root).
- `//` and trailing `/` vanish without a special case if you split.
- `...` / `....` / `..a` are **names** — compare with `==`, not `startswith("..")`.
- Empty after simplify is `/`, not `""`.

## Strong answer skeleton

1. **Clarify:** absolute only on LC; relative paths are a different problem (`os.path.normpath` semantics).
2. Split on `/`. Empty pieces are the leading slash, `//`, and a trailing slash — **skip**.
3. Stack of directory names:
   - `""` or `"."` → skip
   - `".."` → pop if the stack is non-empty, else no-op
   - else → push (including `"..."`)
4. Join with `/` and prefix `/`. Empty stack → `"/"`.
5. **Complexity:** one pass over the string → O(n) time, O(n) extra.

`split` already did the slash rules. Interviewers watch you write three extra cases for `//` and then miss `...`.

## Sketch

```
# "/a/./b/../../c/" → ["/","a",".","b","..","..","c",""] after split
# stack: c  →  "/c"

def simplifyPath(path):
  stack = []
  for part in path.split("/"):
    if part == "" or part == ".":
      continue
    if part == "..":
      if stack:
        stack.pop()
    else:
      stack.append(part)
  return "/" + "/".join(stack)
```

Character-by-character variant (mention): scan until `/`, same three-way on the token; append a sentinel `/` so the last name flushes. Same complexity.

## Mock narration (30 sec)

> “Split on slash so empty pieces eat repeats. Stack of names: skip empty and dot, pop on double-dot if anything is there, push everything else including three dots. Join with one slash and a leading slash. Root stays `/`.”

## Common mistakes

- `part.startswith("..")` so `...` pops.
- Popping an empty stack (`/../`) or crashing instead of a no-op.
- Returning `""` for root, or a trailing `/` on a non-root path.
- Treating this as regex substitution of `//` in a loop — `..` still needs the stack.

## Follow-ups

- **Relative paths:** leading `..` must stay; LC is absolute only.
- **Windows:** `\` vs `/`, drive letters — [Path (computing)](https://en.wikipedia.org/wiki/Path_(computing)).
- **POSIX:** consecutive `/` count as one except an implementation-defined `//` prefix.

## Sources

- [71. Simplify Path — LeetCode](https://leetcode.com/problems/simplify-path/) — accessed 2026-12-18
- [Path (computing) — Wikipedia](https://en.wikipedia.org/wiki/Path_(computing)) — accessed 2026-12-18
- [Simplify Path — NeetCode](https://neetcode.io/solutions/simplify-path) — accessed 2026-12-18
