# Binary Search on the Answer: Search the Predicate, Not the Array

*When the answer is an integer in a known range and "is this answer feasible?" is monotonic, binary search the range. Each step runs the feasibility check, so the cost is the check times the logarithm of the range.*

Part of the [`techniques/`](./) collection.

## The shape

A problem asks for the minimum or maximum integer `k` that satisfies a condition. There is no formula for `k`, but a candidate can be tested in linear time. The input may be unsorted; the candidate range is sorted by value. The condition is monotonic: for a minimum, if `k` works, every larger value works, and if `k` fails, every smaller value fails. The feasible candidates form a suffix of the range. For a maximum, the feasible candidates form a prefix, and the answer is the last one.

The pattern applies when the answer is a threshold and the check is a simulation or a greedy pass. The binary search runs over the answer range; the input is only used by the check. That distinction is the whole idea.

## The range is implicit

A conventional binary search searches an array. The bounds are indices, the midpoint is an index, and the comparison reads `nums[mid]`. The array is the search space, and its sorted order is what makes the search valid.

An answer search searches values. The bounds are candidate values, the midpoint is a candidate value, and the test is the feasibility check. There is no array to index. In Koko, the implicit array would be `[1, 2, ..., max(piles)]`, but building it costs `O(M)` memory and `M` can be `10^9`. The two bounds describe the same range in `O(1)` space.

A simulation shows the difference. For `piles = [3, 6, 7, 11]` and `h = 8`, the candidate speeds are 1 through 11:

```text
left  right  mid  test at mid                              feasible?  next
1     11     6    sum(ceil(pile / 6)) = 1+1+2+2 = 6 <= 8   yes        1..5
1     5      3    sum(ceil(pile / 3)) = 1+2+3+4 = 10 <= 8  no         4..5
4     5      4    sum(ceil(pile / 4)) = 1+2+2+3 = 8 <= 8   yes        stop
```

`mid` is the speed 6, then 3, then 4. It is not an index. The test at each step is a full simulation over `piles`, not a lookup in a sorted array. The loop shape is identical to the index version; only the meaning of the bounds and the test changes. The index version moves over positions and reads `nums[mid]`; this version moves over speeds and calls `feasible(mid)`.

The translation is mechanical. The index template tests `nums[mid]` against a target; the value template tests `feasible(mid)` against the budget. The input array is used by the check, not by the search. In Koko, `mid` is a speed, and every pile is divided by it; `mid` never indexes `piles`.

The distinction makes the technique reusable. The candidate domain can be days, capacity, distance, or time. It only needs an order and a monotonic predicate. The predicate is the oracle that replaces the array lookup, and the cost becomes the check cost times the logarithm of the range.

## The monotonic predicate

Koko Eating Bananas is the clean example. The check is `hours(k) = sum(ceil(pile / k))`. A larger speed never increases the hours for any pile, so `hours(k)` is non-increasing. If speed `k` finishes within the limit, every speed above `k` also finishes. If speed `k` is too slow, every speed below `k` is also too slow. The predicate is a step function: false up to some point, true after it. The answer is the first true value.

For a maximum problem, the step function is reversed: true up to some point, false after it. The answer is the last true value. The same template works with the branches swapped.

Monotonicity is a property of the problem, not of the code. Prove it before using the template. A predicate that is true, false, then true again has no single boundary, and binary search returns an arbitrary one of them.

## The template

For a minimum:

```python
def minimum_feasible(low, high, feasible):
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

For a maximum:

```python
def maximum_feasible(low, high, feasible):
    left, right = low, high
    best = low  # low must be feasible
    while left <= right:
        mid = (left + right) // 2
        if feasible(mid):
            best = mid
            left = mid + 1
        else:
            right = mid - 1
    return best
