# Number of Islands: Flood Fill Each Unvisited Land Cell

*An island is a connected component of land, not a row, a block, or a diagonal chain. Scan the grid; every unvisited `"1"` starts one island, and BFS consumes every land cell connected to it. Mark cells visited when they enter the queue so no cell can be enqueued twice.*

Part of the [`leetcode/`](../) section.

## The problem

> Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands.
>
> An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are all surrounded by water.

```text
Example 1
Input:
[
  ["1","1","1","1","0"],
  ["1","1","0","1","0"],
  ["1","1","0","0","0"],
  ["0","0","0","0","0"]
]
Output: 1
```

```text
Example 2
Input:
[
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
```

The constraints are `1 <= m, n <= 300` and `grid[i][j]` is either `"0"` or `"1"`.

## Reading the example correctly

The word “adjacent” means up, down, left, or right. Diagonals do **not** connect islands.

In Example 1, every `1` is part of one connected shape:

```text
1 1 1 1 0
1 1 0 1 0
1 1 0 0 0
0 0 0 0 0
```

The `0` in the middle is a hole of water, not a separate island. All the land around it is connected through the top row and the left column, so there is one island, not two.

In Example 2, there are three separate connected components:

```text
1 1 0 0 0       component 1: top-left 2x2
1 1 0 0 0

0 0 1 0 0       component 2: the middle cell

0 0 0 1 1       component 3: bottom-right pair
```

The pair at the bottom right touches only diagonally with the middle cell, so it is a separate island. The outer edge assumption means the grid does not wrap around; a cell at the left edge is not adjacent to a cell at the right edge.

## The idea: count connected components

The grid is a graph. Each land cell is a node, and edges connect land cells that share a side. An island is one connected component of that graph.

The algorithm has two parts:

1. **Find a new component.** Scan the grid row by row. When a `"1"` is found and it has not been visited, it must be the first cell of a new island.
2. **Consume the component.** Run BFS from that cell, marking every connected land cell as visited. When BFS ends, the whole island has been removed from consideration.

The outer scan then continues. Any land cell that belongs to the same island is already visited, so it cannot start another count. The number of times the outer scan starts a BFS is the number of islands.

This is why the visited set matters. Without it, every land cell would look like a new island, or the flood fill would keep walking in circles.

## BFS

The queue holds coordinates that have been discovered but whose neighbors have not been processed yet:

```python
from collections import deque

queue = deque([(start_r, start_c)])
visited.add((start_r, start_c))

while queue:
    r, c = queue.popleft()  # current row and column

    for dr, dc in directions:
        nr, nc = r + dr, c + dc  # neighbor row and column

        if (
            nr in range(rows)
            and nc in range(cols)
            and grid[nr][nc] == "1"
            and (nr, nc) not in visited
        ):
            visited.add((nr, nc))
            queue.append((nr, nc))
```

There are four important details:

- The start cell is marked visited **when it is enqueued**, not after the BFS returns.
- A neighbor is marked visited before it is enqueued. This prevents two different cells from enqueueing the same neighbor.
- The bounds check comes before `grid[nr][nc]`.
- The queue is a `deque`, and the removal method is `popleft()`. A list with `pop(0)` is `O(n)` because every remaining element shifts.

Marking the start after the BFS is a subtle bug. While the start is unmarked, one of its own neighbors can see it as unvisited and enqueue it again. The duplicate is eventually stopped by the visited check, but the start is processed more than once. Enqueue and mark together:

```python
queue = deque([(start_r, start_c)])
visited.add((start_r, start_c))
```

## The bounds check

A neighbor can be outside the grid. In Python, negative indexes are valid, so checking the grid value before the bounds can silently read the opposite edge:

```python
# Wrong: with nr = -1, this reads the last row.
if grid[nr][nc] == "1" and nr in range(rows) and nc in range(cols):
    ...
```

The bounds must come first:

```python
if nr in range(rows) and nc in range(cols) and grid[nr][nc] == "1":
    ...
```

Python short-circuits left to right, so `grid[nr][nc]` is evaluated only after both coordinates are known to be inside the grid. `nr in range(rows)` reads as "`nr` is a valid row index," which makes the condition easier to scan than a pair of inequalities.

## Trace of Example 2

The outer scan visits cells row by row. The first unvisited land cell is `(0, 0)`:

```text
(0,0) is "1" and unvisited  -> island 1
BFS marks (0,0), (0,1), (1,0), (1,1)
```

The scan continues through the visited top-left block. The next unvisited land cell is `(2, 2)`:

```text
(2,2) is "1" and unvisited  -> island 2
BFS marks only (2,2); its diagonal neighbors are not adjacent
```

The scan continues to the bottom-right pair:

```text
(3,3) is "1" and unvisited  -> island 3
BFS marks (3,3) and (3,4)
```

No unvisited land remains. The answer is `3`.

## The code

