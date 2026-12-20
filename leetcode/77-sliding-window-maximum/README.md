# Sliding Window Maximum: A Decreasing Deque of Indices

*A fixed-size window moves right one step at a time. Recomputing the maximum of every window costs `O(nk)`. A monotonic deque stores candidate indices whose values are non-increasing from front to back. The front is always the current window maximum. When a new value arrives, every smaller value behind it is dominated: the new value is at least as large and will stay in the window longer. Store indices, not values, so the front can be removed when it leaves the window.*

> **Which solution is mine:** [My solution: monotonic deque of indices](#my-solution-monotonic-deque-of-indices) is the solution I wrote, with the redundant `max(nums[q[0]], nums[right])` simplified to `nums[q[0]]` and the import cleaned up.

Part of the [`leetcode/`](../) section. The two order-sensitive details are in [Comparing the new value with the deque head instead of the tail](../common-mistakes.md#comparing-the-new-value-with-the-deque-head-instead-of-the-tail) and [Reading the window maximum before removing the expired front](../common-mistakes.md#reading-the-window-maximum-before-removing-the-expired-front).

## The problem

> You are given an array of integers `nums` and a sliding window of size `k` moving from the very left to the very right. You can only see the `k` numbers in the window. Each time the window moves right by one position, return the maximum of the window.

```text
Example 1
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]

Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7
```

```text
Example 2
Input: nums = [1], k = 1
Output: [1]
```

The constraints are `1 <= nums.length <= 10^5`, `-10^4 <= nums[i] <= 10^4`, and `1 <= k <= nums.length`.

Problem link: [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) (LeetCode 239).

## The brute-force scan

The direct solution takes the maximum of every window:

```python
ans = []
for right in range(k - 1, len(nums)):
    ans.append(max(nums[right - k + 1:right + 1]))
```

There are `n - k + 1` windows, and each maximum scan costs up to `k`, so the time is `O(nk)`. When `k` is close to `n`, that is effectively `O(n^2)`. The same values are scanned again and again, and most of them cannot be the maximum.

## The key observation: a newer, larger value dominates an older, smaller one

Suppose `i < j` and `nums[i] < nums[j]`. Any future window that contains `i` and ends at or after `j` also contains `j`. The value at `j` is larger, and its index is later, so it stays in the window longer. While `j` is present, `i` can never be the maximum. Therefore `i` can be discarded as soon as `j` arrives.

This is **dominance pruning**:

```text
older, smaller value  ->  cannot beat the newer, larger value
newer, larger value   ->  stays longer and wins while it is present
```

The deque keeps the surviving candidates in increasing index order. Their values are non-increasing from front to back, so the front is the largest surviving value.

The code uses strict `<`:

```python
while q and nums[q[-1]] < nums[right]:
    q.pop()
```

Equal values may remain, so the values are **non-increasing**, not necessarily strictly decreasing. That is safe: the older equal value expires first, and the newer equal value is still behind it. Using `<=` instead would remove the older equal and keep the deque strictly decreasing; both versions are correct. What matters is that a newer, larger value discards every smaller older value behind it; equal values may be kept or discarded.

## Why store indices instead of values

The deque needs to know when a candidate leaves the window. A value alone cannot tell you that:

```text
nums = [3, 3, 3], k = 2
```

If the deque stored values, it could not distinguish the first `3` from the second. Indices make expiry exact:

```text
window ends at right
valid indices are right - k + 1 ... right
an index <= right - k is outside the window
```

So the deque stores indices and compares values through the array:

```python
nums[q[-1]]   # value of the candidate at the back
q[0]          # index of the current maximum candidate
```

## The deque invariants

After each step, the deque satisfies all of these:

1. **Indices increase** from front to back.
2. **Values do not increase** from front to back.
3. Every index in the deque is inside the current window.
4. The front index points to the maximum value in the current window.

The first two invariants are maintained by pruning from the back. The third is maintained by expiring from the front. The fourth follows from the first three: the front is the largest value among all surviving candidates, and every discarded candidate was either dominated or expired.

## The algorithm

### 1. Build the first window

For each index `i` in `0 .. k - 1`:

1. Pop smaller values from the back. They are dominated by `nums[i]`.
2. Append `i`.

The front of the deque is now the index of the first window's maximum.

### 2. Slide the window

For each `right` from `k` to `n - 1`:

1. **Prune the back.** Pop while the back value is smaller than `nums[right]`.
2. **Append `right`.** It is now a candidate for this and future windows.
3. **Expire the front.** If `q[0] <= right - k`, that index is outside the window; pop it.
4. **Record the maximum.** The front is now the maximum of the current window.
5. **Advance `right`.**

The order matters:

```text
prune back  ->  append current  ->  expire front  ->  read front
```

- Pruning before appending means the current value is compared with the existing candidates, not with itself.
- Expiring before reading means the front is not a stale index that just left the window.
- After appending, the deque is never empty, so reading `q[0]` is safe.

## Why one expiry check is enough

At each step, the window moves right by exactly one index. The previous step already removed every index that was outside the previous window. The only index that can newly expire is `right - k`:

```text
previous window: [right - k, right - 1]
current window:  [right - k + 1, right]
newly expired:    right - k
```

If the deque's front is `right - k`, pop it. The next index is greater than `right - k`, so it is still valid. That is why the submitted code uses `if`, not `while`. A `while` loop is also correct and more defensive, but it is not required under this invariant. See [Using a while loop for a one-step change](../common-mistakes.md#using-a-while-loop-for-a-one-step-change).

## My solution: monotonic deque of indices

```python
from collections import deque

class Solution:
    def maxSlidingWindow(self, nums: list[int], k: int) -> list[int]:
        if not nums:
            return []

        q = deque()
        maximum = float("-inf")
        ans = []

        for i in range(k):
            maximum = max(maximum, nums[i])
            while q and nums[q[-1]] < nums[i]:
                q.pop()
            q.append(i)

        ans.append(maximum)

        right = k
        n = len(nums)

        while right < n:
            while q and nums[q[-1]] < nums[right]:
                q.pop()
            q.append(right)

            if q[0] <= right - k:
                q.popleft()

            ans.append(nums[q[0]])
            right += 1

        return ans
```

The `maximum` variable is only used for the first window. After the initial loop, `nums[q[0]]` is the same maximum, so the later windows read the answer directly from the deque. A running maximum would be wrong after the first window: the old maximum can leave the window, and a maximum cannot be "unset" by taking `max` with the next value.

The `if not nums` guard is redundant under the problem constraints, but it is harmless. The method is `popleft()` with a lowercase `l`, not `popLeft()`; see [Misspelling deque or popleft](../common-mistakes.md#misspelling-deque-or-popleft).

## Trace of Example 1

Input: `nums = [1, 3, -1, -3, 5, 3, 6, 7]`, `k = 3`.

First window:

```text
i = 0, value  1: q = [0]
i = 1, value  3: pop 0, q = [1]
i = 2, value -1: q = [1, 2]

first answer: nums[1] = 3
```

Now slide:

| `right` | `nums[right]` | Deque after prune + append | Expired front? | Answer |
| ---: | ---: | --- | --- | ---: |
| 3 | -3 | `[1, 2, 3]` values `3, -1, -3` | no | 3 |
| 4 | 5 | `[4]` value `5` | no | 5 |
| 5 | 3 | `[4, 5]` values `5, 3` | no | 5 |
| 6 | 6 | `[6]` value `6` | no | 6 |
| 7 | 7 | `[7]` value `7` | no | 7 |

The result is `[3, 3, 5, 5, 6, 7]`.

At `right = 4`, the new value `5` pops `-3`, `-1`, and `3` from the back. They are all smaller and older, so none of them can be the maximum while `5` is in the window.

## Expiry trace with a decreasing array

Example 1 never has to pop an expired front because a new larger value keeps replacing the whole deque. A decreasing array shows expiry clearly:

```text
nums = [9, 8, 7, 6], k = 3

first window: q = [0, 1, 2] values 9, 8, 7
answer: 9

right = 3, value 6
  prune: 7 < 6 is false
  append: q = [0, 1, 2, 3]
  expire: q[0] = 0 <= 3 - 3 = 0, so popleft
  q = [1, 2, 3] values 8, 7, 6
  answer: 8
```

The index `0` was the previous maximum, but it is no longer in the window `[8, 7, 6]`. The front moves to index `1`, which is the new maximum.

## Why the queue length is not the window length

The deque stores only candidates, not every element in the window. Its length can be less than `k`:

```text
nums = [5, 1, 2, 3, 4], k = 3

after the first window: q = [0, 2]  values 5, 2
right = 3, value 3:
  pop 2 because 2 < 3
  append 3
  q = [0, 3]  values 5, 3
```

The deque has length `2`, but the window has length `3`. More importantly, index `0` is now outside the window. A rule such as `while len(q) > k` would not remove it, because `2 > 3` is false. Expiry must use the index threshold:

```python
if q[0] <= right - k:
    q.popleft()
```

This is the difference between "how many candidates are stored" and "which indices are still in the window." See [Expiring deque entries by queue length instead of index](../common-mistakes.md#expiring-deque-entries-by-queue-length-instead-of-index).

## Why not use a heap?

A max-heap can also solve the problem, but it needs lazy deletion:

```python
import heapq

ans = []
heap = []  # (-value, index)

for right, value in enumerate(nums):
    heapq.heappush(heap, (-value, right))

    if right >= k - 1:
        while heap[0][1] <= right - k:
            heapq.heappop(heap)
        ans.append(-heap[0][0])
```

The heap may still contain expired non-top entries, so its size can grow to `O(n)`, and each push/pop costs `O(log n)`. The monotonic deque does better because it removes dominated candidates eagerly and expires the front by index:

| Approach | Time | Extra space | What it keeps |
| --- | ---: | ---: | --- |
| Scan every window | `O(nk)` | `O(1)` | Nothing |
| Max-heap + lazy deletion | `O(n log n)` | `O(n)` | Every pushed candidate until it reaches the top |
| Monotonic deque | `O(n)` | `O(k)` | Only surviving candidates |

The deque is the sliding-window version of the monotonic stack idea. A stack has one end and no index expiry; a deque uses the back for dominance pruning and the front for window expiry. The same candidate-elimination proof appears in [Previous Smaller Element](../techniques/previous-smaller-element.md).

## Cost

Let `n = len(nums)` and let `k` be the window size.

- **Time: `O(n)`.** Each index is appended once. Each index is popped at most once, either from the back because it is dominated or from the front because it expired. The nested `while` loops therefore perform at most `2n` deque operations in total, and each deque operation is `O(1)`.
- **Extra space: `O(k)`.** The deque can hold at most one index per element in the current window, so its size is at most `k`. The output list has `n - k + 1` entries; that is required output space, not auxiliary space.
- **No sorting and no heap.** The deque maintains the maximum order incrementally, so there is no `log` factor.

## Edge cases

- **`k = 1`:** every window is one element. The deque keeps at most one candidate, and the answer is `nums` itself.
- **`k = n`:** only the first window exists. The main loop never runs, and the answer has one entry.
- **All values negative:** the first-window maximum must be initialized below every possible value. `-inf` is safe; `0` is not.
- **All values equal:** with `<`, equal values remain in the deque. The older one expires first, and the newer one takes over. The front value never changes.
- **Strictly decreasing:** the deque holds every index in the window, and the front expires on each slide. This is the clearest expiry case.
- **Strictly increasing:** every new value pops all older candidates, so the deque holds only the current index.
- **Duplicate values:** indices, not values, identify the candidate that expires. A value-only deque cannot tell which copy is old.
- **Empty input:** outside the problem constraints; the guard returns `[]`.
- **No heap cleanup needed:** dominated values are removed immediately, and expired front values are removed by index.

## Mistakes worth naming

- **Comparing with the deque head instead of the tail while pruning.** The head is the current maximum; the dominated smaller values are at the back. Pop from the back until the tail is at least the new value. See [Comparing the new value with the deque head instead of the tail](../common-mistakes.md#comparing-the-new-value-with-the-deque-head-instead-of-the-tail).
- **Appending the current index before pruning.** Then the back is the current index, and `nums[q[-1]] < nums[right]` compares the value with itself, so no smaller candidates are removed.
- **Expiring by queue length.** The deque length is not the window length. Store indices and use `q[0] <= right - k`. See [Expiring deque entries by queue length instead of index](../common-mistakes.md#expiring-deque-entries-by-queue-length-instead-of-index).
- **Reading the maximum before expiring the front.** The front may be the index that just left the window, so the answer is stale. Expire first, then read `nums[q[0]]`. See [Reading the window maximum before removing the expired front](../common-mistakes.md#reading-the-window-maximum-before-removing-the-expired-front).
- **Carrying the previous window maximum forward.** The previous maximum may have expired. Taking `max(previous_max, new_value)` can never lower the answer, so it keeps a value that is no longer in the window.
- **Using `q[0] < right - k` instead of `<=`.** The index `right - k` is exactly one position before the current window, so it is expired. Use `<=`.
- **Initializing the first maximum to `0`.** For an all-negative array, zero beats every real value and becomes a fake maximum. Use `-inf` or read `nums[q[0]]` after building the deque. See [Initializing the first-window maximum to zero](../common-mistakes.md#initializing-the-first-window-maximum-to-zero).
- **Stopping at `right < n - k`.** The right edge must visit `k, k + 1, ..., n - 1`. For `n = 8`, `k = 3`, the last window ends at `7`, not `4`. See [Stopping the sliding window before the last windows](../common-mistakes.md#stopping-the-sliding-window-before-the-last-windows).
- **Forgetting `right += 1`.** The while loop never advances, so the same window is processed forever.
- **Using `q.pop()` when the expired element is at the front.** `pop()` removes the back; `popleft()` removes the front.
- **Storing values instead of indices.** A value cannot tell you when it leaves the window, especially with duplicates.
- **Using `popLeft()`.** Python's method is `popleft()` with a lowercase `l`.

## To remember

Keep a deque of indices with non-increasing values. For each new index, pop smaller values from the back because the new value is larger and will stay longer. Append the new index, then pop the front if its index is outside the window. The front is the maximum. Each index enters and leaves the deque once, so the total time is `O(n)` and the extra space is `O(k)`.

The order is the algorithm:

```text
prune back  ->  append  ->  expire front  ->  read front
```

Do not expire by queue length. Do not read the maximum before expiry. Do not keep a previous maximum after its index has left the window.
