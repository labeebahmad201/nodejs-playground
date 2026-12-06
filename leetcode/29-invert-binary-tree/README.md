# Invert Binary Tree: Swap the Pointers, Not the Values

*Inversion is a local operation applied everywhere: at each node, swap its left and right child pointers, then do the same inside both subtrees. The node objects do not move and the values are not exchanged between unrelated nodes; the tree's shape is mirrored.*

Part of the [`leetcode/`](../) section. This uses the same tree-DFS skeleton as [`28-maximum-depth-of-binary-tree`](../28-maximum-depth-of-binary-tree/), but the contract is different: that problem returns a number upward, while this one mutates pointers downward.

## The problem

> Given the root of a binary tree, invert the tree, and return its root.

```text
Example 1
Input:  root = [4,2,7,1,3,6,9]
Output: [4,7,2,9,6,3,1]

        4                       4
      /   \                   /   \
     2     7        ->       7     2
    / \   / \               / \   / \
   1   3 6   9             9   6 3   1

Example 2
Input:  root = [2,1,3]
Output: [2,3,1]

    2           2
   / \    ->   / \
  1   3       3   1

Example 3
Input:  root = []
Output: []
```

The constraints are `0 <= number of nodes <= 100` and `-100 <= Node.val <= 100`. The small node limit means recursion depth is not a practical concern here.

The brackets are LeetCode's level-order serialization. The tree is handed to the function as a `TreeNode`, not as a list.

## What "invert" means

At every node, the left and right sides trade places. That is a **pointer swap**, not a value swap:

```python
node.left, node.right = node.right, node.left
```

The swap is applied at the root **and** recursively inside both subtrees. In Example 1, the subtree rooted at `2` moves to the right side of `4`, but `1` and `3` remain attached to `2`; they are then swapped inside that subtree. The result is the mirror image of the original tree.

This is why swapping only the values at the root is not enough. If you exchange `2` and `7`, the tree still has `2`'s original children on the left and `7`'s original children on the right. The deeper structure has not been mirrored.

The node objects themselves keep their identity and values. Only the `left` and `right` references change, which is why the same `root` object can be returned.

## The recursive contract

Define the job of `invert(node)` as:

> After the call, the subtree rooted at `node` is the mirror image of what it was before.

That contract proves the algorithm by induction:

- **Empty subtree:** `None` is already its own mirror, so return `None`.
- **Non-empty subtree:** let the original children be `L` and `R`. Swap them so the node's left is `R` and its right is `L`. Then recursively invert each of those subtrees. The result is a mirrored `R` on the left and a mirrored `L` on the right, which is exactly the mirror of the original node.

The base case is not just a stopping condition. It is the empty tree's correct answer.

## The code

```python
class Solution:
    def invertTree(self, root: TreeNode | None) -> TreeNode | None:
        def dfsSwapChildren(node: TreeNode | None) -> None:
            if node is None:
                return

            temp = node.left
            node.left = node.right
            node.right = temp

            dfsSwapChildren(node.left)
            dfsSwapChildren(node.right)

        dfsSwapChildren(root)
        return root
```

`dfsSwapChildren` is a **mutator**: it returns nothing and changes the tree through its `left` and `right` pointers. The outer method is responsible for the return value, so it calls the helper and then returns the original `root`.

A tuple swap removes the temporary variable:

```python
node.left, node.right = node.right, node.left
```

The helper is not required. The same work can be written directly:

```python
class Solution:
    def invertTree(self, root: TreeNode | None) -> TreeNode | None:
        if root is None:
            return None

        root.left, root.right = root.right, root.left
        self.invertTree(root.left)
        self.invertTree(root.right)
        return root
```

This version returns the root from every call, but the callers do not need those return values: the swap has already happened in place. It is the same traversal with the helper removed.

## Dry run on Example 1

Start with:

```text
        4
      /   \
     2     7
    / \   / \
   1   3 6   9
```

At the root, swap `2` and `7`:

```text
        4
      /   \
     7     2
    / \   / \
   6   9 1   3
```

Now recurse into the new left child `7`. Swapping its children `6` and `9` gives `9` on the left and `6` on the right:

```text
        4
      /   \
     7     2
    / \   / \
   9   6 1   3
```

Then recurse into the new right child `2` and swap `1` and `3`:

