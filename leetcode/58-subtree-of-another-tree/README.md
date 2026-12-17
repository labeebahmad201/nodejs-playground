# Subtree of Another Tree: Search for a Candidate Node, Then Run Same Tree

*Existence wraps a structural equality check. The outer recursion asks "is there a node below here whose subtree equals `subRoot`?" It tests the current node as a candidate, then `or`s the two child searches. The helper `sameTree` asks "are these two subtrees identical?" and `and`s the value and both child comparisons. The search is an **OR over candidate nodes**; verification is an **AND over structure**.*

Part of the [`leetcode/`](../) section. The verification helper is the same predicate as [Same Tree](../35-same-tree/); the new piece is the search that finds a candidate root. It uses the same tree-DFS shape as the other tree problems, but returns a boolean about the presence of a match.

## The problem

> Given the roots of two binary trees `root` and `subRoot`, return `true` if there is a subtree of `root` with the same structure and node values of `subRoot` and `false` otherwise.
>
> A subtree of a binary tree `tree` is a tree that consists of a node in `tree` and all of this node's descendants. The tree `tree` could also be considered as a subtree of itself.

```text
Example 1
Input:  root = [3, 4, 5, 1, 2], subRoot = [4, 1, 2]
Output: true
```

```text
      root:        3              subRoot:    4
                 / \                       / \
                4   5                     1   2
               / \
              1   2
```

```text
Example 2
Input:  root = [3, 4, 5, 1, 2, null, null, null, null, 0], subRoot = [4, 1, 2]
Output: false
```

```text
      root:        3              subRoot:    4
                 / \                       / \
                4   5                     1   2
               / \
              1   2
                 /
                0
```

The constraints are `1 <= number of nodes in root <= 2000`, `1 <= number of nodes in subRoot <= 1000`, and `-10^4 <= Node.val <= 10^4`.

Problem link: [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) (LeetCode 572).

## What counts as a subtree

A subtree is **one node and every descendant below it**. It is not an arbitrary connected piece and not a set of matching values.

In Example 1, the candidate at node `4` has:

- left child `1` with no children,
- right child `2` with no children,

which matches `subRoot` exactly. The answer is `true`.

In Example 2, the node `4` still matches by value, but its right child `2` has a left child `0`. `subRoot`'s `2` is a leaf. The structures differ at that position, so the candidate fails. No other node has value `4`, so the answer is `false`.

The value match at a node is only a reason to test that node. It is never proof that the whole subtree matches, and a failed candidate does not mean the rest of the tree has no match.

## The two questions

The solution is easier to follow when the two recursions are named separately.

### 1. `sameTree(node1, node2)`: are these two subtrees identical?

This is the [Same Tree](../35-same-tree/) check:

```text
both None                    -> true
exactly one None             -> false
values differ                -> false
otherwise                    -> values match and
                                sameTree(left children) and
                                sameTree(right children)
```

The two `None` checks are a pair. The first handles two empty trees and returns `True`. The second is reached only when at most one side is empty, so it now means exactly one side is empty, which is a structural mismatch. See [Same Tree](../35-same-tree/) for why that guard order matters.

The combination is `and`: every corresponding position must agree.

### 2. `dfs(node)`: does `node` or any descendant contain a subtree equal to `subRoot`?

The contract is:

> Return `true` exactly when some node inside the subtree rooted at `node` has a subtree identical to `subRoot`.

That gives three cases:

- `node is None`: there is no node here, so return `False`.
- The current node is a candidate: if `node.val == subRoot.val` and `sameTree(node, subRoot)` is `True`, return `True`.
- Otherwise the match must be below: return `dfs(node.left) or dfs(node.right)`.

The search combines with `or`: one matching subtree anywhere below is enough.

The `subRoot is None` check in the code is defensive. Under the problem constraints `subRoot` always has at least one node, so the branch never triggers. If empty trees were allowed, the convention would need to be decided; this code treats an empty `subRoot` as a subtree of every tree.

## The code

