# Permutation in String: Slide a Fixed-Size Anagram Window

*A permutation of `s1` is just an anagram of `s1`. In `s2`, that anagram must appear as a contiguous block of exactly `len(s1)` characters. Build the character counts for `s1`, then slide a window of that fixed size across `s2` and compare the counts.*

Part of the [`leetcode/`](../) section. This is the windowed version of [`23-valid-anagram`](../23-valid-anagram/), and a fixed-size cousin of the variable-size windows in [`31-longest-substring-without-repeating-characters`](../31-longest-substring-without-repeating-characters/) and [`32-longest-repeating-character-replacement`](../32-longest-repeating-character-replacement/).

## The problem

> Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`, or `false` otherwise.
>
> In other words, return `true` if one of `s1`'s permutations is a substring of `s2`.

```text
Example 1
Input:  s1 = "ab", s2 = "eidbaooo"
Output: true
Explanation: s2 contains "ba", which is a permutation of "ab".

Example 2
Input:  s1 = "ab", s2 = "eidboaoo"
Output: false
Explanation: No length-2 window has one 'a' and one 'b'.
```

The constraints are `1 <= s1.length, s2.length <= 10^4`, and both strings contain only lowercase English letters.

## The one-sentence idea

Build a frequency map for `s1`. Slide a window of exactly `len(s1)` across `s2`. If any window has the same frequencies, return `true`.

```text
target   = counts of s1
window   = counts of the first len(s1) characters of s2
if window == target: return true
slide one character at a time and compare again
```

That is the whole algorithm. The rest of the note explains why the window has a fixed size, how the slide works, and the one small bookkeeping detail that is easy to miss.

## Why the window size is fixed

If `s1 = "ab"`, every permutation of `s1` has exactly two characters: `"ab"` or `"ba"`.

- A window of length `1` cannot contain both characters.
- A window of length `3` contains an extra character, so it cannot be a permutation of a two-character string.

So the only possible window size is:

```text
window size = len(s1)
```

This is different from the earlier sliding-window problems:

| Problem | Window size | Why |
| --- | --- | --- |
| Longest substring without repeats | variable | Grow until a duplicate, then shrink |
| Character replacement | variable | Grow until the replacement budget is exceeded |
| Permutation in string | fixed | Every permutation of `s1` has exactly `len(s1)` characters |

Because the size is fixed, we do not need a "shrink while invalid" loop. We initialize one full window and then slide it one character at a time.

## What "same frequencies" means

Two strings are permutations when every character occurs the same number of times.

```text
s1 = "aab"     counts: a=2, b=1
s2 window "aba" counts: a=2, b=1     -> permutation
s2 window "abb" counts: a=1, b=2     -> not a permutation
```

A set is not enough. `"aab"` and `"abb"` contain the same set `{a, b}` but have different multiplicities. The counts are the part that matters.

Generating every permutation would be factorial and unnecessary. All permutations of `s1` have the same counts, so comparing counts checks all of them at once.

Since the input is lowercase English, there are at most 26 keys. Comparing two maps is therefore constant work, and the extra space is constant.

## Step by step

1. If `len(s1) > len(s2)`, return `false` immediately. A short string cannot contain a longer anagram.
2. Build `s1Map`, the target frequencies.
3. Fill the first window with the first `len(s1)` characters of `s2`.
4. Compare the window with the target.
5. Slide the window:
   - add the character entering on the right,
   - remove the character leaving on the left,
   - delete the leaving key if its count becomes zero,
   - compare again.
6. If no window matches, return `false`.

The initial window handles the substring starting at index `0`. Each slide moves the start by one, so every possible starting position is checked exactly once.

## Dry run

Use:

```text
s1 = "ab"
s2 = "eidbaooo"
```

The target counts are `{a: 1, b: 1}`.

```text
s2:   e   i   d   b   a   o   o   o
     [e   i]                 counts e=1, i=1     no
         [i   d]             counts i=1, d=1     no
             [d   b]         counts d=1, b=1     no
                 [b   a]     counts b=1, a=1     yes
```

The fourth window is `"ba"`, which has the same counts as `"ab"`, so the answer is `true`.

| Window | Counts | Match? |
| --- | --- | --- |
| `"ei"` | `e=1, i=1` | no |
| `"id"` | `i=1, d=1` | no |
| `"db"` | `d=1, b=1` | no |
| `"ba"` | `b=1, a=1` | yes |

The slide itself is just:

```text
"ei"  -- remove e, add d -->  "id"
"id"  -- remove i, add b -->  "db"
"db"  -- remove d, add a -->  "ba"
```

## The code

```python
from collections import defaultdict

class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        def equalsHM(aMap: dict[str, int], bMap: dict[str, int]) -> bool:
            if len(aMap) != len(bMap):
                return False

            for key in aMap:
                if bMap[key] != aMap[key]:
                    return False

            return True

        # s2 cannot contain a longer permutation of s1.
        if len(s1) > len(s2):
            return False

        s1Map = defaultdict(int)
        for i in range(len(s1)):
            s1Map[s1[i]] += 1

        left = 0
        right = 0

        windowFreq = defaultdict(int)

        # Fill the first window: s2[0:len(s1)].
        while right < len(s1):
            windowFreq[s2[right]] += 1
            right += 1

        if equalsHM(s1Map, windowFreq):
            return True

        # Slide the window one character at a time.
        while right < len(s2):
            outgoing = s2[left]
            incoming = s2[right]
            windowFreq[incoming] += 1   # add the new right character
            windowFreq[outgoing] -= 1   # remove the old left character

            # A zero-count key would make the maps look different by length.
            if windowFreq[outgoing] == 0:
                del windowFreq[outgoing]

            if equalsHM(s1Map, windowFreq):
                return True

            left += 1
            right += 1

        return False
