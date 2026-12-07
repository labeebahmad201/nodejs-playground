# Diameter of Binary Tree: Edges at the Node, Height to the Parent

*The diameter is measured in edges. The recursion returns a height, and height can be counted in nodes (leaf `1`) or in edges (leaf `0`). The node version is shorter; the edge version keeps every value in the same unit. Either is correct as long as the candidate diameter is measured in edges.*

Part of the [`leetcode/`](../) section. This builds directly on [`28-maximum-depth-of-binary-tree`](../28-maximum-depth-of-binary-tree/), which returns one height upward. Here the recursion returns the same kind of height, but also updates a separate answer at every node.

## The problem

> Given the root of a binary tree, return the length of the diameter of the tree.
>
> The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.
>
> The length of a path between two nodes is represented by the number of edges between them.

```text
Example 1
Input:  root = [1,2,3,4,5]
Output: 3

        1
       / \
      2   3
     / \
    4   5

Longest path: 4 -> 2 -> 1 -> 3   (or 5 -> 2 -> 1 -> 3)
Edges:        4 - 2 - 1 - 3      = 3

Example 2
Input:  root = [1,2]
Output: 1

    1
   /
  2
```

The constraints are `1 <= number of nodes <= 10^4` and `-100 <= Node.val <= 100`. The values do not affect the answer; only the tree's shape does.

## Edges, not nodes

This is the first thing to settle, because the two units are easy to mix:

- A path with `4` nodes has `3` edges.
- A single node has a diameter of `0`, not `1`.
- The maximum depth problem counts **nodes** on a root-to-leaf path.
- The diameter problem counts **edges** on any node-to-node path.

The problem statement confirms the edge convention: the length is the number of edges between the endpoints. So the answer for `[1,2,3,4,5]` is `3`, even though the longest path contains `4` nodes.

A useful translation is:

```text
edges = nodes on the path - 1
```

Height is a distance, not a fixed unit. The same height can be counted in nodes or in edges; the two differ by one. The main version below counts nodes because that makes an empty subtree `0` and a leaf `1`. The edge version uses `-1` for an empty subtree and `0` for a leaf. Both return a height; only the unit changes.

The endpoints matter too. In an unweighted tree, a longest path can always be extended until both ends are leaves. If an endpoint had an unvisited child, following that child would make the path longer. That is why it is enough to look at the deepest leaf on each side of a node.

## Why top-down is expensive

A direct reading of the problem is: for every node, find the height of its left subtree and the height of its right subtree, add them, and take the maximum over all nodes. That is correct, but it recomputes the same heights many times. A skewed tree turns it into `O(n^2)` work.

The better approach is **bottom-up**. Each node asks its children for their heights first, combines those heights into a candidate diameter, and then returns its own height to its parent. Every subtree is measured once. This is the same postorder shape as maximum depth, with one extra responsibility: while returning a height upward, also update a global best diameter.

That gives the recursive function two jobs:

1. **Return** the height of its subtree to its parent.
2. **Update** the largest diameter seen so far.

The return value and the global answer are different quantities, even though both are computed at the same node.

## The two units in one table

Let `L` and `R` be the values returned by the left and right child.

| Quantity | Unit | At a leaf | At a node with children |
| --- | --- | --- | --- |
| Height returned to parent | nodes | `1` | `1 + max(L, R)` |
| Path that turns at this node | edges | `0` | `L + R` |
| Diameter of the whole tree | edges | `0` | maximum of all candidates |

The apparent contradiction in the code is in the first two rows:

- A leaf returns `1`, even though it has no edge below it.
- A leaf's candidate diameter is `0`, even though it returns `1`.

Both are correct because the returned value is not consumed by the leaf. It is consumed by the leaf's **parent**.

## Why the leaf returns 1 and the parent uses it as an edge

Suppose a node `p` has a leaf child `c`.

```text
    p
    |
    c
```

At `c`:

```text
left = 0, right = 0
candidate at c = 0 + 0 = 0     # the longest path through c is just c
return 1 + max(0, 0) = 1       # height of c's subtree, in nodes
```

At `p`, that returned `1` means: there is one edge from `p` down to the deepest node in that child's subtree. The edge is not counted at `c`; it appears when the parent interprets the child's node-height as an edge count.

