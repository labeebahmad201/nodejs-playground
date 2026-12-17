# Same Tree: Compare Shape and Values Together

*A tree is the same as another only when both trees have the same structure **and** every pair of corresponding nodes has the same value. The recursion checks the current pair, then compares the left subtrees and the right subtrees. The two `None` checks are a deliberate pair: the first catches two empty trees, and the second catches exactly one empty tree.*

Part of the [`leetcode/`](../) section. This uses the same tree-DFS skeleton as [`28-maximum-depth-of-binary-tree`](../28-maximum-depth-of-binary-tree/) and [`29-invert-binary-tree`](../29-invert-binary-tree/), but the return value is a boolean about two trees rather than a number or a mutation.

## The problem

> Given the roots of two binary trees `p` and `q`, return `true` if they are the same, or `false` otherwise.
>
> Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

```text
Example 1
Input:  p = [1,2,3], q = [1,2,3]
Output: true

    p:    1          q:    1
         / \              / \
        2   3            2   3

Example 2
Input:  p = [1,2], q = [1,null,2]
Output: false

    p:    1          q:    1
         /                \
        2                  2

Example 3
Input:  p = [1,2,1], q = [1,1,2]
Output: false

    p:    1          q:    1
         / \              / \
        2   1            1   2
```

The constraints are `0 <= number of nodes <= 100` and `-10^4 <= Node.val <= 10^4`.

The bracket notation is LeetCode's level-order serialization. `[1,null,2]` means the root `1` has no left child and a right child `2`. The function itself receives `TreeNode` objects, not lists.

## What "same" means

There are two independent conditions:

1. **Same shape.** At every position, either both trees have a node or both have an empty child.
2. **Same values.** When both positions have a node, their `val` fields must match.

Either condition alone is insufficient:

```text
p = [1,2]          q = [1,null,2]
same values, different shapes  -> false

p = [1,2,3]        q = [1,2,4]
same shape, different values   -> false
```

This is **structural equality**, not object identity. Two completely separate `TreeNode` objects can be the same tree if their shapes and values match. The code does not ask whether `p is q`; it asks whether the two subtrees have the same contents.

## The recursive contract

Define the job of `isSameTree(p, q)` as:

> Return `true` exactly when the subtree rooted at `p` and the subtree rooted at `q` have the same shape and the same values in every corresponding position.

That contract gives the whole algorithm:

```text
same(None, None) = true
same(None, node) = false
same(node, None) = false
same(p, q) = p.val == q.val
             and same(p.left, q.left)
             and same(p.right, q.right)
```

The first three lines are the structural cases. The last line handles two real nodes: their values must match, and the same question must be answered for both pairs of children.

## The important nuance: the two `None` checks are a pair

This is the part worth remembering:

```python
if p is None and q is None:
    return True

# This check is reached only when at most one side is None.
# Because the both-None case returned above, this means exactly one side is None.
if p is None or q is None:
    return False
```

The second check uses `or`, which is true when **at least one** side is `None`. On its own, that would also be true for two empty trees. But the first check has already handled the both-empty case and returned `True`. Therefore, when execution reaches the second check, the only remaining possibility is:

```text
exactly one side is None, and the other side is a real node
```

That is a structural mismatch, so the answer is `False`.

The order matters:

- If the `or` check came first, two empty trees would incorrectly be reported as different.
- If the `and` check were missing, the `or` check would also catch the both-empty case and return `False`, which is wrong.
- Both checks must come before `p.val` or `q.val`; otherwise one of the accesses could dereference `None`.

The first check protects the second from the both-empty case. The second check protects the value comparison from the one-empty case. They are a chain of guards:

| `p` | `q` | First check | Second check | Result |
| --- | --- | --- | --- | --- |
| `None` | `None` | true, return `True` | not reached | `True` |
| `None` | node | false | true, return `False` | `False` |
| node | `None` | false | true, return `False` | `False` |
| node | node | false | false | compare values and recurse |

A compact equivalent is:

```python
if p is None or q is None:
    return p is q
```

If both are `None`, `p is q` is `True`; if exactly one is `None`, it is `False`. That version is correct, but the two explicit checks make the reasoning visible. The explicit two-check version is the clearer one for learning the nuance.

