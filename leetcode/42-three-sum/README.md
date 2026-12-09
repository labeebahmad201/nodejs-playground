# 3Sum: Fix One Value, Then Two Pointers

*The brute force tries every triple of indices and filters duplicate answers with a set. Sorting changes the problem: fix one value `x`, and the other two values only need to sum to `-x`. A two-pointer scan finds those pairs in one pass, and sorting puts equal values next to each other so the duplicates can be skipped at their source.*

Part of the [`leetcode/`](../) section.

## The problem

> Given an integer array `nums`, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`.
>
> Notice that the solution set must not contain duplicate triplets.

```text
Example 1
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
```

```text
Example 2
Input: nums = [0,1,1]
Output: []
```

```text
Example 3
Input: nums = [0,0,0]
Output: [[0,0,0]]
```

The constraints are `3 <= nums.length <= 3000` and `-10^5 <= nums[i] <= 10^5`.

## First instinct: try every triple

The direct solution is three nested loops over indices `i < j < k`:

```python
seen = set()
for i in range(n):
    for j in range(i + 1, n):
        for k in range(j + 1, n):
            if nums[i] + nums[j] + nums[k] == 0:
                seen.add(tuple(sorted((nums[i], nums[j], nums[k]))))
```

The set is there because different index triples can hold the same three values. For example, the values `-1`, `0`, and `1` can be picked in more than one order, and after sorting the same values can be picked from different positions.

The loop structure repeats a lot of suffix scans:

```text
i=0 ── j=1 ── k=2,3,4,5
    ├─ j=2 ── k=3,4,5
    ├─ j=3 ── k=4,5
    └─ j=4 ── k=5

i=1 ── j=2 ── k=3,4,5
    ├─ j=3 ── k=4,5
    └─ j=4 ── k=5

i=2 ── j=3 ── k=4,5
    └─ j=4 ── k=5

i=3 ── j=4 ── k=5
```

The pair `(4,5)` is tested once for `i=0`, again for `i=1`, again for `i=2`, and again for `i=3`. The pair `(3,4)` is tested for `i=0`, `i=1`, and `i=2`. The same pair-sum work is being redone under every possible fixed first value. That is the repeated work the brute force is hiding.

## What the brute force reveals

The equation is the opening:

```text
x + y + z = 0
y + z = -x
```

Once `x` is fixed, the problem becomes a two-sum problem: find two values in the rest of the array that add to `-x`.

The brute force has to search every pair for every `x`, which is `O(n^3)`. If the array were sorted, the pair search would have structure. For a fixed `x`, start one pointer at the smallest remaining value and one at the largest. Their sum tells us which side to move:

- If the sum is too small, move the left pointer right to increase it.
- If the sum is too large, move the right pointer left to decrease it.
- If the sum matches, record the triplet.

This is the same invariant as the sorted two-sum problem. Sorting does not change which values are available; it only changes their order. Since the answer is a set of values, that is allowed. It also puts equal values next to each other, which is what makes duplicate skipping possible.

## Two pointers for the remaining pair

Fix `x = nums[i]`. The target for the other two values is `-x`. Set `left = i + 1` and `right = n - 1`.

While `left < right`, compute `total = nums[left] + nums[right]`. Because the array is sorted, moving `left` right can only increase the sum, and moving `right` left can only decrease it. If the sum is below the target, no pair using the current `left` can reach the target, even with the largest remaining `right`; discard `left`. If the sum is above the target, no pair using the current `right` can reach the target, even with the smallest remaining `left`; discard `right`.

The condition is `left < right`, not `left <= right`, because the two values must come from two different indices. When the pointers meet, there is no pair left to try.

## The first source of duplicates: the fixed value repeats

Sorting the main example gives:

```text
[-4, -1, -1, 0, 1, 2]
```

The two `-1` values are adjacent. Fix the first `-1` at index `1`. The target is `1`, and the pair scan finds:

```text
-1 + 2 = 1   -> [-1, -1, 2]
 0 + 1 = 1   -> [-1,  0, 1]
```

Now fix the second `-1` at index `2`. The target is still `1`, and the same pair `0 + 1` is still available. That would record `[-1, 0, 1]` again. The duplicate is not caused by the two-pointer scan; it is caused by choosing the same fixed value at a different index.

The fix is to skip a fixed value when it matches the value immediately before it:

```python
if i > 0 and nums[i] == nums[i - 1]:
    continue
```

The first occurrence of a value is processed fully. Every later occurrence would repeat the same target and the same possible pairs, so it is skipped.

## The second source of duplicates: the window values repeat

Duplicates can also live inside the pair window, after a match has already been found. Consider:

```text
[-2, 0, 0, 0, 2, 2]
```

Fix `-2`; the target is `2`. The first pair is `0 + 2`:

```text
[-2, 0, 0, 0, 2, 2]
     ^           ^       record [-2, 0, 2]
