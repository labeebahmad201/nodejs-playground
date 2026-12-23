# Revision Notes

Quick observations from revision passes: the mistake, the fix, and the useful detail to remember. Full explanations stay in each problem's README.

## Techniques

- **Binary search template (inclusive bounds):** set `left = 0`, `right = len(nums) - 1`; loop `while left <= right`; compute `mid = (left + right) // 2`. If `nums[mid] < target`, move `left = mid + 1`; if `nums[mid] > target`, move `right = mid - 1`. Sortedness is why each pointer moves: the comparison rules out `mid` and that entire side, and `mid ± 1` guarantees progress. Return `-1` after the loop. See [Binary Search](./04-binary-search/).
- **Truncate toward zero:** use `int(a / b)` or `math.trunc(a / b)` when the result must round toward zero for both signs (`int(2.6) == 2`, `int(-2.6) == -2`). `//` floors (`-7 // 2 == -4`) and `math.ceil` is not truncation. See [Evaluate RPN](./03-evaluate-rpn/).
- **LIFO matching — use a stack:** when the most recently opened item must be resolved first, scan left to right and keep unmatched items on a stack. In Valid Parentheses, the last opening bracket must close first, so each closing bracket only needs to match and pop the top. See [Valid Parentheses](./02-valid-parentheses/).
- **Stack for RPN/postfix evaluation:** operands can pile up before their operator appears, and the latest two are consumed first. Push each operand; on an operator, pop `right` then `left`, compute, and push the result. A valid expression leaves one value on the stack. See [Evaluate RPN](./03-evaluate-rpn/).
- **Precompute on write, not on query:** when we own incremental accumulation, store the derived answer as data arrives so queries don't rescan history. In Min Stack, each frame stores `(value, min_so_far)`; `getMin()` reads the top snapshot and `pop()` restores the previous one. See [Min Stack](./01-min-stack/).
- **Update a running optimum from the previous best:** to get a new min/max/optimum as values arrive, compare only the new value with the previous best, not all prior values; if there is no previous best, the new value is the best. In Min Stack, save that prefix best with each frame so popping restores it. See [Min Stack](./01-min-stack/).
- **Floyd's cycle detection — relative speed closes the gap:** once both pointers are inside a cycle, `fast` gains one node on `slow` per iteration, so the forward distance from `fast` to `slow` shrinks by 1 until it reaches 0 and they meet. Without a cycle, `fast` reaches `None`. This uses O(1) extra space; when checking before moving, start `slow = head` and `fast = head.next` so they are not already equal. See [Linked List Cycle](./05-linked-list-cycle/).
- **Visited set for cycle detection:** the non-Floyd alternative walks the list and stores node references in a set; revisiting the same node means a cycle. It is O(n) time and O(n) space; store node identities, not `.val`, because duplicate values are not cycles. See [Linked List Cycle](./05-linked-list-cycle/).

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

## LeetCode 150: Evaluate Reverse Polish Notation

Problem: [Evaluate Reverse Polish Notation](./03-evaluate-rpn/)

```python
for token in tokens:                 # iterate input, not stack
    ...
    right = stack.pop()              # first pop is the right operand
    left = stack.pop()
    stack.append(int(left / right))  # truncate toward zero
```

- **Mistake:** Looped over `stack` instead of `tokens` — a plan-to-code slip under speed, not a misunderstanding of RPN. The stack starts empty and is the workspace, not the input.
- **Fix:** Iterate `tokens` directly; pop `right` then `left` (the first pop is the right operand).
- **Good insight — `set` from a list:** `set(['+', '/', '-', '*'])` works: `set()` accepts any iterable, so no repeated `add` calls are needed. The set literal `{'+', '/', '-', '*'}` is shorter and avoids the temporary list; membership is average O(1).
- **Good insight — division truncates toward zero:** `int(left / right)` truncates (`int(2.6) == 2`, `int(-2.6) == -2`), while `//` floors (`-7 // 2 == -4`). `math.ceil` is not truncation (`ceil(2.6) == 3`, `ceil(-2.6) == -2`), and `ceil(int(x))` is redundant. Use `int(left / right)` or `math.trunc(left / right)`.
- **Check next time:** Trace the first token, test a negative division, and test a non-commutative expression like `["5", "3", "-"]`.

## LeetCode 704: Binary Search

Problem: [Binary Search](./04-binary-search/)

```python
while left <= right:          # inclusive range: check the last candidate
    mid = (left + right) // 2
    ...
    left = mid + 1            # skip tested mid; else right = mid - 1
```

- **Good insight — sortedness buys halving:** sorted `nums` plus O(log n) means compare `nums[mid]` and discard one side. Return the **index**, not the value, or `-1` after the loop if absent.
- **Loop condition matches the interval:** `right = len(nums) - 1` makes `[left, right]` inclusive, so use `left <= right`; a single remaining element still gets checked.
- **Exclude the checked midpoint:** `left = mid + 1` and `right = mid - 1` skip the tested `mid` and keep the range shrinking; keeping `mid` is only for variants that require it.
- **Python syntax:** I reached for `else if`; Python uses `elif`.
- **Check next time:** Trace `[5]` with target `5` and `3`, and test targets at the first and last indices.

## LeetCode 141: Linked List Cycle

Problem: [Linked List Cycle](./05-linked-list-cycle/)

```python
slow = head
fast = slow.next          # distinct: equality is checked before moving
while fast:
    if slow == fast:
        return True       # mistakenly returned False here
    slow = slow.next
    fast = fast.next.next if fast.next else None
```

- **Mistake:** Returned `False` in the `slow == fast` branch — a truthy-branch slip, not a pointer-logic error. Fix: return `True` when they meet; return `False` only when the loop ends.
- **Start on different nodes:** because this variant checks equality at the top before moving, starting both at `head` would falsely flag every non-empty list; use `fast = slow.next` (or check after moving).
- **Why they meet in a cycle:** once both enter the cycle, `fast` gains one node per iteration; the forward gap from `fast` to `slow` shrinks by 1 each step until 0. Without a cycle, `fast` reaches `None` and the loop exits.
- **Safe two-step:** `while fast` ensures `fast` exists; `fast.next.next if fast.next else None` guards the last node and also serves as the no-cycle exit.
- **Alternative — visited set:** store node references in a set; a repeat means a cycle. O(n) time/O(n) space; values can repeat in an acyclic list, so never track `.val`.
- **Check next time:** Test empty, single node without a cycle, single-node self-loop, `[1,2]` cycle, and duplicate values without a cycle; verify the meeting branch returns `True`.