## The rest of the checks

After both nodes are known to exist:

```python
if p.val != q.val:
    return False
```

This catches a value mismatch at the current position. If the values match, the current pair is okay, but the answer is not known yet: the left and right subtrees still have to agree.

```python
return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

The `and` is doing two jobs:

1. **Combining answers.** Both the left comparison and the right comparison must be `True` for the whole tree to be the same.
2. **Short-circuiting.** If the left comparison is `False`, Python does not evaluate the right comparison. The whole expression is already `False`, and there is no reason to inspect the right subtree.

A `False` from any recursive call simply becomes `False` in its parent's `and`, and that `False` travels back up to the original call. No global flag or exception is needed.

## Why check the current node first?

The current value check happens before the recursive calls:

```text
check current pair
    -> compare left children
    -> compare right children
```

This is a **preorder** DFS in the sense that the current node is examined before its descendants. If the roots already differ, the function can return before doing any work below them. The order is not required for correctness — comparing children first and then the current values would also work — but failing fast at the current node is simpler and avoids unnecessary calls.

The traversal direction is also not important. The left subtree is checked before the right only because `and` evaluates left to right. Both sides are independent, so either order would produce the same boolean.

## The code

```python
class Solution:
    def isSameTree(self, p: TreeNode | None, q: TreeNode | None) -> bool:
        # Both empty: the two empty trees are the same.
        if p is None and q is None:
            return True

        # The both-empty case returned above, so this means exactly one is None.
        # That is a structural mismatch.
        if p is None or q is None:
            return False

        # Both nodes exist. Their values must match.
        if p.val != q.val:
            return False

        # The current pair matches; both subtrees must match too.
        return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

The recursive calls use the **same side**: `p.left` with `q.left`, and `p.right` with `q.right`. This is what distinguishes Same Tree from Symmetric Tree, which cross-pairs the children.

## How `True` and `False` move through the recursion

Same Tree is a **universal (AND) check**: every corresponding position must pass. That makes its return values travel in two opposite directions:

- **`False` returns early at the first violation.** Exactly one side `None` returns `False`. A value mismatch returns `False`. That `False` becomes the parent's `and` result, so the parent also returns `False` without evaluating its right child. A failure partway down one path travels straight up the call stack and cuts off the remaining sibling comparisons.
- **`True` is produced at the bottom and propagates upward.** There is no leaf-specific branch in the code. A leaf pair passes its value check, then makes two `same(None, None)` calls. The both-empty base case returns `True` for each, so `True and True` makes the leaf call return `True`. An internal node returns `True` only when its own local checks pass and **both** child comparisons return `True`. The root returns `True` only after every position has passed.

```text
same(p, q)
   │
   ├─ both None?              -> True        (the seed: empty children match)
   ├─ exactly one None?       -> False       (structural violation: stop this path)
   ├─ values differ?          -> False       (value violation: stop this path)
   │
   ├─ left  same(p.left, q.left)   ─┐
   │                                ├─ True only if both are True
   └─ right same(p.right, q.right) ─┘   (a False on the left skips the right)
```

Here is a mismatch deep on a left branch:

```text
p:                   q:

      1                    1
     / \                  / \
    2   3                2   3
   / \                  / \
  4   5                4   9
```

```text
same(5, 9):
    values differ -> return False        # children are never visited

same(2, 2):
    values match
    left:  same(4, 4) -> True
    right: same(5, 9) -> False
    True and False -> False

same(1, 1):
    values match
    left:  same(2, 2) -> False
    right: same(3, 3) -> not evaluated   # the left False already decided the AND
    return False
```

The `False` from the pair `(5, 9)` travels up through node `2` to the root. At the root, the right subtree `(3, 3)` is never compared even though it would have matched, because one failed position is enough to make the whole answer `False`.

The important asymmetry is:

```text
True  = only after the entire compared structure has passed
False = as soon as one position fails; then the failure rises
```

### The opposite shape in `isSubtree`

Now compare with the search in [Subtree of Another Tree](../58-subtree-of-another-tree/):

