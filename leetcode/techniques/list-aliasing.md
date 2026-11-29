# List Multiplication and Aliasing

*`[x] * n` creates `n` references to one object. That is safe when the object is immutable and a trap when it is mutable, because every slot then points at the same value.*

Part of the [`techniques/`](./) collection.

## What multiplication copies

`[x] * n` evaluates `x` once and repeats the reference `n` times. The new list has `n` slots, and every slot points at the same object. The operation copies the reference, not the object.

For an immutable object such as an integer, a string, a tuple, or `None`, the shared reference is harmless. No operation can change the object in place, so the only way to change a slot is to rebind it: `values[i] = 7` makes that slot point at a different integer and leaves the other slots pointing at the original. The result behaves like `n` independent values.

For a mutable object such as a list, a dict, a set, or a bytearray, the shared reference is visible. `grid[0].append(1)` mutates the one object that every slot points at, so every row changes. Reassigning the slot itself, `grid[0] = [1]`, would rebind only that slot; the trap is the in-place mutation.

## The two-dimensional trap

The classic form is a grid:

```python
grid = [[0] * 3] * 2
grid[0][0] = 1
print(grid)   # [[1, 0, 0], [1, 0, 0]]
```

The inner `[0] * 3` creates one list. The outer `* 2` repeats a reference to that list, so `grid[0]` and `grid[1]` are the same object. `grid[0][0] = 1` mutates the shared row, and both rows show the change. `grid[0] is grid[1]` is `True`.

The fix builds a fresh inner list per row:

```python
grid = [[0] * 3 for _ in range(2)]
grid[0][0] = 1
print(grid)   # [[1, 0, 0], [0, 0, 0]]
```

The comprehension runs `[0] * 3` once for each row, so each row is a separate list. `grid[0] is grid[1]` is `False`.

The same shape appears with adjacency lists, `[[]] * n`, and with dictionaries or sets, `[{}] * n` and `[set()] * n`. Appending to one adjacency list appends to all of them. The fix is always a comprehension that constructs the mutable element inside the loop: `[[] for _ in range(n)]`.

`dict.fromkeys(keys, [])` has the same problem: the default value is evaluated once, and every key points at the same list. Use a comprehension, `{key: [] for key in keys}`, when the value is mutable.

## When multiplication is safe

Multiplication is safe when the element is immutable, or when the code rebinds slots instead of mutating the objects. `[0] * n`, `[None] * n`, `[""] * n`, and `[()] * n` are the common safe forms. They allocate one object and `n` references, and every later assignment replaces a reference rather than changing the shared object.

The distinction is about mutation, not about the type name. A tuple that contains a list is immutable at the top level but still shares the inner list, so repeating that tuple repeats the same inner list. A custom object is safe only if its methods never change its state.

## Aliasing two names

Multiplication is one way to share an object; assignment is another. `result = suffixProduct` makes both names point at the same list. Writing through either name is visible through the other.

In the Product of Array Except Self forward pass, `result = suffixProduct` happens to produce the right answer because index `i` is read and then written at the same position, and no later index reads that position again. The suffix array is destroyed in the process, and the code is one loop reordering away from reading a value it has already overwritten. A separate `result = [0] * n`, or the output-only version that folds the suffix into a scalar, keeps the roles distinct.

## Cost and alternatives

`[x] * n` is `O(n)` time and allocates one object plus a list of `n` references. A comprehension is also `O(n)` time and allocates `n` objects when the element is mutable. The comprehension is the right default when each slot needs its own object.

`copy.copy` is shallow: it creates a new outer list, but the inner objects are still shared. `copy.deepcopy` recursively copies the inner objects, which fixes the aliasing but costs time proportional to the whole structure. For a grid of zeros, the comprehension is simpler and faster than either.

## Where it shows up

Dynamic-programming tables are the most common case. `dp = [[0] * (n + 1)] * (m + 1)` makes every row the same list, so `dp[i][j] = ...` writes to all rows. Use `[[0] * (n + 1) for _ in range(m + 1)]`.

Adjacency lists for a graph are the second: `graph = [[]] * n` gives every node the same neighbor list. Use `[[] for _ in range(n)]`.

Memo tables keyed by a pair, buckets in a bucket sort, and matrices of distances all have the same shape. The question to ask is whether the code mutates the element after the list is built. If it does, the element needs to be constructed per slot.

## What goes wrong

`[[0] * n] * n` shares one row. For a 2-by-3 grid, `grid[0][0] = 1` produces `[[1, 0, 0], [1, 0, 0]]`.

`[[]] * n` shares one list. Appending to `graph[0]` appends to every node's neighbor list.

`dict.fromkeys(keys, [])` shares one default list across every key.

`[0] * n` is safe for integers, but the same syntax with a mutable element, such as `[[]] * n`, is the trap. The type of the repeated value decides.

`result = suffixProduct` aliases two roles. It can pass the tests and still be fragile, because the correctness depends on the read and write order.

`copy.copy(grid)` copies the outer list but shares the rows, so mutating `copy[0][0]` still changes the original.

## To remember

`[x] * n` repeats a reference. Use it for immutable values and for slots that are only rebound. Use a comprehension when each slot needs its own mutable object: `[[0] * n for _ in range(n)]`, `[[] for _ in range(n)]`, `{key: [] for key in keys}`. The test is whether the code mutates the element in place; if it does, the reference cannot be shared.
