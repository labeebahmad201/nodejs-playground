# House Robber: Greedy Fails, the State Is the Best Prefix, and the Recurrence Has Two Choices

*Greedy picks the largest house, but robbing it makes its neighbours unavailable. The DP state is the best total from houses `0..i`. At house `i`, either rob it and add the best total from `0..i-2`, or skip it and keep the best total from `0..i-1`. The larger of those two is `dp[i]`.*

Part of the [`leetcode/`](../) section. The greedy failure is the same "a local move needs a dominance proof" lesson as [Greedy Elimination](../techniques/greedy-elimination.md); the implementation traps are collected in [common mistakes](../common-mistakes.md).

## The problem

> You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and it will automatically contact the police if two adjacent houses were broken into on the same night.
>
> Given an integer array `nums` representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

```text
Example 1
Input:  nums = [1, 2, 3, 1]
Output: 4
Explanation: Rob house 0 (1) and house 2 (3); total = 4.
```

```text
Example 2
Input:  nums = [2, 7, 9, 3, 1]
Output: 12
Explanation: Rob houses 0 (2), 2 (9), and 4 (1); total = 12.
```

The constraints are `1 <= nums.length <= 100` and `0 <= nums[i] <= 400`.

Problem link: [House Robber](https://leetcode.com/problems/house-robber/) (LeetCode 198).

## Greedy: the largest house is a local choice

A natural first idea is to take the largest house, mark its neighbours as unavailable, and repeat. The reasoning sounds right: a larger house adds more cash, so it should be part of the best total. That is a **local** decision. It ignores what the blocked houses were worth together.

Take:

```text
nums = [1, 1, 2, 4, 3]
indices 0  1  2  3  4
```

Greedy:

```text
pick 4 at index 3
indices 2 and 4 are now off limits
best remaining house is 1 at index 0 or index 1
total = 4 + 1 = 5
```

Optimal:

```text
pick 1 at index 0
pick 2 at index 2
pick 3 at index 4
total = 1 + 2 + 3 = 6
```

The `4` blocks the `2` and the `3`, which are worth `5` together. Adding the remaining `1` gives `6`. The largest single value is not the largest total.

This is why one counterexample is enough to reject a greedy rule:

- `[1, 2, 3, 1]` gives greedy `3 + 1 = 4`, which matches the optimal `4`. It looks fine.
- `[1, 1, 2, 4, 3]` gives greedy `4 + 1 = 5`, while the optimal is `1 + 2 + 3 = 6`. It breaks.

A passing example does not prove greedy is correct; a failing example disproves it. For an interview, the counterexample is the justification. A proof of a dominance rule would be needed to claim greedy is safe, and there is no such rule here.

## The state: best total from the prefix

Define:

```text
dp[i] = the maximum cash that can be robbed from houses 0..i
```

The important part is that `dp[i]` is the **best total for the prefix**, not "the total if house `i` is robbed." At each house there are two choices:

1. **Rob house `i`.** Then house `i - 1` is unavailable, so the best partner is the best total from `0..i - 2`.
2. **Skip house `i`.** Then the answer is whatever was best for `0..i - 1`.

The state is the prefix; the choice is whether to include the current house. Keeping those separate is what makes the recurrence and the trace correct.

## The recurrence

```text
dp[i] = max(
    nums[i] + dp[i - 2],   # rob i; i - 1 is unavailable
    dp[i - 1]              # skip i; keep the best prefix
)
```

The base cases can be written directly:

```text
dp[0] = nums[0]
dp[1] = max(nums[0], nums[1])
```

Or, equivalently, treat a missing prefix as zero:

```text
dp[i - 2] = 0 when i < 2
dp[i - 1] = 0 when i < 1
```

The zero is a valid "no houses available" value because every house has non-negative cash. Robbing no houses gives `0`, and that can never beat a real non-negative house. If negative values were allowed, the meaning of the empty selection would need to be decided explicitly.

### `dp[i - 1]` is not "rob the previous house"

This distinction causes a lot of wrong traces:

```text
dp[i - 1] = best total from houses 0..i - 1
```

That best total may or may not include house `i - 1`. The skip branch means "keep the best answer so far," not "rob the house immediately before this one." Writing `nums[i - 1]` instead of `dp[i - 1]` throws away every earlier house that the prefix had already selected.

### `dp[i - 2]` is not "the house two steps back"

The rob branch also uses the **best prefix**, not a single house:

```text
nums[i] + dp[i - 2]
```

`dp[i - 2]` is the best selection from `0..i - 2`, which may include several houses. It is not necessarily `nums[i - 2]`.

## Trace of `[1, 1, 2, 4, 3]`

| `i` | `nums[i]` | Rob `i`: `nums[i] + dp[i - 2]` | Skip `i`: `dp[i - 1]` | `dp[i]` |
| ---: | ---: | ---: | ---: | ---: |
| 0 | 1 | `1 + 0 = 1` | `0` | 1 |
| 1 | 1 | `1 + 0 = 1` | `1` | 1 |
| 2 | 2 | `2 + dp[0] = 2 + 1 = 3` | `dp[1] = 1` | 3 |
| 3 | 4 | `4 + dp[1] = 4 + 1 = 5` | `dp[2] = 3` | 5 |
| 4 | 3 | `3 + dp[2] = 3 + 3 = 6` | `dp[3] = 5` | 6 |

At `i = 4`, the rob branch is `3 + dp[2]`, and `dp[2]` is `3` (houses `0` and `2`). It is **not** `3 + nums[2] = 3 + 2 = 5`. Pairing the current house with the single house two steps back gives the wrong total; pairing it with the best prefix two steps back gives `6`.

That is the trace error to watch for:

```text
wrong: nums[i] + nums[i - 2]
right: nums[i] + dp[i - 2]
```

The selected houses for the final answer are indices `0`, `2`, and `4`: `1 + 2 + 3 = 6`.

## The code

```python
class Solution:
    def rob(self, nums: list[int]) -> int:
        dp = [0] * len(nums)

        for i in range(len(nums)):
            # Rob this house, then take the best total from 0..i-2.
            rob = nums[i] + (dp[i - 2] if i >= 2 else 0)

            # Skip this house, keeping the best total from 0..i-1.
            skip = dp[i - 1] if i >= 1 else 0

            dp[i] = max(rob, skip)

        return dp[-1]
```

The guards are doing real work:

- At `i = 0`, `dp[i - 2]` would be `dp[-2]`. On a one-element list, Python raises `IndexError`.
- At `i = 1`, `dp[-1]` is the **last element** of the list, not "no house." The list is initialized to zeros, so it can accidentally look correct, but it is reading the wrong slot. The guard makes the base case explicit instead of relying on an initial value.

`return dp[-1]` is safe under the given constraints because the array has at least one house. If an empty input were allowed, return `0` before allocating the table.

## Rolling variables: `O(1)` space

Only the previous two entries are ever read, so the whole table is unnecessary:

```python
class Solution:
    def rob(self, nums: list[int]) -> int:
        prev2 = 0  # dp[i - 2]
        prev1 = 0  # dp[i - 1]

        for cash in nums:
            current = max(prev1, cash + prev2)
            prev2, prev1 = prev1, current

        return prev1
```

Before iteration `i`:

```text
prev2 = dp[i - 2]
prev1 = dp[i - 1]
```

Then:

```text
current = max(prev1, cash + prev2)
```

is the same recurrence. The tuple assignment evaluates the right-hand side first, so `prev2` receives the old `prev1`, and `prev1` receives `current`. The initial zeros represent `dp[-2] = dp[-1] = 0`.

This keeps the time at `O(n)` and drops the extra space to `O(1)`.

## Why this is dynamic programming

Two properties make the table valid.

**Optimal substructure.** An optimal selection for houses `0..i` either includes house `i` or it does not:

- If it includes `i`, it cannot include `i - 1`, and the rest must be optimal for `0..i - 2`. If a better selection existed for `0..i - 2`, swapping it in would improve the whole answer.
- If it excludes `i`, it must be optimal for `0..i - 1`. Otherwise a better prefix would improve the whole answer.

**Overlapping subproblems.** The naive recursion is:

```python
def rob(i):
    if i < 0:
        return 0
    return max(nums[i] + rob(i - 2), rob(i - 1))
```

`rob(i - 1)` and `rob(i - 2)` both call `rob(i - 3)`, and so on. The same prefixes are solved again and again. The recursion tree follows:

```text
T(i) = T(i - 1) + T(i - 2)
```

which is Fibonacci-like and exponential (about `O(phi^i)`, bounded above by `O(2^i)`). There are only `i + 1` distinct prefixes, so caching each one collapses the tree to `O(n)` states with one constant-time transition each.

Another way to name the problem: it is the **maximum-weight independent set on a path**. Each house is a vertex, adjacency is an edge, and the task is to choose non-adjacent vertices with maximum total weight. That framing generalises to the circular and tree variants.

## Cost

Let `n = len(nums)`.

| Version | Time | Space |
| --- | ---: | ---: |
| Naive recursion | `O(phi^n)` (~`O(2^n)` upper bound) | `O(n)` stack |
| DP table | `O(n)` | `O(n)` |
| Rolling variables | `O(n)` | `O(1)` |

With `n <= 100`, the table is already fast enough. The rolling version is the cleaner final answer because the recurrence only looks back two steps.

## Edge cases

- **`n == 1`.** The loop runs once, both guards return `0`, and `dp[0] = nums[0]`.
- **`n == 2`.** The second iteration compares `nums[1]` against `dp[0]`, which is `max(nums[0], nums[1])`.
- **Zeros.** A zero-value house can be skipped without changing the total. The recurrence handles it.
- **All houses equal.** The optimal selection alternates houses, and the DP returns the best alternating total.
- **Even/odd sums are not enough.** For `[2, 1, 1, 2]`, even-index sum is `2 + 1 = 3` and odd-index sum is `1 + 2 = 3`, but the optimal is `2 + 2 = 4` (indices `0` and `3`). Non-adjacent does not mean same parity.
- **Empty input.** Not allowed by the constraints; return `0` if the problem is generalised to allow it.
- **Negative values.** Not allowed by the constraints. If they were, decide whether robbing nothing is allowed, because the `0` sentinel would then mean "empty selection" rather than "no houses."
- **Large values.** Python integers do not overflow. In a fixed-width language, use a 64-bit type.

## Mistakes worth naming

**Taking the largest house first.** Greedy chooses `4` in `[1, 1, 2, 4, 3]` and gets `5`, while `1 + 2 + 3 = 6` is better. The blocked neighbours matter more than the single largest value. See [taking the largest house first](../common-mistakes.md#taking-the-largest-house-first).

**Assuming the answer is the better of the even and odd sums.** `[2, 1, 1, 2]` has even sum `3` and odd sum `3`, but the optimal selection is indices `0` and `3`, total `4`. A valid selection can skip a house and change parity. See [assuming the answer is the better of the even and odd sums](../common-mistakes.md#assuming-the-answer-is-the-better-of-the-even-and-odd-sums).

**Reading `dp` at a negative index for the house two steps back.** Without the `i >= 2` guard, `dp[i - 2]` becomes `dp[-2]` at `i = 0`, which raises `IndexError` on a one-element list. At `i = 1`, `dp[-1]` silently reads the last slot. See [reading dp at a negative index for the house two steps back](../common-mistakes.md#reading-dp-at-a-negative-index-for-the-house-two-steps-back).

**Adding `nums[i - 2]` instead of `dp[i - 2]`.** At `i = 4` in `[1, 1, 2, 4, 3]`, that gives `3 + 2 = 5` instead of `3 + 3 = 6`. The partner is the best prefix two steps back, not the single house two steps back. See [adding the house two steps back instead of the best prefix](../common-mistakes.md#adding-the-house-two-steps-back-instead-of-the-best-prefix).

**Treating the skip branch as robbing the previous house.** `dp[i - 1]` is the best total from `0..i - 1`, not `nums[i - 1]`. In `[100, 100, 100, 0]`, `dp[2] = 200` (houses `0` and `2`), while `nums[2] = 100`; using `nums[i - 1]` loses half the answer. See [treating the skip branch as robbing the previous house](../common-mistakes.md#treating-the-skip-branch-as-robbing-the-previous-house).

## To remember

The state is the best total for a prefix:

```text
dp[i] = max cash from houses 0..i
```

At each house there are exactly two choices:

```text
rob i:  nums[i] + dp[i - 2]
skip i: dp[i - 1]
```

Take the larger. The two out-of-range prefixes are `0`, which is safe because the cash values are non-negative. Use `dp[i - 2]` and `dp[i - 1]`, never `nums[i - 2]` or `nums[i - 1]`; the recurrence depends on the best prefix, not on a single neighbouring house. The table is `O(n)` time and `O(n)` space, and the rolling two-variable version is `O(1)` space.

## Variants

- **House Robber II (LeetCode 213).** The houses form a circle, so the first and last houses are adjacent. The optimum must exclude at least one of them. Run the linear DP on `nums[:-1]` and on `nums[1:]`, then take the larger result. Handle a single house separately.
- **House Robber III (LeetCode 337).** The houses form a binary tree. Each node returns two values: the best total if the node is robbed, and the best total if it is skipped. A robbed node can only use its children's skip values; a skipped node can use the better of each child's two values.
