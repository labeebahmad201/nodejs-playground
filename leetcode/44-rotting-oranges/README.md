# Rotting Oranges: Multi-Source BFS, One Layer per Minute

*The grid is an unweighted graph. Every initially rotten orange is a source at minute 0, and rot spreads one edge per minute. Running BFS from one source at a time makes sources that should act in parallel act in sequence. Put every rotten orange in the queue before the first pop, process one BFS layer per minute, and the answer is the number of layers needed to reach every fresh orange — or `-1` if one can never be reached.*

Part of the [`leetcode/`](../) section.

## The problem

> You are given an `m x n` grid where each cell can have one of three values:
>
> - `0` representing an empty cell,
> - `1` representing a fresh orange, or
> - `2` representing a rotten orange.
>
> Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten.
>
> Return the minimum number of minutes that must elapse until no cell has a fresh orange. If this is impossible, return `-1`.

```text
Example 1
Input: grid = [[2,1,1],[1,1,0],[0,1,1]]
Output: 4
```

```text
Example 2
Input: grid = [[2,1,1],[0,1,1],[1,0,1]]
Output: -1
Explanation: The fresh orange at the bottom-left corner is isolated.
```

```text
Example 3
Input: grid = [[0,2]]
Output: 0
Explanation: There are no fresh oranges, so zero minutes are needed.
```

The constraints are `1 <= m, n <= 10` and `grid[i][j]` is `0`, `1`, or `2`.

## First instinct: BFS from each rotten orange

The grid is a graph. Each cell is a node, and orthogonal neighbors share an edge. A rotten orange can rot a fresh neighbor in one minute, so the time at which a fresh orange rots is the length of the shortest path from that cell to any initially rotten orange.

The brute-force version is:

1. Run BFS from each initially rotten orange.
2. Record the distance from that source to every fresh cell.
3. Take the minimum distance across all sources.
4. Return the maximum of those minimums.

That is correct, but it explores the same grid once per source. With `s` initial rotten oranges and `mn` cells, the worst case is `O(s * mn)`, plus the work of merging the distance results.

DFS is not a drop-in replacement. It follows one branch deeply, so it can reach a cell along a longer path before finding the shorter one. A DFS solution would need to store the best distance per cell and revisit when a shorter path appears. BFS explores by distance, which is exactly the clock this problem needs.

There is a second, subtler failure. If you run a complete BFS from one source, then start the next source in the same visited state, you are not modeling simultaneous spread. A cell first reached by the first source may have a longer distance than it does from the second, but it is already marked visited, so it is never relaxed. The order in which you process the sources can change the answer.

Consider:

```text
2 0 2
1 1 1
```

The two top corners are rotten at minute 0. With multi-source BFS, the answer is `2`:

```text
minute 1: the two bottom corners rot
minute 2: the bottom middle orange rots
```

If you run BFS from only the top-left source, you get `3`: bottom-left at minute 1, bottom-middle at minute 2, bottom-right at minute 3. The top-right source should have reached the right side at minute 1. If you process the sources sequentially in the same visited state, the answer can depend on which source goes first, which is a sign that the model is wrong.

## The key observation: all sources start at minute 0

There is no first rotten orange and second rotten orange. Every `2` in the initial grid is already rotten when the clock starts. They are all sources at distance `0`.

So the initialization is:

```python
queue = deque()

for r in range(rows):
    for c in range(cols):
        if grid[r][c] == 2:
            queue.append((r, c))
```

That is the only change needed for a **multi-source BFS**. The traversal is still ordinary BFS. The queue starts with every source, and the first layer popped is distance `0`.

This is also why the official examples can be misleading. All three of them begin with exactly one rotten orange, so a single-source BFS happens to work on them. The statement still allows many initially rotten oranges, and the algorithm must handle that case.

## A BFS layer is one minute

At the start of a minute, the queue contains exactly the oranges that are rotten at that moment. While that layer is being processed, every fresh neighbor becomes rotten at the same time. Those newly rotten oranges belong to the next layer.

So the queue has to be processed in batches:

```python
while queue:
    # Process exactly the cells that were in the queue at the start
    # of this minute. Appends belong to the next minute.
    for _ in range(len(queue)):
        r, c = queue.popleft()
        # inspect neighbors and enqueue newly rotten oranges

    # If the layer produced a next layer, one minute has passed.
    if queue:
        minutes += 1
```

