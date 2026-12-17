# Combination Sum: Reuse Choices Without Repeating Orders

*Subsets taught the first half of the lesson: derive the choices from the output instead of assuming the input values are the choices. Here the output is a multiset, not a set. At each step, choose the next candidate index at or after `startIndex`. Passing `i` allows reuse, while the loop's forward movement prevents the same multiset from appearing in another order.*

Part of the [`leetcode/`](../) section. This is the reuse-and-canonical-order form of backtracking.

> **Revisit later.** ↻ The time complexity is a safe upper-bound analysis, not a tight one; revisit it, especially the copy term.

## The problem

> Given an array of **distinct** integers `candidates` and an integer `target`, return a list of all **unique combinations** of `candidates` where the chosen numbers sum to `target`.
>
> The same number may be chosen from `candidates` an unlimited number of times. Two combinations are unique if the frequency of at least one of the chosen numbers is different.
>
> Return the combinations in any order.

```text
Example 1
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
```

```text
Example 2
Input: candidates = [2,3,5], target = 8
Output: [[2,2,2,2],[2,3,3],[3,5]]
```

```text
Example 3
Input: candidates = [2], target = 1
Output: []
```

The constraints are `1 <= candidates.length <= 30`, `2 <= candidates[i] <= 40`, all elements of `candidates` are distinct, and `1 <= target <= 40`.

## The choices changed from Subsets

In [Subsets](../63-subsets/), the output contains `[]`, `[1,3]`, and `[1,2,3]`. Those outputs reveal that each element has an independent include/exclude decision. The choices are not "pick the next number"; they are "is this element in or out?"

Combination Sum has a different output shape:

- `[2,2,3]` contains `2` twice.
- `[7]` omits `2`, `3`, and `6`.
- `[2,3,2]` is not a new combination; it has the same frequencies as `[2,2,3]`.

So the choices are not include/exclude each candidate once. A candidate can appear zero, one, or many times, and the order inside a combination does not matter. This is a **multiset with a sum constraint**, not a subset of distinct elements.

The target and the reuse rule are part of the choice model. They determine when a path is complete and how many times a candidate can be chosen.

## Canonical order turns a multiset into one path

Because order does not matter, impose an order on the choices. The code uses **nondecreasing candidate index**:

```text
choose candidates[i], then only choose candidates[j] where j >= i
```

Every multiset has exactly one such ordering, so this produces every valid combination once. It is the reason `[2,2,3]` is generated but `[2,3,2]` is not.

The state is:

- `path`: the current multiset.
- `cumSum`: the sum of the current path.
- `startIndex`: the smallest candidate index allowed for the next choice.

`startIndex` is the lower bound for the next decision. It is not the number of elements already chosen, and it is not the target remainder.

## The code

```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        path = []
        ans = []
        n = len(candidates)

        def dfs(start_index: int, cum_sum: int) -> None:
            # Every candidate is positive, so a sum above target can never recover.
            if cum_sum > target:
                return

            # The current path is a complete combination.
            if cum_sum == target:
                ans.append(path.copy())
                return

            # Choose the next candidate at or after start_index.
            for i in range(start_index, n):
                path.append(candidates[i])
                dfs(i, cum_sum + candidates[i])  # i, not i + 1: reuse is allowed
                path.pop()

        dfs(0, 0)
        return ans
```

The cumulative sum avoids re-adding the entire path at every call. Each choice updates the sum in `O(1)`.

## Why `dfs(i)`, not `dfs(i + 1)`

The recursive argument controls reuse:

```python
dfs(i, cum_sum + candidates[i])      # same candidate can be chosen again
dfs(i + 1, cum_sum + candidates[i])  # each candidate can be chosen once
```

For `candidates = [2,3,6,7]` and `target = 7`, passing `i + 1` would forbid another `2` after the first one. It would miss `[2,2,3]`. Passing `i` keeps the current index available, so the next call can choose `2` again.

The loop is what eventually moves to a later candidate. After the child call returns, `path.pop()` removes the last choice, and the parent's `for` loop increments `i` to the next sibling.

Passing `dfs(0, ...)` would restart every branch from the beginning. That generates permutations of the same multiset, such as `[2,3]` and `[3,2]`, which are duplicates here. Passing the parent's `startIndex` instead of the current `i` can also allow earlier choices to reappear. The current index `i` is the correct lower bound for the child.

