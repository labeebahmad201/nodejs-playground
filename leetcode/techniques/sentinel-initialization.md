# Sentinel Initialization: Give the Best So Far a Starting Value

*A minimum tracker starts above every candidate, and a maximum tracker starts below every candidate. A value inside the range can never be replaced.*

Part of the [`techniques/`](./) collection.

## The rule

A sentinel is a placeholder value that marks the state before any real candidate has been seen. It is not data from the input; it is a starting value chosen so the first candidate can replace it. Sentinel initialization is the choice of that starting value.

A running minimum keeps a `best` variable and replaces it whenever a smaller candidate appears. Its sentinel has to be larger than every candidate, so the first real candidate can replace it. A running maximum is the mirror: its sentinel has to be smaller than every candidate.

The standard sentinels are `float("inf")` for a minimum and `float("-inf")` for a maximum. A known bound from the problem works just as well and often better: it keeps the variable an integer, and it is a meaningful fallback if no candidate is found. In Koko Eating Bananas, the minimum speed starts at `max(piles)`, a speed that is known to be feasible.

## The Koko example

The binary search records the smallest feasible speed in `minimumSpeed`. The largest pile is a valid starting value because eating at that speed finishes every pile in one hour, and the problem guarantees `h >= len(piles)`. Every feasible candidate is at most that value, so `min` can replace it.

Starting at 0 is the classic mistake. Zero is the smallest non-negative value, so `min(0, 4)` is 0 and no positive candidate can ever lower it. The function returns 0, which is not a valid eating speed. The initial value has to be a value the first real candidate can beat.

The same mistake appears when maximizing. A maximum tracker that starts at 0 cannot be replaced by a negative candidate, because every negative value is smaller than 0. The maximum of a list of negative numbers would be reported as 0.

## The identity values

`float("inf")` is larger than every finite number, and `float("-inf")` is smaller than every finite number. They are the identities for `min` and `max` over an unbounded numeric range. Python's `math.inf` is the same value.

Infinity has two costs. It is a float, so a result that is never replaced is a float rather than an int. And it hides the empty case: a loop over no candidates returns infinity, which is rarely a useful answer. A known bound avoids both problems when the problem provides one.

`None` is the general sentinel for values that have no numeric identity. The update checks it explicitly:

```python
best = None
for value in candidates:
    if best is None or value < best:
        best = value
```

The `is None` check has to come first. Comparing a value with `None` raises `TypeError`, and the short-circuit is what makes the pattern work for any orderable type.

The first element is another option:

```python
best = items[0]
for value in items[1:]:
    if value < best:
        best = value
```

This is correct for a non-empty sequence and avoids a sentinel entirely. It fails on an empty sequence with `IndexError`, and it needs indexing or a `next` call on an iterator. The sentinel form handles a stream without knowing whether it is empty.

## Empty input

`min([])` and `max([])` raise `ValueError`. A sentinel loop returns `inf` or `-inf`, which may look like a valid number. Decide what the empty case means before choosing the initialization. In a problem with a guaranteed non-empty input, the distinction does not matter; in a library function, it does.

## When the bound is not feasible

A known bound is only a valid fallback if it is actually feasible. For a minimum, starting at `high` assumes `high` satisfies the condition. If `high` is infeasible and no smaller candidate is found, the function returns an infeasible value.

The Koko bound is valid because the constraints guarantee `h >= len(piles)`. If that guarantee were removed, `max(piles)` could be infeasible, and the default would be wrong. The code would need a separate "no solution" path.

## Cost

The initialization is `O(1)` time and `O(1)` space. The choice affects correctness, not complexity. A sentinel comparison is one branch per candidate, which is the same order as the scan itself.

## Where it shows up

A running minimum or maximum is the direct form: best price so far, smallest value seen, largest value seen.

Dijkstra's algorithm initializes every tentative distance to infinity, then replaces it with the first real path. A distance that stays infinite is the signal that the node is unreachable.

Dynamic programming initializes a minimum-cost table to infinity and a maximum-value table to negative infinity. The first transition replaces the sentinel; an unreachable state keeps it.

Binary search on the answer initializes `best` to a known feasible bound, as in Koko. The bound is both the fallback and the proof that a solution exists.

## What goes wrong

`best = 0` for a minimum of positive values returns 0. Every positive candidate is larger, so the update never fires.

`best = 0` for a maximum of negative values returns 0. Every negative candidate is smaller, so the update never fires.

`best = float("-inf")` for a minimum is the infinity version of the same bug. Every finite candidate is larger, so the update never fires and the function returns negative infinity. The sentinel has to be on the correct side of the range.

`best = float("inf")` returned when no candidate exists gives the caller infinity. That may be a valid "unreachable" signal, but it is rarely a valid answer without a check.

`best = items[0]` on an empty sequence raises `IndexError`.

`best = None` without the `is None` guard raises `TypeError` on the first comparison.

Tracking the wrong quantity defeats the sentinel. In Koko, `best = min(best, hours)` tracks hours instead of speed; the initialization is fine, but the value being minimized is not the answer.

## To remember

The initial best is a value the first candidate can replace. Use `float("inf")` or a known upper bound for a minimum, `float("-inf")` or a known lower bound for a maximum, the first element for a non-empty sequence, or `None` with an explicit guard. A value inside the candidate range is a bug unless it is a valid fallback.
