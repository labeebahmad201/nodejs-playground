# Lowest Common Ancestor of a BST: Follow the Ordering Until the Targets Split

*In a binary search tree, the LCA is the first node where `p` and `q` stop being on the same side. If both are smaller, go left; if both are larger, go right; otherwise the current node is the LCA. That `otherwise` covers both the split case and the case where one target is the current node.*

Part of the [`leetcode/`](../) section.

## The problem

> Given a binary search tree (BST), find the lowest common ancestor (LCA) node of two given nodes in the BST.
>
> According to the definition of LCA on Wikipedia: "The lowest common ancestor is defined between two nodes `p` and `q` as the lowest node in `T` that has both `p` and `q` as descendants (where we allow a node to be a descendant of itself)."

```text
Example 1
Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
Output: 6
Explanation: The LCA of nodes 2 and 8 is 6.
```

```text
Example 2
Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 4
Output: 2
Explanation: The LCA of nodes 2 and 4 is 2, because a node can be a descendant of itself.
```

```text
Example 3
Input: root = [2,1], p = 2, q = 1
Output: 2
```

The constraints are `2 <= number of nodes <= 10^5`, all node values are unique, `p != q`, and both `p` and `q` exist in the BST.

Problem link: [Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) (LeetCode 235).

## What the LCA is

An **ancestor** of a node is any node on the path from the root down to it. A node is also considered an ancestor of itself.

A **common ancestor** of `p` and `q` is a node that is an ancestor of both.

The **lowest** common ancestor is the deepest common ancestor: the one farthest from the root. Equivalently, it is the first node where the paths from the root to `p` and from the root to `q` meet and then diverge.

For this tree:

```text
            6
          /   \
         2     8
        / \   / \
       0   4 7   9
          / \
         3   5
```

- The LCA of `2` and `8` is `6`.
- The LCA of `2` and `4` is `2`.
- The LCA of `3` and `5` is `4`.
- The LCA of `7` and `9` is `8`.

## Why the BST ordering solves it

A BST has the invariant:

```text
left subtree  < node.val < right subtree
```

At any node, compare both targets with the node's value:

- If both `p` and `q` are greater than the node, both live in the right subtree. The LCA cannot be the current node, so go right.
- If both are smaller, both live in the left subtree. Go left.
- Otherwise, the targets are not both on the same side. This is the first node whose subtree contains both of them, so it is the LCA.

The search never needs to explore both subtrees. At every step, the BST ordering tells us which single side can contain the answer.

## The four scenarios, but only two checks

There are four situations to recognize:

### 1. Both targets are greater -> go right

Example: `p = 7`, `q = 9`, starting at `6`.

```text
6 < 7 and 6 < 9  -> go right to 8
8 > 7 and 8 < 9  -> split, so 8 is the LCA
```

### 2. Both targets are smaller -> go left

Example: `p = 0`, `q = 4`, starting at `6`.

```text
6 > 0 and 6 > 4  -> go left to 2
2 > 0 and 2 < 4  -> split, so 2 is the LCA
```

### 3. One target is the current node

Example: `p = 2`, `q = 4`.

```text
At 6: 6 > 2 and 6 > 4 -> go left to 2
At 2: p == 2, so neither "both smaller" nor "both greater" is true
      -> return 2
```

`2` is an ancestor of `4`, and a node is allowed to be its own descendant, so `2` is the LCA.

The other direction works the same way. For `p = 8`, `q = 7`:

```text
At 6: both targets are greater -> go right to 8
At 8: p == 8, so return 8
```

### 4. The targets are on opposite sides

Example: `p = 2`, `q = 8`, starting at `6`.

```text
2 < 6 < 8
```

One target is in the left subtree and the other is in the right subtree. The paths have split at `6`, so `6` is the LCA.

## The key simplification

The code does **not** need separate branches for scenarios 3 and 4.

Scenarios 1 and 2 are the only cases where the search continues. Everything else falls into the final `else`:

- scenario 3: one target equals the current node;
- scenario 4: the targets are on opposite sides.

Both mean "this is the first common ancestor," so both return the current node. The strict `<` and `>` comparisons are deliberate: equality must fall through to the `else`.

This is easy to miss when reading the code, so the comments below name both cases explicitly.

## The code

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, x):
#         self.val = x
#         self.left = None
#         self.right = None


