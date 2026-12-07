# Longest Repeating Character Replacement: Spend the Budget on the Outliers

*For a window, the cheapest target is its most frequent character: keep those copies and replace every other character. The window is feasible when `window_size - most_frequent <= k`. Grow right, shrink left only when that replacement bill exceeds the budget, and track the largest feasible window.*

Part of the [`leetcode/`](../) section. This is the next variable-size sliding window after [`31-longest-substring-without-repeating-characters`](../31-longest-substring-without-repeating-characters/). The window shape is the same; the validity rule changes from "all characters are unique" to "the non-majority characters fit in the replacement budget."

## The problem

> You are given a string `s` and an integer `k`. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most `k` times.
>
> Return the length of the longest substring containing the same letter you can get after performing the above operations.

```text
Example 1
Input:  s = "ABAB", k = 2
Output: 4
Explanation: Change both A's to B, or both B's to A.

Example 2
Input:  s = "AABABBA", k = 1
Output: 4
Explanation: The window "AABA" can become "AAAA" with one replacement.
             Other length-4 windows work as well.
```

The constraints are `1 <= s.length <= 10^5`, `s` consists only of uppercase English letters, and `0 <= k <= s.length`.

The target is a **substring**, so the answer is always a contiguous window. The replacements happen inside that window; characters outside it do not matter.

## The brute-force shape

There are `O(n^2)` substrings. For each one, count the characters, find the most frequent count, and check whether the non-majority characters fit in `k` replacements. Counting from scratch makes that `O(n^3)`; extending an existing count makes the enumeration `O(n^2)`.

`O(n^2)` is still too slow for `n = 10^5`. The repeated work is the same as in the previous sliding-window problem: every new starting index re-reads a suffix that the previous window already contained. A window that moves instead of restarting visits each character a constant number of times.

## The budget test

For a window of length `L`, let `f` be the frequency of its most frequent character. To make the whole window one letter:

- Keep the `f` copies of the most frequent character.
- Replace the other `L - f` characters with that letter.

So the minimum number of replacements is:

```text
needed = L - f
```

The window is feasible exactly when `needed <= k`.

Consider `"AABA"` with `k = 1`:

```text
counts: A = 3, B = 1
keep the three A's
replace the single B with A
needed = 4 - 3 = 1     -> feasible
```

Choosing `B` as the target would keep only one character and require three replacements. That is a worse use of the same budget.

## Why the most frequent character is the target

The most frequent character already gives the largest block of matching characters. If another character has frequency `c <= f`, choosing it as the target needs `L - c` replacements, which is at least `L - f`.

So the cheapest plan is always:

> Keep the majority character; replace the outliers.

This is the answer to why the algorithm does not try to replace the most frequent character. It is not spending budget on the character that already appears most often. It is spending budget on the characters that are **not** the target, and the majority gives the smallest number of those.

If two characters tie for the maximum frequency, either one can be the target; the replacement count is the same.

## The sliding window

Keep a window `[left, right]` and a frequency map for its characters.

1. Add `s[right]` to the window and increment its count.
2. Compute the minimum replacements: `window_size - mostFreq`.
3. While that value is greater than `k`, remove `s[left]` from the window and advance `left`.
4. Record the window length.

The loop condition is strict:

```text
while window_size - mostFreq > k:
```

Equality is valid because the operation can be performed **at most** `k` times. A window that needs exactly `k` replacements is still feasible. The loop stops when the replacement bill is `<= k`, not only when it is `< k`.

This is the shrink rule the original reasoning was looking for: keep removing from the left while the window needs more than `k` replacements; stop as soon as it needs `k` or fewer.

## The `mostFreq` subtlety

The code updates `mostFreq` with only the character that just entered:

```python
mostFreq = max(count[s[right]], mostFreq)
```

It does not scan every count. It does not need to. Before adding `s[right]`, the other frequencies were unchanged, so only `s[right]`'s count can become a new maximum.

During the shrink loop, counts only decrease. Removing a character cannot create a larger maximum, so there is no reason to update `mostFreq` downward. The commented-out line in the original solution:

```python
# mostFreq = max(mostFreq, count[s[left]])
```

would not lower the value either; it compares the historical maximum with a count that just decreased.

This means `mostFreq` is a **historical maximum**, not necessarily the maximum frequency of the current window. That distinction is important.

### The current window is not always truly valid

Consider `s = "AAB"` with `k = 0`:

```text
right = 1: window "AA"       mostFreq = 2    longest = 2
right = 2: add 'B'           window "AAB"   length 3
           3 - 2 = 1 > 0     remove 'A'
           window "AB"        length 2
           2 - 2 = 0 <= 0    stop
```

The window `"AB"` is not actually feasible for `k = 0`; it needs one replacement. The historical `mostFreq = 2` is left over from `"AA"`. But the length `2` was already achieved by the valid window `"AA"`, so recording `2` again cannot overestimate the answer.

This is the precise version of "we do not need a validity check after the while loop":

- The code does not guarantee that every maintained window is valid.
- It guarantees that `longest` is the length of a valid window.
- When `mostFreq` is stale, the window is stuck at a length already achieved. It cannot grow to a new best while the historical maximum is stale. Every attempt to add another character recreates the over-budget length that forced the previous shrink, so the loop removes it again.
- When the window does grow to a new best, `mostFreq` matches the current window's maximum, so the new length is feasible.

So the update:

```python
longest = max(longest, right - left + 1)
```

is safe even though the current window can be stale. It either records a new feasible best or repeats the previous best.

