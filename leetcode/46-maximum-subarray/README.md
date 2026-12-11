# Maximum Subarray: Brute Force, Why Sliding Window Does Not Fit, and Kadane's Algorithm

*Brute force checks every subarray. A sliding window cannot use its usual grow-and-shrink rule because negatives break the monotonicity it depends on. Kadane keeps only the best sum of a subarray ending at the current index: extend that suffix when it helps, or start fresh at the current element when it does not.*

Part of the [`leetcode/`](../) section.

## The problem

> Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

```text
Example 1
Input: nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Output: 6
Explanation: The subarray [4, -1, 2, 1] has the largest sum, 6.
```

```text
Example 2
Input: nums = [1]
Output: 1
```

```text
Example 3
Input: nums = [5, 4, -1, 7, 8]
Output: 23
Explanation: The whole array has the largest sum, 23.
```

The constraints are `1 <= nums.length <= 10^5` and `-10^4 <= nums[i] <= 10^4`.

Problem link: [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) (LeetCode 53).

## Brute force: enumerate every subarray

A subarray is determined by two indices: where it starts and where it ends. The brute-force solution tries every pair.

The simplest version sums each subarray from scratch:

```python
n = len(nums)
best = float("-inf")

for left in range(n):
    for right in range(left, n):
        total = 0
        for i in range(left, right + 1):
            total += nums[i]
        best = max(best, total)

return best
```

That is `O(n^3)`: `O(n^2)` subarrays, and up to `O(n)` work to sum each one.

The inner sum can be reused. For a fixed `left`, expand `right` and keep a running total:

```python
n = len(nums)
best = float("-inf")

for left in range(n):
    total = 0
    for right in range(left, n):
        total += nums[right]
        best = max(best, total)

return best
```

Now every subarray is still considered, but each one costs `O(1)` to update. The complexity is `O(n^2)` time and `O(1)` extra space.

This version is correct, and it makes the search space explicit. It is also too slow for `n = 10^5`: roughly `10^10` pair updates in the worst case. We need to avoid considering every `(left, right)` pair.

## Why sliding window does not fit

The usual sliding window relies on a monotonic condition. You expand the right edge, and when the window becomes invalid, you move the left edge until it becomes valid again. That works when moving an edge pushes the objective in a predictable direction.

Maximum subarray does not have that property. Adding a negative number lowers the sum. Removing a negative number raises the sum. The sign of the change is tied to the value being added or removed, not to the size of the window or the direction the pointers move.

Consider:

```text
nums = [5, -10, 6]
```

If the window is `[5]`, the sum is `5`. Expanding to `[5, -10]` lowers it to `-5`. Expanding again to `[5, -10, 6]` raises it to `1`, but the best subarray is `[6]` with sum `6`. The winning move is to discard the entire prefix and start at `6`.

A standard sliding window has no "the window is too large" or "the window is invalid" condition that tells it to abandon the prefix. The decision is not about the window's size; it is about whether the running prefix is helping or hurting.

Another example:

```text
nums = [1, -3, 4]
```

The windows `[1]`, `[1, -3]`, and `[1, -3, 4]` have sums `1`, `-2`, and `2`. The best subarray is `[4]` with sum `4`. Again, the answer comes from dropping the prefix, not from sliding a fixed-size or validity-constrained window.

There is a subtle caveat. You *can* write a two-pointer variant that drops the left side whenever the running sum becomes negative. But that rule is not the usual sliding-window invariant; it is Kadane's reset expressed with a left pointer. Any version that works has to answer the same question: is the best suffix ending at the previous index worth keeping? That is a dynamic-programming decision, not a window-validity decision.

That is why the sliding-window mental model is the wrong one here. The problem is contiguous, but the objective is not monotonic in the window boundaries.

## Kadane's algorithm: keep the best suffix, not the total sum

Define:

```text
bestEndingHere = maximum sum of any subarray that ends at index i
```

Any subarray ending at `i` does one of two things:

1. It starts at `i`, or
2. It extends a subarray that ended at `i - 1`.

So the best sum ending at `i` is:

```python
bestEndingHere = max(nums[i], bestEndingHere + nums[i])
```

The first option starts fresh. The second option extends the previous best suffix. If the previous suffix is negative, adding it can only make `nums[i]` smaller, so starting fresh wins. If the previous suffix is positive, extending it adds value.

The answer is the maximum `bestEndingHere` over every index:

```text
answer = max(bestEndingHere at each i)
```

This is a one-dimensional dynamic program with one state. It does not need the total sum of everything seen so far.

Despite the variable name in the submitted code, `bestEndingHere` is **not** a cumulative sum. It is the best sum of a subarray that ends at the current position. That distinction is the whole algorithm.

## Trace of Example 1

`nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`.

