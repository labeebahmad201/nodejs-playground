# Product of Array Except Self

*The product of everything except `i` is the product of everything to its left times the product of everything to its right. Two running products compute both halves without division, the zeros take care of themselves, and the output array can hold one half so no second product array is needed.*

Part of the [`leetcode/`](../) section.

## The solution

Build the suffix products in one backward pass. Then sweep forward with a running prefix product: multiply the prefix into the suffix at each index, and update the prefix with the current value. The prefix at index `i` is the product of everything before `i`; the suffix is the product of everything after it.

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        suffixProduct = [0] * n

        product = 1
        for i in range(n - 1, -1, -1):
            suffixProduct[i] = product
            product *= nums[i]

        product = 1
        result = [0] * n
        for i in range(n):
            result[i] = product * suffixProduct[i]
            product *= nums[i]

        return result
```

The suffix loop starts at `n - 1` and must include `0`, so the stop value is `-1`; `range` excludes its stop. The step `-1` walks backward. The capture happens before `product *= nums[i]`, which is the whole mechanism: at that line, `product` still holds the product of the indices after `i`, and after the line it holds the product including `i`.

The forward loop repeats the order on the other side. At index `i`, `product` holds the product of `nums[0..i-1]`, and `suffixProduct[i]` holds the product of `nums[i+1..n-1]`. Their product is the answer. Then `product *= nums[i]` adds `i` for the next index.

## Why left times right

Every index other than `i` sits on exactly one side of `i`: either before it or after it. The product of all the other values is therefore the product of the left side times the product of the right side. There is no third group and no overlap, so the two products cover the answer exactly once.

Write `left[i]` for the product of `nums[0..i-1]` and `right[i]` for the product of `nums[i+1..n-1]`. The boundaries need a value for the empty product, and that value is `1`, the identity for multiplication. So `left[0] = 1` and `right[n-1] = 1`. The answer is `left[i] * right[i]`.

For `nums = [1, 2, 3, 4]`:

```text
left    1   1   2   6
right  24  12   4   1
answer 24  12   8   6
```

The first answer is `1 * 24`; the last is `6 * 1`. The middle two multiply a nonempty left by a nonempty right. The code's `suffixProduct` is the `right` array, and the running `product` is `left[i]` at the moment it is used.

The naive version computes each answer independently, multiplying `n - 1` values for each of `n` indices, which is `O(n²)`. The left and right arrays turn that into two linear passes because each index reuses the product of the index before it.

## The O(1) extra-space version

The suffix array is `O(n)` extra. The follow-up asks for `O(1)` extra space, with the output array not counted. The trick is to let the output array play the role of one of the two product arrays: store one side's products in it, then overwrite each slot with the final answer. The output is not just the destination; it is the scratch space that replaces a second allocation.

The suffix-first version is the direct reuse of `suffixProduct`. Compute the right products into `answer`, then sweep forward with `prefix` and overwrite each slot:

```python
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        answer = [0] * n

        suffix = 1
        for i in range(n - 1, -1, -1):
            answer[i] = suffix
            suffix *= nums[i]

        prefix = 1
        for i in range(n):
            answer[i] *= prefix
            prefix *= nums[i]

        return answer
```

The first pass writes `right[i]` into `answer[i]` and then extends the suffix. At the start of the second pass, `answer[i]` still holds the product of everything to the right, and `prefix` holds the product of everything to the left. `answer[i] *= prefix` writes `left[i] * right[i]` over the old suffix. The suffix value is consumed before it is overwritten, so no separate right-product array is needed.

The same trick works in the mirror direction: store the left products in the output first, then sweep backward with the right product:

```python
result = [1] * n

prefix = 1
for i in range(n):
    result[i] = prefix
    prefix *= nums[i]

suffix = 1
for i in range(n - 1, -1, -1):
    result[i] *= suffix
    suffix *= nums[i]
