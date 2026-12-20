# Rotate Image: In-Place 90-Degree Rotation by Four-Cell Cycles

*A 90-degree clockwise turn sends `(r, c)` to `(c, n - 1 - r)`. Instead of building a second matrix, follow that mapping around each four-cell cycle, carrying one value on the recursion stack until the cycle returns to its starting cell. The left edge below the top-left gives one starting cell per cycle, and each inner ring moves the boundaries inward.*

> **Which solution is mine:** [My solution: recursive four-cell cycles](#my-solution-recursive-four-cell-cycles) is the solution I wrote, with the unused column count and redundant `col` pointer removed.

Part of the [`leetcode/`](../) section. The full table of rotations, transposes, and reflections is in [Matrix index transformations](../techniques/matrix-index-transformations.md). The two implementation details that are easy to get wrong are in [Using the wrong index mapping for a 90-degree matrix rotation](../common-mistakes.md#using-the-wrong-index-mapping-for-a-90-degree-matrix-rotation) and [Including the closing cell in a rotation ring](../common-mistakes.md#including-the-closing-cell-in-a-rotation-ring).

## The problem

> You are given an `n x n` 2D matrix representing an image. Rotate the image by 90 degrees clockwise.
>
> You have to rotate the image in place, which means you have to modify the input 2D matrix directly. Do not allocate another 2D matrix and do the rotation.

```text
Example 1
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
```

```text
Example 2
Input: matrix = [[5,1,9,11],[2,4,8,10],[13,3,6,7],[15,14,12,16]]
Output: [[15,13,2,5],[14,3,4,1],[12,6,8,9],[16,7,10,11]]
```

The constraints are `n == matrix.length == matrix[i].length`, `1 <= n <= 20`, and `-1000 <= matrix[i][j] <= 1000`.

Problem link: [Rotate Image](https://leetcode.com/problems/rotate-image/) (LeetCode 48).

## The 90-degree clockwise mapping

For an `n x n` matrix, index `(r, c)` moves to:

```text
(r, c) -> (c, n - 1 - r)
```

The new row is the old column. The new column is the old row counted from the other end. The `n - 1` is there because the indices are zero-based: the last row is `n - 1`, not `n`.

For a 3x3 matrix:

```text
top-left     (0, 0) -> (0, 2)  top-right
top-right    (0, 2) -> (2, 2)  bottom-right
bottom-right (2, 2) -> (2, 0)  bottom-left
bottom-left  (2, 0) -> (0, 0)  top-left
```

That is exactly a clockwise quarter-turn.

Some nearby formulas are easy to confuse with it:

```text
(c, r)           transpose, not a rotation
(n - 1 - c, r)   90 degrees counterclockwise
(r, n - 1 - c)   left-right reflection, not a rotation
```

The formula table, corner checks, compositions, cycle shapes, and rectangular variants are derived in [Matrix index transformations](../techniques/matrix-index-transformations.md). The specific 90-degree mistake is recorded in [Using the wrong index mapping for a 90-degree matrix rotation](../common-mistakes.md#using-the-wrong-index-mapping-for-a-90-degree-matrix-rotation).

## One rotation is a cycle of four cells

Applying the mapping four times returns to the starting cell:

```text
(r, c)
-> (c, n - 1 - r)
-> (n - 1 - r, n - 1 - c)
-> (n - 1 - c, r)
-> (r, c)
```

So the non-center cells are partitioned into four-cell cycles. For the outer ring of a 3x3 matrix, one cycle is:

```text
positions:
(2, 0) bottom-left
(0, 0) top-left
(0, 2) top-right
(2, 2) bottom-right
(2, 0) bottom-left again

values before rotation:
7 -> 1 -> 3 -> 9 -> 7
```

After rotating this cycle clockwise:

```text
(0, 0) gets 7
(0, 2) gets 1
(2, 2) gets 3
(2, 0) gets 9
```

The value at the destination cannot simply be overwritten. It is the next value that has to move. That is why the solution needs to carry one value around the cycle.

## The obvious approaches

The simplest correct idea is to allocate a new matrix:

```python
n = len(matrix)
rotated = [[0] * n for _ in range(n)]

for r in range(n):
    for c in range(n):
        rotated[c][n - 1 - r] = matrix[r][c]

matrix[:] = rotated
```

That is `O(n^2)` time and `O(n^2)` extra space, which the problem explicitly forbids.

Another in-place route is transpose then reverse every row:

```python
n = len(matrix)
for r in range(n):
    for c in range(r + 1, n):
        matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]

for row in matrix:
    row.reverse()
```

That is also `O(n^2)` time and `O(1)` extra space. The solution here takes a different route: it follows the four-cell cycles directly, so every non-center cell is moved once instead of making a transpose pass and a reversal pass.

## Carrying a value around one cycle

The recursive helper has this contract:

```text
shift(num, r, c, start_r, start_c)
```

means:

> Place `num` at `(r, c)`, but first move the value currently at `(r, c)` to its own rotated destination.

The steps are:

1. If `(r, c)` is the starting cell, the cycle has closed. Write `num` there and return.
2. Otherwise, the current cell still contains an old value. Save that value by passing it into the next recursive call.
3. Compute the current cell's destination with the rotation formula.
4. After the deeper call finishes, write `num` into the current cell.

In code:

```python
def shift(num, r, c, start_r, start_c):
    if (r, c) == (start_r, start_c):
        matrix[r][c] = num
        return

    newRow, newCol = c, n - 1 - r

    shift(matrix[r][c], newRow, newCol, start_r, start_c)
    matrix[r][c] = num
```

The recursion stack is doing the temporary-variable job. Each frame holds one value while the rest of the cycle is processed. When the deepest call reaches the starting cell, the writes happen on the way back out.

The cycle is detected by **coordinates**, not by values. Matrix values may repeat, so comparing `num` to the starting value would be unsafe. The `(start_r, start_c)` pair identifies the exact cell that closes the cycle.

## My solution: recursive four-cell cycles

```python
class Solution:
    def rotate(self, matrix: list[list[int]]) -> None:
        n = len(matrix)

        def shift(
            num: int,
            r: int,
            c: int,
            start_r: int,
            start_c: int,
        ) -> None:
            if (r, c) == (start_r, start_c):
                matrix[r][c] = num
                return

            newRow, newCol = c, n - 1 - r

            shift(matrix[r][c], newRow, newCol, start_r, start_c)
            matrix[r][c] = num

        topLeft = 0
        bottomLeft = n - 1

        while topLeft < bottomLeft:
            for row in range(bottomLeft, topLeft, -1):
                shift(
                    matrix[row][topLeft],
                    topLeft,
                    n - 1 - row,
                    row,
                    topLeft,
                )

            topLeft += 1
            bottomLeft -= 1

        return matrix
```

The method mutates `matrix` in place. The `return matrix` is convenient for local testing; LeetCode ignores the return value for this problem.

## Which cells start a cycle?

For one ring, the starting cells are the left-edge cells below the top-left:

```text
3x3 outer ring, topLeft = 0, bottomLeft = 2

row 2: (2, 0)  <- start
row 1: (1, 0)  <- start
row 0: (0, 0)  <- top-left, already the closing cell of the (2, 0) cycle
```

The loop is:

```python
for row in range(bottomLeft, topLeft, -1):
```

`range` excludes its stop value, so it visits `bottomLeft, bottomLeft - 1, ..., topLeft + 1`. The top-left cell is not started again because it is the destination that closes the bottom-left cycle.

Concretely, for the 3x3 outer ring, clockwise sends `(2, 0) -> (0, 0)`. The value at `(2, 0)` lands in `(0, 0)`, so `(0, 0)` is already part of that cycle as a destination, not a third starting cell. The valid starts are `(2, 0)` and `(1, 0)`.

There are `bottomLeft - topLeft` cycles in a ring, which is also the number of left-edge cells below the top-left. Starting one cycle from each of them covers every cell in that ring exactly once.

If the top-left were included:

```python
range(bottomLeft, topLeft - 1, -1)   # wrong: includes topLeft
```

the same four cells would be rotated a second time, corrupting the ring. This is recorded in [Including the closing cell in a rotation ring](../common-mistakes.md#including-the-closing-cell-in-a-rotation-ring).

## Moving to the inner ring

After the outer ring is finished, its boundary is no longer part of the problem:

```text
topLeft += 1
bottomLeft -= 1
```

The new left edge starts one column inward, and the new bottom edge is one row up. `topLeft` is both the top row and the left column because the matrix is square.

For a 4x4 matrix:

```text
outer ring: topLeft = 0, bottomLeft = 3
            starts at rows 3, 2, 1

inner ring: topLeft = 1, bottomLeft = 2
            starts at row 2

stop:       topLeft = 2, bottomLeft = 1
```

For an odd-sized matrix, the final `topLeft == bottomLeft` is the single center cell. A 90-degree rotation leaves the center where it is, so the loop stops without touching it.

## Trace of Example 1

```text
matrix =
[1, 2, 3]
[4, 5, 6]
[7, 8, 9]
```

The outer ring has `topLeft = 0` and `bottomLeft = 2`.

First start: `(2, 0)`, value `7`:

```text
(2,0) -> (0,0) -> (0,2) -> (2,2) -> (2,0)

7 moves to (0,0)
1 moves to (0,2)
3 moves to (2,2)
9 moves to (2,0)
```

After this cycle:

```text
[7, 2, 1]
[4, 5, 6]
[9, 8, 3]
```

Second start: `(1, 0)`, value `4`:

```text
(1,0) -> (0,1) -> (1,2) -> (2,1) -> (1,0)

4 moves to (0,1)
2 moves to (1,2)
6 moves to (2,1)
8 moves to (1,0)
```

After this cycle:

```text
[7, 4, 1]
[8, 5, 2]
[9, 6, 3]
```

Then `topLeft = 1`, `bottomLeft = 1`, so the loop stops. The center `5` was never moved. The result is the expected rotation.

## Cost

Let `n` be the side length.

- **Time: `O(n^2)`.** Every non-center cell is moved exactly once. The outer ring contributes `4(n - 1)` moved cells, the next ring `4(n - 3)`, and so on. The sum is `n^2` for even `n` and `n^2 - 1` for odd `n`; the missing cell is the center. Since the output changes `O(n^2)` entries, this is optimal.
- **Extra space: `O(1)`.** No second matrix is allocated. Each cycle has only four cells, so the recursive helper nests at most four calls deep. The call stack therefore holds a constant number of frames, not `O(n)` frames and not `O(n^2)` values.
- **Input mutation:** The original matrix is modified directly, as required. `return matrix` returns the same object; it does not create a copy.

The two nested boundary loops plus the recursive cycle writes look like more work than they are. The rings are disjoint, and each cell belongs to exactly one cycle, so the total work is the number of cells.

## Edge cases

- **`n = 1`:** `topLeft = 0`, `bottomLeft = 0`, so the loop never runs. The single cell is already correct.
- **`n = 2`:** one ring, one start at the bottom-left, one four-cell cycle.
- **Odd `n`:** the center cell is left untouched, which is correct because it maps to itself.
- **Even `n`:** every cell belongs to a four-cell cycle; there is no center.
- **Duplicate values:** cycle closure uses `(start_r, start_c)`, not value equality, so duplicates cannot stop a cycle early.
- **Top-left cell:** it is the closing destination of the bottom-left cycle, not a separate start. The `range` stop is exclusive.
- **Rectangular input:** outside the problem constraints; the mapping `n - 1 - r` assumes a square matrix.
- **In-place requirement:** no `rotated` matrix and no row copies are created; only scalar values and recursion frames are used.
- **Return value:** LeetCode checks the mutated matrix, so `return matrix` is optional and ignored by the judge.

## Mistakes worth naming

- **Using the wrong rotation mapping.** Clockwise is `(r, c) -> (c, n - 1 - r)`. `(c, r)` is a transpose, and `(n - 1 - c, r)` is counterclockwise. See [Using the wrong index mapping for a 90-degree matrix rotation](../common-mistakes.md#using-the-wrong-index-mapping-for-a-90-degree-matrix-rotation).
- **Including the top-left cell as a starting cell.** The top-left closes the bottom-left cycle. Including it in the `range` rotates the same cycle twice. See [Including the closing cell in a rotation ring](../common-mistakes.md#including-the-closing-cell-in-a-rotation-ring).
- **Detecting the cycle by value instead of coordinates.** Duplicate matrix entries are legal, so a value-based stop condition can terminate too early. Use `(r, c) == (start_r, start_c)`.
- **Forgetting that `range` excludes its stop.** `range(bottomLeft, topLeft, -1)` includes `topLeft + 1` and excludes `topLeft`; that exclusion is intentional.
- **Thinking the recursion depth is `O(n)`.** Each call follows one four-cell cycle, so the depth is at most four. The outer loops handle the remaining cycles.
- **Allocating a second matrix.** The problem forbids it, and it is unnecessary. The call stack is enough temporary storage for one value per cycle.

## To remember

For a 90-degree clockwise rotation, use `(r, c) -> (c, n - 1 - r)`. Every non-center cell belongs to a four-cell cycle. Start one cycle from each left-edge cell below the top-left, carry the overwritten value recursively to its destination, and write it back on the way out. Move the ring boundaries inward until `topLeft` meets `bottomLeft`.

The cost is `O(n^2)` time because each cell is moved once, and `O(1)` extra space because the recursion depth is the four-cell cycle length, not the matrix size.
