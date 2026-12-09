# Best Time to Buy and Sell Stock: Jump to the Next Lower Buy

*The brute-force solution treats every earlier day as a possible buy and every later day as a possible sell, so the same future prices are checked from many buy days. The moment a price lower than the current buy appears, that lower price dominates the old buy for every future sale. The old buy can be discarded, the lower price becomes the new reference, and the best profit recorded so far stays untouched.*

Part of the [`leetcode/`](../) section.

## The problem

> You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day.
>
> You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.
>
> Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return `0`.

```text
Example 1
Input: prices = [7,1,5,3,6,4]
Output: 5
Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6).
             6 - 1 = 5.
```

```text
Example 2
Input: prices = [7,6,4,3,1]
Output: 0
Explanation: The price only decreases, so no profitable transaction is possible.
```

The constraints are `1 <= prices.length <= 10^5` and `0 <= prices[i] <= 10^4`.

## First instinct: try every buy and every later sell

For each buy day `i`, scan every later day `j` and calculate `prices[j] - prices[i]`. Keep the largest value seen. The shape is two nested loops:

```python
maximum = 0
for i in range(n):
    for j in range(i + 1, n):
        maximum = max(maximum, prices[j] - prices[i])
```

For `[7,1,5,3,6,4]`, the candidate sells from each buy are:

```text
buy 7 ── sell 1 (-6), sell 5 (-2), sell 3 (-4), sell 6 (-1), sell 4 (-3)
buy 1 ── sell 5 (+4), sell 3 (+2), sell 6 (+5), sell 4 (+3)
buy 5 ── sell 3 (-2), sell 6 (+1), sell 4 (-1)
buy 3 ── sell 6 (+3), sell 4 (+1)
buy 6 ── sell 4 (-2)
```

The last day, price `4`, is checked from every earlier buy: `7`, `1`, `5`, `3`, and `6`. The day with price `6` is checked from four earlier buys. For six days there are `5 + 4 + 3 + 2 + 1 = 15` buy/sell pairs, and in general there are `n(n - 1) / 2` pairs. The repeated work is not the arithmetic; it is that the same future day is reconsidered as a sell candidate from every earlier buy.

## What the brute force reveals

The brute force has no memory of a useful fact: if a later price is lower than the current buy, the current buy is no longer the best reference for any sale after that lower price. If we buy at `7` and later see `1`, then for every future selling price `p`, the profit `p - 1` is larger than `p - 7`. The buy at `7` is dominated.

This is stronger than it first looks. Suppose the current buy is `i`, and the scan only continues while `prices[k] >= prices[i]`. Every day between `i` and the first lower price is at least as expensive as `i`. So none of those intermediate days is a better buy than `i` for a sale in that block; `i` is the cheapest buy available. When the first lower price appears, that new price is cheaper than `i` and cheaper than every intermediate day. It therefore dominates all of them for anything that comes after it.

That gives us a way to skip work. Scan forward from the current buy, record profits while prices are at least the buy price, and stop at the first lower price. At that point, move the buy reference all the way to the lower price. The days in between do not need to become future buy candidates, because the new price is cheaper than all of them.

## Why the maximum must survive the jump

The lower price is a better buy for the future, but it does not invalidate profits that were already possible before it. The running maximum is separate from the current buy reference. We record a profit when we see it, and we do not reset the maximum when the buy changes.

For example, consider `[2,6,1]`. Buy at `2`, sell at `6`, and record `4`. Then the price `1` appears, which is lower than `2`, so it becomes the new buy reference. There is no later price to sell at, so the new buy produces no profit. The answer is still `4`, because the earlier transaction was already recorded.

The same thing happens with `[2,6,1,3]`. The scan records `4` from `6 - 2`, then jumps to the lower buy at `1`. Selling at `3` gives `2`, which does not beat `4`. The maximum remains `4`. A lower buy price does not guarantee a higher future sell price; keeping the maximum is what makes the jump safe.

## The scan

Let `i` be the current buy day. Start `k` at `i + 1` and scan forward while `k < n` and `prices[i] <= prices[k]`. Each visited day is a valid sell for this buy, so calculate the profit and update the maximum. When the loop stops, either `k` has reached the end of the array, or `prices[k] < prices[i]`. In both cases, set `i = k`.

If `k == n`, there are no more days, so the outer loop ends. If `prices[k]` is lower, that day is the new buy reference, and the days between the old `i` and `k` have already been handled as sell candidates. Setting `i = k` skips them as future buys because the new price is cheaper than all of them.

