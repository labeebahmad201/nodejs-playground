# Non-overlapping Intervals: Sort by Start, Remove the Later Finish

*Minimizing removals is the same as maximizing the number of intervals kept. Sort the intervals by start so a new interval can only conflict with the last interval kept. When two intervals overlap, one must be removed: keep whichever ends earlier, because the earlier finish leaves more room for every later interval. Every overlap counts as one removal, whether the removed interval is the previous one or the current one.*

Part of the [`leetcode/`](../) section. This is the remove-instead-of-merge cousin of [Merge Intervals](../41-merge-intervals/).

## The problem

> Given an array of intervals `intervals` where `intervals[i] = [start_i, end_i]`, return the minimum number of intervals you need to remove to make the rest of the intervals non-overlapping.
>
> Note that intervals which only touch at a point are non-overlapping. For example, `[1, 2]` and `[2, 3]` are not overlapping.

```text
Example 1
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: [1,3] can be removed and the other intervals do not overlap.
```

```text
Example 2
Input: intervals = [[1,2],[2,3]]
Output: 0
Explanation: [1,2] and [2,3] only touch, so no removal is needed.
```

```text
Example 3
Input: intervals = [[1,2],[1,2],[1,2]]
Output: 2
Explanation: You need to remove two of the three identical intervals.
```

The constraints are `1 <= intervals.length <= 10^5`, `intervals[i].length == 2`, and `-5 * 10^4 <= start_i < end_i <= 5 * 10^4`.

Problem link: [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) (LeetCode 435).

## Sort by start before comparing anything

The input is not guaranteed to be sorted. An overlapping interval can appear anywhere, so comparing only adjacent intervals in the original order can miss conflicts.

Sort by starting point:

```python
intervals.sort(key=lambda interval: interval[0])
```

After sorting, the current interval's start is at least the previous kept interval's start. If the previous interval ends after the current one starts, they overlap. If the current start is at least the previous end, they do not overlap.

Treating each interval as `[start, end)` makes the endpoint rule visual:

```text
[1, 2)  and  [2, 3)
     ^
     touching at 2 is allowed: 2 < 2 is false
```

So the overlap test is strict:

```python
curr[0] < prev[1]
```

The comparison must be `<`, not `<=`. Equality means the intervals only touch.

## The comparison outcomes

Let `prev` be the last interval kept, and `curr` the next interval after sorting.

```text
prev starts <= curr starts
```

### No overlap: keep both

```text
prev:  [1, 2)
curr:       [2, 4)
```

`curr[0] >= prev[1]`, so the current interval starts after or exactly at the previous end. No removal is needed; `prev` becomes `curr`.

### Overlap, current ends earlier: keep current

```text
prev:  [1, 10)
curr:     [3, 5)
```

They overlap, and `prev[1] > curr[1]`. Keeping `[1,10)` would block every interval starting before `10`; keeping `[3,5)` blocks only until `5`. Replace `prev` with `curr` and count one removal.

### Overlap, previous ends earlier or equal: keep previous

```text
prev:  [1, 5)
curr:     [3, 10)
```

They overlap, and `prev[1] <= curr[1]`. Keep `prev` and discard `curr`. Count one removal.

If both end at the same point, either can be kept; the code keeps `prev` because the replacement test is strictly `prev[1] > curr[1]`.

### After a replacement: a shorter finish leaves room

```text
prev:  [2, 3)          (replaced [1,10) after the last overlap)
curr:       [4, 5)
```

The shorter interval leaves room for `[4,5)`; the original long interval would not have. That is the greedy reason for keeping the earlier finish.

## Why the earlier finish wins

If two intervals overlap, they cannot both be kept. Suppose their ends are `prev[1]` and `curr[1]`, with `prev[1] > curr[1]`. Every later interval starts at or after `curr[0]`. Keeping the interval that ends at `curr[1]` blocks no more future starts than keeping the one that ends at `prev[1]`, and leaves at least as much room. So keeping the earlier finish is never worse.

For example:

```text
intervals = [[1,10],[2,3],[4,5]]
```

Sorted order is `[1,10]`, `[2,3]`, `[4,5]`.

- `[1,10]` and `[2,3]` overlap. If you keep `[1,10]`, then `[4,5]` also overlaps it, forcing two removals.
- If you keep `[2,3]` instead, then `[4,5]` fits after it. Only one removal, `[1,10]`, is needed.

