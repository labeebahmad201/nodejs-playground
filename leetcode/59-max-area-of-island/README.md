# Max Area of Island: DFS Flood Fill with a Shared Visited Set

*A grid is a graph: each land cell (`1`) is a node, and side-adjacent land cells are edges. An island is one connected component. Scan for an unvisited `1`, run a DFS to consume its whole component, count every cell exactly once, and keep the largest component size.*

Part of the [`leetcode/`](../) section. This is the same connected-component flood fill as [Number of Islands](../39-number-of-islands/), except the DFS returns the size of the component instead of incrementing a global island count.

## The problem

> You are given an `m x n` binary matrix `grid`. An island is a group of `1`s (representing land) connected 4-directionally (horizontal or vertical). You may assume all four edges of the grid are surrounded by water.
>
> The area of an island is the number of cells with a value `1` in the island.
>
> Return the maximum area of an island in `grid`. If there is no island, return `0`.

```text
A small example
Input:
[
  [0, 1, 0, 0],
  [1, 1, 0, 0],
  [0, 0, 0, 1]
]
Output: 3
Explanation: Cells (0,1), (1,0), and (1,1) form one island of area 3.
Cell (2,3) is a separate island of area 1.
```

```text
No-land example
Input:
[
  [0, 0, 0],
  [0, 0, 0]
]
Output: 0
Explanation: There are no islands.
```

The constraints are `1 <= m, n <= 50` and `grid[i][j]` is `0` or `1`.

Problem link: [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) (LeetCode 695).

## The idea: find a component, count it, keep the maximum

The outer scan is the same as Number of Islands:

1. Visit every cell in row-major order.
2. When a cell is `1` and not visited, it is the start of a new island.
3. Run DFS from that cell to visit every connected land cell.
4. The number of cells in that flood fill is the island's area. Update the maximum.

The outer scan skips `0`s and cells already marked visited. Every land cell belongs to exactly one connected component, so each island is counted once.

## The DFS contract

Define `dfs(r, c)` to return the number of **newly visited** land cells reachable from `(r, c)`, **not counting `(r, c)` itself**:

> The caller marks `(r, c)` visited and adds `1` for it, then calls `dfs(r, c)`. The helper explores neighbors; each unvisited land neighbor is marked, counted with `+1`, and recursively explored.

This is why the outer loop uses:

```python
visited.add((i, j))
area = 1 + dfs(i, j)
```

and inside the helper a newly discovered neighbour is counted as:

```python
visited.add((row, column))
area += 1
area += dfs(row, column)
```

That `+1` is the neighbour's own cell; the recursive call adds everything reachable beyond it. The total for the component is `1` (start) plus `1` per newly discovered neighbour, each exactly once.

```python
class Solution:
    def maxAreaOfIsland(self, grid: list[list[int]]) -> int:
        rows = len(grid)
        columns = len(grid[0])
        visited = set()

        def dfs(r: int, c: int) -> int:
            neighbors = [(0, 1), (0, -1), (1, 0), (-1, 0)]
            area = 0

            for dr, dc in neighbors:
                row, column = r + dr, c + dc

                if (
                    row in range(rows)
                    and column in range(columns)
                    and grid[row][column] == 1
                    and (row, column) not in visited
                ):
                    visited.add((row, column))
                    area += 1
                    area += dfs(row, column)

            return area

        max_area = 0

        for i in range(rows):
            for j in range(columns):
                if grid[i][j] == 1 and (i, j) not in visited:
                    visited.add((i, j))
                    area = 1 + dfs(i, j)
                    max_area = max(area, max_area)

        return max_area
```

## Why mark visited before recursing

The `visited.add(...)` happens **before** `dfs(row, column)` is called, and the start cell is marked before the outer `1 + dfs(i, j)`. The check `(row, column) not in visited` is both the "don't enter water" gate and the "don't enter this land cell twice" gate.

Without marking on discovery, a cell is still unmarked while its own call is on the stack. A neighbor can then call straight back into it before the first call returns, so even two adjacent `1`s can recurse forever; larger components can also visit and count cells multiple times. Marking before recursing ensures each land cell is entered at most once.

The count and the mark happen together:

```python
visited.add((row, column))
area += 1
area += dfs(row, column)
```

If you mark without counting, the area loses that cell; if you count without marking, the cell can be counted again from another neighbour.

## Bounds check order

The boundaries must be tested before indexing `grid[row][column]`:

```python
row in range(rows) and column in range(columns)
and grid[row][column] == 1
and (row, column) not in visited
```

In Python, a negative index such as `grid[-1][column]` reads the last row instead of raising. With `row = -1`, checking the grid value before the bounds would silently connect the top edge to the bottom edge. The `and` chain short-circuits, so `grid[row][column]` is evaluated only after both coordinates are inside the grid.

## Trace of a small component

For the small example grid, start at `(1, 1)` (the middle `1`):

