# Largest Rectangle in Histogram: From Brute Force to a Stack

*A rectangle spanning a range of bars is only as tall as the shortest bar in that range. The brute-force version checks every start-end pair and makes the repeated work visible. The stack version keeps the unresolved starts alive and resolves several of them together when a shorter bar closes their right edge.*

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

## Brute-force cost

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

The identification came from paying attention to the brute force, not from guessing a data structure. The diagram recorded every start-end pair and made the overlap impossible to miss.

## The stack idea

A bar does not need its own search for a right edge. It can wait in a stack until the scan reaches a bar that proves it cannot extend any farther. The stack holds `(height, start)` pairs for rectangles whose right edge is still unknown. `start` is the leftmost column that rectangle can cover; it may be earlier than the bar's own index after a smaller bar inherits the taller bars it closed.

The heights in the stack are non-decreasing from bottom to top. When the current height is greater than or equal to the top height, the current bar can still extend the existing rectangle, so it is pushed with `start = i`. There is no boundary yet.

When the current height is **smaller** than the top height, the top bar cannot extend to the current index. Its right edge is `i - 1`, so its rectangle ends just before `i`:

```text
width = i - start
area  = height × width
```

After popping it, the current shorter bar can cover the same left region. It inherits the popped bar's `start`, so the new rectangle starts where the taller one started but has the current, lower height:

```text
start = index
```

If several bars are popped, `start` keeps moving left until it reaches the earliest one. Then the current bar is pushed once as `(heights[i], start)`. That single entry represents the lower rectangle that can still extend to the right. This is how one drop resolves multiple starting points and creates the next unresolved rectangle at a reduced height.

This is exactly the inversion from the previous section. The brute force starts a new scan for every start. The stack lets the current endpoint close every waiting start that is taller than it, and the current bar carries the surviving start forward.

## The final drain

Some bars never meet a shorter bar. They are still in the stack when the scan ends, which means their right edge is the last index. The final loop pops them and computes:

```text
width = lastIndex - start + 1
area  = height × width
```

The `+1` is there because `lastIndex` is an inclusive index. Inside the main loop, `i` is the first column beyond the closed rectangle, so `i - start` already counts the columns correctly and needs no `+1`.

## Trace of `[2, 1, 5, 6, 2, 3]`

Entries are written as `(height, start)`. `largest` starts at `2`.

```text
i=0, h=2   start=0
           stack empty -> push (2,0)
           stack: (2,0)

i=1, h=1   start=1
           pop (2,0): area 2 × (1-0) = 2
           start=0 -> push (1,0)
           stack: (1,0)

i=2, h=5   start=2
           top 1 <= 5 -> push (5,2)
           stack: (1,0) (5,2)

i=3, h=6   start=3
           top 5 <= 6 -> push (6,3)
           stack: (1,0) (5,2) (6,3)

i=4, h=2   start=4
           pop (6,3): area 6 × (4-3) = 6
           start=3
           pop (5,2): area 5 × (4-2) = 10
           start=2
           top 1 <= 2 -> push (2,2)
           stack: (1,0) (2,2)

i=5, h=3   start=5
           top 2 <= 3 -> push (3,5)
           stack: (1,0) (2,2) (3,5)

end        lastIndex = 5
           pop (3,5): area 3 × (5-5+1) = 3
           pop (2,2): area 2 × (5-2+1) = 8
           pop (1,0): area 1 × (5-0+1) = 6
```

At `i=4`, one drop closes both the height-6 bar and the height-5 bar. The height-2 bar inherits the left edge of both, so the new unresolved rectangle is `(2,2)`. It later contributes the area `8`, and the final answer remains `10`.

## The code

