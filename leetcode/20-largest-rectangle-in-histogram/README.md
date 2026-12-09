# Largest Rectangle in Histogram: Brute Force First

*A rectangle spanning a range of bars is only as tall as the shortest bar in that range. The brute-force solution makes that definition literal: for every starting bar, extend to every possible ending bar, keep the running minimum height, and check the area. Plotting those ranges shows the repeated work that a better solution has to remove.*

Part of the [`leetcode/`](../) section.

> **Revisit later.** ↻↻↻

## The problem

> Given an array of integers `heights` representing the histogram's bar height where the width of each bar is `1`, return the area of the largest rectangle in the histogram.

```text
Input:  heights = [2, 1, 5, 6, 2, 3]
Output: 10
```

The constraints are `1 <= heights.length <= 10^5` and `0 <= heights[i] <= 10^4`.

The rectangle of area `10` uses the bars at indices `2` and `3`, both at height `5`:

```text
index    0   1   2   3   4   5
height   2   1   5   6   2   3
         ▁   ▁   █   █   ▁   ▁
```

The `5` and `6` can be covered by a rectangle of height `5` and width `2`. The shorter `2` at index `4` stops that rectangle on the right, but the `2` itself can extend left over the taller bars, which is a different rectangle.

## Plotting the histogram

```text
height
6 |         █
5 |       █ █
4 |       █ █
3 |       █ █   █
2 | █     █ █ █ █
1 | █ █   █ █ █ █
  +---------------
    0 1 2 3 4 5
```

Every rectangle chooses a horizontal range `[start, end]`. Its height is the shortest bar inside that range, and its width is the number of bars in the range:

```text
height = min(heights[start : end + 1])
width  = end - start + 1
area   = height × width
```

For example, the range `[2, 3]` contains heights `5` and `6`. The minimum is `5`, the width is `2`, and the area is `10`.

## The brute-force idea

Take each index as the starting bar. For that start, try every possible ending index from `start` to the last bar. As the end moves right, update the minimum height seen so far, then compute the rectangle for the current range.

The minimum-height variable is doing the only stateful work. A range that was `[start, end]` becomes `[start, end + 1]` by adding one bar, so the new minimum is the old minimum compared with the new bar. There is no need to rescan the range from scratch on every extension.

```python
class Solution:
    def largestRectangleArea(self, heights: list[int]) -> int:
        best = 0
        n = len(heights)

        for start in range(n):
            min_height = heights[start]

            for end in range(start, n):
                min_height = min(min_height, heights[end])
                width = end - start + 1
                best = max(best, min_height * width)

        return best
```

The outer loop chooses the start. The inner loop walks the end forward and updates the running minimum. The area is checked at every endpoint, including the one-bar range where `start == end`.

## Plotting the ranges

The diagrams below draw each candidate as a line from its starting index to its ending index. The first row is every range that starts at index `0`; the next row is every range that starts at index `1`; the third row starts at index `2`.

```text
start = 0
end:      0   1   2   3   4   5
          ●
          ●───●
          ●───────●
          ●───────────●
          ●───────────────●
          ●───────────────────●
```

```text
start = 1
end:      0   1   2   3   4   5
              ●
              ●───●
              ●───────●
              ●───────────●
              ●───────────────●
```

```text
start = 2
end:      0   1   2   3   4   5
                  ●
                  ●───●
                  ●───────●
                  ●───────────●
```

Each line is one candidate rectangle. The line length is the width, but the rectangle’s height is not the line length: it is the shortest bar underneath the line.

## What each start tries

For `heights = [2, 1, 5, 6, 2, 3]`, here is the work for the first three starting points.

### Start at index `0`

```text
range       bars          min height    width    area
[0, 0]      2             2             1        2
[0, 1]      2, 1          1             2        2
[0, 2]      2, 1, 5       1             3        3
[0, 3]      2, 1, 5, 6    1             4        4
[0, 4]      2, 1, 5, 6, 2 1             5        5
[0, 5]      all six       1             6        6
```

