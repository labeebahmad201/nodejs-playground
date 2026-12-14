# Clone Graph: Register the Copy Before You Recurse

*A deep copy of a graph hits a chicken-and-egg problem: a clone needs its neighbors, but the neighbors need their clones. The old-to-new identity map breaks the cycle. Create the clone, store it in the map immediately, then recurse. When the cycle comes back to the same original, the map returns the copy that is already waiting.*

Part of the [`leetcode/`](../) section. This is the graph version of the identity-map idea in [Copy List with Random Pointer](../13-copy-list-with-random-pointer/).

## The problem

> Given a reference of a node in a connected undirected graph, return a deep copy (clone) of the graph.
>
> Each node in the graph contains a value (`int`) and a list (`List[Node]`) of its neighbors.
>
> ```python
> class Node:
>     def __init__(self, val=0, neighbors=None):
>         self.val = val
>         self.neighbors = neighbors if neighbors is not None else []
> ```

The test input is serialized as an adjacency list, but the function receives a reference to the first node. The function must return a reference to the clone of that same node. There is no separate head, because a graph does not have one.

```text
Example 1
Input:  adjList = [[2, 4], [1, 3], [2, 4], [1, 3]]
Output: [[2, 4], [1, 3], [2, 4], [1, 3]]
```

```text
Example 2
Input:  adjList = [[]]
Output: [[]]
```

```text
Example 3
Input:  adjList = []
Output: []
```

The constraints are `0 <= number of nodes <= 100`, `1 <= Node.val <= 100`, all node values are unique, there are no repeated edges and no self-loops, and the graph is connected and undirected.