```

`outgoing` and `incoming` name the two sides of the slide. Capturing `outgoing` before touching the map keeps the decrement and the zero check tied to the same character, rather than repeating `s2[left]` three times. `defaultdict(int)` makes a missing character start at `0`, so incrementing a new character needs no special case.

After the initial fill, `right` is the next character to add and `left` is the character about to leave. Each slide keeps the window size exactly `len(s1)`:

```text
window length = right - left
```

After the slide, both pointers advance by one, so the length stays the same.

The explicit `left` pointer is optional because the window size is fixed. When `right` is the incoming index, the outgoing index is `right - len(s1)`. Using `s2[right - len(s1)]` instead of `s2[left]` removes the second pointer and the need to keep it synchronized with `right`. See [Maintaining a separate left pointer in a fixed sliding window](../common-mistakes.md#maintaining-a-separate-left-pointer-in-a-fixed-sliding-window).

## Why zero-count keys must be deleted

`equalsHM` starts with:

```python
if len(aMap) != len(bMap):
    return False
```

A key with count `0` is still a key. If the window leaves a zero behind, `len(windowFreq)` can be larger than `len(s1Map)` even when the nonzero counts are identical.

Example:

```text
target:  {a: 1, b: 1}
window:  {a: 1, b: 1, c: 0}
```

The counts that matter are equal, but the lengths are `2` and `3`, so the comparison fails. Deleting the key when its count reaches zero keeps the map's keys equal to the characters actually in the window.

The deletion must happen after decrementing:

```python
outgoing = s2[left]
windowFreq[outgoing] -= 1
if windowFreq[outgoing] == 0:
    del windowFreq[outgoing]
```

Saving `outgoing` first is not strictly required because `left` does not move until after the deletion, but it makes the decrement and the zero check visibly refer to the same character. If you delete before decrementing, a character that still has copies in the window would disappear from the map.

## The `defaultdict` detail

The original comparison uses:

```python
if bMap[key] != aMap[key]:
```

With a `defaultdict`, reading a missing key inserts it at `0`. That still detects the mismatch, but it mutates `windowFreq` by adding a zero key.

In this problem that does not change the final answer: the inserted key is always a key from `s1Map`, and any real permutation window must contain every `s1Map` key. But the mutation makes the bookkeeping harder to reason about.

A cleaner version avoids the side effect:

```python
if bMap.get(key, 0) != aMap[key]:
    return False
```

`.get(key, 0)` returns zero for a missing key without inserting it. The rest of the logic stays the same.

## Why this is correct

The window always has size `len(s1)`. Therefore each window is exactly the kind of substring that could be a permutation of `s1`.

For a given window:

- If its character counts equal `s1`'s counts, it contains the same characters with the same multiplicities, so it is a permutation of `s1`.
- If the counts differ, at least one character appears too many or too few times, so the window is not a permutation.

The initial window checks start index `0`. Every slide moves the start index by one, so the algorithm checks every substring of length `len(s1)` in `s2`. If none matches, no permutation exists.

## Cost

Let `n1 = len(s1)` and `n2 = len(s2)`.

- Building the target map: `O(n1)`.
- Filling the first window: `O(n1)`.
- Sliding: `O(n2)` slides.
- Each comparison: `O(26)`, which is constant for lowercase English.

So the total time is `O(n1 + n2)`. The extra space is `O(26) = O(1)` for the two maps, or `O(σ)` for an alphabet with `σ` distinct characters.

## Edge cases

- `s1` longer than `s2`: return `false` immediately.
- `s1` and `s2` the same length: only the initial window is checked.
- `s1` length `1`: the window is one character; the code checks whether that character appears in `s2`.
- Repeated characters in `s1`: counts handle them; a set would not.
- A window with extra characters not in `s1`: the counts or the map lengths differ, so it is rejected.
- No matching window: the loop ends and returns `false`.
- `s2` exactly equals a permutation of `s1`: the initial comparison returns `true`.

## Common mistakes

**Using a set instead of counts.** `"aab"` and `"abb"` share the set `{a, b}` but are not permutations. Multiplicity matters.

**Forgetting to delete zero-count keys.** The length check then rejects maps whose nonzero counts actually match. This is the most common bug in this implementation.

**Using a variable-size window.** There is no reason to grow or shrink. Every permutation has exactly `len(s1)` characters, so the window size is fixed.

**Adding the right character without removing the left character.** The window grows past `len(s1)` and is no longer a candidate permutation.

**Removing the left character without adding the right character.** The window shrinks and stops representing a full permutation.

**Comparing before the first full window is built.** A partial window cannot be a permutation of `s1`.

**Forgetting to advance both pointers.** If only one moves, the window size drifts and the same or wrong windows are checked.

**Assuming the strings contain only `a` and `b`.** The example does, but the map works for all 26 lowercase letters.

## To remember

A permutation is an anagram. In `s2`, it must be a contiguous substring of exactly `len(s1)` characters. Build the target counts, fill one window, then slide by adding the right character and removing the left. Delete zero-count keys before comparing. The window size never changes. Time is `O(n1 + n2)`; space is `O(1)` for the 26-letter alphabet.