## How backtracking moves from `[2,2,2]` to `[2,2,3]`

This is the part that can look like the recursion is "jumping back to the first 2." It is not jumping; each frame owns one position in the path and resumes its loop after its child returns.

For `candidates = [2,3,6,7]`, `target = 7`:

```text
dfs(0, 0), path = []
  i=0: append 2 -> [2]
    dfs(0, 2)
      i=0: append 2 -> [2,2]
        dfs(0, 4)
          i=0: append 2 -> [2,2,2]
            dfs(0, 6)
              i=0: 2 -> sum 8 > 7, return
              i=1: 3 -> sum 9 > 7, return
              i=2: 6 -> sum 12 > 7, return
              i=3: 7 -> sum 13 > 7, return
            pop -> [2,2]
          i=1: append 3 -> [2,2,3]
            dfs(1, 7)
              sum == 7 -> record [2,2,3]
            pop -> [2,2]
          i=2, i=3: sums exceed 7, return
        pop -> [2]
      i=1: append 3 -> [2,3]
        ...
```

The third `2` is removed by the `pop()` in the frame that appended it. That frame's loop then advances from `i = 0` to `i = 1`, which chooses `3`. The first `2` is still on the path because only the last choice was undone.

When the whole `[2,2,...]` subtree finishes, the frame holding `[2]` resumes. Its `pop()` removes the second `2`, and its loop advances to `3`, producing the `[2,3]` branch. The `startIndex` passed to that branch is the index of `3`, so it can choose `3` again but cannot go back and choose `2`.

## Why duplicates do not appear

Consider the two orderings of the same multiset:

```text
[2,2,3]  -> indices 0, 0, 1  (nondecreasing)
[2,3,2]  -> indices 0, 1, 0  (decreases at the end)
```

The second ordering is impossible because after choosing index `1` (the `3`), the next call starts at `start_index = 1`. Index `0` is no longer available.

The `for` loop makes the path's indices nondecreasing. Since `candidates` has distinct values, each multiset has exactly one nondecreasing index sequence, so each combination is generated once. The input does not need to be sorted for this argument; the order is by index, not by value. Sorting is still useful as an optimization because it lets the loop `break` once a candidate is too large.

## The index-bound check is not the base case

The commented-out check

```python
if start_index >= n:
    return
```

is not needed. When `start_index >= n`, `range(start_index, n)` is empty, so the loop body never runs and the function returns. There is no `candidates[i]` access outside the loop.

The real base cases are sum-based:

- `cum_sum > target`: prune, because all candidates are positive.
- `cum_sum == target`: record the path and stop, because adding another positive candidate would exceed the target.
- `cum_sum < target` with no candidates left: the empty loop ends the branch.

## Copy the path when the target is reached

At the target, the code records `path.copy()`, not `path`:

```python
ans.append(path.copy())
```

`path` is a mutable list shared across recursive calls. Without the copy, every answer would reference the same list, and after backtracking it would be empty or hold the final state. The copy is a snapshot of the current combination.

## Time and space complexity

> **Time complexity needs a revisit.** The bounds below are safe upper bounds, not a tight count of the valid combinations. Revisit whether the total should stay output-sensitive as `O(search + C * d)` or be tightened further.

Let:

```text
n = len(candidates)
T = target
m = min(candidates)
d = floor(T / m)
```

Unlimited reuse does not mean infinite recursion. Every candidate is positive, so every choice increases `cum_sum` by at least `m`. Once the sum exceeds `T`, the branch is pruned. Therefore every path contains at most `d` numbers.

The constraints guarantee `candidates[i] >= 2`. If zero were allowed, adding it would not increase the sum, so the target-based depth bound would fail; the code would need an additional depth or index guard. Negative candidates would also invalidate the `cum_sum > target` prune, because a later negative value could bring the sum back down.

