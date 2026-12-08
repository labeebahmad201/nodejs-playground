# Kth Largest Element in an Array: Keep k Candidates and Evict the Smallest

*The kth largest is a rank, not a full ordering. Sorting finds it only after ordering every value. A min-heap of size k keeps just the candidates that can still matter: whenever it grows past k, it drops the smallest candidate, so its root is the kth largest when the scan ends.*

Part of the [`leetcode/`](../) section. This is the bounded-heap pattern from [Keeping only the best k](../techniques/bounded-heap.md) applied to the values themselves; [`24-top-k-frequent-elements`](../24-top-k-frequent-elements/) uses the same shape with frequency as the priority.

## The problem

> Given an integer array `nums` and an integer `k`, return the `k`th largest element in the array.
>
> Note that it is the `k`th largest element in the sorted order, not the `k`th distinct element.
>
> Can you solve it without sorting?

```text
Example 1
Input:  nums = [3,2,1,5,6,4], k = 2
Output: 5
Explanation: The sorted order is [1,2,3,4,5,6], and the 2nd largest is 5.

Example 2
Input:  nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
Explanation: The sorted order is [1,2,2,3,3,4,5,5,6],
and the 4th largest is 4.
```

The constraints are `1 <= k <= nums.length <= 10^5` and `-10^4 <= nums[i] <= 10^4`.

The second example is the one that catches the wording: the `k`th largest is a position in the sorted array, not the `k`th different value. Duplicates still occupy their own positions.

## Sorting is the baseline

The direct solution is to sort and index from the end:

```python
nums.sort()
return nums[len(nums) - k]
```

Sorting descending and taking `nums[k - 1]` is the same idea:

```python
nums.sort(reverse=True)
return nums[k - 1]
```

This is `O(n log n)` time. It is simple, correct, and often the right choice when `k` is close to `n`, but it orders every value even though the problem asks for one rank.

The question is whether the full order is necessary. It is not. If `k` is small, most of the sorted array is irrelevant to the answer.

## What gets evicted?

Keep a heap of at most `k` candidates while scanning the array. When the heap grows past `k`, one value has to go. The important question is:

> Which value should be removed?

For the `k` largest, remove the **smallest** value currently kept. That value cannot be the `k`th largest, because the heap already contains at least `k` values greater than or equal to it.

For example, if the heap holds `[3, 5]` and `k = 2`, the value `3` is the smallest kept. If a new value arrives and the heap becomes `[3, 5, 6]`, the value `3` cannot be in the top two: `5` and `6` are both at least as large. Removing `3` is safe.

A **min-heap** exposes the smallest value at its root, so it is exactly the structure that can remove the value we are willing to lose. This is the key reversal:

- The problem says **largest**.
- The heap we need is a **min-heap**, because the heap removes its smallest value.

The word “largest” describes the answer, not the heap direction. The heap direction is determined by what must be evicted.

## Why a max-heap is the wrong choice

A max-heap puts the largest value at the root. If we use a max-heap limited to `k` values, the value removed at the size limit is the largest one — the very value the answer needs.

The choice follows from the eviction rule:

- To keep the `k` largest, evict the smallest kept value: **min-heap**.
- To keep the `k` smallest, evict the largest kept value: **max-heap**.

