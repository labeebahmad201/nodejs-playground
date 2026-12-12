# Minimum Window Substring: Expand Until Valid, Shrink While Valid

*A fixed-size window cannot work here: the shortest window that contains every required character may also contain extra characters. Build the frequency map for `t`, expand `right` until the window satisfies every required count, then shrink `left` while it still does. Record the smallest valid window before each shrink, and keep shrinking even when the current window is not a new minimum — a smaller one may still be inside.*

Part of the [`leetcode/`](../) section. This is a variable-size window in the same family as [`31-longest-substring-without-repeating-characters`](../31-longest-substring-without-repeating-characters/) and [`32-longest-repeating-character-replacement`](../32-longest-repeating-character-replacement/). It is the variable-size counterpart to the fixed-size anagram window in [`33-permutation-in-string`](../33-permutation-in-string/).

## The problem

> Given two strings `s` and `t` of lengths `m` and `n` respectively, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. If there is no such substring, return the empty string `""`.
>
> The testcases will be generated such that the answer is unique.

```text
Example 1
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
```

```text
Example 2
Input:  s = "a", t = "a"
Output: "a"
```

```text
Example 3
Input:  s = "a", t = "aa"
Output: ""
Explanation: "a" contains only one 'a', but t needs two.
```

The constraints are `1 <= m, n <= 10^5`, and `s` and `t` consist of uppercase and lowercase English letters.

Problem link: [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) (LeetCode 76).

The phrase **including duplicates** is load-bearing. `t = "ABC"` needs one `A`, one `B`, and one `C`; `t = "AA"` needs two `A`s. A set is not enough because it throws away multiplicity. The frequency map is the right representation.

## Why a fixed window fails

A tempting first idea is to slide a window of exactly `len(t)` across `s`, the way [Permutation in String](../33-permutation-in-string/) slides a fixed-size anagram window. That finds an exact permutation of `t`, but it does not solve this problem.

For `s = "ADOBECODEBANC"` and `t = "ABC"`:

```text
t        = "ABC"        length 3
first valid window = "ADOBEC"   length 6
shortest window    = "BANC"     length 4
```

`"ADOBEC"` contains `A`, `B`, and `C`, but it also contains `D`, `O`, and `E`. It is valid even though it is longer than `t`. The answer `"BANC"` contains an extra `N` as well. There is no length-3 window in this string that is a permutation of `"ABC"`, so a fixed-size scan would find nothing.

The window size is not fixed. It is whatever is large enough to cover the required counts, and then whatever can be shrunk without losing them:

```text
grow right until the window is valid
shrink left while it is still valid
grow right again when it becomes invalid
```

That is the variable-size sliding-window pattern from [Longest Substring Without Repeating Characters](../31-longest-substring-without-repeating-characters/) and [Longest Repeating Character Replacement](../32-longest-repeating-character-replacement/), with a different validity rule.

## The window invariant

Keep two frequency maps:

- `tMap`: how many of each character the target requires.
- `windowMap`: how many of each character are currently inside `s[left:right + 1]`.

A window is **valid** when:

```text
for every character c in tMap:
    windowMap[c] >= tMap[c]
```

This is a one-directional containment test, not equality. The window may have extra characters, and it may have extra copies of a required character. It must not be missing any required count.

For `t = "ABC"`:

```text
tMap = {A: 1, B: 1, C: 1}

window "ADOBEC" -> {A: 1, B: 1, C: 1, D: 1, E: 1, O: 1}   valid
window "DOBEC"  -> {D: 1, O: 1, B: 1, E: 1, C: 1}          invalid (no A)
window "BANC"   -> {B: 1, A: 1, N: 1, C: 1}                valid
window "ANC"    -> {A: 1, N: 1, C: 1}                      invalid (no B)
```

The outer loop expands the right edge:

```text
while right < len(s):
    add s[right] to the window
    while the window is valid:
        record it if it is the smallest so far
        remove s[left] from the window
        left += 1
    right += 1
```

The inner loop is the part that turns a valid window into a **minimum** valid window. It removes characters from the left only while the window remains valid. The moment a removal would break the required counts, the loop stops, and the outer loop expands again.

## At least, not equal

The most important comparison in the problem is not:

