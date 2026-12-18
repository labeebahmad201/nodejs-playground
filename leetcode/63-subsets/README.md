# Subsets: Include or Exclude Each Element

*Every element has two choices: put it in the current subset or leave it out. The recursion tree has one level per element, and each root-to-leaf path is one subset. The index advances after either choice because that element has been decided; the two `dfs(i + 1)` calls are the include branch and the exclude branch, not duplicates.*

Part of the [`leetcode/`](../) section. This is the canonical include/exclude backtracking pattern.

## The problem

> Given an integer array `nums` of **unique** elements, return all possible subsets (the power set).
>
> The solution set must not contain duplicate subsets. Return the solution in any order.

```text
Example 1
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

```text
Example 2
Input: nums = [0]
Output: [[],[0]]
```

The constraints are `1 <= nums.length <= 10`, `-10 <= nums[i] <= 10`, and all elements of `nums` are unique.

The output order is not part of the problem. The include-first code below records the subsets in a different order from the example, which is still accepted.

## The choices are derived, not universal

Backtracking is not a fixed recipe of “take the input numbers and recurse.” The numbers are the data; the choices are the decisions that build one candidate. Those decisions change from problem to problem.

For Subsets, one output is enough to discover them: `[]`. It is not a special case bolted onto the answer. It is the result of excluding every element. `[1,2,3]` is the result of including every element. `[1,3]` shows that `2` can be excluded while later elements are still considered. Together those outputs say: for each element, independently, choose include or exclude.

A tempting model that starts from the values is “choose the next number to add.” That describes ordered selections or permutations, not subsets: it naturally builds sequences, but it does not express the independent decision to leave an element out while continuing to later ones. The output, not the array alone, tells you what the branch should be.

Other problems use the same recursive skeleton with different choices:

- [Generate Parentheses](../14-generate-parentheses/) chooses the next character, `(` or `)`, subject to the balance and budget.
- [Word Break](../56-word-break/) chooses a dictionary word that matches at the current index.
- A permutation problem chooses the next unused element.
- A combination-sum problem chooses the next coin, with reuse.

So the first question in a backtracking solution is not “what do I recurse on?” but “what repeated decision produces exactly one candidate?” Once that decision is named, `i` is its position: here, the next element whose membership is undecided.

## One binary decision per element

For each `nums[i]`, there are exactly two possibilities:

```text
include nums[i]  ->  add it to the current subset, then decide the rest
exclude nums[i]  ->  leave it out, then decide the rest
```

The current subset is the path of choices made so far. At index `i`, the first `i` elements have already been decided, and `nums[i]` is the next undecided element.

For `nums = [1, 2, 3]`, the decision tree is:

```text
[]
├─ include 1: [1]
│  ├─ include 2: [1,2]
│  │  ├─ include 3: [1,2,3]
│  │  └─ exclude 3: [1,2]
│  └─ exclude 2: [1]
│     ├─ include 3: [1,3]
│     └─ exclude 3: [1]
└─ exclude 1: []
   ├─ include 2: [2]
   │  ├─ include 3: [2,3]
   │  └─ exclude 3: [2]
   └─ exclude 2: []
      ├─ include 3: [3]
      └─ exclude 3: []
```

There are `2^3 = 8` leaves, and each leaf is one subset. The empty subset is not a special case: it is the path that excludes all three elements.

## Why `dfs(i + 1)` appears twice

The two calls look identical, but they run with different state:

```python
subset.append(nums[i])
dfs(i + 1)          # include branch: subset contains nums[i]

