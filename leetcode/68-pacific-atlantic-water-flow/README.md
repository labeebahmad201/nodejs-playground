# Pacific Atlantic Water Flow: Reverse DFS from Both Oceans

*Water flows from a cell to a side-adjacent cell whose height is less than or equal to its own. A forward DFS from every cell repeats the same search over and over. Reverse the edges instead: start at the cells touching each ocean and climb to equal-or-higher neighbors. If a neighbor can flow into a cell that reaches the ocean, that neighbor reaches the ocean too. Build one reachability grid per ocean, then return their intersection.*

Part of the [`leetcode/`](../) section. This is a multi-source reverse flood fill: `visited` is global for one ocean rather than local to a single path.

## The problem

> There is an `m x n` rectangular island that borders both the Pacific Ocean and Atlantic Ocean. The Pacific Ocean touches the island's left and top edges, and the Atlantic Ocean touches the island's right and bottom edges.
>
> The island is partitioned into a grid of square cells. You are given an `m x n` integer matrix `heights` where `heights[r][c]` represents the height above sea level of the cell at coordinate `(r, c)`.
>
> Water can flow from a cell to neighboring cells directly north, south, east, and west if the neighboring cell's height is less than or equal to the current cell's height. Water can flow from any cell adjacent to an ocean into the ocean.
>
> Return a 2D list of grid coordinates `result` where `result[i] = [ri, ci]` denotes that rain water can flow from cell `(ri, ci)` to both the Pacific and Atlantic oceans.

```text
Example 1
Input:
heights = [
  [1,2,2,3,5],
  [3,2,3,4,4],
  [2,4,5,3,1],
  [6,7,1,4,5],
  [5,1,1,2,4]
]
Output: [[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]
```

```text
Example 2
Input: heights = [[1]]
Output: [[0,0]]
```

The constraints are `1 <= m, n <= 200` and `0 <= heights[r][c] <= 10^5`.

Problem link: [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) (LeetCode 417).

## Forward search repeats the same work

The direct brute-force version is:

1. Pick a cell.
2. DFS downhill through equal-or-lower neighbors.
3. See whether the search reaches the Pacific border and the Atlantic border.
4. Repeat for every cell.

That DFS can visit up to `m * n` cells. Running it from up to `m * n` starting cells gives a worst case of:

```text
O((m * n) * (m * n)) = O((m * n)^2)
```

The repetition is avoidable because many cells share the same route to the ocean. If a cell can reach the ocean, every higher-or-equal neighbor that can flow into it also reaches the ocean through it.

## Reverse the flow rule

Think of the grid as a directed graph:

- An edge `u -> v` exists when `u` and `v` share a side and `height[v] <= height[u]`.
- That edge means water can flow from `u` to `v`.

To find every cell with a path to an ocean, start at the ocean and walk the edges **backward**:

```text
forward edge:  u -> v   when height[v] <= height[u]
reverse step:  v -> u   when height[u] >= height[v]
```

So the reverse DFS starts at an ocean border and recurses to a neighbor when:

```python
heights[nr][nc] >= heights[r][c]
```

This is the original condition rearranged:

```python
heights[r][c] <= heights[nr][nc]
```

If the neighbor is higher or equal, water at the neighbor can flow down (or across) into the current cell, and from there continue to the ocean. Equal heights are included because water can flow between equal-height cells.

## Two oceans, two reachability grids

Pacific Ocean touches:

- the top row: `(0, c)` for every column `c`
- the left column: `(r, 0)` for every row `r`

Atlantic Ocean touches:

- the bottom row: `(rows - 1, c)` for every column `c`
- the right column: `(r, columns - 1)` for every row `r`

Use two boolean tables:

- `pacific[r][c] = True` means water from `(r, c)` can reach the Pacific.
- `atlantic[r][c] = True` means water from `(r, c)` can reach the Atlantic.

Each ocean gets its own flood fill. A cell can reach one ocean without reaching the other, so the two tables cannot be merged during the search. The answer is the cells that are `True` in both:

```python
if pacific[r][c] and atlantic[r][c]:
    ans.append([r, c])
```

It must be `and`, not `or`: the question asks for both oceans.

## The border cells are seeds, not the answer

This is the easiest mistake to make. Marking only the cells physically touching an ocean finds cells that are *already* at the ocean. It does not find inland cells that can flow through the border.

The border is only the starting set. Reachability has to propagate inward:

```text
border cell height 5 -> touches Pacific
inland neighbor height 6 -> can flow into 5, then into Pacific
```

So the neighbor of height `6` must also be marked Pacific-reachable. Merely setting the edge cells to `True` would miss it.

The right idea is:

1. Seed every cell touching the ocean as `True`.
2. From each seed, recursively check its neighbors.
3. For any neighbor at least as high as the current cell, water at the neighbor can flow into the current cell, so mark it and continue.