```python
windowMap == tMap          # too strict
```

That asks for exactly the same characters with exactly the same counts. It rejects `"ADOBEC"` because of the extra `D`, `O`, and `E`.

The condition is:

```text
windowMap[c] >= tMap[c]    for every c in tMap
```

This allows:

- extra characters that are not in `t`, such as `N` in `"BANC"`;
- extra copies of characters that are in `t`, such as a second `A` when `t` needs one.

The extra copies are exactly what makes shrinking possible. The window can lose a copy of a required character as long as it still has the required number left.

Duplicates are why `len(windowMap) == len(tMap)` is also not enough. With `t = "AA"`, `tMap` has one key (`A`) with count `2`. A window with a single `A` has the same key set but the wrong count. The comparison has to be per character, not per key.

## The "A has at least B" helper

The original solution names the comparison directly:

```python
def aMapHasAtLeastB(a: dict[str, int], b: dict[str, int]) -> bool:
    for key in b:
        if not (a[key] >= b[key]):
            return False

    return True
```

The call is `aMapHasAtLeastB(windowMap, tMap)`, so `a` is the window's counts and `b` is the target's counts. The helper answers: does `a` have at least as many of every character that `b` requires?

The negated condition was the part that was hard to express. Read it in two steps:

```text
a[key] >= b[key]          A has at least B's count
not (a[key] >= b[key])    A has fewer than B's count
```

Returning `False` on the second line is the early exit. The same line can be written more directly as:

```python
if a[key] < b[key]:
    return False
```

The `not (a >= b)` form is the literal translation of "A does not have at least B"; the `a < b` form is the simpler equivalent. Either is correct. The important part is the direction of the comparison.

Two details make the helper work:

- **Iterate over `b`, not `a`.** Every required character must be checked. Extra characters in the window are allowed, so iterating over the window would incorrectly require every window character to appear in `t`.
- **Use `defaultdict(int)` (or check membership).** Reading `a[key]` for a required character that is absent from the window returns `0`, which fails `0 >= 1` without a separate `key in a` check. A plain `dict` would raise `KeyError`.

Zero-count entries left behind by shrinking are harmless here. Unlike the fixed-window anagram comparison, this helper never compares map sizes, so a zero entry does not need to be deleted.

## The code

```python
from collections import defaultdict


class Solution:
    def minWindow(self, s: str, t: str) -> str:
        left = 0
        n = len(s)
        right = 0  # not len(s) - 1: expand forward from the start

        minimum = float("inf")
        start = -1
        end = -1

        # How many of each character the target requires.
        tMap = defaultdict(int)
        for c in t:
            tMap[c] += 1

        # How many of each character the current window contains.
        windowMap = defaultdict(int)

        def aMapHasAtLeastB(a: dict[str, int], b: dict[str, int]) -> bool:
            for key in b:
                if not (a[key] >= b[key]):
                    return False
            return True

        while right < n:
            windowMap[s[right]] += 1

            # The window is valid: record it, then try to make it smaller.
            while aMapHasAtLeastB(windowMap, tMap):
                if (right - left + 1) < minimum:
                    minimum = right - left + 1
                    start = left
                    end = right

                # Remove the leftmost character before moving the left edge.
                windowMap[s[left]] -= 1
                left += 1

            # The window is no longer valid; take in another character.
            right += 1

        if start == -1 and end == -1:
            # No valid window was ever found.
            return ""

        # The end index is inclusive, so the slice needs end + 1.
        return s[start:end + 1]
```

The sentinels `start = end = -1` mean "nothing found yet". A real answer can start at index `0`, so `0` would not be a safe "not found" marker. Both sentinels are updated together, so checking either one would be enough; the original checks both.

`minimum` starts at `float("inf")` because any real window is smaller than infinity. It is only used for the comparison; the actual answer is reconstructed from `start` and `end`.

## Dry run on `s = "ADOBECODEBANC"`, `t = "ABC"`

```text
index:  0  1  2  3  4  5  6  7  8  9 10 11 12
char:   A  D  O  B  E  C  O  D  E  B  A  N  C
```

The target counts are `A = 1, B = 1, C = 1`.

