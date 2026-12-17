# Implement Trie (Prefix Tree): Shared Prefixes, Terminal Flags, and Hash-Map Children

*A trie stores words by sharing their prefixes. Each node represents the prefix read so far, and its children are kept in a hash map keyed by the next character. Inserting a word walks that map and creates only the missing nodes. Searching checks that the path exists **and** that the final node is marked as a complete word; `startsWith` only checks that the path exists.*

Part of the [`leetcode/`](../) section. This is the prefix-sharing structure used for autocomplete, spell checking, and dictionary lookup.

## The problem

> A **trie** (pronounced as "try") or **prefix tree** is a tree data structure used to efficiently store and retrieve keys in a dataset of strings. There are various applications of this data structure, such as autocomplete and spellchecker.
>
> Implement the `Trie` class:
>
> - `Trie()` initializes the trie object.
> - `insert(word)` inserts the string `word` into the trie.
> - `search(word)` returns `true` if the string `word` is in the trie (i.e., was inserted before), and `false` otherwise.
> - `startsWith(prefix)` returns `true` if there is a previously inserted string `word` that has the prefix `prefix`, and `false` otherwise.

```text
Example
Input:
["Trie", "insert", "search", "search", "startsWith", "insert", "search"]
[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]

Output:
[null, null, true, false, true, null, true]
```

After inserting `"apple"`:

- `search("apple")` is `true`.
- `search("app")` is `false` even though the path `a -> p -> p` exists, because `"app"` was not marked as a complete word.
- `startsWith("app")` is `true` because the path exists.

After inserting `"app"`, `search("app")` becomes `true`.

The constraints are `1 <= word.length, prefix.length <= 2000`, all characters are lowercase English letters, and there are at most `3 * 10^4` calls.

## Words share prefixes

A list of words would require comparing a query against many full strings. A trie walks a query one character at a time instead:

```text
root
 └─ a
    └─ p
       ├─ p
       │  └─ l
       │     └─ e   (apple ends here)
       └─ e          (ape ends here)
```

The path `a -> p` is stored once and shared by `"apple"` and `"ape"`. Inserting `"ape"` after `"apple"` follows the existing `a` and `p` nodes and creates only the missing `e` node. That prefix sharing is the point of the structure.

Each node needs two things:

1. **Children:** a map from character to child node. The map contains only characters that actually exist below this node.
2. **`isCompleteWord`:** whether a word ends at this node.

The character itself does not need to be stored on the node. The parent's map already uses the character as the key, and the node only needs to know its children and whether it terminates a word.

## Inserting: reuse the path, create only missing nodes

The first instinct is to create a fresh node for every character on every insert:

```python
# Wrong: overwrites earlier words and duplicates shared prefixes
for i in range(len(word)):
    node = Node(word[i])
    tail.map[word[i]] = node
    tail = node
```

If `"apple"` is already in the trie and `"ape"` is inserted, this replaces the existing `a` node with a new one on the first character. The old `"apple"` branch below it is lost.

The fix is to look up each character before creating a node:

```python
node = tail.map.get(word[i], None)
if node is None:
    node = Node(word[i])
    tail.map[word[i]] = node
tail = node
```

`tail.map.get(...)` returns the existing child when the prefix is already present. Only a missing edge creates a new node and records it in the parent's map. After moving to the child, `tail` always points to the node for the prefix processed so far.

Once the loop finishes, `tail` is the node for the final character. That node gets the terminal flag:

```python
tail.isCompleteWord = True
```

The flag is set after the loop, not inside it, so only the end of the word is marked. Intermediate nodes represent prefixes, not complete words.

Duplicate insertion is harmless: the path is reused and the final terminal flag is already `True`. Inserting a word that is a prefix of an earlier word, such as `"app"` after `"apple"`, simply marks the existing `p` node as terminal.

## Searching and prefix matching

Both operations walk the same character path, but they answer different questions.

### `search(word)` requires a terminal node

```python
if node is not None and node.isCompleteWord:
    return True
```

Finding every character in order proves the prefix exists. For `search`, the final node must also be marked as a complete word. Otherwise `search("app")` would incorrectly return `True` after only `"apple"` was inserted.

### `startsWith(prefix)` only needs the path

```python
if node is not None:
    return True
```

`startsWith` asks whether **some** inserted word continues from this prefix. It does not matter whether the prefix itself is a complete word. `startsWith("app")` is `True` after `"apple"` is inserted because the path exists.

| Query after `insert("apple")` | Path exists? | Final node terminal? | Result |
| --- | --- | --- | --- |
| `search("apple")` | yes | yes | `True` |
| `search("app")` | yes | no | `False` |
| `startsWith("app")` | yes | no | `True` |
| `search("apx")` | no | — | `False` |
| `startsWith("apx")` | no | — | `False` |

## The code

```python
class Node:
    def __init__(self, char: str, isCompleteWord: bool = False):
        self.map = {}
        self.isCompleteWord = isCompleteWord


class Trie:

    def __init__(self):
        self.map = {}

    def insert(self, word: str) -> None:
        tail = self

        for i in range(len(word)):
            node = tail.map.get(word[i], None)

            # Reuse the existing prefix node; create only when missing.
            if node is None:
                node = Node(word[i])
                tail.map[word[i]] = node

            tail = node

        # The loop ends at the final character's node.
        tail.isCompleteWord = True

    def search(self, word: str) -> bool:
        curr = self
        node = None

        for i in range(len(word)):
            node = curr.map.get(word[i], None)
            if node is None:
                return False
            curr = node

        return node is not None and node.isCompleteWord

    def startsWith(self, prefix: str) -> bool:
        curr = self
        node = None

        for i in range(len(prefix)):
            node = curr.map.get(prefix[i], None)
            if node is None:
                return False
            curr = node

        return node is not None
```