In general, if a child returns `h`, then there are exactly `h` edges from the parent to the deepest descendant through that child:

```text
child's returned height = h nodes from child down to a leaf
parent-to-leaf path      = the edge to the child + (h - 1) edges below it
                         = h edges
```

So the same number plays two roles:

- At the child, it is **height in nodes**.
- At the parent, it is **edge count from the parent** to that side's deepest node.

The returned child values are therefore accurate as edge counts from the current node's point of view: each is the number of edges from the current node down that side. Inside the child, the same value was a height in nodes. Both descriptions refer to the same number.

That is why the parent can add the two child values directly:

```text
candidate through parent = left child's height + right child's height
                         = left edges + right edges
```

No `+1` belongs in that sum. The current node is the turning point, not an edge. Adding `1` there would count a node as if it were an edge and make every answer one too large.

The `+1` in the return value is doing a different job: it counts the current node in the height that the parent will receive. It is not part of the diameter through the current node.

### The `+1` is not an edge above the node

It is tempting to read `1 + max(...)` as "one for the edge from this node to its parent." For a non-root node, that shortcut gives the right number: the `+1` counts the node, and that node is the child endpoint of the edge above, so the parent can read the return as "edge above plus path below."

The shortcut stops at the root because the root is nobody's child. But the underlying definition still holds: the `+1` counts the current node in the height of its own subtree. The root has a height too; its return value is simply not consumed by any parent.

The edge is represented at the boundary between two calls. If a child returns `h` nodes, the child-to-deepest-leaf distance is `h - 1` edges. The parent adds the edge from parent to child, so from the parent's perspective there are `h` edges on that side. The root never performs that parent-side conversion, which is why its return value is discarded.

So there is no overshoot to cancel. `maximum` is updated with `left + right`, which is already an edge count; the root's `+1` never enters that sum. The code computes two different quantities at each node:

- `left + right` is a diameter candidate, measured in edges.
- `1 + max(left, right)` is a height, measured in nodes.

The root's height is correct; it is just not part of the answer. The framework would be wrong only if the return value were *defined* as "edges above this node." It is defined as "height of this subtree," which is well-defined for every node, including the root.

In Example 1, the root returns `3` because the longest downward path has three nodes, `1 -> 2 -> 4`, which is two edges. The diameter is also `3`, but it is three edges on a different path, `4 -> 2 -> 1 -> 3`. The matching numbers are a coincidence of this tree; the units and the paths are different. The root's returned `3` is never used to produce the diameter.

The alternative edge-count definition would need a different base case: an empty subtree contributes `-1`, a leaf returns `0`, and the candidate must add back the edge to each existing child. The node-height version avoids that sentinel, at the cost of a `+1` that is ignored at the root.

## The recursive contract

Define `dfs(node)` as:

> Return the number of nodes on the longest downward path from `node` to a leaf, and update the global maximum with the longest path that turns at any node in this subtree.

The base case is an empty subtree:

```text
dfs(None) = 0
```

The recurrence is:

```text
height(None) = 0
height(node) = 1 + max(height(node.left), height(node.right))
```

At every non-null node, before returning, check the path that passes through that node:

```text
diameter_through(node) = height(node.left) + height(node.right)
```

The global answer is the maximum of `diameter_through` over all nodes. The root is not special: the best turning point can be entirely inside one subtree.

The root also returns a height, but no caller consumes it. That is not an exception to the contract; it is the contract applied one last time with no parent to use the result.

### Height and depth are not the same word

The recurrence is identical to [`28-maximum-depth-of-binary-tree`](../28-maximum-depth-of-binary-tree/), and that is not a coincidence. LeetCode's *maximum depth* is the **height of the root**, measured in nodes.

For an arbitrary node, though, the two words point in opposite directions:

- **Depth** is measured from the root down to the node. It depends on the node's ancestors.
- **Height** is measured from the node down to its deepest leaf. It depends only on the node's subtree.

They coincide only at the root: under LeetCode's node-counting convention, the tree's maximum depth is the root's height in nodes. A leaf can have a large depth and a height of `1` at the same time.

The helper returns height, not depth. That is why it can be computed bottom-up without knowing where the node sits in the tree.

## The code