| `i` | `nums[i]` | Extend previous | Start fresh | `bestEndingHere` | `maximum` |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | -2 | — | -2 | -2 | -2 |
| 1 | 1 | -1 | 1 | 1 | 1 |
| 2 | -3 | -2 | -3 | -2 | 1 |
| 3 | 4 | 2 | 4 | 4 | 4 |
| 4 | -1 | 3 | -1 | 3 | 4 |
| 5 | 2 | 5 | 2 | 5 | 5 |
| 6 | 1 | 6 | 1 | 6 | 6 |
| 7 | -5 | 1 | -5 | 1 | 6 |
| 8 | 4 | 5 | 4 | 5 | 6 |

At `i = 1`, extending the previous suffix gives `-1`, while starting at `1` gives `1`. Start fresh.

At `i = 3`, extending gives `2`, while starting at `4` gives `4`. Start fresh again.

At `i = 6`, the best suffix is `[4, -1, 2, 1]`, with sum `6`. Later elements do not beat it, so the answer is `6`.

## The code

```python
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        bestEndingHere = 0
        maximum = float("-inf")

        for num in nums:
            # Either extend the best subarray ending at the previous
            # index, or start a new subarray at the current element.
            bestEndingHere = max(num, bestEndingHere + num)
            maximum = max(maximum, bestEndingHere)

        return maximum
```

The constraints guarantee at least one element, so `maximum` is replaced by a real value on the first iteration. If the input could be empty, return `0` first or define the expected empty-array behavior explicitly.

`maximum` starts at `float("-inf")` so an all-negative array works. Starting it at `0` would answer `0` for `[-3, -1, -2]`, but the correct answer is `-1`: the subarray `[-1]` is the best one.

The same loop can start from `nums[0]` and avoid `-inf`:

```python
bestEndingHere = nums[0]
maximum = nums[0]

for num in nums[1:]:
    bestEndingHere = max(num, bestEndingHere + num)
    maximum = max(maximum, bestEndingHere)

return maximum
```

Both versions are `O(n)` time and use `O(1)` extra space.

## When to use Kadane's algorithm

Kadane is the right tool when all of these are true:

- The answer is over a **contiguous** subarray.
- The score is additive: extending a subarray adds the next value to its sum.
- Negative values are allowed, and dropping a negative prefix can improve the answer.
- The best answer ending at `i` can be written using only the best answer ending at `i - 1`.

The reusable move is not "add everything." It is:

```text
Keep the best suffix ending here.
If that suffix is negative, it is a liability; start over at the next element.
```

Kadane also works when every number is positive, but then the answer is simply the whole array. Its value shows up when negatives make the choice between extending and restarting meaningful.

Do not reach for Kadane when:

- The window size is fixed. Use a fixed-size sliding window.
- The problem has a monotonic validity condition, such as "sum at most `k`" with non-negative numbers. A sliding window is the natural fit.
- The problem asks for a subsequence rather than a contiguous subarray. That is a different DP.
- You need all subarrays or their count. Kadane only keeps the best suffix, not the full set.

A useful comparison:

| Approach | Time | Space | What it does |
| --- | ---: | ---: | --- |
| Naive brute force | `O(n^3)` | `O(1)` | Tries every subarray and sums it from scratch. |
| Brute force with running sum | `O(n^2)` | `O(1)` | Tries every start and expands the end. |
| Kadane's algorithm | `O(n)` | `O(1)` | Keeps the best subarray ending at each index. |

## Mistakes worth naming

**Using a plain cumulative sum.** `total += num` computes the sum of everything seen so far, not the maximum subarray. For `[5, -10, 6]`, the total is `1`, but the answer is `6`. The update must be `max(num, previousBest + num)`.

**Initializing the maximum to `0`.** This makes every all-negative array return `0`. For `[-3, -1, -2]`, the correct answer is `-1`. Use `nums[0]` or `float("-inf")`.

**Returning `bestEndingHere` instead of the global maximum.** The best suffix at the final index is not necessarily the best suffix overall. For `[4, -1, 2, 1, -5]`, `bestEndingHere` ends at `1`, but the answer is `6`.

**Treating `bestEndingHere` as a cumulative sum.** It is the best sum of a subarray ending at the current index. It can decrease when a negative value is added, and it can reset to the current value.

**Trying to force a standard sliding window.** The window has no monotonic validity condition. A working reset rule is Kadane in disguise.

**Confusing subarray with subsequence.** A subarray is contiguous. You cannot skip a negative value in the middle and keep both sides. `[4, 2]` from `[4, -1, 2]` is a subsequence, not a subarray.

**Forgetting the all-negative case.** It is the case that exposes both the `0` initialization bug and any assumption that the answer must be positive.

## To remember

Brute force tries every `(left, right)` pair, which is `O(n^2)` even with a running sum. Sliding window does not apply because negatives break the monotonic relationship between window size and window sum. Kadane's algorithm keeps `bestEndingHere`, the best sum of a subarray ending at the current index, and updates it with `max(num, bestEndingHere + num)`. The answer is the maximum value that state ever reaches. The result is `O(n)` time and `O(1)` space.
