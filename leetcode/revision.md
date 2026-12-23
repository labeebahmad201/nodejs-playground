# Revision Notes

Quick observations from revision passes: the mistake, the fix, and the useful detail to remember. Full explanations stay in each problem's README.

## LeetCode 20: Valid Parentheses

Problem: [Valid Parentheses](./02-valid-parentheses/)

```python
elif stack[-1] != close_to_open[char]:
    return False
else:
    stack.pop()  # omitted in my attempt
```

- **Mistake:** Forgot `stack.pop()` in the matching branch. Matched openings stayed on the stack, so even `"()"` returned `False`.
- **Cause:** The plan mentioned popping, but the code only checked the top match. Under time pressure I skipped the small dry run that would have caught it.
- **Fix:** Pop on every match. Recheck the four outcomes: `"()"` pops cleanly, `")"` fails on an empty stack, `"([)]"` fails on a top mismatch, and `"("` fails on a leftover stack.
- **Good insight — `dict.values()`:** `open_brackets = close_to_open.values()` returns a live `dict_values` view — not a list/array and not the dictionary itself. `char in open_brackets` checks values without building a list; `char in close_to_open` checks keys. The view supports iteration and `in`, is not indexable, and its membership scans values; for a small three-entry map that is fine, but use a `set` or reverse map for large or hot lookups.
- **Check next time:** Trace `"()"` and one nested valid case before finishing, and confirm every branch performs its state change.

## LeetCode 155: Min Stack

Problem: [Min Stack](./01-min-stack/)

```python
minimum = value if not self.stack else min(self.stack[-1][1], value)
self.stack.append((value, minimum))
```

- **Good insight — snapshot the minimum:** each frame stores `(value, min_so_far)`, computed from the new value and the previous top's minimum. `getMin()` reads the top frame's snapshot; `pop()` reveals the previous snapshot, so every operation stays O(1).
- **Python detail — empty list operations:** `[].pop()` raises `IndexError: pop from empty list`, and `[][-1]` raises `IndexError: list index out of range`. LeetCode guarantees `pop`, `top`, and `getMin` are called on a non-empty stack, so this solution needs no empty guards; just know the failure mode if adding them.
