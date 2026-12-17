# Kth Smallest Element in a BST: Inorder with an Early Exit

*A BST's inorder traversal emits values in sorted order. Walk that order, count the values as they are emitted, and stop as soon as the count reaches `k`. The recursive helper returns `True` when the kth value has been found, and every parent must pass that `True` back up the call stack.*

Part of the [`leetcode/`](../) section. This is the BST ordering property applied as a traversal, with an early-exit signal carried through the recursion.

## The problem

> Given the `root` of a binary search tree, and an integer `k`, return the `k`th smallest value (1-indexed) of all the values of the nodes in the tree.

```text
Example 1
Input: root = [3,1,4,null,2], k = 1
Output: 1

      3
     / \
    1   4
     \
      2
```

The inorder sequence is `1, 2, 3, 4`, so the first smallest value is `1`.

```text
Example 2
Input: root = [5,3,6,2,4,null,null,1], k = 3
Output: 3

        5
       / \
      3   6
     / \
    2   4
   /
  1
```

The inorder sequence is `1, 2, 3, 4, 5, 6`, so the third smallest value is `3`.

The constraints are `1 <= k <= n <= 10^4`, where `n` is the number of nodes, and `0 <= Node.val <= 10^4`.

The follow-up asks how to answer the query efficiently if the BST is modified often and the kth smallest value is requested frequently. That needs more than a fresh traversal; see [the follow-up](#the-follow-up) below.

## The BST property gives sorted order

For every node in a BST:

```text
left subtree values  <  node.val  <  right subtree values
```

An inorder traversal visits:

```text
left subtree -> node -> right subtree
```

Combining those two facts means the values come out in ascending order. The kth value emitted by an inorder traversal is therefore the kth smallest value in the tree. The ordering is global: every value in the left subtree is less than the node, and every value in the right subtree is greater, not just the immediate children. See [confusing a BST with a heap](../common-mistakes.md#confusing-a-bst-with-a-heap).

The important optimization is that the traversal does not have to finish. Once the kth value is emitted, there is no reason to visit the remaining nodes. The helper needs a way to tell its caller, “stop, the answer is already in the list.”

## The counting rule

Keep the emitted values in `ans`:

```python
ans.append(node.val)
if len(ans) == k:
    return True
```

`len(ans)` is the number of inorder values emitted so far. When it reaches `k`, the value just appended is the answer. This avoids a separate counter and avoids building the entire inorder list when `k` is small.

The helper returns a boolean:

- `True` means the kth value has been found somewhere below this call.
- `False` means this subtree did not produce the kth value, so the caller should keep looking.

## The code

```python
class Solution:
    def kthSmallest(self, root: TreeNode | None, k: int) -> int:
        ans = []

        def inorder(node: TreeNode | None) -> bool:
            if node is None:
                return False

            # If the answer is in the left subtree, stop immediately.
            # The parent has to propagate this True, not just observe it.
            if inorder(node.left):
                return True

            ans.append(node.val)
            if len(ans) == k:
                return True

            # The answer may be in the right subtree.
            if inorder(node.right):
                return True

            # This subtree did not contain the kth value.
            return False

        inorder(root)

        # The constraints guarantee that k is valid, so the helper
        # always finds the kth value before returning.
        return ans[-1]
```

The original version relied on falling off the end of `inorder` and returning `None` when the kth value was not found. `None` is falsy, so the `if inorder(...)` checks still worked, but the function was annotated as returning `bool`. The explicit `return False` above makes the contract honest.

## Why every parent must return the child's `True`

This is the subtle part of the solution. Finding the kth value deep in the tree is not enough; the successful child call has to stop every ancestor above it too.

Suppose the left child finds the kth value, but the parent only checks the result and then continues:

```python
# Wrong: the True is observed but not returned.
if inorder(node.left):
    pass

ans.append(node.val)      # appends a value after the kth one
if len(ans) == k:
    return True
```

The kth value was already appended in the child. The parent now appends the next inorder value, so `len(ans)` becomes `k + 1`. The equality check no longer fires, the traversal keeps going, and `ans[-1]` is no longer the kth value. The answer is wrong even though the child correctly found it.

The same failure happens on the right side:

```python
# Wrong: the right child found the answer, but the parent ignores it.
ans.append(node.val)
if len(ans) == k:
    return True
inorder(node.right)       # returns True, but this frame does not pass it on
```

Here the right child may append the kth value correctly, but the parent's callers never learn that the search is finished. A higher ancestor can then append another value, moving `ans[-1]` past the kth. Even when the parent happens to be the root, the early exit is lost and the traversal does unnecessary work.

The correct pattern is to return the child's success immediately:

```python
if inorder(node.left):
    return True

# ... process the current node ...

if inorder(node.right):
    return True
```

A successful call unwinds the stack like this:

```text
inorder(kth node)          returns True
inorder(parent)            sees True, returns True
inorder(grandparent)       sees True, returns True
...
inorder(root)              sees True, returns True
```

Each frame does one thing: if a child reports success, pass that success to its own caller. The `ans` list already holds the answer; the boolean only says “stop now.”

## Trace of Example 1

`root = [3,1,4,null,2]`, `k = 1`.

```text
inorder(3)
  inorder(1)
    inorder(None) -> False
    append 1           ans = [1]
    len(ans) == 1 -> True
  left child returned True -> inorder(3) returns True

answer: ans[-1] = 1
```

The traversal never appends `3` or visits `4`. The early exit stopped at the first inorder value.

## Trace of Example 2

`root = [5,3,6,2,4,null,null,1]`, `k = 3`.

```text
inorder(5)
  inorder(3)
    inorder(2)
      inorder(1)
        inorder(None) -> False
        append 1         ans = [1]
        len(ans) == 3?   no
        inorder(None) -> False
        return False
      append 2           ans = [1,2]
      len(ans) == 3?     no
      return False
    append 3             ans = [1,2,3]
    len(ans) == 3?       yes -> return True
  left child returned True -> inorder(5) returns True

answer: ans[-1] = 3
```

The left-to-right inorder order emits `1`, then `2`, then `3`. The moment `3` is appended, every parent returns `True`, so neither `4`, `5`, nor `6` is appended; `4` and `6` are never visited.

## Time and space complexity

Let `n` be the number of nodes and `h` be the tree height.

- **Time:** `O(h + k)`. The traversal reaches the leftmost path in `O(h)` and then emits at most `k` values before stopping. It does not visit nodes after the kth inorder value. For a balanced tree, `h = O(log n)`, so the cost is `O(log n + k)`. For a completely skewed tree, `h = O(n)`, so the worst case is `O(n)`.
- **Recursion stack:** `O(h)`.
- **`ans` list:** `O(k)` because it stores the first `k` inorder values.
- **Total space:** `O(h + k)`. In the worst case, both are `O(n)`.

If the tree is a long chain and `n` is near `10^4`, the recursion depth can exceed Python's default recursion limit. The iterative traversal below avoids that.

## Alternative: iterative inorder

An explicit stack performs the same inorder traversal without recursion. Decrement `k` as each value is emitted and return as soon as it reaches zero:

```python
class Solution:
    def kthSmallest(self, root: TreeNode | None, k: int) -> int:
        stack = []
        node = root

        while stack or node:
            while node:
                stack.append(node)
                node = node.left

            node = stack.pop()
            k -= 1
            if k == 0:
                return node.val

            node = node.right
```

This uses `O(h)` space for the stack and does not store the first `k` values. The time is still `O(h + k)`, with the same worst-case `O(n)` bound.

Morris traversal can reduce the auxiliary space to `O(1)` by temporarily rewiring the tree's right pointers, but it mutates the tree during the traversal and is harder to justify than the stack version for this problem.

## The follow-up

If the tree is modified often and the kth smallest value is queried repeatedly, a fresh `O(h + k)` traversal per query is expensive. Store one extra number per node: the size of its left subtree.

At a node with `left_size` nodes in its left subtree:

- If `k == left_size + 1`, the current node is the answer.
- If `k <= left_size`, the answer is in the left subtree.
- Otherwise, subtract `left_size + 1` from `k` and search the right subtree.

That makes each query `O(h)`. Insertions and deletions must update the stored subtree sizes along the path, which also costs `O(h)` per modification. This is the order-statistic tree idea.

## Edge cases

- **`k = 1`:** the answer is the leftmost node. The traversal stops at the first appended value.
- **`k = n`:** the answer is the rightmost node. The traversal emits every value and stops at the last one.
- **A skewed tree:** the recursion depth can reach `n`; use the iterative stack version if the recursion limit matters.
- **A single node:** the inorder append reaches `k = 1` immediately and returns that node's value.
- **Duplicate values:** if values repeat, inorder still gives a nondecreasing sequence, and the kth position is still well-defined.
- **Invalid `k`:** the constraints guarantee `1 <= k <= n`. Without that guarantee, `ans[-1]` would fail or return the wrong value; the helper would need an explicit “not found” result.

## Mistakes worth naming

**Not propagating a child's `True`.** This is the main mistake in this solution. If the left or right child finds the kth value but the parent appends its own value and keeps going, the count passes `k` and `ans[-1]` becomes a later value. Both child checks need `return True`.

**Falling off the end instead of returning `False`.** When neither child nor the current node produces the kth value, the helper must return `False`. The original code ended after the right-child check, so Python returned `None`. `None` is falsy, so the `if inorder(...)` checks still worked, but the function was annotated as returning `bool` and the result was not a real boolean. Add the final `return False`. See [falling off the end of a boolean recursive helper](../common-mistakes.md#falling-off-the-end-of-a-boolean-recursive-helper).

**Appending the current node after the answer was already found.** Once a child returns `True`, the parent must return immediately. Appending before checking the left result, or after observing a successful right result, adds values beyond the kth.

**Using preorder or postorder.** Those orders do not produce sorted values in a BST. Only inorder gives the ascending sequence needed for the kth smallest value.

**Building the entire inorder list when `k` is small.** A full traversal is correct but does `O(n)` work even when the answer is the first node. The early exit makes the cost depend on `k` and the height.

**Treating `k` as zero-indexed.** The problem is 1-indexed: after appending the first value, `len(ans) == 1` means the first smallest value. Checking `len(ans) == k - 1` would stop one node too early.

**Forgetting the `None` guard.** A missing child must return `False`; otherwise the recursive call tries to access `node.left` on `None`. The guard is the base case that lets the traversal reach leaves.

## To remember

Inorder traversal of a BST is sorted order. Append values as they are emitted; when the count reaches `k`, return `True` from that frame and from every parent above it. The list holds the answer, and the boolean is the stop signal that prevents the traversal from continuing past it. The optimized traversal costs `O(h + k)` time and `O(h + k)` space with the list, or `O(h)` space with an explicit stack and a decremented `k`.
