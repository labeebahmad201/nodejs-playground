# Insert Interval: Three Cases in One Sorted Sweep

*The intervals are already sorted and non-overlapping. At each step the new interval is either completely before the current one, completely after it, or overlapping it. Append the intervals that are safely to the left, keep the new interval alive while it can still absorb more, and flush it once the next interval is clearly to its right.*

Part of the [`leetcode/`](../) section. This is the same interval sweep as [Merge Intervals](../41-merge-intervals/), with one interval inserted into an already sorted list.

## The problem

> You are given an array of non-overlapping intervals `intervals` where `intervals[i] = [start_i, end_i]` represent the start and the end of the `i`th interval, and `intervals` is sorted in ascending order by `start_i`. You are also given an interval `newInterval = [start, end]` that represents the start and end of another interval.
>
> Insert `newInterval` into `intervals` such that `intervals` is still sorted in ascending order by `start_i` and `intervals` still does not have any overlapping intervals. Merge the overlapping intervals if necessary.
>
> Return `intervals` after the insertion.

```text
Example 1
Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
```

```text
Example 2
Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
```

The new interval overlaps or touches `[3,5]`, `[6,7]`, and `[8,10]`; their union is `[3,10]`.

The constraints are `0 <= intervals.length <= 10^4`, `intervals[i].length == 2`, `0 <= start_i <= end_i <= 10^5`, and `newInterval.length == 2`. The input is already sorted by start and contains no overlaps.

## The three cases

At index `i`, compare the new interval with `intervals[i]`:

| Relationship | Test | What to do |
| --- | --- | --- |
| New is before current | `newInterval[1] < intervals[i][0]` | Append the new interval, then append the untouched remainder and return |
| New is after current | `newInterval[0] > intervals[i][1]` | Append the current interval and keep the new interval for later |
| They overlap | neither of the above | Merge both bounds into the new interval and keep scanning |

The two strict comparisons are the whole case split. The `else` is not a guess: if the new interval does not end before the current one starts, and does not start after the current one ends, the two ranges must intersect.

### New is before the current interval

The new interval ends before the current one begins:

```text
new:      [2, 3]
current:        [5, 8]
```

Because the input is sorted by start, every later interval also starts after the new interval ends. Nothing after this point can overlap the new interval, so the answer is complete:

```python
ans.append(newInterval)
return ans + intervals[i:]
```

This one branch handles several situations:

- the new interval belongs before the first interval (`i == 0`),
- the new interval belongs between two existing intervals,
- a merged new interval has just become disjoint from the next interval.

That is the useful part of the ordering. Once the new interval is safely to the left of the current one, there is no reason to inspect the rest of the array.

### New is after the current interval

The current interval ends before the new one begins:

```text
current:  [1, 2]
new:             [5, 6]
```

The current interval cannot overlap the new interval, so it is safe to append it:

```python
ans.append(intervals[i])
```

But the new interval is **not** appended yet. A later interval can still overlap it:

```text
current:  [1, 2]     append this
new:             [5, 7]
later:                [6, 8]   still overlaps new
```

Appending the new interval here would put it before an interval it should have absorbed. Keep it alive and continue.

### They overlap

If neither disjoint case is true, the intervals overlap:

```text
new:      [2, 5]
current:       [4, 8]
merged:   [2, 8]
```

The merged start is the smaller of the two starts, and the merged end is the larger of the two ends:

```python
newInterval = [
    min(newInterval[0], intervals[i][0]),
    max(newInterval[1], intervals[i][1]),
]
```

The merged interval is **not** appended yet either. The enlarged end can reach another interval that did not overlap the original new interval:

```text
new:      [2, 5]
current:       [4, 8]    merge -> [2, 8]
later:                 [7, 10]   now overlaps too
```

That is why the loop has to continue after a merge. The new interval represents the union of everything absorbed so far, and it stays open until a later interval starts strictly after it ends.

## The code

```python
class Solution:
    def insert(self, intervals: list[list[int]], newInterval: list[int]) -> list[list[int]]:
        ans = []

        for i in range(len(intervals)):
            # The new interval ends before the current one starts.
            # Everything from i onward is to its right, so flush and return.
            if newInterval[1] < intervals[i][0]:
                ans.append(newInterval)
                return ans + intervals[i:]

            # The current interval ends before the new one starts.
            # It is safe to append, but the new interval may overlap later ones.
            elif newInterval[0] > intervals[i][1]:
                ans.append(intervals[i])

            # Neither disjoint case holds: the intervals overlap.
            # Absorb the current interval, but keep scanning.
            else:
                newInterval = [
                    min(newInterval[0], intervals[i][0]),
                    max(newInterval[1], intervals[i][1]),
                ]

        # The loop ended without an interval to the right of the new interval.
        # This also covers intervals == [].
        ans.append(newInterval)

        return ans
```

The final append is not optional. If the new interval belongs after every existing interval, or if it merged through the last interval, the loop finishes without hitting the early-return branch. Without the append, the new interval is lost.

## Trace of Example 1

Start with `intervals = [[1,3],[6,9]]` and `newInterval = [2,5]`.

```text
i = 0, current = [1,3]
    new[1] = 5 < 1?             no
    new[0] = 2 > 3?             no
    overlap -> new = [min(2,1), max(5,3)] = [1,5]

i = 1, current = [6,9]
    new[1] = 5 < 6?             yes
    append [1,5], return ans + [[6,9]]

answer: [[1,5],[6,9]]
```

The new interval was extended to `[1,5]` at the first step, then the next interval was clearly to its right, so the remainder could be appended without further comparisons.

