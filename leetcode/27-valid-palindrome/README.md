# Valid Palindrome

*The obvious solution builds a cleaned copy and a reversed copy. But cleaning and reversing are only ways to line up mirrored positions: after the cleanup, the first character must equal the last, the second must equal the second-last, and so on. Two indices can visit those same pairs in the original string, skipping what would have been removed. The comparison stays; the copies go.*

Part of the [`leetcode/`](../) section.

## The problem

> A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.
>
> Given a string `s`, return `true` if it is a palindrome, or `false` otherwise.

```text
Example 1
Input: s = "A man, a plan, a canal: Panama"
Output: true
Explanation: "amanaplanacanalpanama" is a palindrome.

Example 2
Input: s = "race a car"
Output: false
Explanation: "raceacar" is not a palindrome.

Example 3
Input: s = " "
Output: true
Explanation: s becomes the empty string after removing
the non-alphanumeric characters, and an empty string
reads the same forward and backward.
```

The constraints are `1 <= s.length <= 2 * 10^5`, and `s` consists only of printable ASCII characters.

## The obvious solution

The statement almost writes the code itself: normalize the string, reverse it, and compare the two copies.

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        cleaned = [char.lower() for char in s if char.isalnum()]
        return cleaned == cleaned[::-1]
```

This is the brute-force version in the sense that it follows the definition literally. It is not `O(n²)`; both the cleanup and the reverse are linear. The cost we want to remove is the `O(n)` extra memory: one list for the cleaned characters and another list for its reverse.

It is worth being precise about the reversal. In Python a string does not have to be converted to a list before it can be reversed; `s[::-1]` already produces a reversed copy. The list in the code is the natural result of filtering, not a requirement of reversing. Either way, the second sequence is what we are paying for.

## What the copy teaches

For a cleaned sequence `t`, `t == t[::-1]` means every character at index `i` equals the character at index `len(t) - 1 - i`. The reversed copy is not adding information. It is only a convenient way to put the mirrored characters next to each other inside the same index expression.

```text
t:        a  m  a  n  a  p  l  a  n  a  c  a  n  a  l  p  a  n  a  m  a
reverse:  a  m  a  n  a  p  l  a  n  a  c  a  n  a  l  p  a  n  a  m  a
          ↑                                                             ↑
          first pair                                              last pair
```

The first pair is `t[0]` and `t[len(t) - 1]`. The next pair is `t[1]` and `t[len(t) - 2]`. The positions move inward from both sides, so we can compare them directly:

```python
left = 0
right = len(t) - 1

while left < right:
    if t[left] != t[right]:
        return False
    left += 1
    right -= 1

return True
```

That is the same set of comparisons without the reversed copy. This is the step the original reasoning arrives at: the reverse was useful for seeing the pairs, not for computing them.

## Skipping without rebuilding the string

The original string still contains spaces, punctuation, and uppercase letters, so the simplified loop cannot read it directly. Before each comparison, advance `left` until it lands on an alphanumeric character and retreat `right` until it does the same. Then compare the two characters after converting them to the same case:

```python
if s[left].lower() != s[right].lower():
    return False
```

For `"A man, a plan, a canal: Panama"`, the first pair is `A` and `a`, which match after lowercasing. The pointers then move inward: `left` lands on the space after `A`, and `right` lands on the `m` before the final `a`. The skip loops move `left` to that `m`, the next pair matches, and the punctuation never reaches the comparison.

The skip loops are the in-place version of the cleanup. They remove characters from consideration without removing them from the string. When the two pointers meet after skipping, there is no pair left to check: either one center character remains, which matches itself, or every remaining character was punctuation. Both cases are palindromes, so the loop can stop.

## The code

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        def isAlphanumeric(char: str) -> bool:
            lower = char.lower()
            return "0" <= lower <= "9" or "a" <= lower <= "z"

        left = 0
        right = len(s) - 1

        while left < right:
            # Move to the next character the cleanup would keep.
            while left < right and not isAlphanumeric(s[left]):
                left += 1
            while left < right and not isAlphanumeric(s[right]):
                right -= 1

            # The skips met: at most one relevant character remains.
            if left >= right:
                break

            if s[left].lower() != s[right].lower():
                return False

            # The pair is checked; move to the next one.
            left += 1
            right -= 1

        return True
```

The helper names the rule the problem uses. `"0" <= lower <= "9"` accepts digits, and `"a" <= lower <= "z"` accepts letters after uppercase has been folded down. `str.isalnum()` would also be correct for LeetCode's printable-ASCII input; the explicit ranges make the accepted alphabet visible and avoid pulling Unicode's much larger definition of alphanumeric into a question that only defines ASCII letters and digits. If the input could contain other scripts, `isalnum()` plus a deliberate case-folding rule would be the better predicate. The range comparison itself is written out in [`techniques/character-ranges.md`](../techniques/character-ranges.md).

The two calls to `.lower()` inside the comparison look small, but they are load-bearing. A case-sensitive comparison would reject `"Aa"`, and a helper that checks the raw character against lowercase ranges without folding it first would treat an uppercase letter as punctuation and skip it. In the second case the answer can even become `True` for the wrong reason: with `"Ab"`, skipping the uppercase `A` leaves `b` as the only relevant character, and the function reports a palindrome even though `"ab"` is not one.

## Why the loop stops at `left < right`