class Solution:
    def lowestCommonAncestor(
        self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode'
    ) -> 'TreeNode':
        def dfs(node: 'TreeNode') -> 'TreeNode':
            # Returns the LCA node, or None when there is no node here.
            if not node:
                return None

            if node.val < p.val and node.val < q.val:
                # Both targets are greater: the LCA is in the right subtree.
                return dfs(node.right)

            elif node.val > p.val and node.val > q.val:
                # Both targets are smaller: the LCA is in the left subtree.
                return dfs(node.left)

            else:
                # Cases 3 and 4 are both handled here:
                # 3. p or q is this node, and the other is in a subtree.
                # 4. p and q are on opposite sides.
                # Either way, this is the first common ancestor.
                return node

        return dfs(root)
```

The `if not node` guard is defensive. Because the problem guarantees that `p` and `q` exist, the search always stops at a split or at one of the targets before it can run off the tree.

## Why the helper returns a node, not a number

An earlier version returned an integer, such as the node's value, from the DFS. That forces the null base case to return some number:

```python
if not node:
    return -1   # or 0
```

Now the parent has to decide whether `-1` means "no node" or "a real node whose value is `-1`." The constraints allow negative values and zero, so a sentinel can collide with a real answer. Even if it cannot collide, every caller needs a special check and a conversion back to a node.

The cleaner contract is to return the node itself, with `None` meaning "no node here":

```python
def dfs(node: 'TreeNode') -> 'TreeNode':
    if not node:
        return None
    ...
```

Conceptually, the helper's return type is `TreeNode | None`; the important part is that `None` is a valid result. Then the parent can simply check whether the recursive call found a node. The top-level function also returns a `TreeNode`, so the helper's result can be returned directly; no numeric-to-node conversion is needed.

This is why the base case returns `None` rather than `-1` or `0`. `None` is the absence of a node, not a value that could also be a legitimate node.

## Iterative version

The same idea without recursion:

```python
class Solution:
    def lowestCommonAncestor(
        self, root: 'TreeNode', p: 'TreeNode', q: 'TreeNode'
    ) -> 'TreeNode':
        node = root

        while node:
            if node.val < p.val and node.val < q.val:
                node = node.right
            elif node.val > p.val and node.val > q.val:
                node = node.left
            else:
                return node

        return None
```

This uses `O(1)` extra space.

## Cost

Let `h` be the height of the BST.

- Time: `O(h)`. The search follows one root-to-node path.
- Space: `O(h)` for the recursive call stack.
- Iterative space: `O(1)`.

A balanced BST has `h = O(log n)`, so the search is `O(log n)`. A skewed BST can have `h = O(n)`.

## Mistakes worth naming

**Checking only one target.** Both targets must be on the same side before moving. If you check only `p`, you can walk past the LCA. At root `6` with `p = 2` and `q = 8`, checking only `p` says "go left," but the LCA is `6`. See [checking only one target when descending a BST for the LCA](../common-mistakes.md#checking-only-one-target-when-descending-a-bst-for-the-lca).

**Using `<=` or `>=` and skipping equality.** Strict comparisons are what let `p` or `q` equal to the current node fall into the `else`. For `p = 2`, `q = 4`, node `2` is the LCA; a non-strict left-side check could send the search into the left subtree instead.

**Looking for separate scenarios 3 and 4.** They are intentionally merged. The first node that is not "both smaller" or "both greater" is the LCA. Adding separate conditions for "equals p," "equals q," and "opposite sides" is unnecessary and easier to get wrong.

**Forgetting that a node is its own descendant.** This is why `p = 2`, `q = 4` returns `2`, not `4`. The LCA definition explicitly allows it.

**Returning a value instead of the node.** The function returns a `TreeNode`, not an integer. Return `node`, not `node.val`.

**Using a numeric sentinel for the null base case.** `-1` or `0` can be a real node value, and the parent can mistake the sentinel for an LCA. Return `None` so the helper means "no node here." See [returning a numeric sentinel from a tree DFS](../common-mistakes.md#returning-a-numeric-sentinel-from-a-tree-dfs).

**Applying the BST shortcut to a general binary tree.** The `node.val < p.val` comparisons only work because the tree is a BST. In a general binary tree, values do not order the subtrees; use a postorder search instead. See [applying the BST LCA shortcut to a general binary tree](../common-mistakes.md#applying-the-bst-lca-shortcut-to-a-general-binary-tree).

## To remember

In a BST, the LCA is the first node where `p` and `q` are not both on the same side. If both are smaller, go left. If both are larger, go right. Otherwise return the current node: it is either the split point or one of the targets. Use strict `<` and `>` so equality falls into the `else`. The helper returns a node or `None`, never a numeric sentinel. The search is `O(h)` time and `O(h)` recursive space, or `O(1)` space iteratively.