```python
class Solution:
    def sameTree(self, node1: TreeNode | None, node2: TreeNode | None) -> bool:
        if node1 is None and node2 is None:
            return True

        if node1 is None or node2 is None:
            return False

        if node1.val != node2.val:
            return False

        # Both current nodes match; both pairs of children must match too.
        return self.sameTree(node1.left, node2.left) and self.sameTree(node1.right, node2.right)

    def isSubtree(self, root: TreeNode | None, subRoot: TreeNode | None) -> bool:
        def dfs(node: TreeNode | None) -> bool:
            if subRoot is None:
                return True

            if node is None:
                return False

            if node.val == subRoot.val:
                if self.sameTree(node, subRoot):
                    return True

            # This candidate failed (or never matched). Keep searching below.
            return dfs(node.left) or dfs(node.right)

        return dfs(root)
```

The candidate block can be written more compactly as:

```python
if node.val == subRoot.val and self.sameTree(node, subRoot):
    return True
```

The `and` short-circuits: `sameTree` is only called when the root values match. Keeping the nested `if` makes the "try this candidate, then fall through" shape more visible.

## Why the candidate check must fall through

This is the common bug to avoid:

```python
# Wrong
if node.val == subRoot.val:
    return self.sameTree(node, subRoot)
```

If the root values match but `sameTree` returns `False`, that only means **this candidate** failed. Its descendants can still contain a matching subtree. Returning `sameTree`'s result immediately ends the entire search with `False`.

Take:

```text
root = [1, 1, 1]        subRoot = [1]

    1
   / \
  1   1
```

At the root, `1 == 1`, so the candidate check runs. `sameTree(root, subRoot)` is `False` because the root has two children and `subRoot` is a single node. An early return would report `False` and never visit the children.

But either leaf is a single-node subtree equal to `subRoot`, so the correct answer is `True`.

A deeper example:

```text
root = [1, 2, 1, null, null, 2]      subRoot = [1, 2]

      1
     / \
    2   1
       /
      2
```

At the root, `1 == 1`, but `sameTree` fails: the root has a right child, while `subRoot` has only a left child `2`. The right child of the root is `1` with a left child `2`, which is an exact match. Returning the failed candidate's result would miss it. The search must continue to the children.

The rule is:

```text
candidate succeeds  -> return True
candidate fails     -> search the children
```

## Dry run

### Example 1: match at the left child

`root = [3, 4, 5, 1, 2]`, `subRoot = [4, 1, 2]`.

```text
dfs(3):
    3 != 4 -> candidate skipped
    dfs(4) or dfs(5)

dfs(4):
    4 == 4 -> sameTree(4, 4)
        values match
        left:  sameTree(1, 1) -> both leaves -> True
        right: sameTree(2, 2) -> both leaves -> True
        True and True -> True
    -> True
```

The `or` at the root stops after `dfs(4)` returns `True`; the right subtree at `5` is not visited.

### Example 2: the candidate fails, then the search continues

`root = [3, 4, 5, 1, 2, null, null, null, null, 0]`, `subRoot = [4, 1, 2]`.

```text
dfs(3):
    3 != 4 -> dfs(4) or dfs(5)

dfs(4):
    4 == 4 -> sameTree(4, 4)
        left:  sameTree(1, 1) -> True
        right: sameTree(node 2 with left 0, leaf 2)
               the `0` exists on one side only -> False
        True and False -> False
    candidate failed -> dfs(1) or dfs(2)

dfs(1): 1 != 4 -> both children are None -> False
dfs(2): 2 != 4 -> children do not match -> False
```

No candidate succeeds, so the result is `False`.

## Short-circuiting: `or` does not check both children

The final line is:

```python
return dfs(node.left) or dfs(node.right)
```

Python evaluates `or` from left to right. If `dfs(node.left)` returns `True`, the whole expression is already `True`, so `dfs(node.right)` is **not called**. The explicit version is equivalent:

```python
if dfs(node.left):
    return True
if dfs(node.right):
    return True
return False
```

The commented-out `if dfs(node.left) or dfs(node.right): return True` also short-circuits the same way. It is just more verbose than returning the `or` expression directly.

The only way both child searches run is if they are evaluated separately first:

```python
left = dfs(node.left)
right = dfs(node.right)   # runs even when left is True
return left or right
```

That version is still correct because the result is an `or`, but it does wasted work after a left match. The short-circuiting `return dfs(node.left) or dfs(node.right)` avoids that.

## Why `and` inside a candidate and `or` across candidates

The two operators match the two questions:

| Question | Operator | Why |
| --- | --- | --- |
| Are these two subtrees identical? | `and` | Every position must match; one mismatch rejects the candidate. |
| Is there a matching subtree anywhere below? | `or` | One successful candidate is enough; failed candidates do not reject the rest. |

