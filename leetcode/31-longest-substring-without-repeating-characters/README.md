# Longest Substring Without Repeating Characters: Keep the Window Valid

*A substring is a contiguous window, so the search does not need to restart at every index. Grow the right edge by one character; if that character is now duplicated, move the left edge until the duplicate is gone. The window is always the longest valid substring ending at the current right index.*

Part of the [`leetcode/`](../) section. This uses a frequency map in the same spirit as [`23-valid-anagram`](../23-valid-anagram/), except the counts describe a moving window instead of two fixed strings.

## The problem

> Given a string `s`, find the length of the longest substring without repeating characters.

```text
Example 1
Input:  s = "abcabcbb"
Output: 3
Explanation: "abc" is a longest substring without repeats.

Example 2
Input:  s = "bbbbb"
Output: 1
Explanation: "b" is the longest substring without repeats.

Example 3
Input:  s = "pwwkew"
Output: 3
Explanation: "wke" is a longest substring without repeats.
             Notice that "pwke" is a subsequence, not a substring.
```

The constraints are `0 <= s.length <= 5 * 10^4`, and `s` consists of English letters, digits, symbols, and spaces.

The distinction between a substring and a subsequence matters here. A substring is contiguous, so the answer is always a window `s[left:right + 1]`. The algorithm never has to consider characters that are not next to each other.

## The brute-force shape

There are `O(n^2)` substrings. For each starting index, extend the ending index and check whether the new character has already appeared in the current substring. That is `O(n^2)` work if the check is constant time, and `O(n^3)` if each substring is scanned from scratch.

The brute force is not conceptually wrong; it is just re-reading the same prefix. When the right endpoint moves from `r` to `r + 1`, almost all of the previous substring is still there. A sliding window keeps that prefix and changes only the two edges.

## The window invariant

Let `left` and `right` be the inclusive ends of the current window. Before processing `right`, the window `[left, right - 1]` is already free of duplicates. Add `s[right]`:

- If `s[right]` was not in the window, the window is still valid.
- If it was in the window, the only possible duplicate is `s[right]` itself, because no other character's count changed.

To repair the window, advance `left` and remove each departing character from the frequency map. Stop as soon as the count of `s[right]` is back to `1`. At that point `[left, right]` is valid again.

The important part is what the final `left` means. It is not just any valid start; it is **one past the previous occurrence of `s[right]`**. A smaller start would still include that previous occurrence and therefore still contain a duplicate. So after the shrink, the window is the longest valid substring ending at `right`.

That is why taking the maximum over every `right` is enough. Every substring has some right endpoint, and when the scan reaches that endpoint, the window contains the longest valid substring ending there.

## Only the entering character can be duplicated

The while condition checks one character:

```python
while left < n and freqMap[s[right]] > 1:
```

It does not scan every frequency in the map. It does not need to.

Before the increment, every character in the window had count `1` or `0`. After incrementing `s[right]`, only `s[right]` can have count `2`. As the loop removes characters from the left, it only decreases counts, so no other character can become duplicated. The moment `s[right]` drops back to `1`, the whole window is valid.

This is the answer to the question of whether the loop needs to check all frequencies. It only needs to repair the one character whose count increased.

## Why `left` does not jump to `right`

When a duplicate appears, it is tempting to discard the whole window and restart at the current character:

```text
left = right
freqMap.clear()
```

That is too aggressive. Consider `"abca"`:

```text
right = 2: window "abc"       counts a=1, b=1, c=1
right = 3: add 'a'            counts a=2, b=1, c=1
           duplicate 'a'
remove s[0] = 'a'             counts a=1, b=1, c=1
left = 1
window "bca"                  length 3
```

The previous `'a'` was at index `0`, so the new window must start after index `0`. It can still include the `'b'` and `'c'` that came after it. Jumping `left` to `3` would leave only `"a"` and miss `"bca"`.

The shrink loop finds the correct start by removing characters one at a time. It is not just cleanup: it is how `left` walks to the previous occurrence of the duplicate. Clearing the map and jumping to `right` is the same overcorrection.

There is a faster way to make the jump, using a map of last positions instead of frequencies. It is shown in the alternative below. The frequency-map version is kept as the main solution because the shrink loop makes the invariant visible.

## The code

```python
from collections import defaultdict

class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        n = len(s)
        left = 0
        maximum = 0

        freqMap = defaultdict(int)

        for right in range(0, n):
            freqMap[s[right]] += 1

            while left < n and freqMap[s[right]] > 1:
                freqMap[s[left]] -= 1
                left += 1

            maximum = max(maximum, right - left + 1)

        return maximum
```

`defaultdict(int)` creates a missing character at count `0`, so the first increment works without a separate initialization. The map is allowed to keep zero-count entries after characters leave the window; only the entering character's count is read, so those zeroes are harmless.

`maximum` starts at `0` because an empty string has no substring and a one-character string has length `1`. The update happens **after** the shrink, so the window being measured is always valid.

The length is `right - left + 1`, not `right - left`. The indices are inclusive. When `left == right == 0`, the window contains one character, and the formula gives `1`.

The `left < n` guard is harmless, but it is not what prevents an out-of-bounds read. Because `right < n` and `s[right]` is inside the current window, the duplicate disappears by the time `left` passes the previous occurrence, so `left <= right < n` whenever the condition is checked. The duplicate condition is the real bound. Dropping the guard gives the same behavior:

```python
while freqMap[s[right]] > 1:
    freqMap[s[left]] -= 1
    left += 1
```

The version above keeps the explicit guard to match the original implementation; the shorter form states the reason more directly.

## Dry run on `"abcabcbb"`

| `right` | Character | Shrink | Window after shrink | `maximum` |
| --- | --- | --- | --- | --- |
| `0` | `a` | none | `"a"` | `1` |
| `1` | `b` | none | `"ab"` | `2` |
| `2` | `c` | none | `"abc"` | `3` |
| `3` | `a` | remove `a` at `0`; `left = 1` | `"bca"` | `3` |
| `4` | `b` | remove `b` at `1`; `left = 2` | `"cab"` | `3` |
| `5` | `c` | remove `c` at `2`; `left = 3` | `"abc"` | `3` |
| `6` | `b` | remove `a` at `3`, then `b` at `4`; `left = 5` | `"bc"` | `3` |
| `7` | `b` | remove `c` at `5`, then `b` at `6`; `left = 7` | `"b"` | `3` |

The answer is `3`. At `right = 6`, removing `a` is not enough because `b` is still duplicated; the loop continues until the old `b` leaves too. That is why the repair has to be a `while` loop rather than a single `if`.

## Cost

**Time is `O(n)`.** The `right` pointer visits each index once. The `left` pointer also moves forward only; over the whole run it advances at most `n` times. The nested while loop therefore performs at most `n` total removals, even though it sits inside the outer loop.

**Space is `O(k)`**, where `k` is the number of distinct characters in the string. Under a fixed alphabet such as ASCII, that is `O(1)`; with arbitrary Unicode, it can grow to `O(n)`. The map keeps zero-count entries, but it still has at most one entry per distinct character.

## Alternative: jump with the last index

A map of last positions can move `left` directly to one past the previous occurrence, without walking through the skipped characters:

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last = {}
        left = 0
        maximum = 0

        for right, char in enumerate(s):
            if char in last and last[char] >= left:
                left = last[char] + 1

            last[char] = right
            maximum = max(maximum, right - left + 1)

        return maximum
```

The `last[char] >= left` check matters. If the previous occurrence is before the current window, it is irrelevant and must not move `left` backwards. If it is inside the window, `left` jumps to the character after it. This version is also `O(n)` time and `O(k)` space; it just trades the inner shrink loop for a direct jump.

The frequency-map version is the one documented because it shows the window being repaired one character at a time. The last-index version is the one to reach for when the jump is the part you want to make explicit.

## Edge cases

- The empty string returns `0`; the loop never runs.
- A one-character string returns `1`.
- A string of one repeated character, such as `"bbbbb"`, returns `1`; `left` follows `right` and the window never grows.
- A string with all distinct characters, such as `"abc"`, returns `n`; the while loop never runs.
- `"abba"` returns `2`. After the second `b`, the window is `"b"`; the final `a` extends it to `"ba"`.
- `"pwwkew"` returns `3`. The valid window `"wke"` does not include the earlier `p`, which was removed when the second `w` arrived.
- Case matters. `"Aa"` has no repeated character because `'A'` and `'a'` are different.
- Digits, spaces, and symbols are ordinary characters. The map does not assume lowercase English letters, so no normalization is needed.

## Mistakes

**Jumping `left` to `right` and clearing the map.** That discards a valid suffix. For `"abca"`, the correct new window is `"bca"`, not `"a"`. Move `left` only past the previous occurrence of the duplicate.

**Using `if` instead of `while` to shrink.** One removal may not eliminate the duplicate. In `"abcb"`, the duplicate `b` is at index `1`, while `left` is at `0`; removing one character drops `a`, but the duplicate `b` remains. The loop must continue until the entering character's count is `1`.

**Updating `maximum` before shrinking.** That measures an invalid window. The length should be taken after the while loop finishes.

**Forgetting to decrement the departing character's frequency.** The map then describes a window that no longer matches `[left, right]`, and the duplicate may never appear to disappear.

**Decrementing `freqMap[left]` instead of `freqMap[s[left]]`.** `left` is an index, but the map is keyed by characters. With `defaultdict`, the wrong version silently creates an integer key and leaves the real character's count unchanged. See [decrementing a frequency map by index instead of character](../common-mistakes.md#decrementing-a-frequency-map-by-index-instead-of-character).

**Checking every frequency instead of the entering character.** It is not incorrect, but it is unnecessary work. Before the increment the window was valid, so only `s[right]` can have become duplicated.

**Using `right - left` for the length.** The window is inclusive, so the length is `right - left + 1`. A single-character window would otherwise have length `0`.

**Treating `left < n` as the safety condition.** The duplicate condition is what guarantees the loop stops before `left` passes the current window. The guard does not hurt, but it is not the reason the indices stay in bounds.

## To remember

Keep a window `[left, right]` that is free of duplicates. Add the character at `right`; while that character's count is greater than `1`, remove the character at `left` and advance `left`. After the repair, update the best length with `right - left + 1`. The new start is one past the previous occurrence, never the current index. Each index enters and leaves the window at most once, so the time is `O(n)` and the space is `O(k)` for `k` distinct characters.