The greedy choice is not "remove the later interval in the input". It is "remove the interval with the later end".

## Why comparing only `prev` is enough

After sorting, all kept intervals are non-overlapping and their ends are increasing. Since `prev` is the last kept interval, every earlier kept interval ends at or before `prev` starts. The current interval starts at or after `prev` starts, so it cannot overlap any earlier kept interval. The only possible conflict is with `prev`.

That is the invariant that makes the single `prev` variable sufficient.

## The sweep and the counter

The state is:

- `prev`: the last interval kept so far.
- `counter`: the number of intervals removed.

For each `curr` after the first:

```python
if curr[0] < prev[1]:
    if prev[1] > curr[1]:
        prev = curr

    counter += 1
else:
    prev = curr
```

The key detail is that `counter += 1` belongs **outside** the inner `if`.

There are two overlap outcomes:

1. Keep `curr`, remove `prev`: `prev = curr` and `counter += 1`.
2. Keep `prev`, remove `curr`: leave `prev` unchanged and `counter += 1`.

In both cases exactly one interval is removed. Incrementing only when `curr` is discarded undercounts every time the shorter replacement wins. See [counting a removal only when the current interval is discarded](../common-mistakes.md#counting-a-removal-only-when-the-current-interval-is-discarded).

## The code

```python
class Solution:
    def eraseOverlapIntervals(self, intervals: list[list[int]]) -> int:
        n = len(intervals)
        if n == 0:
            return 0

        intervals.sort(key=lambda interval: interval[0])

        counter = 0
        prev = intervals[0]

        for i in range(1, n):
            curr = intervals[i]

            if curr[0] < prev[1]:
                # They overlap, so one of the two must be removed.
                if prev[1] > curr[1]:
                    # Current ends earlier; keep it instead of prev.
                    prev = curr

                # Whether prev or curr was discarded, one removal happened.
                counter += 1
            else:
                # Current starts at or after prev ends; no overlap.
                prev = curr

        return counter
```

The working version had a `print(intervals)` for debugging. It is removed here: it does not affect correctness, but it adds output and is not part of the answer. The `n == 0` guard is also defensive; the problem guarantees at least one interval.

## Trace of Example 1

Input:

```text
[[1,2],[2,3],[3,4],[1,3]]
```

After sorting by start:

```text
[[1,2],[1,3],[2,3],[3,4]]
```

```text
prev = [1,2], counter = 0

curr = [1,3]: 1 < 2  -> overlap
    prev end 2 > curr end 3? no  -> keep prev
    counter = 1                  (removed [1,3])

curr = [2,3]: 2 < 2  -> false
    prev = [2,3]

curr = [3,4]: 3 < 3  -> false
    prev = [3,4]

answer = 1
```

The touching pairs `[1,2]` / `[2,3]` and `[2,3]` / `[3,4]` are kept because the starts equal the previous ends.

## Trace of Example 3: duplicates

Input:

```text
[[1,2],[1,2],[1,2]]
```

```text
prev = [1,2], counter = 0

second [1,2]: 1 < 2  -> overlap
    prev end 2 > curr end 2? no  -> keep prev
    counter = 1

third [1,2]: 1 < 2  -> overlap
    prev end 2 > curr end 2? no  -> keep prev
    counter = 2

answer = 2
```

Each duplicate overlaps the kept interval, so all but one must be removed.

## Trace of the replacement case

Input:

```text
[[1,10],[2,3],[4,5]]
```

```text
prev = [1,10], counter = 0

curr = [2,3]: 2 < 10 -> overlap
    prev end 10 > curr end 3? yes -> prev = [2,3]
    counter = 1

curr = [4,5]: 4 < 3 -> false
    prev = [4,5]

answer = 1
```

The counter increments even though the code kept the current interval and replaced the previous one. That is the case the earlier buggy version missed.

## Compared with Merge Intervals

Both problems sort by start and sweep with one active interval, but the endpoint rule and the overlap action differ:

| | [Merge Intervals](../41-merge-intervals/) | Non-overlapping Intervals |
| --- | --- | --- |
| Goal | Combine overlapping ranges | Remove the fewest intervals |
| Touching at one endpoint | Merges | Does not overlap |
| Overlap test | `next_start <= current_end` | `curr[0] < prev[1]` |
| Action on overlap | Extend with `max(current_end, next_end)` | Remove the interval with the larger end |

In Merge Intervals, `[1,4]` and `[4,5]` become `[1,5]`. Here, `[1,4]` and `[4,5]` are both kept because they only touch.

## Time and space complexity

Let `n = len(intervals)`.

- **Sorting:** `O(n log n)`.
- **Scan:** each interval is compared once with `prev`: `O(n)`.
- **Total time:** `O(n log n)`, dominated by the sort.
- **Extra state:** `O(1)` for `prev`, `curr`, `counter`, and the loop index.
- **Sorting space:** Python's Timsort can use up to `O(n)` temporary pointers in the worst case, so the space is `O(n)` if the sort's working memory is counted; `O(1)` auxiliary state is used by the sweep itself.
- **Input mutation:** `intervals.sort(...)` sorts the caller's list in place. If the original order must be preserved, sort a copy and pay `O(n)` extra space.

## Edge cases

- **Empty input (`[]`):** returns `0` through the defensive guard; the official constraints use at least one interval.
- **One interval:** the loop never runs, so the answer is `0`.
- **Touching endpoints:** `[[1,2],[2,3]]` returns `0`; overlap is `curr[0] < prev[1]`, not `<=`.
- **Duplicate intervals:** `[[1,2],[1,2],[1,2]]` returns `2`; only one copy can remain.
- **Equal starts:** the shorter interval wins when the ends differ; the count still increments once per removal.
- **Equal ends:** the code keeps the previous interval and removes the current one; either choice gives the same future room.
- **Nested intervals:** `[[1,10],[2,3]]` keeps `[2,3]` and removes `[1,10]`.
- **All intervals disjoint:** every `curr[0] < prev[1]` is false, so the answer is `0`.
- **All intervals overlapping the same point:** only one can be kept, so `n - 1` are removed.
- **Negative start times:** sorting works normally; no assumption about nonnegative times is needed.
- **Very long intervals:** they do not change the overlap test; only `prev[1]` and `curr[1]` matter.
- **Large input (`n <= 10^5`):** `O(n log n)` is the required time; an `O(n^2)` pairwise scan is too slow.
- **Input order:** sorting mutates the input list; copy first if the caller needs the original order.
- **Debug output:** remove `print` statements from the final solution.

## Mistakes worth naming

**Counting a removal only when the current interval is discarded.** If the shorter current interval replaces `prev`, the previous interval was still removed. Increment outside the inner `if`. See [counting a removal only when the current interval is discarded](../common-mistakes.md#counting-a-removal-only-when-the-current-interval-is-discarded).

**Keeping the interval with the larger end.** If `prev[1] > curr[1]`, keeping `prev` blocks more future intervals and can force an extra removal later. Replace `prev` with the earlier-finishing `curr`.

**Using `<=` for the overlap check.** `[[1,2],[2,3]]` would be treated as overlapping and return `1` instead of `0`. Touching endpoints are allowed; use `<`.

**Assigning `prev = curr` unconditionally on overlap.** When `curr` ends later, keeping it throws away the shorter interval and makes future conflicts more likely. Only replace when `curr[1] < prev[1]`.

**Forgetting to set `prev = curr` when there is no overlap.** A stale `prev` makes the next comparison look at the wrong interval; the sweep must advance to the last kept interval.

**Not sorting by start.** Without sorting, an overlap can be anywhere in the list, and a single `prev` comparison can miss it. See [assuming the input is sorted](../common-mistakes.md#assuming-the-input-is-sorted) for the opposite trap: sortedness must be established before relying on adjacency.

**Trying to build the kept array instead of only counting.** The problem asks for the count; `prev` is enough state. Building a new list adds `O(n)` space without changing the answer.

**Forgetting that sorting mutates the input.** If the caller expects the original order after the call, sort a copy.

## To remember

Minimum removals equals total intervals minus the maximum number kept. Sort by start. Keep one `prev` interval; if `curr` starts at or after `prev` ends, keep both and advance `prev`. If they overlap, one removal is required: increment `counter` in both overlap branches, and retain whichever interval ends earlier so later intervals have the most room. Touching endpoints do not overlap, so the test is strict `<`. The sort dominates at `O(n log n)` time, with `O(1)` sweep state and possible `O(n)` sort workspace.
