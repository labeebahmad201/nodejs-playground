# Two Pointers from Both Ends

*Reversing a sequence is only a way to put the last element next to the first. Two indices make the same comparison without a copy: look at the outside pair, decide, and shrink the window inward. The invariant is that everything outside the current window has already been settled.*

Part of the [`leetcode/`](../) techniques.

## The copy that looks necessary

A palindrome check is usually written against a reversed copy:

```python
def isPalindrome(seq):
    return seq == seq[::-1]
```

That is `O(n)` time and `O(n)` space. It is correct, and it is often the clearest way to state the definition. But the reverse copy is not computing anything new. It is an addressing trick: it moves the mirror of position `i` to position `n - 1 - i`, so the two characters can be compared at the same index. Comparing `seq[i]` with `reverse[i]` is exactly comparing `seq[i]` with `seq[n - 1 - i]`.

## The two-index loop

```python
def isPalindrome(seq):
    left = 0
    right = len(seq) - 1

    while left < right:
        if seq[left] != seq[right]:
            return False
        left += 1
        right -= 1

    return True
```

The pointers start at the outside and move toward each other. For `"abcba"`, the pairs are `a`/`a`, then `b`/`b`, and then the single `c` is left in the middle:

```text
a b c b a
↑       ↑     a == a
  ↑   ↑       b == b
    ↑         center; stop
```

For an even-length sequence the pointers cross instead of meeting. `"abba"` compares `a`/`a`, then `b`/`b`, and stops with `left > right`. Neither the crossing nor the exact meeting requires a comparison; the loop condition `left < right` already says that no pair remains.

## The window invariant

At the top of each iteration, every position outside `[left, right]` has been paired with its mirror and matched. A mismatch inside the window returns `False` immediately. If the loop ends, the window contains at most one element, so no unchecked pair can remain. That is the whole correctness argument, and it is worth stating in that form because it survives the variants below.

The window shrinks by two on every successful iteration, so there are at most `floor(n / 2)` comparisons. Each index is visited at most once from each side, which makes the time `O(n)` and the extra space `O(1)`.

## Filtering without building a filtered copy

Some problems define a subsequence: ignore punctuation, ignore spaces, or compare only some kinds of elements. The obvious implementation filters first and then compares, which brings back the `O(n)` copy. The two-pointer version keeps the original sequence and skips ignored elements in place.

```python
while left < right and not keep(seq[left]):
    left += 1
while left < right and not keep(seq[right]):
    right -= 1

if left >= right:
    break

if normalize(seq[left]) != normalize(seq[right]):
    return False

left += 1
right -= 1
```

The first two loops are the filter. They do not remove anything; they move the window past elements that do not count. After the skips, `left >= right` means there is no pair left, so the loop can stop. If there is a pair, normalize both sides in whatever way the problem requires and compare.

A worked example is the valid-palindrome rule, which ignores everything that is not a letter or digit and compares without regard to case. For `seq = "a,b A"` the normalized string is `"aba"`:

```text
a , b   A
↑       ↑     a == A after lowercasing
  ↑   ↑       punctuation and space are skipped
    ↑         left and right meet; stop
```

The filtered string was never built. The pointers found the same relevant characters and compared them in the same order.

## The move rule is the problem-specific part

The shared frame is "start outside, inspect the current pair, shrink the window." What happens after the inspection is what changes:

- For a palindrome, equal characters move both pointers inward, and unequal characters return `False`.
- For sorted two-sum, a sum that is too small moves `left` right, and a sum that is too large moves `right` left. Only the side that can improve the sum moves, and an equal sum returns the pair.
- For in-place reversal, swap the two ends and move both pointers inward.
- For container-with-most-water, the shorter side moves, because moving the taller side cannot increase the area.

The window invariant is the same in all of them, but "settled" has a different meaning. In a palindrome, settled means already matched. In sorted two-sum, settled means the pointer can no longer be part of any better answer. Naming that meaning is more useful than memorizing one loop.

## Where the bounds belong

When two pointers move toward each other, every skip loop that changes a pointer should be bounded against the other pointer, not only against the sequence length. A skip bounded by `left < n` can walk past `right`, and then the comparison has to remember to check `left < n` again. A skip bounded by `left < right` stops as soon as the window closes, which is exactly when there is nothing left to compare.

The same rule applies after the skips. If the pointers meet or cross, break before indexing. In a palindrome check, a sequence made entirely of punctuation is the smallest case that exposes the missing guard: both pointers run to the end, and the comparison line reads outside the sequence.

## Cost

Each pointer only moves inward. Nested skip loops do not multiply the work, because `left` never decreases and `right` never increases; the total movement is linear in the sequence length. The time is `O(n)`, and the only state is the two indices, so the extra space is `O(1)`. The reversed-copy version has the same time and needs `O(n)` space.

## Edge cases

The empty sequence and a one-element sequence never enter the loop and return `True`; both are palindromes. An even-length palindrome ends with `left > right`, and an odd-length palindrome ends with `left == right`; neither needs a special case. A sequence made entirely of ignored elements skips until the pointers meet and returns `True`, which is correct because the filtered sequence is empty.

A mismatch at the first pair returns immediately, so the best case is `O(1)`. A mismatch in the middle still costs only half the sequence. `"ab"` and `"a..b"` are the smallest examples of a mismatch after filtering. Digits are ordinary elements unless the filter says otherwise, so an alphanumeric filter must accept them rather than using a letters-only predicate.

## Mistakes

Moving only one pointer after a successful comparison makes the window slide instead of shrink, and the same element is compared against a changing partner. Forgetting to move either pointer at all creates an infinite loop.

Comparing before skipping treats ignored characters as part of the sequence. For `"a, a"`, the normalized string is `"aa"`, but comparing the raw comma and space returns a mismatch. See [comparing before skipping ignored characters](../common-mistakes.md#comparing-before-skipping-ignored-characters).

Skipping without a bound walks off the sequence when the remaining characters are all ignored. A skip guarded by `left < n` or `right >= 0` also needs the comparison guard; bounding each skip by the other pointer is the shortest fix. See [forgetting the left-bound check](../common-mistakes.md#forgetting-the-left-bound-check-when-incrementing-left) and [forgetting the right-bound check](../common-mistakes.md#forgetting-the-right-bound-check-when-decrementing-right).

Comparing after the pointers have crossed can read a character that belongs to the wrong half of the sequence, or index outside it. The strict `left < right` loop condition and the `left >= right` break after skipping are there to prevent both.

In sorted two-sum, moving both pointers after an unsuccessful sum throws away a candidate that might still participate in the answer. The sum determines which side is too large or too small, and only that side moves.

Normalizing only one side of the comparison, or using a filter that recognizes a different alphabet than the one the problem defines, creates mismatches that look like data bugs. The filter and the comparison have to agree on what counts and on case.

## To remember

A reversed copy is only a way to address mirrored positions. Two indices address them directly: compare the outside pair, shrink the window inward, and stop when the pointers meet. Everything outside the window is already settled. If the problem ignores some elements, skip them in place rather than building a filtered copy, and bound every skip by the opposite pointer.

The worked palindrome example is [`27-valid-palindrome`](../27-valid-palindrome).
