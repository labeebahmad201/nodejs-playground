# Word Break: Dictionary-Driven Backtracking, Memoized by Index

*Generating every substring overgenerates: most pieces are not words. Flip the loops instead. At each index, try only the dictionary words and see which ones match the next characters. There is no safe greedy choice, so backtrack over the matching words. Different paths land on the same index, and the suffix from that index is the entire subproblem; cache the boolean by index.*

Part of the [`leetcode/`](../) section. The repeated-state part connects to [Dynamic Programming](#why-caching-by-index-turns-backtracking-into-dp) and the choice tree to [Recursion Tree Complexity](../techniques/recursion-tree-complexity.md).

## The problem

> Given a string `s` and a dictionary of strings `wordDict`, return `true` if `s` can be segmented into a space-separated sequence of one or more dictionary words.
>
> **Note:** The same word in the dictionary may be reused multiple times in the segmentation.

```text
Example 1
Input:  s = "leetcode", wordDict = ["leet", "code"]
Output: true
Explanation: "leetcode" = "leet" + "code"
```

```text
Example 2
Input:  s = "applepenapple", wordDict = ["apple", "pen"]
Output: true
Explanation: "apple" + "pen" + "apple"; "apple" is reused.
```

```text
Example 3
Input:  s = "catsandog", wordDict = ["cats", "dog", "sand", "and", "cat"]
Output: false
```

The constraints are `1 <= s.length <= 300`, `1 <= wordDict.length <= 1000`, `1 <= wordDict[i].length <= 20`, and all strings contain lowercase English letters.

Problem link: [Word Break](https://leetcode.com/problems/word-break/) (LeetCode 139).

## The first idea: generate every substring

The brute-force way to segment a string is to choose every possible first piece, then recursively solve the rest.

Starting at index `i`, try every ending index `j`:

```text
s[i:j] -> if s[i:j] is in wordDict, recursively try to segment s[j:]
```

```text
s = "leetcode"

i = 0:
    "l"        not a word
    "le"       not a word
    "lee"      not a word
    "leet"     word -> recurse from index 4
    "leetc"    not a word
    ...
```

There are `O(n^2)` substrings, and the dictionary contains only a tiny fraction of them. Checking `"leetc"`, `"leetcod"`, `"leetcode"` as dictionary words is wasted work when the dictionary only has `"leet"` and `"code"`.

This is **overgeneration**: producing every possible candidate and then asking whether it happens to be in the dictionary. The dictionary is small and explicit; use it to generate candidates instead.

### Overgeneration in numbers

For `s = "leetcode"` (`n = 8`) and `wordDict = ["leet", "code"]` (`m = 2`):

| Approach | What it examines | Count |
| --- | --- | ---: |
| Generate all substrings | Every `s[i:j]` with `i < j` | `n(n + 1) / 2 = 36` substrings, only 2 of which are words |
| Dictionary-driven | Every dictionary word at each reachable index | 2 words at index 0, 2 words at index 4 = 4 word checks, 2 matches |

Even a recursive version that starts only at reachable indices still checks every prefix of the remaining suffix: 8 prefixes at index 0 (`"l"` through `"leetcode"`) and 4 at index 4 (`"c"` through `"code"`) = 12 substrings. The dictionary has only 2 words. Most of those substring checks can never succeed.

With `m` dictionary words, the dictionary-driven approach performs at most `m` word checks per reachable index. It does not materialize the `O(n^2)` possible substrings.

## Flip the loops: try dictionary words at the current index

Instead of generating every substring and checking the dictionary:

```text
for every substring s[i:j]:
    is it in wordDict?
```

try the words themselves:

```text
at index i:
    for each word in wordDict:
        does word match s starting at i?
        if yes, recurse from i + len(word)
```

Now the only candidates are actual words. Most dictionary words fail on the first character or two, and the ones that match are the only branches in the decision tree.

For `"leetcode"` with `["leet", "code"]`:

```text
i = 0:
    try "leet" -> matches s[0:4], recurse at i = 4
    try "code" -> does not match at i = 0
i = 4:
    try "leet" -> does not match at i = 4
    try "code" -> matches s[4:8], recurse at i = 8
i = 8 == len(s) -> success
```

The character-by-character comparison is like `s.startswith(word, i)`, but without creating a new substring for every check.

## Why not sliding window?

A sliding window works when a window has a validity condition that can be maintained while the window grows and shrinks. Word Break does not have that shape.

A segmentation is a sequence of independent matches:

```text
"leetcode"  =  "leet"  +  "code"
                i=0..3     i=4..7
```

The first word ends at index `4`; the next problem starts at index `4` with no overlap. There is no single contiguous window whose state tells you both matches.

Trying to expand a window until it forms a word fails for two reasons:

- **A matching prefix is not a complete segmentation.** `"leet"` is a word, but the rest still has to be segmented.
- **A valid segmentation is not monotone in window size.** Expanding can turn a valid prefix into a non-word; shrinking drops characters that the next word needs. There is no "shrink while valid" rule that finds the internal boundaries.

The same issue appears with greedy choices.

## Why not greedy?

A greedy algorithm picks one local choice and never revisits it. Word Break has no trustworthy local choice: several dictionary words can match at the same index, and the longest one is not always the one that leads to a full segmentation.

Example:

```text
s = "abc"
wordDict = ["ab", "a", "bc"]
```

At index `0`, two words match:

```text
"ab" -> leaves "c", which cannot be segmented
"a"  -> leaves "bc", which can
```

Taking the longest match first (`"ab"`) fails even though `"a" + "bc"` succeeds. Taking the shortest is not a rule either; the right choice depends on the rest of the string.

There is no informed local decision to make. The solver has to try one choice, and if the rest fails, come back and try the next choice. That is backtracking.

## The decision tree and its cost

At each index, the algorithm may branch over every dictionary word that matches. Let:

- `m = len(wordDict)` be the number of choices tried at each state;
- `n = len(s)` be the string length;
- `L` be the maximum word length.

In the worst case, each recursive step consumes at least one character, so the depth is at most `n`, and each state can make up to `m` recursive calls. The naive decision tree has up to `O(m^n)` paths.

With `m` as the base and `n` as the exponent:

```text
O(m^n)
```

is exponential. The matching checks add a factor of at most `L` per edge, but the branching is the dominant problem. The actual tree is smaller when few words match or when words are long; `O(m^n)` is the worst-case upper bound.

See [Recursion Tree Complexity](../techniques/recursion-tree-complexity.md) for why the branching factor is the base and the depth is the exponent.

## Why caching by index turns backtracking into DP

Watch what happens after a few choices. The only thing the remaining work depends on is **the current index**:

```text
state i  ->  can s[i:] be segmented?
```

It does not matter which words were used to reach `i`. The dictionary words can be reused, and the portion of `s` before `i` has already been consumed. Two completely different paths that reach the same index have exactly the same remaining problem.

Example:

```text
s = "aaaaa"
wordDict = ["a", "aa"]
```

Two paths to index `3`:

```text
"a" + "aa"  -> consumed 1 + 2 = 3 characters -> index 3
"aa" + "a"  -> consumed 2 + 1 = 3 characters -> index 3
```

```text
                    i=0
                  /     \
              "a"         "aa"
              /             \
           i=1               i=2
            |                 |
          "aa"               "a"
            \                 /
             \               /
                  i=3
```

Both paths now ask the same question: can `s[3:] = "aa"` be segmented? Without a cache, both compute the same suffix again. With a cache, the second path finds the boolean already stored at index `3`.

That is the full decision tree. The actual early-return DFS may not visit both paths. With `wordDict = ["a", "aa"]` in that order, the all-`"a"` path reaches the end first and returns `True` before the `"aa"` branch is tried. A successful first path can hide the repeated state.

This is why the cache key is the index, not the matched word, not the path, and not the remaining string copy.

### When the cache is actually read: success vs failure

A successful first path can return without ever reading the cache. Failure is where repeated state becomes visible.

Take:

```text
s = "aaaaab"
wordDict = ["a", "aa", "aaa"]
```

At index `5`, the remaining suffix is `"b"`. No dictionary word can match:

- try `"a"` -> mismatch
- try `"aa"` -> mismatch
- try `"aaa"` -> mismatch

Only after all three choices fail does the algorithm write:

```text
cache[5] = False
```

Now a different sequence of words reaches the same index `5`:

```text
"a" + "a" + "aaa"  -> consumed 5 characters -> index 5
"aa" + "aaa"       -> consumed 5 characters -> index 5
"aaa" + "aa"       -> consumed 5 characters -> index 5
```

The first path computes `cache[5] = False`. The other paths find `5` in the cache and return `False` immediately. They do not try `"a"`, `"aa"`, and `"aaa"` again.

Two rules follow from this:

- **`cache[i] = False` is written only after every dictionary word has failed from index `i`.** One unsuccessful word is not enough to declare the whole index impossible.
- **Both `True` and `False` are cached.** The answer to "can `s[i:]` be segmented?" depends only on the suffix, not on how the search reached `i`.

If a successful path finishes first, the cache may still be populated while it unwinds, but no lookup marked `"from cache"` has to happen. The `"leetcode"` example is exactly this case: one successful path, no repeated state, no cache hit.

Memoization also does not make every backtracking problem automatically fast. It helps when many paths converge on the same states. In Word Break, the state is just an index, so there are only `n + 1` distinct states; that is what makes the reduction effective.

See [expecting memoization to show up on a successful first path](../common-mistakes.md#expecting-memoization-to-show-up-on-a-successful-first-path).

### What the cache stores
### What the cache stores

The cache stores a boolean:

```text
cache[i] = can s[i:] be segmented using wordDict?
```

It does not store which word matched, because the problem only asks whether a segmentation exists. If the problem also asked for the actual segmentation, a second table could store the chosen word for each successful index.

### State vs choice: what `backtrack(i)` means

It is tempting to read `backtrack(i)` as "can we use the next word at index `i`?" That is not the state. The state is the **suffix question**; a dictionary word is a **transition** tried from that state.

| Concept | At index 0 for `"leetcode"` with `["leet", "code"]` |
| --- | --- |
| State `backtrack(0)` | Can `s[0:] = "leetcode"` be segmented using any dictionary words? |
| Choice `"leet"` | Matches at index 0 -> transition to `backtrack(4)` |
| Choice `"code"` | Does not match at index 0; it is a failed transition, not a separate state |

`"leet"` is not the state. It is one edge from index `0` to index `4`. `"code"` is another edge to test at index `0`, but it is not a cached state either.

For `"leetcode"` with `["leet", "code"]`:

- `backtrack(0)` tries `"leet"`, which matches, so it calls `backtrack(4)`.
- `backtrack(4)` tries `"leet"` (mismatch) and `"code"` (match), then calls `backtrack(8)`.
- `backtrack(8)` is the base case and returns `True`.
- `backtrack(0)` returns `True` immediately. It never needs to try `"code"` at index `0`; the problem only asks whether **a** segmentation exists, and one has already been found.
- If the `"leet"` branch had failed, the loop would try `"code"` at index `0` (mismatch) and then cache `False` for index `0`. A failed word at index `0` is not cached as a separate state; only the whole suffix question is.

Index `0` is also not a repeated state in this problem. Recursion only moves forward (`k > i`), so no deeper path comes back to index `0`. The cache earns its keep at intermediate indices reachable by different word sequences. The `"leetcode"` example has one successful path and no repeated state. The `"aaaaa"` decision tree contains two paths to index `3`, but the first all-`"a"` path succeeds and returns before the second is tried; a failing string like `"aaaaab"` forces the repeated cache reads.

If the problem asked to count all segmentations or reconstruct the words, the early return would have to change: counting would sum every successful branch, and reconstruction would store the chosen word for a successful index. The boolean cache is enough only because the question is existential.

### What memoization does to the base and exponent

The decision tree has branching factor at most `m` and depth at most `n`. That is where `m^n` comes from: `m` is the base, and `n` is the exponent.

Memoization changes neither `m` nor `n`:

- each expanded state still tries up to `m` words;
- a successful path can still have depth `n` (for example, `n` single-character words).

What changes is **how many times each state is expanded**. In the tree, the same index appears in many different subtrees. Memoization merges all of those nodes into one state. There are only `n + 1` possible indices, so at most `n + 1` states are expanded.

For the concrete repeated-state example `s = "a" * n` with `wordDict = ["a", "aa"]`, the full search tree follows:

```text
T(n) = T(n - 1) + T(n - 2)  ->  O(phi^n), phi ~ 1.618
```

This is the worst-case tree when branches are exhausted, for example when an impossible suffix forces the search to fail, or when counting all segmentations. A successful first path can return much sooner without exploring the rest. With memoization, at most `n + 1` states are expanded, each tries `2` words, and the cost is `O(n)` word checks in the worst case.

The naive tree is exponential with base `phi`, not even `2`; `2^n` is just an upper bound. Memoization removes the repeated subtrees. The number of expanded states becomes at most `n + 1`.

With maximum word length `L`, the memoized work is:

```text
expanded states           <= n + 1
word checks per state     <= m
character checks per word <= L

total                     <= (n + 1) * m * L = O(n * m * L)
```

The `m^n` multiplication is gone because the duplicate subtrees are no longer expanded. The cost becomes **states × choices × comparison length**, not **choices ^ depth**. The recursive depth can still be `n`; the number of nodes that are actually processed is no longer exponential.

For example, with `n = 20`, `m = 3`, `L = 3`:

```text
naive upper bound:  3^20 = 3,486,784,401 paths
memoized bound:     (20 + 1) * 3 = 63 word checks
                    at most 63 * 3 = 189 character comparisons
```

### Why the repeated state happens

Repeated states appear when different sequences of dictionary words consume the same number of characters and land on the same index. Words that are prefixes of one another make this easy to trigger:

```text
wordDict = ["a", "aa", "aaa"]
s = "aaaaaaaa..."
```

Different combinations of `"a"`, `"aa"`, and `"aaa"` reach the same index. The given examples are usually too short to show the explosion; constructing a string of repeated characters with overlapping word lengths exposes it.

## The backtracking template

The recursive function answers one question:

```text
backtrack(i) = can s[i:] be segmented?
```

- Base case: `i == n` -> `True`, because the empty suffix needs no more words.
- Try each dictionary word.
- If it matches `s[i:]`, recursively ask about the new index `k = i + len(word)`.
- If any recursive call is `True`, return `True`.
- If every word fails, cache `False` and return `False`.

## The code

```python
class Solution:
    def wordBreak(self, s: str, wordDict: list[str]) -> bool:
        n = len(s)
        choices = wordDict
        cache = {}

        def backtrack(i: int):
            if i in cache:
                return cache[i]

            if i == n:
                return True

            for choice in choices:
                k = i

                for char in choice:
                    if k < n and s[k] == char:
                        k += 1
                    else:
                        break
                else:
                    if backtrack(k):
                        cache[k] = True
                        return True

            cache[i] = False
            return False

        return backtrack(0)
```

Four details make this work:

1. **`k = i` is local to each choice.** The outer index `i` is where the remaining suffix starts. Each dictionary word starts matching there, so every attempt resets `k` to `i`. If the failed attempt mutated `i`, the next word would start in the wrong place.
2. **`k < n` guards the index.** A dictionary word can be longer than the remaining suffix. Without the guard, `s[k]` would eventually read past the end of `s`.
3. **`break` leaves the inner loop, not the function.** A character mismatch only rejects the current word. The `for ... else` runs only if the inner loop completed without breaking, which means the entire word matched.
4. **The cache is keyed by `i`.** The boolean says whether the suffix starting at `i` can be segmented. It does not record which word was chosen.

### A note on caching `True`

The original code writes:

```python
if backtrack(k):
    cache[k] = True
    return True
```

It caches the child index `k` when the child succeeds. The parent of `i` will cache `i` in the same way, so true states are recorded one level up. The top-level `0` is never re-entered from another path, so it does not need to be cached for correctness.

The symmetric version is clearer:

```python
if backtrack(k):
    cache[i] = True
    return True
```

Now every state that returns `True` records its own index, just as the `False` path records `cache[i] = False`. Both versions return the same answers; the second makes the invariant "every computed state is cached" direct.

## Why the comparison is character by character

The list `wordDict` is not a hash set in this implementation. At each state, it checks whether a word is a prefix of the remaining suffix:

```python
k = i
for char in word:
    if k < n and s[k] == char:
        k += 1
    else:
        break
else:
    # the whole word matched
```

This avoids allocating a new substring `s[i:i + len(word)]` for every check. The inner loop stops at the first mismatch, so most words fail quickly.

The `for ... else` is doing real work: the `else` belongs to the inner `for`, not the outer one. It runs only when no `break` occurred.

## Cost

Let:

- `n = len(s)`
- `m = len(wordDict)`
- `L = max(len(word) for word in wordDict)`

With memoization:

- There are at most `n + 1` states (`i = 0..n`).
- Each state tries `m` words.
- Each word comparison takes at most `L` character checks.
- Time: `O(n * m * L)`.
- Space: `O(n)` for the cache plus `O(n)` recursion depth in the worst case.

Without memoization, the same search can revisit the same index through many paths, with an exponential worst-case tree of `O(m^n)` paths. Memoization turns the repeated suffix questions into one boolean per index.

## Edge cases

- **`i == n`.** The empty suffix is valid. This is the base case that ends a successful segmentation.
- **A word longer than the remaining suffix.** The `k < n` check fails and the word is rejected without an index error.
- **No word matches at the current index.** The outer loop ends, `cache[i] = False`, and the caller backtracks.
- **A word is reused.** Allowed by the problem. The state is only `i`, so reuse needs no extra state.
- **A word is a prefix of another word.** Both are tried; caching handles the repeated suffixes.
- **The same word appears twice in `wordDict`.** Extra duplicate work, but the answer is unchanged. A set could remove it.
- **A repeated false suffix.** For example, `"aaaaab"` with `["a", "aa"]`; once a suffix is known impossible, the cache returns `False` immediately on later visits.
- **The whole string is one word.** The first matching branch reaches `i == n` and returns `True`.
- **A greedy longest match would fail.** `"abc"` with `["a", "ab", "bc"]` needs `"a" + "bc"`, not `"ab"`.

## Mistakes worth naming

**Generating every substring before checking the dictionary.** That is the overgeneration problem: most substrings are not words. Try the dictionary words at the current index instead. See [generating every substring before checking the dictionary](../common-mistakes.md#generating-every-substring-before-checking-the-dictionary).

**Mutating `i` while trying a word.** The outer index is the start of the remaining suffix. Use a local `k = i` for each attempt; otherwise the next word in the loop starts from the wrong position. See [mutating the current index while matching a word](../common-mistakes.md#mutating-the-current-index-while-matching-a-word).

**Returning `False` on a character mismatch.** A mismatch rejects one dictionary word, not the current index. Break out of the inner loop and continue with the next choice. See [returning false on the first word mismatch](../common-mistakes.md#returning-false-on-the-first-word-mismatch).

**Forgetting the `k < n` bounds check.** A dictionary word can be longer than the remaining suffix. Check the bound before indexing `s[k]`. See [indexing past the end while matching a dictionary word](../common-mistakes.md#indexing-past-the-end-while-matching-a-dictionary-word).

**Caching the chosen word instead of the index.** The future depends only on where the remaining suffix starts. Caching words or paths misses the repeated state and keeps the exponential tree. See [caching the matched word instead of the remaining index](../common-mistakes.md#caching-the-matched-word-instead-of-the-remaining-index).

**Using the longest matching word greedily.** `"abc"` with `["a", "ab", "bc"]` breaks the longest-first rule. There is no local rule that knows whether the rest of the string can be segmented.

**Trying to force a sliding window.** A segmentation is a sequence of matches, not one window with a grow/shrink validity rule.

## To remember

Do not generate every substring; iterate the dictionary words at the current index. A matching word advances the index. Because there is no safe greedy choice, backtrack over the matches. The entire future depends only on the current index, so cache the boolean `can(s[i:])` by `i`. Use a local `k` while matching, guard `k < n`, and `break` on a mismatch rather than returning `False`. Memoization collapses the exponential decision tree into at most `n + 1` states.
