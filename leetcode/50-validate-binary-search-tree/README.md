# Validate Binary Search Tree: Carry the Allowed Range Down the Recursion

*Checking each node only against its children misses violations deeper in the tree. A node must satisfy every ancestor's bound. Pass the open interval `(low, high)` down: the left child gets `(low, node.val)`, the right child gets `(node.val, high)`. An empty subtree is valid, and both children must be valid.*

Part of the [`leetcode/`](../) section.

## The problem

> Given the root of a binary tree, determine if it is a valid binary search tree (BST).
>
> A valid BST is defined as follows:
>
> - The left subtree of a node contains only nodes with keys strictly less than the node's key.
> - The right subtree of a node contains only nodes with keys strictly greater than the node's key.
> - Both the left and right subtrees must also be binary search trees.

```text
Example 1
Input: root = [2, 1, 3]
Output: true
```

```text
Example 2
Input: root = [5, 1, 4, null, null, 3, 6]
Output: false
Explanation: The root's right child is 4, but 4 is not greater than 5.
```

The constraints are `1 <= number of nodes <= 10^4` and `-2^31 <= Node.val <= 2^31 - 1`.

Problem link: [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) (LeetCode 98).

## Why parent-child checks are not enough

A tempting first solution is to check every node against its immediate children:

```text
node.left.val  < node.val
node.right.val > node.val
```

That is necessary, but not sufficient. Consider:

```text
        10
       /  \
      5    15
       \
        12
```

At node `5`, the right child `12` is greater than `5`, so a local check passes. But `12` is in the **left subtree of 10**, and every value in that subtree must be less than `10`. Since `12 > 10`, the tree is not a valid BST.

The local check missed the constraint imposed by an ancestor. Every node must satisfy the entire range of bounds accumulated from the root down to that node.

## The range invariant

Give every node an open interval:

```text
low < node.val < high
```

The bounds are inherited from the ancestors:

```text
root:        (-inf, inf)
left child:  (low, node.val)
right child: (node.val, high)
```

Why these updates?

- Going **left** tightens the **upper** bound: everything in the left subtree must be less than the current node. The lower bound is inherited unchanged.
- Going **right** tightens the **lower** bound: everything in the right subtree must be greater than the current node. The upper bound is inherited unchanged.

For this valid tree:

```text
          10
         /  \
        5    15
       / \
      2   7
```

```text
valid(10, -inf, inf)
  left:  valid(5,  -inf, 10)
    left:  valid(2,  -inf, 5)
    right: valid(7,  5, 10)
  right: valid(15, 10, inf)
```

Node `7` inherits **both** constraints:

- it is in the right subtree of `5`, so it must be greater than `5`;
- it is in the left subtree of `10`, so it must be less than `10`.

That is the key idea: the recursion carries the accumulated interval as arguments. No separate data structure is needed.

## The code

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right


class Solution:
    def isValidBST(self, root: TreeNode | None) -> bool:
        def valid(node: TreeNode | None, left: int, right) -> bool:
            if not node:
                # An empty subtree cannot violate the BST property.
                return True

            if not (left < node.val < right):
                return False

            # Going left tightens the upper bound.
            # Going right tightens the lower bound.
            # The other bound is inherited unchanged.
            return (
                valid(node.left, left, node.val)
                and valid(node.right, node.val, right)
            )

        return valid(root, float("-inf"), float("inf"))
