# LRU Cache: Hash Map Plus a Doubly Linked List

*A hash map answers "where is this key?" in `O(1)`. A doubly linked list answers "what is least recent, and what is most recent?" in `O(1)`. The cache stores the same node in both structures: the map finds it, and the list orders it.*

Part of the [`leetcode/`](../) section.

## The problem

> Design a data structure that follows the constraints of a Least Recently Used (LRU) cache.
>
> Implement the `LRUCache` class:
>
> - `LRUCache(int capacity)` initializes the cache with a positive size `capacity`.
> - `int get(int key)` returns the value of the key if it exists, otherwise `-1`.
> - `void put(int key, int value)` updates the value of the key if it exists. Otherwise, adds the key-value pair to the cache. If the number of keys exceeds `capacity`, evict the least recently used key.

```text
Input
["LRUCache", "put", "put", "get", "put", "get", "put", "get", "get", "get"]
[[2],       [1, 1], [2, 2], [1],  [3, 3], [2],  [4, 4], [1],  [3],  [4]]

Output
[null, null, null, 1, null, -1, null, -1, 3, 4]
```

The constraints are `1 <= capacity <= 3000`, `0 <= key <= 10^4`, `0 <= value <= 10^5`, and at most `2 * 10^5` calls to `get` and `put`.

## Why an array is not enough

An array can store keys, but it cannot answer the two questions the cache asks without moving data or scanning. Evicting the oldest element from the front shifts every remaining element left, which is `O(n)`. Moving a key to the most-recently-used side has the same problem: removing it from the middle leaves a hole, and closing the hole shifts the suffix. Even a dynamic array does not remove the shifting cost.

A frequency map is not a substitute either. LRU is about **recency**, not how many times a key was used. A key used a hundred times last week should still be evictable before a key used once just now. A count does not encode when the last use happened, so finding the minimum count would still require scanning or a second ordered structure.

The operation we need is individual deletion and reinsertion in constant time. That is the use case for a linked list.

## Why a doubly linked list

A node can be unlinked from a linked list in `O(1)` once we have a reference to it. The catch is that removing a node changes the `next` pointer of the node before it. In a singly linked list, a node has no reference to its predecessor, so removing it means walking from the head until the previous node is found. That is `O(n)` again.

A doubly linked list stores both `prev` and `next`. With a reference to the node, we can reach both neighbors immediately, so removal and insertion are constant-time pointer changes. The extra `prev` pointer is what buys the `O(1)` deletion.

## Why the hash map and the list are paired

The hash map cannot maintain order efficiently; the linked list cannot find a key by value efficiently. Together they cover each other's weakness:

- The map goes from `key` to `Node` in average `O(1)`.
- The list orders those same nodes from least recent to most recent.
- The map does not store a separate value. It stores the node, and the node holds both the key and the value.

A node must store its `key`, not just its value. When the cache evicts the least-recently-used node, it has the node but needs the key to delete the corresponding entry from the hash map.

## The recency invariant

Two sentinel nodes bracket the list:

```text
lru sentinel <-> least recent <-> ... <-> most recent <-> mru sentinel
```

`lru` and `mru` are dummy nodes. They are not real cache entries and are never put in the hash map. The actual least-recently-used entry is `self.lru.next`, and the actual most-recently-used entry is `self.mru.prev`.

From left to right, the list is ordered from least recent to most recent. That single invariant drives every operation:

- A `get` that hits is a use, so the node moves to the most-recently-used end.
- A `put` that updates an existing key changes the value and moves the node to the most-recently-used end.
- A new `put` inserts the new node at the most-recently-used end.
- Eviction removes `self.lru.next`, the least-recently-used real node.

The sentinels remove the empty-list special cases. Inserting into an empty cache and removing the only real node both update the same sentinel pointers as every other operation. Without them, every insert and remove would need a branch for "no neighbor on this side."

## Pointer surgery: save the neighbors first

The pattern that keeps linked-list updates from turning into a tangle is:

> Save every node you are about to touch, then rewire the pointers.

For removal, the node's two neighbors are the only things needed. Save them before changing anything:

```python
nextNode = node.next
prev = node.prev

nextNode.prev = prev
prev.next = nextNode
```

```text
before:  prev <-> node <-> nextNode
after:   prev <-> nextNode
```

If `node.next` or `node.prev` is overwritten before the other side is saved, the reference needed to reconnect the list is gone. Saving both first also makes the two assignments independent of their order.

For insertion, the caller has already identified the two boundary nodes: the node that will become the new node's predecessor, and the node that will become its successor. The new node needs both of its outgoing pointers set, and each boundary needs one incoming pointer updated:

```python
def _insert(self, node: Node, prev: Node, nextNode: Node) -> None:
    node.next = nextNode
    node.prev = prev

    nextNode.prev = node
    prev.next = node
```

```text
before:  prev <-> nextNode
after:   prev <-> node <-> nextNode
```

That is the four-pointer rule: two pointers leave the new node, and two pointers enter it from its neighbors. The same idea appears when reversing a linked list: save `curr.next` before overwriting it. The [reverse-instead-of-stack](../techniques/reverse-instead-of-stack.md) note works through that version of the same hazard.

## Remove first, then find the insertion point

There is one order-sensitive detail in an LRU cache. When a node is moved to the most-recently-used end, remove it from its current position **before** reading `self.mru.prev`:

```python
self._remove(node)

oldPrev = self.mru.prev
nextNode = self.mru
self._insert(node, oldPrev, nextNode)
```

If the node being moved was already the most-recently-used entry, then `self.mru.prev` was that node itself. Saving that value before the removal and then inserting the node before it would make the node its own predecessor and corrupt the links. Removing first makes `self.mru.prev` the new most-recently-used neighbor, which is the correct insertion point.

The same order holds in `put`: if the key already exists, remove the old node first, then compute the insertion boundaries.

## The `get` operation

A `get` does two things, not one. It returns the value if the key exists, and it records a use by moving the node to the most-recently-used end. If `get` did not move the node, the cache would evict in insertion order, which is FIFO, not LRU.

A miss returns `-1` and changes nothing. A hit removes the node from its old position and reinserts it before `self.mru`, so it becomes the most recent entry.

## The `put` operation

There are two branches:

- If the key already exists, update `node.val` and move the same node to the most-recently-used end. The hash map still points to the same node, and the size does not change.
- If the key is new, create a node, put it in the hash map, and insert it at the most-recently-used end.

After insertion, the cache may have one entry too many. The check is `len(self.hashMap) > self.capacity`. When it is true, evict `self.lru.next`: unlink it from the list and delete its key from the hash map. Both halves are required. Unlinking alone leaves the map pointing at a node that is no longer in the cache.

## Dry run with capacity 2

Start with the two sentinels pointing at each other:

```text
lru <-> mru
```

`put(1, 1)` inserts before the MRU sentinel:

```text
lru <-> (1, 1) <-> mru
```

`put(2, 2)` inserts before the MRU sentinel, so `2` becomes most recent:

```text
lru <-> (1, 1) <-> (2, 2) <-> mru
```

`get(1)` hits. Remove `(1, 1)` and reinsert it before the MRU sentinel:

```text
lru <-> (2, 2) <-> (1, 1) <-> mru      return 1
```

`put(3, 3)` inserts `3`, making the size `3`:

```text
lru <-> (2, 2) <-> (1, 1) <-> (3, 3) <-> mru
```

The size is over capacity, so evict `lru.next`, which is `(2, 2)`:

```text
lru <-> (1, 1) <-> (3, 3) <-> mru
```

`get(2)` misses and returns `-1`. `put(4, 4)` inserts `4` and evicts the current least recent, `(1, 1)`:

```text
lru <-> (3, 3) <-> (4, 4) <-> mru
```

`get(1)` misses and returns `-1`. `get(3)` hits, so `3` moves to the most-recently-used end:

```text
lru <-> (4, 4) <-> (3, 3) <-> mru      return 3
```

`get(4)` hits, so `4` moves to the most-recently-used end:

```text
lru <-> (3, 3) <-> (4, 4) <-> mru      return 4
```

The output matches `[null, null, null, 1, null, -1, null, -1, 3, 4]`.

## The code