The `1` at index `1` becomes the limiting height as soon as it enters the range. Every later extension still has height `1`; only the width grows. The best rectangle from start `0` is `6`.

### Start at index `1`

```text
range       bars          min height    width    area
[1, 1]      1             1             1        1
[1, 2]      1, 5          1             2        2
[1, 3]      1, 5, 6       1             3        3
[1, 4]      1, 5, 6, 2    1             4        4
[1, 5]      five bars     1             5        5
```

The `1` at the start is again the limiting height. The inner loop expands the right edge, but the area grows only because the width grows. The best rectangle from start `1` is `5`.

### Start at index `2`

```text
range       bars          min height    width    area
[2, 2]      5             5             1        5
[2, 3]      5, 6          5             2        10
[2, 4]      5, 6, 2       2             3        6
[2, 5]      5, 6, 2, 3    2             4        8
```

This start finds the best rectangle: `[2, 3]` has minimum height `5`, width `2`, and area `10`. When the `2` at index `4` arrives, the minimum drops from `5` to `2`, so the range gets wider but shorter. The best area from this start is `10`.

The remaining starts are `3`, `4`, and `5`; their best areas are `6`, `4`, and `3`. The overall maximum is still `10`.

## The repeated work

The key observation is in the overlapping endings. Every start visits a shrinking suffix of the same endpoints:

```text
end:        0   1   2   3   4   5
start 0:    ●   ●   ●   ●   ●   ●
start 1:        ●   ●   ●   ●   ●
start 2:            ●   ●   ●   ●
start 3:                ●   ●   ●
start 4:                    ●   ●
start 5:                        ●
```

The endpoint `5` is visited by every start from `0` through `5`. The endpoint `4` is visited by starts `0` through `4`, and so on. The intervals are different, but they overlap heavily, and the minimum-height computation for each new start walks through bars that were already part of earlier ranges.

For `n = 6`, there are `6 × 7 / 2 = 21` candidate ranges. In general, a histogram of `n` bars has `n(n + 1) / 2` ranges, so enumerating all of them is `O(n²)`. The brute force takes `O(1)` extra space because it only keeps the current minimum and the best area; the cost is entirely in the number of ranges it checks.

## Cost

The outer loop runs `n` times. The inner loop runs from `start` to `n - 1`, so the total number of iterations is:

```text
n + (n - 1) + (n - 2) + ... + 1 = n(n + 1) / 2
```

That is `O(n²)` time. The extra space is `O(1)` because the algorithm only stores `best`, `min_height`, `width`, and the loop indices.

The constraint allows up to `100,000` bars. At that size, the brute force would check roughly five billion ranges, which is far too many for a timed submission. The repeated endings are not a small constant-factor problem; they are the reason the brute force does not scale.

## The optimization insight

The repeated-work diagram is showing something more specific than “the brute force is slow.” It shows that the repeated unit is the endpoint visit. Start `0` walks endpoints `0` through `5`; start `1` walks `1` through `5`; start `2` walks `2` through `5`. The bars are not being copied, but the same right-side positions are being reconsidered for every start.

If every endpoint were visited only once, that visit would have to do the work of several starts. In other words, instead of asking “for this start, what are all the ends?”, the optimized algorithm can ask “for this end, which starts can be resolved now?” A single endpoint can be the right edge for more than one rectangle, so resolving it once can finish several candidate starts at the same time.

That inversion is the optimization. It is not just a smaller constant factor or a faster inner loop; it changes the unit of work from “one start at a time” to “one endpoint resolving many starts.” The brute force makes the overlapping starts visible, and the repeated-work diagram is what makes the inversion obvious.

This is also why the brute force baseline matters. Without it, the optimized code looks like a clever trick with a stack. With it, the stack has a job: keep the unresolved starts alive until a right edge is known, then resolve all of them together. The data structure is a consequence of the repeated work, not a replacement for understanding it.

The identification came from paying attention to the brute force, not from guessing a data structure. The diagram recorded every start-end pair and made the overlap impossible to miss. The next step is to turn that overlap into an algorithm where each endpoint can close multiple starts.