```

The base case returns `True` because an empty subtree has no value to compare. It is the neutral element for the `and` aggregation: “no invalid node found here.”

The strict comparisons are deliberate. A BST uses strictly smaller and strictly greater values; equality is a violation. See [using non-strict bounds when validating a BST](../common-mistakes.md#using-non-strict-bounds-when-validating-a-bst).

The initial bounds are floats, not `-2**31` and `2**31 - 1`. Those integers are valid node values, so using them as sentinels could reject a legitimate boundary value. `float("-inf")` and `float("inf")` are safely outside any possible node value.

## Three reusable patterns

### 1. Recursive constraint propagation

The recursive calls do not start from scratch. Each call receives the interval its subtree is allowed to occupy:

```text
valid(node.left,  low,          node.val)
valid(node.right, node.val,     high)
```

A deeper node can inherit constraints from several ancestors at once. This is **passing bounds through recursion** or **constraint propagation**.

The same pattern appears whenever a recursive search needs context from above: a path sum, a maximum allowed value, a prefix, or a parent direction.

### 2. Recursive boolean aggregation

The parent combines the children's answers:

```python
valid(node.left, left, node.val) and valid(node.right, node.val, right)
```

The tree is valid only when **both** subtrees are valid. Each child returns a boolean, and the parent reduces the two results with `and`.

This is bottom-up result aggregation. You will see the same shape in:

- maximum depth of a binary tree;
- diameter of a binary tree;
- balanced binary tree;
- same tree;
- subtree validation.

Once the current node passes its own range check, the frame delegates the rest to the child calls. It does not need to re-inspect the child's value; the child validates itself against the bounds it received. The parent only combines the returned booleans.

### 3. Base cases and short-circuit evaluation

The base case is:

```python
if not node:
    return True
```

An empty subtree cannot break the BST property, so it is valid.

Python's `and` also short-circuits. If the left subtree returns `False`, the right subtree is not evaluated, because the whole expression is already `False`. That avoids unnecessary work.

## Iterative version

The same bounds can be carried in an explicit stack:

```python
class Solution:
    def isValidBST(self, root: TreeNode | None) -> bool:
        stack = [(root, float("-inf"), float("inf"))]

        while stack:
            node, low, high = stack.pop()

            if not node:
                continue

            if not (low < node.val < high):
                return False

            stack.append((node.left, low, node.val))
            stack.append((node.right, node.val, high))

        return True
```

This avoids recursion-depth limits. The explicit stack uses `O(h)` space, the same bound as the recursive call stack.

## The in-order alternative

A BST's in-order traversal is strictly increasing. You can validate by walking in-order and remembering the previous value:

```python
class Solution:
    def isValidBST(self, root: TreeNode | None) -> bool:
        previous = float("-inf")

        def inorder(node: TreeNode | None) -> bool:
            nonlocal previous

            if not node:
                return True

            if not inorder(node.left):
                return False

            if node.val <= previous:
                return False
            previous = node.val

            return inorder(node.right)

        return inorder(root)
```

Both approaches are `O(n)`. The range-propagation version checks the ancestor constraint directly; the in-order version turns the BST property into a sorted-order check.

## Cost

- Time: `O(n)`. Every node is visited once.
- Recursive space: `O(h)`, where `h` is the height of the tree. A balanced tree uses `O(log n)`; a skewed tree can use `O(n)`.
- Iterative space: `O(h)` for the explicit stack.

## Mistakes worth naming

**Checking only parent and child.** A node can satisfy its parent and still violate a grandparent's bound. In the `10 -> 5 -> 12` example, the local check at `5` passes, but `12` is in the left subtree of `10`. See [validating a BST by comparing only parent and child](../common-mistakes.md#validating-a-bst-by-comparing-only-parent-and-child).

**Using `<=` or `>=` for the bounds.** The BST definition is strict. A duplicate value must fail. For a node with value `2`, the left child range is `(-inf, 2)`, not `(-inf, 2]`.

**Updating the wrong bound when recursing.** Going left must tighten the upper bound, and going right must tighten the lower bound. Swapping them makes the next subtree check against the wrong side.

**Dropping one of the bounds.** A child needs both its lower and upper constraints. Passing only the immediate parent's value loses constraints from higher ancestors.

**Returning `False` for an empty subtree.** An empty subtree is valid. `None` should return `True`.

**Using `or` instead of `and`.** One invalid subtree is enough to make the whole tree invalid, so both children must be valid.

**Using integer min/max as sentinels.** `-2**31` and `2**31 - 1` are valid node values. Use `float("-inf")` / `float("inf")`, or `None` bounds, so a real boundary value is not rejected.

**Forgetting that in-order validation needs a strict increase.** If you use the in-order approach, check `node.val <= previous` as invalid; equality is not allowed.

## To remember

Every BST node must satisfy the entire range imposed by its ancestors. Carry `(low, high)` through the recursion: left gets `(low, node.val)`, right gets `(node.val, high)`. An empty subtree returns `True`; both children must return `True`. The strict comparisons reject duplicates. The cost is `O(n)` time and `O(h)` recursion space.