## Trace of Example 2

Start with `intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]]` and `newInterval = [4,8]`.

```text
i = 0, current = [1,2]
    new[1] = 8 < 1?             no
    new[0] = 4 > 2?             yes -> append [1,2]

i = 1, current = [3,5]
    overlap -> new = [min(4,3), max(8,5)] = [3,8]

i = 2, current = [6,7]
    overlap -> new = [min(3,6), max(8,7)] = [3,8]

i = 3, current = [8,10]
    new[1] = 8 < 8?             no (equal endpoints touch)
    new[0] = 3 > 10?            no
    overlap -> new = [min(3,8), max(8,10)] = [3,10]

i = 4, current = [12,16]
    new[1] = 10 < 12?           yes
    append [3,10], return [[1,2]] + [[3,10],[12,16]]

answer: [[1,2],[3,10],[12,16]]
```

The equality at `[8,10]` is important. The test is `<`, not `<=`, so an endpoint that only touches is treated as an overlap and merged. Example 2 depends on that choice: `[4,8]` and `[8,10]` become one interval.

## Why the result stays sorted and disjoint

The loop appends intervals in the same order they appear in the input, and every appended interval is strictly to the left of the still-open new interval. The new interval is appended only after every interval that could overlap it has been absorbed. The early return appends the new interval before the untouched suffix, whose starts are all greater than the new interval's end.

The merge uses both `min` and `max`, so containment and extension are both handled:

```text
[1, 10] + [2, 3]  ->  [1, 10]   current is contained
[1, 3]  + [2, 10] ->  [1, 10]   new extends right
[3, 6]  + [2, 4]  ->  [2, 6]    new extends left
```

## Time and space complexity

Let `n = len(intervals)`.

- **Time:** `O(n)`. The loop visits each interval once. There is no sort because the input is already sorted. Each iteration does constant work: two comparisons, an append, or a constant-time merge.
- **Space:** `O(n)` for the returned list, which contains at most `n + 1` intervals. Aside from the output, the algorithm uses `O(1)` extra space; `newInterval` is rebound to a new two-element list when intervals merge.
- **Input mutation:** none. The original interval lists are not modified; non-overlapping intervals are appended by reference, and the merged interval is a new list.

The `ans + intervals[i:]` in the early return creates a new list, but its length is part of the output, so it does not change the asymptotic bound.

## Edge cases

- **`intervals == []`:** the loop is skipped, the final append adds `newInterval`, and the result is `[[start, end]]`.
- **New interval before every interval:** the before branch fires at `i = 0`; the result is `[newInterval] + intervals`.
- **New interval after every interval:** every current interval is appended by the after branch, and the final append adds the new interval at the end.
- **New interval fits between two intervals without overlap:** earlier intervals are appended by the after branch; the before branch fires at the first interval to the right of the new one.
- **New interval overlaps several intervals:** the overlap branch keeps extending `newInterval` until the next interval is clearly to the right or the loop ends.
- **New interval is contained in an existing interval:** `max` keeps the larger end, so the existing interval's right side is preserved.
- **New interval contains an existing interval:** `min` and `max` keep the wider bounds.
- **Touching endpoints:** because the disjoint tests are strict, `[1,3]` and `[3,5]` merge into `[1,5]`. This matches the interval-merging convention used by the problem.
- **One existing interval:** the loop makes one comparison and then either returns early or appends at the end.

## Mistakes worth naming

**Appending the merged interval too early.** If the overlap branch does `ans.append(newInterval)` immediately, a later interval that overlaps the enlarged range will be appended separately. The output then contains two overlapping intervals, and the new interval may appear in the wrong position. Hold the merged interval until the next interval is strictly to its right.

**Forgetting the final append.** The early return only handles the case where a later interval starts after the new interval ends. If the new interval belongs at the end, or merges through the last interval, the loop ends without appending it. The `ans.append(newInterval)` after the loop is required.

**Returning only `ans` from the before branch.** When the new interval is before the current one, the current interval and every interval after it are still missing. Return `ans + intervals[i:]`, not just `ans`.

**Treating touching endpoints as disjoint.** Using `newInterval[1] <= intervals[i][0]` or `newInterval[0] >= intervals[i][1]` sends `[4,8]` and `[8,10]` into a disjoint branch instead of merging them. Use strict `<` and `>` so equality falls through to the overlap case.

**Merging only one side.** Taking the current interval's start or end without `min`/`max` loses cells when one interval contains the other or extends in the opposite direction. The merged interval is `[min(starts), max(ends)]`. This is the same max rule as [assuming the candidate interval ends after the current one](../common-mistakes.md#assuming-the-candidate-interval-ends-after-the-current-one).

**Appending the current interval during an overlap.** In the overlap branch, the current interval is not safe to append; it is being absorbed into the new interval. Appending it and then appending the merged interval later creates a duplicate and breaks the disjointness of the result.

**Swapping the before and after tests.** `newInterval[1] < intervals[i][0]` means the new interval is entirely to the left. `newInterval[0] > intervals[i][1]` means it is entirely to the right. Swapping them appends intervals in the wrong order and returns a suffix that is not disjoint from the new interval.

## To remember

There are only three relationships: new before current, new after current, or overlap. Append the current interval only when it is safely to the left of the new one. Append the new interval only when every possible overlap has been absorbed. The early-return branch handles the new interval before the first interval, between two intervals, and after a merge when the next interval is clearly to the right. The final append handles the new interval at the end and the empty input. The sweep is `O(n)` because the input is already sorted, and the output costs `O(n)` space.
