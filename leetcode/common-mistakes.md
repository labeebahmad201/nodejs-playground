# Common Mistakes

## Contents

- [Forgetting the stack check when popping](#forgetting-the-stack-check-when-popping)
- [Forgetting the left-bound check when incrementing left](#forgetting-the-left-bound-check-when-incrementing-left)
- [Forgetting the right-bound check when decrementing right](#forgetting-the-right-bound-check-when-decrementing-right)
- [Comparing before skipping ignored characters](#comparing-before-skipping-ignored-characters)
- [Checking only odd-length palindrome centers](#checking-only-odd-length-palindrome-centers)
- [Expanding a palindrome center inward](#expanding-a-palindrome-center-inward)
- [Tracking the best length without saving the substring](#tracking-the-best-length-without-saving-the-substring)
- [Misspelling deque or popleft](#misspelling-deque-or-popleft)
- [Checking a grid neighbor before its bounds](#checking-a-grid-neighbor-before-its-bounds)
- [Marking a BFS cell visited when popping](#marking-a-bfs-cell-visited-when-popping)
- [Running a multi-source BFS one source at a time](#running-a-multi-source-bfs-one-source-at-a-time)
- [Marking only the ocean-adjacent cells as reachable](#marking-only-the-ocean-adjacent-cells-as-reachable)
- [Appending BFS nodes instead of their values](#appending-bfs-nodes-instead-of-their-values)
- [Forgetting to append the current BFS level](#forgetting-to-append-the-current-bfs-level)
- [Forgetting the recursion stack when measuring DFS space](#forgetting-the-recursion-stack-when-measuring-dfs-space)
- [Mixing up preorder, inorder, and postorder](#mixing-up-preorder-inorder-and-postorder)
- [Assuming preorder alone identifies the left child](#assuming-preorder-alone-identifies-the-left-child)
- [Treating the inorder root index as the same index in preorder](#treating-the-inorder-root-index-as-the-same-index-in-preorder)
- [Validating a BST by comparing only parent and child](#validating-a-bst-by-comparing-only-parent-and-child)
- [Using non-strict bounds when validating a BST](#using-non-strict-bounds-when-validating-a-bst)
- [Confusing a BST with a heap](#confusing-a-bst-with-a-heap)
- [Using one global visited set for directed cycle detection](#using-one-global-visited-set-for-directed-cycle-detection)
- [Re-exploring courses that are already known to be finishable](#re-exploring-courses-that-are-already-known-to-be-finishable)
- [Initializing indegrees only for courses that appear in prerequisites](#initializing-indegrees-only-for-courses-that-appear-in-prerequisites)
- [Returning a partial topological order when a cycle remains](#returning-a-partial-topological-order-when-a-cycle-remains)
- [Checking only one target when descending a BST for the LCA](#checking-only-one-target-when-descending-a-bst-for-the-lca)
- [Returning a numeric sentinel from a tree DFS](#returning-a-numeric-sentinel-from-a-tree-dfs)
- [Applying the BST LCA shortcut to a general binary tree](#applying-the-bst-lca-shortcut-to-a-general-binary-tree)
- [Comparing each new value with every previous value](#comparing-each-new-value-with-every-previous-value)
- [Iterating the array when only unique values matter](#iterating-the-array-when-only-unique-values-matter)
- [Assuming the input is sorted](#assuming-the-input-is-sorted)
- [Forgetting a tie-breaker when storing objects in a heap](#forgetting-a-tie-breaker-when-storing-objects-in-a-heap)
- [Forgetting to pass the heap to `heappop`](#forgetting-to-pass-the-heap-to-heappop)
- [Reading a heap top at the wrong index](#reading-a-heap-top-at-the-wrong-index)
- [Forgetting the sign when simulating a max-heap](#forgetting-the-sign-when-simulating-a-max-heap)
- [Using a max-heap to keep the largest k elements](#using-a-max-heap-to-keep-the-largest-k-elements)
- [Using a while loop for a one-step change](#using-a-while-loop-for-a-one-step-change)
- [Sorting everything when you only need the minimum](#sorting-everything-when-you-only-need-the-minimum)
  - [When to use what](#when-to-use-what)
  - [Static vs evolving data](#static-vs-evolving-data)
- [Forgetting to cut the old link when appending a node](#forgetting-to-cut-the-old-link-when-appending-a-node)
- [Appending to `dummy` instead of `tail`](#appending-to-dummy-instead-of-tail)
- [Updating linked-list pointers before saving the neighbors](#updating-linked-list-pointers-before-saving-the-neighbors)
- [Forgetting that `get` refreshes recency](#forgetting-that-get-refreshes-recency)
- [Forgetting to delete an evicted key from the map](#forgetting-to-delete-an-evicted-key-from-the-map)
- [Using the wrong inequality in a monotonic stack](#using-the-wrong-inequality-in-a-monotonic-stack)
- [Assuming the candidate interval ends after the current one](#assuming-the-candidate-interval-ends-after-the-current-one)
- [Counting a removal only when the current interval is discarded](#counting-a-removal-only-when-the-current-interval-is-discarded)
- [Processing a meeting start before an end at the same time](#processing-a-meeting-start-before-an-end-at-the-same-time)
- [Skipping duplicates only at the fixed index in 3Sum](#skipping-duplicates-only-at-the-fixed-index-in-3sum)
- [Resetting the best profit when a cheaper buy appears](#resetting-the-best-profit-when-a-cheaper-buy-appears)
- [Forgetting `.items()` when looping over a dictionary](#forgetting-items-when-looping-over-a-dictionary)
- [Assuming a minimum-window substring has a fixed size](#assuming-a-minimum-window-substring-has-a-fixed-size)
- [Comparing window frequencies for exact equality](#comparing-window-frequencies-for-exact-equality)
- [Writing "A has at least B" as a map comparison](#writing-a-has-at-least-b-as-a-map-comparison)
- [Recording the minimum outside the valid-window loop](#recording-the-minimum-outside-the-valid-window-loop)
- [Starting the right pointer at the end of a sliding window](#starting-the-right-pointer-at-the-end-of-a-sliding-window)
- [Decrementing a frequency map by index instead of character](#decrementing-a-frequency-map-by-index-instead-of-character)
- [Assuming iterating a heap returns sorted order](#assuming-iterating-a-heap-returns-sorted-order)
- [Using a separate right-product array when the output can hold it](#using-a-separate-right-product-array-when-the-output-can-hold-it)
- [Forgetting `self` when calling a class helper](#forgetting-self-when-calling-a-class-helper)
- [Testing every candidate in a monotonic search space](#testing-every-candidate-in-a-monotonic-search-space)
- [Using floor division when you need to round up](#using-floor-division-when-you-need-to-round-up)
- [Choosing the largest coin first](#choosing-the-largest-coin-first)
- [Breaking out of the coin loop when a coin exceeds the amount](#breaking-out-of-the-coin-loop-when-a-coin-exceeds-the-amount)
- [Initializing a minimum DP table with zeros](#initializing-a-minimum-dp-table-with-zeros)
- [Treating the recurrence's one as the coin denomination](#treating-the-recurrences-one-as-the-coin-denomination)
- [Forgetting the zero-amount base case](#forgetting-the-zero-amount-base-case)
- [Returning the DP sentinel when no combination works](#returning-the-dp-sentinel-when-no-combination-works)
- [Appending cloned neighbors to the original node](#appending-cloned-neighbors-to-the-original-node)
- [Registering a cloned graph node after its neighbors](#registering-a-cloned-graph-node-after-its-neighbors)
- [Shallow-copying a graph node's neighbor list](#shallow-copying-a-graph-nodes-neighbor-list)
- [Calling a graph DFS on a null node](#calling-a-graph-dfs-on-a-null-node)
- [Returning inside the neighbor loop](#returning-inside-the-neighbor-loop)
- [Pushing already-visited neighbors into the heap](#pushing-already-visited-neighbors-into-the-heap)
- [Using defaultdict without importing it](#using-defaultdict-without-importing-it)
- [Returning the first timestamp at or before the query](#returning-the-first-timestamp-at-or-before-the-query)
- [Using a strict loop bound in a binary search](#using-a-strict-loop-bound-in-a-binary-search)
- [Reversing the bounds when binary searching timestamps](#reversing-the-bounds-when-binary-searching-timestamps)
- [Tracking a maximum in a sorted timestamp search](#tracking-a-maximum-in-a-sorted-timestamp-search)
- [Moving the taller wall inward](#moving-the-taller-wall-inward)
- [Using the wrong width formula for container area](#using-the-wrong-width-formula-for-container-area)
- [Stalling when the two container walls are equal](#stalling-when-the-two-container-walls-are-equal)
- [Moving a pointer before recording the area](#moving-a-pointer-before-recording-the-area)
- [Calling a greedy move safe without a dominance proof](#calling-a-greedy-move-safe-without-a-dominance-proof)
- [Assuming a greedy algorithm always finds the global optimum](#assuming-a-greedy-algorithm-always-finds-the-global-optimum)
- [Taking the largest jump from every index](#taking-the-largest-jump-from-every-index)
- [Requiring an exact jump in the backward scan](#requiring-an-exact-jump-in-the-backward-scan)
- [Using the window end instead of the candidate index](#using-the-window-end-instead-of-the-candidate-index)
- [Running one extra jump after reaching the last index](#running-one-extra-jump-after-reaching-the-last-index)
- [Generating every substring before checking the dictionary](#generating-every-substring-before-checking-the-dictionary)
- [Mutating the current index while matching a word](#mutating-the-current-index-while-matching-a-word)
- [Returning false on the first word mismatch](#returning-false-on-the-first-word-mismatch)
- [Indexing past the end while matching a dictionary word](#indexing-past-the-end-while-matching-a-dictionary-word)
- [Caching the matched word instead of the remaining index](#caching-the-matched-word-instead-of-the-remaining-index)
- [Confusing a word choice with the DP state](#confusing-a-word-choice-with-the-dp-state)
- [Caching an index as false before exhausting every word](#caching-an-index-as-false-before-exhausting-every-word)
- [Expecting memoization to show up on a successful first path](#expecting-memoization-to-show-up-on-a-successful-first-path)
- [Taking the largest house first](#taking-the-largest-house-first)
- [Assuming the answer is the better of the even and odd sums](#assuming-the-answer-is-the-better-of-the-even-and-odd-sums)
- [Reading dp at a negative index for the house two steps back](#reading-dp-at-a-negative-index-for-the-house-two-steps-back)
- [Adding the house two steps back instead of the best prefix](#adding-the-house-two-steps-back-instead-of-the-best-prefix)
- [Treating the skip branch as robbing the previous house](#treating-the-skip-branch-as-robbing-the-previous-house)
- [Confusing a subsequence with a contiguous subarray](#confusing-a-subsequence-with-a-contiguous-subarray)
- [Updating the current dp value while still adding it](#updating-the-current-dp-value-while-still-adding-it)
- [Counting intermediate landings as separate climbing-stairs ways](#counting-intermediate-landings-as-separate-climbing-stairs-ways)
- [Returning sameTree immediately when the current values match](#returning-sametree-immediately-when-the-current-values-match)
- [Falling off the end of a boolean recursive helper](#falling-off-the-end-of-a-boolean-recursive-helper)
- [Forgetting to return the final dfs call](#forgetting-to-return-the-final-dfs-call)
- [Assuming or evaluates both recursive calls](#assuming-or-evaluates-both-recursive-calls)
- [Expecting a deep recursive return to propagate without each frame returning it](#expecting-a-deep-recursive-return-to-propagate-without-each-frame-returning-it)
- [Setting columns to the number of rows](#setting-columns-to-the-number-of-rows)
- [Marking a grid cell visited after exploring it](#marking-a-grid-cell-visited-after-exploring-it)
- [Forgetting to remove a cell from the path-local visited set](#forgetting-to-remove-a-cell-from-the-path-local-visited-set)
- [Overwriting existing trie children on insert](#overwriting-existing-trie-children-on-insert)
- [Forgetting to undo the include choice in subset backtracking](#forgetting-to-undo-the-include-choice-in-subset-backtracking)
- [Confusing combination reuse with restarting the search](#confusing-combination-reuse-with-restarting-the-search)
- [Forgetting to undo the selected set in permutation backtracking](#forgetting-to-undo-the-selected-set-in-permutation-backtracking)
- [Assuming every recursion level has the same branching factor](#assuming-every-recursion-level-has-the-same-branching-factor)
- [Comparing the new value with the deque head instead of the tail](#comparing-the-new-value-with-the-deque-head-instead-of-the-tail)
- [Expiring deque entries by queue length instead of index](#expiring-deque-entries-by-queue-length-instead-of-index)
- [Reading the window maximum before removing the expired front](#reading-the-window-maximum-before-removing-the-expired-front)
- [Initializing the first-window maximum to zero](#initializing-the-first-window-maximum-to-zero)
- [Stopping the sliding window before the last windows](#stopping-the-sliding-window-before-the-last-windows)
- [Maintaining a separate left pointer in a fixed sliding window](#maintaining-a-separate-left-pointer-in-a-fixed-sliding-window)
- [Using the wrong index mapping for a 90-degree matrix rotation](#using-the-wrong-index-mapping-for-a-90-degree-matrix-rotation)
- [Including the closing cell in a rotation ring](#including-the-closing-cell-in-a-rotation-ring)
- [Serializing a tree with preorder but no null markers](#serializing-a-tree-with-preorder-but-no-null-markers)
- [Calling join before converting every serialized token to a string](#calling-join-before-converting-every-serialized-token-to-a-string)
- [Treating serialized values as single characters](#treating-serialized-values-as-single-characters)
- [Checking for a null node before reading the serialized token](#checking-for-a-null-node-before-reading-the-serialized-token)
- [Returning the starting index instead of the consumed index in recursive parsing](#returning-the-starting-index-instead-of-the-consumed-index-in-recursive-parsing)

## Forgetting the stack check when popping

Before popping, guard the loop with `stack and`:

```python
while stack and stack[-1] < current:
    stack.pop()
```

Without the `stack` check, `stack[-1]` can raise `IndexError` once the stack is empty. Python's `and` short-circuits, so the top is only read while the stack is non-empty.

## Forgetting the left-bound check when incrementing left

If the loop reads `nums[left]`, guard the move with the bound:

```python
while left < n and nums[left] < target:
    left += 1
```

The bound must come first so it short-circuits before `nums[left]` is evaluated. Without it, `left` can reach `n` and the next access raises `IndexError`.

The same rule applies when the pointer is skipping characters that do not count. In a palindrome, the skip reads `s[left]` before advancing:

```python
while left < n and not s[left].isalnum():
    left += 1
```

Without `left < n`, a string made entirely of punctuation pushes `left` to `n`, and the next check of `s[left]` raises `IndexError`. Bounding the skip by the other pointer (`left < right`) is tighter: it stops as soon as there is no pair left.

## Forgetting the right-bound check when decrementing right

When the loop reads `nums[right]` while moving `right` left, keep the bound first:

```python
while right >= 0 and nums[right] < target:
    right -= 1
```

The bound must come first so it short-circuits before indexing. In Python, `nums[-1]` does not raise `IndexError`; it silently reads the last element, which can produce a wrong answer instead of stopping at the edge.

The same rule applies when the right pointer skips ignored characters:

```python
while right >= 0 and not s[right].isalnum():
    right -= 1
```

Without `right >= 0`, Python wraps past index `0`: `s[-1]` reads the last character again, so an all-punctuation string can keep moving below zero, read the wrong side, or eventually raise `IndexError`. Bounding the skip by `left < right` stops when the window closes.

## Comparing before skipping ignored characters

When the problem says to ignore some characters, move each pointer to the next character that counts before comparing. Comparing raw characters first treats punctuation, spaces, and other ignored input as meaningful.

```python
# Wrong: compare first, skip later.
if s[left].lower() != s[right].lower():
    return False

# Right: skip to relevant characters first, then compare.
while left < n and not s[left].isalnum():
    left += 1
while right >= 0 and not s[right].isalnum():
    right -= 1

if left < n and right >= 0 and s[left].lower() != s[right].lower():
    return False
```

In [Valid Palindrome](./27-valid-palindrome/), `"a, a"` becomes `"aa"` after cleanup and is a palindrome. If the outer `a`s are compared first, the next iteration compares the comma with the space and returns `False`. The skip has to happen before every comparison, not after a mismatch.

After the skips, the pointers can meet or cross. Stop before comparing when `left >= right`; if you instead bound the skips by the string ends, keep the `left < n` and `right >= 0` guards before indexing. Bounding each skip by the opposite pointer is the tighter version. See [forgetting the left-bound check](#forgetting-the-left-bound-check-when-incrementing-left) and [forgetting the right-bound check](#forgetting-the-right-bound-check-when-decrementing-right).

## Checking only odd-length palindrome centers

Every palindrome has one of two center shapes. A single character center gives odd lengths; the gap between two adjacent characters gives even lengths. A scan that only initializes `left = right = i` never tests the even gaps.

For `s = "cbbd"`:

- odd centers find only one-character palindromes, so the best is `"b"` of length `1`;
- the even center at the gap between indices `1` and `2` compares `"b" == "b"` and expands to `"bb"` of length `2`.

There are `2n - 1` centers: one odd center per character and one even center per adjacent gap. Run both starts for every index:

```python
left = right = i       # odd length, centered on s[i]
left, right = i, i + 1 # even length, centered between s[i] and s[i + 1]
```

The odd start immediately has a valid one-character palindrome; the even start must compare the two adjacent characters before it can expand. An odd-only scan fails on `"cbbd"` and on any longest answer of even length. See [Longest Palindromic Substring](./73-longest-palindromic-substring/).

## Expanding a palindrome center inward

When the candidate boundaries are already known, a palindrome check moves the pointers inward toward each other:

```python
left += 1
right -= 1
```

When growing a palindrome from its center, the pointers must move outward instead:

```python
left -= 1
right += 1
```

Using the inward move during expansion compares characters already inside the current palindrome and then crosses the center; it never reaches the next outer pair. For `"abba"` starting at the gap `(1, 2)`, the palindrome is `"bb"`. Outward expansion compares index `0` (`a`) with index `3` (`a`) and finds `"abba"`; inward movement moves toward index `2` and index `1` and cannot find the outer pair.

The loop bounds stay `left >= 0` and `right < n`. See [Longest Palindromic Substring](./73-longest-palindromic-substring/).

## Tracking the best length without saving the substring

When a problem asks for a maximum or minimum **value**, a single metric may be enough. When it asks for the substring or object that achieves it, the answer and its metric must be updated together:

```python
if right - left + 1 > resLen:
    resLen = right - left + 1
    res = s[left:right + 1]
```

Updating only `resLen` leaves `res` stale or empty, so the function returns the wrong object. Updating `res` without comparing against the best length can overwrite a longer answer with a shorter one. The comparison and both assignments belong in the same `if` block.

This is the pattern in [Longest Palindromic Substring](./73-longest-palindromic-substring/): the required result is the palindrome string, while `resLen` exists only to decide when a longer one has been found.

## Misspelling deque or popleft

The double-ended queue is `deque` (d-e-q-u-e), and removing from its front is `popleft()` with a lowercase `l`:

```python
from collections import deque

queue = deque()
queue.append((r, c))
r, c = queue.popleft()
```

Typos such as `dequ` (missing the final `e`) or `popLeft` (capital `L`) raise `NameError` or `AttributeError`. A list with `pop(0)` is also the wrong queue: it shifts every remaining element and costs `O(n)` per removal. `deque.popleft()` is `O(1)`.

## Checking a grid neighbor before its bounds

A 2D neighbor can be outside the grid, and Python's negative indexes make the wrong order silently read the opposite edge:

```python
# Wrong: with nr = -1, this reads the last row.
if grid[nr][nc] == "1" and nr in range(rows) and nc in range(cols):
    ...
```

The bounds must be checked first so `grid[nr][nc]` is never evaluated for an invalid coordinate:

```python
if nr in range(rows) and nc in range(cols) and grid[nr][nc] == "1":
    ...
```

Python short-circuits left to right. `nr in range(rows)` reads as "`nr` is a valid row index," which is easier to scan than a pair of inequalities.

## Marking a BFS cell visited when popping

Mark a cell visited when it is **enqueued**, not when it is popped. If two neighbors discover the same cell before either pop happens, both will enqueue it. The start cell has the same rule: mark it before the BFS loop starts.

```python
queue = deque([(start_r, start_c)])
visited.add((start_r, start_c))

while queue:
    r, c = queue.popleft()  # current row and column

    for dr, dc in directions:
        nr, nc = r + dr, c + dc  # neighbor row and column
        if (
            nr in range(rows)
            and nc in range(cols)
            and grid[nr][nc] == "1"
            and (nr, nc) not in visited
        ):
            visited.add((nr, nc))   # mark before enqueueing
            queue.append((nr, nc))
```

Marking on pop can still terminate, because the duplicate is skipped once the first copy is marked, but it wastes work and can hide the start-cell bug. Enqueue and mark in the same step.

## Running a multi-source BFS one source at a time

When several nodes are sources at time `0`, all of them belong in the queue before the first pop. Running a complete BFS from one source and then starting the next source in the same visited state is not equivalent: a cell first reached by the first source may have a longer distance than it does from the second, but it is already marked visited, so it is never relaxed. The result can depend on source order and can report a time that is too large.

The fix is initialization, not a different traversal:

```python
queue = deque()
for r in range(rows):
    for c in range(cols):
        if grid[r][c] == 2:
            queue.append((r, c))
```

Then process normal BFS layers. Running separate searches and taking the minimum distance per cell is also correct, but it costs `O(s * mn)` for `s` sources; multi-source BFS does the same work in one pass.

In [Rotting Oranges](./44-rotting-oranges/), every initially rotten orange is a source and one layer is one minute. A related trap is advancing the clock inside the node loop; snapshot the layer with `for _ in range(len(queue))` and increment once after the whole layer produces a next one.

## Marking only the ocean-adjacent cells as reachable

In Pacific Atlantic Water Flow, the cells touching an ocean are **sources**, not the complete reachable set. Setting only those border cells to `True` says that water already at the coast can enter the ocean. It misses every inland cell that can flow through the coast:

```text
border cell height 5 -> touches the Pacific
inland neighbor height 6 -> can flow into 5 -> reaches the Pacific
```

The inland `6` must also be marked. Reachability is transitive, so the search has to continue inland:

```python
def dfs(r, c, reachable):
    reachable[r][c] = True

    for dr, dc in directions:
        nr, nc = r + dr, c + dc

        if not (0 <= nr < rows and 0 <= nc < cols):
            continue
        if reachable[nr][nc]:
            continue

        # Water at the neighbour can flow into this cell.
        if heights[nr][nc] >= heights[r][c]:
            dfs(nr, nc, reachable)
```

The border loops only seed the search. The recursive call is what propagates reachability from the ocean edge to the interior. The reverse comparison is `neighbor >= current`; using `neighbor <= current` walks downhill from the ocean and marks cells that cannot actually reach it.

This is a multi-source flood fill, but unlike a shortest-path BFS it has no distance clock. Every border cell of an ocean contributes to the same boolean reachability set.

See [Pacific Atlantic Water Flow](./68-pacific-atlantic-water-flow/).

## Appending BFS nodes instead of their values

A BFS queue holds nodes, but the answer usually holds values. Appending the node itself runs without error and still produces the wrong output:

```python
node = queue.popleft()
level.append(node)      # wrong: a TreeNode, not an int
level.append(node.val)  # correct: the value
```

In a level-order traversal, the return type is `list[list[int]]`, so each inner list must contain integers. A list of `TreeNode` objects does not satisfy that contract, and printing it shows objects such as `<TreeNode object at 0x...>` instead of the values.

## Forgetting to append the current BFS level

Building `level` is only half of a level-order traversal. If `level` is filled but never appended to the answer, each iteration overwrites it and the function returns an empty list:

```python
while queue:
    level = []
    for _ in range(len(queue)):   # snapshot one level
        node = queue.popleft()
        level.append(node.val)
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)

    answer.append(level)           # attach the finished level
```

The `len(queue)` snapshot must be taken before the inner loop enqueues children; otherwise the loop mixes the next level into the current one. After the inner loop, the level is complete, so append it to the outer answer exactly once. This is the same layer boundary used in [Rotting Oranges](./44-rotting-oranges/).

## Forgetting the recursion stack when measuring DFS space

A depth-first traversal visits every node once, so its time is `O(n)`. Its auxiliary space is not `O(1)`: a recursive DFS keeps one call frame for each node on the current root-to-leaf path. While the search is exploring one branch, the ancestors are still in memory waiting for their recursive calls to return.

For a tree of height `h`, the recursion stack is `O(h)`:

- A balanced tree has `h = O(log n)`, so the stack is `O(log n)`.
- A skewed tree has `h = n`, so the stack is `O(n)`.

The same accounting applies to an iterative DFS with an explicit stack: the stack holds the current path or frontier, not a constant number of items. A BFS queue is also not constant; it holds a level, and the widest level can be `O(n)`.

Do not summarize DFS as "`O(n)` time and `O(1)` space." The constant-space claim only counts scalar variables and ignores the call stack. In [Maximum Depth of Binary Tree](./28-maximum-depth-of-binary-tree/), the recursion depth is the tree height, so the cost is `O(n)` time and `O(h)` space. A skewed tree can also exceed Python's default recursion limit, which is a practical reason to use an iterative DFS or raise the limit.

## Mixing up preorder, inorder, and postorder

The traversal name describes **when the current node is handled** relative to its two child subtrees:

- **Preorder:** node, left, right. Handle the node before descending.
- **Inorder:** left, node, right. Handle the node between the two child traversals.
- **Postorder:** left, right, node. Handle the node after both children return.

```python
def preorder(node):
    if node is None:
        return
    visit(node)
    preorder(node.left)
    preorder(node.right)


def inorder(node):
    if node is None:
        return
    inorder(node.left)
    visit(node)
    inorder(node.right)


def postorder(node):
    if node is None:
        return
    postorder(node.left)
    postorder(node.right)
    visit(node)
```

For this tree:

```text
    1
   / \
  2   3
```

```text
preorder:  1, 2, 3
inorder:   2, 1, 3
postorder: 2, 3, 1
```

`visit(node)` is whatever the problem needs: append the value, update an answer, or combine the child results. The traversal order is the same; only the work done at the node changes.

In [Maximum Depth of Binary Tree](./28-maximum-depth-of-binary-tree/), a node cannot return its height until both children have returned theirs, so the combine step is postorder:

```python
return 1 + max(depth(left), depth(right))
```

The `1` is handled after the child calls. "Inorder" is the familiar sorted order only for a binary search tree. On an arbitrary binary tree it still means left, node, right; it does not guarantee sorted values.

## Assuming preorder alone identifies the left child

Preorder visits the current node first, then its left subtree, then its right subtree. It is tempting to treat the value immediately after a node as its left child and keep applying that rule:

```text
preorder = [ root | left subtree | right subtree ]
```

That works only while the current node actually has a left subtree. Once the left subtree ends, the next preorder value belongs to an ancestor's right subtree, not to the node just visited.

For this tree:

```text
        3
       / \
      9   20
         /  \
        15   7
```

```text
preorder: [3, 9, 20, 15, 7]
inorder:  [9, 3, 15, 20, 7]
```

After `3`, the value `9` is the left child. After `9`, the next value is `20`, but `20` is the right child of `3`, not a child of `9`. Preorder alone has no marker for "the left subtree of `9` is finished."

Inorder supplies that boundary. Everything before the root in inorder belongs to its left subtree, and everything after belongs to its right subtree. In [Construct Binary Tree from Preorder and Inorder](./71-construct-binary-tree-from-preorder-and-inorder-traversal/), the root's inorder index is what tells the recursive calls where the left subtree ends in preorder.

## Treating the inorder root index as the same index in preorder

When the root is at index `mid` in inorder, it is tempting to think the root is also at index `mid` in preorder. It is not. The root of the current subproblem is always `preorder[0]`.

`mid` is a **count** as well as an index: because inorder lists the entire left subtree before the root, `mid` is the number of nodes in the left subtree. That count is also the last index of the left subtree in the current preorder slice:

```text
preorder: [ root | left subtree (mid nodes) | right subtree ... ]
            0     1 ................ mid     mid+1 ...

inorder:  [ left subtree (mid nodes) | root | right subtree ... ]
            0 .................... mid-1  mid   mid+1 ...
```

For `preorder = [3, 9, 20, 15, 7]` and `inorder = [9, 3, 15, 20, 7]`:

- root is `preorder[0] = 3`;
- `mid = inorder.index(3) = 1`;
- the left subtree has one node, at `preorder[1] = 9`;
- the left preorder slice is `preorder[1:mid + 1] = [9]`, not `preorder[1:mid]`;
- the right preorder slice starts at `preorder[mid + 1] = preorder[2] = 20`.

The correct recursive splits are:

```python
node.left = self.buildTree(preorder[1:mid + 1], inorder[:mid])
node.right = self.buildTree(preorder[mid + 1:], inorder[mid + 1:])
```

A useful interview sentence:

> The inorder index of the root is also the index where its left subtree ends in preorder.

In other words, it is a boundary, not the root's position in preorder. The root itself is always `preorder[0]` of the current slice.

See [Construct Binary Tree from Preorder and Inorder](./71-construct-binary-tree-from-preorder-and-inorder-traversal/).

## Validating a BST by comparing only parent and child

A local parent-child check is necessary but not sufficient. A node must also satisfy constraints from higher ancestors.

```text
        10
       /  \
      5    15
       \
        12
```

At node `5`, the right child `12` is greater than `5`, so the local check passes. But `12` is in the left subtree of `10`, where every value must be less than `10`. The tree is invalid.

Pass the allowed range down:

```python
valid(node.left, low, node.val)
valid(node.right, node.val, high)
```

Every node checks `low < node.val < high`, so it inherits all ancestor bounds. In [Validate Binary Search Tree](./50-validate-binary-search-tree/), this is the difference between a local comparison and a correct validation.

## Using non-strict bounds when validating a BST

BST bounds are strict. Left subtree values are strictly less, and right subtree values are strictly greater. A duplicate value is invalid.

```text
    2
   /
  2
```

The left child of `2` must be in `(-inf, 2)`, so another `2` is invalid. With `node.val <= high` or `low <= node.val`, the duplicate would pass.

Use `low < node.val < high`. The same rule applies in the in-order alternative: reject `node.val <= previous`.

In [Validate Binary Search Tree](./50-validate-binary-search-tree/), strict comparisons are what reject duplicates.

## Confusing a BST with a heap

A heap and a BST both impose an ordering, but not the same one.

- In a **min-heap**, every descendant is greater than its parent. Both the left and right subtrees contain only larger values.
- In a **max-heap**, every descendant is smaller than its parent. Both subtrees contain only smaller values.
- In a **BST**, the split is directional: every value in the **left** subtree is less than the node, and every value in the **right** subtree is greater. It is not true that both subtrees are greater, or that both are smaller.

```text
valid BST:
        10
       /  \
      5    15
     / \     \
    2   7     20

left of 10:  every value < 10
right of 10: every value > 10
```

The ordering is also global, not just a comparison with the immediate children. A node must satisfy every ancestor's bound. Checking only `left.val < node.val < right.val` can pass while a deeper node violates an ancestor:

```text
        10
       /  \
      5    15
       \
        12
```

At `5`, the local check `12 > 5` passes, but `12` is in the left subtree of `10`, where every value must be less than `10`. The tree is not a valid BST.

Nor is it true that a right-subtree node may be smaller than the root. If it is in the right subtree, it must be greater; if it is in the left subtree, it must be smaller. The constraint comes from the whole path of ancestors, not from the immediate parent alone.

This is why an inorder traversal is sorted only for a valid BST: the left subtree, the node, and the right subtree must be globally ordered. In [Validate Binary Search Tree](./50-validate-binary-search-tree/), the fix is to carry an open `(low, high)` interval down the recursion. In [Kth Smallest Element in a BST](./61-kth-smallest-element-in-a-bst/), the sorted inorder order depends on that same global property.

## Using one global visited set for directed cycle detection

In a directed graph, seeing a node again is not automatically a cycle. A node can be a shared prerequisite for two different paths:

```text
    0
   / \
  1   2
   \ /
    3
```

Course `0` needs `1` and `2`; both of them need `3`. There is no cycle. A single global visited set keeps `3` after finishing the path `0 -> 1 -> 3`. When the search later reaches `3` through `0 -> 2 -> 3`, it looks like a back edge, but it is only a shared node.

The set must represent the **current recursion path**, not every node ever seen:

```python
visited.add(course)

for prerequisite in graph[course]:
    if dfs(prerequisite):
        return True

visited.remove(course)
```

Add a node when entering it and remove it when backtracking. Reaching a node still in `visited` is a cycle. Reaching a node that is already fully processed and safe is just a shared dependency, so skip it instead of reporting a cycle. In [Course Schedule](./47-course-schedule/), forgetting the `remove` turns a valid diamond into a false positive.

## Re-exploring courses that are already known to be finishable

Once a DFS finishes a course without finding a cycle, that course is safe. Without memoizing that fact, the same subtree is explored again from every starting point:

```text
0 -> 1 -> 2 -> 3
```

`dfs(0)` explores `1`, `2`, and `3`; then `dfs(1)` explores `2` and `3` again; then `dfs(2)` explores `3` again. A DAG with many shared paths can repeat this work exponentially.

Record the result after a course is fully processed:

```python
if course in safe:
    return False

# ... explore prerequisites ...

safe.add(course)
return False
```

Clearing the course's adjacency list (`graph[course] = []`) is the same memoization: a later call sees no dependencies and returns immediately. The separate `safe` set is clearer and does not mutate the graph. In [Course Schedule](./47-course-schedule/), this is the difference between repeated work and `O(V + E)`.

## Initializing indegrees only for courses that appear in prerequisites

Kahn's algorithm seeds the queue from every course whose indegree is `0`. If the indegree structure only contains keys that were incremented from `prerequisites`, courses with no prerequisites may be missing entirely. They are never queued, so the returned order is short and looks like a cycle.

```text
numCourses = 3
prerequisites = [[1, 0]]
```

Course `2` has no prerequisites, but it never appears in the pairs. The correct answer includes it; a partial map that only knows about `0` and `1` drops it.

Initialize all labels:

```python
indegree = [0] * numCourses
```

Then seed from the full range:

```python
queue = deque(
    course for course in range(numCourses) if indegree[course] == 0
)
```

In [Course Schedule II](./48-course-schedule-ii/), this is what keeps isolated courses in the order.

## Returning a partial topological order when a cycle remains

Kahn's queue can empty while some courses are still unprocessed. Those leftover courses are in a cycle, or depend on one. The order built so far can be non-empty, so returning it directly is wrong:

```text
0 <-> 1
2 isolated
```

Course `2` is processed first, so `order = [2]`. The queue is then empty, but courses `0` and `1` are still stuck in a cycle. The correct answer is `[]`, not `[2]`.

Check the processed count, not just whether the queue is empty:

```python
return order if len(order) == numCourses else []
```

In [Course Schedule II](./48-course-schedule-ii/), this is the only reliable cycle check after Kahn's loop.

## Checking only one target when descending a BST for the LCA

In a BST, the LCA is the first node where `p` and `q` are not both on the same side. Checking only one target can send the search past that node.

At root `6` with `p = 2` and `q = 8`, checking only `p` says "2 is smaller, go left." But `q = 8` is on the right, so the paths split at `6`; the LCA is `6`.

Check both targets before moving:

```python
if node.val < p.val and node.val < q.val:
    node = node.right
elif node.val > p.val and node.val > q.val:
    node = node.left
else:
    return node
```

The `else` is not only the opposite-sides case. It also catches the case where one target equals the current node. Use strict `<` and `>` so equality falls through. For `p = 2`, `q = 4`, node `2` should return `2`, not move into its left subtree.

In [Lowest Common Ancestor of a BST](./49-lowest-common-ancestor-of-a-binary-search-tree/), this is the entire search.

## Returning a numeric sentinel from a tree DFS

A tree DFS that returns a value needs some way to say "there is no node here." Returning `-1` or `0` is tempting, but those can be real node values. Even when they are outside the value range, every caller has to remember that the sentinel is not an answer.

```python
def dfs(node):
    if not node:
        return -1   # is this "no node" or a node with value -1?
```

Return the node itself, with `None` for absence:

```python
def dfs(node):
    if not node:
        return None
    ...
```

Then the parent can check the result directly, and the helper stays in the node type instead of converting to an integer. In [Lowest Common Ancestor of a BST](./49-lowest-common-ancestor-of-a-binary-search-tree/), the DFS returns either the LCA node or `None`; it never converts a node to a number and back.

## Applying the BST LCA shortcut to a general binary tree

The rule "both smaller -> left, both larger -> right" depends on the BST ordering invariant. In a general binary tree, values do not tell you which subtree contains a target.

For a general binary tree (LeetCode 236), use postorder search:

```python
def dfs(node):
    if not node or node is p or node is q:
        return node

    left = dfs(node.left)
    right = dfs(node.right)

    if left and right:
        return node
    return left or right
```

The current node is the LCA only when both recursive calls find a target. In [Lowest Common Ancestor of a BST](./49-lowest-common-ancestor-of-a-binary-search-tree/), the ordering makes the search a single descent instead.

## Comparing each new value with every previous value

When scanning to track a maximum or minimum, the running value already summarizes every element seen so far. A new value only has to compete with that value:

```python
maximum = nums[0]

for num in nums[1:]:
    if num > maximum:
        maximum = num
```

The new candidate only needs a chance to unseat the current maximum; it does not need to be compared with every previous value. Comparing against all earlier elements is unnecessary and turns an `O(n)` scan into `O(n^2)`. For a minimum, flip the comparison.

## Iterating the array when only unique values matter

If duplicates do not matter, use a set and iterate over that:

```python
for num in set(nums):
    ...
```

`set(nums)` removes duplicates, so each distinct value is processed once. Iterating the original array processes duplicate values repeatedly, which can turn a linear task into repeated work or even `O(n^2)`. Building the set costs `O(n)`, and iterating it costs `O(u)` for `u` distinct values.

When the task also needs the count for each value, the frequency map already holds the distinct keys. Iterate the map's items instead of iterating `nums` again:

```python
from collections import defaultdict

freqMap = defaultdict(int)
for num in nums:
    freqMap[num] += 1

for num, freq in freqMap.items():
    ...
```

The first loop can visit duplicates because it is building the counts. The second loop should not: the map has one entry per distinct value, so each key is processed once. Iterating `nums` a second time processes repeated values repeatedly. In [Top K Frequent Elements](./24-top-k-frequent-elements/), that pushes `(freq, num)` once per occurrence; duplicate copies fill the size-`k` heap and can crowd out other valid values.

Set order is arbitrary. If the problem needs the original order, a set is the wrong tool; deduplicate in a way that preserves order or use an index-based structure instead. This is the pattern used in [Longest Consecutive Sequence](./36-longest-consecutive-sequence/).

## Assuming the input is sorted

An array of numbers is not sorted just because it is an array. Unless the statement explicitly says so, the middle element is not the median, the first element is not the minimum, and the last is not the maximum. Order-dependent logic needs an explicit guarantee or a sorting step, and that sorting cost is `O(n log n)`; it is not free. Check the wording and constraints before relying on position.

## Forgetting a tie-breaker when storing objects in a heap

A heap compares tuples element by element. If two priorities tie, it compares the next field, which may be an object with no ordering:

```python
counter = 0

heapq.heappush(heap, (priority, counter, item))
counter += 1
```

The counter is unique even when priorities repeat, so the heap never compares `item`. An index works if it is unique; a simple counter is the general fallback. Add the tie-breaker before the payload, or the push can raise `TypeError`. See [heap tuples](./techniques/heap-tuples.md).

## Forgetting to pass the heap to `heappop`

`heappop` reads and mutates the heap passed as its argument:

```python
smallest = heapq.heappop(heap)
```

Calling `heapq.heappop()` without the heap raises `TypeError`. There is no global heap state; use the same heap object for `heappush` and `heappop`.

## Reading a heap top at the wrong index

A heap is not a stack. Its root is at index `0`, so peek there:

```python
smallest = heap[0]              # min-heap root
largest = -max_heap[0]          # negated max-heap root
```

`heap[-1]` is the last slot in the underlying list, not the top. It can be any leaf and is usually neither the minimum nor the maximum. `heapq.heappop(heap)` removes the root, not the last element. The `-1` habit comes from stacks, where `stack[-1]` is the top.

## Forgetting the sign when simulating a max-heap

Python provides only a min-heap. Store each value negated so the largest value becomes the smallest stored value:

```python
heapq.heappush(max_heap, -num)
largest = -max_heap[0]
largest = -heapq.heappop(max_heap)
```

Every value that leaves the heap must have the sign undone. Pushing `-num` but reading `max_heap[0]` without the minus returns the negated value, so comparisons and returned medians have the wrong sign.

## Using a max-heap to keep the largest k elements

When keeping the `k` largest values, use a **min-heap**. The heap can only discard its root cheaply, so the root should be the value you are willing to remove. Ask what should be evicted:

- **`k` largest values:** evict the smallest kept value, so use a min-heap.
- **`k` smallest values:** evict the largest kept value, so use a max-heap.

A max-heap for the `k` largest puts the largest value at the root. When the size limit forces a pop, it removes that value, even though the result still needs it. The `k`th largest is the smallest of the kept values, not the largest. Choose the heap direction from the eviction rule, not from the word "largest." See [keeping only the best k](./techniques/bounded-heap.md).

## Using a while loop for a one-step change

When each operation changes the total size by one, the correction is also one step. A single `if` is enough:

```python
if len(left) < len(right):
    heapq.heappush(left, -heapq.heappop(right))
```

The same applies to a bounded heap: one push grows the heap by one, so `if len(heap) > k: heapq.heappop(heap)` removes the excess in one pop.

A `while` loop is not automatically wrong, but it suggests the imbalance can grow arbitrarily. In these patterns it cannot: one insertion changes the count by one, and one move restores the bound. Prefer `if` and state the bound in the invariant.

## Sorting everything when you only need the minimum

A full sort is `O(n log n)` because it orders every element, but one minimum only needs a scan:

```python
smallest = min(nums)  # O(n) time, O(1) space
```

Extracting the minimum `n` times by scanning the remaining array is `O(n^2)`: `n + (n - 1) + ... + 1`. A heap avoids that. `heapq.heapify(nums)` is `O(n)`, and each `heappop` is `O(log n)`, so all `n` pops are `O(n log n)`. Sorting is also `O(n log n)`; a heap of all `n` values is not asymptotically faster for the full order. The heap earns its keep when the data changes between queries, or when you keep only `k` items.

Sorting every distinct frequency to take the top `k` is the same waste: the full order includes the `d - k` values that cannot appear in the answer. A size-`k` heap keeps only the candidates.

### When to use what

`k` is not a free tuning knob. It is set by the problem: the number of results, the rank, or the window size.

- If the problem needs **all `n` minima**, then `k = n`. A bounded heap cannot drop below `n` without losing results.
- If the problem needs only the **first `k` minima**, and `k << n`, a size-`k` heap is the useful bound.
- As `k` approaches `n`, `O(n log k)` approaches `O(n log n)`, so a full sort is usually simpler.
- If `k = 1`, just scan for the minimum; a heap is unnecessary.

To keep the `k` smallest values, use a **max-heap** of size `k`; its root is the largest kept value and the one to evict. To keep the `k` largest, use a **min-heap** of size `k`. If the `k` results must be sorted, add `O(k log k)` to sort them.

### Static vs evolving data

- **Static, one minimum:** scan once, `O(n)` time and `O(1)` space. Do not sort or build a heap.
- **Static, all `n` minima in order:** sort or heapify plus `n` pops, both `O(n log n)`. Here `k = n`; a bounded heap cannot drop below `n`.
- **Append-only, only the minimum:** keep a running `minimum`; `O(1)` per insertion. A heap is unnecessary.
- **Insert and pop-min:** a heap gives `O(log n)` per operation.
- **Sliding-window minimum:** a monotonic deque gives `O(1)` amortized per update.
- **Arbitrary deletions or rank queries:** a heap alone may not be enough; use lazy deletion, an indexed heap, or a balanced tree.

Re-sorting after every insertion is `O(n log n)` per update. Sorting is a batch solution; a heap is an online solution. The right choice depends on the operation mix, not just the final size.

One more nuance: `k log k` is the cost of sorting `k` items, not the cost of scanning `n` items.

## Forgetting to cut the old link when appending a node

When moving a node into a new list, save its next pointer and then reset or replace it:

```python
next_node = node.next
tail.next = node
node.next = None
tail = node
node = next_node
```

Without breaking or replacing the old link, the appended node still drags its previous tail along. That can splice two lists together, duplicate nodes, or create a cycle.

## Appending to `dummy` instead of `tail`

`dummy` is a fixed starting handle whose `next` points to the first real node; it is not the append point. Do not assign `dummy.next` inside the loop:

```python
dummy.next = ListNode(value)  # wrong: replaces the previous node
```

Use a separate `tail` and advance it after every append:

```python
dummy = ListNode()
tail = dummy

for value in values:
    tail.next = ListNode(value)
    tail = tail.next

return dummy.next
```

Without `tail = tail.next`, `tail` stays at `dummy`, so each append replaces `dummy.next` and only the last node survives.

## Updating linked-list pointers before saving the neighbors

When removing a node, its `prev` and `next` are the only references to the two sides of the cut. Save both before changing either side:

```python
next_node = node.next
prev = node.prev

next_node.prev = prev
prev.next = next_node
```

If `node.next` is overwritten first, the old successor may be lost, and there is no way to reconnect the right side. Saving both neighbors also makes the two assignments independent of their order.

The same rule applies to insertion: identify the two boundary nodes (`prev` and `next_node`) and save them before changing their pointers. In an LRU cache, remove a node before reading `mru.prev`; if the node was already the MRU, `mru.prev` was the node itself, and inserting before that saved value would make the node its own neighbor.

## Forgetting that `get` refreshes recency

In an LRU cache, a `get` hit is a use. The node must be unlinked from its current position and reinserted at the most-recently-used end:

```python
self._remove(node)
self._insert(node, self.mru.prev, self.mru)
```

If `get` only returns the value, eviction becomes insertion-order FIFO. The same applies to `put` when the key already exists: update the value and move the node, because an update is also a use.

## Forgetting to delete an evicted key from the map

Eviction has two halves: unlink the node from the list, and remove its key from the hash map:

```python
node = self.lru.next
self._remove(node)
del self.hashMap[node.key]
```

Unlinking alone leaves the map pointing at a node that is no longer in the cache, so a later `get` can return an evicted value. The key must be stored on the node for this deletion to be possible.

## Using the wrong inequality in a monotonic stack

The comparison in the `while` loop is the problem statement, not an implementation detail. For a strictly previous smaller element, pop equal values as well:

```python
while stack and stack[-1] >= x:
    stack.pop()
```

If the loop tests only `>`, an equal value stays on top and is returned as a “smaller” answer even though it is not smaller. Use `>` only when the problem allows smaller-or-equal.

The direction flips for the other variants: previous greater pops while `top <= x` to leave a strictly greater value, and next smaller scans right to left with the same `top >= x` rule. Decide whether equality counts before writing the loop.

## Assuming the candidate interval ends after the current one

Sorting by start guarantees that the next interval starts later, not that it ends later. The next interval can sit entirely inside the current one:

```text
current:   [1, 4]
candidate:    [2, 3]
```

Overwriting the current end with the candidate's end shrinks the merged interval:

```python
# Wrong: [1, 4] becomes [1, 3]
current_end = candidate_end
```

Take the larger end instead:

```python
current_end = max(current_end, candidate_end)
```

For `[[1, 4], [2, 3]]`, the answer stays `[1, 4]`. The candidate extends the current interval only when it reaches past the current end; otherwise the current end already covers it.

## Counting a removal only when the current interval is discarded

In [Non-overlapping Intervals](./69-non-overlapping-intervals/), intervals are sorted by start and scanned against the last kept interval. On every overlap, exactly one interval must be removed, regardless of which of the two survives:

- If `curr` ends earlier (`prev[1] > curr[1]`), keep `curr` and discard `prev`.
- Otherwise, keep `prev` and discard `curr`.

The removal counter belongs outside the replacement check:

```python
if curr[0] < prev[1]:
    if prev[1] > curr[1]:
        prev = curr
    counter += 1
else:
    prev = curr
```

Putting `counter += 1` in an `else` of the inner test counts only the case where `curr` is discarded. With `[[1,10],[2,3],[4,5]]`, `[2,3]` overlaps `[1,10]` and replaces it because it ends earlier; `[4,5]` then fits after `[2,3]`. The correct answer is `1`, but the misplaced counter reports `0` because the one removal happened in the replacement branch. Replacing the previous interval is still removing it.

## Processing a meeting start before an end at the same time

When meetings may touch at an endpoint, an end at time `t` and a start at time `t` do not overlap: the room is free at `t`. The sweep is taking the next minimum endpoint, and when an end and a start tie for that minimum, the end must come first. If the sweep processes the start first, it temporarily counts both meetings and can report one room too many.

With separate sorted `starts` and `ends` arrays, the comparison must be `<=`:

```python
if ends[e] <= starts[s]:
    rooms -= 1   # free the room first
    e += 1
else:
    rooms += 1   # a room is still occupied
    s += 1
```

Using `<` makes the start win the tie. For `(0, 10)` and `(10, 20)`, the wrong order produces a peak of `2` instead of `1`. If events are combined into one array, sort by time and put the end event before the start event at the same time. In [Meeting Rooms II](./45-meeting-rooms-ii/), this is the difference between one room and two.

## Skipping duplicates only at the fixed index in 3Sum

Sorting makes equal values adjacent, but duplicate triplets can come from two places. The fixed value can repeat, and the left/right values inside the pair window can repeat after a match.

Skip a repeated fixed value:

```python
if i > 0 and nums[i] == nums[i - 1]:
    continue
```

After a match, move both pointers off the matched values and skip equal runs inside the window:

```python
left += 1
right -= 1

while left < right and nums[left] == nums[left - 1]:
    left += 1
while left < right and nums[right] == nums[right + 1]:
    right -= 1
```

`[-4, -1, -1, 0, 1, 2]` needs the first skip: the second `-1` would search for the same target and find `[-1, 0, 1]` again. `[-2, 0, 0, 0, 2, 2]` needs the second: after recording `[-2, 0, 2]`, moving one step lands on another `0` and `2`. The outer skip handles duplicate starting values; the inner skip handles duplicate pair values.

## Resetting the best profit when a cheaper buy appears

A lower price is a better buy reference for future days, but it does not erase a profit that was already possible before it. Keep the running maximum separate from the current buy price:

```python
maximum = max(maximum, sell_price - buy_price)
buy_price = lower_price
```

If the maximum is reset when moving to the lower price, `[2, 6, 1]` returns `0` instead of `4`. The lower price has no future sale, but `6 - 2` is still a valid transaction. The new buy only changes which future profits are worth considering; it does not invalidate the profits already recorded.

## Forgetting `.items()` when looping over a dictionary

A plain `for` over a dictionary yields keys, not key-value pairs:

```python
for key in freq:
    value = freq[key]
```

To visit both, use `.items()`:

```python
for key, value in freq.items():
    ...
```

`.items()` yields a `(key, value)` tuple for each entry, and direct unpacking is enough. `for [key, value] in freq.items():` also runs, but the brackets are unnecessary and imply a list-of-lists shape that `.items()` does not have. The real failure is dropping `.items()`: `for key, value in freq:` tries to unpack each key as a pair and usually raises `TypeError`.

In [Top K Frequent Elements](./24-top-k-frequent-elements/), the array contains duplicates, so iterating `nums` for the second pass would push the same value multiple times. Iterate the map's items instead; see [iterating the array when only unique values matter](#iterating-the-array-when-only-unique-values-matter).

## Assuming a minimum-window substring has a fixed size

A fixed window of `len(t)` only finds exact anagrams of `t`. But a valid window is allowed to contain extra characters, so the shortest valid window can be longer than `len(t)`.

```text
s = "ADOBECODEBANC"
t = "ABC"

first valid window: "ADOBEC"   length 6
shortest window:    "BANC"     length 4
```

Both windows contain `A`, `B`, and `C`. `"ADOBEC"` also contains `D`, `O`, and `E`; `"BANC"` contains `N`. A scan of only length-3 windows finds neither, because there is no length-3 permutation of `"ABC"` in `s`.

Grow `right` until the window satisfies every required count, then shrink `left` while it still does. That variable-size window is the one in [Minimum Window Substring](./51-minimum-window-substring/). Contrast it with [Permutation in String](./33-permutation-in-string/), where the window is fixed because every permutation of `s1` has exactly `len(s1)` characters.

## Comparing window frequencies for exact equality

`windowMap == tMap` asks for exactly the same characters with exactly the same counts. The problem asks for at least the counts in `t`; extra characters are allowed.

```text
tMap      = {A: 1, B: 1, C: 1}
windowMap = {A: 1, B: 1, C: 1, D: 1, E: 1, O: 1}   # "ADOBEC"
```

This window is valid, but the maps are not equal.

The right test is one-directional:

```python
for key in tMap:
    if windowMap[key] < tMap[key]:
        return False
return True
```

Extra keys and extra copies are fine. Duplicates still work: `t = "aa"` needs `windowMap["a"] >= 2`, which a set or a key-count comparison cannot express.

See [writing "A has at least B" as a map comparison](#writing-a-has-at-least-b-as-a-map-comparison) and [Minimum Window Substring](./51-minimum-window-substring/).

## Writing "A has at least B" as a map comparison

The condition is not "the maps are equal" and not "A contains every key of B". It is "for every key in B, A's count is at least B's count".

The early-return version:

```python
def aMapHasAtLeastB(a, b):
    for key in b:
        if not (a[key] >= b[key]):
            return False
    return True
```

Read the negated line in two steps:

```text
a[key] >= b[key]          A has at least B's count
not (a[key] >= b[key])    A has fewer than B's count
```

Returning `False` on the second line is the early exit. The same line can be written `if a[key] < b[key]:`, which is clearer. Either is correct; the direction of the comparison is what matters.

Iterate over `b`, not `a`. Extra keys in `a` are allowed; a window can contain characters that `t` does not. If you iterate over `a`, you would incorrectly require every window character to appear in `t`.

With `defaultdict(int)`, reading a missing key returns `0`, so a required character that is absent from the window fails without a separate `key in a` check. A plain `dict` would raise `KeyError`.

In [Minimum Window Substring](./51-minimum-window-substring/), the call is `aMapHasAtLeastB(windowMap, tMap)`.

## Recording the minimum outside the valid-window loop

The minimum check belongs inside the `while` that confirms the window is valid, before the left character is removed:

```python
while aMapHasAtLeastB(windowMap, tMap):
    if right - left + 1 < minimum:
        minimum = right - left + 1
        start = left
        end = right

    windowMap[s[left]] -= 1
    left += 1
```

If the check is outside the loop, the window may already be invalid. If it becomes part of the loop condition, the loop stops too early.

The second point is the subtle one. A valid window that is not a new minimum can still shrink into one that is. In `s = "ADOBECODEBANC"`, `t = "ABC"`, the window `"ODEBANC"` has length 7, which does not beat the current minimum of 6, but shrinking it reaches `"BANC"` of length 4:

```text
"ODEBANC"  length 7
"DEBANC"   length 6
"EBANC"    length 5
"BANC"     length 4
"ANC"      invalid
```

So the loop condition is only validity. Record when smaller, then keep shrinking. Do not use `while valid and length < minimum`.

See [Minimum Window Substring](./51-minimum-window-substring/).

## Starting the right pointer at the end of a sliding window

For a left-to-right sliding window, `right` starts at `0` and expands forward. Starting at `len(s) - 1` makes the outer `while right < n` run once: it adds only the last character and then exits.

```python
right = len(s) - 1   # wrong: one iteration, only suffixes ending at the last index
right = 0            # correct: expand across the string
```

In `s = "ADOBECODEBANC"`, `t = "ABC"`, starting at index `12` adds only `'C'`, never sees the required `A` and `B`, and returns `""`.

See [Minimum Window Substring](./51-minimum-window-substring/).

## Decrementing a frequency map by index instead of character

In a sliding window, `left` is an index, but the frequency map is keyed by the character at that index. These are not interchangeable:

```python
freqMap[s[left]] -= 1   # correct: remove the departing character
freqMap[left] -= 1      # wrong: looks up an integer key
```

With a plain `dict`, the wrong line usually raises `KeyError`. With `defaultdict(int)`, it silently creates an integer key with count `-1` and leaves the real character's count unchanged. The duplicate never disappears, so the window may keep shrinking or the recorded length may be wrong. In [Longest Substring Without Repeating Characters](./31-longest-substring-without-repeating-characters/), the shrink loop must decrement `freqMap[s[left]]` before advancing `left`.

The same rule applies to every index-to-value map: index the map with `nums[i]`, `s[i]`, or `grid[r][c]`, not with `i`.

## Assuming iterating a heap returns sorted order

`heapq` maintains the heap invariant, not a sorted list. Only `heap[0]` is guaranteed to be the smallest in a min-heap; the remaining slots are in arbitrary heap order:

```python
heap = []
for item in [(3, "a"), (1, "b"), (2, "c")]:
    heapq.heappush(heap, item)

print(heap)  # [(1, 'b'), (3, 'a'), (2, 'c')]
```

Iterating this heap yields `b, a, c`, not priority order. If any order is acceptable, as in [Top K Frequent Elements](./24-top-k-frequent-elements/), direct iteration is fine and avoids pops. If sorted output is required, pop every entry (`O(k log k)`), sort the small result, or use `heapq.nlargest`/`nsmallest`. Popping a min-heap yields ascending priority, so reverse the drained list for descending order. Do not return the internal list when the interface promises sorted output.

## Using a separate right-product array when the output can hold it

The prefix/suffix product solution can compute right products backward and left products forward. A common version allocates `rightProduct`, then allocates a separate `answer` and fills it forward:

```python
rightProduct = [0] * n
suffix = 1
for i in range(n - 1, -1, -1):
    rightProduct[i] = suffix
    suffix *= nums[i]

answer = [0] * n
prefix = 1
for i in range(n):
    answer[i] = prefix * rightProduct[i]
    prefix *= nums[i]
```

This is correct, but it uses `O(n)` extra space for `rightProduct` when the follow-up asks for `O(1)` extra space beyond the output. The forward pass reads `rightProduct[i]` only once, immediately before it writes the final answer at the same index. So the output array can be the right-product array:

```python
answer = [0] * n
suffix = 1
for i in range(n - 1, -1, -1):
    answer[i] = suffix
    suffix *= nums[i]

prefix = 1
for i in range(n):
    answer[i] *= prefix
    prefix *= nums[i]
```

At the start of the forward pass, `answer[i]` is the right product and `prefix` is the left product. `answer[i] *= prefix` overwrites the right product with the final answer. The old suffix value is consumed before it is overwritten. The mirror trick stores prefix products first and sweeps backward with the suffix. See [Product of Array Except Self](./25-product-of-array-except-self/).

## Forgetting `self` when calling a class helper

A function defined inside a class is a method on the class, not a name in the surrounding method's local scope. Calling it by its bare name looks natural because the definition is nearby, but Python looks for a local variable or a global function and raises `NameError`:

```python
class Solution:
    def isEqualsMap(self, a, b):
        return a == b

    def checkInclusion(self, s1, s2):
        if isEqualsMap(s1, s2):       # wrong: NameError
            return True
        if self.isEqualsMap(s1, s2):  # correct: call through the instance
            return True
        return False
```

`self.isEqualsMap(...)` finds the method on the instance's class and passes `self` automatically. Use the same `self.` prefix for instance attributes and other helper methods. Even if the helper does not read `self`, it is still a class attribute; the bare name is not in scope. A `@staticmethod` still needs an owner: `self.helper(...)` or `Solution.helper(...)`.

In [Permutation in String](./33-permutation-in-string/), the helper `isEqualsMap` compares two frequency maps, so the calls inside `checkInclusion` must be `self.isEqualsMap(s1Map, windowFreq)`.

## Testing every candidate in a monotonic search space

Once you identify the candidate range and a feasibility check, it is tempting to try every value:

```python
for k in range(low, high + 1):
    if feasible(k):
        return k
```

That is a linear scan. If the range has `R` values, it can take `R` checks. When `feasible` is monotonic, the range is ordered: for a minimum, false values come first and true values come last. Binary search uses that boundary and throws away one side after each check. Starting with `R` candidates, about `R/2` remain after the first check, about `R/4` after the second, and about `R/2^t` after `t` checks. The boundary is found in `O(log R)` checks.

For [Koko Eating Bananas](./26-koko-eating-bananas/), the range is `[1, max(piles)]`, which can have `10^9` values. A linear scan can run a billion feasibility checks; binary search needs about 30. Each check still scans all `n` piles, so the total is `O(n log R)` rather than `O(n R)`.

The halving is only valid when the predicate has the one-way property. If `feasible(mid)` is true for a minimum, the answer is at `mid` or to its left, so the larger half is discarded. If it is false, every smaller value is also false, so the smaller half is discarded. Without monotonicity, discarding half could throw away the answer.

See [binary search on the answer](./techniques/binary-search-on-answer.md) for the template and the ship-packages and split-array variants.

## Using floor division when you need to round up

`//` rounds down, and `round` is not a ceiling. When the problem says "round up," use `math.ceil`:

```python
import math

math.ceil(2.5)    # 3
math.ceil(5 / 2)  # 3

5 // 2            # 2  wrong when the answer must round up
round(2.5)        # 2  banker's rounding, not a ceiling
int(2.5)          # 2  truncates toward zero
```

For positive integers, the same ceiling without floats is:

```python
(pile + speed - 1) // speed
```

In [Koko Eating Bananas](./26-koko-eating-bananas/), each pile takes `math.ceil(pile / speed)` hours because a partial hour still costs a full hour. `pile // speed` undercounts and can accept a speed that is too slow. `round` is not a substitute either: `round(2.5)` is `2` in Python, and it rounds to the nearest value rather than always up.

## Choosing the largest coin first

Greedy takes the largest coin that fits and never looks back. That is a local choice: it minimizes the remaining amount at this step, not the number of coins overall.

```text
coins = [1, 3, 4], amount = 6

greedy:  4 + 1 + 1 = 3 coins
optimal: 3 + 3     = 2 coins
```

After taking `4`, the remainder is `2`, which can only be made with two `1`s. Taking `3` leaves another `3`, which is one more coin. The largest coin made the remainder awkward.

Dynamic programming tries every coin at every amount and keeps the minimum, so it can choose the smaller coin when that leads to a better remainder. Greedy is only guaranteed when the coin system is canonical; the problem does not promise that.

See [Coin Change](./52-coin-change/).

## Breaking out of the coin loop when a coin exceeds the amount

It is tempting to write:

```python
for coin in coins:
    if coin > i:
        break       # only safe if coins are sorted
    dp[i] = min(dp[i], 1 + dp[i - coin])
```

The `break` assumes that once one coin is too large, every later coin is also too large. That is true only for sorted input. The loop does not sort `coins`.

For `coins = [5, 1, 2]` and `i = 3`, the first coin `5` is too large, so the break skips `1` and `2`. The amount `3` looks impossible even though `1 + 2` makes it.

Use the guard instead:

```python
for coin in coins:
    if coin <= i:
        dp[i] = min(dp[i], 1 + dp[i - coin])
```

If you sort the coins once, the break becomes safe, but it is not necessary. The guard also prevents `dp[i - coin]` from using a negative index when `coin > i`. In Python that index can wrap around instead of raising, so an unguarded subtraction can silently read the wrong entry.

See [Coin Change](./52-coin-change/).

## Initializing a minimum DP table with zeros

For a minimum, zero is a very good answer. A table initialized to zero will keep zero:

```python
amnt = [0] * (amount + 1)          # wrong for a minimum
amnt[i] = min(amnt[i], 1 + amnt[i - coin])
```

`min(0, 1 + ...)` is `0`, so every slot claims that zero coins make that amount. The table also cannot distinguish "no combination found" from "a real answer of zero".

Initialize with a value that is worse than every real candidate. In Coin Change, every coin is at least `1`, so any amount needs at most `amount` coins. `amount + 1` is therefore impossible and safe:

```python
impossible = amount + 1
amnt = [impossible] * (amount + 1)
amnt[0] = 0
```

See [sentinel initialization](./techniques/sentinel-initialization.md) and [Coin Change](./52-coin-change/).

## Treating the recurrence's one as the coin denomination

The recurrence is:

```python
amnt[i] = min(amnt[i], 1 + amnt[i - coin])
```

The `1` is the **count** of the coin just used. The denomination is already represented by subtracting `coin` from `i`. Writing the coin itself into the recurrence is wrong:

```python
amnt[i] = min(amnt[i], coin + amnt[i - coin])   # wrong
```

For `coin = 4` and `i = 6`, the branch should be `1 + amnt[2]`, not `4 + amnt[2]`. The `4` has already been removed from the target; adding it again counts the value of the coin instead of the number of coins.

See [Coin Change](./52-coin-change/).

## Forgetting the zero-amount base case

The table needs a starting point:

```python
amnt = [impossible] * (amount + 1)
amnt[0] = 0
```

Without `amnt[0] = 0`, no positive amount can be reached. For `i = coin`, the candidate is `1 + amnt[0]`, which is `1 + impossible`, so the minimum stays impossible. Every larger amount inherits the same problem, and the function returns `-1` even when a combination exists.

Zero amount is the only amount that needs zero coins. It is the base case that makes every other entry buildable.

See [Coin Change](./52-coin-change/).

## Returning the DP sentinel when no combination works

A table filled with `amount + 1` uses that value internally to mean "unreachable." The problem's required result is `-1`, not `amount + 1`.

```python
if amnt[amount] == amount + 1:
    return -1

return amnt[amount]
```

Without the check, an impossible amount returns `amount + 1`, which is a plausible integer but not a valid coin count. With `amount = 10000`, that is `10001`.

The sentinel check is separate from the sentinel initialization. Initializing correctly but returning the sentinel directly still gives the wrong answer.

See [Coin Change](./52-coin-change/).

## Appending cloned neighbors to the original node

In a graph clone, the new neighbor belongs to the new node:

```python
clone = Node(node.val)
oldToNew[node] = clone

for neighbor in node.neighbors:
    clone.neighbors.append(dfs(neighbor))    # right
```

Appending to `node.neighbors` is wrong:

```python
for neighbor in node.neighbors:
    node.neighbors.append(dfs(neighbor))     # wrong
```

This mutates the input graph, leaves `clone.neighbors` empty, and adds cloned nodes to the original node's list. Because the loop is iterating that same list, the append can also make the loop run longer or forever. The clone is supposed to be a separate object; the original should only be read.

See [Clone Graph](./53-clone-graph/).

## Registering a cloned graph node after its neighbors

The clone must be in the old-to-new map before the recursion explores its neighbors:

```python
clone = Node(node.val)
oldToNew[node] = clone          # register first

for neighbor in node.neighbors:
    clone.neighbors.append(dfs(neighbor))
```

If the registration happens after the loop:

```python
clone = Node(node.val)

for neighbor in node.neighbors:
    clone.neighbors.append(dfs(neighbor))

oldToNew[node] = clone          # too late
```

a cycle comes back to the current original before it is in the map. The DFS creates another clone, and then another, until it duplicates nodes or hits the recursion limit. The map must contain the shell before the recursion can return to it.

See [Clone Graph](./53-clone-graph/).

## Shallow-copying a graph node's neighbor list

Creating a new node is not enough if its neighbor list still belongs to the original:

```python
clone = Node(node.val)
clone.neighbors = node.neighbors          # wrong: shared list, original nodes
clone.neighbors = node.neighbors[:]       # still wrong: original nodes
```

Both versions copy the list container, but every element is still an original node. A deep copy needs new nodes and new references:

```python
clone = Node(node.val)
oldToNew[node] = clone

for neighbor in node.neighbors:
    clone.neighbors.append(dfs(neighbor))
```

The clone's neighbor list starts empty. `dfs(neighbor)` returns the clone of that neighbor, and only that clone is appended.

See [Clone Graph](./53-clone-graph/).

## Calling a graph DFS on a null node

The empty graph is valid input, so the given node can be `None`:

```python
if not node:
    return None

return dfs(node)
```

Without the check, `dfs(None)` reaches `node.val` or `node.neighbors` and raises `AttributeError`. A non-node does not get a clone; it maps to no graph.

The same check is needed at the top level, not inside the recursive neighbor loop. If `node` is `None`, there are no neighbors to visit.

See [Clone Graph](./53-clone-graph/).

## Returning inside the neighbor loop

In [Network Delay Time](./75-network-delay-time/), the Dijkstra loop must finish draining the min-heap before the answer is returned. The final `return` belongs after the `while` loop, at the method's indentation level:

```python
while minHeap:
    time, node = heapq.heappop(minHeap)
    ...
    for nodeTime, target in graph[node]:
        heapq.heappush(minHeap, (time + nodeTime, target))

return longest if len(visited) == n else -1
```

If the return is indented inside the `for`, it returns after pushing the first neighbor of the first popped node. That is not after all nodes have been reached. If the popped node has no outgoing edges, the loop body never runs and the function can finish without returning anything (`None`). Python indentation is the block structure; check what scope the `return` is in, not just whether the logic looks right.

## Pushing already-visited neighbors into the heap

A node in Dijkstra's `visited` set is finalized: its shortest time is already known. Pushing edges to it is harmless because the pop-time check skips it, but it adds dead heap entries and work. Check before the push:

```python
for nodeTime, target in graph[node]:
    if target in visited:
        continue
    heapq.heappush(minHeap, (time + nodeTime, target))
```

Keep the pop-time guard too:

```python
time, node = heapq.heappop(minHeap)
if node in visited:
    continue
```

The pre-push check only skips targets that are already finalized. Two frontier nodes can still push the same unvisited target before either path is popped, so duplicate tentative entries can exist and the pop-time guard is what discards the later, worse one.

See [Network Delay Time](./75-network-delay-time/).

## Using defaultdict without importing it

`defaultdict` is in `collections`, not a built-in. A solution that starts with only `import heapq` and then calls `defaultdict(list)` raises `NameError: name 'defaultdict' is not defined` when it builds the graph:

```python
from collections import defaultdict
import heapq
...
graph = defaultdict(list)
```

LeetCode's editor does not add this import for you. `heapq` needs its own import as well.

See [Network Delay Time](./75-network-delay-time/).

## Returning the first timestamp at or before the query

In a timestamp lookup, `arr[mid][1] <= timestamp` means "this candidate is valid," not "this candidate is the answer."

```python
if arr[mid][1] <= timestamp:
    return arr[mid][0]      # wrong: may be an earlier timestamp
```

For:

```text
arr = [("a", 1), ("b", 4), ("c", 9)]
query = 9
```

The first midpoint may land on timestamp `4`, which is valid, so the early return gives `"b"`. The correct answer is `"c"` at timestamp `9`.

Record the candidate and keep searching right:

```python
if arr[mid][1] <= timestamp:
    result = arr[mid][0]
    left = mid + 1
```

The last candidate accepted by the search is the largest timestamp `<= query`.

An exact-match early return is safe when timestamps are strictly increasing and therefore unique, but it is unnecessary. If duplicate timestamps were allowed, an exact match in the middle might not be the latest value for that timestamp.

See [Time Based Key-Value Store](./54-time-based-key-value-store/).

## Using a strict loop bound in a binary search

With the inclusive `[left, right]` template, the loop must check the one-element interval:

```python
while left <= right:       # right for this template
    mid = (left + right) // 2
    ...
```

Using `left < right` skips that interval. For:

```text
arr = [("only", 5)]
query = 5
```

`left = 0` and `right = 0`. The condition `left < right` is false, so the loop never runs and the function returns `""`, even though the only entry is valid.

`left < right` can be correct in other binary-search templates, but those templates need a different update rule and a post-loop check. Do not mix the two shapes. If the loop is inclusive, use `<=`.

See [Time Based Key-Value Store](./54-time-based-key-value-store/).

## Reversing the bounds when binary searching timestamps

For a sorted timestamp list and a query:

```text
arr[mid][1] <= timestamp  -> candidate, search right for a later one
arr[mid][1] >  timestamp  -> too new, search left for an older one
```

The pointer movement follows the side being searched:

- Move `left` to `mid + 1` to search the right half.
- Move `right` to `mid - 1` to search the left half.

The mistake is to move the right pointer after a valid candidate, or the left pointer after a too-new candidate. That walks away from the answer.

A simple check: if you move `left`, you are focusing on the right side. If you move `right`, you are focusing on the left side. The pointer you move names the side you are **not** keeping.

See [Time Based Key-Value Store](./54-time-based-key-value-store/).

## Tracking a maximum in a sorted timestamp search

A timestamp binary search does not need a separate maximum tracker:

```python
if arr[mid][1] <= timestamp:
    result = arr[mid][0]
    left = mid + 1
```

The search already does the tracking. After a valid candidate, `left = mid + 1` moves the interval to the right. Future accepted candidates have larger indices, and the array is sorted by timestamp, so they have larger or equal timestamps.

The last accepted candidate is therefore automatically the largest timestamp `<= query`. A `maximum` variable is redundant state; it cannot reject a later accepted candidate, so it does not change the result.

This assumes the list is sorted. If the list were unsorted, binary search itself would be invalid, and a maximum would not rescue it.

See [Time Based Key-Value Store](./54-time-based-key-value-store/).

## Moving the taller wall inward

The water level is capped by the **shorter** wall. The safe greedy move is to discard the shorter wall; the taller wall may still pair with a better interior wall later.

```python
if height[left] <= height[right]:
    left += 1       # discard the shorter/equal wall
else:
    right -= 1      # discard the shorter wall
```

Consider:

```text
height = [2, 3, 10, 10]
```

At `left = 0` and `right = 3`, the area is `(3 - 0) * min(2, 10) = 6`. The left wall is shorter, so discard it. The `10` at the right end is still needed: it pairs with the `10` at index `2` for area `1 * 10 = 10`.

If the taller right wall were discarded instead, that optimal pair would be lost. Moving the taller wall reduces the width without raising the bottleneck height.

See [Container With Most Water](./55-container-with-most-water/).

## Using the wrong width formula for container area

The lines sit at array indices, so the distance between index `left` and index `right` is:

```python
width = right - left
```

not `right - left + 1`.

```text
index:  0   1   2   3   4
line:   |   |   |   |   |
```

The line at index `0` is at position `0`; the line at index `4` is at position `4`. Their distance is `4`, not `5`. If both pointers are at the same index, the distance is `0`, so a single line holds no water.

For `height = [1, 1]`, the only pair has width `1` and area `1`. The `+ 1` formula would claim width `2` and area `2`, which is wrong.

The `+ 1` formula belongs to problems that count elements in a window, not to positions on a line.

See [Container With Most Water](./55-container-with-most-water/).

## Stalling when the two container walls are equal

When `height[left] == height[right]`, both walls cap the water at the same height. Either endpoint can be discarded safely:

```python
if height[left] <= height[right]:
    left += 1
else:
    right -= 1
```

The `<=` moves the left pointer on a tie; using `<` would move the right pointer on a tie. Both are correct.

Any pair using `left` with a closer partner has smaller width and height at most `height[left]`, so it cannot beat the current area. The same is true for `right`. The tie choice changes which equal endpoint remains, not the maximum.

For `height = [2, 1, 3, 1, 2]`, the ends give area `4 * 2 = 8`. Moving either pointer inward leads to a best interior area of `4`, so the overall maximum remains `8`. There is no need for a special tie branch or to avoid moving one side.

See [Container With Most Water](./55-container-with-most-water/).

## Moving a pointer before recording the area

The area uses the current `left` and `right` before either pointer moves:

```python
area = (right - left) * min(height[left], height[right])
maximum = max(maximum, area)

if height[left] <= height[right]:
    left += 1
else:
    right -= 1
```

If the pointer moves first, the current pair is never measured. For `height = [5, 5]`, the only pair has area `5`; moving before computing leaves no pair to check and returns `0`.

Record the area first, then discard the shorter wall.

See [Container With Most Water](./55-container-with-most-water/).

## Calling a greedy move safe without a dominance proof

Greedy elimination is not "this choice looks best." It is safe only after proving that the discarded candidate cannot be part of a better answer.

In [Container With Most Water](./55-container-with-most-water/), when `height[left] <= height[right]`, every closer partner `j` of `left` satisfies:

```text
area(left, j) <= (j - left) * height[left]
              <= (right - left) * height[left]
              = current area
```

So `left` cannot be part of a strictly better pair, and discarding it is safe. The taller `right` stays because it may pair with a better interior wall.

Without a proof, the same local move can be wrong. In Coin Change, taking the largest coin first looks locally efficient, but `coins = [1, 3, 4]`, `amount = 6` gives `4 + 1 + 1` (three coins) while `3 + 3` (two coins) is optimal. There is no dominance proof for the largest coin, so the greedy choice is not elimination.

Before moving a pointer, state the inequality or infeasibility argument that covers every candidate using the discarded one. If that cannot be written, the move is a guess.

See [Greedy Elimination](./techniques/greedy-elimination.md), [Container With Most Water](./55-container-with-most-water/), and [Coin Change](./52-coin-change/).

## Assuming a greedy algorithm always finds the global optimum

A **greedy algorithm** builds a solution one decision at a time. At each step it picks the option that is best according to some local rule and never revisits that choice:

```text
largest coin first
earliest finish time first
shortest edge first
highest value-to-weight ratio first
```

The hope is that a sequence of locally optimal choices adds up to a globally optimal solution. Sometimes it does. Sometimes it does not. Greedy is a strategy, not a guarantee.

### When greedy works

Greedy is correct only when the problem has the **greedy-choice property** and **optimal substructure**, and the choice can be justified by an exchange argument:

- There is a locally best choice that can be part of some global optimum.
- After making that choice, the remaining problem is the same kind of problem on a smaller input.
- Any solution that does not use the greedy choice can be exchanged for one that does, without making the answer worse.

Canonical coin systems are an example: with denominations like `1, 5, 10, 25`, taking the largest coin first happens to produce the minimum number of coins. Being canonical is a property of that coin set, not a general property of coin change.

[Container With Most Water](./55-container-with-most-water/) and sorted two-sum use greedy **elimination**, which is a safer form: before discarding a candidate, the algorithm proves that it cannot be part of a better answer. See [Greedy Elimination](./techniques/greedy-elimination.md).

### When greedy fails

A local choice can use up a resource that a better global combination needs later. Greedy never backtracks, so it cannot undo that choice.

In [Coin Change](./52-coin-change/), with `coins = [1, 3, 4]` and `amount = 6`:

```text
greedy largest coin first: 4 + 1 + 1 = 3 coins
optimal:                   3 + 3     = 2 coins
```

Taking the largest coin looks locally best because it reduces the remainder fastest, but it leaves `2`, which needs two `1`s. The smaller `3` leaves another `3`, which is better overall.

Other classic failures:

- **0/1 knapsack.** Taking the highest value-to-weight item first can fill the capacity with a combination that is worse than a lower-ratio set of items.
- **Non-canonical coin systems.** The same largest-coin rule that works for US coins fails for arbitrary denominations.
- **Shortest paths with negative edges.** A locally cheapest edge can belong to a cycle or a longer global route; Dijkstra's greedy finalization assumes non-negative weights.

### Greedy, DP, and backtracking

| Approach | What it does | When it is appropriate |
| --- | --- | --- |
| Greedy | Commits to one local choice and never revisits | A greedy-choice proof exists |
| Dynamic programming | Explores smaller states and reuses their answers | Overlapping subproblems and optimal substructure |
| Backtracking | Tries a choice, recurses, then undoes it | The search space is small enough to explore alternatives |

Greedy is the fastest of the three when it is valid, because it makes one pass or sorts once. It is also the easiest to get wrong, because a plausible local rule can look correct on small examples and fail later.

### How to check a greedy rule

1. State the local rule precisely: "take the largest coin that fits", "discard the shorter wall", "schedule the earliest finishing interval".
2. Try to prove an exchange argument: any optimal solution can be changed to use the greedy choice without becoming worse.
3. Try to find a small counterexample. A single case like `[1, 3, 4]` with amount `6` is enough to disprove the rule.
4. If no proof exists, do not call it optimal. Use dynamic programming, backtracking, or search instead.

A useful test: can you write the inequality or exchange argument that shows the discarded choice can never be part of a better answer? If not, the greedy move is a guess.

See [Coin Change](./52-coin-change/), [Container With Most Water](./55-container-with-most-water/), and [Greedy Elimination](./techniques/greedy-elimination.md).

## Taking the largest jump from every index

In [Jump Game](./70-jump-game/), `nums[i]` is the maximum jump length, not an instruction to jump that far. A maximum jump can skip over the only index that leads to the end:

```text
nums = [2, 3, 0, 0, 4]
index   0  1  2  3  4

max jump from 0: 0 -> 2 -> stuck at nums[2] = 0
smaller jump:    0 -> 1 -> 4
```

`[2, 3, 0, 0, 4]` is reachable, but always jumping `nums[i]` returns `False`. The landing position matters as much as the distance covered.

The official unreachable example `[3, 2, 1, 0, 4]` also ends at a zero on index `3`, but because no path exists there, it is not enough to prove the rule safe. Use `[2, 3, 0, 0, 4]` as the counterexample where the greedy walk fails on a reachable input.

The same instinct fails in [Jump Game II](./74-jump-game-ii/) when the goal is the fewest jumps. For `[2, 3, 1, 1, 4]`, taking the maximum jump from index `0` lands at index `2`, whose capacity is `1`, so that route is `0 -> 2 -> 3 -> 4` and takes three jumps. Jumping one step to index `1` allows `0 -> 1 -> 4` in two jumps. The minimum-jump algorithm does not choose a landing immediately; it scans every index in the current jump layer and maximizes `index + nums[index]`.

The backward scan avoids choosing a jump from the start. It starts with the last index as a goal and moves the goal left whenever `goal - k <= nums[k]`, which proves a chain of jumps from index `0` to the end.

See [Jump Game](./70-jump-game/) and [Jump Game II](./74-jump-game-ii/).

## Requiring an exact jump in the backward scan

In [Jump Game](./70-jump-game/), the backward condition is:

```python
if goal - k <= nums[k]:
    goal = k
```

`nums[k]` is a maximum jump length, so a candidate can reach the goal with any jump length up to that value. Two nearby comparisons are too strict:

- `goal - k == nums[k]` rejects valid overshoot. For `[3, 0, 0]`, index `0` has distance `2` to the goal and capacity `3`; it may choose to jump `2` steps, so the answer is `True`.
- `goal - k < nums[k]` rejects a valid exact landing. For `[1, 1, 0]`, index `1` has distance `1` and capacity `1`; that exact jump reaches the end, so the answer is `True`.

The distance is also `goal - k`, not the absolute goal index. With `[2, 3, 0, 0, 4]`, index `1` has distance `3` to goal `4` and `nums[1] = 3`; comparing `nums[1] >= goal` would ask `3 >= 4` and wrongly reject it.

Use `goal - k <= nums[k]` so the scan accepts every index whose capacity is at least the distance.

See [Jump Game](./70-jump-game/).

## Using the window end instead of the candidate index

In [Jump Game II](./74-jump-game-ii/), a candidate at index `i` can reach:

```python
i + nums[i]
```

not:

```python
far + nums[i]
```

`far` is the end of the current jump layer, so it is the same for every candidate in that layer. Using it as the starting point gives every candidate the same offset and overestimates each candidate before `far` by `far - i`.

For `nums = [2, 2, 0, 1, 0]`, after the first jump the next layer is `near = 1`, `far = 2`:

```text
correct: max(1 + 2, 2 + 0) = 3
wrong:   max(2 + 2, 2 + 0) = 4
```

The correct frontier reaches index `3`, then index `3` reaches the last index `4` with a third jump. The wrong expression claims index `4` is reachable from the layer in two jumps, so it returns `2` instead of `3`.

Each candidate has its own starting index. Maximize the absolute landing position, not the jump capacity alone. See [Jump Game II](./74-jump-game-ii/).

## Running one extra jump after reaching the last index

In [Jump Game II](./74-jump-game-ii/), `far` is the farthest index reachable with the current number of jumps. The target is `n - 1`, so the loop must stop as soon as that index is inside the frontier:

```python
while far < n - 1:
    ...
```

Using `while far < n` enters another iteration after the last index is already reachable. Reaching the last index is the goal, not a new departure point, so that extra iteration is not a jump the answer needs. At best it adds one to `jumps`. Worse, `farthest` is reset to `0` for each layer, so an empty or non-advancing extra layer can set `far` back to `0` and make the loop repeat.

For `[0]`, the correct answer is `0`: index `0` is already the last index. With `far < n`, the loop enters anyway, counts a fake jump, then the next candidate range is empty, `far` collapses to `0`, and the loop can continue indefinitely.

The condition is `far < n - 1`, not `far != n - 1`. A jump can overshoot the last index, so the correct stopping test is `far >= n - 1`. See [Jump Game II](./74-jump-game-ii/).

## Generating every substring before checking the dictionary

The brute-force first idea is to generate every substring and check whether it is a dictionary word:

```python
for i in range(n):
    for j in range(i + 1, n + 1):
        if s[i:j] in word_set:
            ...
```

Most substrings are not words. For `s = "leetcode"` with `wordDict = ["leet", "code"]`, this checks `"l"`, `"le"`, `"lee"`, `"leet"`, `"leetc"`, `"leetcod"`, `"leetcode"`, and every substring starting at every other index. A full all-substrings pass checks `n(n + 1) / 2 = 36` substrings for this 8-character string, while the dictionary has only 2 words; the dictionary-driven version does 4 word checks.

Flip the loops: at the current index, try only the dictionary words.

```python
for word in wordDict:
    if s.startswith(word, i):
        ...
```

Now every candidate comes from the dictionary instead of from all possible substrings.

See [Word Break](./56-word-break/).

## Mutating the current index while matching a word

The current index `i` is where the remaining suffix starts. Each dictionary word must be tested from that same starting point.

```python
for word in wordDict:
    k = i                 # each attempt starts here
    for char in word:
        if k < n and s[k] == char:
            k += 1
        else:
            break
```

Incrementing `i` directly is wrong:

```python
for word in wordDict:
    for char in word:
        if i < n and s[i] == char:
            i += 1        # wrong: next word starts after the failed attempt
        else:
            break
```

After one word fails partway through, `i` has moved into the middle of the string. The next dictionary word is tried from the wrong position, so valid segmentations are missed. Keep the outer index fixed and use a local `k` for the match.

See [Word Break](./56-word-break/).

## Returning false on the first word mismatch

A character mismatch only means **one dictionary word** does not match at this position. It does not mean the whole position is impossible.

```python
for word in wordDict:
    k = i
    for char in word:
        if k < n and s[k] == char:
            k += 1
        else:
            return False     # wrong: abandons every remaining word
    else:
        if backtrack(k):
            return True
```

Use `break` to leave the inner character loop, then let the outer `for word in wordDict` loop try the next word:

```python
for word in wordDict:
    k = i
    for char in word:
        if k < n and s[k] == char:
            k += 1
        else:
            break
    else:
        if backtrack(k):
            return True
```

The inner loop's `else` runs only when no break happened, meaning the entire word matched.

Returning `False` is only correct after every dictionary word has been tried and none led to a successful segmentation.

See [Word Break](./56-word-break/).

## Indexing past the end while matching a dictionary word

A dictionary word can be longer than the remaining suffix. Guard the index before reading `s[k]`:

```python
for char in word:
    if k < n and s[k] == char:
        k += 1
    else:
        break
```

Without `k < n`, `s[k]` raises `IndexError` once `k` reaches `n` and the word still has characters left. For example, matching `"code"` at index `7` of an 8-character string reads past the end.

The guard also handles the case `k == n` with a word that still has characters: the word is longer than the suffix, so it cannot match.

See [Word Break](./56-word-break/).

## Caching the matched word instead of the remaining index

The state is the current index `i`:

```text
can s[i:] be segmented?
```

It does not matter which words were used to reach `i`. The words before `i` are already consumed, and dictionary words can be reused.

Caching by word, by path, or by the previous choice misses the repeated state. For `s = "aaaaa"` and `wordDict = ["a", "aa"]`, the decision tree has two paths to index `3`: `"a" + "aa"` and `"aa" + "a"`; both would need to solve the same suffix `s[3:] = "aa"`. The early-return search may stop after the first successful path, so use a failing case such as `"aaaaab"` with `["a", "aa"]` to observe actual cache reads.

Cache a boolean per index:

```python
if i in cache:
    return cache[i]
```

The boolean records whether the suffix is segmentable, not which word matched. If the problem also asked for the actual segmentation, a separate table could store the chosen word.

See [Word Break](./56-word-break/).

## Confusing a word choice with the DP state

In Word Break, the state is the suffix index, not the word currently being tried:

```text
backtrack(i) = can s[i:] be segmented using any dictionary words?
```

A dictionary word is a transition:

```text
"leet" at index 0  ->  if it matches, move to index 4
"code" at index 0  ->  if it matches, move to index 4
```

So `backtrack(0)` asks "can `"leetcode"` be segmented by any sequence of choices?", not "can the word `"leet"` be used at index 0?". The `for choice in choices` loop is trying different edges out of the suffix state.

Consequences:

- If `"leet"` leads to a successful suffix, `backtrack(0)` returns `True` immediately. The loop does not need to try `"code"` at index 0. One valid segmentation proves existence.
- If `"leet"` fails, the loop tries the next word at the same index. A failed word is not cached as its own state.
- `cache[i] = False` is written only after every dictionary word has failed from index `i`.
- Index `0` is not re-entered from a deeper call; indices only increase. The cache's repeated states are intermediate indices reachable by different word sequences.

If the problem asked to count all segmentations or reconstruct them, the early return would not be enough. Counting would sum every successful branch, and reconstruction would store the chosen word. The boolean cache is sufficient because the question only asks whether a segmentation exists.

See [Word Break](./56-word-break/).

## Caching an index as false before exhausting every word

In Word Break, one failed dictionary word does not make the current index impossible. Other words may still match and lead to a solution.

```python
for choice in choices:
    ...
    if backtrack(k):
        cache[i] = True
        return True

cache[i] = False       # only after every choice failed
return False
```

For `s = "leetcode"` and `wordDict = ["code", "leet"]`, the first choice `"code"` does not match at index `0`, but `"leet"` does. Marking `cache[0] = False` after the first failed word would return the wrong answer.

The same rule applies to `True`: return as soon as **one** choice succeeds, but return `False` only when the entire choice loop finishes without a success.

`cache[i] = False` means "every dictionary choice from this index failed." A single failed choice is just a failed transition.

See [Word Break](./56-word-break/).

## Expecting memoization to show up on a successful first path

A cache is only read when the search reaches a state that was already computed. If the first path succeeds, the function returns `True` immediately and never explores the alternative paths that would revisit a state.

For `s = "leetcode"` and `wordDict = ["leet", "code"]`:

```text
0 -> "leet" -> 4 -> "code" -> 8 -> True
```

No index is visited twice, so no cache hit happens. The cache is written while the recursion unwinds (`cache[8] = True`, `cache[4] = True`), but it is never read.

Even `s = "aaaaa"` with `wordDict = ["a", "aa"]` has two paths to index `3` in the full decision tree. The all-`"a"` path succeeds first and returns before the `"aa"` branch is tried, so it also shows no cache hit.

To observe cache reads, use a case that fails and forces backtracking. With `s = "aaaaab"` and `wordDict = ["a", "aa", "aaa"]`:

- At index `5`, the suffix is `"b"`.
- Trying `"a"`, `"aa"`, and `"aaa"` all fail.
- Only after all choices fail is `cache[5] = False` written.
- Other paths that reach index `5` read `cache[5]` and return `False` immediately.

Two rules:

- `cache[i] = True` is recorded when **one** choice leads to a solution.
- `cache[i] = False` is recorded only after **all** choices fail.

Memoization helps when many paths converge on the same states. Word Break has only `n + 1` possible indices, so at most `n + 1` states are expanded. A successful example does not show the speedup because success can short-circuit the alternatives.

See [Word Break](./56-word-break/).

## Taking the largest house first

Greedy takes the largest house, marks its neighbours unavailable, and repeats. That minimises nothing globally: the blocked neighbours can be worth more together than the house that blocked them.

```text
nums = [1, 1, 2, 4, 3]

greedy:  4 + 1 = 5
optimal: 1 + 2 + 3 = 6
```

The `4` at index `3` blocks the `2` at index `2` and the `3` at index `4`, which are worth `5` together. The greedy total can only add the `1` at index `0` or `1`.

A passing example does not validate the rule. `[1, 2, 3, 1]` gives greedy `3 + 1 = 4`, which equals the optimal answer, so it hides the problem. `[1, 1, 2, 4, 3]` exposes it. One counterexample is enough to reject the greedy rule; a proof of dominance would be needed to accept it.

See [House Robber](./57-house-robber/) and [Greedy Elimination](./techniques/greedy-elimination.md).

## Assuming the answer is the better of the even and odd sums

Non-adjacent does not mean same parity. A valid selection can skip a house and switch parity:

```text
nums = [2, 1, 1, 2]

even indices: 2 + 1 = 3
odd indices:  1 + 2 = 3
optimal:      2 + 2 = 4   (indices 0 and 3)
```

The two houses at indices `0` and `3` are not adjacent, even though they have different parities. Comparing the two parity sums misses selections that skip across the street.

The DP considers every valid prefix selection, not two fixed parity classes.

See [House Robber](./57-house-robber/).

## Reading dp at a negative index for the house two steps back

The recurrence needs `dp[i - 2]`, but the first two houses do not have a house two steps back. Indexing without a guard is unsafe in Python:

```python
rob = nums[i] + dp[i - 2]   # wrong for i < 2
```

At `i = 0` with a one-element list, `dp[-2]` raises `IndexError`. At `i = 1`, `dp[-1]` reads the **last** element of the list instead of raising. The table is usually initialized to zeros, so the wrong read can accidentally produce the right value and hide the bug.

Make the base case explicit:

```python
rob = nums[i] + (dp[i - 2] if i >= 2 else 0)
```

The `0` means "no houses available," which is valid because every house has non-negative cash.

See [House Robber](./57-house-robber/).

## Adding the house two steps back instead of the best prefix

The rob branch needs the **best total** from houses `0..i - 2`, not the single house at `i - 2`:

```python
rob = nums[i] + (nums[i - 2] if i >= 2 else 0)   # wrong
rob = nums[i] + (dp[i - 2] if i >= 2 else 0)     # right
```

For `nums = [1, 1, 2, 4, 3]` at `i = 4`:

```text
wrong: 3 + nums[2] = 3 + 2 = 5
right: 3 + dp[2]   = 3 + 3 = 6
```

`dp[2]` is `3`, the total for houses `0` and `2`. The current house can be paired with both of them, not just with house `2`. The same distinction applies to the skip branch: `dp[i - 1]` is the best prefix, not `nums[i - 1]`.

See [House Robber](./57-house-robber/).

## Treating the skip branch as robbing the previous house

`dp[i - 1]` is the best total from houses `0..i - 1`. It may or may not include house `i - 1`. Replacing it with `nums[i - 1]` discards the earlier houses that the prefix had already selected:

```python
skip = nums[i - 1]   # wrong
skip = dp[i - 1]     # right
```

For `nums = [100, 100, 100, 0]`, the table is:

```text
dp[0] = 100
dp[1] = 100
dp[2] = max(100 + dp[0], dp[1]) = 200   # houses 0 and 2
```

At `i = 3`, the rob branch is `0 + dp[1] = 100`, while the skip branch is `dp[2] = 200`. Using `nums[2] = 100` as the skip value gives `max(100, 100) = 100`, losing the 200.

The skip branch means "keep the best answer so far," not "rob the house immediately before this one."

See [House Robber](./57-house-robber/).

## Confusing a subsequence with a contiguous subarray

A subarray uses adjacent indices. A subsequence keeps index order and may skip any number of elements. LIS is strictly about subsequences, so contiguous resets do not model it.

For `nums = [10, 9, 2, 5, 3, 7, 101, 18]`:

```text
longest contiguous increasing subarray: [3, 7, 101]        length 3
longest increasing subsequence:         [2, 3, 7, 101]     length 4
                                        indices 2, 4, 5, 6
```

`[2, 3, 7, 101]` skips the `5` at index `3` and uses the `3` after it. A sliding window resets at the `5 -> 3` drop, and Kadane's state only extends the contiguous subarray ending at the previous index. Both lose the earlier `2`, which still pairs with `3` and later values because subsequence indices only need to increase.

A monotonic stack also does not fit. A stack discards candidates that cannot answer a nearest/next relation; in LIS, a later value can extend one of many earlier pockets, and a smaller earlier value remains a useful predecessor even after larger values appear. The optimized `tails` array is a sorted best-tail-per-length array with replacement, not a stack pop.

Each index caches the best pocket ending there, so holes are allowed and do not reset the length. See [Longest Increasing Subsequence](./72-longest-increasing-subsequence/).

## Updating the current dp value while still adding it

The submitted version used `dp[k] + dp[i]` in the inner loop:

```python
for k in range(i):
    if nums[k] < nums[i]:
        longestSubsequenceForI = max(longestSubsequenceForI, dp[k] + dp[i])

dp[i] = max(dp[i], longestSubsequenceForI)
```

That is `dp[k] + 1`, because `dp[i]` is initialized to `1` and is not updated until after the inner loop. The `dp[i]` term is the one-element subsequence containing `nums[i]`.

If the update moves inside the loop while keeping `dp[i]` in the sum, the running value is added again on every match:

```python
for k in range(i):
    if nums[k] < nums[i]:
        dp[i] = max(dp[i], dp[k] + dp[i])   # wrong: dp[i] changes during the loop
```

For `nums = [1, 2, 3]`, after `i = 1`, `dp[1]` is `2`. At `i = 2`, `k = 0` makes `dp[2] = max(1, 1 + 1) = 2`; then `k = 1` computes `dp[1] + dp[2] = 2 + 2 = 4`, but the answer is `3`. `dp[i]` already includes `nums[i]`, so adding it to another pocket includes the current element twice.

When updating in place, add the constant `1` for the current element instead:

```python
dp[i] = max(dp[i], dp[k] + 1)
```

`dp[k]` is the best pocket ending at `k`; `+ 1` adds `nums[i]` once. See [Longest Increasing Subsequence](./72-longest-increasing-subsequence/).

## Counting intermediate landings as separate climbing-stairs ways

For `n = 2`, the complete ways to reach the top are:

```text
1 + 1
2
```

Landing on step `1` and then taking another step to step `2` is part of `1 + 1`. It is not a third way. Counting the landing separately double-counts the same complete climb.

The recurrence avoids this by splitting every path according to its last move:

```text
ways(k) = ways(k - 1)   # last move was 1
        + ways(k - 2)   # last move was 2
```

Those sets are disjoint and cover every complete path. The base cases are `ways(1) = 1` and `ways(2) = 2`, not Fibonacci's usual `0, 1`; Climbing Stairs is Fibonacci with shifted base cases.

See [Climbing Stairs](./65-climbing-stairs/).

## Returning sameTree immediately when the current values match

In [Subtree of Another Tree](./58-subtree-of-another-tree/), a matching value at the current node only makes that node a **candidate**. It does not settle the answer:

```python
if node.val == subRoot.val:
    return self.sameTree(node, subRoot)   # wrong
```

If `sameTree` returns `False`, this candidate failed, but a descendant can still match. Returning `False` immediately ends the whole search.

Minimal counterexample:

```text
root = [1, 1, 1]        subRoot = [1]

    1
   / \
  1   1
```

At the root, `1 == 1`, so the candidate runs. `sameTree(root, subRoot)` is `False` because the root has two children while `subRoot` is a single node. The early return reports `False` and never visits the children. But either leaf is a single-node subtree equal to `subRoot`, so the correct answer is `True`.

A deeper case:

```text
root = [1, 2, 1, null, null, 2]      subRoot = [1, 2]

      1
     / \
    2   1
       /
      2
```

At the root, `1 == 1`, but `sameTree` fails: the root has a right child, while `subRoot` has only a left child `2`. The right child of the root is `1` with a left child `2`, which matches exactly. The early return would miss it.

Only a successful `sameTree` should return `True`; a failure must fall through to the children:

```python
if node.val == subRoot.val:
    if self.sameTree(node, subRoot):
        return True

return dfs(node.left) or dfs(node.right)
```

See [Subtree of Another Tree](./58-subtree-of-another-tree/).

## Falling off the end of a boolean recursive helper

A helper annotated `-> bool` must return a boolean on **every** path. If the last `if` fails and the function ends, Python returns `None`, not `False`:

```python
# Wrong: returns None when the target is not in this subtree.
def inorder(node: TreeNode | None) -> bool:
    if node is None:
        return False

    if inorder(node.left):
        return True

    ans.append(node.val)
    if len(ans) == k:
        return True

    if inorder(node.right):
        return True

    # no return here
```

The parent calls `if inorder(...)`, and `None` is falsy, so the search can appear to work. But `None` is not `False`. The return type is wrong, a caller that checks `is False` or stores the result sees the wrong value, and the code no longer states the invariant that every call answers "did this subtree contain the target?" with a real boolean. The missing return also hides the case where a branch was accidentally not handled.

Return `False` explicitly:

```python
    return False
```

Now each frame has a complete answer:

- `True`: the target was found in this subtree.
- `False`: this subtree was exhausted without finding it.

`False` is not an error. It is the normal answer for a subtree that does not contain the target. The parent passes that answer upward until the frame that does contain the target returns `True`.

### When to return the child's result directly

If the current frame has no work to do after a child call, pass the child's answer through instead of writing `if child(): return True; return False`:

```python
def has_path(node: TreeNode | None, target: int) -> bool:
    if node is None:
        return False
    if node.val == target:
        return True
    return has_path(node.left, target) or has_path(node.right, target)
```

`or` short-circuits and returns a boolean. For an "all nodes must satisfy this" search, use `and`; an empty subtree is the neutral `True` case.

This only works when the parent has nothing to do between or after the child calls. In [Kth Smallest Element in a BST](./61-kth-smallest-element-in-a-bst/), the parent must append its own value between the left and right calls, and must stop as soon as the kth value is found. It cannot simply `return inorder(node.left)`. It needs the full sequence:

```python
if inorder(node.left):
    return True
ans.append(node.val)
if len(ans) == k:
    return True
if inorder(node.right):
    return True
return False
```

The explicit `False` is the answer after both children and the current node have been ruled out. This is different from [forgetting to return the final dfs call](#forgetting-to-return-the-final-dfs-call), where the outer caller discards a helper's result. Here the helper itself has an incomplete return path.

## Forgetting to return the final dfs call

The inner `dfs` computes the boolean, but `isSubtree` has to return it:

```python
def isSubtree(self, root, subRoot):
    def dfs(node):
        ...
        return dfs(node.left) or dfs(node.right)

    dfs(root)        # wrong: the result is discarded
```

Without `return`, `isSubtree` returns `None`. For `root = [1]` and `subRoot = [1]`, `dfs(root)` is `True`, but the caller receives `None`, which is falsy and not a boolean. Write:

```python
return dfs(root)
```

The same rule applies to every recursive helper whose answer is supposed to leave the outer function: call it, then return its result.

See [Subtree of Another Tree](./58-subtree-of-another-tree/).

## Assuming or evaluates both recursive calls

In the subtree search:

```python
return dfs(node.left) or dfs(node.right)
```

Python evaluates `or` left to right and **short-circuits**. If `dfs(node.left)` is `True`, the whole expression is already `True`, so `dfs(node.right)` is never called. There is no wasted right-side search after a left match.

This explicit form behaves the same way:

```python
if dfs(node.left):
    return True
if dfs(node.right):
    return True
return False
```

The commented version `if dfs(node.left) or dfs(node.right): return True` is also equivalent; the `if` is just redundant around the returned `or` expression.

Both recursive calls are evaluated only when the results are stored first:

```python
left = dfs(node.left)
right = dfs(node.right)   # runs even when left is True
return left or right
```

That is still correct because the final answer is an `or`, but it does extra work after a left match.

See [Subtree of Another Tree](./58-subtree-of-another-tree/).

## Expecting a deep recursive return to propagate without each frame returning it

A `return` inside a recursive call hands its value to its **immediate caller**, not directly to the root. The value climbs the stack only because each waiting frame receives the child's result and returns or combines it in turn.

```text
dfs(1) ──calls──> dfs(2) ──calls──> dfs(3)
   ^                  ^                  │
   │                  │                  └── returns True to dfs(2)
   │                  └───────────────────── dfs(2) must return it
   └──────────────────────────────────────── dfs(1) must return it
```

This chain works:

```python
def dfs(node):
    if node is None:
        return False
    if node.val == target:
        return True
    return dfs(node.left) or dfs(node.right)
```

A `True` five levels down reaches the root without any global flag. Each frame makes at most one `return`, so each frame passes exactly one boolean to its parent. The same happens with `and` in Same Tree:

```python
return self.sameTree(p.left, q.left) and self.sameTree(p.right, q.right)
```

Here each frame combines the two booleans it received from its children into one boolean for its own caller. Short-circuiting does not break the propagation: `and`/`or` selects one boolean, and the `return` sends that boolean upward.

The chain breaks as soon as one frame ignores a child's result:

```python
def dfs(node):
    ...
    dfs(node.left)      # return value discarded
    dfs(node.right)     # return value discarded
    return False        # children's results were never used
```

A function that simply falls off the end returns `None` instead. This is why [forgetting to return the final dfs call](#forgetting-to-return-the-final-dfs-call) turns a `True` from deep in the tree into `None` at the top. Any frame that is supposed to carry the answer must either return the child call directly or use its result in its own `return` expression.

Returning the recursive result solves **propagation**. It does not by itself decide **when** a frame should return:

- In [Same Tree](./35-same-tree/), a `False` at any position returns early and propagates upward, but a `True` at a node is valid only after both children return `True`.
- In [Subtree of Another Tree](./58-subtree-of-another-tree/), a successful candidate returns `True` early, but a failed candidate must not return `False` early; it must continue searching the children.

So the stack handles passing the boolean back through the layers automatically. The algorithm still has to choose the combining operator (`and` versus `or`) and the early-exit condition at each frame.
## Setting columns to the number of rows

A 2D grid has two dimensions. `len(grid)` is the number of rows, not the number of columns:

```python
rows = len(grid)
columns = len(grid[0])   # width of the first row
```

Writing `columns = len(grid)` is hidden on a square grid because rows and columns happen to be equal. It fails on rectangular grids in two different ways:

- **More rows than columns (`m > n`):** `range(columns)` runs past the actual row width. The scan `grid[i][j]` or a neighbor read requests a column that does not exist and raises `IndexError`.
- **More columns than rows (`m < n`):** the scan stops at column `len(grid)` and misses every cell to its right. The bounds check `column in range(columns)` also rejects valid columns beyond that point, so islands are missed or undercounted.

For example, a `3 x 2` grid has `rows = 3` and `columns = 2`; using `len(grid)` sets `columns = 3`, so column index `2` crashes. A `2 x 3` grid has `rows = 2` and `columns = 3`; using `len(grid)` sets `columns = 2` and silently ignores the third column.

If the grid can be empty, handle that before reading `len(grid[0])`. Under this problem's constraints `1 <= m, n`, so row `0` always exists.

Take the two dimensions from the grid separately, and test rectangular grids in both orientations.

See [Max Area of Island](./59-max-area-of-island/).

## Marking a grid cell visited after exploring it

In grid DFS, mark a cell visited **before** recursing into its neighbors, and count it at the same moment. Adding it to `visited` after the recursive call leaves it unmarked while it is still on the call stack:

```python
# wrong
area += 1
area += dfs(row, column)
visited.add((row, column))
```

When `dfs(row, column)` checks its neighbors, `(row, column)` is still not in `visited`. A neighbor can call straight back into it before the first call returns, causing infinite recursion; larger cycles can also revisit and count cells multiple times. The start cell of each island has the same rule: mark it before calling `dfs` on it.

```python
visited.add((row, column))
area += 1
area += dfs(row, column)
```

This is the DFS version of [marking a BFS cell visited when popping](#marking-a-bfs-cell-visited-when-popping): a cell has to be claimed when it is discovered, not later. Counting and marking belong together so every land cell contributes `1` exactly once.

See [Max Area of Island](./59-max-area-of-island/).

## Forgetting to remove a cell from the path-local visited set

In Word Search, `visited` tracks the cells used by the **current path**, not every cell the search has ever touched. Add a cell before exploring its neighbors, then remove it after the branch returns:

```python
visited.add((r, c))

found = (
    dfs(wordIndex + 1, r, c + 1)
    or dfs(wordIndex + 1, r, c - 1)
    or dfs(wordIndex + 1, r + 1, c)
    or dfs(wordIndex + 1, r - 1, c)
)

visited.remove((r, c))
return found
```

If the `remove` is omitted, a failed branch leaves its cells marked. A later path that needs one of those cells is rejected even though the failed path is no longer active.

For example:

```text
board = [
  ["A","B"],
  ["C","A"]
]
word = "ABA"
```

The answer is `true`: start at the lower-right `A`, go up to `B`, then left to `A`. The outer scan tries the upper-left `A` first. That path reaches `(1,1)` but cannot find another `B`, so it fails. Without the cleanup, `(1,1)` stays in `visited`; when the scan later reaches the lower-right `A`, the correct start is blocked and the method returns `false`.

The cleanup also has to happen before returning. Writing the `or` expression directly:

```python
return dfs(...) or dfs(...) or dfs(...) or dfs(...)
```

would return before `visited.remove(...)` ran. Save the result, undo the visit, then return it.

This is the opposite of the global visited set in [Max Area of Island](./59-max-area-of-island/). An island cell belongs to exactly one connected component, so it should never be visited again. A word-search cell can belong to many candidate paths; only the current path must avoid reusing it.

See [Word Search](./67-word-search/).

## Overwriting existing trie children on insert

A trie stores each prefix once. During insertion, walking past a character that is already present must reuse its node; it must not replace that node with a fresh one.

```python
# Wrong: every character gets a brand-new node.
for ch in word:
    node = Node(ch)
    tail.map[ch] = node
    tail = node
```

Insert `"apple"`, then insert `"ape"`. On the first character `'a'`, the loop creates a new node and assigns `root.map['a'] = node`. The old `'a'` node, including the entire `"apple"` branch below it, is lost. `search("apple")` becomes `False`, and even `startsWith("apple")` becomes `False` because the path no longer exists.

Look up the child first and create only when the edge is missing:

```python
node = tail.map.get(ch)
if node is None:
    node = Node(ch)
    tail.map[ch] = node
tail = node
```

Now inserting `"ape"` after `"apple"` reuses the existing `'a'` and `'p'` nodes and creates only the missing `'e'` node. Existing children below a reused node are untouched.

The terminal flag is separate from node creation. Only the node at the end of the loop gets `isCompleteWord = True`; intermediate nodes represent prefixes and must keep their existing flags.

See [Implement Trie (Prefix Tree)](./62-implement-trie-prefix-tree/).

## Forgetting to undo the include choice in subset backtracking

In subset backtracking, every element has two branches: include it or exclude it. The include branch mutates the current path. That mutation has to be undone before the exclude branch starts:

```python
subset.append(nums[i])
dfs(i + 1)
subset.pop()       # restore the path before the sibling branch
dfs(i + 1)
```

Without the `pop`, the exclude branch still contains `nums[i]`. It no longer represents the decision to leave the element out; it effectively includes the element again and continues. Some subsets are recorded more than once, and subsets that exclude the element are missing.

For `nums = [1, 2]`, if the path stays `[1]` after the include branch, the exclude branch for `1` records `[1]` and `[1, 2]` instead of reaching `[]` and `[2]`. With the `pop`, the path returns to `[]`, so the exclude branch can generate the other two subsets.

The recursion stack restores the index and local variables automatically, but a mutable list passed through the recursion is shared across frames. Each append needs its matching pop before the sibling call, not after both calls have finished.

The same rule applies in [Subsets](./63-subsets/) and other path-construction backtracking: choose, recurse, undo, then try the other choice.

## Confusing combination reuse with restarting the search

Combination Sum allows a candidate to be reused, but that does not mean every recursive call should restart from index `0`, and it does not mean the child should skip ahead. Three arguments produce three different behaviors:

```python
# Restart: generates different orderings of the same multiset.
dfs(0, cum_sum + candidates[i])

# Reuse the current candidate: correct for Combination Sum.
dfs(i, cum_sum + candidates[i])

# Forbid reuse: uses each candidate at most once.
dfs(i + 1, cum_sum + candidates[i])
```

Restarting at `0` permits `[2,3]` and `[3,2]`, which are the same combination. For `candidates = [2,3,6,7]` and `target = 7`, skipping to `i + 1` forbids using `2` twice and misses `[2,2,3]`.

Passing `i` makes the path's candidate indices nondecreasing, so each multiset has exactly one ordering. The `for i in range(start_index, n)` loop still advances when a child returns, which is how the search eventually moves from one candidate to a later sibling.

See [Combination Sum](./64-combination-sum/).

## Forgetting to undo the selected set in permutation backtracking

Permutation backtracking keeps two pieces of mutable state:

```python
path.append(num)
selected.add(num)
dfs()
path.pop()
selected.remove(num)   # must also undo the membership choice
```

If `selected.remove(num)` is omitted, the path is restored by `pop()`, but the value remains marked as used. Every later branch skips it, so the search cannot generate permutations that need that value at another position.

For `nums = [1,2,3]`, after recording `[1,2,3]`, `path` unwinds correctly, but `selected` still contains all three values. The frame holding `[1]` cannot try `3` because `selected` says it is already used; eventually every candidate is rejected, and `[1,3,2]` and all later permutations are missed. The result is only the first leaf instead of all six.

The reverse imbalance is also a bug: forgetting `path.pop()` leaves the path too long even if `selected` is restored. Keep the two structures in sync at every point: append/add before the recursive call, then pop/remove after it.

See [Permutations](./66-permutations/).

## Assuming every recursion level has the same branching factor

The number of leaves in a full recursion tree is the **product of the choices at each level**. That number can stay fixed or shrink:

- **Fixed branching (Subsets):** each of `n` elements has two choices, so the leaves are `2 * 2 * ... * 2 = 2^n`. Copying each leaf's path of up to `n` elements costs `O(n * 2^n)`; traversal is `O(2^n)`; total is `O(n * 2^n)`.
- **Shrinking branching (Permutations):** the first position has `n` choices, the next has `n - 1`, and so on down to `1`. The leaves are `n * (n - 1) * ... * 1 = n!`, not `n^n`. Copying each length-`n` permutation at its leaf costs `n * n!`, so the total is `O(n * n!)`.

The two costs are separate:

```text
total time = recursion-tree traversal + (leaves * work per leaf)
```

Do not multiply the leaf count by the path length to estimate traversal: shared prefixes are walked once. The leaf count times path length is the **copy/output** cost, as in `n * 2^n` for Subsets and `n * n!` for Permutations.

See [Recursion Tree Complexity](./techniques/recursion-tree-complexity.md), [Subsets](./63-subsets/), and [Permutations](./66-permutations/).

## Comparing the new value with the deque head instead of the tail

In [Sliding Window Maximum](./77-sliding-window-maximum/), the deque is non-increasing from front to back. The front is the current maximum, but the candidates that can be dominated by a new value are at the back. Prune from the back:

```python
while q and nums[q[-1]] < nums[right]:
    q.pop()
q.append(right)
```

Comparing only with `q[0]` leaves smaller candidates in the middle and back. Suppose the deque values are `[9, 5, 3]` and the new value is `6`:

```text
nums[q[0]] < 6 -> 9 < 6 -> false
```

Comparing with the head does nothing and leaves `[9, 5, 3, 6]`, which is no longer non-increasing. When `9` expires, the front would be `5`, even though `6` is still in the window and larger.

Prune before appending. If `right` is appended first, `q[-1]` is `right`, and `nums[right] < nums[right]` is always false. The current value is compared with itself, so none of the smaller candidates are removed.

Equal values may stay when using `<`. Using `<=` is also correct; either way, the deque must keep its monotonic order. See [Sliding Window Maximum](./77-sliding-window-maximum/).

## Expiring deque entries by queue length instead of index

A monotonic deque stores only candidates, not every element in the window. Its length can be smaller than `k`, so rules such as `while len(q) > k` or `if len(q) >= k` are not valid window-expiry checks.

In [Sliding Window Maximum](./77-sliding-window-maximum/), each entry is an index. For a window ending at `right`, the valid indices are `right - k + 1 ... right`. Any index `<= right - k` has left the window.

For `nums = [5, 1, 2, 3, 4]`, `k = 3`:

```text
after the first window: q = [0, 2]       values [5, 2], length 2
right = 3, value 3:
  pop 2 because 2 < 3
  append 3
  q = [0, 3]                             values [5, 3], length 2
```

Index `0` is outside the current window `[1, 2, 3]`, but the deque length is only `2 <= 3`. A length check would not remove it, and reading `q[0]` would return `5` instead of `3`.

Expire by index:

```python
while q and q[0] <= right - k:
    q.popleft()
```

The index `right - k` is exactly one position before the current window, so use `<=`, not `<`. Under the invariant, at most one index newly expires per slide, so an `if` is enough; a `while` is also safe. Storing values instead of indices cannot tell which duplicate copy is old. See [Sliding Window Maximum](./77-sliding-window-maximum/).

## Reading the window maximum before removing the expired front

The order in [Sliding Window Maximum](./77-sliding-window-maximum/) is:

```text
prune back  ->  append current  ->  expire front  ->  read front
```

If the maximum is recorded before expiring the front, the front may be the index that just left the window. Reuse `nums = [5, 1, 2, 3, 4]`, `k = 3`, `right = 3`:

```text
after prune + append: q = [0, 3]       values [5, 3]
q[0] = 0 <= 3 - 3 = 0                  index 0 is expired
reading before expiry: nums[0] = 5     but window [1, 2, 3] has max 3
expire first, then read: nums[3] = 3   correct
```

The same problem appears when carrying a previous window maximum forward. For `nums = [9, 1, 2, 3]`, `k = 3`, the first window maximum is `9`. The next window is `[1, 2, 3]`, whose maximum is `3`. Comparing with the previous maximum returns `max(9, 3) = 9` even though index `0` has left the window. A running maximum cannot decrease; the deque front after expiry is the current window maximum.

See [Sliding Window Maximum](./77-sliding-window-maximum/).

## Initializing the first-window maximum to zero

A maximum needs a starting value that is less than or equal to every possible array value. If the array contains only negative numbers, `0` is too large.

For `nums = [-5, -4, -3]`, `k = 2`:

```text
maximum = 0
max(0, -5) = 0
max(0, -4) = 0
first window answer: 0      wrong; the real maximum is -4
```

Use `float("-inf")` as the sentinel, or build the deque and read `nums[q[0]]` directly. The first-window answer is `-4`; the later window `[-4, -3]` has maximum `-3`. See [Starting the best so far](./techniques/sentinel-initialization.md) and [Sliding Window Maximum](./77-sliding-window-maximum/).

## Stopping the sliding window before the last windows

In [Sliding Window Maximum](./77-sliding-window-maximum/), the first window is built separately, ending at index `k - 1`. The right pointer then starts at `k` and must visit every index through `n - 1`.

For `nums` of length `n = 8` and `k = 3`:

```text
initial window: indices 0, 1, 2       (built before the loop)
right values:   3, 4, 5, 6, 7        (one per remaining window)
last window:    indices 5, 6, 7       (right = 7)
```

Using `n - k` as the bound stops too early:

```python
while right < n - k:   # right < 5: visits only 3 and 4
    ...
```

That misses the windows ending at `5`, `6`, and `7`. Use:

```python
while right < n:
    ...
    right += 1
```

or `for right in range(k, n):`. Forgetting `right += 1` in the `while` version loops forever on the same window. See [Sliding Window Maximum](./77-sliding-window-maximum/).

## Maintaining a separate left pointer in a fixed sliding window

When the window size is fixed at `k`, the window does not need a separate `left` pointer. If `right` is the index of the incoming element, the window after adding it is:

```text
right - k + 1 ... right
```

The element leaving is immediately before that range, at `right - k`. For `k = 3`:

```text
incoming index: 3
window after adding it: [1, 2, 3]
outgoing index: 3 - 3 = 0
```

Adding `s2[3]` and removing `s2[0]` slides the window from `[0, 2]` to `[1, 3]`. No `left = 0` or `left += 1` is needed.

In [Permutation in String](./33-permutation-in-string/), after the first window is filled, `right` is the incoming index. The main loop can derive the outgoing character directly:

```python
window_size = len(s1)

while right < len(s2):
    outgoing = s2[right - window_size]
    incoming = s2[right]
    windowFreq[incoming] += 1
    windowFreq[outgoing] -= 1
    if windowFreq[outgoing] == 0:
        del windowFreq[outgoing]
    if equalsHM(s1Map, windowFreq):
        return True
    right += 1
```

The same boundary explains why [Sliding Window Maximum](./77-sliding-window-maximum/) expires `q[0] <= right - k`: an index at `right - k` is outside the window `right - k + 1 ... right`.

This shortcut only applies to fixed-size windows. A variable-size window whose size grows and shrinks based on validity still needs `left`, because there is no fixed `k` to subtract. Maintaining `left` by hand is not wrong, but it adds a second pointer that must stay synchronized with `right`; deriving `right - k` removes that state. See [Permutation in String](./33-permutation-in-string/).

## Using the wrong index mapping for a 90-degree matrix rotation

For an `n x n` matrix, a 90-degree clockwise rotation sends:

```text
(r, c) -> (c, n - 1 - r)
```

The old column becomes the new row, and the old row counted from the other end becomes the new column. The `n - 1` is required because the matrix is zero-indexed.

For `n = 3`:

```text
(0, 0) -> (0, 2)      top-left becomes top-right
(0, 2) -> (2, 2)      top-right becomes bottom-right
(2, 2) -> (2, 0)      bottom-right becomes bottom-left
(2, 0) -> (0, 0)      bottom-left becomes top-left
```

Nearby formulas are easy to confuse:

```text
(c, r)           transpose, not a rotation
(n - 1 - c, r)   90 degrees counterclockwise
(r, n - 1 - c)   left-right reflection, not a rotation
```

The full formula table, corner checks, compositions, cycle shapes, and rectangular variants are in [Matrix index transformations](./techniques/matrix-index-transformations.md).

In [Rotate Image](./76-rotate-image/), the mapping is also used inside the cycle-carrying recursion:

```python
newRow, newCol = c, n - 1 - r
```

Using the wrong mapping rotates the values in the wrong direction, transposes the matrix, or produces a reflected image. The corners and the direction of the turn are the fastest way to check the formula.

See [Rotate Image](./76-rotate-image/).

## Including the closing cell in a rotation ring

In [Rotate Image](./76-rotate-image/), the solution starts one cycle from each left-edge cell below the top-left. The loop must exclude the top-left cell because that cell is the destination that closes the bottom-left cycle:

```python
for row in range(bottomLeft, topLeft, -1):
    ...
```

`range` excludes its stop value, so this starts at `bottomLeft` and stops at `topLeft + 1`.

Writing the stop one step too far includes the top-left as another starting cell:

```python
for row in range(bottomLeft, topLeft - 1, -1):   # wrong: includes topLeft
    ...
```

The top-left cell has already been written by the bottom-left cycle. Starting from the top-left rotates the same four cells a second time, so the ring ends up double-rotated instead of rotated once.

A common first reading of a 3x3 outer ring is that `(2, 0)`, `(1, 0)`, and `(0, 0)` are three starting cells. `(0, 0)` is part of the rotation, but it is not a third start: clockwise sends `(2, 0)` to `(0, 0)`, so the top-left cell is the first destination of the bottom-left cycle.

The valid starts are only `(2, 0)` and `(1, 0)`. Treating `(0, 0)` as another start rotates the same four cells a second time. The same rule applies to every inner ring after `topLeft` and `bottomLeft` move inward.

See [Rotate Image](./76-rotate-image/).

## Serializing a tree with preorder but no null markers

Preorder visits `node, left, right`, so the root comes first. But a plain list of values does not say where a left subtree ends or where a missing child sits between two values.

For example, both trees below have the same preorder values, `[1, 2, 3]`:

```text
     1            1
    / \            \
   2   3            2
                    /
                   3
```

The first tree has root `1`, left child `2`, and right child `3`. The second has root `1`, no left child, a right child `2`, and `2` has left child `3`. Preorder values alone cannot tell these shapes apart.

When the serializer emits an explicit null marker for every missing child, the shapes become distinguishable:

```text
first tree:   1,2,N,N,3,N,N
second tree:  1,N,2,3,N,N,N
```

The `N` tokens mark the end of the left subtree and the missing child positions, so the decoder knows where the next value belongs. Plain preorder does not have those boundaries; using preorder with inorder supplies them differently through the inorder index, as explained in [Assuming preorder alone identifies the left child](#assuming-preorder-alone-identifies-the-left-child).

See [Serialize and Deserialize Binary Tree](./78-serialize-and-deserialize-binary-tree/).

## Calling join before converting every serialized token to a string

`str.join` expects an iterable of strings. A preorder list contains integers and `None`, so joining the raw list fails:

```python
",".join(preorder)
# TypeError: sequence item 0: expected str instance, int found
```

Converting the whole list first is not the fix either:

```python
",".join(str(preorder))
```

`str(preorder)` produces one string such as `"[1, None, 12]"`. `join` then iterates over that string character by character, inserting commas between brackets, spaces, and individual digits. The result is not a comma-separated token stream.

Convert each token on its own:

```python
",".join(
    "N" if value is None else str(value)
    for value in preorder
)
```

`",".join(map(str, preorder))` also works if the deserializer checks for `"None"` instead of `"N"`. The sentinel is a choice, but every token must be converted to a string before joining.

See [Serialize and Deserialize Binary Tree](./78-serialize-and-deserialize-binary-tree/).

## Treating serialized values as single characters

After `data.split(",")`, each element is a **token**: one complete unit of the serialized format. In this codec, a token is either the null marker `"N"` or an entire integer string such as `"12"` or `"-12"`. The split is the tokenizer step; the recursive parser then consumes these whole tokens one by one. A token can span several characters, and `"N"` carries tree shape rather than a node value, so the list is better named `tokens` than `dataArr`.

```text
serialized:  12,3,N
tokens:      ["12", "3", "N"]
```

Reading the string one character at a time sees `1`, then `2`, then a comma, then `3`. It cannot tell whether `12` is one node value or two values `1` and `2`; without the separator there is no boundary to inspect.

Split on the same delimiter used by the serializer, then parse complete tokens:

```python
tokens = data.split(",")
node = TreeNode(int(tokens[i]))
```

`int` handles multi-digit and negative tokens. The null check compares the whole token with the sentinel (`tokens[i] == "N"` or `"None"`), not with a single character. See [Serialize and Deserialize Binary Tree](./78-serialize-and-deserialize-binary-tree/).

## Checking for a null node before reading the serialized token

`deserialize(data)` receives the serialized string, not a tree node. At the start of a recursive call, there is no `TreeNode` yet; only the token at the current index exists.

```python
def dfs(i):
    if node is None:          # wrong: node has not been created yet
        return None, i
```

The null marker comes from the serialized data, so check the next token before converting or constructing anything:

```python
def dfs(i):
    if tokens[i] == "N":
        return None, i

    node = TreeNode(int(tokens[i]))
    ...
```

Do not rely on the truthiness of the parsed value either. `0` is a valid node value, and `if not int(tokens[i])` would incorrectly treat it as null. Check the token text, then create the node. See [Serialize and Deserialize Binary Tree](./78-serialize-and-deserialize-binary-tree/).

## Returning the starting index instead of the consumed index in recursive parsing

In a recursive decoder for a preorder token stream, `dfs(i)` receives the index where its subtree starts and must return both the subtree root and the index where that subtree ended:

```text
dfs(i) -> (subtree_root, last_consumed_index)
```

If the non-null branch ends with:

```python
return node, i       # wrong: starting index, not the consumed index
```

the parent receives the node, but believes the subtree consumed only its own root token. Using the tokens from [Serialize and Deserialize Binary Tree](./78-serialize-and-deserialize-binary-tree/):

```text
index:   0  1  2  3  4  5  6  7  8  9 10
token:   1  2  N  N  3  4  N  N  5  N  N
```

The call for node `2` starts at index `1` and consumes tokens `1` through `3`. If it returns `1` instead of `3`, the parent starts its right subtree at index `2`, sees `N`, and drops node `3` and its children. The reconstructed tree is only `1` with left child `2`.

The correct return value is the last token consumed by the right subtree:

```python
def dfs(i):
    if tokens[i] == "N":
        return None, i

    node = TreeNode(int(tokens[i]))

    left, leftIndex = dfs(i + 1)
    node.left = left

    right, rightIndex = dfs(leftIndex + 1)
    node.right = right

    return node, rightIndex
```

The left call returns `leftIndex`, so the right call starts at `leftIndex + 1`. The right call returns `rightIndex`, which is the end of the whole subtree and the only index the parent needs. The null base case must also return its index (`None, i`); omitting it or dropping the return in any branch loses the reading position. If you instead choose a convention that returns the next unread index, every caller must stop adding `1`; mixing the two conventions causes off-by-one parsing. See [Serialize and Deserialize Binary Tree](./78-serialize-and-deserialize-binary-tree/) and [Expecting a deep recursive return to propagate without each frame returning it](#expecting-a-deep-recursive-return-to-propagate-without-each-frame-returning-it).