The recursive call is not optional decoration: it is what carries reachability from the coast to the interior. The bug is documented in [marking only the ocean-adjacent cells as reachable](../common-mistakes.md#marking-only-the-ocean-adjacent-cells-as-reachable).

## The DFS contract and the `visited` state

Define:

```text
dfs(r, c, reachable)
```

to mark every cell that can reach the same ocean as `(r, c)` by flowing through equal-or-lower neighbors.

The steps are:

1. If `reachable[r][c]` is already `True`, return.
2. Mark `reachable[r][c] = True`.
3. Check the four neighbors.
4. Reject a neighbor if it is outside the grid.
5. Skip a neighbor if it is already reachable.
6. Recurse into the neighbor when `heights[nr][nc] >= heights[r][c]`.

Marking happens before recursing. That matters on equal-height plateaus: a cell can be reached from several directions, and a cycle of equal heights would otherwise recurse forever. Once a cell is marked, all cells that can flow into it are explored from that one visit, so another visit adds nothing.

Unlike path-local backtracking, `visited` here is **global for one ocean**. In a path search, a cell can be reused by many candidate paths, so its visited set is removed on backtracking. Here we want the complete set of cells that can reach the ocean; once a cell is known reachable, it never needs to be removed. The two ocean searches still use separate tables, because a cell may be Pacific-reachable but not Atlantic-reachable.

The bounds check comes before `heights[nr][nc]`, just like every other grid traversal. Negative Python indexes would otherwise read the opposite edge. See [checking a grid neighbor before its bounds](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

## The code

```python
class Solution:
    def pacificAtlantic(self, heights: list[list[int]]) -> list[list[int]]:
        if not heights or not heights[0]:
            return []

        rows = len(heights)
        cols = len(heights[0])

        pacific = [[False] * cols for _ in range(rows)]
        atlantic = [[False] * cols for _ in range(rows)]

        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))

        def dfs(r: int, c: int, reachable: list[list[bool]]) -> None:
            if reachable[r][c]:
                return

            reachable[r][c] = True

            for dr, dc in directions:
                nr, nc = r + dr, c + dc

                if not (0 <= nr < rows and 0 <= nc < cols):
                    continue

                if reachable[nr][nc]:
                    continue

                # The neighbor is high enough that water can flow from it
                # into the current cell, and then reach the ocean.
                if heights[nr][nc] >= heights[r][c]:
                    dfs(nr, nc, reachable)

        for r in range(rows):
            dfs(r, 0, pacific)
            dfs(r, cols - 1, atlantic)

        for c in range(cols):
            dfs(0, c, pacific)
            dfs(rows - 1, c, atlantic)

        return [
            [r, c]
            for r in range(rows)
            for c in range(cols)
            if pacific[r][c] and atlantic[r][c]
        ]
```

The original code calls the tables `Pdp` and `Adp` and unpacks the direction tuples as `(nC, nR)`. The logic is the same; this version uses descriptive names and `(dr, dc)` offsets so row and column are harder to mix up. The `if reachable[r][c]: return` line also avoids exploring a corner twice when it is seeded by both border loops.

## Trace on Example 1

```text
heights:
1 2 2 3 5
3 2 3 4 4
2 4 5 3 1
6 7 1 4 5
5 1 1 2 4
```

After reverse DFS from the top and left borders, the Pacific-reachable table is:

```text
Pacific (1 = reachable)
1 1 1 1 1
1 1 1 1 1
1 1 1 0 0
1 1 0 0 0
1 0 0 0 0
```

After reverse DFS from the bottom and right borders, the Atlantic-reachable table is:

```text
Atlantic (1 = reachable)
0 0 0 0 1
0 0 0 1 1
0 0 1 1 1
1 1 1 1 1
1 1 1 1 1
```

The intersection is:

```text
[[0,4],[1,3],[1,4],[2,2],[3,0],[3,1],[4,0]]
```

For example, `(2,2)` has height `5`:

- It reaches the Pacific by `(2,2) 5 -> (2,1) 4 -> (2,0) 2`, and `(2,0)` touches the left edge.
- It reaches the Atlantic by `(2,2) 5 -> (3,3) 4 -> (4,3) 2`, and `(4,3)` touches the bottom edge.

So `(2,2)` is in both tables and belongs in the answer.

For Example 2, the single cell `(0,0)` is on the top/left Pacific border and the bottom/right Atlantic border, so both tables are `True` and the result is `[[0,0]]`.

## Time and space complexity

Let `m` be the number of rows and `n` the number of columns.

- **Pacific DFS:** every cell is visited at most once; each visit checks four neighbors. `O(mn)`.
- **Atlantic DFS:** the same bound. `O(mn)`.
- **Intersection scan:** every cell is checked once. `O(mn)`.
- **Total time:** `O(mn)`.
- **Reachability tables:** two boolean grids of size `m x n`. `O(mn)`.
- **Recursion stack:** depth can be as large as the number of cells in a monotone or equal-height chain, up to `O(mn)` worst case.
- **Output:** at most `mn` pairs, `O(mn)`.
- **Auxiliary space:** `O(mn)` for the two tables and stack, excluding the input and output.

The reverse search improves the brute-force `O((mn)^2)` to a single pass per ocean. Each cell is marked once per ocean, and the `reachable` check prevents re-exploring it.

## If recursion depth is a concern

The recursive DFS can be `mn` levels deep in the worst case, for example on a snake of equal or increasing heights. With `m, n <= 200`, that can be 40,000 frames, well above Python's default recursion limit.

An explicit stack keeps the same logic without recursion:

```python
def flood(sources: list[tuple[int, int]], reachable: list[list[bool]]) -> None:
    stack: list[tuple[int, int]] = []

    for r, c in sources:
        if not reachable[r][c]:
            reachable[r][c] = True
            stack.append((r, c))

    while stack:
        r, c = stack.pop()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            if not (0 <= nr < rows and 0 <= nc < cols):
                continue

            if reachable[nr][nc]:
                continue

            if heights[nr][nc] >= heights[r][c]:
                reachable[nr][nc] = True
                stack.append((nr, nc))


pacific_border = (
    [(r, 0) for r in range(rows)]
    + [(0, c) for c in range(cols)]
)
atlantic_border = (
    [(r, cols - 1) for r in range(rows)]
    + [(rows - 1, c) for c in range(cols)]
)

flood(pacific_border, pacific)
flood(atlantic_border, atlantic)
```

The complexity is still `O(mn)` time and `O(mn)` space, but the explicit stack cannot hit Python's recursion-depth limit.

## Edge cases

- **`1 x 1` grid:** the single cell touches both oceans, so the result is `[[0,0]]`.
- **Single row (`1 x n`):** every cell is on both the top and bottom edges, so every cell touches both oceans.
- **Single column (`m x 1`):** every cell is on both the left and right edges, so every cell touches both oceans.
- **Equal-height neighbors:** water can flow across them. The reverse condition must be `>=`, not `>`.
- **Strictly increasing or decreasing grid:** only the cells whose downhill paths reach a border are marked; the output is generally not the whole grid.
- **Corners:** top-right and bottom-left touch one Pacific edge and one Atlantic edge, so they always appear in the intersection. Top-left and bottom-right are seeded twice for the same ocean; the entry check handles the duplicate.
- **Border cells that do not reach the other ocean:** being on one ocean does not automatically mean a cell appears in the answer; the other table must also be `True`.
- **No inward propagation:** only marking the border misses every inland cell that can drain through it. The recursive call is what marks them.
- **Equal-height cycle:** marking before recursing prevents infinite recursion.
- **Out-of-bounds neighbor:** the bounds check must run before `heights[nr][nc]`; Python negative indexes read the opposite edge.
- **Empty grid:** the `if not heights or not heights[0]` guard returns `[]`; LeetCode's constraints guarantee at least one cell, so this is defensive.

## Mistakes worth naming

**Marking only the ocean-adjacent cells.** The border cells are sources, not the complete reachable set. Inland cells at equal or higher height can flow through them. See [marking only the ocean-adjacent cells as reachable](../common-mistakes.md#marking-only-the-ocean-adjacent-cells-as-reachable).

**Reversing the comparison.** The forward rule is `heights[nr][nc] <= heights[r][c]`. The reverse search must use `heights[nr][nc] >= heights[r][c]`. Using `<=` walks downhill from the ocean and marks cells that cannot actually flow to it.

**Using strict `>` instead of `>=`.** Water can flow between equal-height cells. A strict comparison breaks plateaus and misses valid paths.

**Using one shared visited table for both oceans.** A cell that reaches the Pacific is not automatically able to reach the Atlantic. Each ocean needs its own table.

**Checking `or` instead of `and` in the intersection.** The answer requires both oceans, not either one.

**Seeding only two sides.** Pacific uses the top and left edges; Atlantic uses the bottom and right edges. Missing either edge misses cells that drain through it.

**Marking after recursing.** On equal-height plateaus, the same cells can be visited in a cycle. Mark before the recursive call and skip cells already marked.

**Indexing `heights[nr][nc]` before the bounds check.** Check `0 <= nr < rows` and `0 <= nc < cols` first. See [checking a grid neighbor before its bounds](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

**Swapping row and column offsets.** A direction is `(dr, dc)`, where `dr` changes the row and `dc` changes the column. The original code's `(nC, nR)` unpacking is easy to misread even though the arithmetic is consistent.

**Relying on recursion for a full grid.** A monotone or equal-height path can be `O(mn)` deep. Use the iterative stack version if the worst-case depth could exceed the recursion limit.

## To remember

Water flows from a cell to an equal-or-lower neighbor. Run the search backward from each ocean's borders: mark a cell, then recurse to equal-or-higher neighbors because water from those neighbors can flow into the current cell. Keep a separate reachability grid for the Pacific and Atlantic, and intersect them at the end with `and`. The border cells are only the seeds; the recursive propagation is what finds inland cells. The reverse search takes `O(mn)` time and `O(mn)` space instead of `O((mn)^2)`.
