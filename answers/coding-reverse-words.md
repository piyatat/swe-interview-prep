# Reverse Words in a String — answer outline

**Prompt:** Reverse the **order of words** in `s`. A word is a maximal run of non-space characters. Collapse every gap (leading, trailing, repeated spaces) to a **single** space in the result. (LeetCode 151)

This is **word-order reverse + whitespace normalize**, not [coding-valid-palindrome.md](coding-valid-palindrome.md) (chars, ignore junk) and not [coding-rotate-array.md](coding-rotate-array.md) (index block move — but the same **reverse primitive**). LeetCode **Top Interview 150** strings box; NeetCode 150 leaves it out. Wikipedia [in-place algorithm](https://en.wikipedia.org/wiki/In-place_algorithm): reverse-and-trim can overwrite the buffer.

## Probes

- `"  hello world  "` → `"world hello"` — drop padding.
- `"a good   example"` → `"example good a"` — collapse interior doubles.
- One word, already clean → identity.
- Follow-up: **O(1) extra** if the language gives a mutable buffer (Java `char[]`, C++ `string`). Python `str` is immutable — say you would reverse on a list of chars.

## Strong answer skeleton — split / collect

1. **Clarify:** word tokens only; charset (letters/digits/space on LC); empty input is out of constraints (“at least one word”).
2. Scan, collect words (skip spaces), reverse the list, join with `' '`.
3. Two-pointer collect from the **end**: walk `i` left, skip spaces, then copy `[l, i]` as the next output word. Same O(n), no reverse-of-list.
4. **Complexity:** Θ(n) time; O(n) extra for the output string (required unless they give a mutable buffer).

## Sketch (collect then reverse)

```
words = s.split()          # whitespace split already drops extras
return " ".join(reversed(words))
```

Interview languages differ on `split`. If you may not use it, write the scan: `i = 0`; while `i < n`: skip spaces; `j = i`; while `j < n` and not space: `j += 1`; append `s[i:j]`; `i = j`.

## Strong answer skeleton — in-place (mutable buffer)

Same idea as rotate-array’s three reversals, plus a compact:

1. Reverse the **entire** buffer.
2. Reverse **each word** (now in the right order, letters backwards).
3. **Compact:** write pointer copies words with a single space between; truncate trailing junk.

Θ(n) time, O(1) extra besides the buffer. Wikipedia’s in-place reverse is the inner loop.

## Mock narration (30 sec)

> “I need last word first and exactly one space between words. I’ll scan tokens, ignoring extra spaces, then reverse the token list and join. If they want constant extra on a mutable string, I’ll reverse the whole buffer, reverse each word, then compact.”

## Common mistakes

- Using language `split(' ')` that **keeps** empty strings from double spaces, then joining those empties.
- Reversing **characters** (`"blue is sky eht"`).
- Leaving leading/trailing space on the result.
- Claiming O(1) extra in Python while allocating a new `str` anyway.
- Assuming NeetCode 150 coverage — this one still shows up (SAP loops list “reverse words”).

## Follow-ups

- **Reverse words III (557):** reverse **letters inside** each word, keep order.
- **Rotate array (189):** [coding-rotate-array.md](coding-rotate-array.md) — reverse-all then reverse blocks, no whitespace.
- **Valid palindrome (125):** [coding-valid-palindrome.md](coding-valid-palindrome.md) — skip non-alnum, don’t tokenize.

## Sources

- [151. Reverse Words in a String — LeetCode](https://leetcode.com/problems/reverse-words-in-a-string/) — accessed 2026-12-14
- [In-place algorithm — Wikipedia](https://en.wikipedia.org/wiki/In-place_algorithm) — accessed 2026-12-14
- [LeetCode Top Interview 150](https://leetcode.com/studyplan/top-interview-150/) — accessed 2026-12-14