```python
def dfs(node):
    if subRoot is None:
        return True                  # defensive early True (outside the constraints)
    if node is None:
        return False                 # dead end: no candidate here
    if node.val == subRoot.val and self.sameTree(node, subRoot):
        return True                  # early True on the first match
    return dfs(node.left) or dfs(node.right)
```

The dynamics are reversed because the question is **existential (OR)** rather than universal (AND):

- **`True` returns early on the first match.** As soon as `sameTree(node, subRoot)` succeeds, the search stops and returns `True`. The `or` also skips the right child when the left child returns `True`.
- **A failed candidate does not return `False`.** If `node.val == subRoot.val` but `sameTree` returns `False`, the candidate failed, not the search. The DFS continues to the children. The `or` returns `True` if either child search finds a match; only both failing produces `False`.
- **`False` is the exhausted-search result.** A `None` node returns `False` because there are no candidates below it. A non-null node returns `False` only after its candidate failed and **both** child searches returned `False`. The whole `isSubtree` returns `False` only after every candidate has been tried.

```text
dfs(3), subRoot = [4, 1, 2]
    candidate: 3 != 4 -> fails, but keep searching
    ├── dfs(4): candidate matches -> sameTree(4, 4) -> True -> return True
    └── dfs(5): never called          # the left True short-circuits the OR
```

| Aspect | `sameTree` | `dfs` in `isSubtree` |
| --- | --- | --- |
| Quantifier | AND: every corresponding position must match | OR: any candidate node below may match |
| First local failure | value or structural mismatch returns `False` immediately | value mismatch skips `sameTree`; a failed `sameTree` still continues to the children |
| Where the decisive boolean originates | `True` originates at `(None, None)` base cases and rises only if every position passes | `False` originates at `None` dead ends; `True` appears as soon as one candidate verifies |
| Early return | `False` early on the first violation; `True` only after the whole comparison passes | `True` early on the first match; `False` only after the whole search is exhausted |
| Base value's role | `True` is the identity for AND | `False` is the identity for OR |

In short: **Same Tree is an AND of all positions, so a single `False` stops it early while `True` has to propagate all the way back. Subtree search is an OR over candidates, so a single `True` stops it early while `False` means "keep trying the rest."**

## Dry run

### Example 1: the same tree

```text
p:    1          q:    1
     / \              / \
    2   3            2   3
```

```text
same(1, 1):
    values match
    left: same(2, 2):
        values match
        same(None, None) -> True      # left child of leaf 2 is empty on both sides
        same(None, None) -> True      # right child of leaf 2 is empty on both sides
        True and True -> True
    right: same(3, 3):
        values match
        same(None, None) -> True      # left child of leaf 3 is empty on both sides
        same(None, None) -> True      # right child of leaf 3 is empty on both sides
        True and True -> True
    True and True -> True
```

The result is `True`. The leaf pairs return `True` not from a special leaf rule but from their two empty-child calls; the both-empty base is where the true result originates, and it travels back up because every local check passed.

### Example 2: same values, different shape

```text
p:    1          q:    1
     /                \
    2                  2
```

```text
same(1, 1):
    values match
    left: same(2, None)
        one side is None -> False
    right: not evaluated because the left side already made the AND false
    -> False
```

The result is `False`. The value `2` exists in both trees, but it is in a different position. Comparing values alone would have missed this.

### Example 3: same shape, different values

```text
p:    1          q:    1
     / \              / \
    2   1            1   2
```

```text
same(1, 1):
    values match
    left:  same(2, 1) -> values differ -> False
    right: not evaluated
    -> False
```

The result is `False`. The shapes match, but corresponding values do not.

## Edge cases

- **Both trees empty:** returns `True`. Two empty trees have the same (empty) structure.
- **One tree empty:** returns `False`. One tree has nodes and the other does not.
- **Single nodes with equal values:** returns `True`.
- **Single nodes with different values:** returns `False`.
- **Different shapes with the same values:** the one-`None` check catches the first position where one tree has a child and the other does not.
- **Same shape, different values:** the `p.val != q.val` check catches it.
- **Duplicate values:** duplicates are fine as long as they occur in the same positions. The algorithm compares positions, not unique values.
- **Negative values:** comparisons work the same way; there is no ordering assumption.
- **One tree much deeper:** the recursion stops at the first missing child, so the extra depth in the other tree is never treated as a match.

