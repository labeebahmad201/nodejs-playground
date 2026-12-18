# Jump Game: Walk the Goal Backward from the Last Index

*Taking the largest jump from index 0 is a guess: it can overshoot the only useful stepping stone. Reverse the question. The last index is the first goal; scan left for any index whose maximum jump can reach that goal. When one can, make it the new goal, because reaching it is now enough to reach the end. If the goal walks all the way back to index 0, a path exists.*

Part of the [`leetcode/`](../) section. This is the backward-reachability counterpart to [Greedy Elimination](../techniques/greedy-elimination.md): an index is skipped only after proving it cannot reach the current goal or any later good index.

## The problem

> You are given an integer array `nums`. You are initially positioned at the array's first index, and each element in the array represents your maximum jump length at that position.
>
> Return `true` if you can reach the last index, or `false` otherwise.

```text
Example 1
Input: nums = [2,3,1,1,4]
Output: true
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.
```

```text
Example 2
Input: nums = [3,2,1,0,4]
Output: false
Explanation: You will always arrive at index 3 no matter what.
             Its maximum jump length is 0, so it is impossible to reach the last index.
```

The constraints are `1 <= nums.length <= 10^4` and `0 <= nums[i] <= 10^5`.

Problem link: [Jump Game](https://leetcode.com/problems/jump-game/) (LeetCode 55).

## First instinct: always take the biggest jump

From index `0`, a tempting greedy rule is to jump as far as `nums[i]` allows and repeat:

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        i = 0
        while i < len(nums) - 1:
            if nums[i] == 0:
                return False
            i += nums[i]
        return True
```

The appeal is that a larger jump covers more distance. The flaw is that **where you land matters as much as how far you go**. A maximum jump can skip over the only index with enough capacity to continue.

Consider `[2, 3, 0, 0, 4]`:

```text
index:  0   1   2   3   4
nums:   2   3   0   0   4

max jump from 0:   0 --2 steps--> 2 (nums[2] = 0, stuck)
smaller jump:      0 --1 step---> 1 --3 steps--> 4
```

The array is reachable, but the max-jump walk returns `False`: it lands on the `0` at index `2`, while jumping only `1` step to index `1` leads to the end.

The official `False` example `[3, 2, 1, 0, 4]` also traps the max jump from `0` at the zero on index `3`. That example is genuinely unreachable, but it is not proof that max-jump greedy is safe. `[2, 3, 0, 0, 4]` is the stronger test: the max jump fails even though a valid route exists.

Trying every jump length from every index does work, but it explores a branching path tree. It is exponential in the worst case, and memoizing visited indices only improves it to `O(n^2)`. There is a linear way that does not choose a jump from the front at all.

## Reverse the question: move the goal backward

Instead of choosing which index to land on next, start at the index we already want to reach:

```text
goal = n - 1
```

The last index is trivially a valid goal: if you are there, you have reached the end. Now ask a different question:

> Which earlier index has enough jump capacity to reach the current goal?

For a candidate `k < goal`, the distance to the goal is `goal - k`. Index `k` can reach the goal when:

```python
goal - k <= nums[k]
```

If that holds, `k` can jump to `goal`, and `goal` is already known to lead to the end. So `k` also leads to the end. Move the goalposts left:

```text
goal = k
```

Keep scanning left. If the goal ever becomes `0`, then index `0` can reach a chain of good indices ending at `n - 1`, so return `True`. If the scan ends with `goal` still greater than `0`, no index in the scanned suffix could create a bridge back to the start, so return `False`.

This is not hoping that a jump works out. Each time `goal` moves to `k`, the condition has proved that the step `k -> goal` is legal. The algorithm builds the path backward, one guaranteed jump at a time.

## Trace of `[2, 3, 1, 1, 4]`

Start with `goal = 4` and scan left:

```text
goal = 4
k = 3: 4 - 3 = 1 <= nums[3] = 1  -> goal = 3
k = 2: 3 - 2 = 1 <= nums[2] = 1  -> goal = 2
k = 1: 2 - 1 = 1 <= nums[1] = 3  -> goal = 1
k = 0: 1 - 0 = 1 <= nums[0] = 2  -> goal = 0
return True
```

The backward chain found here is:

```text
0 -> 1 -> 2 -> 3 -> 4
```

Every step is legal because each index's value is a maximum and can be used for any shorter jump. The example's `0 -> 1 -> 4` route is another valid chain; the algorithm only needs to find one.

## Trace of the unreachable example `[3, 2, 1, 0, 4]`

```text
goal = 4
k = 3: 4 - 3 = 1 <= nums[3] = 0?  no
k = 2: 4 - 2 = 2 <= nums[2] = 1?  no
k = 1: 4 - 1 = 3 <= nums[1] = 2?  no
k = 0: 4 - 0 = 4 <= nums[0] = 3?  no
goal stays 4
return False
```

No index can reach the last index directly, so the goal never moves. The zero at index `3` stops every route before it, and no earlier index has enough capacity to jump over it to index `4`.

## Trace of `[2, 3, 0, 0, 4]`

This is the max-jump counterexample, now solved backward:

```text
goal = 4
k = 3: 4 - 3 = 1 <= 0?  no
k = 2: 4 - 2 = 2 <= 0?  no
k = 1: 4 - 1 = 3 <= 3?  yes -> goal = 1
k = 0: 1 - 0 = 1 <= 2?  yes -> goal = 0
return True
```

The goal moves from `4` to `1`, then from `1` to `0`. That encodes the route `0 -> 1 -> 4`, which is exactly the smaller first jump that max-jump greedy missed.

## Why skipping a failed index is safe

The key invariant is:

> After all indices greater than `k` have been processed, `goal` is the leftmost index in that scanned suffix that can reach the end.

Initially the scanned suffix is just the last index, so `goal = n - 1` satisfies the invariant.

Now consider `k`:

- If `goal - k <= nums[k]`, index `k` can jump directly to `goal`. Since `goal` can reach the end, `k` can too. Because `k < goal`, `k` becomes the new leftmost good index, so setting `goal = k` preserves the invariant.
- If `goal - k > nums[k]`, index `k` cannot reach `goal`. Every good index in the scanned suffix is at least `goal`, so reaching any other good index would require an even longer jump than reaching `goal`. Therefore `k` cannot reach the end through any chain, and skipping it is safe.

When the scan is done, `goal` is the leftmost index in the whole array that can reach the end. The start can reach the end if and only if `goal == 0`.

## The code

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        n = len(nums)
        goalIndex = n - 1
        k = goalIndex - 1

        while k >= 0:
            # Accept consecutive indices that can reach the current goal,
            # moving the goal left each time.
            while k >= 0 and goalIndex - k <= nums[k]:
                goalIndex = k
                k = goalIndex - 1

            # The inner loop stopped because k failed the reachability
            # test or went past 0. Move on to the next candidate to the left.
            k -= 1

        return goalIndex == 0
```

The two variables have separate jobs:

- `goalIndex` is the current leftmost index known to lead to the end.
- `k` is the candidate scanner moving left.

When `k` succeeds, `goalIndex` becomes `k` and `k` is reset to one position before the new goal. When `k` fails, the inner loop exits and the outer `k -= 1` moves past it. If the inner loop stopped because `k` went below `0`, that final decrement is harmless.

The nested loops can look quadratic, but they are not: `k` only moves left and each index is tested a constant number of times. The total work is `O(n)`.

### The same scan as a single loop

The nested version is doing a single right-to-left pass. It can be written more directly as:

```python
class Solution:
    def canJump(self, nums: list[int]) -> bool:
        goal = len(nums) - 1

        for k in range(len(nums) - 2, -1, -1):
            if goal - k <= nums[k]:
                goal = k

        return goal == 0
```

Both versions make the same decision at every index. The `for` loop simply avoids managing the inner loop and the extra `k -= 1`.

## Why the comparison is `goal - k <= nums[k]`

`nums[k]` is a **maximum** jump length, not an exact jump requirement. To reach `goal` from `k`, the required jump length is `goal - k`, and any value from `1` to `nums[k]` is allowed. Therefore the test is an inequality, not equality:

- `goal - k <= nums[k]` is correct.
- `goal - k == nums[k]` rejects valid overshoot. For `[3, 0, 0]`, index `0` has distance `2` to the goal and capacity `3`; it can choose to jump `2` steps even though it could jump `3`, so the answer is `True`.
- `goal - k < nums[k]` rejects valid exact landings. For `[1, 1, 0]`, index `1` has distance `1` and capacity `1`; that exact jump reaches the end, so the answer is `True`.
- `goal <= nums[k]` compares capacity with the absolute index rather than the distance. For `[2, 3, 0, 0, 4]`, at `k = 1` and `goal = 4`, the distance is `3` and `nums[1] = 3`; comparing `3 >= 4` would wrongly reject it.

## Cost

Let `n = len(nums)`.

- **Time:** `O(n)`. Every index is examined once while `k` moves from `n - 2` down to `-1`. The nested version has the same bound because `k` never moves right.
- **Extra space:** `O(1)` for `goal`, `k`, and the loop variables.
- **Input mutation:** none; `nums` is only read.
- **Brute force comparison:** trying every jump path is exponential in the worst case; memoized reachability is `O(n^2)`.

## Edge cases

- **Single element `[0]`:** `goal = 0` and `k = -1`, so the loop does not run and the return is `True`; you are already at the last index.
- **Zero at the start:** `[0, 1]` returns `False` because index `0` cannot reach index `1`; `[0]` is `True` because it is already the last index.
- **Last element is `0`:** that does not matter; the last index does not need to jump anywhere. `[1, 1, 0]` returns `True`.
- **All zeros with `n > 1`:** no index can move, so the answer is `False`.
- **All ones:** the goal walks back one index at a time to `0`, so the answer is `True`.
- **Exact-capacity jumps:** `[1, 1, 0]` requires accepting `distance == nums[k]`; the test is `<=`, not `<`.
- **Overshooting capacity:** `[3, 0, 0]` is reachable because index `0` may jump only `2` of its allowed `3` steps.
- **Zero in the middle:** `[2, 0, 0]` is reachable because index `0` jumps directly to the end; `[1, 0, 1]` is not.
- **Max-jump trap:** `[2, 3, 0, 0, 4]` is `True` even though jumping the maximum from index `0` lands on a zero.
- **Very large jump values:** values larger than the remaining distance are fine; the algorithm only asks whether the capacity is at least the distance.
- **Small `n`:** `n == 1` returns `True`; `n == 2` depends only on whether `nums[0] >= 1`.
- **Empty input:** outside the official constraints (`n >= 1`); the code returns `False` because `goalIndex` is `-1`.

## Mistakes worth naming

**Taking the largest jump from every index.** A larger jump can skip the only useful stepping stone. `[2, 3, 0, 0, 4]` is reachable, but max-jump greedy jumps `0 -> 2` and gets stuck. See [taking the largest jump from every index](../common-mistakes.md#taking-the-largest-jump-from-every-index).

**Requiring an exact jump length.** `nums[k]` is a maximum. Using `==` rejects overshoot (`[3, 0, 0]`), and using `<` rejects an exact landing (`[1, 1, 0]`). See [requiring an exact jump in the backward scan](../common-mistakes.md#requiring-an-exact-jump-in-the-backward-scan).

**Comparing capacity to the absolute goal index.** The required jump is `goal - k`, not `goal`. At index `1` with goal `4`, you need `3` steps, not `4`.

**Returning `True` just because the scan finished.** The loop always finishes; the result is `True` only if `goalIndex` actually reached `0`. Returning `True` unconditionally accepts unreachable inputs such as `[3, 2, 1, 0, 4]`.

**Forgetting `k = goalIndex - 1` after moving the goal.** If `k` is not reset to the position just left of the new goal, the inner loop keeps testing the same index and does not make progress.

**Forgetting `k -= 1` after a failed candidate.** In the nested version, if `k` stays on an index that cannot reach the goal, the outer loop repeats forever. The outer decrement is what advances past failures.

**Using brute force or DP when the scan is linear.** Trying every path is exponential, and memoized reachability is `O(n^2)`. The backward goal scan needs only `O(n)` time and `O(1)` space.

## To remember

Do not choose a jump from the start and hope it lands well. Start with `goal = n - 1` and scan backward. An index `k` can join the chain whenever `goal - k <= nums[k]`; then make `goal = k`. Indices that fail cannot reach the current goal or any later good index, so they can be skipped safely. The answer is `True` exactly when the goal reaches `0`. The scan is `O(n)` time and `O(1)` space.
