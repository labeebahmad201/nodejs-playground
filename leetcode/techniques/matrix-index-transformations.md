# Matrix Index Transformations: Rotations, Transposes, and Reflections

*For an `n x n` matrix, a transformation is a rule for where index `(r, c)` lands. Mirroring an index about the center uses `n - 1 - index`. Swapping row and column gives a transpose. Combining a transpose with a reflection gives a rotation. Write the rule first, check the corners, then choose the in-place swaps or cycles.*

Part of the [`leetcode/`](../) techniques.

The rotation formula used by [Rotate Image](../76-rotate-image/README.md) and the mistake it prevents are in [Using the wrong index mapping for a 90-degree matrix rotation](../common-mistakes.md#using-the-wrong-index-mapping-for-a-90-degree-matrix-rotation).

## Conventions

The matrix is `n x n`, and indices are zero-based:

```text
row r increases downward:   0 .. n - 1
column c increases right:   0 .. n - 1
```

The mirror of an index is:

```text
mirror(i) = n - 1 - i
```

That is the whole reason `n - 1` appears so often. An index `0` lands at the last position `n - 1`; an index `n - 1` lands at `0`; the center index `(n - 1) / 2` stays fixed when `n` is odd.

## The formula table

Start with a 3x3 matrix:

```text
a b c
d e f
g h i
```

| Transformation | `(r, c)` moves to | Result |
| --- | --- | --- |
| Identity | `(r, c)` | `a b c` / `d e f` / `g h i` |
| Transpose (main diagonal reflection) | `(c, r)` | `a d g` / `b e h` / `c f i` |
| Anti-diagonal reflection | `(n - 1 - c, n - 1 - r)` | `i f c` / `h e b` / `g d a` |
| Left-right reflection | `(r, n - 1 - c)` | `c b a` / `f e d` / `i h g` |
| Top-bottom reflection | `(n - 1 - r, c)` | `g h i` / `d e f` / `a b c` |
| 90 degrees clockwise | `(c, n - 1 - r)` | `g d a` / `h e b` / `i f c` |
| 90 degrees counterclockwise | `(n - 1 - c, r)` | `c f i` / `b e h` / `a d g` |
| 180 degrees | `(n - 1 - r, n - 1 - c)` | `i h g` / `f e d` / `c b a` |

The result entries are rows separated by `/`.

A 270-degree clockwise rotation is the same as a 90-degree counterclockwise rotation. Likewise, 270 degrees counterclockwise is 90 degrees clockwise.

### Naming the reflections

"Horizontal reflection" is ambiguous: it can mean a horizontal flip left-to-right or a reflection across the horizontal axis. Use the effect or the axis:

- **Left-right reflection** flips columns: `(r, c) -> (r, n - 1 - c)`.
- **Top-bottom reflection** flips rows: `(r, c) -> (n - 1 - r, c)`.
- **Main-diagonal reflection** is the transpose: `(r, c) -> (c, r)`.
- **Anti-diagonal reflection** reverses both indices after swapping: `(r, c) -> (n - 1 - c, n - 1 - r)`.

## Deriving the 90-degree clockwise rotation

Follow the four corners of a 3x3 matrix under a clockwise quarter-turn:

```text
top-left     (0, 0) -> (0, 2)      top-right
top-right    (0, 2) -> (2, 2)      bottom-right
bottom-right (2, 2) -> (2, 0)      bottom-left
bottom-left  (2, 0) -> (0, 0)      top-left
```

From those four points:

- The new row is the old column: `r' = c`.
- The new column is the old row counted from the bottom: `c' = n - 1 - r`.

So:

```text
(r, c) -> (c, n - 1 - r)       90 degrees clockwise
```

Check the top-left corner: `(0, 0)` becomes `(0, n - 1)`, the top-right. Check the bottom-left corner: `(n - 1, 0)` becomes `(0, 0)`, the top-left. Those checks rule out most wrong formulas immediately.

The counterclockwise rotation is the inverse. If:

```text
(r', c') = (c, n - 1 - r)
```

then `c = r'` and `r = n - 1 - c'`, so:

```text
(r, c) -> (n - 1 - c, r)       90 degrees counterclockwise
```

Applying either quarter-turn twice gives 180 degrees:

```text
(r, c) -> (n - 1 - r, n - 1 - c)       180 degrees
```

## Transpose and reflections

The transpose swaps the two coordinates:

```text
(r, c) -> (c, r)
```

The main diagonal (`r == c`) stays fixed; every off-diagonal pair swaps once.

The two axis reflections flip only one coordinate:

```text
(r, c) -> (r, n - 1 - c)       left-right reflection (flip columns)
(r, c) -> (n - 1 - r, c)       top-bottom reflection (flip rows)
```

The anti-diagonal reflection swaps and mirrors both coordinates:

```text
(r, c) -> (n - 1 - c, n - 1 - r)
```

The anti-diagonal (`r + c == n - 1`) stays fixed.

## Compositions: transpose plus reflection

Order matters. The compositions below are written in words so there is no ambiguity:

| Transformation | Recipe | Check on `(r, c)` |
| --- | --- | --- |
| 90 degrees clockwise | transpose, then left-right reflection | `(r, c) -> (c, r) -> (c, n - 1 - r)` |
| 90 degrees counterclockwise | transpose, then top-bottom reflection | `(r, c) -> (c, r) -> (n - 1 - c, r)` |
| 180 degrees | left-right reflection, then top-bottom reflection | `(r, c) -> (r, n - 1 - c) -> (n - 1 - r, n - 1 - c)` |
| Anti-diagonal reflection | transpose, then 180 degrees | `(r, c) -> (c, r) -> (n - 1 - c, n - 1 - r)` |

For example, the common in-place recipe for [Rotate Image](../76-rotate-image/README.md) is transpose then reverse every row for 90 degrees clockwise; the documented cycle solution follows the four-cell mapping directly. A left-right reflection before transposing gives 90 degrees counterclockwise instead. The order changes the result.

## In-place swaps and cycles

Every one of these transformations is `O(n^2)` time and `O(1)` extra space when done in place.

### Transpose

Swap the upper and lower triangles:

```python
for r in range(n):
    for c in range(r + 1, n):
        matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
```

The diagonal `c == r` is already in place, so the inner loop starts at `r + 1`.

### Left-right and top-bottom reflections

Reverse every row for a left-right reflection:

```python
for row in matrix:
    row.reverse()
```

Reverse the list of rows for a top-bottom reflection:

```python
matrix.reverse()
```

### 180-degree rotation

Do both: reverse the row order and reverse every row. Equivalently, swap `(r, c)` with `(n - 1 - r, n - 1 - c)` until each pair has been handled once.

### 90-degree rotations

The usual in-place recipe is transpose plus one reflection:

```python
# 90 degrees clockwise
# transpose, then reverse each row
for r in range(n):
    for c in range(r + 1, n):
        matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
for row in matrix:
    row.reverse()
```

```python
# 90 degrees counterclockwise
# transpose, then reverse the row order
for r in range(n):
    for c in range(r + 1, n):
        matrix[r][c], matrix[c][r] = matrix[c][r], matrix[r][c]
matrix.reverse()
```

The alternative is to move values directly around the four-cell cycles of the clockwise mapping:

```text
(r, c)
-> (c, n - 1 - r)
-> (n - 1 - r, n - 1 - c)
-> (n - 1 - c, r)
-> (r, c)
```

Each non-center cell belongs to one four-cell cycle. A cycle can be rotated with one temporary value, or with the recursion stack as in [Rotate Image](../76-rotate-image/README.md).

For the 3x3 outer ring, starting at `(2, 0)` gives:

```text
(2, 0) -> (0, 0) -> (0, 2) -> (2, 2) -> (2, 0)
```

The value at `(2, 0)` moves to `(0, 0)` first. That makes `(0, 0)` a destination in the bottom-left cycle, not a separate starting cell. The valid starts for that ring are `(2, 0)` and `(1, 0)` only; starting at `(0, 0)` would rotate the same four cells again.

## Cycle shapes

| Transformation | Cycle shape | Fixed cells |
| --- | --- | --- |
| Transpose | 2-cycles `(r, c) <-> (c, r)` | Main diagonal |
| Anti-diagonal reflection | 2-cycles | Anti-diagonal |
| Left-right reflection | 2-cycles `(r, c) <-> (r, n - 1 - c)` | Middle column when `n` is odd |
| Top-bottom reflection | 2-cycles `(r, c) <-> (n - 1 - r, c)` | Middle row when `n` is odd |
| 180-degree rotation | 2-cycles `(r, c) <-> (n - 1 - r, n - 1 - c)` | Center cell when `n` is odd |
| 90 or 270 degrees | 4-cycles | Center cell when `n` is odd |

Only the center can be fixed by a 90-degree rotation, and only when `n` is odd. For a four-cell cycle, move the values with one temporary value or follow the cycle in order; do not treat opposite cells as a simple two-value swap.

## Rectangular matrices need both dimensions

The square formulas substitute row count and column count with the same `n`. For an `m x n` matrix (`m` rows, `n` columns), keep the dimensions separate:

| Transformation | Rule | Output shape |
| --- | --- | --- |
| Transpose | `(r, c) -> (c, r)` | `n x m` |
| 90 degrees clockwise | `(r, c) -> (c, m - 1 - r)` | `n x m` |
| 90 degrees counterclockwise | `(r, c) -> (n - 1 - c, r)` | `n x m` |
| 180 degrees | `(r, c) -> (m - 1 - r, n - 1 - c)` | `m x n` |
| Left-right reflection | `(r, c) -> (r, n - 1 - c)` | `m x n` |
| Top-bottom reflection | `(r, c) -> (m - 1 - r, c)` | `m x n` |

Transpose and quarter-turns swap the number of rows and columns. Left-right and top-bottom reflections keep the shape. In-place quarter-turns of a non-square matrix are not a simple square swap, because the destination has a different shape; LeetCode 48 is explicitly `n x n`.

## One-based versions

If a problem gives rows and columns from `1` to `n`, replace every `n - 1 - i` mirror by `n + 1 - i`:

```text
transpose:                 (r, c) -> (c, r)
90 degrees clockwise:      (r, c) -> (c, n + 1 - r)
90 degrees counterclockwise: (r, c) -> (n + 1 - c, r)
180 degrees:               (r, c) -> (n + 1 - r, n + 1 - c)
```

The swap of coordinates is unchanged. Only the mirror changes because the first index is `1`, not `0`.

## A formula checklist

Before coding a transformation:

1. **Decide what the problem asks for.** Clockwise or counterclockwise? Rotation or reflection? In place or into a new matrix?
2. **Test the four corners.** A formula that maps top-left to the wrong corner is the wrong transform, regardless of how symmetric it looks.
3. **Use zero-based indices in code.** In Python, the last row and column are `n - 1`; using `n` shifts the whole matrix and can index outside it.
4. **Do not confuse transpose with rotation.** `(c, r)` is a reflection across the main diagonal. Clockwise is `(c, n - 1 - r)`; counterclockwise is `(n - 1 - c, r)`.
5. **Check composition order.** Transpose then a left-right flip is clockwise; left-right flip then transpose is counterclockwise.
6. **Name the reflection by its effect.** "Left-right" changes the column; "top-bottom" changes the row.
7. **Respect the shape.** Rectangular matrices need both `m` and `n`; square formulas silently assume they are equal.
8. **For in-place cycles, use the right starting cell.** In [Rotate Image](../76-rotate-image/README.md), the top-left cell closes the bottom-left cycle and must not be started again.

## Common mistakes

- **Using `(n - 1 - c, r)` for clockwise rotation.** That is counterclockwise. Check where the top-left corner goes: clockwise sends `(0, 0)` to `(0, n - 1)`; counterclockwise sends it to `(n - 1, 0)`.
- **Using `(c, r)` as a rotation.** That is the transpose, a reflection across the main diagonal. It does not rotate the image.
- **Writing `(r, n - 1 - c)` and calling it "horizontal reflection."** It is a left-right reflection; top-bottom reflection is `(n - 1 - r, c)`.
- **Applying a transpose and a flip in the wrong order.** Transpose then left-right is clockwise; left-right then transpose is counterclockwise.
- **Using `n` instead of `n - 1`.** With zero-based indices, `(0, 0)` must land in the last column `n - 1`, not column `n`.
- **Assuming a rotation works unchanged for a rectangle.** The row mirror uses the row count and the column mirror uses the column count; quarter-turns also swap the output dimensions.
- **Double-starting a cycle in place.** In a four-cell rotation, the closing cell is a destination, not another source. See [Including the closing cell in a rotation ring](../common-mistakes.md#including-the-closing-cell-in-a-rotation-ring).

The worked code and trace for the 90-degree clockwise cycle are in [Rotate Image](../76-rotate-image/README.md), and the mistake is collected in [Using the wrong index mapping for a 90-degree matrix rotation](../common-mistakes.md#using-the-wrong-index-mapping-for-a-90-degree-matrix-rotation).

## To remember

Mirroring an index about the center is `n - 1 - i`. Swapping row and column is transpose `(c, r)`. Flipping columns is `(r, n - 1 - c)`; flipping rows is `(n - 1 - r, c)`. Clockwise rotation is `(c, n - 1 - r)`; counterclockwise is `(n - 1 - c, r)`; 180 degrees is `(n - 1 - r, n - 1 - c)`. Check the corners, respect the order of composition, and use both dimensions for rectangles.