- **Depth:** at most `d = floor(T / m)` choices.
- **Branching:** at most `n` candidate choices per node.
- **Recursion-tree nodes:** at most `1 + n + n^2 + ... + n^d`. For `n > 1`, this is `O(n^(d + 1))`; for `n = 1`, the tree is a single chain of depth `d`, so the search is `O(d)`.
- **Search time:** `O(n^(d + 1))`, equivalently `O(n^(T/m + 1))`, as a worst-case upper bound for `n > 1`. This counts recursive calls, not copying.
- **Copy/emit time:** if there are `C` valid combinations, `path.copy()` at each recorded leaf costs `O(C * d)`, because each combination has at most `d` elements.
- **Total time:** `O(n^(d + 1) + C * d)`. The copy cost is a separate term; it is not included in the search bound.
- **Coarser bound without `C`:** since `C <= n^d`, the total is at most `O(n^(d + 1) + d * n^d) = O(n^d * (n + d))`, which is also `O(d * n^(d + 1))` for `d >= 1`.
- **Output space:** `O(C * d)`.
- **Recursion stack and current path:** `O(d)` each.
- **Auxiliary space excluding the output:** `O(d)`.

The search bound is loose because many branches are pruned and different nodes have different numbers of available candidates. It is still the useful bound: it explains why "unlimited" reuse is finite. The copy term is separate and depends on how many valid combinations are actually emitted.

For `candidates = [2,3,6,7]` and `target = 7`:

- `n = 4`, `m = 2`, `d = floor(7 / 2) = 3`.
- The search upper bound is `O(4^(3 + 1)) = O(4^4) = O(256)` calls.
- This implementation visits 28 search calls and records 2 combinations: `[2,2,3]` and `[7]`.
- The copy work is separate: `[2,2,3]` copies 3 elements and `[7]` copies 1, for 4 element copies total. The total time includes both the 28 search calls and this `O(C * d)` copy cost.

The bound is intentionally loose, but the shape is right: four candidate choices at each level, with depth capped by the target. The copy term is not part of the `O(n^(d + 1))` search bound.

### Compared with Subsets

| | Subsets | Combination Sum |
| --- | --- | --- |
| One path builds | a subset | a multiset / combination |
| Choice at each step | include or exclude `nums[i]` | choose the next candidate index `>= start_index` |
| Reuse | each element at most once | the same candidate any number of times |
| Order | not part of the problem | ignored; canonicalized by nondecreasing index |
| Depth | `n` | at most `floor(T / m)` |
| Branching | `2` | at most `n` |
| Search time | `O(2^n)` calls | `O(n^(d + 1))` upper bound |
| Copy/output cost | `O(n * 2^n)` total | `O(C * d)` for `C` combinations |
| Total time | `O(n * 2^n)` | `O(n^(d + 1) + C * d)` |

Subsets has a fixed depth because every element is decided exactly once. Combination Sum has a depth controlled by the target and the smallest candidate because a path can keep adding values until the sum reaches the target.

## Mistakes worth naming

**Restarting the loop at `0`.** That generates permutations of the same multiset, such as `[2,3]` and `[3,2]`. Use `start_index` to keep the path in nondecreasing index order. See [confusing combination reuse with restarting the search](../common-mistakes.md#confusing-combination-reuse-with-restarting-the-search).

**Passing `i + 1` when reuse is allowed.** That treats each candidate as usable once and misses combinations such as `[2,2,3]` and `[2,2,2,2]`.

**Passing the parent's `start_index` instead of `i`.** The child should start at the index of the candidate just chosen. Otherwise it can go back to earlier candidates and create duplicate orderings.

**Forgetting `path.pop()` after the recursive call.** The next sibling branch would start with the previous choice still in the path, so combinations are duplicated or contain the wrong elements.

**Appending `path` without copying it.** Every answer references the same mutable list, which changes as the recursion unwinds. Use `path.copy()` or `path[:]`.

**Checking `cum_sum >= target` before recording equality.** The equality case is a valid combination and must be recorded; only `cum_sum > target` should be pruned.

**Forgetting to prune `cum_sum > target`.** With positive candidates, the recursion would keep adding values without a sum-based stopping point. The prune is what makes unlimited reuse finite.

**Recomputing the sum from the whole path at every call.** That adds an unnecessary `O(d)` factor per node. Pass the cumulative sum forward instead.

## To remember

The output is a multiset, so the choices are "which candidate comes next, and may I choose it again?" Keep the path's candidate indices nondecreasing with `start_index`; call `dfs(i, ...)` to allow reuse; prune when the sum exceeds the target; record a copy when it equals the target. The target and the smallest candidate cap the recursion depth at `d = floor(target / min(candidates))`. The search is `O(n^(d + 1))`, and copying the `C` valid combinations adds `O(C * d)`, so total time is `O(n^(d + 1) + C * d)` with `O(d)` auxiliary space.