```python
from collections import deque


class Solution:
    def numIslands(self, grid: list[list[str]]) -> int:
        if not grid:
            return 0

        rows = len(grid)
        cols = len(grid[0])
        visited: set[tuple[int, int]] = set()
        islands = 0

        directions = ((-1, 0), (1, 0), (0, -1), (0, 1))

        def bfs(start_r: int, start_c: int) -> None:
            queue = deque([(start_r, start_c)])
            visited.add((start_r, start_c))

            while queue:
                r, c = queue.popleft()  # current row and column

                for dr, dc in directions:
                    nr, nc = r + dr, c + dc  # neighbor row and column

                    if (
                        nr in range(rows)
                        and nc in range(cols)
                        and grid[nr][nc] == "1"
                        and (nr, nc) not in visited
                    ):
                        visited.add((nr, nc))
                        queue.append((nr, nc))

        for r in range(rows):
            for c in range(cols):
                if grid[r][c] == "1" and (r, c) not in visited:
                    islands += 1
                    bfs(r, c)

        return islands
```

The `if not grid` guard is defensive. LeetCode's constraints guarantee at least one row and one column, but the guard costs nothing and makes the function safe outside the judge.

## Cost

Let `m` be the number of rows and `n` the number of columns.

- The outer scan visits every cell once: `O(mn)`.
- BFS enqueues each land cell at most once and checks four neighbors per cell: `O(mn)`.
- The visited set holds up to `mn` coordinates: `O(mn)` space.
- The queue can hold up to `O(mn)` coordinates in the worst case, such as an all-land grid.

Total time is `O(mn)`, and extra space is `O(mn)`.

The grid itself is not copied, so the space bound is dominated by the visited set and the queue, not by the input.

## Alternative: sink the island

Instead of keeping a separate visited set, mutate the grid. When a land cell is enqueued, change it from `"1"` to `"0"`:

```python
grid[start_r][start_c] = "0"

# Inside the neighbor loop:
if nr in range(rows) and nc in range(cols) and grid[nr][nc] == "1":
    grid[nr][nc] = "0"
    queue.append((nr, nc))
```

The grid itself becomes the visited marker. This removes the `visited` set and simplifies the membership check, but it destroys the input. It is a good choice when the caller does not need the original grid afterward.

The queue can still hold `O(mn)` coordinates, so the worst-case space is still `O(mn)`.

## BFS versus DFS

DFS works with the same marking rule. It is usually shorter:

```python
def dfs(r: int, c: int) -> None:
    if not (0 <= r < rows and 0 <= c < cols):
        return
    if grid[r][c] != "1" or (r, c) in visited:
        return

    visited.add((r, c))
    dfs(r + 1, c)
    dfs(r - 1, c)
    dfs(r, c + 1)
    dfs(r, c - 1)
```

The tradeoff is the call stack. A 300 by 300 grid can contain 90,000 connected land cells, and a recursive DFS can exceed Python's default recursion limit. BFS uses an explicit queue and avoids that limit. Both visit each cell once and cost `O(mn)`.

## Mistakes

**Misspelling `deque` or `popleft`.** The class is `deque` (d-e-q-u-e), and the method is `popleft()` with a lowercase `l`. Typos such as `dequ` or `popLeft` raise `NameError` or `AttributeError`. Using a list with `pop(0)` is also wrong for performance: it shifts every remaining element and costs `O(n)` per removal. See the [common mistakes key](../common-mistakes.md#misspelling-deque-or-popleft).

**Checking `grid[nr][nc]` before the bounds.** Python evaluates left to right. With `nr = -1`, `grid[-1][nc]` reads the last row instead of raising, so an out-of-bounds neighbor can silently connect to the opposite edge. Put the bounds first. See the [common mistakes key](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

**Marking cells visited when they are popped instead of when they are enqueued.** Two neighbors can enqueue the same cell before either pop happens. Mark the cell and enqueue it in the same step. The start cell has the same rule: mark it before the BFS loop, not after it returns. See the [common mistakes key](../common-mistakes.md#marking-a-bfs-cell-visited-when-popping).

**Counting land cells instead of components.** Every `"1"` is not an island. The outer loop increments only for an unvisited land cell, and BFS then consumes the entire connected component. Counting every land cell overcounts.

**Treating diagonal cells as adjacent.** Only up, down, left, and right connect. A diagonal `"1"` belongs to a different component and must not be added to the queue.

**Using recursion without checking the depth.** DFS is correct, but a large connected island can exceed Python's recursion limit. BFS avoids that failure mode.

## To remember

An island is a connected component of `"1"`s using four-directional adjacency. Scan for an unvisited land cell, increment the island count, and flood fill the whole component with BFS. Mark every cell when it enters the queue, check bounds before indexing the grid, and use `deque`/`popleft()` for the queue. The total cost is `O(mn)` time and `O(mn)` space.
