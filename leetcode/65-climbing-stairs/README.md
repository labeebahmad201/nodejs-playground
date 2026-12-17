# Climbing Stairs: Count Complete Ways, Not Intermediate Landings

*Each complete climb is a sequence of 1-step and 2-step moves. The last move is either a 1-step from step `n - 1` or a 2-step from step `n - 2`, so the number of ways to reach step `n` is the sum of those two smaller answers. The code stores that recurrence in a zero-indexed array.*

Part of the [`leetcode/`](../) section. This is a bottom-up dynamic-programming recurrence with shifted Fibonacci base cases.

## The problem

> You are climbing a staircase. It takes `n` steps to reach the top.
>
> Each time you can either climb `1` or `2` steps. In how many distinct ways can you climb to the top?

```text
Example 1
Input: n = 2
Output: 2
Explanation: There are two ways: 1 + 1 and 2.
```

```text
Example 2
Input: n = 3
Output: 3
Explanation: There are three ways: 1 + 1 + 1, 1 + 2, and 2 + 1.
```

The constraint is `1 <= n <= 45`.

## What counts as one way

A way is a **complete sequence of moves from the ground to the top**, not each intermediate landing.

For `n = 2`, the complete ways are:

```text
1 + 1
2
```

Landing on step `1` and then taking another step to step `2` is part of the first way. It is not a third way. Counting the landing on step `1` separately double-counts the same complete climb.

For `n = 3`, the ways are:

```text
1 + 1 + 1
1 + 2
2 + 1
```

`1 + 2` and `2 + 1` are different because the order of the moves is different. This is a count of **sequences**, not a count of combinations of step sizes.

## The intuition: step `k` is reached from step `k - 1` or step `k - 2`

Ask how you can land on step `k`. The final move is either a `1`-step or a `2`-step:

- If the final move is a `1`-step, you must have been standing on step `k - 1`.
- If the final move is a `2`-step, you must have been standing on step `k - 2`.

These are the only two predecessor positions; no other earlier step can land on `k` in one allowed move.

Now count complete ways, not just positions. Suppose there are `ways(k - 1)` ways to reach step `k - 1`. Each of those complete ways can be extended with one final `1`-step to reach step `k`, so they contribute `ways(k - 1)` complete ways to `k`. Likewise, each of the `ways(k - 2)` ways to reach step `k - 2` can be extended with one final `2`-step, contributing `ways(k - 2)`.

If there are two ways to reach step `k - 1`, both of those ways can use that final step to `k`. We are not adding the last moves themselves; we are extending every existing path to the predecessor position.

The two groups cannot overlap because one ends in a `1`-step and the other ends in a `2`-step. They cover every path because every last move is `1` or `2`. Therefore:

```text
ways(k) = ways(k - 1) + ways(k - 2)    for k >= 3
```

The base cases are:

```text
ways(1) = 1   # 1
ways(2) = 2   # 1 + 1, 2
```

The sequence is:

```text
step k:  1  2  3  4  5  6
ways(k): 1  2  3  5  8  13
```

For `n = 3`:

```text
ways(2) = 2   # [1+1], [2]
  extend each with a 1-step -> [1+1+1], [2+1]   (2 ways)

ways(1) = 1   # [1]
  extend it with a 2-step  -> [1+2]            (1 way)

total: 2 + 1 = 3
```

## Mapping the recurrence to the code

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        if n <= 2:
            return n

        dp = [0] * n
        dp[0] = 1
        dp[1] = 2

        for i in range(2, n):
            dp[i] = dp[i - 1] + dp[i - 2]

        return dp[-1]
```

The array is zero-indexed, so `dp[i]` represents `ways(i + 1)`:

| Array index `i` | Step reached | `dp[i]` |
| --- | --- | --- |
| 0 | 1 | 1 |
| 1 | 2 | 2 |
| 2 | 3 | 3 |
| 3 | 4 | 5 |
| 4 | 5 | 8 |

The answer is `dp[n - 1]`, which is `dp[-1]`. It is the total number of ways, not a maximum; there is no optimization criterion here, only a count.

For `n = 5`:

```text
dp = [0, 0, 0, 0, 0]
dp[0] = 1
dp[1] = 2

