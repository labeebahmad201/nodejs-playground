# Coin Change: Greedy Fails, the Recurrence Counts Coins, and the Table Reuses Smaller Amounts

*Greedy picks the largest coin and can end up using more coins than necessary. Coin change is an unbounded dynamic program: `F(a) = 1 + min(F(a - c))` over every coin `c <= a`. The `1` is the coin just spent, not its denomination, and the table is filled from amount `0` upward so every smaller remainder is already solved.*

Part of the [`leetcode/`](../) section. The sentinel used here is the same "impossible value" idea as [Sentinel Initialization](../techniques/sentinel-initialization.md).

## The problem

> You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money.
>
> Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return `-1`.
>
> You may assume that you have an infinite number of each kind of coin.

```text
Example 1
Input:  coins = [1, 2, 5], amount = 11
Output: 3
Explanation: 11 = 5 + 5 + 1
```

```text
Example 2
Input:  coins = [2], amount = 3
Output: -1
Explanation: The amount 3 cannot be made with only 2-valued coins.
```

```text
Example 3
Input:  coins = [1], amount = 0
Output: 0
```

The constraints are `1 <= coins.length <= 12`, `1 <= coins[i] <= 2^31 - 1`, and `0 <= amount <= 10^4`.

Problem link: [Coin Change](https://leetcode.com/problems/coin-change/) (LeetCode 322).

The problem asks for the **fewest** coins, not just any combination. It also allows each denomination to be used any number of times. Those two facts decide the shape of the solution.

## Greedy: the largest coin is only a local choice

A natural first idea is to take the largest coin that fits, subtract it, and repeat:

```text
while amount > 0:
    take the largest coin <= amount
```

The reasoning sounds right: a larger coin reduces the remaining amount faster, so it should use fewer coins. That is a **local** decision. It ignores what the remainder will look like.

For `coins = [1, 3, 4]` and `amount = 6`:

```text
Greedy
6 - 4 = 2
2 - 1 = 1
1 - 1 = 0
coins used: 4 + 1 + 1 = 3 coins
```

```text
Optimal
6 = 3 + 3
coins used: 2 coins
```

Greedy takes the `4` because it is the largest coin that fits, but that leaves `2`, and the only way to make `2` is two `1`s. The optimal answer leaves `3`, which is another `3`. Choosing the largest coin first made the remainder awkward.

Greedy would need to backtrack and undo the `4`, which is no longer greedy. Dynamic programming avoids the mistake by considering **every** coin at every amount and keeping the best result.

Some coin systems are *canonical*, meaning greedy happens to be optimal for them. The usual US denominations are an example. LeetCode does not guarantee a canonical system, so the solution cannot assume it.

## The decision tree, and why naive recursion is exponential

The recurrence comes from asking: if the last coin used to make `a` is `c`, what remains? It is `a - c`. Before that last coin, the remainder must have been made optimally.

A recursive solution branches over every coin:

```text
F(6)
├── use 1 -> 1 + F(5)
│   ├── use 1 -> 1 + F(4)
│   ├── use 3 -> 1 + F(2)
│   └── use 4 -> 1 + F(1)
├── use 3 -> 1 + F(3)
│   ├── use 1 -> 1 + F(2)
│   └── use 3 -> 1 + F(0)
└── use 4 -> 1 + F(2)
    └── use 1 -> 1 + F(1)
        └── use 1 -> 1 + F(0)
```

The same remainders appear again and again. `F(2)` is reached from `F(3)`, `F(5)`, and `F(6)`. `F(1)` is reached from several places as well. Without memoization, each occurrence starts a new subtree and solves the same subproblem again.

If there are `m` coins and the depth can reach `amount` (for example, when a `1` coin exists), the tree has up to `m^amount` paths. That is **exponential** in the amount.

With `m = len(coins)` and `n = amount`, the bound is written:

```text
O(m^n)
```

The roles are:

| Part | Meaning | In `O(m^n)` |
| --- | --- | --- |
| `m` | Number of coin denominations / choices at a node | Base |
| `n` | Target amount / maximum recursion depth | Exponent |

The base is **not** a coin's denomination. A coin with value `4` does not make the base `4`; the base is the count of choices, which is `len(coins)`. The exponent is **not** the number of coins in the answer; it is the amount, because each recursive step reduces the remaining amount by at least `1`, so the stack can be at most `n` levels deep.

So `O(m^n)` reads as "`m` to the power `n`." For `m = 3` and `n = 6`, that is at most `3^6 = 729` paths. For `m = 3` and `n = 30`, it is at most `3^30`, about `2.06 * 10^14`.

If there is only one denomination (`m = 1`), then `1^n = 1`; there is no branching, so the naive search is not exponential. The exponential behavior needs at least two choices per level. If the smallest coin is larger than `1`, the depth is at most `n / min(coins)`, but the same `O(m^n)` upper bound still applies.

The general rule is the same for any recursion tree: if a call makes at most `b` recursive calls and the longest path has depth `d`, the tree has `O(b^d)` nodes. The branching factor `b` is the base; the depth `d` is the exponent. If the depth is `log n`, then `b^(log n)` is polynomial, not exponential. Multiply the node count by the work done at each node. See [Recursion Tree Complexity](../techniques/recursion-tree-complexity.md).

### Exponential vs polynomial

A polynomial bound has the form `amount^k` for some fixed `k`: `amount`, `amount^2`, `amount^3`, and so on. An exponential bound has the form `c^amount` for some constant `c > 1`: `2^amount`, `3^amount`, and so on.

The difference becomes dramatic quickly:

| `amount` | `amount^3` | `2^amount` |
| ---: | ---: | ---: |
| 10 | 1,000 | 1,024 |
| 20 | 8,000 | 1,048,576 |
| 30 | 27,000 | 1,073,741,824 |

Doubling the amount in a polynomial `n^3` multiplies the work by `2^3 = 8`. Doubling it in `2^n` squares the work. Exponential growth eventually overtakes any fixed-degree polynomial.

That is what "not even polynomial" means: there is no fixed exponent `k` that bounds `m^amount` as `amount` grows. For `m > 1`, the decision tree grows faster than any `amount^k`.

The repeated subproblems are the opening for dynamic programming. There are only `amount + 1` possible remainders: `0, 1, ..., amount`. If each one is solved once and stored, the exponential tree collapses into a table.

## The recurrence

Let `F(a)` be the fewest coins needed to make exactly `a`.

Base case:

```text
F(0) = 0
```

Zero amount needs zero coins. This is the seed that makes every other value buildable.

For `a > 0`, the last coin is some `c` with `c <= a`. After using it, the remainder is `a - c`:

```text
F(a) = min over every coin c with c <= a of (1 + F(a - c))
```

The **`1` is the coin just used**. It is not the coin's denomination. If the coin is `4`, the branch is still `1 + F(a - 4)`; the value `4` is already accounted for by subtracting it from `a`. Adding `4` again would count the denomination as if it were a number of coins.

For `coins = [1, 3, 4]` and `a = 6`, the three branches are:

```text
use 1: 1 + F(5)
use 3: 1 + F(3)
use 4: 1 + F(2)

F(6) = min(1 + F(5), 1 + F(3), 1 + F(2))
```

`F(5) = 2` (for example, `4 + 1`), `F(3) = 1` (`3`), and `F(2) = 2` (`1 + 1`), so:

```text
F(6) = min(3, 2, 3) = 2
```

The winning branch is `use 3`, then `F(3)` uses another `3`: `3 + 3`.

A coin larger than `a` cannot be the last coin, because subtracting it would go negative. That is why the candidate set is restricted to `coin <= a`.

## The bottom-up table

The table has one slot per amount:

```text
amnt[0] = fewest coins for 0
amnt[1] = fewest coins for 1
...
amnt[amount] = fewest coins for amount
```

Fill it from `0` upward. When computing `amnt[i]`, every `amnt[i - coin]` refers to a **smaller** amount, so it is already final. That is the direction that makes the recurrence work bottom-up.

For `coins = [1, 3, 4]`:

| `i` | candidate with `1` | candidate with `3` | candidate with `4` | `amnt[i]` |
| ---: | ---: | ---: | ---: | ---: |
| 0 | — | — | — | 0 |
| 1 | `1 + amnt[0] = 1` | coin too large | coin too large | 1 |
| 2 | `1 + amnt[1] = 2` | coin too large | coin too large | 2 |
| 3 | `1 + amnt[2] = 3` | `1 + amnt[0] = 1` | coin too large | 1 |
| 4 | `1 + amnt[3] = 2` | `1 + amnt[1] = 2` | `1 + amnt[0] = 1` | 1 |
| 5 | `1 + amnt[4] = 2` | `1 + amnt[2] = 3` | `1 + amnt[1] = 2` | 2 |
| 6 | `1 + amnt[5] = 3` | `1 + amnt[3] = 2` | `1 + amnt[2] = 3` | 2 |

The `6` row is the greedy counterexample in table form. The `4` branch gives `3`, but the `3` branch gives `2`. The `min` keeps the `2`. On a tie, `min` keeps the existing value; only a strictly smaller candidate changes the slot.

The table does not need to remember *which* coin produced the minimum to return the count. If the problem also asked for the actual coins, the chosen coin could be stored in a second table and followed backward.

## The code

```python
class Solution:
    def coinChange(self, coins: list[int], amount: int) -> int:
        impossibleCoinCount = amount + 1
        amnt = [impossibleCoinCount] * (amount + 1)
        amnt[0] = 0

        # F(a) = 1 + min(F(a - c)) for every coin c <= a.
        for i in range(1, amount + 1):
            for coin in coins:
                if coin <= i:
                    amnt[i] = min(amnt[i], 1 + amnt[i - coin])
                # Do not break when coin > i: coins are not guaranteed sorted.

        if amnt[amount] == amount + 1:
            return -1

        return amnt[amount]
```

The guard `coin <= i` does two jobs:

1. It keeps the recurrence valid: a coin larger than the target cannot be the last coin.
2. It prevents `amnt[i - coin]` from using a negative index. In Python, a negative index can wrap around to the end of the list instead of raising, so skipping the guard can silently read the wrong table entry.

The original attempt used `else: break` here. That would be safe only if `coins` were sorted. This code does not sort them, so a large coin early in the array would stop the loop before smaller coins were considered. Keep the `if` and do not break.

## Why `amount + 1`?

Every coin is at least `1`, so even a solution made entirely of `1`-valued coins would use at most `amount` coins. If there is no `1` coin, a feasible solution uses even fewer. Therefore `amount + 1` is larger than any real answer.

That makes it a safe **sentinel** for "unreachable":

```text
amnt = [amount + 1] * (amount + 1)
amnt[0] = 0
```

If a slot is still `amount + 1` after the table is filled, no combination reached it.

The sentinel also propagates correctly. Suppose `amnt[i - coin]` is unreachable, so it is `amount + 1`. Then:

```text
1 + amnt[i - coin] = amount + 2
```

That candidate is larger than the current sentinel `amount + 1`, so `min` keeps the slot unreachable. The impossible value never turns into a real answer.

Starting the table at `0` would be wrong:

```python
amnt = [0] * (amount + 1)   # wrong for a minimum
```

Then `min(0, 1 + something)` is always `0`, and the table claims every amount needs zero coins. Starting at `-1` has the same problem in the other direction. The sentinel must be worse than every real candidate, not better.

Finally, the sentinel has to be translated back to the problem's "no answer" value:

```python
if amnt[amount] == amount + 1:
    return -1
```

Returning `amount + 1` directly would be a valid integer but not a valid answer. See [returning the DP sentinel when no combination works](../common-mistakes.md#returning-the-dp-sentinel-when-no-combination-works).

## Unbounded, not 0/1

The problem allows an infinite number of each coin. The recurrence supports that naturally: `F(a - c)` may choose `c` again, and again, until the remainder reaches `0`.

If each coin could be used only once, a one-dimensional table would not be enough. The state would need to know which coins are still available, which usually means a second dimension or a different loop direction. Coin Change is the unbounded version.

## Cost

Let `n = amount` and `m = len(coins)`.

- The table has `n + 1` slots.
- Each slot tries all `m` coins.
- Time: `O(n * m)`.
- Space: `O(n)` for the table.

The naive recursion without memoization is exponential: `O(m^n)` time in the worst case, with `O(n)` recursion depth. Here `m` is the base and `n` is the exponent: `len(coins)` choices per level, at most `n` levels. Memoizing the `n + 1` remainders reduces it to `O(n * m)`, where both values are multiplicative factors rather than an exponent.

Strictly speaking, `O(amount * m)` is polynomial in the **numeric value** of `amount`, but `amount` is given in binary, so the table is pseudo-polynomial in the input's bit length. That is the intended complexity here because the problem bounds `amount` by `10^4`. The important comparison is against the exponential decision tree, not against a polynomial in the number of bits.

## Edge cases

- **`amount == 0`.** `amnt[0] = 0`, the loop is skipped, and the function returns `0`.
- **No combination works.** The slot stays at `amount + 1`, and the function returns `-1`.
- **A coin is larger than the amount.** The guard skips it. It can never be part of the answer.
- **A coin equals the amount.** `1 + amnt[0] = 1`, which is the correct one-coin answer.
- **A `1` coin exists.** Every amount is reachable, and the worst case is `amount` coins.
- **Coins are unsorted.** The guard handles each coin independently. No `break` is used, so order does not matter.
- **Duplicate coins.** They produce duplicate candidates, but `min` ignores the repeats. They do not change the answer.
- **All coins are larger than the amount.** Every slot stays unreachable, and the function returns `-1`.

## Mistakes worth naming

**Choosing the largest coin first.** Greedy is a local decision. With `coins = [1, 3, 4]` and `amount = 6`, greedy uses `4 + 1 + 1` (three coins), while the optimum is `3 + 3` (two). See [choosing the largest coin first](../common-mistakes.md#choosing-the-largest-coin-first).

**Breaking when `coin > i` without sorting.** The `break` assumes that once a coin is too large, every later coin is also too large. That is only true for sorted input. With `coins = [5, 1, 2]` and `i = 3`, a break at `5` skips both `1` and `2`, so the amount looks impossible. See [breaking out of the coin loop when a coin exceeds the amount](../common-mistakes.md#breaking-out-of-the-coin-loop-when-a-coin-exceeds-the-amount).

**Initializing the minimum table with zeros.** `min(0, 1 + ...)` stays `0`, so the table claims zero coins make every amount. Use `amount + 1` or infinity. See [initializing a minimum DP table with zeros](../common-mistakes.md#initializing-a-minimum-dp-table-with-zeros).

**Treating the `1` in `1 + amnt[i - coin]` as the coin's value.** The `1` is the count of the coin just used. The denomination is already represented by subtracting `coin` from `i`. See [treating the recurrence's one as the coin denomination](../common-mistakes.md#treating-the-recurrences-one-as-the-coin-denomination).

**Forgetting `amnt[0] = 0`.** Without the base case, no positive amount has a valid starting point. Every slot stays at the sentinel, and every input looks impossible. See [forgetting the zero-amount base case](../common-mistakes.md#forgetting-the-zero-amount-base-case).

**Returning the sentinel instead of `-1`.** The table uses `amount + 1` internally, but the problem's "impossible" result is `-1`. Check the sentinel and translate it. See [returning the DP sentinel when no combination works](../common-mistakes.md#returning-the-dp-sentinel-when-no-combination-works).

**Forgetting `coin <= i` before indexing.** In Python, `amnt[i - coin]` with a coin larger than `i` can use a negative index and silently wrap around. The guard is not just about the recurrence; it prevents reading the wrong end of the table.

**Using a 0/1 knapsack recurrence.** The problem allows unlimited coins. The one-dimensional `F(a - c)` formulation is correct here; a single-use constraint would need a different state.

**Solving the decision tree without memoization.** It is correct but exponential. The repeated remainders are the reason the table exists.

## To remember

Greedy commits to the largest coin and cannot see that a smaller coin may leave a better remainder. Dynamic programming defines `F(a)` as the fewest coins for exactly `a`, uses `F(0) = 0`, and tries every coin `c <= a`:

```text
F(a) = 1 + min(F(a - c))
```

The `1` is one coin, not the coin's value. Fill a table from amount `0` upward so every `a - c` is already solved. Use `amount + 1` as the impossible sentinel; it is larger than any real answer, and `1 + sentinel` stays worse than the sentinel. At the end, translate the sentinel to `-1`. The result is `O(amount * len(coins))` time and `O(amount)` space, replacing an exponential decision tree with a linear-in-amount table.
