# Roman to Integer — answer outline

**Prompt:** Map a Roman numeral string `s` (symbols `I V X L C D M`) to its integer. `s` is **valid** and in `[1, 3999]`. (LeetCode 13)

This is **add unless the next symbol is larger**, not a parser of arbitrary strings. Wikipedia [Roman numerals](https://en.wikipedia.org/wiki/Roman_numerals): usually largest-to-smallest; six subtractive pairs (`IV IX XL XC CD CM`). High-frequency easy that NeetCode 150 leaves out (sibling of [coding-longest-common-prefix.md](coding-longest-common-prefix.md)). Inverse of integer-to-Roman (greedy from 1000).

## Probes

- `"III"` → 3. `"LVIII"` → 58. `"MCMXCIV"` → 1994.
- Subtractive: current < next → **subtract** current (`IV` = 4, not 6).
- Problem **guarantees** a valid numeral — you do not reject `"IC"` unless they drop the guarantee.
- Right-to-left is the same rule: add, and if this value < the previous (already added) value, subtract **twice** this value (or subtract instead of add).
- Map of 7 symbols is O(1) space, not “a hash map so it is O(n) extra.”

## Strong answer skeleton — look-ahead

1. **Clarify:** valid input; only the six subtractive pairs appear; length ≤ 15.
2. `val[ch]` for the seven symbols.
3. Left to right: if `i+1` exists and `val[s[i]] < val[s[i+1]]`, `ans -= val[s[i]]`; else add.
4. **Complexity:** O(n) time, O(1) extra.

Right-to-left variant: start `ans = val[last]`; walking left, add if `≥` previous, else subtract. Avoids a lookahead index.

## Sketch

```
def romanToInt(s):
  val = {"I":1,"V":5,"X":10,"L":50,"C":100,"D":500,"M":1000}
  ans = 0
  for i, ch in enumerate(s):
    v = val[ch]
    if i + 1 < len(s) and v < val[s[i + 1]]:
      ans -= v
    else:
      ans += v
  return ans
```

`"IX"` → 9. `"XL"` → 40. `"MMMCMXCIX"` → 3999.

## Mock narration (30 sec)

> “Roman is additive left to right except six subtractive pairs. I’ll look at the next symbol: if it is larger, I subtract this one; otherwise I add. One pass, constant extra space.”

## Common mistakes

- Always adding (`"IV"` → 6).
- Reading `s[i+1]` without a bounds check.
- Special-casing each pair (`if s[i:i+2]=="IV"`) and missing `IX` / `CM`.
- Parsing with regex or converting via an `int` base.
- Assuming NeetCode 150 coverage — Top Interview 150 still asks this.

## Follow-ups

- **Integer to Roman (12):** greedy from the 13 tokens (`M, CM, D, CD, …, I`).
- **Validate** a numeral: only those six subtractive pairs; no `IIII`.
- **Four vs `IIII` on clocks:** some faces still use `IIII` — not this problem.

## Sources

- [13. Roman to Integer — LeetCode](https://leetcode.com/problems/roman-to-integer/) — accessed 2026-12-07
- [Roman to Integer — NeetCode](https://neetcode.io/solutions/roman-to-integer) — accessed 2026-12-07
- [Roman numerals — Wikipedia](https://en.wikipedia.org/wiki/Roman_numerals) — accessed 2026-12-07
