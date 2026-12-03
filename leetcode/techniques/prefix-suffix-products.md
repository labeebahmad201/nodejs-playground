# Prefix and Suffix Products: Capture Before You Update

*The product of everything except one index is the product of everything before it times the product of everything after it. A forward running product and a backward running product compute both halves in linear time, and the order of the capture and the update decides which half you get.*

Part of the [`techniques/`](./) collection.

## The two running products

A running product is a scalar that accumulates as the loop advances. Before the update at index `i`, it holds the product of the elements already processed. After the update, it holds the product including `nums[i]`.

The forward loop starts with `prefix = 1` and visits indices `0..n-1`. Before the update, `prefix` is the product of `nums[0..i-1]`; after `prefix *= nums[i]`, it is the product of `nums[0..i]`. The backward loop is the mirror: with `suffix = 1` and indices `n-1..0`, `suffix` before the update is the product of `nums[i+1..n-1]`, and after the update it includes `nums[i]`.

The empty product is `1`. That is the value at the boundary: the product of no elements is `1`, which is the identity for multiplication. Starting either running product at `1` is what makes the first and last indices work without a branch.

## Capture before update

The exclusive product is the one the question usually wants. "Everything except `i`" is the product of the left side times the product of the right side, and each side excludes `i`. The running product before the update is exactly the exclusive product; the running product after the update is the inclusive product.

That gives the rule: capture the running product before multiplying in the current element when the answer needs the product of the other elements. Update first only when the answer needs the product including the current element, such as a prefix-product array where `prefix[i]` is the product of `nums[0..i]`.

The two-array form writes the rule directly:

```python
left = [1] * n
right = [1] * n

prefix = 1
for i in range(n):
    left[i] = prefix
    prefix *= nums[i]

suffix = 1
for i in range(n - 1, -1, -1):
    right[i] = suffix
    suffix *= nums[i]

result = [left[i] * right[i] for i in range(n)]
```

`left[i]` is the product of everything before `i`, and `right[i]` is the product of everything after `i`. The result is their product.

## Folding one side into the output

The left array can live in the result, which removes one allocation:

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

The first pass stores the exclusive left product. The second pass multiplies in the exclusive right product. The output array is the only array, and the two scalars are the only extra state. When the problem does not count the output as extra space, this is `O(1)` extra space.

The suffix array can be folded the same way, by storing the right products first and sweeping forward with a prefix. Either side can be the one that lives in the output; the other becomes the scalar. The forward version is the usual choice because it reads left to right and the result is in the natural order.

## A trace

For `nums = [1, 2, 3, 4]`, the exclusive products are:

```text
index      0    1    2    3
left       1    1    2    6
right     24   12    4    1
result    24   12    8    6
```

The forward trace of the output version:

```text
start                  result [1, 1, 1, 1]    prefix 1
i = 0  result[0] = 1   result [1, 1, 1, 1]    prefix 1
i = 1  result[1] = 1   result [1, 1, 1, 1]    prefix 2
i = 2  result[2] = 2   result [1, 1, 2, 1]    prefix 6
i = 3  result[3] = 6   result [1, 1, 2, 6]    prefix 24
```

After the forward pass, `result` holds the left products `[1, 1, 2, 6]`. The backward pass multiplies in the right products:

```text
start                  result [1, 1, 2, 6]    suffix 1
i = 3  result[3] *= 1  result [1, 1, 2, 6]    suffix 4
i = 2  result[2] *= 4  result [1, 1, 8, 6]    suffix 12
i = 1  result[1] *= 12 result [1, 12, 8, 6]   suffix 24
i = 0  result[0] *= 24 result [24, 12, 8, 6]  suffix 24
```

The final `suffix` is the full product, `24`. It is never used after the loop, so the extra update on the last iteration is harmless.

## Zeros

The empty product is `1`, and a zero is absorbing: any product that includes a zero is `0`. The two running products need no zero branch because both facts are already part of multiplication.

With one zero, the zero's own index is the only one whose left and right sides both exclude it. Its answer is the product of the nonzero elements. Every other index has the zero on one side, so its answer is `0`. For `[0, 1, 2]`, the left products are `[1, 0, 0]` and the right products are `[2, 2, 1]`, so the result is `[2, 0, 0]`.

With two zeros, every index has a zero on at least one side, so every answer is `0`. `[0, 0, 3]` gives `[0, 0, 0]`. The pattern continues for any number of zeros.

Division needs a zero count and a special case for the zero index. The scan needs neither, which is why it is the better mechanism even when division is allowed.

## Where it shows up

Product of Array Except Self in [25-product-of-array-except-self](../25-product-of-array-except-self) is the pure form: left times right, with the output holding one side.

The same skeleton computes range sums with prefix sums. `prefix[i]` is the sum of `nums[0..i-1]`, and the sum over `[l, r]` is `prefix[r+1] - prefix[l]`. Subtraction is the inverse of addition, so the two-array form is unnecessary; the product version needs both sides because division is unavailable or unsafe.

A running count answers "how many of each value appeared before this index" and feeds frequency or anagram questions. The capture-before-update rule is the same: read the count before incrementing it if the current element should be excluded.

A running maximum or minimum is the non-invertible version. It can still be captured before the update, but it cannot be reconstructed from a total, so the two passes stay separate.

The "best price so far" problem is a running minimum plus a difference. The minimum is captured before the update, and the profit is the current price minus that minimum. The shape is one pass, one scalar, capture before update.

## Cost

Two passes over `n` elements take `O(n)` time. The two-array form uses `O(n)` extra space for `left` and `right`; the folded form uses `O(1)` extra space beyond the output. The output itself is `O(n)` and is required by the problem.

The naive per-index product is `O(n²)`: `n` indices times `n - 1` multiplications. The prefix and suffix passes replace the inner loop with a scalar that is reused, which is the whole saving.

## What goes wrong

Capturing after the update includes the current element. For `[1, 2, 3, 4]`, the suffix becomes `[24, 24, 12, 4]` and the result becomes `[24, 24, 24, 24]`. The same mistake on the prefix side produces the same all-`24` output.

Forgetting to reset the running product between passes starts the second pass with the total product. For `[1, 2, 3, 4]`, the result is `[576, 288, 192, 144]`.

Writing the backward loop as `range(n - 1, 0, -1)` stops before index `0`, so `right[0]` keeps its initial value. For `[1, 2, 3, 4]`, the result is `[0, 12, 8, 6]`. The stop value must be `-1` to include index `0`.

Starting a running product at `0` instead of `1` zeroes every answer, because zero absorbs every multiplication. The empty product is `1`.

Using division raises `ZeroDivisionError` on a zero, and a guard that returns the total for a zero is wrong for the one-zero case. For `[0, 1, 2]`, the guard returns `[0, 0, 0]` while the answer is `[2, 0, 0]`.

Aliasing the result to one of the product arrays, `result = right`, can work when each index is read before it is written and no later index reads it again. It destroys the array and breaks as soon as the loop order changes. Keep the two roles in separate lists, or fold the side into the output deliberately.

Initializing a two-dimensional table with `[[0] * n] * n` repeats one inner list. Every row changes together. The one-dimensional `[0] * n` in this technique is safe because the elements are integers and each slot is rebound; the full rule is in [`list-aliasing`](./list-aliasing.md).

## To remember

The product of everything except `i` is the product of the left side times the product of the right side. Run a product forward and backward, capture the running value before multiplying in the current element, and multiply the two halves. The empty product is `1`, which makes the boundaries and the zeros work without special cases. The output array can hold one side, which brings the extra space to `O(1)`.