```python
class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        maximum = 0

        def dfs(node: Optional[TreeNode]) -> int:
            nonlocal maximum

            if node is None:
                return 0

            left = dfs(node.left)
            right = dfs(node.right)

            maximum = max(maximum, left + right)

            return 1 + max(left, right)

        dfs(root)
        return maximum
```

This node-height version is the implementation kept for the problem. The edge-height version below is an equivalent way to read the same recurrence, not a replacement.

`maximum` starts at `0` because a diameter cannot be negative and a single node has diameter `0`. The initial value is already a valid answer for the smallest allowed tree.

`nonlocal maximum` is required because the helper assigns to a variable in the enclosing method. Without it, Python treats `maximum` as a local variable inside `dfs`, so the right-hand side reads it before it has been assigned and raises `UnboundLocalError`.

The recursive helper is called on every node and each call does constant work after its two child calls return. The result of the outer call is not needed; the helper communicates through the `maximum` variable. Writing `dfs(root)` as a statement is clearer than storing an unused result.

### The same algorithm in edge units

If the node/edge split is the confusing part, make the helper return edge height directly. `edgeHeight(None) = -1` is the sentinel that makes a leaf return `0`. Then `child + 1` is the number of edges from the current node into that child's side, and a missing child contributes `0`.

```python
class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        maximum = 0

        def edgeHeight(node: Optional[TreeNode]) -> int:
            nonlocal maximum

            if node is None:
                return -1

            left = edgeHeight(node.left)
            right = edgeHeight(node.right)

            left_edges = left + 1
            right_edges = right + 1

            maximum = max(maximum, left_edges + right_edges)
            return max(left_edges, right_edges)

        edgeHeight(root)
        return maximum
```

Now every value is an edge count: the return is the longest downward edge path, the candidate is the sum of the two sides, and the answer is the global maximum. For the example tree, node `2` returns `1` and the root returns `2`; the answer is still `3`. The node version is not wrong; it just counts the current node in the return and lets the parent reinterpret that value as an edge. The edge version removes that translation at the cost of the `-1` base case.

### Same recurrence, shifted zero

The two versions are the same recursion with a different zero point:

| | Node-height version | Edge-height version |
| --- | --- | --- |
| Empty subtree | `0` | `-1` |
| Leaf | `1` | `0` |
| Returned value | `1 + max(L, R)` | `1 + max(L, R)` |
| Candidate through node | `L + R` | `(L + 1) + (R + 1)` |
| Meaning of the return | nodes in the longest downward path | edges in the longest downward path |

For every subtree, `node height = edge height + 1`. In the edge version, a leaf's two missing children return `-1`; adding one edge to each gives `0 + 0`, so the leaf's candidate is `0` without a special case. In the node version, the leaf returns `1`, and its parent turns that into one edge.

## Dry run on Example 1

Use the tree `[1,2,3,4,5]`:

```text
        1
       / \
      2   3
     / \
    4   5
```

The calls run postorder: children first, then the node.

| Node | Left return | Right return | Candidate `L + R` | Returned `1 + max(L, R)` |
| --- | --- | --- | --- | --- |
| `4` | `0` | `0` | `0` | `1` |
| `5` | `0` | `0` | `0` | `1` |
| `2` | `1` | `1` | `2` | `2` |
| `3` | `0` | `0` | `0` | `1` |
| `1` | `2` | `1` | `3` | `3` |

At node `2`, the candidate is `1 + 1 = 2`, which is the path `4 -> 2 -> 5` with two edges. The returned value `2` means the height of `2`'s subtree is two nodes: `2 -> 4` or `2 -> 5`.

At node `1`, the left return is `2`, meaning two edges from `1` down to `4`; the right return is `1`, meaning one edge from `1` down to `3`. The candidate is `2 + 1 = 3`, the path `4 -> 2 -> 1 -> 3`. The global maximum is `3`, so the method returns `3`.

The leaf return of `1` never became a diameter by itself. It became one edge when its parent used it.

## The best path may avoid the root

The global maximum is updated at every node because the longest path does not have to pass through the root. Consider:

```text
        1
       /
      2
     / \
    4   5
   /     \
  6       7
```

At node `2`, the left height is `2` and the right height is `2`, so the candidate is `4`. That is the path `6 -> 4 -> 2 -> 5 -> 7`, with four edges, and it never touches `1`.

