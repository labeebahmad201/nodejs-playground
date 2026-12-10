# Maximum Depth of Binary Tree

*A node's contribution is not its distance from the root; it is the longest path below it. The children have to answer first: a node is one plus the deeper of its two subtrees. That is a postorder DFS, and the base case is an empty subtree with depth zero.*

Part of the [`leetcode/`](../) section.

## The problem

> Given the root of a binary tree, return its maximum depth.
>
> A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

```text
Example 1
Input: root = [3,9,20,null,null,15,7]
Output: 3

        3
       / \
      9  20
        /  \
       15   7

Example 2
Input: root = [1,null,2]
Output: 2

  1
   \
    2
```

The constraints are `0 <= number of nodes <= 10^4` and `-100 <= Node.val <= 100`.

The bracket notation is LeetCode's level-order serialization, not a Python list of nodes. `[1,null,2]` means the root `1` has no left child and a right child `2`, so the longest root-to-leaf path has two nodes. The values do not affect the depth; only the shape does.

## Depth means nodes, not edges

The problem counts **nodes** on the path. An empty tree has depth `0`, and a single node has depth `1`. A path with three nodes has depth `3`, even though it has only two edges.

That choice has to be consistent everywhere in the solution. If the base case returns `0` for an empty subtree, a leaf must return `1 + 0`, which is `1`. If you count edges instead, a leaf returns `0` and every answer is one smaller than the problem expects.

It is useful to rename the recursive value in your head. `dfs(node)` returns the **height of the subtree rooted at `node`**: the number of nodes on the longest path from `node` down to a leaf. The root's height is the tree's maximum depth. Calling it "depth from the root" is what makes the recursion confusing, because that value would depend on ancestors the current call does not have.

## The recurrence

The whole algorithm is one recurrence:

```text
height(None) = 0
height(node) = 1 + max(height(node.left), height(node.right))
```

The `1` is the current node. The `max` chooses the longer of the two downward paths. An empty subtree contributes `0`, so a null child never becomes the chosen path.

The recurrence handles the small cases without special branches:

```text
leaf:       1 + max(0, 0) = 1
one child:  1 + max(0, h) = 1 + h
two children: 1 + max(h_left, h_right)
```

That is why the code does not need `if node.left is None and node.right is None`, and why it does not need a separate one-child case. The null base case and the `max` absorb both shapes.

## The root is not special

Every non-null call adds one for its own node before returning. The root's call does the same. Its caller is `maxDepth`, which simply returns the value; there is no parent frame waiting to add another one.

So:

- `return dfs(root)` is correct: the root is counted inside `dfs(root)`.
- `return 1 + dfs(root)` counts the root twice.
- Removing the `+1` from every node makes every subtree return `0`; it does not silently switch to counting edges.

The root never needs an extra step. What it lacks is a parent, not a contribution.

## Why the traversal is postorder

A node cannot compute its result until both children have returned theirs. The calls therefore go left, then right, then combine at the current node. That is **postorder**: children first, node last.

```text
dfs(node):
    left  = dfs(node.left)
    right = dfs(node.right)
    return 1 + max(left, right)
```

The call stack holds the frames that are waiting for their children. When a leaf returns `1`, its parent resumes with that value, compares it with the other child, and returns its own result. The height is carried upward one level at a time.

