# Merge Intervals: Sort by Start, Then Sweep

*The brute-force instinct is to hold one interval and search the rest of the list for something it can absorb. The same candidates get checked from several starting points. Sorting by start removes that search: once the intervals are aligned by their left edge, every interval that can merge with the current one is next to it, and the current interval can absorb them while keeping the larger right edge.*

Part of the [`leetcode/`](../) section.

## The problem

> Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

```text
Example 1
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

`[1,3]` and `[2,6]` overlap because `2` falls inside `[1,3]`; their union is `[1,6]`.

```text
Example 2
Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
```

Intervals that only touch at an endpoint also overlap. The constraints are `1 <= intervals.length <= 10^4`, `intervals[i].length == 2`, and `0 <= start_i <= end_i <= 10^4`.

## First instinct: give each interval its own search

For every interval `i`, scan the later intervals `j` and ask whether they overlap. The shape is a nested loop:

```python
for i in range(n):
    for j in range(i + 1, n):
        if intervals[i][0] <= intervals[j][1] and intervals[j][0] <= intervals[i][1]:
            # merge the pair
```

That is the shape rather than the whole implementation. Once two intervals merge, the new interval can overlap another interval that was already passed, so a correct brute force has to repeat the scan or restart after a merge. Either way, it keeps asking the same pairwise question.

The pair checks in the brute-force scan have this shape:

```text
i=0 [1,3] ── j=1 [2,6]   overlap
          ├─ j=2 [8,10]  no
          └─ j=3 [15,18] no

i=1 [2,6] ── j=2 [8,10]  no
          └─ j=3 [15,18] no

i=2 [8,10] ─ j=3 [15,18] no
```

The last interval is considered from `i=0`, `i=1`, and `i=2`. `[8,10]` is considered from `i=0` and `i=1`. Across the repeated scans, the same candidate pool keeps coming back. If the input is unsorted, the problem gets worse: a matching interval can sit before the current one as well as after it, so a single forward scan can miss a merge and force another pass.

## Eliminating the repeated work

The repeated unit is not the interval data; it is the question "which other intervals can this one merge with?" One way to flip the question is to keep the intervals seen so far in a data structure and ask, when a new interval arrives, whether it overlaps one already stored. That is a reasonable instinct, and it removes the forward scan. But an interval is a range, not a single key, so a hash map cannot answer the overlap question directly. An interval tree or another ordered structure could, but it is more machinery than the problem needs: it has to support range queries and updates, and it starts to reproduce the ordering that sorting the input would provide.

For this problem, the simpler move is to change the input order. Sort the intervals by their starting point. That is not a data structure; it is a change in the shape of the input. It turns the scattered candidate search into an adjacency check.

Sorting by start is the useful order because the merge decision is driven by the next interval's left edge. If the current merged interval is `[x, y]`, the only thing that can make the next interval overlap is `next_start <= y`. Sorting by end would tell us which interval finishes first, but overlap is not decided by finishing order. Start order makes every interval that could begin inside the current range appear consecutively.

## Sorting makes the lower-bound check redundant

After sorting, `intervals[k][0] >= intervals[i][0]` for every `k > i`. If the current group began at `x`, then every later interval has a start at least `x`. That means the lower half of the usual overlap test, `x <= intervals[k][0]`, is automatically true. It is not a condition that can fail.

The only useful question is whether the next start is still inside the current end:

```text
x <= intervals[k][0] <= y
      ^             ^
      |             └── this is the real boundary
      └── guaranteed by sorting