```

Either side can be the one stored in the output, while the other side stays in a scalar. The suffix-first version is the direct reuse of the array from the two-array solution. The prefix-first version is the same idea with the passes reversed.

This is the version to submit when the follow-up matters. The suffix-array version is the clearer first derivation because the array names the right half directly and the running product names the left half; the output version is the same idea with one half folded into the output and then overwritten.

## Zeros

The running product handles zeros without a branch. The product of an empty set is `1`, and any product that includes a zero is `0`, so a zero propagates through every side that contains it.

With one zero, the zero's own index is the only one whose left and right sides both avoid it. Every other index has the zero on one side, so its answer is `0`. For `[0, 1, 2]`, the answer is `[2, 0, 0]`: the zero's slot gets `1 * 2`, and the other slots get a side that contains the zero.

With two zeros, every index has a zero on at least one side, so every answer is `0`. `[0, 0, 3]` gives `[0, 0, 0]`. Three or more zeros behave the same way.

The division version needs to count zeros and special-case the zero index, which is more code than the scan. The scan's behavior falls out of the multiplication identity, so it needs no zero handling at all.

## The arrays

`suffixProduct = [0] * n` and `result = [0] * n` create lists of `n` references to the integer `0`. Integer objects are immutable, and each assignment `suffixProduct[i] = product` rebinds that slot to a different integer, so the slots never interfere.

The same syntax with a mutable element is a trap. `[[0] * n] * n` creates `n` references to one inner list, so writing `grid[0][0] = 1` changes every row. The two-dimensional form needs a comprehension, `[[0] * n for _ in range(n)]`, which builds a fresh inner list per row. The full rule is in [`list-aliasing`](../techniques/list-aliasing.md).

## Cost

Let `n` be the length of `nums`. The suffix pass performs `n` multiplications and the forward pass performs `2n` (one for the result and one for the prefix update), so the time is `O(n)`. The suffix-array version uses `O(n)` extra space for the suffix array; the output version uses `O(1)` extra space, since the output is required by the problem and is not counted.

The naive per-index product is `O(n²)` time and `O(1)` extra space. The division version is `O(n)` time and `O(1)` extra space, but it uses division and needs zero handling, so it is a useful reference rather than a valid submission.

Python integers are arbitrary precision, so the products cannot overflow. In a fixed-width language, the problem guarantees that every prefix and suffix product fits in a 32-bit integer; the answer is a product of one prefix and one suffix, so it fits too. The running product in the suffix pass is a suffix product, and the running prefix is a prefix product, so both stay within the guarantee.

## Alternatives

Division is the first idea: multiply everything, then divide by `nums[i]`. It is `O(n)` and short, but the problem forbids division, and the zero case breaks it. The total product is zero as soon as any element is zero, so `total // nums[i]` raises `ZeroDivisionError` at the zero's index. A guard that returns the total for zero is also wrong: for `[0, 1, 2]` the total is zero, so the guard returns `[0, 0, 0]` instead of `[2, 0, 0]`. Counting the zeros and handling the one-zero case separately makes division correct, but the code is longer than the scan and still uses the forbidden operator.

Two full arrays, `left` and `right`, are the direct statement of the derivation: fill `left` forward, fill `right` backward, multiply them. That is `O(n)` time and `O(n)` extra space for two arrays. The suffix-array version drops one array by carrying the left product in a scalar; the output version drops the other by storing one side's products in the result.

A single array that holds one side's products plus a pass for the other side is the output version above. The suffix-first version computes right products into the output and sweeps forward; the prefix-first version computes left products into the output and sweeps backward. Both use `O(1)` extra space beyond the output and are the version to remember.

## Edge cases

For `n = 2`, the answer is the two values swapped: `[a, b]` gives `[b, a]`. The code handles it because each index has one side of length one and the other side empty.