| Event | Window | Length | Best after the event |
| --- | --- | --- | --- |
| Expand to `right = 5` | `"ADOBEC"` | 6 | `"ADOBEC"` (6) |
| Shrink to `left = 1` | `"DOBEC"` | 5 | invalid, stop shrinking |
| Expand to `right = 10` | `"DOBECODEBA"` | 10 | not smaller, no update |
| Shrink to `left = 5` | `"CODEBA"` | 6 | tie, no update |
| Shrink again | `"ODEBA"` | 5 | invalid, stop shrinking |
| Expand to `right = 12` | `"ODEBANC"` | 7 | not smaller, no update |
| Shrink to `left = 7` | `"DEBANC"` | 6 | tie, no update |
| Shrink to `left = 8` | `"EBANC"` | 5 | `"EBANC"` (5) |
| Shrink to `left = 9` | `"BANC"` | 4 | `"BANC"` (4) |
| Shrink to `left = 10` | `"ANC"` | 3 | invalid, stop shrinking |

The final answer is `"BANC"`.

The important rows are the ones where the window is valid but is **not** a new minimum. At `"CODEBA"` (length 6) and `"DEBANC"` (length 6), the code does not update the best, but it does not stop shrinking either. `"DEBANC"` shrinks to `"EBANC"` and then `"BANC"`, which is the actual minimum. A check that stopped the shrink loop as soon as the window was not smaller would miss it.

## Why the minimum check is inside the shrink loop

The order inside the loop matters:

```python
while aMapHasAtLeastB(windowMap, tMap):
    if (right - left + 1) < minimum:
        minimum = right - left + 1
        start = left
        end = right

    windowMap[s[left]] -= 1
    left += 1
```

The `while` condition guarantees that `s[left:right + 1]` is valid when the body runs. Record it first, while it is still valid, and then remove the left character.

If the check were moved outside the `while`, it would run after the shrink loop has stopped, which means after the last removal made the window invalid. It would be measuring the wrong window.

If the check were moved into the loop condition, like this:

```python
while aMapHasAtLeastB(windowMap, tMap) and (right - left + 1) < minimum:
```

the loop would stop as soon as a valid window is not smaller than the current minimum. That is too early. A valid window that is not smaller can still have a smaller valid window inside it. The only condition for continuing to shrink is validity; the minimum check is only for deciding whether to record the current window.

The comparison is strict (`<`) because the problem asks for a minimum, and the answer is guaranteed to be unique. An equal-length window is not an improvement. If ties were possible and any one of them was acceptable, `<=` would also work; it would keep the later window instead of the earlier one.

## Why keep shrinking after finding a smaller window

Finding a new minimum does not mean the current window is finished. The new minimum is the best so far, not necessarily the best possible.

At `"EBANC"` (length 5), the code records a new minimum and then removes the `E`. The remaining window is `"BANC"` (length 4), which is still valid, so it becomes the new minimum. Then removing the `B` leaves `"ANC"`, which is invalid, so the loop stops.

This is the general shape of a minimum-window shrink loop:

```text
while valid:
    maybe record
    remove one from the left
```

The loop is not "shrink until the current window is no longer an improvement." It is "shrink until the window is no longer valid." The improvement check only decides whether to update the answer.

## Cost

Let `n = len(s)`, `m = len(t)`, and `d` be the number of distinct characters in `t`.

- Building `tMap` takes `O(m)`.
- The `right` pointer visits each index of `s` once, so the outer loop has `O(n)` iterations.
- The `left` pointer only moves forward and is incremented at most `n` times in total, so the inner loop performs at most `n` removals across the whole run.
- Each call to `aMapHasAtLeastB` scans the keys of `tMap`, which is `O(d)`.

So the time is `O(n * d + m)`. Under the stated alphabet, `d <= 52` (uppercase and lowercase English letters), so `d` is a constant and the time is effectively `O(n + m)`. The space is `O(d)` for the two maps.

The observation that the frequency check is "26 times 2" is this constant: the map comparison does not grow with the length of `s`, only with the size of the target alphabet. If the alphabet were unbounded, the same algorithm would be `O(n * d)`; a `formed` counter that tracks how many requirements are currently satisfied could reduce each check to `O(1)`, but that is not needed for this problem.