i = 2: dp[2] = 2 + 1 = 3
i = 3: dp[3] = 3 + 2 = 5
i = 4: dp[4] = 5 + 3 = 8

return 8
```

## Edge cases

- **`n = 1`:** only `1`, so the answer is `1`.
- **`n = 2`:** `1 + 1` and `2`, so the answer is `2`.
- **`n = 0`:** outside LeetCode's constraints. The early return gives `0` because there are no stairs in the input. If you prefer the mathematical convention that the empty climb is one way, handle `n == 0` separately and return `1`. The official problem starts at `n = 1`, so this choice is not exercised.
- **Negative `n`:** not valid for this problem. The early return would return the negative number unchanged, so a general-purpose function should reject it.
- **`n = 45`:** the answer fits in a 32-bit signed integer, and Python integers are unbounded anyway.

The early return is important because `dp[1]` does not exist when `n = 1`. Without it, the initialization would raise `IndexError` before the loop.

## Time and space complexity

- **Time:** `O(n)`. The loop fills `n - 2` entries, and each entry does one addition.
- **Space:** `O(n)` for the `dp` array.

The array can be reduced to two rolling variables:

```python
class Solution:
    def climbStairs(self, n: int) -> int:
        if n <= 2:
            return n

        two_back = 1  # ways(1)
        one_back = 2  # ways(2)

        for _ in range(3, n + 1):
            two_back, one_back = one_back, two_back + one_back

        return one_back
```

That version is still `O(n)` time but uses `O(1)` auxiliary space. The original array version is easier to inspect because `dp[i]` has a direct meaning.

## Why this is Fibonacci with shifted base cases

The recurrence is the Fibonacci recurrence, but the base cases are not Fibonacci's usual `0, 1`:

```text
ways(1) = 1
ways(2) = 2
```

With `F(1) = 1` and `F(2) = 1`, the relationship is `ways(n) = F(n + 1)`. Starting a Climbing Stairs DP with `dp[0] = 0` and `dp[1] = 1` shifts every answer and produces the wrong count. The `n <= 2` return is the simplest way to pin down the correct starting values.

## Mistakes worth naming

**Counting intermediate landings as separate ways.** For `n = 2`, `1 + 1` is one complete way. Landing on step `1` is part of that way, not an extra way. See [counting intermediate landings as separate climbing-stairs ways](../common-mistakes.md#counting-intermediate-landings-as-separate-climbing-stairs-ways).

**Using Fibonacci's base cases.** `dp[0] = 0`, `dp[1] = 1` gives a shifted sequence. Climbing Stairs needs `ways(1) = 1`, `ways(2) = 2`.

**Returning `dp[n]` from an array of length `n`.** The last valid index is `n - 1`; `dp[n]` is out of range. Use `dp[-1]` or `dp[n - 1]`.

**Forgetting the `n <= 2` guard.** Initializing `dp[1]` for `n = 1` raises `IndexError`. The base case also documents the two starting values.

**Using plain recursion without memoization.** `climbStairs(n - 1) + climbStairs(n - 2)` recomputes the same subproblems and grows exponentially. Bottom-up DP or memoization makes it linear.

**Deduplicating by move counts.** `1 + 2` and `2 + 1` are different ways even though they use the same number of 1-step and 2-step moves. Order matters because a way is a sequence of moves.

## To remember

A complete climb is a sequence, not a set of intermediate stops. Every way to step `n - 1` can be extended by a final `1`-step, and every way to step `n - 2` can be extended by a final `2`-step, so `ways(n) = ways(n - 1) + ways(n - 2)`. Start with `ways(1) = 1` and `ways(2) = 2`, store the values in `dp`, and return `dp[n - 1]`. The cost is `O(n)` time and `O(n)` space, reducible to `O(1)` space with two rolling variables.
