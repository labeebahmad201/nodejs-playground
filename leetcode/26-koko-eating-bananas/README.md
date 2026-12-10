# Koko Eating Bananas

*The answer is a speed. The speeds that finish in time form a suffix of the range, so binary search the speed range instead of trying every speed.*

Part of the [`leetcode/`](../) section.

## The problem

> Koko loves to eat bananas. There are `n` piles of bananas, the `i`th pile has `piles[i]` bananas. The guards have gone and will come back in `h` hours.
>
> Koko can decide her bananas-per-hour eating speed of `k`. Each hour, she chooses some pile of bananas and eats `k` bananas from that pile. If the pile has less than `k` bananas, she eats all of them instead and will not eat any more bananas during this hour.
>
> Koko likes to eat slowly but still wants to finish eating all the bananas before the guards return.
>
> Return the **minimum** integer `k` such that she can eat all the bananas **within** `h` hours.

```text
Example 1
Input: piles = [3,6,7,11], h = 8
Output: 4
Explanation: At a speed of 4 bananas per hour, Koko takes 1, 2, 2, and 3 hours to finish the respective piles, totaling 8 hours.

Example 2
Input: piles = [30,11,23,4,20], h = 5
Output: 30
Explanation: Koko must finish each pile in exactly 1 hour, so her minimum eating speed must be 30 bananas per hour.

Example 3
Input: piles = [30,11,23,4,20], h = 6
Output: 23
Explanation: At a speed of 23 bananas per hour, Koko takes 2 hours for the first pile and 1 hour for each remaining pile, totaling 6 hours.
```

The constraints are `1 <= piles.length <= 10^4`, `piles.length <= h <= 10^9`, and `1 <= piles[i] <= 10^9`.

## The solution

The answer is the smallest eating speed that finishes every pile within `h` hours. There is no formula for that speed. What we can do is pick a speed and simulate the eating: for each pile, divide its bananas by the speed and round up, then add the hours. The total is the simulated hours for that speed. A speed is feasible when its simulated hours are at most `h`.

The feasible speeds have a useful one-way shape. If a speed finishes in time, every faster speed also finishes in time, because eating faster never adds hours to a pile. If a speed is too slow, every slower speed is also too slow. That one-way property is called monotonicity. It means the feasible speeds form one unbroken block at the top of the range: once a speed works, every faster speed works too. A boundary like that can be found with binary search, so we do not have to test every speed from 1 to the largest pile.

The code below searches the speed values directly. The next sections define the candidate range and the feasibility check, then show the monotonic shape with a concrete sequence.

```python
import math

class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:
        maxPileSize = max(piles)

        left = 1
        right = maxPileSize
        # Start at a known feasible speed so a smaller one can replace it.
        minimumSpeed = maxPileSize

        # <= so the last remaining speed is tested instead of skipped.
        while left <= right:
            # mid is a speed, not an index.
            mid = (left + right) // 2

            timeElapsed = 0
            for pileSize in piles:
                # A partial hour still costs a full hour.
                timeElapsed += math.ceil(pileSize / mid)

            if timeElapsed <= h:
                # Common mistake: min(minimumSpeed, timeElapsed) records hours.
                # The answer is the speed, mid, not timeElapsed.
                minimumSpeed = min(minimumSpeed, mid)
                right = mid - 1
            else:
                # Too slow; every smaller speed is also too slow.
                left = mid + 1

        return minimumSpeed
```

`mid` is a candidate speed drawn from the range; there is no array of speeds to index. The simulation sums the hours for every pile at that speed. A feasible speed records itself and moves the right bound left to look for something smaller. An infeasible speed moves the left bound right because every smaller speed is also infeasible.

`minimumSpeed` starts at `maxPileSize`, a speed that is always feasible under the constraints: at that speed every pile takes one hour, and `h >= len(piles)`. The binary search replaces it with a smaller feasible speed, and the final value is the minimum.

## The candidate range

The candidate range is the integers from 1 to the largest pile. Speed 0 makes no progress, so 1 is the lower bound. The largest pile is the upper bound because Koko eats from one pile per hour: at a speed equal to the largest pile, every pile takes exactly one hour, and a faster speed cannot reduce the total below one hour per pile. Speeds above the largest pile produce the same total hours as the largest pile, so they add nothing to the search.

