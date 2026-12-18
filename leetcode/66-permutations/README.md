# Permutations: Fill Each Position With an Unused Value

*The output is an ordered arrangement of every input value, with no repeats. That tells us the choice at each step: pick one value that has not been used yet. The path records the chosen order, `selected` tracks what is no longer available, and length `n` marks a complete permutation.*

Part of the [`leetcode/`](../) section. This is backtracking over remaining choices rather than a fixed include/exclude decision.

## The problem

> Given an array `nums` of distinct integers, return all possible permutations. You can return the answer in any order.

```text
Example 1
Input: nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
```

```text
Example 2
Input: nums = [0,1]
Output: [[0,1],[1,0]]
```

```text
Example 3
Input: nums = [1]
Output: [[1]]
```

The constraints are `1 <= nums.length <= 6`, `-10 <= nums[i] <= 10`, and all elements of `nums` are distinct.

## The choices are derived from the output

The output `[2,1,3]` is enough to see what the choices must be:

- The first position can be any value.
- After choosing `2`, the next position can be `1` or `3`, not `2`.
- After choosing `2,1`, the last position must be `3`.
- A permutation is complete only when every value has been used exactly once.

So each step chooses **one unused value for the next position**. The array is not a list of fixed decisions; the `selected` set and the output's no-repeat rule decide which values are still available.

In particular, a choice can move backward in the input indices. `[2,1,3]` chooses index `1` and then index `0`, so an index suffix such as `start_index` would be wrong here. Permutation order is the answer itself, so it cannot be canonicalized away.

## State: path and selected

The recursion carries two pieces of mutable state:

- `path`: the values chosen so far, in order.
- `selected`: the set of values already in `path`.

The invariant is that `selected` contains exactly the values in `path`. At a call:

- If `len(path) == n`, every value has been used, so the path is one full permutation.
- Otherwise, loop through `nums` and skip values already in `selected`.
- For each unused value, add it to both `path` and `selected`, recurse, then undo both changes.

The set is what makes "is this value already used?" an average `O(1)` lookup. Checking `num in path` would scan the current path every time.

## The code

```python
class Solution:
    def permute(self, nums: list[int]) -> list[list[int]]:
        n = len(nums)
        ans = []
        path = []
        selected = set()

        def dfs() -> None:
            if len(path) == n:
                ans.append(path.copy())
                return

            for num in nums:
                if num in selected:
                    continue

                path.append(num)
                selected.add(num)

                dfs()

                path.pop()
                selected.remove(num)

        dfs()
        return ans
```

The two updates before the recursive call have two matching undos after it. `path.pop()` restores the order; `selected.remove(num)` makes the value available to sibling branches again.

## Why `path.copy()` is required

At a complete leaf, the code records:

```python
ans.append(path.copy())
```

`path` is the same mutable list for the whole search. Without the copy, every answer would contain a reference to that one list, and after backtracking all entries would point to the final empty list. The copy takes a snapshot of the current ordered permutation.

## Decision tree for `nums = [1, 2, 3]`

```text
[]
├─ choose 1
│  ├─ choose 2
│  │  └─ choose 3 -> [1,2,3]
│  └─ choose 3
│     └─ choose 2 -> [1,3,2]
├─ choose 2
│  ├─ choose 1
│  │  └─ choose 3 -> [2,1,3]
│  └─ choose 3
│     └─ choose 1 -> [2,3,1]
└─ choose 3
   ├─ choose 1
   │  └─ choose 2 -> [3,1,2]
   └─ choose 2
      └─ choose 1 -> [3,2,1]
```

There are `3! = 6` leaves. The root has 3 choices, each child has 2, and the last level has 1: `3 * 2 * 1`.

## How backtracking moves from `[1,2,3]` to `[1,3,2]`

Trace the first branch:

```text
dfs(), path=[], selected={}
  num=1: path=[1], selected={1}
    dfs()
      num=2: path=[1,2], selected={1,2}
        dfs()
          num=3: path=[1,2,3], selected={1,2,3}
            dfs(): len(path) == 3 -> record [1,2,3]
          path.pop() -> [1,2]
          selected.remove(3) -> {1,2}
        next num in this frame: loop ends
      path.pop() -> [1]
      selected.remove(2) -> {1}
      next num=3: path=[1,3], selected={1,3}
        dfs()
          num=1 is selected -> skip
          num=2 is unused -> path=[1,3,2], selected={1,2,3}
            dfs(): len(path) == 3 -> record [1,3,2]
          undo both -> [1,3], {1,3}
```

The second permutation does not come from restarting the first branch. When the `[1,2,3]` leaf returns, the frame holding `[1,2]` pops `3`; the frame holding `[1]` pops `2` and its `for` loop advances to `3`. Now `1` is still selected, `3` becomes the second value, and `2` is the only unused value left for the last position.

## Why `selected` stores values

The problem guarantees that all `nums` values are distinct, so a value uniquely identifies an element. A set of values is therefore enough; no index mapping is needed.

An index-based version uses a boolean array instead:

```python
used = [False] * n

for i, num in enumerate(nums):
    if used[i]:
        continue
    used[i] = True
    path.append(num)
    dfs()
    path.pop()
    used[i] = False
```

Both versions have the same state and the same `O(1)` lookup. If `nums` could contain duplicates, a value set would block every copy of a repeated value; the problem's distinctness constraint is what makes the value-based set correct.

## Edge cases