The important detail is that `len(queue)` is evaluated once, when `range(len(queue))` is created. Appending to `queue` inside the loop does not extend the current batch. The loop processes exactly the cells that were rotten at the start of the minute.

The initial queue is minute `0`, not minute `1`. Do not increment the clock before processing it. The first increment happens only when the initial layer produces a nonempty next layer. If the last layer produces no new oranges, the clock must not advance again; that is why the increment is inside `if queue:`.

Another way to write the clock is to start at `minutes = -1` and increment once at the top of each layer, so the initial layer becomes minute `0`. The no-fresh case still has to return `0`, so the version above is less error-prone.

## Mark a fresh orange when it is enqueued

A fresh orange can be adjacent to more than one rotten orange. If both parents are in the same layer, both will inspect it. The first one enqueues it; the second would enqueue it again unless the cell is marked.

That duplicate is not a new orange. It inflates the next layer, makes the queue do repeated work, and breaks any count that assumes each fresh orange is reached once. Mark the cell when it enters the queue, before appending:

```python
if (
    0 <= nr < rows
    and 0 <= nc < cols
    and grid[nr][nc] == 1
    and (nr, nc) not in enqueued
):
    enqueued.add((nr, nc))
    queue.append((nr, nc))
```

The `enqueued` set is a visited set for fresh cells. Marking when a cell is popped is too late: two parents can enqueue the same cell before either pop happens. This is the same rule as [Number of Islands](../39-number-of-islands/).

There are two ways to implement the marker:

- **A separate set.** Preserve the input grid, but spend `O(mn)` extra space in the worst case.
- **Mutate the grid.** Set `grid[nr][nc] = 2` when the orange is enqueued. The grid becomes the visited marker, and the set disappears.

The code below uses the set. The tradeoff is discussed after the code.

## Counting: did every fresh orange rot?

The answer is not just the last BFS layer. Some fresh oranges may be unreachable, in which case the answer is `-1`.

Count the fresh oranges during the initial scan:

```python
fresh = 0

for r in range(rows):
    for c in range(cols):
        if grid[r][c] == 1:
            fresh += 1
        elif grid[r][c] == 2:
            queue.append((r, c))
```

Then count how many fresh oranges are reached. Because every fresh orange enters the queue at most once, there are two equivalent ways to do it:

- Add `len(queue)` after each layer, because those are the fresh oranges newly enqueued for the next minute.
- Use `len(enqueued)` at the end, because the set contains every fresh orange that was reached.

The code keeps an explicit `reached` counter. At the end:

```python
return minutes if reached == fresh else -1
```

The denominator is `fresh`, not the total number of cells. Empty cells never rot, and the initially rotten oranges were never fresh, so neither belongs in the comparison. If `fresh == 0`, the loop may still process the initial rotten oranges, but `reached` stays `0` and the function returns `0`. If there are no initially rotten oranges and `fresh > 0`, the queue is empty, `reached` stays `0`, and the function returns `-1`.

## Trace of Example 1

Start with:

```text
2 1 1
1 1 0
0 1 1
```

The initial rotten orange is `(0, 0)`. It is the entire minute-0 layer.

```text
minute 0: (0,0)
minute 1: (0,1), (1,0)
minute 2: (1,1)
minute 3: (2,1)
minute 4: (2,2)
```

At minute 1, the two fresh neighbors of `(0,0)` rot together. At minute 2, `(1,1)` rots from either of them. Then the rot moves down to `(2,1)` at minute 3 and right to `(2,2)` at minute 4. Every fresh orange is reached, so the answer is `4`.

## Trace with multiple sources

Use the earlier grid:

```text
2 0 2
1 1 1
```

```text
minute 0: (0,0), (0,2)
minute 1: (1,0), (1,2)
minute 2: (1,1)
```

Both bottom corners rot at the same time, and the bottom middle is reached from both sides at minute 2. A single-source BFS from `(0,0)` would report `3` instead of `2`.

## The code