Only pairs can make a string fail. When `left == right`, the remaining character is the center of an odd-length normalized string; it matches itself and teaches us nothing. When `left > right`, every position has already been paired. So the loop condition is strict on purpose.

The bounds inside the skip loops are also chosen against the other pointer rather than against the string ends:

```python
while left < right and not isAlphanumeric(s[left]):
    left += 1
```

The original solution used `left < n` and `right >= 0` on those skips, then checked the same bounds before comparing. That is correct. Bounding each skip by the opposite pointer is the same protection with fewer conditions: if the pointers meet, there is no pair left, so the comparison should not run at all. It also prevents indexing `s[left]` after `left` has reached `n`, and indexing `s[right]` after `right` has fallen below zero. A string made entirely of punctuation is the smallest case that exposes the missing bound.

After the skips, the explicit `if left >= right: break` is what makes that protection visible. Without it, a loop bounded only by the string ends can end with `left == n` or `right == -1`, and the comparison line would raise `IndexError`.

## The invariant

At the top of each outer iteration, every alphanumeric character outside the window `[left, right]` has been compared with its mirror and matched. The skip loops discard only characters the cleanup would have removed, so they do not break that statement. If the current pair differs, the normalized string is not a palindrome and returning `False` is correct. If the loop finishes, the remaining window contains at most one alphanumeric character, so no unchecked pair remains. The initial window is the whole string, and each iteration shrinks it by two, which is why the process terminates.

## Cost

Each pointer only moves inward: `left` never decreases and `right` never increases. The nested skip loops therefore do not multiply the work; over the whole run, each index is visited at most once from each side. The time is `O(n)`, and the extra space is `O(1)`. The obvious copy-and-reverse version is also `O(n)` time, but it needs `O(n)` space for the cleaned sequence and its reverse.

## Alternatives

Cleaning the string first and then using two pointers is a good intermediate version: it is still `O(n)` space, but it separates the filtering rule from the comparison and is easier to test. A regular expression such as `re.sub(r"[^a-zA-Z0-9]", "", s).lower()` is a shorter way to build the cleaned string, but it still allocates that string. The in-place version is the one that keeps the space constant.

`str.isalnum()` is the shortest predicate for this problem because the input is printable ASCII. The explicit ranges are the version that makes the alphabet part of the code instead of an assumption about the input.

## Edge cases

The empty string after cleanup is a palindrome, so `" "` and `".,"` both return `True`. For `" "`, the outer loop never runs. For `".,"`, the skip loops move the pointers together and the `left >= right` break ends the loop without comparing punctuation.

A single alphanumeric character is always a palindrome, and so is a string whose only remaining character is in the middle. `"a..a"` is a palindrome because the punctuation between the two `a`s is skipped. `"a..b"` is not, because the outer characters differ and the function returns `False` on the first pair.

Case differences disappear after lowercasing: `"Aa"` is a palindrome, while a case-sensitive check would reject it. Digits count as characters: `"0P0"` is a palindrome, but `"0P"` is not. A digit in the center of an odd-length string is just the center character and needs no special handling.

Early mismatches are free: `"ab"`, `"race a car"`, and `"a..b"` all return `False` before the pointers reach the middle. Large inputs are safe because the work grows linearly with the string length and no copies of the string are made.

## Mistakes

Forgetting to move `left` and `right` after a successful comparison leaves the loop at the same pair forever. The pointers must move inward after every checked pair.

Comparing before skipping punctuation treats ignored characters as meaningful. For `"a, a"`, the normalized string is `"aa"`, but comparing raw characters after the outer `a`s match compares the comma with the space and returns `False`. The skip has to happen before the comparison, not after it. See [comparing before skipping ignored characters](../common-mistakes.md#comparing-before-skipping-ignored-characters).

Skipping with only a string-end bound can walk off the string when every remaining character is punctuation. Bound each skip by the opposite pointer, or check `left < n` and `right >= 0` before comparing. See [forgetting the left-bound check](../common-mistakes.md#forgetting-the-left-bound-check-when-incrementing-left) and [forgetting the right-bound check](../common-mistakes.md#forgetting-the-right-bound-check-when-decrementing-right).

Forgetting to lowercase one side, or using a helper that only recognizes lowercase letters, makes case differences look like mismatches or makes uppercase letters disappear from the comparison. Both the predicate and the comparison have to agree on case.

Using `isalpha()` instead of an alphanumeric check drops digits. For `"0P"`, the normalized string is `"0p"`, which is not a palindrome, but ignoring digits leaves `"p"` and returns `True`.

Treating the middle character as a pair is harmless if the loop still stops, but it adds no information. The strict `left < right` condition states the reason directly. The version that compares after the pointers have crossed is a different problem; it can compare a character from the right side of the window with one from the left side after both have already been checked.

## To remember

A palindrome is a sequence of mirrored pairs. Start at the two ends, skip anything the cleanup would remove, lowercase before comparing, return `False` on the first mismatch, and move both pointers inward. Stop as soon as the pointers meet: the center matches itself, and an empty normalized string is a palindrome too. The cleaned copy and the reversed copy were useful for discovering the comparison, but neither is needed to perform it.

The mechanism is written out once in [`techniques/two-pointers-from-both-ends.md`](../techniques/two-pointers-from-both-ends.md), together with the sorted two-sum variant and the rules for skipping ignored elements.