The upper bound is feasible because the problem guarantees `h >= len(piles)`. If `h` were smaller than the number of piles, no speed could finish, since every pile needs at least one hour. The constraints exclude that case.

## Searching values instead of indices

A conventional binary search searches an array. `left` and `right` are indices, `mid` is an index, and `nums[mid]` is the value being tested. The array has to exist because the algorithm needs to look up the value at an index.

This search has no array of speeds. The candidate range is the integers from 1 to the largest pile, but we never build that list. `left`, `right`, and `mid` are speeds, not indices. The test at `mid` is not `speeds[mid] == target`; it is the feasibility check on the speed `mid`. The range is implicit: the two bounds describe every candidate, and the midpoint is computed directly from them.

The implicit range matters because the largest pile can be `10^9`. A list of every speed would cost `O(M)` memory and time to build, and the search would gain nothing from it. The bounds cost `O(1)` space, and the binary search visits `O(log M)` speeds. The array was never the point; the order and the predicate are.

The translation from the index template is mechanical. An index-based lower-bound search looks like this:

```python
left, right = 0, len(nums) - 1
while left <= right:
    mid = (left + right) // 2
    if nums[mid] < target:
        left = mid + 1
    else:
        right = mid - 1
```

The loop leaves `left` at the first index whose value is at least `target`. The value-based search replaces the array lookup and the comparison with the feasibility check:

```python
left, right = 1, max(piles)
while left <= right:
    mid = (left + right) // 2
    if feasible(mid):
        right = mid - 1
    else:
        left = mid + 1
```

The loop leaves `left` at the first feasible speed. `mid` is a speed in both the bounds arithmetic and the check. The `piles` array is not the search space; it is the input to `feasible`. That is why `mid` does not index `piles`: every pile is tested against the same speed.

The same translation works for any monotonic answer range: days, ship capacity, distance, or time. The range is a pair of values, the midpoint is a value, and the predicate is the comparison. The search space is ordered by value even when the input is not sorted.

## The feasibility check

The feasibility check is the simulation: it computes the simulated hours for one candidate speed and asks whether they fit in `h`. For a candidate speed `k`, a pile of `p` bananas takes `ceil(p / k)` hours. The ceiling is the whole point: the last hour is partially used, and Koko cannot move to another pile until the next hour. A pile of 7 at speed 4 takes two hours, not 1.75. The partial hour counts as a full hour.

The ceiling is per pile. A remainder from one pile does not carry into the next; the unused part of the hour is lost, and the next pile starts in the next hour. This is the detail that separates the correct simulation from a global division. For `piles = [30, 11, 23, 4, 20]` and `h = 5`, the total is 88 and `ceil(88 / 5) = 18`, but speed 18 needs `2 + 1 + 2 + 1 + 2 = 8` hours because each pile rounds up separately. The answer is 30, not 18.

The code uses `math.ceil(pileSize / mid)`. The integer form gives the same result without a float or an import:

```python
timeElapsed += (pileSize + mid - 1) // mid
```

The integer form is the better default in a submitted solution. It is exact for every integer size, and it removes the `math` dependency. The float form is correct for the stated limit of `10^9`, which is far below the `2^53` precision of a double, but the integer form has no precision question at all.

The simulation can stop early once the total exceeds `h`:

```python
for pileSize in piles:
    timeElapsed += (pileSize + mid - 1) // mid
    if timeElapsed > h:
        break
```

The early exit changes the constant factor, not the worst-case complexity.

## What monotonic means

A quantity is monotonic when it moves in one direction as its input moves in one direction. Here the input is the eating speed and the quantity is the simulated hours. For `piles = [3, 6, 7, 11]` and `h = 8`, the hours at each speed from 1 to 11 are:

```text
speed:      1   2   3   4   5   6   7   8   9  10  11
hours:     27  15  10   8   8   6   5   5   5   5   4
feasible?  no  no  no yes yes yes yes yes yes yes yes
```

The hours never go up as the speed goes up. Speed 1 takes 27 hours, speed 2 takes 15, and the count keeps falling until it reaches 4 at speed 11. The feasible speeds are 4 through 11, one unbroken block at the top of the range, which is called a suffix. The infeasible speeds are 1 through 3, one unbroken block at the bottom, which is called a prefix. There is no speed that works and then a faster speed that fails, and no speed that fails and then a slower speed that works. That one-way behavior is the monotonic property.