The `char` argument to `Node` is not used inside the node. It is kept here to match the original solution; a minimal node only needs `map` and `isCompleteWord`.

The original `search` ended with `return node and node.isCompleteWord`. For a non-empty word, `node` is a `Node`, so that expression reduces to `node.isCompleteWord`. For an empty word, `node` is `None` and the expression returns `None` instead of `False`. The `node is not None and ...` form above keeps the return type a real boolean. The problem constraints require non-empty words and prefixes, so this does not affect the accepted cases.

## Trace: insert `"apple"` and then `"ape"`

After `insert("apple")`:

```text
root --a--> node --p--> node --p--> node --l--> node --e--> node (terminal)
```

Now `insert("ape")`:

```text
i = 0, char = 'a': root.map has 'a'      -> reuse node
i = 1, char = 'p': node.map has 'p'      -> reuse node
i = 2, char = 'e': node.map has no 'e'   -> create node, attach at 'e'
loop ends: tail is the new 'e' node     -> tail.isCompleteWord = True
```

The `"apple"` suffix under the first `p` is untouched. The trie now has two terminal nodes below the same `"ap"` prefix.

## Time and space complexity

Let `L` be the length of the word or prefix passed to an operation, and let `T` be the total number of characters across all inserted words.

- **`insert(word)`: `O(L)` time.** One map lookup per character, plus one node creation and map write when the edge is missing.
- **`search(word)`: `O(L)` time.** Walk at most `L` edges, then check one boolean.
- **`startsWith(prefix)`: `O(L)` time.** Walk at most `L` edges and return whether the path exists.
- **Space:** each inserted character can create at most one node, so the trie stores `O(T)` nodes in total. Each node has a hash map of its existing children. Prefix sharing can make this much smaller than storing all words separately.
- **Auxiliary space per operation:** `O(1)` apart from the input; `insert` allocates up to `O(L)` new nodes in the worst case, which is part of the trie's stored size.

The lookups and insertions are `O(1)` expected time per character in Python's hash map, giving `O(L)` expected time per operation.

A fixed array of 26 child pointers would remove hashing and make the alphabet explicit, at the cost of 26 slots per node. A hash map stores only children that exist, which is better when the trie is sparse or the alphabet is large.

## Edge cases

- **A prefix of an inserted word:** `startsWith("app")` is `True` after `insert("apple")`; `search("app")` is `False` until `"app"` itself is inserted.
- **A longer word after its prefix:** `insert("app")` then `insert("apple")` reuses the `app` path and appends `l`, `e`. It does not clear the terminal flag on `app`.
- **Duplicate insert:** the path already exists, and setting `isCompleteWord = True` again changes nothing.
- **Missing branch early:** if a character is absent at any step, both `search` and `startsWith` return `False` immediately. There is no need to inspect the rest of the word.
- **Single-character words:** one edge from the root and a terminal flag on that child.
- **Empty word or prefix:** LeetCode's constraints require length at least `1`, so these inputs do not occur. If they did, `search("")` would be `False` because the root is not a terminal word, and `startsWith("")` would logically be `True` for any trie; the implementation returns `False` for the empty prefix because `node` remains `None`. Handle that case explicitly if the constraints allow empty strings.

## Mistakes worth naming

**Overwriting existing path nodes on insert.** Creating `Node(word[i])` unconditionally and assigning it into `tail.map` replaces an existing subtree. Insert `"ape"` after `"apple"` and the `"apple"` branch disappears. Always `get` first and create only when the child is missing. See [overwriting existing trie children on insert](../common-mistakes.md#overwriting-existing-trie-children-on-insert).

**Marking every node as a complete word.** Setting `isCompleteWord = True` inside the loop makes every prefix a word, so `search("app")` returns `True` after only `"apple"`. Set the flag once on `tail` after the loop ends.

**Forgetting the terminal flag in `search`.** Returning `True` as soon as the path exists makes `search` behave like `startsWith`. A prefix node is not a word unless a word ended there.

**Requiring the terminal flag in `startsWith`.** The opposite mistake rejects `"app"` after `"apple"` was inserted. `startsWith` only asks whether the prefix has a path in the trie.

**Forgetting to advance `tail` after lookup or creation.** If `tail` stays at the parent, the next character is attached to the wrong node and the last node marked terminal is wrong. The child node becomes the new `tail` on every iteration.

**Using the wrong map for the next lookup.** After choosing a child, the next lookup must be on `node.map`, not on the root's map or the previous parent's map. The `curr = node` / `tail = node` update is what keeps the walk moving down the path.

**Checking only child existence in `search` and calling it a match.** A path through the trie is only a prefix. The final terminal flag is what distinguishes an inserted word from a prefix of a longer word.

## To remember

A trie node holds a map of children and an `isCompleteWord` flag. The parent's map key stores the character; the node itself does not need to store it. On `insert`, reuse existing children and create only missing edges, then mark the final node terminal. On `search`, require both the full path and the terminal flag. On `startsWith`, require only the path. The cost is `O(L)` per operation and `O(T)` total nodes across all inserted words.
