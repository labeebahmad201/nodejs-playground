# Revision Notes

*Observations from re-solving problems: what went wrong, what clicked, and which edge cases exposed a weak spot. This is a running learning log, not a second solution manual. Problem mechanics stay in each problem's README, and shared corrections stay in [common mistakes](./common-mistakes.md).*

Each entry separates an implementation mistake from the knowledge that worked. The goal is to carry the check into the next problem, not to rewrite the solution.

## Focus areas so far

- **Carry the plan into the matching branch.** When the reasoning says a data structure changes, the branch that recognizes the condition must perform that mutation. A match check without the state change is incomplete.
- **Dry-run before declaring done.** Trace at least one successful path and the failure edges. Under time pressure, spend the last minute checking the smallest cases; the missing step is often in the simplest valid input.
- **Know what Python returns.** A dictionary view is not a list and not the dictionary itself. Check the return type, what membership means on it, and whether it is live or a copy.

## LeetCode 20: Valid Parentheses

Problem: [Valid Parentheses](./02-valid-parentheses/) (LeetCode 20)

### What went wrong

In the plan, I said a matching closing bracket must pop the opening bracket so the next closing bracket can see what is underneath. In the implementation, the matching branch checked the top of the stack but did not pop it:

```python
elif stack[-1] != closeToOpen[char]:
    return False
else:
    # match, but stack.pop() is missing
    pass
```

That left every matched opening bracket in the stack. The final `return False if stack else True` then rejected even the simplest valid string:

```text
input: "()"
'(' -> push               stack = ['(']
')' -> matches '('        stack = ['(']   <-- should be []
end  -> stack is not empty -> returns False
```

The same omission makes `"()[]{}"` and `"([{}])"` return `False`, so this was not an edge-case failure. The core transition was missing.

### Why it slipped

- **Plan-to-code gap:** I could explain why `pop()` was needed, but I did not carry that step into the branch I wrote.
- **Dry-run gap:** Once the comparison matched, the branch felt finished, so I did not trace the stack after a successful match. Tracing `"()"` would have caught it immediately.
- **Time pressure:** I was moving quickly to finish the problem. The speed skipped the small verification step rather than saving work on the algorithm.

The lesson is not just "remember to pop." It is: after writing a branch that handles a match, ask **what state must change before continuing?** A condition that is recognized but never acted on leaves stale state behind.

### Good pieces to keep

- **Stack for the ordering rule.** Nested brackets close in the reverse order they open, so the most recent unmatched opening bracket must be on top.
- **Map from closing to opening.** `closeToOpen` lets a closing bracket ask directly for the opening type it needs.
- **Guard the empty stack before indexing.** `if not stack: return False` handles a closing bracket with nothing to close, and `stack[-1] != closeToOpen[char]` handles the wrong top type.
- **Check the final invariant.** At the end, every opening bracket must have been matched, so the stack must be empty. `return not stack` expresses that directly.
- **`dict.values()` can be checked with `in`.** This works without building a list:

  ```python
  openingBrackets = closeToOpen.values()
  if char in openingBrackets:
      stack.append(char)
  ```

  My earlier mental model was that `.values()` returned a list/array. The precise Python detail: `closeToOpen.values()` returns a **`dict_values` view** — not a `list`/array and not the dictionary itself. It supports iteration and membership, and it reflects the dictionary without copying. It is not indexable. Membership on the view tests **values**, while `char in closeToOpen` tests **keys**. For this three-entry bracket map, scanning the values is tiny; for a large or hot lookup, build a `set` of values or a reverse dictionary instead.

### Edge cases to revisit

| Input | What it checks | Expected |
| --- | --- | --- |
| `""` | Empty string; no obligations | `True` |
| `"()"` | The smallest successful match must pop | `True` |
| `"()[]{}"` | Adjacent pairs; stack must empty between pairs | `True` |
| `"([{}])"` | Nested pairs; popping reveals the next required open | `True` |
| `")"` / `"()}"` | Closing bracket with an empty stack | `False` |
| `"([)]"` | Top of stack has the wrong type | `False` |
| `"("` / `"(()"` | Opening brackets left unmatched at the end | `False` |
| `"(){}}{"` | Extra closing bracket after earlier pairs matched | `False` |

### Focus for next time

- After writing each branch of a stack or map loop, write down the state change: push on open, pop on a valid close, return early on an invalid close.
- Trace `"()"` and one nested case before calling the implementation done. They check the happy path and the state transition.
- When a branch recognizes a match, do not let the match check stand in for the action that follows it.
- When using a Python container method, confirm what it returns: `dict.values()` is a view, `dict.keys()` is a key view, and neither is a list. Test `type(...)`, membership, indexing, and mutation visibility when the distinction matters.
- Under time pressure, keep the final few seconds for the smallest failing-case check. The missing operation here was exposed by the first valid input, not by a complicated edge case.