The feasibility predicate is monotonic for the same reason: once it becomes true at a speed, it stays true at every faster speed. The property follows from the per-pile ceiling. A faster speed eats at least as many bananas from a pile in each hour, so it can never need more hours for that pile. The total is a sum of per-pile hours, and a sum of terms that never increase is itself non-increasing. The argument holds for every input, not just this example.

## Why binary search works

Because the feasible speeds form a suffix, binary search can find the first one. Each test discards one side of the range: a feasible `mid` discards the larger speeds, and an infeasible `mid` discards the smaller speeds. The answer is the first feasible speed.

The alternative is to walk the candidate range `[1, max(piles)]` linearly: test speed 1, then 2, then 3, and so on until the first feasible speed. If the range contains `R` values, that is up to `R` feasibility checks. Binary search uses the same check but removes about half of the remaining candidates after each probe. Starting with `R` candidates, about `R/2` remain after the first check, `R/4` after the second, and `R/2^t` after `t` checks, so the boundary is found in `O(log R)` checks. For `max(piles) = 10^9`, that is about 30 checks instead of up to a billion. In the trace below, `[1, 11]` becomes `[1, 5]`, then `[4, 5]`, then stops.

The halving is safe only because the predicate is monotonic. A feasible `mid` means the answer is at `mid` or to its left, so the larger half cannot contain a smaller feasible speed. An infeasible `mid` means every smaller speed is also infeasible, so the smaller half cannot contain the answer. Each probe eliminates one side; the feasibility check itself still runs over all piles.

The loop uses `left <= right` so the final meeting point is tested. With `left < right`, the loop can stop with `left == right` before testing that value. For `piles = [7]` and `h = 7`, the correct answer is 1. The strict loop tests 4 and 2, then stops at `left == right == 1` without testing 1, and returns 2. The inclusive loop tests 1 and returns it.

## A trace

For `piles = [3, 6, 7, 11]` and `h = 8`, the range is `[1, 11]`.

```text
left  right  mid  hours at mid          feasible?  action
1     11     6    1 + 1 + 2 + 2 = 6    yes        best = 6, right = 5
1     5      3    1 + 2 + 3 + 4 = 10   no         left = 4
4     5      4    1 + 2 + 2 + 3 = 8    yes        best = 4, right = 3
4     3      -    -                     -          stop
```

The answer is 4. Speed 3 needs 10 hours, which is over the limit; speed 4 needs exactly 8, which is allowed. The `<=` comparison matters here: a strict `< h` rejects speed 4 and returns 6.

The individual ceilings at speed 4 are `ceil(3/4) = 1`, `ceil(6/4) = 2`, `ceil(7/4) = 2`, and `ceil(11/4) = 3`. The last pile takes three hours because 11 bananas at 4 per hour is two full hours and a third hour for the remaining 3.

## Cost

The binary search checks `O(log M)` speeds, where `M = max(piles)`. Each check scans all `n` piles, so the time is `O(n log M)`. The space is `O(1)`: the bounds are two integers, and the speed range is implicit.

The brute force checks every speed from 1 to `M`, which is `O(n M)`. Binary search turns that linear scan into a logarithmic one. Early exit can shorten a check, but the worst case stays `O(n log M)`.

## Alternatives

The linear scan is the brute-force baseline: for `k` from 1 to `max(piles)`, simulate and return the first feasible `k`. It is `O(n M)` time and `O(1)` space. It is useful as a reference and for very small inputs, and it makes the monotonicity visible.

The total number of bananas gives a valid lower bound. If the sum is `S`, then at speed `k` the total hours are at least `ceil(S / k)`, so finishing within `h` requires `k >= ceil(S / h)`. For `[3, 6, 7, 11]` and `h = 8`, that bound is `ceil(27 / 8) = 4`, which is exactly the answer. For `[30, 11, 23, 4, 20]` and `h = 5`, the bound is 18 while the answer is 30, so the bound is valid but not tight. It can tighten the left edge of the range, but it does not change the asymptotic cost.

The upper bound does not need to be `sum(piles)`. The largest pile is tighter and gives a smaller logarithm, and both bounds are valid. The largest pile is also the more meaningful choice: it is the speed at which every pile takes one hour.

## Edge cases

For one pile, `h = piles[0]` gives speed 1, and `h = 1` gives speed `piles[0]`.

