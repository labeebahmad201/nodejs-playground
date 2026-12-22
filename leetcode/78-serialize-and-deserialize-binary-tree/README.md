# Serialize and Deserialize Binary Tree: Null Markers and a Consumed Index

*Serialization has to preserve both the node values and the shape of the tree. A preorder traversal records a node before its left and right subtrees, but without null markers the next value does not say where one subtree ends and the next begins. Emit an explicit null token for every missing child. During deserialization, pass the current token index into the recursive call and return `(node, last_consumed_index)`: a null consumes one token, a node consumes its own token, parses its left subtree from `i + 1`, parses its right subtree from the first token after the left subtree, and returns the last index consumed by the right subtree. Split the serialized string into complete tokens first, because values can have multiple digits or a minus sign.*

> **Which solution is mine:** [My solution: preorder with null markers and a consumed index](#my-solution-preorder-with-null-markers-and-a-consumed-index) is the code I wrote and submitted, with the unused `n` removed and `dataArr` renamed `tokens`.

Part of the [`leetcode/`](../) section. The related mistakes are in [serializing a tree with preorder but no null markers](../common-mistakes.md#serializing-a-tree-with-preorder-but-no-null-markers), [calling join before converting every serialized token to a string](../common-mistakes.md#calling-join-before-converting-every-serialized-token-to-a-string), [treating serialized values as single characters](../common-mistakes.md#treating-serialized-values-as-single-characters), [checking for a null node before reading the serialized token](../common-mistakes.md#checking-for-a-null-node-before-reading-the-serialized-token), and [returning the starting index instead of the consumed index in recursive parsing](../common-mistakes.md#returning-the-starting-index-instead-of-the-consumed-index-in-recursive-parsing).

## The problem

> Serialization is the process of converting a data structure or object into a sequence of bits so that it can be stored in a file or memory buffer, or transmitted across a network connection link to be reconstructed later in the same or another computer environment.
>
> Design an algorithm to serialize and deserialize a binary tree. There is no restriction on how your serialization/deserialization algorithm should work. You just need to ensure that a binary tree can be serialized to a string and this string can be deserialized to the original tree structure.

```text
Example 1
Input:  root = [1,2,3,null,null,4,5]
Output: [1,2,3,null,null,4,5]
```

```text
Example 2
Input:  root = []
Output: []
```

The number of nodes is in the range `[0, 10^4]`, and `-1000 <= Node.val <= 1000`. The judge does not require a particular string format; it calls `serialize`, then calls `deserialize` on the result, and compares the resulting tree with the original one.

Problem link: [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) (LeetCode 297).

## What serialization must preserve

A flattened list of values is not enough. The same preorder sequence can describe more than one tree.

For example, the preorder values `[1, 2, 3]` fit both of these trees:

```text
     1            1
    / \            \
   2   3            2
                    /
                   3
```

Both visit their nodes as `1, 2, 3` in preorder, but their shapes are different. With the first tree, `3` is the right child of `1`; with the second, `3` is the left child of `2`, and `2` is the right child of `1`.

So the serialized form needs two kinds of information:

- **values:** the integer stored at each node;
- **shape:** where the left and right children are, including the places where a child is missing.

If a tree is reconstructed from preorder and inorder, the inorder traversal supplies the boundary between the left and right subtrees. In serialization we get to choose the format, so we can write that boundary into the serialized data itself. See [Assuming preorder alone identifies the left child](../common-mistakes.md#assuming-preorder-alone-identifies-the-left-child) for the traversal-boundary issue.

## Preorder with explicit null markers

Write the tree in preorder:

```text
node, left subtree, right subtree
```

When the current node exists, write its value and then visit its left and right children. When the current node is `None`, write a null marker and stop that branch immediately.

For the example tree:

```text
        1
       / \
      2   3
         / \
        4   5
```

The preorder tokens are:

```text
index:   0  1  2  3  4  5  6  7  8  9 10
token:   1  2  N  N  3  4  N  N  5  N  N
```

Read it left to right:

- `1` is the root.
- `2` is the root's left child.
- The two `N`s after `2` say that `2` has no left child and no right child. The left subtree of `1` is now finished.
- `3` is the root's right child.
- `4` is the left child of `3`; the next two `N`s finish `4`.
- `5` is the right child of `3`; the last two `N`s finish `5`, and then the whole tree is finished.

The null markers are what make the stream self-delimiting. A tree with `n` nodes has `n + 1` missing child positions, so its serialized token list has `2n + 1` tokens:

```text
n node tokens + (n + 1) null tokens = 2n + 1 tokens
```

An empty tree is just `N`.

## Serialize: build tokens, then convert each token to a string

The serializer collects `preorder` as a list of values mixed with `None`. At the end, every entry has to become a string before `",".join(...)` can use it. A generator handles both cases at once:

```python
return ",".join(
    "N" if value is None else str(value)
    for value in preorder
)
```

The join fails if the list still contains integers:

```python
",".join(preorder)
# TypeError: sequence item 0: expected str instance, int found
```

Converting the whole list with `str(preorder)` before joining is also not a fix. That turns the entire list into one representation like `"[1, None, 12]"`, and `",".join(...)` then iterates over every character, including brackets, spaces, and the individual digits. The conversion has to happen **per token**, before joining.

### Choosing the null token and the separator

The token `"N"` is a short sentinel that cannot collide with a node value because node values are integers. `str(None)` would produce `"None"`, which works too as long as `deserialize` checks for the same text. The important property is that the serializer and deserializer agree on the sentinel.

A comma is the separator:

```text
1,2,N,N,3,4,N,N,5,N,N
```

This is more than two tokens, and node values are not limited to one digit. `"12"` could mean node value `12`, or two digits `1` and `2` if there were no separator. With comma-separated tokens, `data.split(",")` gives complete tokens, and `int(token)` parses the whole number, including negative values such as `"-12"`. See [Calling join before converting every serialized token to a string](../common-mistakes.md#calling-join-before-converting-every-serialized-token-to-a-string) and [Treating serialized values as single characters](../common-mistakes.md#treating-serialized-values-as-single-characters).

## Deserialize: consume tokens and return where reading stopped

The serialized token stream is read in preorder. Each recursive call needs to answer two questions:

1. What subtree root did this call build?
2. Which token index did this call finish consuming?

The second answer is what lets the parent know where the next subtree starts. Define the recursive contract as:

```text
dfs(i) -> (subtree_root, last_consumed_index)
```

`i` is the index of the token where this call starts. The call consumes a contiguous part of the token list beginning at `i`, builds the subtree represented by those tokens, and returns both the subtree root and the index of the last token it consumed.

### Base case: the next token is `N`

If `tokens[i] == "N"`, there is no node to create. The null token itself has been consumed, so the call returns:

```python
return None, i
```

The index is still part of the return value. Returning only `None` would tell the parent that the subtree is empty, but it would not tell the parent where the null token was consumed.

### Recursive case: create the node, then read left and right

The token at `i` is a node value. Consume it by creating the node:

```python
node = TreeNode(int(tokens[i]))
```

The left subtree starts at the next token, `i + 1`:

```python
left, leftIndex = dfs(i + 1)
node.left = left
```

The left call returns the **last index it consumed**, not the index after it. The right subtree therefore starts at `leftIndex + 1`:

```python
right, rightIndex = dfs(leftIndex + 1)
node.right = right
```

Now the entire subtree has been read, and its last token is the last token consumed by the right subtree. Return that index to the parent:

```python
return node, rightIndex
```

Returning `i` here would return the index of the current node's token. That index only covers the root of this subtree, not its children. Returning `leftIndex` would drop the right subtree from the caller's view. The parent must receive the end of the **whole** subtree, which is `rightIndex`.

### Trace of the example

Use the tokens from the example:

```text
index:   0  1  2  3  4  5  6  7  8  9 10
token:   1  2  N  N  3  4  N  N  5  N  N
```

```text
dfs(0):  token 1 -> create node 1
         left  = dfs(1)
dfs(1):  token 2 -> create node 2
         left  = dfs(2)
dfs(2):  token N -> return (None, 2)
         right = dfs(3)
dfs(3):  token N -> return (None, 3)
         return (node 2, 3)
         right = dfs(leftIndex + 1) = dfs(4)
dfs(4):  token 3 -> create node 3
         left  = dfs(5)
dfs(5):  token 4 -> create node 4
         left  = dfs(6)  -> (None, 6)
         right = dfs(7)  -> (None, 7)
         return (node 4, 7)
         right = dfs(8)
dfs(8):  token 5 -> create node 5
         left  = dfs(9)  -> (None, 9)
         right = dfs(10) -> (None, 10)
         return (node 5, 10)
         return (node 3, 10)
         return (node 1, 10)
```

The top-level call takes the root and ignores the final index because nothing follows the root. Its returned index is the last index of the token list.

## Why the recursion works

The recursive calls partition the token list without overlap:

- A null call consumes exactly one token, the `N` at `i`.
- A node call consumes its own token, followed by the complete left subtree, followed by the complete right subtree.
- Because preorder emits every null marker for a subtree before moving to the next subtree, the left call stops exactly at the last token belonging to the left subtree.
- Its returned `leftIndex` makes the right subtree start at `leftIndex + 1`, and the right call returns the final index of the combined subtree.

Assume the left and right calls consume their subtrees correctly and report their last consumed indices. Then the node call starts at `i`, places the left subtree at `i + 1`, starts the right subtree immediately after the left's last token, and finishes at the right call's last token. That is the same preorder layout produced by `serialize`, so induction gives a correct reconstruction for every tree.

## My solution: preorder with null markers and a consumed index

```python
class Codec:
    def serialize(self, root: TreeNode | None) -> str:
        preorder = []

        def dfs(node: TreeNode | None) -> None:
            if node is None:
                preorder.append(None)
                return

            preorder.append(node.val)
            dfs(node.left)
            dfs(node.right)

        dfs(root)

        return ",".join(
            "N" if value is None else str(value)
            for value in preorder
        )

    def deserialize(self, data: str) -> TreeNode | None:
        tokens = data.split(",")

        def dfs(i: int) -> tuple[TreeNode | None, int]:
            if tokens[i] == "N":
                return None, i

            node = TreeNode(int(tokens[i]))

            left, leftIndex = dfs(i + 1)
            node.left = left

            right, rightIndex = dfs(leftIndex + 1)
            node.right = right

            return node, rightIndex

        root, _ = dfs(0)
        return root
```

The submitted version stored the split tokens in `dataArr`. The clearer name is `tokens`: each element is one complete comma-delimited token, not the original serialized data and not an array of characters. The unused `n = len(dataArr)` was removed as well.

Notice the recursion order. The call at a node creates the node first, then asks for its left subtree, waits for that call to finish and report `leftIndex`, and only then starts the right subtree at `leftIndex + 1`. It does not need to know the size of the left subtree in advance; the left call's returned index is the boundary.

## Complexity

Let `n` be the number of nodes and `h` the height of the tree.

- **Serialization:** visits every node and every missing child, producing `2n + 1` tokens. Time is `O(n)`, and the serialized string uses `O(n)` space (assuming bounded integer values).
- **Deserialization:** reads each token exactly once and creates one `TreeNode` per value token. Time is `O(n)`, and the rebuilt tree uses `O(n)` space for its nodes.
- **Recursion stack:** both helpers recurse to the height of the tree, which is `O(h)` and `O(n)` in the worst case of a skewed tree. The token and tree storage are `O(n)` either way.

## Edge cases

- **Empty tree:** `serialize(None)` returns `"N"`, and `deserialize("N")` reads the null marker and returns `None`.
- **Single node:** serializes as `"1,N,N"`; its two null children consume two tokens, and the call returns index `2`.
- **Negative and multi-digit values:** `"-12"` and `"123"` are split as whole tokens and parsed with `int`, rather than read as separate characters.
- **Node value `0`:** `"0"` is a valid node token, not a null marker. Compare the token with `"N"`, not with a falsy check on the value.
- **Left-only or right-only chains:** null markers still separate the missing side from the existing subtree. A skewed tree also tests recursion depth.
- **Same values at different positions:** identity is not based on values alone; the null markers and recursive positions preserve the shape.

## Common mistakes

- **Using plain preorder without null markers.** `[1, 2, 3]` does not identify where a subtree ends or whether `3` is a child of `1` or `2`. See [Serializing a tree with preorder but no null markers](../common-mistakes.md#serializing-a-tree-with-preorder-but-no-null-markers).
- **Joining the raw preorder list.** `",".join(preorder)` raises `TypeError` for integers and `None`; `",".join(str(preorder))` splits the list representation character by character. Convert each token to a string. See [Calling join before converting every serialized token to a string](../common-mistakes.md#calling-join-before-converting-every-serialized-token-to-a-string).
- **Reading the serialized string character by character.** Multi-digit and negative values are multiple characters; split on the separator and parse whole tokens with `int`. See [Treating serialized values as single characters](../common-mistakes.md#treating-serialized-values-as-single-characters).
- **Testing `node is None` before reading a token in `deserialize`.** There is no node yet; the input is a string. Check `tokens[i] == "N"` before calling `int` or `TreeNode`. See [Checking for a null node before reading the serialized token](../common-mistakes.md#checking-for-a-null-node-before-reading-the-serialized-token).
- **Returning the starting index instead of the consumed index.** `return node, i` makes the parent think the subtree ended at its root token, so later tokens are re-read or skipped. Every branch, including the null base case, must return an index. See [Returning the starting index instead of the consumed index in recursive parsing](../common-mistakes.md#returning-the-starting-index-instead-of-the-consumed-index-in-recursive-parsing).

## To remember

Use preorder with an explicit null marker for every missing child so the stream records the tree's shape. Split serialized text into complete tokens before converting values, and convert each token to a string before joining. In the recursive decoder, `dfs(i)` returns `(node, last_consumed_index)`: the left subtree starts at `i + 1`, the right starts at `leftIndex + 1`, and the parent must receive `rightIndex`. Time is `O(n)` and space is `O(n)`, including the recursion stack in the worst case.