This is recorded in the [common mistakes key](../common-mistakes.md#using-a-max-heap-to-keep-the-largest-k-elements) because the wording “largest” makes the max-heap feel natural even though it removes the answer.

## The bounded min-heap

Scan every number. Push it into the min-heap. If the heap now holds more than `k` values, pop its root.

```python
min_heap = []

for num in nums:
    heapq.heappush(min_heap, num)
    if len(min_heap) > k:
        heapq.heappop(min_heap)

return min_heap[0]
```

The heap is never allowed to grow beyond `k + 1`, and it is immediately reduced back to `k`. The root is the smallest value among the `k` candidates kept.

At the end, the heap holds the `k` largest values, in heap order. Its root is the smallest of those `k` values, which is exactly the `k`th largest.

## Trace

For `nums = [3, 2, 1, 5, 6, 4]` and `k = 2`:

```text
push 3                  heap [3]
push 2                  heap [2, 3]
push 1                  heap [1, 2, 3]  -> pop 1  -> [2, 3]
push 5                  heap [2, 3, 5]  -> pop 2  -> [3, 5]
push 6                  heap [3, 5, 6]  -> pop 3  -> [5, 6]
push 4                  heap [4, 5, 6]  -> pop 4  -> [5, 6]

root: 5
```

The sorted array is `[1, 2, 3, 4, 5, 6]`, so the 2nd largest is `5`. The heap keeps `[5, 6]`; the root is the smaller of the two, which is the answer.

If `k = 1`, the same loop keeps a heap of size one. Each new value replaces the previous maximum if it is larger, so the root is the largest value.

## The code

```python
import heapq


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        min_heap: list[int] = []

        for num in nums:
            heapq.heappush(min_heap, num)

            if len(min_heap) > k:
                heapq.heappop(min_heap)

        return min_heap[0]
```

The size check is an `if`, not a `while`. Each iteration adds exactly one value, so the heap can exceed `k` by at most one. One pop restores the limit. A `while` loop is not wrong, but it suggests an imbalance that cannot occur.

The final return needs no empty guard. The constraints guarantee `1 <= k <= nums.length`, so at least one value is pushed and the heap always contains `k` values. Returning `-1` for an empty heap would be unsafe anyway: `-1` is a valid array value, so it can be confused with a real answer. If defensive code were needed, raising an error would be clearer.

## Cost

Let `n = len(nums)`.

- Each of the `n` values is pushed once: `O(log k)` per push.
- The heap is popped at most `n - k` times: `O(log k)` per pop.
- The total time is `O(n log k)`.
- The heap holds at most `k` values, so the space is `O(k)`.

Sorting costs `O(n log n)` and often uses `O(n)` space if a sorted copy is returned. The bounded heap replaces `log n` with `log k`. If `k` is much smaller than `n`, that is a real improvement. If `k` is close to `n`, `log k` is close to `log n`, and sorting is simpler and may be faster in practice.

## Edge cases

- **`k = 1`:** the heap of size one tracks the maximum, so the result is the largest value.
- **`k = n`:** every value stays in the heap. The heap version is still correct, but sorting is simpler and has a better constant.
- **Duplicates:** every occurrence counts. The heap does not deduplicate, which matches the problem’s “sorted order, not distinct” wording.
- **Negative values:** ordinary integer comparisons work; no special handling is needed.
- **Already sorted input:** the heap does not exploit the order, but it still returns the correct rank.
- **Invalid `k`:** the constraints rule out `k = 0` or `k > n`. A defensive implementation could raise, but the judge never supplies those cases.

## Mistakes

**Choosing a max-heap because the problem says “largest.”** The heap removes its root. For the `k` largest, the root must be the smallest kept value, so the heap must be a min-heap. A max-heap would evict the largest value, which is the one the answer needs.

**Using a `while` loop for the size correction.** One push increases the size by one, so one `if` and one pop are enough. The loop does not change the result, but it obscures the bound.

**Indexing the sorted array from the wrong end.** After ascending sort, the `k`th largest is `nums[n - k]`, not `nums[k]`. After descending sort, it is `nums[k - 1]`. An off-by-one here is easy to miss on small tests.

**Treating the answer as the `k`th distinct value.** Duplicates occupy separate positions in the sorted order. In `[3,2,3,1,2,4,5,5,6]` with `k = 4`, the answer is `4`, even though there are fewer than four distinct values above it.

**Reading the heap root at `min_heap[-1]`.** The root is `min_heap[0]`; `-1` is the last slot of the underlying list, not the minimum. The `-1` habit comes from stacks. See the [common mistakes key](../common-mistakes.md#reading-a-heap-top-at-the-wrong-index).

**Returning a sentinel such as `-1` for an empty heap.** The constraints guarantee a non-empty heap, and `-1` can be a legitimate input. A sentinel would make an invalid state look like a real answer.

## Other options

`heapq.nlargest(k, nums)[-1]` implements the same bounded-heap idea and is the shortest version. It is still `O(n log k)` and uses `O(k)` space.

Quickselect partitions the array around a pivot until the `k`th largest is in place. Its average time is `O(n)` and it can be done in place, but its worst case is `O(n^2)`, and it mutates the input. The bounded heap has a predictable `O(n log k)` bound and is easier to reason about.

Sorting remains the simplest baseline. Use it when `k` is close to `n`, when the input may be reused in sorted form, or when clarity matters more than the extra logarithm.

## To remember

Ask what must be evicted. To keep the `k` largest values, evict the smallest kept value, so use a min-heap of size `k`. Push each value, and pop the root whenever the size exceeds `k`. The root is the `k`th largest at the end. The scan costs `O(n log k)` time and `O(k)` space, which beats sorting when `k` is much smaller than `n`.