```

So the loop can check only `intervals[k][0] <= y`. The full range check, `x <= intervals[k][0] <= y`, is correct but does redundant work. Another way to say it is that after sorting we do not need to check whether the next start is at least the current start; the sort guarantees it. Only the upper bound can fail. This is the part that can look like a missing check when reading the optimized version: it is not missing, it has already been proved.

There is a second consequence. If `intervals[k][0] > y`, then every later interval also has a start greater than `y`, because the starts never decrease. No later interval can overlap the current group. That is why the sweep can stop scanning and record the current interval immediately.

## Merging without shrinking the interval

When the next start is inside the current interval, the two intervals merge. The new start stays `x`, because the candidate start cannot be smaller after sorting. The new end is not simply the candidate's end. It is:

```python
y = max(y, intervals[k][1])
```

The max is not decoration. The candidate can be completely inside the current interval:

```text
[1,4] merged with [2,3]  ->  [1,4]   candidate ends inside
[1,4] merged with [2,6]  ->  [1,6]   candidate extends past
```

For `[[1,4],[2,3]]`, taking the candidate's end would produce `[1,3]`, and the original part from `3` to `4` would disappear. With `max(4, 3)`, the interval stays `[1,4]`. The opposite case, `[[1,4],[2,6]]`, extends to `[1,6]`; the same max handles both directions. Sorting guarantees that the candidate starts later, not that it ends later.

## The sweep

Two pieces of state are enough. `i` is the first interval of the current group. `x` and `y` are the group's current bounds. `k` scans forward from `i + 1`.

While `k < n` and `intervals[k][0] <= y`, the next interval overlaps the group, so absorb it: update `y` with the larger end and increment `k`. The loop must be a `while`, not a single `if`, because the end can grow. After merging `[1,3]` with `[2,6]`, the group becomes `[1,6]`, which may now reach an interval such as `[5,8]` that was outside the old `[1,3]` range. A single check would stop too early.

When the loop stops, `k` is pointing at the first interval whose start is greater than `y`. Every interval after it is also out of reach, so the current group is finished. Record `[x, y]` and set `i = k`. The jump to `k` is important: `k` is the first interval that did not merge, and no interval before `k` is being skipped. Advancing `i` by only one would start a new group inside the interval that was just recorded.

## Dry run

Start with `intervals = [[1,3],[2,6],[8,10],[15,18]]`.

At `i = 0`, the group is `[1,3]` and `k = 1`. The next interval is `[2,6]`, and `2 <= 3`, so it overlaps. The end becomes `max(3, 6) = 6`, and `k` moves to `2`. Now `[8,10]` has start `8`, which is greater than `6`, so the scan stops. Record `[1,6]` and set `i = 2`.

At `i = 2`, the group is `[8,10]` and `k = 3`. The next interval is `[15,18]`, and `15 > 10`, so it cannot merge. Record `[8,10]` and set `i = 3`.

At `i = 3`, the group is `[15,18]` and `k = 4`. The loop ends immediately. Record `[15,18]`, set `i = 4`, and return:

```text
[[1,6],[8,10],[15,18]]
```

## The code

```python
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
        intervals.sort(key=lambda interval: interval[0])

        ans = []
        i = 0
        n = len(intervals)

        while i < n:
            x, y = intervals[i]
            k = i + 1

            # After sorting, intervals[k][0] >= x. Only the upper bound
            # needs checking: is the next start still <= y?
            while k < n and intervals[k][0] <= y:
                # The candidate may end before the current end.
                y = max(y, intervals[k][1])
                k += 1

            ans.append([x, y])

            # k is the first interval that could not merge, so it starts
            # the next group. Jumping to k avoids rescanning merged work.
            i = k

        return ans
```

The sort is in place. If the caller needs the original order preserved, work on a copy before sorting.

## Cost

Sorting costs `O(n log n)`. The sweep advances `k` across the array once, and `i` jumps to `k`, so every interval is visited a constant number of times: `O(n)`. The total is `O(n log n)`, dominated by the sort. The output list holds at most `n` intervals, so the extra space is `O(n)` for the result; Python's sort also uses temporary space.

## Mistakes worth naming

The first mistake is skipping the sort. Without sorting, a matching interval can be before the current one, so a forward scan can miss it. Sorting is what makes adjacency meaningful.

The second mistake is assuming the candidate ends after the current interval. Using `y = intervals[k][1]` instead of `max(y, intervals[k][1])` shrinks `[[1,4],[2,3]]` to `[1,3]`. The candidate starts later, but it does not necessarily end later. This is collected in the [common mistakes key](../common-mistakes.md#assuming-the-candidate-interval-ends-after-the-current-one).

The third mistake is forgetting to jump `i` to `k`. After recording a merged group, the next group starts at the first interval that failed to merge. Moving `i` by one would revisit intervals that were already absorbed.

The fourth mistake is treating touching intervals as separate. The condition is `<=`, not `<`, so `[[1,4],[4,5]]` becomes `[1,5]`.

The fifth mistake is checking only the immediate next interval. The end can grow after each merge, so a later interval that was outside the old range may now be inside the new one. The scan has to continue while the next start is still within the current end.

## To remember

Sort by start so the possible overlaps become adjacent. Keep a current interval `[x, y]`. Absorb every next interval whose start is at most `y`, extending the end with `max`. When the next start is greater than `y`, no later interval can overlap; record the current interval and jump `i` to that first non-overlapping interval. The sort supplies the lower bound, and the max supplies the correct upper bound.
