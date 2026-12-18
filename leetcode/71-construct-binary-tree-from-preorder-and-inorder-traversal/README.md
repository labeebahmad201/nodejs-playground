# Construct Binary Tree from Preorder and Inorder: The Inorder Index Is the Preorder Split

*Preorder tells you which node is the next root. Inorder tells you how many nodes belong on its left. That count is the boundary in both arrays: if the root is at index `mid` in inorder, then in the current preorder slice its left subtree ends at index `mid`. Build the root, split both arrays at that boundary, and let the recursive calls return the two subtrees.*

Part of the [`leetcode/`](../) section. The traversal definitions are in [mixing up preorder, inorder, and postorder](../common-mistakes.md#mixing-up-preorder-inorder-and-postorder).

## The problem

> Given two integer arrays `preorder` and `inorder` where `preorder` is the preorder traversal of a binary tree and `inorder` is the inorder traversal of the same tree, construct and return the binary tree.

```text
Example 1
Input: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
Output: [3,9,20,null,null,15,7]
```

```text
        3
       / \
      9   20
         /  \
        15   7
```

```text
Example 2
Input: preorder = [-1], inorder = [-1]
Output: [-1]
```

The constraints are `1 <= preorder.length <= 3000`, `inorder.length == preorder.length`, `-3000 <= preorder[i], inorder[i] <= 3000`, all values are unique, and each value appears in both arrays.

Problem link: [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) (LeetCode 105).

## Why one traversal is not enough

Preorder visits the current root first, then the left subtree, then the right subtree:

```text
preorder = [ root | left subtree | right subtree ]
```

That identifies the root immediately, but it does not say where the left subtree ends. The node after the root is the left child when a left subtree exists, but once that left subtree is finished, the next preorder value belongs to some ancestor's right subtree. The rule is only safe while you know a left subtree exists; preorder alone does not tell you when it ends.

Inorder visits the left subtree, then the root, then the right subtree:

```text
inorder = [ left subtree | root | right subtree ]
```

That identifies the boundary between left and right, but it does not identify the root.

For Example 1:

```text
preorder: [3, 9, 20, 15, 7]
inorder:  [9, 3, 15, 20, 7]
              ^
              root 3 is here
```

The `3` in inorder says:

- everything before it, `[9]`, belongs to the left subtree;
- everything after it, `[15, 20, 7]`, belongs to the right subtree.

Preorder alone cannot tell you that `20` belongs to the right subtree of `3` rather than to a child of `9`. The two traversals together pin down the structure because the values are unique.

## The key alignment: inorder index = left-subtree count = preorder end

Let:

```python
mid = inorder.index(preorder[0])
```

`mid` is the index of the current root in `inorder`. Because inorder lists the entire left subtree before the root, `mid` is also the number of nodes in the left subtree.

Now look at the current preorder slice. Its first value is the root. The next `mid` values must be the left subtree. Therefore:

```text
preorder: [ root | left subtree (mid nodes) | right subtree ... ]
            0     1 ................ mid     mid+1 ...

inorder:  [ left subtree (mid nodes) | root | right subtree ... ]
            0 .................... mid-1  mid   mid+1 ...
```

This is the sentence worth remembering for an interview:

> The inorder index of the root is also the index where its left subtree ends in preorder.

It is not the root's index in preorder. The root is always at `preorder[0]` of the current subproblem. The `mid` value is a count that happens to line up with the last position of the left subtree in preorder.

For Example 1:

```text
root = preorder[0] = 3
mid  = inorder.index(3) = 1
```

So the left subtree has one node. In preorder, that node is at index `1`:

```text
preorder:  3 | 9 | 20, 15, 7
             ^   ^
           root  left subtree ends here

inorder:   9 | 3 | 15, 20, 7
               ^
              root
```

That gives the four slices:

| Part | Slice | Size |
| --- | --- | ---: |
| Root | `preorder[0]` | 1 |
| Left preorder | `preorder[1:mid + 1]` | `mid` |
| Left inorder | `inorder[:mid]` | `mid` |
| Right preorder | `preorder[mid + 1:]` | `n - mid - 1` |
| Right inorder | `inorder[mid + 1:]` | `n - mid - 1` |

The `+ 1` in `preorder[1:mid + 1]` is required because Python slices exclude the stop index. Starting at `1` and stopping at `mid + 1` includes indices `1` through `mid`, which is exactly `mid` nodes.

## The recursive contract

Define `buildTree(preorder, inorder)` as:

> Return the root of the subtree represented by these two traversals, or `None` when the slices are empty.

The steps are:

1. If either slice is empty, return `None`.
2. The first preorder value is the root.
3. Find that root's index `mid` in inorder.
4. Recursively build the left subtree from the left slices.
5. Recursively build the right subtree from the right slices.
6. Attach both returned roots and return the current root.

The last step matters: the parent uses the return value to attach the subtree. If the call does not return the node, the parent has nothing to put on its left or right.

The recursion is well-founded because each call receives strictly smaller slices. A leaf gets empty slices for both children, so both recursive calls return `None`.

For Example 1, the calls form this tree of subproblems:

```text
build([3,9,20,15,7], [9,3,15,20,7])
root = 3, mid = 1

├─ left:  build([9], [9])
│         root = 9, mid = 0
│         left:  build([], [])  -> None
│         right: build([], [])  -> None
│
└─ right: build([20,15,7], [15,20,7])
          root = 20, mid = 1
          ├─ left:  build([15], [15]) -> 15
          └─ right: build([7], [7])   -> 7
```

The resulting tree is:

```text
        3
       / \
      9   20
         /  \
        15   7
```

## Trace of Example 1

```text
call 1: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
        root = 3, mid = 1
        left  = build([9], [9])
        right = build([20,15,7], [15,20,7])

call 2: preorder = [9], inorder = [9]
        root = 9, mid = 0
        left  = build([], []) -> None
        right = build([], []) -> None
        returns 9

call 3: preorder = [20,15,7], inorder = [15,20,7]
        root = 20, mid = 1
        left  = build([15], [15])
        right = build([7], [7])

call 4: preorder = [15], inorder = [15]
        root = 15, mid = 0
        both children -> None
        returns 15

call 5: preorder = [7], inorder = [7]
        root = 7, mid = 0
        both children -> None
        returns 7
```

The returns unwind into the tree shown above.

## The code

```python
class Solution:
    def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:
        if not preorder or not inorder:
            return None

        root_val = preorder[0]
        root = TreeNode(root_val)

        # mid is both:
        # - the root's index in inorder
        # - the number of nodes in the left subtree
        # - the last index of the left subtree in this preorder slice
        mid = inorder.index(root_val)

        root.left = self.buildTree(preorder[1:mid + 1], inorder[:mid])
        root.right = self.buildTree(preorder[mid + 1:], inorder[mid + 1:])

        return root
```

The base case checks both arrays. For valid input they have the same length and become empty together, so either check is enough, but checking both makes the contract explicit and protects `preorder[0]` and `inorder.index` from an empty slice.

`preorder[0]` is safe only after the guard. `inorder.index` is safe for the same reason: the current inorder slice is non-empty.

The left preorder slice is `preorder[1:mid + 1]`, not `preorder[1:mid]`. The latter stops one position too early and drops the last node of the left subtree.

## Cost

Let `n` be the size of the current subtree.

- **Time:** `inorder.index` scans up to `n` values, and the two slices copy `O(n)` values. The recursion is `T(n) = T(left) + T(right) + O(n)`. A skewed tree gives `T(n) = T(n - 1) + O(n)`, so the worst-case time is `O(n^2)`. A balanced tree is cheaper, but the worst case is what the constraint needs to survive.
- **Extra space:** slicing creates new lists. In a skewed tree, each recursive level keeps a large slice alive, so the worst-case slice memory is `O(n^2)`, plus `O(n)` for the recursion stack. A balanced tree uses much less.
- **Input mutation:** none; the input arrays are only read.
- **Constraint check:** `n <= 3000`, so the slicing version is commonly used, but the quadratic cost is real.

## A linear version without slicing

The expensive parts are `inorder.index` and the list slices. Both can be removed:

- Build an index map from value to position in `inorder` once.
- Use `left` and `right` bounds into `inorder` instead of copying slices.
- Advance a single `preorder_index` pointer as roots are consumed in preorder order.

```python
class Solution:
    def buildTree(self, preorder: list[int], inorder: list[int]) -> TreeNode | None:
        inorder_index = {value: i for i, value in enumerate(inorder)}
        preorder_index = 0

        def build(left: int, right: int) -> TreeNode | None:
            nonlocal preorder_index

            if left > right:
                return None

            root_val = preorder[preorder_index]
            preorder_index += 1
            root = TreeNode(root_val)

            mid = inorder_index[root_val]
            root.left = build(left, mid - 1)
            root.right = build(mid + 1, right)

            return root

        return build(0, len(inorder) - 1)
```

The `left` and `right` bounds are indices in `inorder`. `mid` still plays the same role: it is the root's position and the boundary between the left and right subtrees. The preorder pointer moves root, left, right, which matches the order in which the recursive calls consume roots.

This version runs in `O(n)` time and uses `O(n)` space for the index map and recursion stack.

## Edge cases

- **Single node:** `preorder = [x]`, `inorder = [x]`; `mid = 0`, both child calls receive empty slices, and the node is returned.
- **Empty input:** the guard returns `None`; the official constraints guarantee at least one node.
- **Root at the start of inorder:** `mid = 0`, so the left subtree is empty and `preorder[1:1]` is empty.
- **Root at the end of inorder:** `mid = n - 1`, so the right subtree is empty and `inorder[mid + 1:]` is empty.
- **Left-skewed tree:** preorder and inorder both descend to the left; each call has a non-empty left slice and an empty right slice.
- **Right-skewed tree:** each call has an empty left slice and a non-empty right slice.
- **Leaf:** both slices passed to its children are empty; both recursive calls return `None`.
- **Unique values:** `inorder.index` is unambiguous. Duplicate values would make the split ambiguous, but the problem guarantees uniqueness.
- **Invalid traversals:** not part of the problem. If the arrays do not describe the same tree, the code may build a wrong tree or index a value that is not present.
- **Deep skew:** recursion depth is `O(n)`; a very deep tree is a practical stack consideration.
- **Slicing off-by-one:** `preorder[1:mid]` drops the last left node; `preorder[1:mid + 1]` includes it.
- **Including the root in a child slice:** `inorder[:mid + 1]` or `inorder[mid:]` leaves the root in a subtree and builds an invalid tree from the wrong range.

## Mistakes worth naming

**Assuming preorder alone identifies the left child.** The node after the root is the left child only when a left subtree exists. After a subtree ends, the next preorder node belongs to an ancestor's right subtree. Inorder is what tells you which nodes are on which side. See [assuming preorder alone identifies the left child](../common-mistakes.md#assuming-preorder-alone-identifies-the-left-child).

**Treating the inorder root index as the same index in preorder.** `mid` is the root's index in inorder and the number of left-subtree nodes. It is also the last preorder index of the left subtree, but the root itself is always at `preorder[0]` of the current slice. See [treating the inorder root index as the same index in preorder](../common-mistakes.md#treating-the-inorder-root-index-as-the-same-index-in-preorder).

**Dropping the last left node.** `preorder[1:mid]` has only `mid - 1` values. The correct left slice is `preorder[1:mid + 1]`, because the stop index is exclusive.

**Leaving the root in a child inorder slice.** `inorder[:mid + 1]` includes the root in the left subtree, and `inorder[mid:]` includes it in the right subtree. The correct slices are `inorder[:mid]` and `inorder[mid + 1:]`.

**Using `preorder[mid]` as the root.** The root of the current subproblem is `preorder[0]`. The `mid` value is a boundary/count, not the root's position in preorder.

**Forgetting to return the root.** The parent attaches the return value to `left` or `right`. A function that only creates nodes and returns `None` produces an empty tree.

**Forgetting the empty base case.** Without it, the code eventually calls `preorder[0]` or `inorder.index` on an empty list.

**Ignoring the slicing cost.** The simple version is `O(n^2)` in the worst case. For larger constraints, use the index map and bounds version.

## To remember

The first preorder value is the current root. Its index `mid` in inorder is the number of nodes in the left subtree, and therefore the last index of the left subtree in the current preorder slice. Split with `preorder[1:mid + 1]` and `inorder[:mid]` for the left, and `preorder[mid + 1:]` and `inorder[mid + 1:]` for the right. Recursively build both sides, attach the returned roots, and return the current root. The inorder index is a count and a boundary, not the root's position in preorder.