At node `1`, the only non-empty side has height `3`, so the candidate through the root is only `3`. The answer is the larger value found at node `2`.

If the code updated the answer only at the root, it would return `3` and miss the real diameter. Checking at each node is what makes the single pass correct.

## Why the `+1` is not double-counting

It can look like the leaf is counted twice: once in the height returned upward and once in the diameter. But the two values leave the node through different channels.

```text
leaf 4:
  candidate = 0          -> goes to the global maximum
  return    = 1          -> goes to the parent as an edge count
```

The leaf itself is not an edge, so it contributes `0` to the diameter that turns at the leaf. Its `1` is for the parent's calculation, where it represents the edge from the parent to the leaf.

The `+1` in `1 + max(L, R)` is therefore **the current node's contribution to height**, not a claim that the current node is an edge. The candidate uses only `L + R`, because the path through the current node has one edge entering from each side and no edge "at" the turning point.

## Cost

**Time is `O(n)`.** Each node is visited once. Each non-null visit performs two recursive calls, a constant-time addition, a `max`, and a global update. The work does not depend on where the node sits in the tree.

**Auxiliary space is `O(h)`**, where `h` is the tree height, for the recursion stack. At any moment the stack holds the current root-to-node path, not the whole tree. A balanced tree uses `O(log n)` frames; a completely skewed tree uses `O(n)`.

The `maximum` variable is a single integer, so it does not change the asymptotic space. No tree is copied and no height table is stored, which is the advantage of the one-pass postorder over a two-pass height table.

A caveat for Python: recursion depth equals the tree height. A maximally skewed tree with `10^4` nodes can exceed Python's default recursion limit. If that matters, the same postorder can be written with an explicit stack and a height map, at the cost of extra bookkeeping.

## What generalizes

This is **postorder recursion with two outputs**: one value returned upward for the parent, and one global answer updated in place. The split appears whenever a path is allowed to turn at any node. The returned value describes the best downward branch; the candidate describes a path that uses both branches.

In [Maximum Depth](../28-maximum-depth-of-binary-tree/), there is only the return value, because the answer is a downward path. In *Balanced Binary Tree*, the return value can carry a height and the global answer can carry a flag. In *Binary Tree Maximum Path Sum*, the return value is the best downward gain and the candidate adds the node's value to both gains. The shape stays the same; the combine rule changes.

## Mistakes

**Using `1 + left + right` for the candidate.** That counts the current node as an edge and makes every diameter one too large. The candidate is `left + right`.

**Returning the diameter instead of the height.** The parent needs a height so it can decide which side is deeper. Returning a candidate diameter upward loses the information needed to combine paths at ancestors.

**Mixing height units without naming them.** The node version returns height in nodes while the candidate is in edges; that works because a child's node-height equals the parent's edge count. If you want the return value itself in edges, use `-1` for an empty subtree and `0` for a leaf, as in the edge-unit version. What breaks is an inconsistent base case, such as returning `0` for a leaf while still using the node-height recurrence.

**Treating the `+1` as an edge above the node.** That shortcut works for a non-root node read by its parent, but the root has no parent. Under the actual contract, the `+1` counts the node in the height, and the root's return value is simply unused. No correction is needed at the root because the root's height was never part of the diameter candidate.

**Updating the maximum only at the root.** The longest path may sit entirely inside one subtree. Update at every node.

**Forgetting `nonlocal maximum`.** The helper assigns to `maximum`, so without `nonlocal` it does not update the enclosing variable.

**Recomputing heights top-down.** Calling a separate `height()` function for every node is correct but `O(n^2)` on a skewed tree. The bottom-up pass computes each height once.

**Treating the unused recursive result as the answer.** `dfs(root)` returns a height, not the diameter. The diameter is in `maximum`.

## To remember

At each node, get the two child heights. The path that turns at this node has `left + right` edges, so update the global maximum with that sum. Return `1 + max(left, right)` to the parent: that is the height in nodes, which the parent reads as an edge count on that side. The `+1` counts the current node in the height; it is not an edge above the node and never belongs in the diameter. The root returns a height too, but no parent consumes it. Time is `O(n)`, and the recursion stack is `O(h)`. The best path may be entirely inside a subtree, so check every node. If the unit mix is confusing, use the edge-height version: `-1` for an empty subtree, `0` for a leaf, and every returned value is already in edges.