The code looks nested, but it is linear. The inner loop only moves `k` forward, and the next outer iteration starts at the `k` where the previous scan stopped: that day becomes the new buy, and the scan continues from the following day. Each day is scanned at most once. The outer loop does not restart the inner scan from the beginning.

## Trace of the example

Start with `prices = [7,1,5,3,6,4]`.

At `i = 0`, the buy price is `7`. The next price is `1`, and `7 <= 1` is false. There is no profitable sale from `7` before a cheaper buy appears, so the scan stops immediately and sets `i = 1`.

At `i = 1`, the buy price is `1`. The scan visits `5`, `3`, `6`, and `4`:

```text
5 - 1 = 4   maximum = 4
3 - 1 = 2   maximum = 4
6 - 1 = 5   maximum = 5
4 - 1 = 3   maximum = 5
```

The scan reaches the end of the array without finding a price lower than `1`, so `i = 6` and the loop ends. The answer is `5`.

The brute force checked 15 buy/sell pairs. This scan used two buy references and visited the remaining days once.

## Trace where a lower buy has no later sale

Use `prices = [2,6,1]`.

At `i = 0`, the buy price is `2`. The next price is `6`, which is at least `2`, so the profit is `4` and the maximum becomes `4`. The scan advances to the price `1`, which is lower than `2`, so it stops. Set `i = 2`.

At `i = 2`, the buy price is `1`. There are no later days, so the inner loop does not run. Set `i = 3` and return the maximum, which is still `4`.

If the maximum had been reset when the cheaper buy appeared, this example would return `0` and lose the valid `6 - 2` transaction. The cheap buy is only a better reference for the future; it does not erase the past.

## The code

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        maximum = 0
        n = len(prices)

        i = 0
        while i < n:
            k = i + 1

            # Scan forward while the current buy price is not higher
            # than the sell candidate.
            while k < n and prices[i] <= prices[k]:
                profit = prices[k] - prices[i]
                maximum = max(maximum, profit)
                k += 1

            # Either k == n, or prices[k] is lower than prices[i].
            # In both cases k is the next buy reference; the earlier
            # maximum is kept.
            i = k

        return maximum
```

The bound `k < n` must come before `prices[k]`; otherwise the loop reads past the end of the array. If the prices only decrease, the inner loop never runs, `i` jumps to the next lower price each time, and the function returns `0`.

## Connection to the usual one-pass solution

The common version of this problem keeps a `min_price` and updates the maximum profit on every day. This version keeps the same two ideas in a different shape: the current buy is the cheapest price seen so far, and the maximum is the best profit seen so far. Instead of checking every day against the minimum, it scans a block of days whose prices are at least the current buy, then jumps to the next price that beats it. Both versions are `O(n)` and `O(1)` space; this one makes the “a cheaper buy dominates the old buy” argument visible.

## Cost

The outer loop advances `i` by jumping to `k`, and the inner loop advances `k` without ever moving it backward. Across the whole run, each index is scanned at most a constant number of times, so the time is `O(n)`. The only extra variables are `maximum`, `i`, `k`, and `profit`, so the extra space is `O(1)`.

## Mistakes worth naming

The first mistake is resetting the maximum when a lower buy appears. The lower price only changes the reference for future sales; it does not invalidate the profit that was already possible. `[2,6,1]` is the smallest example: the answer is `4`, not `0`. This is collected in the [common mistakes key](../common-mistakes.md#resetting-the-best-profit-when-a-cheaper-buy-appears).

The second mistake is forgetting the `k < n` bound. The inner loop reads `prices[k]`, so the bound must short-circuit before the index is used.

The third mistake is moving `i` forward by one instead of jumping to `k`. The algorithm still computes valid profits, but it revisits days that the new lower buy already dominates, and the linear scan becomes quadratic in the worst case.

The fourth mistake is assuming a lower buy guarantees a higher future sell. It does not. The earlier maximum is the reason the jump is safe; the new buy might never produce a profit.

The fifth mistake is forgetting the no-transaction case. If the prices only decrease, the answer is `0`, not a negative loss. Starting `maximum` at `0` and scanning sells at `i + 1` handles the no-profit case and keeps the sale after the buy.

## To remember

Scan forward from the current buy while the price is at least the buy price, recording profits and keeping the maximum. At the first lower price, jump the buy reference to that day: it is cheaper than the old buy and every day in between, so it dominates them for future sales. Keep the maximum across the jump, because a cheaper buy does not guarantee a profitable future sale.