When `h = len(piles)`, the answer is `max(piles)`. Every pile must take exactly one hour; a slower speed makes at least one pile take two hours, which exceeds the limit.

When `h >= sum(piles)`, the answer is 1. One banana per hour finishes in `sum(piles)` hours, which is within the limit, and 1 is the smallest positive speed.

All piles equal still goes through the same check. The per-pile ceiling means the total is not simply `ceil(total / h)`; for example, two piles of 7 with `h = 3` need speed 7, while `ceil(14 / 3) = 5`.

Large piles are safe with the integer ceiling. The float form is also safe at the stated limit of `10^9`, but the integer form avoids the question entirely.

The case `h < len(piles)` has no solution, because each pile needs at least one hour. The problem guarantees `h >= len(piles)`, so the code does not handle it. If that guarantee were removed, the default `maxPileSize` would be returned even though it is infeasible.

## What goes wrong

Recording `timeElapsed` instead of `mid` in `minimumSpeed` tracks the hours, not the speed. For `[3, 6, 7, 11]` and `h = 8`, the first feasible speed is 6 with 6 hours, so `minimumSpeed` becomes 6; speed 4 takes 8 hours, so `min(6, 8)` stays 6. The function returns 6 instead of 4.

Initializing `minimumSpeed = 0` makes every `min(0, mid)` return 0, so the function returns 0, which is not a valid speed. The initial value must be something a real candidate can replace.

Using `< h` instead of `<= h` rejects a speed that uses exactly the available hours. For the same input, speed 4 takes exactly 8 hours, so the strict comparison rejects it and the function returns 6.

Using floor division, `pileSize // mid`, undercounts the partial hour. For `[3, 6, 7, 11]` and `h = 8`, speed 3 appears to take `1 + 2 + 2 + 3 = 8` hours and is accepted, so the function returns 3, while the true time at speed 3 is 10 hours. The answer is 4. Rounding with `math.floor` or `round` has the same effect. See [using floor division when you need to round up](../common-mistakes.md#using-floor-division-when-you-need-to-round-up).

Using the global ceiling `ceil(sum(piles) / mid)` instead of the sum of per-pile ceilings lets the remainder from one pile carry into the next. For `[30, 11, 23, 4, 20]` and `h = 5`, speed 18 looks like 5 hours globally but takes 8 hours across the piles, so the function returns 18 instead of 30.

Using `while left < right` skips the meeting point. For `[7]` and `h = 7`, the loop tests 4 and 2 and stops at `left == right == 1` without testing 1, returning 2 instead of 1. The inclusive loop is the safe form.

Setting `right = max(piles) - 1` removes the only feasible speed when `h = len(piles)`. Starting `minimumSpeed` at `maxPileSize` can hide the bug by returning the default, which is the right answer for that case; starting it at 0 exposes the failure as a return of 0.

Treating `mid` as an index into `piles` is the wrong mental model. `piles` is not sorted and is not the search space. For `[3, 6, 7, 11]`, `mid` is a speed, and it is used in every `ceil(pile / mid)`. Indexing `piles[mid]` reads an arbitrary pile and has nothing to do with the candidate speed.

Building the list of speeds is unnecessary and can be impossible. With `max(piles) = 10^9`, the list has a billion entries. The bounds `left` and `right` already describe the range; the midpoint is computed, not looked up.

Using `left = mid` or `right = mid` in the update can leave the bounds unchanged when they meet, so the loop never terminates. The updates must move past the tested candidate with `mid + 1` and `mid - 1`.

## To remember

The answer is a speed. The feasible speeds form a suffix of `[1, max(piles)]` because a faster speed never takes more hours. Binary-search that range, simulate `sum(ceil(pile / k))` at each candidate, record the smallest feasible speed, and keep the bounds inclusive. Each probe discards one side of the candidate range, so the number of checks is logarithmic in the range size. The search runs on the speed values directly: `left`, `right`, and `mid` are speeds, and no array of speeds is built. The cost is `O(n log M)` time and `O(1)` space. The ceiling is per pile, and a partial hour is a full hour.

The mechanism is written out once in [`techniques/binary-search-on-answer.md`](../techniques/binary-search-on-answer.md), together with the ship-packages and split-array variants. The initialization rule is in [`techniques/sentinel-initialization.md`](../techniques/sentinel-initialization.md).
