# Recursion Tree Complexity: Branching Factor Is the Base, Depth Is the Exponent

*A recursion tree with at most `b` branches per level and depth `d` has `O(b^d)` nodes. The base is the number of choices; the exponent is the number of levels. Read the recurrence to find both, then multiply by the work done at each node.*

Part of the [`techniques/`](./) collection.

## The rule

For a recursion tree:

```text
time = O(b^d)
```

where:

- `b` is the **branching factor**: the maximum number of recursive calls made by one call.
- `d` is the **depth**: the number of recursive steps along the longest path.
- `b^d` bounds the number of leaves, and the total number of nodes is also `O(b^d)`.

If each node does `O(1)` work, the time is `O(b^d)`. If each node does `O(w)` work, the time is `O(w * b^d)`.

The names map directly:

| Part | Meaning |
| --- | --- |
| Base | Branching factor `b` |
| Exponent | Depth `d` |

This is the quick estimate: **count the choices per level, count the levels, and put the levels in the exponent.**

## How to find `b` and `d`

1. **Count the recursive calls in one invocation.** If one call makes two calls, `b = 2`. If it loops over `m` coins and recurses once per coin, `b = m` (at most).
2. **Measure how much the input shrinks per call.** If the remaining amount drops by at least `1`, the depth is at most `n`. If the input halves, the depth is `log n`.
3. **Put the depth in the exponent.** A depth of `n` gives `b^n`. A depth of `n/2` gives `b^(n/2)`. A depth of `log n` gives `b^(log n)`, which is polynomial, not exponential.
4. **Multiply by the work per node.** If every node scans the whole input, the node count alone is not the answer.

The recurrence form makes this concrete:

```text
T(n) = b * T(n - k) + work
```

Here the exponent is roughly `n / k`, because each level removes `k` from the input. If `k = 1`, the exponent is `n`. If `k = 2`, the exponent is `n / 2`.

## Examples

### Subsets: two choices, `n` levels

For every element, choose it or skip it:

```text
T(n) = 2 * T(n - 1) + O(1)
```

- `b = 2`
- `d = n`
- Node count: `O(2^n)`

This is the canonical exponential recursion tree. Nothing is pruned, so every element doubles the number of paths.

### Coin Change: `m` choices, `n` levels

The naive recursion tries every coin at every remaining amount:

```text
T(n) = m * T(n - 1) + O(1)      # worst-case upper bound
```

- `b = m = len(coins)`
- `d = n = amount`
- Node count: `O(m^n)`

The base is the number of denominations, not a coin's value. A coin worth `4` does not make the base `4`; the branch count is `len(coins)`.

The real tree is smaller because coins larger than the remaining amount are skipped, and it is much smaller with memoization. `O(m^n)` is the upper bound for the naive, unpruned search.

See [Coin Change](../52-coin-change/).

### Fibonacci: two calls, but not quite `2^n`

```text
T(n) = T(n - 1) + T(n - 2) + O(1)
```

- `b = 2`
- `d = n`
- Upper bound: `O(2^n)`

The exact growth is `O(phi^n)`, where `phi` is the golden ratio, about `1.618`. That is still exponential, but the base is smaller than `2` because one of the two branches shortens the input by `2` instead of `1`. `O(2^n)` is a valid simpler bound.

### Binary search: one call, so no exponential

```text
T(n) = T(n / 2) + O(1)
```

- `b = 1`
- `d = log n`
- Time: `O(log n)`

There is only one recursive call per level, so the tree is a single path. `1^log n = 1` is not the time; there are still `log n` nodes along the path, each doing `O(1)` work. When `b = 1`, use the depth directly instead of `b^d`.

### Merge sort: depth `log n`, work `n` per level

```text
T(n) = 2 * T(n / 2) + O(n)
```

- `b = 2`
- `d = log n`
- Leaves: about `n`
- Work per level: `O(n)`
- Time: `O(n log n)`

`2^(log n)` is `n`, not `2^n`. The exponent is logarithmic, so the exponential-looking base collapses into a polynomial. Then each of the `log n` levels does `O(n)` work, giving `O(n log n)`.

This is the part that is easy to miss: **the depth decides whether the bound is exponential or polynomial.** If the depth is `log n`, `b^(log n)` is polynomial. If the depth is `n`, it is exponential.

### Permutations: the branching factor shrinks

For permutations, the first position has `n` choices, the second has `n - 1`, the third has `n - 2`, and so on:

```text
n * (n - 1) * (n - 2) * ... * 1 = n!
```

There is no single constant `b` here. The branching factor shrinks each level, so multiply the choices instead of writing `n^n`. `n^n` is a loose upper bound; `n!` is the actual product.

## A reference table

| Recurrence | Base `b` | Depth `d` | Work per node | Time |
| --- | ---: | ---: | ---: | --- |
| `T(n) = 2T(n - 1) + O(1)` | 2 | `n` | `O(1)` | `O(2^n)` |
| `T(n) = mT(n - 1) + O(1)` | `m` | `n` | `O(1)` | `O(m^n)` |
| `T(n) = T(n - 1) + T(n - 2) + O(1)` | 2 | `n` | `O(1)` | `O(2^n)` upper bound |
| `T(n) = T(n / 2) + O(1)` | 1 | `log n` | `O(1)` | `O(log n)` |
| `T(n) = 2T(n / 2) + O(n)` | 2 | `log n` | `O(n)` | `O(n log n)` |
| `T(n) = nT(n - 1) + O(1)` | shrinks | `n` | `O(1)` | `O(n!)` |

## Polynomial vs exponential

A polynomial bound has a **fixed exponent** and a variable base:

```text
n, n^2, n^3, n^k
```

An exponential bound has a **fixed base** and a variable exponent:

```text
2^n, 3^n, m^n
```

The recursion tree makes the distinction visible:

- If the depth is `n`, the exponent is `n`, so the bound is exponential.
- If the depth is `log n`, the exponent is `log n`, so the bound is polynomial.
- If the depth is constant, the bound is constant.

The base is usually the branching factor. A large base matters, but the exponent matters more. `2^n` eventually beats `n^100`, even though `100` looks larger than `2`.

## What goes wrong

**Putting the input in the base and the choices in the exponent.** For Coin Change, `O(m^n)` means `m` denominations as the base and amount `n` as the exponent. `O(n^m)` swaps the two.

**Using a coin's value as the base.** The base is the number of choices, not the denomination. A `4`-valued coin does not make the base `4`.

**Using the number of coins in the answer as the exponent.** The exponent is the recursion depth, not the size of the final combination.

**Forgetting the work per node.** `b^d` counts nodes. Merge sort has `n` leaves, but each level also does `O(n)` work, so the total is `O(n log n)`, not `O(n)`.

**Treating `b = 1` as exponential.** A single recursive call is a path; the time is the depth times the work per node. `1^d = 1` hides the `d` nodes along the path.

**Assuming a shrinking branching factor is `b^d`.** If the number of choices changes per level, multiply the choices: `n!` for permutations, not `n^n`.

**Assuming every exponential tree has base `2`.** The base is whatever the branching factor is. Coin Change uses `m`, subsets use `2`, and a three-way split uses `3`.

## To remember

For a recursion tree, write the bound as `b^d`:

- **Base** = branching factor = choices per level.
- **Exponent** = depth = number of levels.

Then multiply by the work done at each node. If the depth is `n`, the result is exponential. If the depth is `log n`, `b^(log n)` is polynomial. If the branching factor shrinks, multiply the choices instead of forcing a constant base.