This is the same search-and-verify shape as searching for a substring: try candidate positions and return true on the first verification that succeeds.

For side-by-side propagation diagrams — `False` returning early and rising in Same Tree versus `True` returning early on the first match here — see [How True and False move through the recursion](../35-same-tree/README.md#how-true-and-false-move-through-the-recursion).

## Cost

Let:

- `n` = number of nodes in `root`,
- `m` = number of nodes in `subRoot`,
- `h_root` and `h_sub` be their heights.

- `sameTree` visits at most `m` matching pairs per candidate, stopping early on a mismatch.
- `dfs` visits each node of `root` once as a candidate.
- In the worst case, many nodes have the same value as `subRoot`'s root and each calls `sameTree`, giving `O(n * m)` time.
- Space is the recursion stack: `O(h_root + h_sub)` while a candidate check is nested inside the outer DFS. For skewed trees that is `O(n + m)`; for balanced trees it is `O(log n + log m)`. No auxiliary arrays, sets, or copies are used.

With at most `2000` nodes in `root` and `1000` in `subRoot`, the worst-case `O(n * m)` is bounded by about `2,000,000` node-pair checks and is fine.

A skewed tree of depth near `2000` can exceed Python's default recursion limit, so an iterative search or a raised recursion limit may be needed in production settings.

## If the constraints were larger

The `O(n * m)` bound comes from testing `sameTree` at many candidates. A linear-time alternative serializes each tree in preorder with explicit markers for missing children, then searches for `subRoot`'s encoding as a substring of `root`'s encoding using KMP or a rolling hash. With token separators, every complete subtree encoding is contiguous and self-delimiting, so a substring match corresponds to a subtree match. That costs `O(n + m)` time and `O(n + m)` space, at the price of a more careful encoding.

## Edge cases

- **`subRoot` equals `root`:** `sameTree(root, subRoot)` returns `True` immediately at the root.
- **A one-node `subRoot`:** it matches only a leaf with the same value (or the whole tree if `root` is also a single node). A node with children has a different structure and is not equal to a one-node tree. For example, `root = [1, 2]`, `subRoot = [1]` is `False`.
- **Duplicate values:** every matching-valued node is tested as a candidate. A failed candidate must not stop the search, because a lower node may match.
- **Same values, different shapes:** `sameTree`'s two `None` checks catch the structural difference.
- **Different values, same shape:** the `val` comparison rejects the candidate.
- **Negative values:** only equality is used; ordering is irrelevant.
- **`root` is `None` and `subRoot` is non-empty:** `dfs(None)` returns `False`.
- **`subRoot` is `None`:** outside the problem constraints; this code treats it as a subtree of every tree, including `None`.
- **The match is in the right subtree:** the outer `or` reaches it after the left subtree returns `False`.

## Mistakes worth naming

**Returning `sameTree` immediately when the current values match.** That treats a failed candidate as proof that nothing below matches. With `root = [1, 1, 1]` and `subRoot = [1]`, the root values match but the root's subtree does not; the leaves do match. The search has to continue after a failed candidate. See [returning sameTree immediately when the current values match](../common-mistakes.md#returning-sametree-immediately-when-the-current-values-match).

**Forgetting to return the final `dfs(root)` call.** Calling `dfs(root)` without `return` discards the boolean, so `isSubtree` returns `None` and every answer looks false. See [forgetting to return the final dfs call](../common-mistakes.md#forgetting-to-return-the-final-dfs-call).

**Assuming `or` evaluates both recursive calls.** `dfs(node.left) or dfs(node.right)` short-circuits: a `False` left result is what triggers the right call, and a `True` left result skips it. See [assuming or evaluates both recursive calls](../common-mistakes.md#assuming-or-evaluates-both-recursive-calls).

## To remember

A subtree match has two layers:

1. **Search for candidates** across `root` with an `or` over nodes. A matching value at the current node is only a reason to try verification; if verification fails, keep searching below.
2. **Verify a candidate** with `sameTree`: both `None` checks, then the value check, then `and` the corresponding left and right child comparisons.

The final line must `return dfs(root)` so the boolean leaves the function. `or` short-circuits, so the right subtree is not searched after a left match. Worst-case time is `O(n * m)` and the recursion stack is `O(h_root + h_sub)`.