```python
from __future__ import annotations


class Node:
    def __init__(
        self,
        key: int,
        val: int,
        prev: Node = None,
        nextNode: Node = None,
    ):
        self.key = key
        self.val = val
        self.prev = prev
        self.next = nextNode


class LRUCache:
    def __init__(self, capacity: int):
        # Sentinels; the real LRU is self.lru.next and the real MRU is self.mru.prev.
        self.lru = Node(0, 0)
        self.mru = Node(0, 0)
        self.lru.next = self.mru
        self.mru.prev = self.lru
        self.capacity = capacity

        self.hashMap = {}

    def get(self, key: int) -> int:
        if key in self.hashMap:
            node = self.hashMap[key]

            # Remove first. If this node was the MRU, mru.prev was this node.
            self._remove(node)

            oldPrev = self.mru.prev
            nextNode = self.mru
            self._insert(node, oldPrev, nextNode)

            return self.hashMap[key].val

        return -1

    def _remove(self, node: Node) -> None:
        # Save both neighbors before changing either pointer.
        nextNode = node.next
        prev = node.prev

        # Link the neighbors to each other.
        nextNode.prev = prev
        prev.next = nextNode

    def _insert(self, node: Node, prev: Node, nextNode: Node) -> None:
        # Two pointers leave the new node.
        node.next = nextNode
        node.prev = prev

        # Two pointers enter it from the boundary nodes.
        nextNode.prev = node
        prev.next = node

    def put(self, key: int, value: int) -> None:
        node = self.hashMap.get(key, None)
        if node:
            node.val = value  # Update the value if the key already exists.
            self._remove(node)
        else:
            # The node is new, so add it to the map as well as the list.
            node = Node(key, value)
            self.hashMap[node.key] = node

        nextNode = self.mru
        oldPrev = self.mru.prev
        self._insert(node, oldPrev, nextNode)

        if len(self.hashMap) > self.capacity:
            # The least recently used real node is lru.next.
            node = self.lru.next
            self._remove(node)
            del self.hashMap[node.key]
```

## Private helpers in Python

Python has no `private` keyword and no access modifier that the runtime enforces. The convention is a single leading underscore: `_insert` and `_remove` say "these are internal helpers, not part of the public API." The judge only calls `get` and `put`; the underscore tells a human reader that the other two methods are implementation details.

You can still call them from outside the class. The underscore is a contract, not a lock:

```python
cache = LRUCache(2)
cache._insert(node, prev, next_node)  # works, but breaks the intended boundary
```

A double leading underscore is the other option. It triggers **name mangling**: inside `class LRUCache`, `__insert` becomes `_LRUCache__insert`. Calls like `self.__insert(...)` still resolve correctly, but the method is not actually private; it can be reached through its mangled name. Name mangling is useful for avoiding accidental name collisions with subclasses, not for security.

For these helpers, the single underscore is the right choice. They are ordinary internal methods, and `_insert` / `_remove` keep the public surface to `get` and `put` without making subclassing awkward.

## A Python detail

The `Node` type hints refer to `Node` before the class has finished being defined. `from __future__ import annotations` makes annotations lazy, so this works on older Python versions as well. Without it, an older interpreter may raise `NameError` while defining `Node`; quoting the annotation (`prev: "Node" = None`) is another fix.

## Cost

Every `get` and `put` does an average `O(1)` hash-map lookup and a constant number of pointer changes. A `put` may also evict one node, which is another constant number of pointer changes plus one map deletion. The total is `O(1)` average time per operation.

The space is `O(capacity)`: one node per cached entry, one map entry per node, and two sentinels. The sentinels add a constant amount of memory and remove a whole class of empty-list edge cases.

## Mistakes

**Updating a node's pointers before saving its neighbors.** Once `node.next` is overwritten, the old successor may be unreachable. Save `nextNode` and `prev` first, then reconnect the neighbors. The [common mistakes key](../common-mistakes.md#updating-linked-list-pointers-before-saving-the-neighbors) has the general version.

**Forgetting that `get` refreshes recency.** A hit is a use. If `get` only returns the value, eviction becomes insertion-order FIFO. See the [common mistakes key](../common-mistakes.md#forgetting-that-get-refreshes-recency).

**Saving `mru.prev` before removing a node that is already the MRU.** The saved value is the node itself, and inserting before it corrupts the list. Remove first, then read the new `mru.prev`.

**Forgetting to delete an evicted key from the hash map.** Unlinking the node is only half of eviction. If the map still contains the key, a later `get` can return a value that is no longer in the cache. See the [common mistakes key](../common-mistakes.md#forgetting-to-delete-an-evicted-key-from-the-map).

**Evicting from the wrong end.** The least-recently-used real node is `lru.next`; the most-recently-used real node is `mru.prev`. Evicting `mru.prev` removes the entry that was just used.

**Trying to make one structure do both jobs.** The list cannot find a key without a scan, and the map cannot tell which key is least recent. The two structures must be updated together.

**Using a singly linked list.** Removal needs the predecessor. Without a `prev` pointer, finding it costs a traversal, so the operation is no longer `O(1)`.

## To remember

An LRU cache is a hash map for lookup plus a doubly linked list for order. The map stores nodes, and each node stores its key so eviction can delete the map entry. Sentinels bracket the list: evict `lru.next`, insert before `mru`. A `get` hit and an existing-key `put` both move the node to the MRU end. Save the neighbors before rewiring, and remove a node before computing its new insertion point. Every operation is `O(1)` average time, and the space is `O(capacity)`.