```python
class Solution:
    def largestRectangleArea(self, heights: list[int]) -> int:
        # The brute force asked, "for each start, what are all the ends?"
        # This stack asks, "when a shorter bar arrives, which waiting starts
        # can close now?" A bar waits here until its right edge is known, so
        # one drop can resolve several starts at once. Each bar is pushed and
        # popped at most once, which turns the O(n^2) scan into O(n).

        # If there are no heights, there is no rectangle.
        if not heights:
            return 0

        stack = []
        largest = heights[0]

        for i in range(len(heights)):
            # A width-1 rectangle is also a candidate. The pop and drain
            # calculations eventually cover it, but checking it here makes
            # the base case explicit.
            largest = max(largest, heights[i])

            # Every bar starts as its own candidate at its own index. If it
            # closes taller bars, this moves left to inherit their earliest
            # start: the shorter bar can cover their whole span.
            start = i

            # The current bar is the right boundary for every waiting bar
            # taller than it. Instead of searching for each start's end
            # separately, this one event closes all of them together.
            while stack and heights[i] < stack[-1][0]:
                h, index = stack.pop()

                # i is the first column outside the closed rectangle, so the
                # width is i - index. No +1 here: i is already past the end.
                area = h * (i - index)
                largest = max(largest, area)

                # The current bar can cover the popped bar's entire span, but
                # at the current, lower height. Keep moving left until start
                # is the earliest left edge among everything closed here.
                start = index

            # This is the new unresolved rectangle: lower-or-equal height and
            # the inherited start. It waits here for a shorter bar or the end.
            stack.append((heights[i], start))

        # No shorter bar closed these rectangles, so their right edge must be
        # the last index. lastIndex is inclusive, hence the +1 in the width.
        lastIndex = len(heights) - 1
        while stack:
            h, index = stack.pop()
            area = h * (lastIndex - index + 1)
            largest = max(largest, area)

        return largest
```

The stack stores a height and a start rather than a height alone. Without the start, the width cannot be computed when the bar is finally popped. The `start` may be earlier than the bar's own index because a shorter bar can inherit the left edge of taller bars it just closed.

## Equal heights

The code uses a strict `<` comparison, so equal heights stay in the stack as separate entries. Each equal bar has its own start, and the earliest equal bar is the one that eventually produces the widest rectangle. The later equal entries produce narrower rectangles, which are valid but cannot beat the widest one.

Popping equal heights with `<=` also works, but then the current bar must take the popped bar's start, exactly as it does for a taller bar. Popping equal heights without inheriting their start loses the width of the earlier equal bar.

## Stack cost

Each bar is pushed exactly once. Each bar is popped at most once, either inside the main loop or during the final drain. The `while` loop can pop several bars in one iteration, but across the whole scan there are at most `n` pops, so the total time is `O(n)`.

The stack holds at most `n` entries. The extra space is `O(n)`, compared with the brute force's `O(1)` extra space but `O(n²)` time.

## Mistakes

**Forgetting the final drain.** Every bar that never meets a shorter bar stays in the stack. Dropping the drain loses their rectangles, which is most of the answer for an increasing histogram.

**Using `i` as the current bar's start instead of the inherited `start`.** When a shorter bar closes taller bars, it can cover their left region. Starting it at its own index loses that width.

**Storing only heights.** The stack needs the start index too; otherwise there is no way to compute the width when the bar is popped.

**Using the wrong off-by-one.** During the main loop, `i` is already outside the closed rectangle, so the width is `i - start`. At the end, `lastIndex` is inclusive, so the width is `lastIndex - start + 1`.

**Popping only one bar.** A low bar may close several taller bars. The `while` loop must continue until the top is no taller than the current bar, and `start` must keep moving to the earliest popped start.

**Using `<=` without inheriting the start.** Equal heights can be popped, but only if the current bar takes the popped start. Otherwise the rectangle loses the earlier equal bar's width.

**Forgetting the one-column rectangle.** The stack calculations eventually cover every bar, but checking `heights[i]` directly makes the width-1 case explicit and is a cheap safety net.

## To remember

The brute force is the map of the repeated work: every start revisits the same right endpoints. The stack inverts that work. It keeps unresolved starts in a non-decreasing height order; a shorter bar pops every taller waiting bar, computes its area with `i - start`, and inherits the earliest popped start for the lower rectangle that continues. When the scan ends, the remaining bars extend to the last index. Each bar is pushed once and popped once, so the answer is `O(n)` time and `O(n)` space.