```

The feasible branch records the candidate and moves the bound toward the better side. The infeasible branch moves the bound past the candidate. The loop ends with `left = right + 1`, and `best` holds the last feasible candidate seen.

The `best` initialization is a correctness detail. For a minimum, `high` must be feasible, so it is a valid fallback if no smaller candidate is found. For a maximum, `low` must be feasible. If the bound is not feasible, use a sentinel and handle the "no solution" case explicitly. The initialization rule is written out in [`sentinel-initialization`](./sentinel-initialization.md).

## Choosing the bounds

The range must contain the answer. The lower bound is the smallest candidate the problem allows, and the upper bound is the largest. Tighter bounds reduce the logarithm but do not change the asymptotic cost.

For Koko, the range is `[1, max(piles)]`. Speed 0 makes no progress, and speed `max(piles)` finishes every pile in one hour, which is feasible because `h >= len(piles)`.

For Ship Packages Within D Days, the range is `[max(weights), sum(weights)]`. A ship smaller than the heaviest package can never carry it, and a ship equal to the total can carry everything in one day.

For Split Array Largest Sum, the range is `[max(nums), sum(nums)]`. A subarray must hold the largest element, and one subarray can hold everything.

For Minimum Number of Days to Make m Bouquets, the range is `[1, max(bloomDay)]`. Day 1 is the earliest possible day, and the last bloom day opens every flower.

The lower bound is often the largest item because a capacity below it cannot handle that item. The upper bound is often the sum because one unit can handle everything. Both are statements about what the check can handle.

## The feasibility check

The check is the simulation. It must be correct, and it must be monotonic. It usually returns a boolean, but it can return a cost that the caller compares with a budget.

For Koko, the check sums `ceil(pile / k)` over the piles and compares the total with `h`. The ceiling is per pile: a partial hour is a full hour, and a remainder does not carry to the next pile. The check can stop as soon as the total exceeds `h`.

For Ship Packages, the check walks the weights and starts a new day when the next package would exceed the capacity. The number of days must be at most `D`.

For Split Array, the check walks the numbers and starts a new subarray when the next number would exceed the candidate maximum. The number of subarrays must be at most `k`.

A check that is `O(n)` makes the total `O(n log range)`. A check that sorts or uses a heap adds its own logarithm.

## Why the bounds are inclusive

`left <= right` tests the meeting point. With `left < right`, the loop can stop with `left == right` before testing that value. For Koko with `piles = [7]` and `h = 7`, the correct answer is 1. The strict loop tests 4 and 2, stops at `left == right == 1`, and returns 2. The inclusive loop tests 1 and returns it.

The updates `mid + 1` and `mid - 1` move past the tested candidate. Using `left = mid` or `right = mid` can leave the bounds unchanged when they meet, and the loop never terminates.

## Cost

Binary search performs `O(log R)` checks, where `R` is the candidate range size. With an `O(n)` check, the total is `O(n log R)` time and `O(1)` space. The range is implicit, so no candidate array is built.

Brute force runs the same check for every candidate, which is `O(n R)`. Binary search replaces that linear number of checks with a logarithmic number. For Koko, `R = max(piles)`, so the cost is `O(n log M)`.

## Where it shows up

Koko Eating Bananas in [26-koko-eating-bananas](../26-koko-eating-bananas) searches the eating speed.

Ship Packages Within D Days searches the ship capacity. The check is a greedy day count.

Split Array Largest Sum searches the largest subarray sum. The check is a greedy subarray count.

Minimum Number of Days to Make m Bouquets searches the day. The check counts how many bouquets can be made by that day.

Minimum Time to Complete Trips searches the time. The check sums the trips each bus can complete in that time.

Magnetic Force Between Two Balls is the maximum version: it searches the minimum distance and checks whether `m` balls can be placed with at least that distance.

## What goes wrong

A predicate that is not monotonic breaks the premise. Binary search returns a boundary, but the boundary may not be the answer. Prove the predicate first.

Bounds that exclude the answer make the search return the fallback or a wrong value. Koko with `right = max(piles) - 1` and `h = len(piles)` removes the only feasible speed. The upper bound must be feasible for a minimum, and the lower bound must be feasible for a maximum.

`left < right` skips the meeting point. For Koko with `[7]` and `h = 7`, it returns 2 instead of 1.

`left = mid` or `right = mid` can loop forever when the bounds meet. The updates must move past the tested candidate.

A check with the wrong rounding changes the feasible region. Koko with floor division undercounts the partial hour, so speed 3 appears to fit in 8 hours when it actually takes 10.

A check that carries a remainder across items is a different problem. Koko with `ceil(sum(piles) / k)` lets one pile's leftover hour feed the next pile, so speed 18 appears to fit in 5 hours when it actually takes 8.

Recording the check's cost instead of the candidate is a common mix-up. In Koko, `best = min(best, hours)` tracks hours instead of speed and returns 6 instead of 4.

Initializing `best` to an infeasible value makes it impossible to replace. A minimum tracker starting at 0 stays 0 for positive candidates.

Swapping the minimum and maximum branches returns the last feasible candidate on the wrong side. The branch and the bound move together: a feasible minimum moves `right`, and a feasible maximum moves `left`.

`(left + right) // 2` can overflow in a fixed-width language when both bounds are near the maximum integer. Python integers do not overflow, but the portable form is `left + (right - left) // 2`.

## To remember

Define the candidate range as a pair of values, prove the predicate is monotonic, write the check, and binary search with inclusive bounds. Record the best feasible candidate and move the bound past every tested `mid`. The cost is the check cost times the logarithm of the range. No array of candidates is built; the answer range is sorted by value even when the input is not.
