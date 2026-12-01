# Koko Eating Bananas

*The answer is a speed. The speeds that finish in time form a suffix of the range, so binary search the speed range instead of trying every speed.*

Part of the [`leetcode/`](../) section.

## The solution

The answer is the smallest speed whose simulated hours fit in `h`. The simulation is monotonic in the speed, so the candidate range can be binary-searched. There is no formula for the speed itself; the feasibility check is the only way to test a candidate.

```python
import math

class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:
        maxPileSize = max(piles)

        left = 1
        right = maxPileSize
        minimumSpeed = maxPileSize

        while left <= right:
            mid = (left + right) // 2

            timeElapsed = 0
            for pileSize in piles:
                timeElapsed += math.ceil(pileSize / mid)

            if timeElapsed <= h:
                minimumSpeed = min(minimumSpeed, mid)
                right = mid - 1
            else:
                left = mid + 1

        return minimumSpeed
```

`mid` is a candidate speed drawn from the range; there is no array of speeds to index. The simulation sums the hours for every pile at that speed. A feasible speed records itself and moves the right bound left to look for something smaller. An infeasible speed moves the left bound right because every smaller speed is also infeasible.

`minimumSpeed` starts at `maxPileSize`, a speed that is always feasible under the constraints: at that speed every pile takes one hour, and `h >= len(piles)`. The binary search replaces it with a smaller feasible speed, and the final value is the minimum.

## The search space

The candidate speeds are the integers from 1 to the largest pile. Speed 0 makes no progress, so 1 is the lower bound. The largest pile is the upper bound because Koko eats from one pile per hour: at a speed equal to the largest pile, every pile takes exactly one hour, and a faster speed cannot reduce the total below one hour per pile. Speeds above the largest pile produce the same total hours as the largest pile, so they add nothing to the search.

The upper bound is feasible because the problem guarantees `h >= len(piles)`. If `h` were smaller than the number of piles, no speed could finish, since every pile needs at least one hour. The constraints exclude that case.

The range is sorted by value, but the binary search does not use an array of speeds. It uses the monotonic feasibility predicate on the integer range. That is the difference between binary searching a sorted array and binary searching an answer.

## The feasibility check

For a candidate speed `k`, a pile of `p` bananas takes `ceil(p / k)` hours. The ceiling is the whole point: the last hour is partially used, and Koko cannot move to another pile until the next hour. A pile of 7 at speed 4 takes two hours, not 1.75. The partial hour counts as a full hour.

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

## Why binary search works

The predicate "speed `k` finishes within `h` hours" is monotonic. If `k` is feasible, every speed larger than `k` is also feasible, because a larger speed takes no more hours for any pile. If `k` is infeasible, every speed smaller than `k` is also infeasible, because a smaller speed takes at least as many hours. The feasible speeds form a suffix of the range, and the infeasible speeds form a prefix.

A monotonic predicate is exactly what binary search needs. Each test discards one side of the range: a feasible `mid` discards the larger speeds, and an infeasible `mid` discards the smaller speeds. The answer is the first feasible speed.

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

Let `n` be the number of piles and `M` the largest pile. The binary search performs `O(log M)` iterations because the range has `M` values and each iteration halves it. Each iteration simulates all `n` piles, so the time is `O(n log M)`. The extra space is `O(1)`.

The brute-force version tries every speed from 1 to `M` and simulates each one, which is `O(n M)`. For `n = 10^4` and `M = 10^9`, the brute force is far too slow, while the binary search performs about 30 simulations of 10,000 piles each. The logarithm is base 2: `log2(10^9)` is about 30.

The early exit can make a simulation stop before reading every pile, especially for small speeds that exceed `h` quickly. The worst case remains `O(n log M)`.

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

Using floor division, `pileSize // mid`, undercounts the partial hour. For `[3, 6, 7, 11]` and `h = 8`, speed 3 appears to take `1 + 2 + 2 + 3 = 8` hours and is accepted, so the function returns 3, while the true time at speed 3 is 10 hours. The answer is 4. Rounding with `math.floor` or `round` has the same effect.

Using the global ceiling `ceil(sum(piles) / mid)` instead of the sum of per-pile ceilings lets the remainder from one pile carry into the next. For `[30, 11, 23, 4, 20]` and `h = 5`, speed 18 looks like 5 hours globally but takes 8 hours across the piles, so the function returns 18 instead of 30.

Using `while left < right` skips the meeting point. For `[7]` and `h = 7`, the loop tests 4 and 2 and stops at `left == right == 1` without testing 1, returning 2 instead of 1. The inclusive loop is the safe form.

Setting `right = max(piles) - 1` removes the only feasible speed when `h = len(piles)`. Starting `minimumSpeed` at `maxPileSize` can hide the bug by returning the default, which is the right answer for that case; starting it at 0 exposes the failure as a return of 0.

Using `left = mid` or `right = mid` in the update can leave the bounds unchanged when they meet, so the loop never terminates. The updates must move past the tested candidate with `mid + 1` and `mid - 1`.

## To remember

The answer is a speed. The feasible speeds form a suffix of `[1, max(piles)]` because a faster speed never takes more hours. Binary-search that range, simulate `sum(ceil(pile / k))` at each candidate, record the smallest feasible speed, and keep the bounds inclusive. The cost is `O(n log M)` time and `O(1)` space. The ceiling is per pile, and a partial hour is a full hour.

The mechanism is written out once in [`techniques/binary-search-on-answer.md`](../techniques/binary-search-on-answer.md), together with the ship-packages and split-array variants. The initialization rule is in [`techniques/sentinel-initialization.md`](../techniques/sentinel-initialization.md).