```text
        4
      /   \
     7     2
    / \   / \
   9   6 3   1
```

The level-order result is `[4,7,2,9,6,3,1]`. Every node was visited once, and every non-null node swapped exactly once.

## Swap before or after the recursive calls

The swap and the two recursive inversions commute. Both of these produce the same tree:

```python
# Swap first, then invert the subtrees.
node.left, node.right = node.right, node.left
invert(node.left)
invert(node.right)
```

```python
# Invert the subtrees first, then swap the results.
left = invert(node.left)
right = invert(node.right)
node.left, node.right = right, left
```

The two subtrees are independent, so it does not matter which one is processed first or whether the parent is swapped before or after them. What matters is that **every node is visited and swapped exactly once**.

If you invert the children first, save both results before assigning. Writing `node.left = invert(node.right)` and then `node.right = invert(node.left)` uses the newly assigned left child in the second line, not the original one.

## DFS is not required

The user's observation is correct: the traversal does not have to be depth-first. Any traversal that visits every node works, because the inversion rule is local. A breadth-first queue is equally valid:

```python
from collections import deque


class Solution:
    def invertTree(self, root: TreeNode | None) -> TreeNode | None:
        queue = deque([root])

        while queue:
            node = queue.popleft()
            if node is None:
                continue

            node.left, node.right = node.right, node.left
            queue.append(node.left)
            queue.append(node.right)

        return root
```

The DFS version uses the call stack of height `h`. The BFS version uses a queue whose maximum size is the tree's width `w`. Neither is universally better: a balanced tree can have a wide last level but a short recursion stack, while a skewed tree has a long stack but a tiny queue.

## Cost

**Time is `O(n)`** because every node is visited once and swapped once. **Auxiliary space is `O(h)`** for the DFS solution above, where `h` is the tree height. The call stack does **not** hold the whole tree or a copy of it. At any moment it holds one frame for each node on the current root-to-node path, so the number of live frames is at most the path length, plus the null base-case frame. A balanced tree keeps `O(log n)` frames alive; a completely skewed tree keeps `O(n)`. The tree already exists in memory; the algorithm only stores references along the current path and swaps pointers in place.

The BFS alternative trades that for `O(w)` queue space, where `w` is the maximum width. A queue can hold many nodes from one level even though no single root-to-leaf path is that long. Neither version allocates a new tree.

With the given limit of at most `100` nodes, recursion is comfortably safe.

## What generalizes

This is the **in-place tree mutation** pattern: visit a node, change its pointers, and recurse into the children. The same shape appears in problems that flatten a tree, prune nodes, or rewire child links.

The mirror relation is also the core of LeetCode 101, *Symmetric Tree*: there, two subtrees are symmetric when their roots match and each node's left subtree mirrors the other node's right subtree. Inverting a tree and checking whether it is symmetric both depend on the same left-versus-right swap.

The operation is an **involution**: inverting an already inverted tree restores the original. That is a useful sanity check. The algorithm only changes pointers, so the node values are untouched and can be used to verify the final shape.

Compared with [`28-maximum-depth-of-binary-tree`](../28-maximum-depth-of-binary-tree/), the traversal skeleton is similar, but the contract is the opposite direction. Maximum depth *returns* a value from children to parent; inversion *mutates* the tree and returns the same root. Naming the contract before writing the recursion is what keeps the two from getting mixed up.

## Mistakes

Swapping values instead of child pointers mirrors only the values at the visited nodes. The subtrees beneath them still point in their original directions, so the tree is not inverted.

Swapping only the root handles one level. Every node in both subtrees has to be visited, because every internal node has its own left and right to exchange.

Returning the helper's result, as in `return dfsSwapChildren(root)`, returns `None`, not the root. The helper is a mutator with no return value; return `root` from the outer method.

Forgetting the empty-tree base case causes an attribute access on `None` when the recursion reaches a missing child. The base case also handles the `root = []` example.

Assuming the output is a reversed level-order list is misleading. Inversion changes the structure recursively; the printed output is just the new tree's level-order serialization.

## To remember

At each node: swap the two child pointers, then do the same to both children. The swap can happen before or after the recursive calls because the subtrees are independent. The helper mutates; the outer function returns the same root. Time is `O(n)`, and the recursive stack is `O(h)` because it only holds the current root-to-node path, not the whole tree. Inverting twice returns the original tree.