## Cost

Let `n` be the number of nodes in the smaller tree, or let both trees have `n` nodes in the common case.

- **Time: `O(n)`** when both trees have `n` nodes. Each matching pair of nodes is checked once. If the trees differ at the very end, the recursion may inspect every corresponding node. If they differ early, it stops early. More generally, the work is `O(min(n, m))` for trees of sizes `n` and `m`, because recursion only continues while both sides have a node.
- **Space: `O(h)`** for the recursion stack, where `h` is the height of the compared path. A balanced tree uses `O(log n)` frames; a completely skewed tree uses `O(n)`. There is no auxiliary list, map, or copy of either tree.

With at most `100` nodes per tree, recursion depth is not a practical concern.

## Iterative alternative

The same comparison can be written with an explicit stack of node pairs:

```python
class Solution:
    def isSameTree(self, p: TreeNode | None, q: TreeNode | None) -> bool:
        stack = [(p, q)]

        while stack:
            a, b = stack.pop()

            if a is None and b is None:
                continue

            if a is None or b is None:
                return False

            if a.val != b.val:
                return False

            stack.append((a.left, b.left))
            stack.append((a.right, b.right))

        return True
```

The logic is identical: both `None` means this pair is fine; exactly one `None` is a mismatch; otherwise compare values and push the corresponding children. The iterative version avoids recursion depth, but uses `O(n)` stack space in the worst case. The recursive version is shorter and mirrors the definition more directly.

## What generalizes

This is the **tree equality** pattern: compare the current pair, then compare the corresponding children. Many tree problems change only one of those two pieces:

- For **Symmetric Tree**, compare `p.left` with `q.right` and `p.right` with `q.left` instead of the same sides.
- For **[Subtree of Another Tree](../58-subtree-of-another-tree/)**, first find a candidate root, then use the same equality check.
- For a **mirror check**, the value comparison stays the same but the child pairing crosses.
- For a **structural check only**, drop the value comparison and keep the `None` checks.

The important reusable idea is the guard order: handle both-empty, then exactly-one-empty, then compare values, then recurse. That order appears in almost every recursive tree comparison.

## Common mistakes

**Putting the one-`None` check before the both-`None` check.** Two empty trees would then return `False`. The both-empty case must be handled first.

**Accessing `p.val` or `q.val` before checking for `None`.** This raises an `AttributeError` when one side is missing.

**Only comparing values.** Trees with the same values in different positions are not the same. The one-`None` check and the recursive shape comparison catch this.

**Only comparing structure.** Trees with the same shape but different node values are not the same. The `p.val != q.val` check catches this.

**Using `p == q` instead of recursive comparison.** Python's default object equality is identity-based for a class without `__eq__`. Two separately constructed trees with the same contents would compare unequal. The problem asks for structural equality, so compare values and children.

**Comparing `p.left` with `q.right`.** That is the Symmetric Tree pairing, not Same Tree. Same Tree uses the same side on both trees.

**Forgetting to return the recursive result.** The final line must return the `and` expression. Calling the two recursive methods without returning their combined result discards the answer.

**Assuming a `False` needs special propagation.** `and` already propagates it. A `False` in a child makes every ancestor's relevant `and` false.

**Comparing level-order lists without `null` placeholders.** `[1,2]` and `[1,null,2]` can look similar if missing children are omitted, even though the shapes differ. The recursive node comparison does not have that ambiguity.

## To remember

Two trees are the same when every corresponding position agrees on **presence** and **value**. Check both-empty first, then exactly-one-empty, then the current values, then both pairs of children. The two `None` checks are a pair: the first handles two empty trees, which leaves the second to mean exactly one empty tree. The `and` combines the subtree answers and short-circuits after the first mismatch. A failure returns `False` immediately and rises up the stack, cutting off remaining siblings; `True` originates at the empty-child base cases and reaches the root only after every position passes. Subtree search reverses this: a match returns `True` early, and a failed candidate keeps searching. Time is `O(n)` when both trees have `n` nodes, and stack space is `O(h)`.