subset.pop()        # undo the include choice
dfs(i + 1)          # exclude branch: subset does not contain nums[i]
```

At the first call, `nums[i]` is in `subset`. At the second call, `pop()` has removed it, so the same index is explored from the opposite decision. The recursive subtrees are different even though the argument `i + 1` is the same.

The index advances in both branches because the decision about `nums[i]` is complete in both branches. The next decision is about `nums[i + 1]`. Think of `i` as **the next undecided element**, not as the number of elements currently in the subset.

If the exclude branch used `dfs(i)` instead of `dfs(i + 1)`, it would keep deciding the same element forever. If the include branch did not append before its call, the two calls really would be identical.

## The code

```python
class Solution:
    def subsets(self, nums: list[int]) -> list[list[int]]:
        n = len(nums)
        ans = []
        subset = []

        def dfs(i: int) -> None:
            # All n elements have been decided: this path is a complete subset.
            if i >= n:
                ans.append(subset.copy())
                return

            # Include nums[i].
            subset.append(nums[i])
            dfs(i + 1)

            # Undo the include choice before trying the exclude branch.
            subset.pop()
            dfs(i + 1)

        dfs(0)

        return ans
```

The base case uses `i >= n` rather than `i > n`. When `i == n`, every element has been decided; checking `i > n` would first try to read `nums[n]`, which is out of range.

## Trace for `[1, 2]`

```text
dfs(0), subset = []

  include 1 -> subset = [1]
    dfs(1)
      include 2 -> subset = [1,2]
        dfs(2): base -> record [1,2]
      pop -> subset = [1]
      exclude 2
        dfs(2): base -> record [1]

  pop -> subset = []
  exclude 1
    dfs(1)
      include 2 -> subset = [2]
        dfs(2): base -> record [2]
      pop -> subset = []
      exclude 2
        dfs(2): base -> record []
```

The recorded subsets are `[1,2]`, `[1]`, `[2]`, and `[]`. Each path through the decision tree produces one leaf, and no leaf is repeated.

## Why the leaf copy is required

`ans.append(subset)` would store a reference to the same list at every leaf. After the recursion unwinds, `subset` is empty again, so every entry in `ans` would point to that same empty list.

```python
# Wrong: all recorded subsets alias the same mutable list.
ans.append(subset)

# Correct: take a snapshot of the current path.
ans.append(subset.copy())
```

The copy is shallow, which is enough because the elements are integers. If the elements were mutable objects and the subset needed independent nested values, a deeper copy would be required.

## Time and space complexity

Let `n = len(nums)`.

This is the fixed-branching leaf count: `2` choices at each of `n` levels gives `2^n` leaves. Copying `n` values per leaf adds `n * 2^n` work. See [Recursion Tree Complexity](../techniques/recursion-tree-complexity.md) for the general tree-counting method and [the common mistake](../common-mistakes.md#assuming-every-recursion-level-has-the-same-branching-factor) for the shrinking-branching contrast.

It is tempting to multiply "`n` steps per path" by "`2^n` leaves" and call the traversal `O(n * 2^n)`. That counts shared prefixes multiple times. Each root-to-leaf path does make `n` include/exclude decisions, but DFS walks a shared prefix once, not once per leaf.

- **Depth of each path:** `n` decisions, from `i = 0` to `i = n`.
- **Leaves:** `2^n` complete subsets.
- **Recursive calls:** the full binary tree has `2^(n+1) - 1` calls, so `O(2^n)`. Each call and edge is visited once; the tree is not traversed once per leaf.
- **Path updates:** one `append` and one `pop` per internal node, each `O(1)`, so `O(2^n)` total.
- **Copying at each leaf:** `subset.copy()` costs the current subset size. Summing over all subsets, each of the `n` elements appears in half of the `2^n` subsets, so the total copied elements is `n * 2^(n - 1) = Θ(n * 2^n)`.
- **Time:** `O(n * 2^n)`. The traversal itself is `O(2^n)`; the factor of `n` comes from copying and emitting each subset, which is also the total output size.
- **Recursion stack:** `O(n)`.
- **Current subset:** `O(n)`.
- **Output:** `2^n` lists containing `n * 2^(n - 1)` elements total, so `Θ(n * 2^n)`.
- **Auxiliary space excluding the output:** `O(n)`.

If the task were only to traverse the decision tree without recording each leaf's list, it would be `O(2^n)` time and `O(n)` stack space. The `n * 2^n` bound is about producing the answer.

### Concrete example: `nums = [1, 2, 3]`

Here `n = 3`. Each root-to-leaf path makes `3` include/exclude decisions, and there are `2^3 = 8` leaves. The tree has `2^(3+1) - 1 = 15` recursive calls, not `3 * 8 = 24`, because prefixes are shared.

Every leaf runs `subset.copy()`, so each leaf contributes its subset's size:

| Subsets at leaves | Leaves | Elements copied |
| --- | --- | --- |
| `[]` | 1 | 0 |
| `[1]`, `[2]`, `[3]` | 3 | `3 * 1 = 3` |
| `[1,2]`, `[1,3]`, `[2,3]` | 3 | `3 * 2 = 6` |
| `[1,2,3]` | 1 | 3 |
| **Total** | **8** | **12** |

That total is `n * 2^(n - 1) = 3 * 2^2 = 12`. At most `n` elements are copied per leaf, so `n * 2^n = 3 * 8 = 24` is the upper bound, giving `O(n * 2^n)`. Each of the `3` elements appears in `4` of the `8` subsets, which accounts for the `12` copied elements.

The constraints allow `n <= 10`, so `2^10 = 1024` subsets and `n * 2^n` is small.

## Alternative: bitmask enumeration

A subset can also be represented by an `n`-bit mask. Bit `i` says whether `nums[i]` is included:

```python
class Solution:
    def subsets(self, nums: list[int]) -> list[list[int]]:
        n = len(nums)
        ans = []

        for mask in range(1 << n):
            subset = [nums[i] for i in range(n) if mask & (1 << i)]
            ans.append(subset)

        return ans
