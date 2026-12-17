# Recursion Tree Complexity: Count the Leaves, Then the Work per Leaf

*Count the paths in a recursion tree by multiplying the choices at each level: fixed branching gives `b^d`, while shrinking branching gives `n!` for permutations. Then add the recursion-tree work and the copy/output work at each leaf.*

Part of the [`techniques/`](./) collection.

## The fixed-branching rule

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

This is the quick estimate when every level has the same branching factor: **count the choices per level, count the levels, and put the levels in the exponent.** When the branching factor shrinks, multiply the per-level choices instead; the next section covers both patterns.

## Two leaf-counting patterns

Not every tree has the same branching factor at every level.

1. **Fixed branching:** every level makes `b` choices. The number of leaves is `b^d`. In Subsets, each of the `n` elements has two choices, so the leaves are `2^n`.
2. **Shrinking branching:** the choices per level change. Multiply them: `c0 * c1 * ... * c(d-1)`. In Permutations, the first position has `n` choices, the next has `n - 1`, and so on down to `1`, so the leaves are `n * (n - 1) * ... * 1 = n!`. It is not `n^n`; `n^n` pretends every value is still available at every level.

Once the leaves are counted, separate the two costs:

```text
total time = work in the recursion tree + (leaves * work per leaf)
```

- **Tree work:** count each recursive call and edge once. Shared prefixes are not walked again for every leaf.
- **Leaf work:** if every leaf copies a path of length `n` into the answer, that costs `n` per leaf. Subsets has `n * 2^n` copy work; Permutations has `n * n!` copy work. This is also the output size.

## How to find `b` and `d`

1. **Count the recursive calls in one invocation.** If one call makes two calls, `b = 2`. If it loops over `m` coins and recurses once per coin, `b = m` (at most). If the branching factor shrinks each level, use the product of the choices instead of forcing one `b`.
2. **Measure how much the input shrinks per call.** If the remaining amount drops by at least `1`, the depth is at most `n`. If the input halves, the depth is `log n`.
3. **Put the depth in the exponent.** A depth of `n` gives `b^n`. A depth of `n/2` gives `b^(n/2)`. A depth of `log n` gives `b^(log n)`, which is polynomial, not exponential.
4. **Multiply by the work per node.** If every node scans the whole input, the node count alone is not the answer. Then add per-leaf copy/output work if leaves record paths.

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

The tree work is `O(2^n)`, but each of the `2^n` leaves records a path containing at most `n` values. Copying all of them costs `O(n * 2^n)` (the exact total is `n * 2^(n - 1)` because each element appears in half the subsets). The total time and output space are therefore `O(n * 2^n)`, not just `O(2^n)`.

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

The recursion tree has `n!` leaves. Copying each complete permutation of length `n` costs `O(n)` per leaf, so the copy/output work is `O(n * n!)`. The implemented loop also scans all `n` values at each internal node; the tree has `O(n!)` nodes, so that scan is also `O(n * n!)`. Total time is `O(n * n!)`, output space is `O(n * n!)`, and auxiliary space is `O(n)` for the stack, path, and selected set.

Count the leaves by multiplying the choices per level; do not count the shared prefix steps once for every leaf. Then add the per-leaf copy work.

## A reference table

| Recurrence | Base `b` | Depth `d` | Work per node | Time |
| --- | ---: | ---: | ---: | --- |
| `T(n) = 2T(n - 1) + O(1)` | 2 | `n` | `O(1)` | `O(2^n)` |
| `T(n) = mT(n - 1) + O(1)` | `m` | `n` | `O(1)` | `O(m^n)` |
| `T(n) = T(n - 1) + T(n - 2) + O(1)` | 2 | `n` | `O(1)` | `O(2^n)` upper bound |
| `T(n) = T(n / 2) + O(1)` | 1 | `log n` | `O(1)` | `O(log n)` |
| `T(n) = 2T(n / 2) + O(n)` | 2 | `log n` | `O(n)` | `O(n log n)` |
| `T(n) = nT(n - 1) + O(1)` | shrinks | `n` | `O(1)` | `O(n!)` |

The table counts tree work when each node does `O(1)` work. If each leaf copies an `n`-element path into the output, add `leaves * n`:

- Subsets: `O(2^n)` tree work plus `O(n * 2^n)` copying = `O(n * 2^n)`.
- Permutations: `O(n!)` tree work plus `O(n * n!)` copying = `O(n * n!)`. The implementation above also scans `n` candidates per internal node, which already contributes `O(n * n!)`.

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

**Forgetting the copy/output work at the leaves.** A tree node count is not the full running time when every leaf copies a path into the answer. Subsets has `2^n` leaves and copies up to `n` per leaf, giving `O(n * 2^n)`; Permutations has `n!` leaves and copies `n` per leaf, giving `O(n * n!)`.

**Multiplying the leaf count by the path length for traversal.** Shared prefixes are walked once. Leaves times depth is relevant to per-leaf copying, not to the number of traversal steps. The traversal cost is the number of internal nodes plus edges.

**Assuming every exponential tree has base `2`.** The base is whatever the branching factor is. Coin Change uses `m`, subsets use `2`, and a three-way split uses `3`.

## To remember

Count the leaves first:

- **Fixed branching:** `b` choices at each of `d` levels gives `b^d` leaves. Subsets gives `2^n`.
- **Shrinking branching:** multiply the choices per level. Permutations gives `n * (n - 1) * ... * 1 = n!`, not `n^n`.

Then add the costs:

```text
total time = recursion-tree work + (leaves * output work per leaf)
```

Do not multiply leaves by depth for the traversal; shared prefixes are walked once. Multiply leaves by the copy length for output work: Subsets gives `O(n * 2^n)`, and Permutations gives `O(n * n!)`.