- **`n = 1`:** the only path is `[nums[0]]`, so the result is `[[nums[0]]]`.
- **`n = 0`:** outside the official constraints. The code sees `len(path) == 0 == n` at the root and returns `[[]]`, the one empty permutation.
- **Negative values:** no special handling is needed; the set checks equality and membership, not order or magnitude.
- **Duplicate values:** not allowed by the constraints. A value set would treat duplicate copies as the same used value; index-based state would be needed for index permutations, or sorting and duplicate-skipping for unique value permutations.

## Is `selected` supposed to be a parameter?

The closure owns `path` and `selected`, and that is a normal way to write backtracking. Passing `selected` as a parameter does not by itself make the function pure:

- Passing the same set and mutating it is still shared mutable state, so `add`/`remove` must still be undone.
- Passing a fresh copy to each child gives independent state and no explicit remove, but copying the set costs `O(n)` per branch.
- Keeping the set in the closure and restoring it with `remove` keeps the operations average `O(1)` and keeps the invariant local.

The important property is not whether the variable is in the parameter list. It is that every mutation on the way down is undone on the way back before the next sibling branch.

## Time and space complexity

Let `n = len(nums)`.

This is the shrinking-branching leaf count: the first position has `n` choices, the next `n - 1`, and so on, giving `n!` leaves. Each leaf copies `n` values, so copying costs `n * n!`. See [Recursion Tree Complexity](../techniques/recursion-tree-complexity.md) for the general tree-counting method and [the common mistake](../common-mistakes.md#assuming-every-recursion-level-has-the-same-branching-factor) for the fixed-branching contrast.

- **Leaves:** `n!` complete permutations.
- **Nodes at depth `k`:** `n! / (n - k)!`, for `0 <= k <= n`.
- **Work per non-leaf node:** the loop scans all `n` values and does an average `O(1)` set lookup for each.
- **Search/loop time:** `n * (1 + n + n(n - 1) + ... + n!) = O(n * n!)`.
- **Copy time at leaves:** `n!` leaves each copy a path of length `n`, which is `O(n * n!)`.
- **Total time:** `O(n * n!)` on average, assuming average `O(1)` set operations.
- **Output space:** `n!` lists of length `n`, so `O(n * n!)`.
- **Auxiliary space excluding the output:** `O(n)` for the recursion stack, `path`, and `selected`.

The `n * n!` time is also a lower bound for producing the output: there are `n!` permutations, and each one has `n` elements, so any algorithm that materializes all of them must write `n * n!` values.

For the maximum `n = 6`:

```text
n! = 720 permutations
720 * 6 = 4,320 output elements
```

If only the number of permutations were needed, it would be `n!` and no enumeration would be necessary. This problem asks for the actual permutations, so the output dominates.

## Compared with Subsets and Combination Sum

| | Subsets | Combination Sum | Permutations |
| --- | --- | --- | --- |
| What a path builds | a subset | a multiset of values summing to target | an ordered arrangement of all values |
| Choice at each step | include/exclude `nums[i]` | next candidate index `>= start_index` | any unused value for the next position |
| Reuse | no | yes, with nondecreasing indices | no |
| Order matters? | no | no; canonicalized by index | yes |
| Depth | `n` | at most `floor(target / min(candidates))` | `n` |
| Branching | `2` | at most `n` | `n`, then `n - 1`, then `n - 2`, ... |
| Leaves | `2^n` | at most exponential in the target | `n!` |
| Copy cost | `O(n)` per subset | `O(d)` per combination | `O(n)` per permutation |

The same backtracking skeleton appears in all three: choose, recurse, undo, then try the next choice. The decisions are different because the desired output is different. Subsets chooses membership; Combination Sum chooses an index with reuse and ignores order; Permutations chooses any unused value and makes order the result.

## Mistakes worth naming

**Forgetting to remove the value from `selected`.** `path.pop()` alone leaves the value marked as used. Later branches skip it and miss permutations. See [forgetting to undo the selected set in permutation backtracking](../common-mistakes.md#forgetting-to-undo-the-selected-set-in-permutation-backtracking).

**Appending `path` without copying it.** Every entry in `ans` references the same list, which is empty after the search unwinds. Use `path.copy()` or `path[:]`.

**Forgetting `path.pop()`.** The path grows across sibling branches, so `len(path)` no longer represents the current depth and the recursion produces wrong or missing permutations.

**Adding to `path` before marking `selected`, or undoing only one of them.** The two structures must stay in sync: append and add together, then pop and remove together.

**Using `n` choices at every level.** That treats every value as still available and gives `n^n` leaves. The branching factor shrinks to `n - 1`, `n - 2`, ..., `1`, so the leaf count is `n!`. See [assuming every recursion level has the same branching factor](../common-mistakes.md#assuming-every-recursion-level-has-the-same-branching-factor).

**Using a monotonic `start_index`.** That is for combination problems where order is ignored. Permutations must allow an earlier index later, as in `[2,1,3]`.

**Relying on value membership with duplicate inputs.** A set of values blocks both copies of a duplicate. This problem guarantees distinct values; if duplicates were allowed, you would use indices or sort and skip duplicate choices.

**Checking `num in path` in the loop.** It is correct but scans the path each time, adding an `O(n)` lookup cost per candidate. The `selected` set makes the check average `O(1)`.

**Passing a new copy of `selected` for every child without need.** It is not wrong, but it is more space and copying work than mutating and restoring a single set. Keep the state explicit and undo it reliably.

## To remember

A permutation is an ordered arrangement of all `n` distinct values. At each position choose any value not in `selected`; record when `path` has all `n`; then undo both `path` and `selected` before the sibling choice. The decision tree has `n!` leaves, and copying each length-`n` permutation makes the time and output `O(n * n!)`, with `O(n)` auxiliary space.
