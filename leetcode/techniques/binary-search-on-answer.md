# Binary Search on the Answer: Search the Predicate, Not the Array

*When a predicate is monotonic over a candidate range, binary search the values directly. The bounds are values, `mid` is a value, and the feasibility check replaces the array lookup.*

Part of the [`techniques/`](./) collection.

## The idea

A problem asks for the minimum or maximum integer `k` that satisfies a condition. There is no formula for `k`, but a candidate can be tested. The condition is monotonic: for a minimum, if `k` works, every larger value works; if `k` fails, every smaller value fails. The feasible values form a suffix of the range. For a maximum, they form a prefix.

That monotonic shape is all binary search needs. The loop is the same one used on a sorted array, but the bounds are candidate values instead of indices. An index search moves over positions and reads `nums[mid]`; an answer search moves over values and calls `feasible(mid)`. There is no array of candidates to build. In [`26-koko-eating-bananas`](../26-koko-eating-bananas), the implicit array would be `[1, 2, ..., max(piles)]`, but the bounds `1` and `max(piles)` describe it in `O(1)` space.

## A simulation

For `piles = [3, 6, 7, 11]` and `h = 8`, the candidate speeds are 1 through 11:

```text
left  right  mid  test at mid                              feasible?  next
1     11     6    sum(ceil(pile / 6)) = 1+1+2+2 = 6 <= 8   yes        1..5
1     5      3    sum(ceil(pile / 3)) = 1+2+3+4 = 10 <= 8  no         4..5
4     5      4    sum(ceil(pile / 4)) = 1+2+2+3 = 8 <= 8   yes        stop
```

`mid` is the speed 6, then 3, then 4. Each test is a full simulation over `piles`, not a lookup in a sorted array. The loop shape is identical to index-based binary search; only the meaning of the bounds and the test changes.

## The template

For a minimum:

```python
left, right = low, high
best = high  # high must be feasible
while left <= right:
    mid = (left + right) // 2
    if feasible(mid):
        best = mid
        right = mid - 1
    else:
        left = mid + 1
return best
```

The feasible branch records the candidate and moves left; the infeasible branch moves right. The loop ends with `best` holding the last feasible candidate. For a maximum, start `best = low`, move `left = mid + 1` when feasible, and move `right = mid - 1` when not.

`<=` tests the meeting point. With `left < right`, the loop can stop at `left == right` before testing that value. The updates must move past `mid`; `left = mid` or `right = mid` can leave the bounds unchanged and loop forever.

## Bounds, check, and cost

The bounds must contain the answer. For a minimum, `high` must be feasible so `best` has a valid fallback; for a maximum, `low` must be feasible. For Koko, the range is `[1, max(piles)]`. Ship capacity uses `[max(weights), sum(weights)]`, split array uses `[max(nums), sum(nums)]`, and bouquets use `[1, max(bloomDay)]`.

The check is the simulation or greedy pass. For Koko it is `sum(ceil(pile / k)) <= h`; the ceiling is per pile, so a partial hour is a full hour. The check runs in `O(n)`.

The search performs `O(log R)` checks, where `R` is the size of the candidate range. The total is `O(n log R)` time and `O(1)` space. Brute force runs the same check for every candidate, which is `O(n R)`. For Koko, `R = max(piles)`, so the cost is `O(n log M)`.

## What goes wrong

A non-monotonic predicate breaks the premise. Bounds that exclude the answer, or a `best` value that is not feasible, return the wrong fallback. `left < right` skips the last candidate, and `left = mid` or `right = mid` can fail to shrink the range. A check with the wrong rounding, or one that aggregates before rounding instead of rounding per item, moves the boundary. Recording the check's result instead of the candidate is another common mix-up.

## To remember

The range is a pair of values, not an array. Prove the predicate is monotonic, binary search the values with inclusive bounds, and record the best feasible candidate. The cost is the check cost times the logarithm of the range.