Problem link: [Clone Graph](https://leetcode.com/problems/clone-graph/) (LeetCode 133).

The empty graph matters: the given `node` can be `None`, so the function must return `None` rather than trying to clone a non-node.

## What "deep copy" means

A deep copy needs three things:

1. Every node in the result is a **new object**.
2. Every neighbor list is a **new list**.
3. Every neighbor reference points at a **new node**, not at an original node.

A copy that creates new nodes but leaves their `neighbors` pointing at the original graph is only a shallow copy. The values look right, but mutating one graph mutates the other.

## The chicken-and-egg problem

For the four-node cycle:

```text
1 ── 2
│    │
4 ── 3
```

the adjacency lists are:

```text
1: [2, 4]
2: [1, 3]
3: [2, 4]
4: [1, 3]
```

Start at node `1`. To build its clone:

```text
clone 1'
```

Now `1'.neighbors` needs copies of `2` and `4`. But `2`'s copy needs copies of `1` and `3`; `3`'s copy needs copies of `2` and `4`; and `4`'s copy needs copies of `1` and `3`. The dependency goes around the cycle and comes back to `1`.

If the recursion does not remember that `1` already has a copy, it does this:

```text
1 -> 2 -> 3 -> 4 -> 1 -> 2 -> 3 -> ...
```

It never reaches a base case, or it creates multiple copies of the same original. The graph has a cycle, so "finish one node before moving on" cannot work.

The missing piece is identity: when the recursion comes back to original `1`, it needs a way to answer, "which copy belongs to this exact original?" That is what the `oldToNew` map stores.

## The invariant

Keep one map:

```text
oldToNew: original node -> cloned node
```

The invariant is: **as soon as a clone exists, it is in the map.**

On every DFS call:

1. If the original is already in `oldToNew`, return its clone. This is both the visited check and the reference lookup.
2. Otherwise, create a new node with the same value.
3. **Put the new node in `oldToNew` before doing anything else.**
4. For each neighbor, recursively clone it and append the returned clone to the new node's neighbor list.
5. Return the new node.

Step 3 is the part that breaks the cycle. The clone is a stable shell; its `neighbors` list starts empty and is filled in later, but the object identity exists immediately. When a deeper call reaches the same original, it finds the shell and returns it instead of creating another one.

This is a **placeholder before recursion** pattern: create the object, register it, then fill in the references that depend on other objects.

## Walkthrough

Start with `dfs(1)`:

| Call | Map after the first line | What happens |
| --- | --- | --- |
| `dfs(1)` | `1 -> 1'` | create `1'`, register it |
| `dfs(2)` | `1 -> 1'`, `2 -> 2'` | create `2'`, register it |
| `dfs(1)` again | unchanged | `1` is already in the map, return `1'` |
| `dfs(3)` | add `3 -> 3'` | create `3'` |
| `dfs(4)` | add `4 -> 4'` | create `4'` |
| `dfs(1)` again | unchanged | return `1'` |
| `dfs(3)` again | unchanged | return `3'` |

The second visit to `1` is the cycle closing. Because `1` was registered before its neighbors were explored, the call returns the existing `1'` immediately. No second node is created.

The returns unwind and attach the references:

```text
2'.neighbors = [1', 3']
4'.neighbors = [1', 3']
3'.neighbors = [2', 4']
1'.neighbors = [2', 4']
```

Every reference is a clone. No original node appears in the copied graph.

## The code

```python
from typing import Optional


class Solution:
    def cloneGraph(self, node: Optional["Node"]) -> Optional["Node"]:
        oldToNew = {}

        def dfs(node: "Node") -> "Node":
            if node in oldToNew:
                return oldToNew[node]

            clone = Node(node.val)
            oldToNew[node] = clone  # register before recursing

            for neighbor in node.neighbors:
                # Do not append to node.neighbors: that mutates the input.
                clone.neighbors.append(dfs(neighbor))

            return clone

        return dfs(node) if node else None
```

The map lookup is the visited check. There is no separate `visited` set, because a set would only say "seen"; it would not say which clone to return.

The clone's `neighbors` list is created by `Node(node.val)`. The loop appends to that new list. The original node's list is only read, never modified.

The `if node else None` handles the empty graph. Without it, `dfs(None)` would try to read `None.val` and raise `AttributeError`.

## Why the key is the node, not the value

The map answers: **given this original node, which clone belongs to it?**

The problem guarantees unique values, so a value-keyed map happens to work on LeetCode. But the identity map is the correct general solution. A graph can contain two nodes with the same value, and they may have different neighbors. Keying by value would merge them into one clone and silently change the graph structure.

Python uses object identity for hashing by default when the class does not define `__eq__` and `__hash__`. The `Node` class does not, so `oldToNew[node]` compares the exact object. That is the notion of "same node" that a graph copy needs.

## Recursion and dependency order

The general lesson is about creation order:

- If `A` depends on `B` and there is no cycle, create `B` first, then attach it to `A`.
- If `A` and `B` depend on each other, you cannot finish either one first. Create the shell for `A`, register it, create `B`, and let `B` point at the registered shell. Then finish filling `A`.

The recursion is what lets the current call pause, build the dependency, and resume with a reference. The map is what makes the paused shell visible to the recursive calls that come back around the cycle.

That is why the order is `create -> register -> recurse`, not `create -> recurse -> register`. By the time the recursion returns to the current node, the map must already know about it.

## Cost

Let `V` be the number of nodes reachable from the given node and `E` the number of undirected edges in that component.

- Each node is cloned once. Later DFS calls for the same node return from the map in `O(1)`.
- Each node's neighbor list is iterated once, when that node is first cloned.
- Across all nodes, the total number of neighbor entries is `2E`, because each undirected edge appears in both endpoints' lists.
- Time: `O(V + E)`.
- Space: `O(V)` for `oldToNew`, plus `O(V)` recursion depth in the worst case (a path-shaped graph), plus the output graph itself, which has `O(V + E)` node-and-neighbor storage.

### Counting the neighbor loops

`2E` is already the total number of neighbor entries in the whole graph. It is not the number of neighbors per node, so the loop cost is not `V * 2E`.

For the 4-cycle, the loop length changes by node:

| Node | Neighbor list | Loop iterations |
| --- | --- | ---: |
| 1 | `[2, 4]` | 2 |
| 2 | `[1, 3]` | 2 |
| 3 | `[2, 4]` | 2 |
| 4 | `[1, 3]` | 2 |

```text
2 + 2 + 2 + 2 = 8 = 2 * 4 = 2E
```

The code processes each node once and each adjacency entry once:

```text
V node clones + 2E neighbor entries
```

Multiplying `2E` by `V` would process every adjacency entry once per node, but each entry belongs to exactly one node's list. The only valid multiplication shortcut is `V * average_degree`, and `average_degree = 2E / V`:

```text
V * (2E / V) = 2E
```

If the degrees differ, add the per-node loop lengths instead of forcing one multiplier.

The problem's graph is connected, so `V` is the total number of nodes. If the input were disconnected, only the component reachable from `node` would be cloned, which is the correct behavior for a reference-based clone.

An iterative BFS/DFS would use the same `O(V + E)` time and `O(V)` map, replacing the recursion stack with an explicit queue or stack. The map, not the traversal order, is what prevents duplicates.

## Edge cases

- **`node is None`.** Return `None`.
- **One node with no neighbors.** Create one clone, register it, skip the loop, return it.
- **A self-loop.** The problem disallows it, but the map would still handle it: the clone is registered before the loop, so the self-reference resolves to the clone.
- **A cycle.** The map returns the existing clone when the cycle closes.
- **A path or tree.** There are no cycles, but the map still prevents duplicate copies when a node is reached by more than one path.
- **A densely connected graph.** Time grows with the number of edges, so `O(V + E)`, not `O(V)`.
- **Duplicate values.** The identity map keeps distinct originals distinct. A value-keyed map could merge them.

## Mistakes worth naming

**Appending cloned neighbors to the original node.** `node.neighbors.append(dfs(neighbor))` mutates the input graph and leaves `clone.neighbors` empty. It can also change the list that the `for` loop is iterating. Append to `clone.neighbors` instead. See [appending cloned neighbors to the original node](../common-mistakes.md#appending-cloned-neighbors-to-the-original-node).

**Registering the clone after the recursive calls.** If `oldToNew[node] = clone` comes after the neighbor loop, a cycle comes back to a node that is not in the map yet, so it clones again. The graph never terminates. Register before recursing. See [registering a cloned graph node after its neighbors](../common-mistakes.md#registering-a-cloned-graph-node-after-its-neighbors).

**Assigning the original neighbor list to the clone.** `clone.neighbors = node.neighbors` creates a new node but points it at the old graph. The neighbor list is shared, and every element is an original node. Build a new list and append `dfs(neighbor)`. See [shallow-copying a graph node's neighbor list](../common-mistakes.md#shallow-copying-a-graph-nodes-neighbor-list).

**Appending the original neighbor without cloning it.** `clone.neighbors.append(neighbor)` copies the node but not the graph. The clone points back into the input.

**Forgetting the `None` base case.** The empty graph is valid input. Check `if not node` before reading `node.val`. See [calling a graph DFS on a null node](../common-mistakes.md#calling-a-graph-dfs-on-a-null-node).

**Using a visited set but no map.** A set can tell you that a node was seen, but it cannot tell you which clone to return. The map is the visited structure and the reference table at the same time.

**Using node values as the map key.** It happens to work because LeetCode values are unique, but it is not a deep-copy invariant. Distinct nodes can share a value in a general graph.

**Returning the original node.** The function must return the clone of the given node, not the input reference. Returning `node` makes the "copy" an alias.

**Letting the clone share the original's neighbor list.** A new node with an old list is a shallow copy. The deep-copy check is not just "different node object"; it is "no original object is reachable from the result."

## To remember

A graph deep copy needs an `original -> clone` map from the start. On the first visit, create the clone and **register it before exploring neighbors**. Then recurse; when the cycle returns, the map supplies the existing clone instead of creating a duplicate. Append the returned clones to the new node's list, never to the original's. The result is `O(V + E)` time and `O(V)` auxiliary space. The general pattern is: create the shell, register its identity, recurse for the dependencies, then fill in the references when they return.