## Edge cases

- **`len(s) < len(t)`.** There is no valid window. The maps never satisfy the target, and the sentinels stay `-1`, so the function returns `""`.
- **A target character missing from `s`.** `windowMap` never has it, `aMapHasAtLeastB` keeps failing, and the function returns `""`.
- **`t` has duplicates.** `t = "aa"` requires `windowMap["a"] >= 2`. A single `a` fails; the count comparison handles it.
- **A single-character answer at index `0`.** `start = 0` is a real result, which is why the "not found" sentinel is `-1`, not `0`.
- **Extra characters in the window.** They are allowed by the `>=` comparison. They only matter when the left edge removes a required character.
- **A tie for the minimum length.** The problem guarantees a unique answer. With `<`, the first minimum encountered is kept; with `<=`, the last would be kept. Either produces a minimum-length window, but the uniqueness guarantee removes the ambiguity.
- **`t` is non-empty by the constraints.** An empty `t` would make every window valid, including the empty window; the loop as written assumes at least one required key, so an empty target would need a separate early return.
- **Case matters.** `A` and `a` are different keys. No normalization is applied.

## Mistakes worth naming

**Starting `right` at `len(s) - 1`.** The outer loop would run once, add only the last character, and finish. For `"ADOBECODEBANC"` it never sees the `A` and `B`, so it returns `""`. Start at `0` and expand. See [starting the right pointer at the end of a sliding window](../common-mistakes.md#starting-the-right-pointer-at-the-end-of-a-sliding-window).

**Assuming the window has fixed size `len(t)`.** The shortest valid window can be longer than `t`; `"ADOBEC"` has length 6 and `"BANC"` has length 4 for a three-character target. The window grows until it is valid, then shrinks while it stays valid. See [assuming a minimum-window substring has a fixed size](../common-mistakes.md#assuming-a-minimum-window-substring-has-a-fixed-size).

**Comparing the maps for exact equality.** `windowMap == tMap` rejects windows with extra characters. The correct test is `windowMap[c] >= tMap[c]` for every required character. See [comparing window frequencies for exact equality](../common-mistakes.md#comparing-window-frequencies-for-exact-equality).

**Getting the "A has at least B" comparison backwards.** The helper must fail when `a[key] < b[key]`, not when `a[key] > b[key]`. Iterate over the target's keys, allow extra keys in the window, and let `defaultdict` supply `0` for a missing required character. See [writing "A has at least B" as a map comparison](../common-mistakes.md#writing-a-has-at-least-b-as-a-map-comparison).

**Putting the minimum check outside the valid-window loop.** If the check runs after the shrink loop, the window is already invalid. If it becomes part of the loop condition, the loop stops before a valid but not-smaller window can shrink into a smaller one. See [recording the minimum outside the valid-window loop](../common-mistakes.md#recording-the-minimum-outside-the-valid-window-loop).

**Incrementing `left` before decrementing the departing character.** `windowMap[s[left]] -= 1` must happen while `left` still points at the character being removed. Advancing first removes the wrong character and corrupts the window's counts.

**Using `right - left` for the length.** The window is inclusive, so the length is `right - left + 1`. A one-character window would otherwise have length `0`.

**Returning `s[start:end]`.** Python slices exclude the right endpoint, and `end` is an inclusive index. The slice must be `s[start:end + 1]`.

**Using a set instead of a frequency map.** A set cannot represent duplicates. `t = "aa"` and a window with one `a` have the same set but not the same counts.

**Assuming the first valid window is the answer.** The first valid window is only the first candidate. In `"ADOBECODEBANC"`, the first valid window is `"ADOBEC"` of length 6, but the answer is `"BANC"` of length 4. The shrink loop is what finds the minimum.

## To remember

Expand `right` until `windowMap` contains at least every count in `tMap`; then shrink `left` while that remains true. Record the window only when it is strictly smaller than the best so far, but keep shrinking even when it is not — a smaller valid window can still be inside. Use `windowMap[c] >= tMap[c]`, not map equality, and use a frequency map, not a set, because duplicates are part of the requirement. Start `right` at `0`, check the minimum before removing the left character, and return `s[start:end + 1]` with `-1` sentinels for the no-window case.
