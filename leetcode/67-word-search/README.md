# Word Search: Follow Ordered Adjacent Cells, Then Undo the Visit

*The word has to be built one character at a time from side-adjacent cells, and one path cannot use the same cell twice. That is a path search, not an anagram check: start only where `word[0]` matches, DFS toward the next required character, and remove each cell from `visited` when the branch returns so another path can use it.*

Part of the [`leetcode/`](../) section. This is grid DFS with **path-local** backtracking; contrast it with the global flood fill in [Max Area of Island](../59-max-area-of-island/).

## The problem

> Given an `m x n` grid of characters `board` and a string `word`, return `true` if `word` exists in the grid.
>
> The word can be constructed from letters of sequentially adjacent cells, where adjacent cells are horizontally or vertically neighboring. The same letter cell may not be used more than once.

```text
Example 1
Input:
board = [
  ["A","B","C","E"],
  ["S","F","C","S"],
  ["A","D","E","E"]
]
word = "ABCCED"
Output: true
```

```text
Example 2
Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "SEE"
Output: true
```

```text
Example 3
Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCB"
Output: false
```

The constraints are `1 <= m, n <= 6`, `1 <= word.length <= 15`, and `board` and `word` consist of English letters.

Problem link: [Word Search](https://leetcode.com/problems/word-search/) (LeetCode 79).

## The output is an ordered path, not a multiset

For `word = "ABCCED"`, the matching cells are:

```text
(0,0) A -> (0,1) B -> (0,2) C -> (1,2) C -> (2,2) E -> (2,1) D
```

Each step must be:

- **In order:** `A` must come before `B`, which must come before `C`, and so on.
- **Adjacent:** consecutive characters must share a side, not a corner.
- **Non-repeating:** one path cannot use a cell that it has already used.

Those requirements rule out a hash-map or sliding-window solution:

| Approach | Why it does not answer the question |
| --- | --- |
| Hash map of character counts | `"ABC"` and `"CBA"` have the same counts, but only one order is the word. Counts throw away adjacency and order. |
| Sliding window over a row or column | The path can turn. A window can check a contiguous run in one line, but not a sequence that changes direction. |
| Fixed-size anagram window | This is the [Permutation in String](../33-permutation-in-string/) pattern: it checks whether a window is a permutation of another string, not whether the characters form an ordered adjacent path. |
| Any-order search | The same letter may not be reused on one path, and the next letter has to be a neighbor of the current cell. Order and position are the state. |

So the search has to start at a cell and keep extending a concrete path. That is what DFS does.

## Start only where the first character matches

The outer scan is:

```python
for i in range(rows):
    for j in range(columns):
        if board[i][j] == word[0] and dfs(0, i, j):
            return True
```

The `board[i][j] == word[0]` check is the first pruning step. A path that starts on any other character cannot match the word, so calling `dfs` there would only do a character comparison and fail. Skipping those cells avoids useless calls.

It does **not** mean there is only one start. Every cell whose character matches `word[0]` is a possible starting point. The scan tries them in row-major order and stops as soon as one succeeds.

The outer scan also needs non-empty input. The robust guard is:

```python
if not board or not board[0] or not word:
    return False
```

`not board` catches `board = []`, `not board[0]` catches an empty first row such as `[[]]`, and `not word` catches `""`. This must run before `board[0]` and `word[0]` are read. LeetCode's constraints guarantee at least one cell and a non-empty word, so the guard is defensive; the important part is that it comes first.

## The DFS contract

Define:

```text
dfs(wordIndex, r, c)
```

to mean: **can `word[wordIndex:]` be matched starting at cell `(r, c)`, using only cells that are not already in `visited`?**

The state has two parts:

- `wordIndex`: how much of the word has already been matched on this path.
- `visited`: the cells used by the current path. It is not the set of cells used by the whole search.

The checks are:

1. **Complete:** if `wordIndex == wordLen`, the entire word has been matched. Return `True`.
2. **Outside the grid:** if `r` or `c` is out of bounds, there is no cell to read. Return `False`.
3. **Already on this path:** if `(r, c)` is in `visited`, this cell cannot be used again. Return `False`.
4. **Wrong character:** if `board[r][c] != word[wordIndex]`, this cell cannot extend the path. Return `False`.

Only after all four checks pass does the cell become part of the path.

The bounds check must come before `board[r][c]`. In Python, a negative index such as `board[-1][c]` reads the last row instead of raising, so checking the character first could silently connect the top edge to the bottom edge. Keeping bounds first is also the safer order if `visited` is ever changed from a set to a 2D array, because an out-of-bounds coordinate would then index that array. This is the same ordering rule as [checking a grid neighbor before its bounds](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

The character check can read `word[wordIndex]` directly: the complete check already guarantees `wordIndex < wordLen`, so a separate `wordIndex < wordLen` condition would be redundant.

## The code

```python
class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        # Guard before board[0] or word[0] is read.
        if not board or not board[0] or not word:
            return False

        rows = len(board)
        columns = len(board[0])
        wordLen = len(word)
        visited = set()

        def dfs(wordIndex: int, r: int, c: int) -> bool:
            # The whole word has been matched on this path.
            if wordIndex == wordLen:
                return True

            # Bounds must be checked before reading board[r][c].
            if not (0 <= r < rows and 0 <= c < columns):
                return False

            # A cell cannot appear twice on the same path.
            if (r, c) in visited:
                return False

            # The current cell must provide the next required character.
            if board[r][c] != word[wordIndex]:
                return False

            # This cell is now part of the current path.
            visited.add((r, c))

            found = (
                dfs(wordIndex + 1, r, c + 1)
                or dfs(wordIndex + 1, r, c - 1)
                or dfs(wordIndex + 1, r + 1, c)
                or dfs(wordIndex + 1, r - 1, c)
            )

            # Undo the choice before returning to the caller's other branches.
            visited.remove((r, c))

            return found

        for i in range(rows):
            for j in range(columns):
                if board[i][j] == word[0] and dfs(0, i, j):
                    return True

        return False
```

The four recursive calls are the four side-neighbors: right, left, down, and up. Their order does not affect correctness; `or` stops at the first successful branch.

## Why `visited` is path-local

`visited` records the cells used by **the current path**, so it has a short lifetime:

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

The add happens before exploring the neighbors, and the remove happens after the branch returns. On the way down, the cell is unavailable, which prevents a path from immediately stepping back into the cell it just came from. On the way back up, the cell becomes available again for a different path.

Consider:

```text
board = [
  ["A","B"],
  ["C","A"]
]
word = "ABA"
```

The answer is `true`: start at the lower-right `A`, go up to `B`, then left to `A`.

The outer scan reaches the upper-left `A` first. That path tries `A -> B -> A` at `(1,1)`, but then needs a `B` and has no unused neighbor. It fails and unwinds. If the code forgot `visited.remove(...)`, the cells from that failed path would remain marked. The outer scan would later reach the lower-right `A`, but `(1,1)` would still be in `visited`, so the correct start would be rejected immediately.

This is the opposite of [Max Area of Island](../59-max-area-of-island/), where a global `visited` set is correct. An island cell belongs to exactly one connected component and should never be counted again. A word-search cell can belong to many candidate paths; only the current path has to avoid reusing it.

The `found` variable is also deliberate. Writing:

```python
return dfs(...) or dfs(...) or dfs(...) or dfs(...)
```

would return before `visited.remove(...)` ran, leaking the cell into later branches. Save the result, undo the visit, then return it.

## Why recursion fits the grid: the Same Tree skeleton with `or`

The recursive shape is adapted from tree DFS, especially [Same Tree](../35-same-tree/):

- Compare the current cell with the character required now, just as Same Tree compares the current pair of node values.
- Recurse into the neighboring cells for the next character, just as Same Tree recurses into the child nodes.
- Let the call stack remember the current position; `wordIndex` remembers which character is next.

The key difference is how the recursive results are combined. Same Tree needs **both** subtrees to match, so its child checks are joined with `and`:

```python
return (
    p.val == q.val
    and isSameTree(p.left, q.left)
    and isSameTree(p.right, q.right)
)
```

Word Search asks whether **one** valid path exists, so its neighbor checks are joined with `or`:

```python
found = (
    dfs(wordIndex + 1, r, c + 1)
    or dfs(wordIndex + 1, r, c - 1)
    or dfs(wordIndex + 1, r + 1, c)
    or dfs(wordIndex + 1, r - 1, c)
)
```

As soon as one neighbor can finish the remaining suffix, the whole call is `True`; the other directions do not have to match. Requiring every neighbor to continue the word would be the Same Tree mistake applied to a problem that only needs one path.

A grid can also loop back on itself, which a tree cannot. That is why the recursion needs the path-local `visited` set. Once that is in place, we do not have to manually track a path list, a direction pointer, or the layers of the search. The call stack handles the "where am I now?" state, and `wordIndex` handles "what character is next?".

That is why the recursive version is easier to reason about than an iterative version that tries to remember every turn by hand. The hard part is not the four directions; it is undoing the visit when a branch fails.

## Trace: `"ABCCED"`

```text
board:
  A B C E
  S F C S
  A D E E
```

Start at `(0,0)`, the first `A`:

```text
(0,0) A  visited = {(0,0)}
  right -> (0,1) B  visited = {(0,0),(0,1)}
    right -> (0,2) C  visited = {(0,0),(0,1),(0,2)}
      right -> (0,3) E  wrong character
      left  -> (0,1) B  already visited
      down  -> (1,2) C  match
        down -> (2,2) E  match
          left -> (2,1) D  match
            wordIndex == 6 -> True
```

The path is `A -> B -> C -> C -> E -> D`, and every step is side-adjacent. The first successful branch returns `True`, so the outer scan stops.

For `"SEE"`, the first `S` at `(1,0)` fails because its neighbors do not continue the word. The DFS unwinds and removes those cells, and the later `S` at `(1,3)` succeeds:

```text
(1,3) S -> (2,3) E -> (2,2) E
```

## Trace: `"ABCB"`

Start with the first `A`, at `(0,0)`:

```text
(0,0) A -> (0,1) B -> (0,2) C
```

Now the next character is `B`. The neighbors of `(0,2)` are:

- `(0,3) E`: wrong character.
- `(0,1) B`: the correct character, but it is already on this path, so it is in `visited` and cannot be reused.
- `(1,2) C`: wrong character.
- `(-1,2)`: outside the grid.

No unused neighbor supplies `B`, so the branch fails. The later `A` at `(2,0)` has no adjacent `B`, so the whole search returns `False`.

This trace shows both jobs of `visited`: it prevents an immediate backtrack into the previous cell, and it enforces the rule that the same cell cannot appear twice on one path.

## Time and space complexity

Let `m` be the number of rows, `n` the number of columns, and `L = len(word)` — the number of characters in the target word, not the number of rows or columns.

- **Outer scan:** `O(mn)` cells.
- **Starts:** only cells matching `word[0]` call `dfs`, but in the worst case every cell matches, so the start count is still `O(mn)`.
- **DFS branching:** each recursive call tries up to 4 side-neighbors. Use the loose estimate of 4 choices at each of the `L` levels.
- **Calls from one start:** at most `O(4^L)`. The `visited` set reduces the practical branching after the first step because the previous cell cannot be reused, but `4^L` is the simpler upper bound.

So the time is:

```text
O(m * n * 4^L)
```

The first-character check improves the constant factor but not the worst-case bound, because a board can be full of the starting character.

Space is `O(L)` auxiliary: `visited` holds at most one tuple per cell on the current path, and the recursion stack has depth at most `L`. The board and word are not copied. If the input grid itself is counted, that is `O(mn)` input space, separate from the auxiliary space.

## Edge cases

- **Empty board (`[]`):** returns `False` before `columns = len(board[0])` can crash.
- **Empty first row (`[[]]`):** returns `False` before any cell access.
- **Empty word (`""`):** returns `False` before `word[0]` is read. Official constraints exclude this case.
- **Word longer than the grid:** it cannot match because a path cannot use more cells than the board contains. The search will fail naturally; an optional early exit is `if wordLen > rows * columns: return False`.
- **Single-cell board:** `word` of length 1 matches if the character is equal; a longer word cannot.
- **No matching first character:** the outer loop never calls `dfs`.
- **Repeated letters:** every matching start is tried, and `visited` prevents one path from reusing a cell.
- **Rectangular board:** `columns` is `len(board[0])`, not `len(board)`. See [setting columns to the number of rows](../common-mistakes.md#setting-columns-to-the-number-of-rows).
- **A path that turns:** no straight-line or row-only assumption is made; the four directions are explored at every step.
- **A failed branch:** the `visited.remove(...)` is what lets the next branch use the same cells.

## Mistakes worth naming

**Forgetting to remove the cell from `visited`.** The cell stays marked after a failed branch, so later paths are blocked from using it. See [forgetting to remove a cell from the path-local visited set](../common-mistakes.md#forgetting-to-remove-a-cell-from-the-path-local-visited-set).

**Checking `board[r][c]` before the bounds.** Python reads negative indices from the opposite edge, so an out-of-bounds move can silently match the wrong character. Check bounds first. See [checking a grid neighbor before its bounds](../common-mistakes.md#checking-a-grid-neighbor-before-its-bounds).

**Using one global visited set like the island problem.** Island cells belong to one component and are never revisited; word-search cells can be shared by different candidate paths. A global set produces false negatives.

**Trying to use a hash map or anagram window.** Counts and fixed windows lose the ordered, side-adjacent path requirement.

**Requiring every neighbor to continue the word.** Same Tree joins its child checks with `and` because both subtrees must match. Word Search asks for one valid path, so its four neighbor checks are joined with `or`. Using `and` would reject a valid word as soon as one direction dead-ends.

**Starting at every cell without checking `word[0]`.** The DFS would reject those starts anyway, so it is wasted work. The empty-input guard separately prevents `word[0]` from being read when `word` is empty.

**Returning the `or` expression directly.** `or` short-circuits, so a direct return skips `visited.remove(...)`. Save `found`, undo the visit, then return.

**Not marking the cell before recursing.** Without the add, the path can step back into the cell it just left, and the same cell can be reused on one path.

## To remember

A word-search path is an ordered sequence of side-adjacent cells with no repeats. Scan for `word[0]`, then DFS with `wordIndex` saying which character is next. Mark the current cell before exploring, remove it after the branch returns, and return `found` only after the cleanup. The `visited` set is path-local, not global. The loose time bound is `O(mn * 4^L)`, where `L = len(word)`, and the auxiliary space is `O(L)`.
