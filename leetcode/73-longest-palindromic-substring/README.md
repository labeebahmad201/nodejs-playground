# Longest Palindromic Substring: Expand Outward from Every Center

*Checking every substring and then checking whether it is a palindrome costs `O(n^3)`: `O(n^2)` substrings, each scan `O(n)`. Invert the problem. Every palindrome has a center: one character for an odd-length palindrome, or the gap between two equal adjacent characters for an even-length one. There are `2n - 1` such centers. Expand outward from each center until the characters differ or the string ends, and keep the longest expansion. Because the answer is a string, update the best length and the substring together.*

Part of the [`leetcode/`](../) section. The center shapes are covered in [Checking only odd-length palindrome centers](../common-mistakes.md#checking-only-odd-length-palindrome-centers); the pointer direction is recorded in [Expanding a palindrome center inward](../common-mistakes.md#expanding-a-palindrome-center-inward), and the output-tracking issue is in [Tracking the best length without saving the substring](../common-mistakes.md#tracking-the-best-length-without-saving-the-substring).

## The problem

> Given a string `s`, return the longest palindromic substring in `s`.

```text
Example 1
Input:  s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.
```

```text
Example 2
Input:  s = "cbbd"
Output: "bb"
```

The constraints are `1 <= s.length <= 1000`, and `s` consists of only digits and English letters.

Problem link: [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) (LeetCode 5).

A palindrome reads the same forward and backward. The examples show both center shapes: `"bab"` has the single center `a`, while `"bb"` has a center between the two `b`s.

## Brute force: every substring, then every palindrome check

The direct approach generates every substring and checks each one independently:

```python
def is_palindrome(t):
    left, right = 0, len(t) - 1

    while left < right:
        if t[left] != t[right]:
            return False
        left += 1
        right -= 1

    return True


best = ""

for i in range(n):
    for j in range(i, n):
        candidate = s[i:j + 1]

        if is_palindrome(candidate) and len(candidate) > len(best):
            best = candidate

return best
```

There are:

```text
n + (n - 1) + ... + 1 = n(n + 1) / 2 = O(n^2) substrings
```

Each palindrome check scans up to `O(n)` characters from both ends. The total is `O(n^3)` time. Copying substrings adds another `O(n)` per candidate, but that does not change the cubic bound.

For `n = 1000`, there are about 500,000 substrings, and many of them are checked character by character. The brute force is correct, but it repeatedly rechecks the same inner characters.

## Why the usual palindrome check is not enough

For a string whose boundaries are already known, a palindrome check is simple:

```python
left, right = 0, len(s) - 1
while left < right:
    if s[left] != s[right]:
        return False
    left += 1
    right -= 1
return True
```

The pointers move **inward**: `left += 1` and `right -= 1`. They start at the two ends and close toward the middle.

That works because the candidate is already given. In this problem, the start and end of the answer are exactly what we do not know. Trying every pair of boundaries is the `O(n^2)` substring loop, and checking each one from the outside in is what makes the brute force `O(n^3)`.

The center-expansion solution reverses the direction of the search:

- Instead of choosing boundaries and checking inward, choose a center and grow outward.
- Each growth step compares exactly one new pair.
- Every palindrome is discovered from its own center, so no substring needs to be checked from scratch.

The inward two-pointer move is still correct for validating a known palindrome. It is the wrong move while growing a candidate from its center. See [Expanding a palindrome center inward](../common-mistakes.md#expanding-a-palindrome-center-inward).

## Every palindrome has one of two centers

A palindrome is symmetric around its middle.

### Odd length: one character center

For a palindrome such as `"aba"`, the center is the single `b`:

```text
    a   b   a
        ^
      center
```

Start with both pointers at the center:

```python
left = right = i
```

The first comparison is `s[i] == s[i]`, which is always true, so the one-character palindrome is recorded immediately. Then expand:

```text
left -= 1
right += 1
```

The next comparison is `a` versus `a`, so `"aba"` is valid.

### Even length: a gap between two characters

For a palindrome such as `"abba"`, there is no single middle character. The center is the gap between the two `b`s:

```text
    a   b | b   a
          ^
        center
```

Start with the pointers on the two characters beside the gap:

```python
left, right = i, i + 1
```

The first comparison is `s[i] == s[i + 1]`. If the two characters differ, this center cannot produce an even palindrome. If they match, record `"bb"` and expand outward to compare `a` versus `a`, producing `"abba"`.

### How many centers?

There are:

```text
n odd centers      one per character
n - 1 even centers one per adjacent gap
----------------
2n - 1 centers
```

Every palindrome has exactly one of these centers. An odd palindrome is centered on its middle character; an even palindrome is centered on the gap between its two middle characters. Expanding from that center visits every character in the palindrome in symmetric pairs, so the scan cannot miss the answer.

## Expanding outward

The two loops have the same shape:

```python
while left >= 0 and right < n and s[left] == s[right]:
    # s[left:right + 1] is a palindrome
    left -= 1
    right += 1
```

The bounds must be checked before indexing:

- `left >= 0` stops when the left side leaves the string.
- `right < n` stops when the right side leaves the string.
- `s[left] == s[right]` stops at the first mismatch.

The order of the `and` conditions matters. Python short-circuits, so the character comparison only runs when both indices are valid.

When the loop body runs, the current window is a palindrome. Expand by moving `left` **left** and `right` **right**:

```python
left -= 1
right += 1
```

Moving them inward (`left += 1`, `right -= 1`) would compare characters already inside the palindrome and then cross the center; it would never grow the window. That was the commented-out mistake in the original code.

## The submitted code

The solution checks both center types for every index:

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        n = len(s)
        res = ""
        resLen = 0

        for i in range(n):
            # Odd-length palindrome: the center is one character.
            left = right = i

            while left >= 0 and right < n and s[left] == s[right]:
                if right - left + 1 > resLen:
                    resLen = right - left + 1
                    res = s[left:right + 1]

                # Expand outward, not inward.
                left -= 1
                right += 1

            # Even-length palindrome: the center is the gap i / i + 1.
            left, right = i, i + 1

            while left >= 0 and right < n and s[left] == s[right]:
                if right - left + 1 > resLen:
                    resLen = right - left + 1
                    res = s[left:right + 1]

                left -= 1
                right += 1

        return res
```

The state has two parts:

- `resLen` is the length of the best palindrome seen so far.
- `res` is the actual substring for that length.

Both must be updated in the same `if` block. Updating only `resLen` loses the string that the function must return. Updating only `res` without comparing lengths can overwrite a longer answer with a shorter one. See [Tracking the best length without saving the substring](../common-mistakes.md#tracking-the-best-length-without-saving-the-substring).

The slice `s[left:right + 1]` is inclusive at both ends because Python slice stops are exclusive. When `left == right`, the slice contains one character.

### A shorter version that stores indices

The submitted code rebuilds `res` on every improvement. It can instead store the best boundaries and slice once at the end:

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        n = len(s)
        best_start = 0
        best_end = 0

        for i in range(n):
            for left, right in ((i, i), (i, i + 1)):
                while left >= 0 and right < n and s[left] == s[right]:
                    if right - left > best_end - best_start:
                        best_start = left
                        best_end = right

                    left -= 1
                    right += 1

        return s[best_start:best_end + 1]
```

The two `for` values are the odd center `(i, i)` and the even center `(i, i + 1)`. `best_start` and `best_end` start at `0`, which represents the first character and is valid for the guaranteed non-empty input. The final slice is the only string construction.

Both versions are `O(n^2)` time. The index version avoids repeatedly allocating a new substring on each improvement, which is a small constant-factor win.

## Trace of `"babad"`

Start with `res = ""` and `resLen = 0`.

| `i` | Center type | Expansion | Best after the center |
| ---: | --- | --- | --- |
| 0 | odd `(0, 0)` | `"b"`; stops at the left edge | `"b"` length 1 |
| 0 | even `(0, 1)` | `"b" != "a"` | `"b"` length 1 |
| 1 | odd `(1, 1)` | `"a"` -> `"bab"`; next pair leaves the string | `"bab"` length 3 |
| 1 | even `(1, 2)` | `"a" != "b"` | `"bab"` length 3 |
| 2 | odd `(2, 2)` | `"b"` -> `"aba"`; next pair `b` vs `d` differs | `"aba"` is also length 3, but `>` keeps the first best, `"bab"` |
| 2 | even `(2, 3)` | `"b" != "a"` | `"bab"` length 3 |
| 3 | odd `(3, 3)` | `"a"`; left `b` and right `d` differ | `"bab"` length 3 |
| 3 | even `(3, 4)` | `"a" != "d"` | `"bab"` length 3 |
| 4 | odd `(4, 4)` | `"d"` | `"bab"` length 3 |
| 4 | even `(4, 5)` | out of bounds | `"bab"` length 3 |

The answer is `"bab"`, length `3`. `"aba"` is equally long; the code keeps the first one because it only replaces the answer on a strictly greater length.

## Trace of `"cbbd"`

| `i` | Center type | Expansion | Best |
| ---: | --- | --- | --- |
| 0 | odd `(0, 0)` | `"c"`; next pair out of bounds | `"c"` length 1 |
| 0 | even `(0, 1)` | `"c" != "b"` | `"c"` length 1 |
| 1 | odd `(1, 1)` | `"b"`; left `c` and right `b` differ | `"b"` length 1 |
| 1 | even `(1, 2)` | `"b" == "b"` -> `"bb"`; next pair `c` vs `d` fails | `"bb"` length 2 |
| 2 | odd `(2, 2)` | `"b"`; left `b` and right `d` differ | `"bb"` length 2 |
| 2 | even `(2, 3)` | `"b" != "d"` | `"bb"` length 2 |
| 3 | odd `(3, 3)` | `"d"` | `"bb"` length 2 |
| 3 | even `(3, 4)` | out of bounds | `"bb"` length 2 |

This is the case an odd-only scan misses: every odd center gives only a single character, while the gap between indices `1` and `2` gives `"bb"`.

## Cost

Let `n = len(s)`.

| Approach | Time | Extra space | What it does |
| --- | ---: | ---: | --- |
| All substrings + palindrome scan | `O(n^3)` | `O(n)` for slices and result | Checks every candidate from scratch |
| Center expansion | `O(n^2)` | `O(1)` auxiliary, `O(n)` output | Expands from `2n - 1` centers |
| Center expansion with stored indices | `O(n^2)` | `O(1)` auxiliary, `O(n)` output | Avoids rebuilding the best string until the end |

There are `2n - 1` centers, and a center can expand at most `O(n)` steps. The total is `O(n^2)`. The `res` string can grow to length `n`, which is output space; apart from that, the scan uses a constant number of pointers and counters.

The constraints allow `n = 1000`, so `O(n^2)` is practical. The brute-force cubic scan is not.

## Edge cases

- **Single character `"a"`:** the odd center at index `0` records `"a"`; answer `"a"`.
- **Two equal characters `"aa"`:** the even center `(0, 1)` records `"aa"`; answer `"aa"`.
- **Two different characters `"ab"`:** the odd centers record `"a"` and `"b"`; the first length-1 answer is kept, which is a valid longest palindrome.
- **All equal characters `"aaaa"`:** expansion from the middle reaches the whole string; answer `"aaaa"`.
- **No palindrome longer than one character `"abcd"`:** every odd center records one character; answer is a single character.
- **Even palindrome `"cbbd"`:** only the even center between the two `b`s finds `"bb"`.
- **Odd palindrome `"babad"`:** the odd center at `a` finds `"bab"` or `"aba"` depending on the center scan.
- **Palindrome at an edge `"abac"` or `"caba"`:** the scan checks every center, so it finds `"aba"` whether it appears at the start or the end.
- **Empty string:** outside the stated constraints (`n >= 1`). The submitted code returns `""`; the index version also returns `""` because it slices `s[0:1]` from an empty string.

## Mistakes worth naming

- **Checking only odd centers.** A scan with only `left = right = i` misses every even-length palindrome. `"cbbd"` becomes `"b"` instead of `"bb"`. See [Checking only odd-length palindrome centers](../common-mistakes.md#checking-only-odd-length-palindrome-centers).
- **Expanding inward instead of outward.** The known-palindrome check moves `left += 1` and `right -= 1`; center expansion must move `left -= 1` and `right += 1`. See [Expanding a palindrome center inward](../common-mistakes.md#expanding-a-palindrome-center-inward).
- **Tracking the best length without saving the substring.** `resLen` alone cannot be returned. Update `resLen` and `res` together whenever a longer palindrome is found. See [Tracking the best length without saving the substring](../common-mistakes.md#tracking-the-best-length-without-saving-the-substring).
- **Using an exclusive slice bound.** `s[left:right]` drops the rightmost character. The inclusive palindrome is `s[left:right + 1]`.
- **Forgetting the bounds in the expansion loop.** Without `left >= 0` or `right < n`, the loop reads outside the string. Put the bounds before `s[left]` and `s[right]` so short-circuiting protects the access.
- **Assuming the longest palindrome is unique.** `"babad"` has both `"bab"` and `"aba"`. The problem accepts a longest one; this scan returns the first it encounters.

## To remember

Do not generate every substring and then check it from the outside. Every palindrome has a center: one character for odd length, two adjacent characters for even length. Start at each of the `2n - 1` centers, expand outward with `left -= 1` and `right += 1`, and keep the longest window. The scan is `O(n^2)` time and `O(1)` auxiliary space. When the answer is the substring rather than its length, keep the best length and the substring together in the same update.