```

This has the same `O(n * 2^n)` time and output size, with `O(n)` space for the current subset. The recursive version makes the include/exclude decision explicit; the bitmask version makes the subset membership explicit.

## Edge cases

- **One element:** the two leaves are `[]` and `[nums[0]]`.
- **All elements negative:** membership is unrelated to value, so negative numbers work the same way.
- **Empty input:** the constraints require at least one element, but the code handles `nums = []`: `dfs(0)` hits the base case and records `[[]]`.
- **Duplicate values:** the problem guarantees unique elements. If duplicates were allowed, this exact recursion would produce duplicate subsets; the input would need sorting and duplicate-skipping, or a set to deduplicate.
- **Order of output:** any order is valid. Reversing the two branches changes the order, not the set of subsets.
- **Base-case boundary:** use `i >= n` or `i == n`, never `i > n`; `i == n` is already past the last valid index.

## Mistakes worth naming

**Forgetting to pop before the exclude branch.** The exclude branch must start without `nums[i]`. If the include choice is still in `subset`, the second call represents “include it again and continue,” so some subsets are duplicated and others are never generated. See [forgetting to undo the include choice in subset backtracking](../common-mistakes.md#forgetting-to-undo-the-include-choice-in-subset-backtracking).

**Appending `subset` without copying it.** Every answer would reference the same mutable list, which is empty after the recursion unwinds. Use `subset.copy()` or `subset[:]`.

**Using `dfs(i)` in the exclude branch.** Both branches must move to the next element after deciding `nums[i]`. Reusing `i` decides the same element forever.

**Thinking the two `dfs(i + 1)` calls are duplicates.** They are different branches because the mutable state differs: one runs with the element included, the other after it has been popped.

**Forgetting the base case.** Without `i >= n`, the recursion tries to access `nums[i]` past the end. The base case is also the only place a complete subset is recorded.

**Returning from the include branch without restoring the path.** The recursion returns, but the list does not reset itself. Every mutation on the way down needs a matching undo on the way back before the sibling branch.

## To remember

The choices are derived from the output, not universal: here every element gets an independent include/exclude decision. At each index `i`, make that decision, recurse, and undo the include before the exclude branch. Both branches advance to `i + 1` because the element is decided either way. When `i == n`, all elements have been decided, so copy the current path into the answer. The recursion tree has `2^n` leaves and costs `O(n * 2^n)` time and output space, with `O(n)` auxiliary space.