```text
visited = {(1,1)}, area = 1 + dfs(1,1)

dfs(1,1):
    (1,2) = 0 -> skip
    (1,0) = 1, unvisited -> mark, +1, dfs(1,0)
        dfs(1,0):
            (2,0) = 0 -> skip
            (0,0) = 0 -> skip
            (1,-1) out of bounds
            (1,1) visited -> skip
            returns 0
    (2,1) = 0 -> skip
    (0,1) = 1, unvisited -> mark, +1, dfs(0,1)
        dfs(0,1):
            (0,2) = 0 -> skip
            (0,0) = 0 -> skip
            (-1,1) out of bounds
            (1,1) visited -> skip
            returns 0
    returns 2
```

The start cell contributes its own `1`, and the two newly marked neighbours each contribute `1`, so the component area is `1 (start) + 1 (1,0) + 1 (0,1) = 3`. The outer scan later finds `(2,3)` as a separate island of area `1`, and `max_area` remains `3`. Every newly marked cell contributes `+1` exactly once, and the recursive call returns the sum below it.

## Time and space complexity

Let `m = len(grid)` be the number of rows and `n = len(grid[0])` be the number of columns.

- **Outer scan:** every cell is inspected once: `O(mn)`.
- **DFS:** each land cell is entered at most once because it is marked visited before its recursive call. Each visited cell checks at most four neighbours. So the total DFS work over all islands is `O(mn)`.
- **Visited set:** holds at most one tuple per land cell, so `O(mn)` space.
- **Recursion stack:** the DFS depth can be as large as the number of cells in one island, up to `O(mn)` in the worst case (a long snake of `1`s). For a 50 x 50 grid, that is up to 2500 frames and can exceed Python's default recursion limit.

Overall:

```text
Time:  O(m * n)
Space: O(m * n)   # visited set plus recursion stack
```

The `O(mn)` time does not depend on the number of islands: each cell is considered a constant number of times by the outer scan and its one DFS visit. The space is dominated by `visited` and the call stack, not by copying the grid.

## If recursion depth is a concern

Use an explicit stack or BFS queue instead of recursion. The iterative DFS carries `(row, column)` pairs on a Python list and marks cells when pushing, keeping the same `O(mn)` time and avoiding the call-stack limit:

```python
directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
stack = [(start_r, start_c)]
visited.add((start_r, start_c))
area = 0

while stack:
    r, c = stack.pop()
    area += 1
    for dr, dc in directions:
        nr, nc = r + dr, c + dc
        if (
            nr in range(rows)
            and nc in range(cols)
            and grid[nr][nc] == 1
            and (nr, nc) not in visited
        ):
            visited.add((nr, nc))
            stack.append((nr, nc))
```

BFS with `deque` works the same way; the choice between DFS and BFS does not change the area or the asymptotic cost.

## Edge cases

- **No land:** the outer scan never starts a DFS and `max_area` stays `0`.
- **A single land cell:** the outer loop marks it, `area = 1 + 0 = 1`.
- **A rectangular grid:** `columns = len(grid[0])` is the row width, not `len(grid)`. This bug is invisible on a square grid because the two dimensions happen to be equal.
- **Diagonal cells:** they are not connected. Only the four orthogonal neighbours `(1,0)`, `(-1,0)`, `(0,1)`, `(0,-1)` are explored.
- **A cell with value `0`:** water is never entered or marked.
- **A large connected component:** recursion depth can reach the component size. Use an iterative stack if the recursion depth could exceed Python's recursion limit.

## Mistakes worth naming

**Using `columns = len(grid)` instead of `len(grid[0])`.** `len(grid)` is the number of rows. On a rectangular grid:
- If there are more rows than columns, the outer `j` loop reads past the row width and raises `IndexError`.
- If there are more columns than rows, the loop and the boundary check ignore columns beyond `len(grid)` and can miss land cells.
- On a square grid the bug is hidden because `len(grid) == len(grid[0])`.

Always derive row and column counts separately:

```python
rows = len(grid)
columns = len(grid[0])
```

See [setting columns to the number of rows](../common-mistakes.md#setting-columns-to-the-number-of-rows).

**Marking a cell visited after the recursive call.** Mark the cell before calling `dfs` on it; otherwise a neighbor can call back into the cell while it is still being explored, causing infinite recursion. See [marking a grid cell visited after exploring it](../common-mistakes.md#marking-a-grid-cell-visited-after-exploring-it).

**Counting a neighbour without adding `+1` for it.** The recursive DFS returns the area of newly discovered cells below its start, not the start cell itself. The caller adds `1` for the start, and each newly marked neighbour adds `1` before recursing. Missing either `+1` undercounts each component by at least one.

**Checking the grid value before the bounds.** With a negative offset, Python reads the opposite edge instead of raising. Put `row in range(rows)` and `column in range(columns)` first. See [checking a grid neighbor before its bounds](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

**Using `row` and `column` in the wrong order.** `grid[row][column]` means `grid[i][j]`, and the visited tuple must store the same order `(row, column)`. Swapping them either indexes the wrong cell or breaks the visited check.

## To remember

Scan for an unvisited `1`; each one starts a new island. Run DFS from it, marking each cell visited **before** recursing and adding `1` only when it is newly marked. Return the sum of those `+1`s; the start cell adds its own `1` outside the helper. Keep the maximum over all components. Bounds come before indexing, columns are `len(grid[0])`, and the total cost is `O(mn)` time and `O(mn)` space due to the visited set and recursion stack.