An array of all ones gives all ones. An array of all zeros gives all zeros. A single zero gives one nonzero answer at the zero's index. Two or more zeros give all zeros. Negative values need no special case: the sign of each answer is the product of the signs on its two sides, and the multiplication carries it.

The constraints start at `n = 2`. For `n = 0` the code returns `[]`; for `n = 1` it returns `[1]`, the empty product. Those cases are outside the judge but consistent with the definition.

The guarantee that prefix and suffix products fit in 32 bits is what makes the fixed-width version safe. The full product used by the division version also fits, so overflow is a separate concern; the zero case and the no-division rule are the reasons to avoid it.

## What goes wrong

Capturing the suffix after multiplying by the current value includes the current value in the suffix. The result at every index then contains the full product. For `[1, 2, 3, 4]`, the suffix becomes `[24, 24, 12, 4]` and the answer becomes `[24, 24, 24, 24]`.

Forgetting to reset the running product to `1` before the forward pass starts the prefix at the total product. For `[1, 2, 3, 4]`, the result is `[576, 288, 192, 144]`.

Updating the prefix before using it has the same effect on the forward side: `product *= nums[i]` followed by `result[i] = product * suffixProduct[i]` includes the current value in both halves. The answer becomes the full product at every index, `[24, 24, 24, 24]` for the same input.

Writing the backward loop as `range(n - 1, 0, -1)` stops before index `0`, so `suffixProduct[0]` keeps its initial zero. For `[1, 2, 3, 4]`, the result is `[0, 12, 8, 6]`. The stop value must be `-1` to include index `0`. Writing it as `range(n - 2, -1, -1)` skips the last index instead.

Initializing the running product to `0` instead of `1` zeroes every answer, because zero absorbs every multiplication. The empty product is `1`; that is the identity the boundaries need.

Using division raises `ZeroDivisionError` on any zero, and a zero guard that returns the total is wrong for the one-zero case. For `[0, 1, 2]`, the guard returns `[0, 0, 0]` while the answer is `[2, 0, 0]`.

Returning the suffix array instead of the result gives the right products for the wrong indices: `[24, 12, 4, 1]` for `[1, 2, 3, 4]`.

Reusing the suffix array as the output is safe only because of the read-before-write order: `answer[i]` is read for its right product and immediately overwritten, and the forward pass never visits `i` again. It becomes a bug if the passes are reordered, if a slot is overwritten before its old value is read, or if two names for the same list are treated as independent arrays after one role has been destroyed. The array changes roles deliberately; make that invariant explicit.

Using a separate `rightProduct` array and then allocating a second `answer` array is correct, but it misses the follow-up's `O(1)` space bound. The forward pass reads `rightProduct[i]` once and immediately overwrites `answer[i]`, so the output can hold the right products and be overwritten in place. See [using a separate right-product array](../common-mistakes.md#using-a-separate-right-product-array-when-the-output-can-hold-it).

The arrays here are one-dimensional lists of integers, so `[0] * n` is safe: each slot is rebound when it is assigned, and the shared `0` is immutable. A two-dimensional table is the trap: `[[0] * n] * n` repeats the same inner list, so `grid[0][0] = 1` changes every row. The fix is `[[0] * n for _ in range(n)]`. The rule is written out in [`list-aliasing`](../techniques/list-aliasing.md).

## To remember

The answer at index `i` is the product of the left side times the product of the right side. Build the right products backward, then sweep forward with a running left product, capturing the running product before multiplying in the current value. The empty product is `1`, which makes the boundaries and the zeros work without special cases. The output array can hold one side's products and then be overwritten with the other side, which brings the extra space to `O(1)`. Division is the tempting shortcut; zeros and the problem statement rule it out.

The mechanism is written out once in [`techniques/prefix-suffix-products.md`](../techniques/prefix-suffix-products.md), together with the prefix-sum, running-count, and running-minimum variants. The list-initialization rule is in [`techniques/list-aliasing.md`](../techniques/list-aliasing.md).