```python
from collections import deque


class Solution:
    def orangesRotting(self, grid: list[list[int]]) -> int:
        if not grid:
            return -1

        rows, cols = len(grid), len(grid[0])
        queue = deque()
        fresh = 0

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == 1:
                    fresh += 1
                elif grid[r][c] == 2:
                    queue.append((r, c))

        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))
        enqueued = set()
        reached = 0
        minutes = 0

        while queue:
            # Process exactly the oranges that are rotten at the start
            # of this minute. Newly enqueued oranges are the next layer.
            for _ in range(len(queue)):
                r, c = queue.popleft()

                for dr, dc in directions:
                    nr, nc = r + dr, c + dc

                    if (
                        0 <= nr < rows
                        and 0 <= nc < cols
                        and grid[nr][nc] == 1
                        and (nr, nc) not in enqueued
                    ):
                        enqueued.add((nr, nc))
                        queue.append((nr, nc))

            # A nonempty queue means the layer just processed produced
            # the next minute's batch.
            if queue:
                minutes += 1
                reached += len(queue)

        return minutes if reached == fresh else -1
```

The `if not grid` guard is defensive. LeetCode's constraints guarantee at least one row and one column, but the guard makes the function safe outside the judge.

## Why not just change the grid?

The common shortcut is to mark a fresh orange as rotten in the grid itself:

```python
if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
    grid[nr][nc] = 2
    queue.append((nr, nc))
```

This is correct for LeetCode, and it removes the `enqueued` set. The grid becomes both the input and the visited state.

But `grid` is a mutable reference. Changing it means the caller's object is different after the call. If another part of the program reuses the grid, compares it with the original, or expects `1` to still mean fresh, it now sees stale rotten cells. That is a side effect the method signature does not advertise.

A separate set keeps the function pure with respect to its input. It costs `O(mn)` extra space in the worst case, but the queue can already hold `O(mn)` coordinates, so the asymptotic space bound does not change. In an interview, either version is usually acceptable; say which one you are using and why. In production code, prefer the version that does not silently rewrite a caller-owned object.

## Cost

Let `m` be the number of rows and `n` the number of columns.

- The initial scan visits every cell once: `O(mn)`.
- Every cell enters the queue at most once, and each pop checks four neighbors: `O(mn)`.
- The queue can hold `O(mn)` cells in the worst case, such as many sources or a large wave.
- The `enqueued` set holds at most one coordinate per fresh cell: `O(mn)`.
- `fresh`, `reached`, and `minutes` are constant-sized.

Total time is `O(mn)`, and extra space is `O(mn)`.

## Mistakes worth naming

**Running a full BFS from one source, then another.** The sources are not sequential. They all start at minute `0`, so they belong in the same queue. Running them one at a time can assign a cell a longer distance from the first source even though a later source should have reached it sooner. See the [common mistakes key](../common-mistakes.md#running-a-multi-source-bfs-one-source-at-a-time).

**Advancing the clock inside the node loop.** A minute is a layer, not a node. Process exactly `len(queue)` nodes, then increment once if the layer produced a next layer. Incrementing per pop counts edges or nodes, not time.

**Counting the initial rotten oranges as newly rotted.** The initially rotten oranges are already bad at minute `0`. Compare the number of fresh oranges reached against the initial fresh count, not against the total number of cells.

**Forgetting to mark a fresh orange when it is enqueued.** Two rotten parents can enqueue the same fresh cell in the same layer. Without `enqueued`, the duplicate inflates the next batch and the reached count. See [marking a BFS cell visited when popping](../common-mistakes.md#marking-a-bfs-cell-visited-when-popping).

**Forgetting the unreachable case.** A fresh orange with no path to any rotten orange never enters the queue. If `reached != fresh`, return `-1`; do not return the last layer's time.

**Checking `grid[nr][nc]` before the bounds.** Python's negative indexes make an out-of-bounds row or column silently read the opposite edge. Check `0 <= nr < rows` and `0 <= nc < cols` first. See [checking a grid neighbor before its bounds](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

**Using a list as the queue.** `list.pop(0)` shifts every remaining element and costs `O(n)`. Use `deque` and `popleft()`. See [misspelling deque or popleft](../common-mistakes.md#misspelling-deque-or-popleft).

**Mutating the input without saying so.** Setting `grid[nr][nc] = 2` is a valid LeetCode shortcut, but it changes the caller's grid. If the function is supposed to preserve its input, keep a separate set or document the mutation.

## To remember

Every initially rotten orange is a source at minute `0`. Put all of them in the queue, then process the queue one layer at a time; one layer is one minute. Mark a fresh orange when it is enqueued, not when it is popped. Count the initial fresh oranges and count each one once when it is reached; if the counts differ, return `-1`. The first layer is time `0`, and the last layer does not add an extra minute. The total cost is `O(mn)` time and `O(mn)` space.
