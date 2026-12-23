# Spiral Matrix: Shrink Four Boundaries Around the Unvisited Rectangle

*The spiral is not a special traversal order to memorize. Keep four boundaries around the unvisited rectangle, walk one edge, then move that boundary inward. The subtle part is the two inner guards: when only one row or one column remains, the bottom and left passes must be skipped or they visit the same cells again.*

Part of the [`leetcode/`](../) section.

Revision observations for this problem are in [Spiral Matrix revision notes](../revision.md#leetcode-54-spiral-matrix).

## The problem

Given an `m x n` matrix, return all elements in spiral order: left to right along the top row, then
top to bottom along the right column, then right to left along the bottom row, then bottom to top
along the left column, moving inward after each layer.

```text
Input: [[1,2,3],
        [4,5,6],
        [7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]

Input: [[1, 2, 3, 4],
        [5, 6, 7, 8],
        [9,10,11,12]]
Output: [1,2,3,4,8,12,11,10,9,5,6,7]
```

`m == matrix.length` and `n == matrix[i].length`, with `1 <= m, n <= 10` and
`-100 <= matrix[i][j] <= 100`. In particular, the input is non-empty, so `matrix[0]` is safe.

Problem link: [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) (LeetCode 54).

## The idea: four boundaries around what is left

Maintain the unvisited rectangle with four inclusive indices:

```text
left   = 0                 first unvisited column
right  = len(matrix[0]) - 1  last unvisited column
top    = 0                 first unvisited row
bottom = len(matrix) - 1   last unvisited row
```

Before each outer iteration, the invariant is:

> Every cell still to be appended lies inside rows `top..bottom` and columns `left..right`.
> Every cell outside that rectangle has already been appended.

Each pass consumes one edge of that rectangle:

1. **Top row, left to right:** `matrix[top][left]` through `matrix[top][right]`, then `top += 1`.
2. **Right column, top to bottom:** `matrix[top][right]` through `matrix[bottom][right]`, then `right -= 1`.
3. **Bottom row, right to left:** `matrix[bottom][right]` through `matrix[bottom][left]`, then `bottom -= 1`.
4. **Left column, bottom to top:** `matrix[bottom][left]` through `matrix[top][left]`, then `left += 1`.

The pointer names describe the edge each pass walks: `top` and `bottom` are row boundaries, `left`
and `right` are column boundaries. After an edge is walked, moving its boundary inward removes that
edge from the next pass, so corners are not counted twice.

For `[[1,2,3],[4,5,6],[7,8,9]]`:

```text
top row     -> 1,2,3     top becomes 1
right col   -> 6,9       right becomes 1
bottom row  -> 8,7       bottom becomes 1
left col    -> 4         left becomes 1
remaining rectangle is [1..1] x [1..1], containing only 5
top row     -> 5
```

## Why the outer loop needs both comparisons

```python
while left <= right and top <= bottom:
```

The outer loop runs only while the unvisited rectangle has at least one column (`left <= right`)
**and** at least one row (`top <= bottom`). If either pair crosses, the rectangle is empty and there
is nothing left to visit.

Both comparisons matter because the rectangle has two dimensions. A matrix can still have unvisited
columns while its rows are exhausted, or vice versa.

## The two inner guards: why they are inside the loop

The first two passes are always safe while the outer condition holds: the top row and right column
exist. The bottom and left passes are different, because the top row and right column may have just
collapsed the remaining rectangle to a single row or a single column. These are the guards placed
inside the loop:

```python
top += 1

for i in range(top, bottom + 1):
    ans.append(matrix[i][right])
right -= 1

if top <= bottom:
    for j in range(right, left - 1, -1):
        ans.append(matrix[bottom][j])
    bottom -= 1

if left <= right:
    for i in range(bottom, top - 1, -1):
        ans.append(matrix[i][left])
    left += 1
```

### `if top <= bottom` before the bottom row

After the top row is consumed, `top += 1` moves to the next row. If `top > bottom`, there is no
row below the one that was just consumed. Running the bottom row anyway would read the same row
again.

**Scenario 1 — single row:** `matrix = [[1, 2, 3]]`

```text
Before the top-row pass
  +------+------+------+
  |  1   |  2   |  3   |  row 0  (top = 0, bottom = 0)
  +------+------+------+
  left = 0, right = 2

  top row walks left -> right: append 1, 2, 3
  top += 1  ->  top = 1, bottom = 0
  right column range(1, 1) is empty; right becomes 1

After the top row
  +------+------+------+
  |  1   |  2   |  3   |  row 0  already consumed
  +------+------+------+
  left = 0, right = 1
  top = 1  >  bottom = 0

  if top <= bottom: 1 <= 0 is false  ->  skip bottom row
  without guard: bottom row walks row 0 right -> left,
  appending 2, 1 again
```

At this point `top > bottom`, so there is no new row below the one the top-row pass consumed. The
guard skips the bottom-row pass instead of walking `matrix[0]` backward and appending `2, 1` again.

### `if left <= right` before the left column

After the right column is consumed, `right -= 1` moves to the next column inward. If `left > right`,
there is no column to the left of the one that was just consumed. Running the left column anyway
would revisit cells that were already taken by the top row and right column.

**Scenario 2 — single column:** `matrix = [[1], [2], [3]]`

```text
Before any passes
  +------+
  |  1   |  row 0  (top = 0)
  +------+
  |  2   |  row 1
  +------+
  |  3   |  row 2  (bottom = 2)
  +------+
  left = 0, right = 0

  top row:    append 1       -> top becomes 1
  right col:  append 2, 3    -> right becomes -1
  bottom row: empty range    -> bottom becomes 1

Before the left-column pass
  +------+
  |  1   |  row 0  consumed by the top row
  +------+
  |  2   |  row 1  consumed by the right column
  +------+
  |  3   |  row 2  consumed by the right column
  +------+
  left = 0, right = -1  ->  left > right
  top = 1, bottom = 1

  if left <= right: 0 <= -1 is false  ->  skip left column
  without guard: left column walks row 1 bottom -> top,
  appending 2 again
```

Now `left > right`: after the right column decrement, the only column (column `0`) has already been
consumed by the top row and right column. The guard skips the left-column pass instead of walking
that same column from bottom to top and re-reading cell `2`.

The guards are checked **after** the preceding passes have updated their boundaries, so they ask the
right question: "Is there still another row/column left?" They are not extra copies of the outer
loop condition; they protect the optional bottom and left edges from degenerate rectangles.

## Python range direction: inclusive endpoints with an exclusive stop

`range(start, stop, step)` never includes `stop`. That is why the endpoints look different in the
two directions:

```python
range(left, right + 1)       # forward: left ... right, include right
range(top, bottom + 1)       # forward: top ... bottom, include bottom
range(right, left - 1, -1)   # backward: right ... left, include left
range(bottom, top - 1, -1)   # backward: bottom ... top, include top
```

With a positive step, `stop` must be one past the high endpoint (`right + 1`). With step `-1`, the
start is the high endpoint and `stop` is one below the low endpoint (`left - 1` or `top - 1`), so the
low endpoint is included. Mixing up the direction is an off-by-one that either drops the last cell
of an edge or reads one cell past the edge.

## The implementation

```python
class Solution:
    def spiralOrder(self, matrix: list[list[int]]) -> list[int]:
        left = 0
        right = len(matrix[0]) - 1
        top = 0
        bottom = len(matrix) - 1

        ans = []

        while left <= right and top <= bottom:
            for j in range(left, right + 1):
                ans.append(matrix[top][j])
            top += 1

            for i in range(top, bottom + 1):
                ans.append(matrix[i][right])
            right -= 1

            if top <= bottom:
                for j in range(right, left - 1, -1):
                    ans.append(matrix[bottom][j])
                bottom -= 1

            if left <= right:
                for i in range(bottom, top - 1, -1):
                    ans.append(matrix[i][left])
                left += 1

        return ans
```

Each cell is appended once. Every pass uses only boundary arithmetic and the current row or column,
so the extra space beyond the required output is `O(1)`.

## Edge cases

| Input | Why it matters | Output |
| --- | --- | --- |
| `[[1]]` | Both inner guards are false after the top row; no duplicate | `[1]` |
| `[[1,2,3]]` | Single row; `if top <= bottom` skips the bottom-row pass | `[1,2,3]` |
| `[[1],[2],[3]]` | Single column; `if left <= right` skips the left-column pass | `[1,2,3]` |
| `[[1,2],[3,4]]` | Smallest rectangle with all four edges | `[1,2,4,3]` |
| `3 x 4` or `4 x 3` | Non-square layers leave different row/column counts | all cells once |
| Center cell of odd square | Final iteration has `top == bottom == left == right` | one final cell |

## Tests worth keeping

```python
assert Solution().spiralOrder([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) == [
    1, 2, 3, 6, 9, 8, 7, 4, 5
]
assert Solution().spiralOrder(
    [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]
) == [1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7]
assert Solution().spiralOrder([[1]]) == [1]
assert Solution().spiralOrder([[1, 2, 3]]) == [1, 2, 3]
assert Solution().spiralOrder([[1], [2], [3]]) == [1, 2, 3]
assert Solution().spiralOrder([[1, 2], [3, 4]]) == [1, 2, 4, 3]
```

## What generalizes

- **Boundary-shrinking traversal:** keep bounds around the unvisited region, consume one edge, then
  shrink that boundary. The same shape handles layered matrix operations and rectangular ranges.
- **Guard passes whose edge can vanish:** after one direction is consumed, check the perpendicular
  bounds before running the opposite edge. Single-row and single-column inputs are the regression
  tests.
- **Match the index convention to the loop:** inclusive range bounds need `end + 1` forward and an
  exclusive low endpoint with step `-1` backward.
- **Write the invariant first:** "all unvisited cells are inside `top..bottom` and `left..right`"
  explains both the outer loop condition and the two inner guards.

## The takeaway

- Four pointers describe the remaining rectangle; each pass removes one edge.
- `left <= right and top <= bottom` keeps the outer loop alive only while the rectangle is non-empty.
- `if top <= bottom` before the bottom row and `if left <= right` before the left column prevent
  duplicate visits when the remaining region has collapsed to one row or one column.
- Python's exclusive `range` stop flips from `end + 1` on forward passes to `low - 1` on backward
  passes.