If you wanted every maintained window to be strictly valid, the while condition would need to use the current window's maximum, recomputing it as characters leave. That costs extra work and is not necessary for the answer. The historical maximum is the optimization that makes the one-pass window inexpensive.

### Why the window length never decreases

Before adding a character, the window length `L` satisfies `L - mostFreq <= k`. After adding, the length is `L + 1`. If that violates the budget, removing one character returns the length to `L`, which already satisfied the condition with the same or a larger `mostFreq`. So one removal is enough to restore the algorithm's condition.

That is why the window length is non-decreasing, and why the `while` loop actually performs at most one removal per `right` step in this version. An `if` would be equivalent here, but the `while` states the budget condition directly and remains correct if the maximum is maintained differently.

## The code

```python
from collections import defaultdict

class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        count = defaultdict(int)

        left = 0
        mostFreq = 0
        longest = 0
        n = len(s)

        for right in range(0, n):
            count[s[right]] += 1

            # Historical maximum, not necessarily the current window's maximum.
            mostFreq = max(count[s[right]], mostFreq)

            # Shrink until the replacement bill fits the budget.
            while (right - left + 1 - mostFreq) > k:
                count[s[left]] -= 1
                left += 1

            longest = max(longest, right - left + 1)

        return longest
```

`defaultdict(int)` gives a missing character a count of `0`, so the first increment needs no special case. The map may keep zero-count keys after characters leave the window; they are harmless because future increments start from zero.

`longest` starts at `0`. A one-character window needs no replacements, so the smallest non-empty answer is `1`.

The length is `right - left + 1` because the window is inclusive. The maximum is updated after the shrink, so the recorded length is the window the loop just finished repairing.

## Dry run on `"AABABBA"`, `k = 1`

| `right` | Character | `left` after shrink | Window | `mostFreq` | Length - `mostFreq` | `longest` |
| --- | --- | --- | --- | --- | --- | --- |
| `0` | `A` | `0` | `"A"` | `1` | `0` | `1` |
| `1` | `A` | `0` | `"AA"` | `2` | `0` | `2` |
| `2` | `B` | `0` | `"AAB"` | `2` | `1` | `3` |
| `3` | `A` | `0` | `"AABA"` | `3` | `1` | `4` |
| `4` | `B` | `1` | `"ABAB"` | `3` | `1` | `4` |
| `5` | `B` | `2` | `"BABB"` | `3` | `1` | `4` |
| `6` | `A` | `3` | `"ABBA"` | `3` | `1` | `4` |

The answer is `4`, first reached by `"AABA"` at `right = 3`.

At `right = 4`, the maintained window `"ABAB"` needs two replacements for `k = 1`, even though the table's condition says `1`. The historical `mostFreq = 3` is still coming from `"AABA"`. The length is still `4`, which was already feasible, so the answer does not change.

At `right = 5`, the new `B` raises the current `B` count to `3`, so `mostFreq` is fresh again and `"BABB"` is feasible. At `right = 6`, the window becomes stale again at length `4`. The best remains the earlier valid `4`.

## Cost

**Time is `O(n)`.** `right` visits each index once. `left` moves forward only, so it advances at most `n` times across the whole run. Even if the while loop ran multiple times per character, the total number of removals is bounded by `n`.

**Space is `O(1)`** under the stated alphabet: at most 26 uppercase letters are keys. For an arbitrary alphabet with `σ` distinct characters, the map uses `O(σ)` space.

## Edge cases

- If `k >= n`, the whole string can be made one character, so the answer is `n`.
- If `k = 0`, the answer is the longest run of one repeated character; the window shrinks whenever a different character enters.
- If all characters are the same, the window never shrinks and the answer is `n`.
- If all characters are distinct, the best window has length `min(n, k + 1)`: keep one target and replace the other `k` characters.
- A single character returns `1`, regardless of `k`.
- Ties for the most frequent character are fine; either target uses the same `L - f` replacements.
- The budget can be larger than the window needs. The while loop simply does not run.

## Mistakes

**Trying to replace the most frequent character.** The most frequent character is the target, not the thing being changed. Replacing it would spend budget on the character that already contributes the most matches.

**Using `>= k` instead of `> k` in the while condition.** A window needing exactly `k` replacements is valid. Shrinking at equality throws away a feasible window.

**Scanning all frequencies to update `mostFreq`.** Only the entering character's count changed upward. Comparing that one count with the previous maximum is enough. Scanning everything is not incorrect, but it adds work.

**Trying to lower `mostFreq` during shrinking with `max(...)`.** That does not track the current maximum. If you need a live maximum, recompute it from the counts; the historical maximum is intentionally left alone.

**Claiming the current window is always valid.** With the historical maximum, it may not be. `"AAB"` with `k = 0` leaves `"AB"` while `mostFreq` is still `2`. The answer is correct because `longest` only records lengths that have already been achieved by a valid window or that are feasible when the maximum is refreshed.

**Updating `longest` before shrinking.** That can record an over-budget window. The update belongs after the while loop.

**Restarting the window at `right` after a violation.** That discards characters that can still belong to the best window. Shrink from the left instead, keeping the suffix that fits the budget.

**Assuming the alphabet has only two letters.** The example uses `A` and `B`, but the map and the formula work for all 26 uppercase letters.

## To remember

Keep the most frequent character and pay for the outliers. A window of length `L` with maximum frequency `f` is feasible when `L - f <= k`. Expand `right`, update the historical maximum with only the entering character, and shrink `left` while the bill exceeds the budget. Equality with `k` is allowed. The maintained window may be stale when `mostFreq` is historical, but `longest` remains the length of a valid window. Time is `O(n)`; space is `O(1)` for the 26-letter alphabet.