```

If the pointers move only one step, they land on another `0` and another `2`, and the same values produce the same triplet again:

```text
[-2, 0, 0, 0, 2, 2]
        ^        ^       same values: [-2, 0, 2] again
```

The duplicate here is inside the search window, not at the fixed index. The fix is to skip equal values after moving off a match:

```python
left += 1
right -= 1

while left < right and nums[left] == nums[left - 1]:
    left += 1

while left < right and nums[right] == nums[right + 1]:
    right -= 1
```

The outer skip and the inner skip handle different duplicates. The outer skip prevents the same fixed value from starting a second search. The inner skip prevents the same pair values from being recorded again inside one search. Both are needed.

There is also an ordering issue: the same three values can be chosen in different index orders. Sorting and restricting the pair search to indices after `i` gives each triplet a canonical left-to-right order, so that source disappears.

## Why both pointers move after a match

After a match, the current `left` and `right` values satisfy:

```text
nums[left] + nums[right] = target
```

If `right` stays fixed and `left` moves to a larger value, the sum becomes greater than the target. Every later `left` is even larger, so none can pair with this `right`. If `left` stays fixed and `right` moves to a smaller value, the sum becomes less than the target. Every earlier `right` is even smaller, so none can pair with this `left`.

Both current values are exhausted as partners. Moving both pointers discards both of them at once. The next sum can be smaller, larger, or equal to the target; the next iteration handles whichever it is. Moving both does not mean the values change by the same amount, only that both candidates have been ruled out.

## Dry run

Start with `nums = [-1,0,1,2,-1,-4]` and sort it:

```text
[-4, -1, -1, 0, 1, 2]
```

At `i = 0`, `x = -4` and the target is `4`. The pair scan never reaches `4`, so it records nothing.

At `i = 1`, `x = -1` and the target is `1`:

```text
left = 2 (-1), right = 5 (2)  -> -1 + 2 = 1  record [-1,-1,2]
left = 3 ( 0), right = 4 (1)  ->  0 + 1 = 1  record [-1, 0,1]
```

At `i = 2`, the value is another `-1`, so the outer skip continues.

At `i = 3`, `x = 0` and the target is `0`. The pair `1 + 2 = 3` is too large, so `right` moves left and the pointers meet. Nothing is recorded.

The result is:

```text
[[-1,-1,2],[-1,0,1]]
```

Notice that `[-1,-1,2]` is valid. The indices are distinct even though the values are equal. The problem requires distinct indices, not distinct values.

## The code

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        n = len(nums)
        ans = []

        for i in range(n):
            # The same fixed value would repeat the same target and pairs.
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            target = -nums[i]
            left = i + 1
            right = n - 1

            while left < right:
                total = nums[left] + nums[right]

                if total < target:
                    left += 1
                elif total > target:
                    right -= 1
                else:
                    ans.append([nums[i], nums[left], nums[right]])

                    # Both current values are exhausted; discard both.
                    left += 1
                    right -= 1

                    # Skip equal values inside the pair window.
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1

        return ans
```

## Cost

Sorting costs `O(n log n)`. For each fixed `i`, the two-pointer scan visits each remaining index at most once, so it costs `O(n)`. The outer loop runs `n` times, making the total `O(n^2)`. The extra space is `O(1)` apart from the output and the sorting implementation; the output can contain `O(n^2)` triplets in the worst case.

## Mistakes worth naming

The first mistake is confusing distinct indices with distinct values. `[-1,-1,2]` is valid because the two `-1`s come from different indices. Only the indices must differ.

The second mistake is skipping duplicates only at the fixed index. That handles the outer source, but the pair window can still contain equal values and record the same triplet twice. Both skips are required. This is collected in the [common mistakes key](../common-mistakes.md#skipping-duplicates-only-at-the-fixed-index-in-3sum).

The third mistake is moving only one pointer after a match. The current left and right values are both exhausted; keeping one of them cannot produce a new valid pair. Move both, then skip equal runs.

The fourth mistake is using `left <= right`. When the pointers meet, there is only one index left, so the same index would be used twice. The loop must use `left < right`.

The fifth mistake is using the wrong sign for the target. The two remaining values must sum to `-nums[i]`, not `nums[i]`; the total has to cancel.

The sixth mistake is sorting but not using the order. Without sorting, the two-pointer movement has no monotonic meaning, and equal values are not adjacent for skipping.

## To remember

Sort first. Fix one value `x`, then find two values summing to `-x` with left and right pointers. Skip a fixed value when it repeats. After a match, move both pointers and skip equal values inside the window. The outer skip handles duplicate starting values; the inner skip handles duplicate pair values. Both are part of the same invariant: after sorting, equal values are adjacent, so duplicates can be prevented instead of generated and filtered.