This is depth-first search, not breadth-first search. BFS would visit the tree level by level and count the levels; the postorder version computes the same number from the bottom up. See [mixing up preorder, inorder, and postorder](../common-mistakes.md#mixing-up-preorder-inorder-and-postorder) for the three orders side by side.

## The code

```python
class Solution:
    def maxDepth(self, root: TreeNode | None) -> int:
        def dfs(node: TreeNode | None) -> int:
            # An empty subtree has no nodes and therefore no depth.
            if node is None:
                return 0

            # The node cannot answer until both children have answered.
            maxDepthOutOfChildren = max(dfs(node.left), dfs(node.right))
            return 1 + maxDepthOutOfChildren

        return dfs(root)
```

The helper is not required. The same recurrence can be written directly on the method:

```python
class Solution:
    def maxDepth(self, root: TreeNode | None) -> int:
        if root is None:
            return 0

        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

The direct version is shorter. The helper version mirrors the mental model: `dfs` means "height of this subtree", and the outer method only starts the recursion at the root. Both make exactly the same calls.

`if node is None` is more explicit than `if not node`. A `TreeNode` is truthy, so `not node` works here, but `is None` states the base case without relying on an object's boolean value.

## Dry run on Example 1

```text
        3
       / \
      9  20
        /  \
       15   7
```

The leaves are `9`, `15`, and `7`:

```text
dfs(9)  = 1 + max(0, 0) = 1
dfs(15) = 1 + max(0, 0) = 1
dfs(7)  = 1 + max(0, 0) = 1
```

Their parent `20` takes the larger child height and adds itself:

```text
dfs(20) = 1 + max(1, 1) = 2
```

The root compares its two sides:

```text
dfs(3) = 1 + max(dfs(9), dfs(20))
       = 1 + max(1, 2)
       = 3
```

The longest paths are `3 → 20 → 15` and `3 → 20 → 7`, each with three nodes. The answer is `3`.

For Example 2, the right child is the only child:

```text
dfs(2) = 1 + max(0, 0) = 1
dfs(1) = 1 + max(0, 1) = 2
```

The missing left child contributes `0`, and `max` simply chooses the real branch. No special case is needed for a node with one child.

## Edge cases

An empty tree is allowed by the constraints. `dfs(None)` returns `0`, which is the correct depth for no nodes. A single-node tree returns `1`. A chain of `n` nodes returns `n`, because every node has exactly one child and the `max` follows that chain.

Values are irrelevant: a node with value `-100` or `100` contributes the same `1` as any other node. Duplicate values do not matter either, because the algorithm only follows `left` and `right` pointers.

The recursion depth is proportional to the tree height. A balanced tree uses `O(log n)` stack frames, while a completely skewed tree uses `O(n)`. Python's default recursion limit can be a practical issue for a chain near the maximum `10^4` nodes; an iterative DFS or an explicitly raised limit is the escape hatch. The recurrence is still the right mental model.

## Cost

Every node is visited once, and every null child is visited once as a base case. A binary tree with `n` nodes has `n + 1` null child pointers, so the total number of calls is linear. The time is `O(n)`.

The only auxiliary space is the call stack, which is `O(h)` for tree height `h`. That is `O(log n)` for a balanced tree and `O(n)` in the worst case. There is no memo table: a tree has no overlapping subproblems, because each node has exactly one parent.

## What generalizes

This is the **bottom-up tree recursion** pattern: solve the left and right subtrees, combine their answers at the current node, and return one value to the parent. The shape stays the same for many tree problems; the combine step changes.

For the [diameter of a tree](../30-diameter-of-binary-tree/), the recursive call still returns a height, but the answer can pass through any node, so a separate maximum tracks `leftHeight + rightHeight` at every node. For a balanced-tree check, the return value carries both a height and a flag. For a subtree-sum problem, the combine step is addition instead of `max`.

There is one nearby trap worth naming. Do not replace `max` with `min` to solve **minimum depth**. For a node with one child, the missing side returns `0`, and `1 + min(0, childHeight)` stops at `1` instead of continuing to a leaf. Minimum depth needs a special case for the one-child shape; maximum depth does not, because the missing side can never be the longer path.

## Mistakes

Returning `1` for a null node counts a phantom leaf. A single real node then becomes `2`, and every answer above it is one too large.

Leaving out the `+1` makes every subtree return `0`, because a leaf's `max(0, 0)` is already zero. Counting edges instead of nodes needs a different base case, such as `-1` for an empty subtree; with that convention every answer is one smaller than the node count.

Adding a `+1` outside the recursion, as in `return 1 + dfs(root)`, counts the root twice. The root's own frame already includes itself.

Trying to pass a depth counter downward from the root and returning it without examining the children computes the depth of the current node, not the maximum depth of the whole tree. The problem asks for the longest path below the root, so the child results have to come back up.

Writing a special case that handles leaves but forgets the one-child shape creates a branch that returns the wrong height. The uniform `1 + max(...)` handles leaves, one child, and two children with the same expression.

Treating the input array as a normal list of node values is the other common confusion. The example arrays are level-order serializations with `null` placeholders; the function itself receives the constructed `TreeNode` root.

Reporting recursive DFS as `O(1)` space ignores the call stack. The stack holds the current root-to-leaf path, so the space is `O(h)`: `O(log n)` for a balanced tree and `O(n)` for a skewed one. See [forgetting the recursion stack when measuring DFS space](../common-mistakes.md#forgetting-the-recursion-stack-when-measuring-dfs-space).

## To remember

The height of a subtree is `1 + max(left height, right height)`, and an empty subtree is `0`. Compute the children first, then combine at the node. The `+1` is the current node, so the root is already counted when its frame returns. The `max` absorbs missing children, which is why leaves and one-child nodes need no special branches. Time is `O(n)`, and stack space is `O(h)`.
