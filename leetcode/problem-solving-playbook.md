# Problem-Solving Playbook: From Brute Force to the Right Technique

*Start with the brute force, name what is wasteful, then pick the tool that removes the waste: a data structure, a reordering of the input, a formula with a dominance proof, incremental state, or a search over an ordered space. The goal is not to memorize problems; it is to recognize which constraint the better approach exploits.*

Part of the [`leetcode/`](./) section. This is the companion to [Common Mistakes](./common-mistakes.md) and the [Techniques](./techniques/README.md) collection.

## The loop

Every problem starts the same way:

1. **Write the brute force.** Even if it is too slow, it makes the candidate space explicit.
2. **Name the waste.** Repeated lookup, recomputed state, unsorted data, repeated subproblems, duplicated traversal, checking every pair.
3. **Pick an elimination move.** A data structure, sorting, a formula, incremental state, or a search.
4. **State the invariant.** What does the better approach guarantee that makes skipping work safe?
5. **Check the cost.** What did the transformation cost, and what did it save?

If you cannot name the waste, you cannot know which tool removes it.

## The map

```text
Brute force
    |
    v
What is repeated or too slow?
    |
    +-- repeated lookup / membership? ........ hash map / set
    +-- nearest smaller or larger? .......... monotonic stack
    +-- dynamic min/max, top k, scheduling? . heap
    +-- unsorted data? ...................... sort, or exploit input that is already sorted
    +-- recomputing window state? ........... incremental sliding window
    +-- closed-form objective? .............. formula + dominance proof (greedy elimination / two pointers)
    +-- no closed-form objective? ........... search space:
    |       +-- ordered or monotonic? ....... binary search
    |       +-- overlapping states? ......... dynamic programming
    |       +-- graph / grid / transitions? . BFS or DFS
    +-- cyclic object dependencies? ......... old-to-new identity map, register before recurse
```

The branches are not exclusive. A problem can sort first and then binary-search, use a map to avoid recomputation inside a window, or combine a heap with a greedy schedule.

## 1. Start with brute force

The brute force tells you the shape of the candidate space:

```text
all pairs              -> O(n^2)
all subarrays          -> O(n^2)
all permutations       -> O(n!)
all paths in a graph   -> exponential in the worst case
```

Then name the waste. "Too slow" is not specific enough. The useful questions are:

- Am I looking up the same thing more than once?
- Am I rebuilding the same state from scratch?
- Am I checking pairs that are already dominated?
- Am I searching linearly through data that is sorted?
- Am I exploring the same subproblem through different paths?
- Am I traversing a cycle or shared node more than once?

Each answer points to a different technique.

## 2. Use a data structure

A data structure turns repeated work into a cheaper operation.

| Need | Structure | Why it helps | Example |
| --- | --- | --- | --- |
| Look up a complement or frequency | Hash map | `O(1)` average lookup instead of scanning | [Two Sum](./22-two-sum/), [Valid Anagram](./23-valid-anagram/) |
| Remember seen nodes or keys | Set / map | Skip duplicates and cycles | [Contains Duplicate](./21-contains-duplicate/), [Longest Consecutive Sequence](./36-longest-consecutive-sequence/) |
| Nearest smaller or larger element | Monotonic stack | Discard candidates that can never be the nearest answer | [Daily Temperatures](./15-daily-temperatures/), [Largest Rectangle in Histogram](./20-largest-rectangle-in-histogram/) |
| Dynamic min/max or top k | Heap | Keep only the candidates that still matter | [Kth Largest Element](./38-kth-largest-element-in-an-array/), [Find Median from Data Stream](./37-find-median-from-data-stream/) |
| Shortest path in an unweighted graph | Queue + BFS | Explores one distance layer at a time | [Rotting Oranges](./44-rotting-oranges/), [Number of Islands](./39-number-of-islands/) |
| Identity of a copied object | Map keyed by the object | Returns the existing copy when a cycle comes back | [Clone Graph](./53-clone-graph/), [Copy List with Random Pointer](./13-copy-list-with-random-pointer/) |

A data structure is not just storage. It encodes an invariant: the hash map stores the answer to an earlier lookup, the stack stores only undominated candidates, the heap stores only the current best `k`.

## 3. Change the data: sort or transform

Sorting is often the cheapest way to make an ordering useful:

- sorted data makes two pointers possible;
- sorted data makes binary search possible;
- sorted intervals make overlap and scheduling rules possible;
- equal values become adjacent, so duplicates can be skipped or counted;
- a greedy rule becomes provable when the input has the right order.

Examples:

- [Merge Intervals](./41-merge-intervals/) sorts by start time before absorbing overlaps.
- [3Sum](./42-three-sum/) sorts, fixes one value, and two-pointers the rest.
- [Meeting Rooms II](./45-meeting-rooms-ii/) sorts by start time and uses a heap of end times.
- [Car Fleet](./19-car-fleet/) sorts by position and compares arrival times.

Sorting costs `O(n log n)`. The tradeoff is worth it when the order removes an `O(n^2)` scan or makes a linear pass possible.

### Already-sorted input is a hint

Sometimes the input arrives sorted; you do not have to sort it, only notice it.

In [Time Based Key-Value Store](./54-time-based-key-value-store/), timestamps of `set` are strictly increasing, so appending `(value, timestamp)` keeps every key's list sorted. That is the precondition for binary search. The same idea applies whenever records arrive in time order, ID order, or any monotonic field.

Always ask: is this data already ordered by something useful, or can I create that order cheaply?

## 4. Use the formula and prove dominance

When the objective has a closed-form expression, look at how it changes when a boundary moves. In [Container With Most Water](./55-container-with-most-water/) (LeetCode 11):

```text
area(left, right) = (right - left) * min(height[left], height[right])
```

When `height[left] <= height[right]`, every closer partner `j` of `left` gives:

```text
area(left, j) <= (j - left) * height[left]
              <= (right - left) * height[left]
              = current area
```

So `left` cannot be part of a strictly better pair. Discard it and move on.

This is **greedy elimination**: instead of testing every pair, prove that one candidate cannot win and remove it. The proof is what makes the elimination safe. Without the proof, "move the smaller wall" is just a guess.

Other examples of the same shape:

- sorted two-sum: if the smallest plus largest is too small, the smallest cannot work with any remaining value; it is infeasible, so discard it;
- greedy algorithms: make a local choice only after proving the greedy-choice property with an exchange argument.

See [Greedy Elimination](./techniques/greedy-elimination.md) and [Assuming a greedy algorithm always finds the global optimum](./common-mistakes.md#assuming-a-greedy-algorithm-always-finds-the-global-optimum).

### When there is no formula

If the problem is mostly simulation or state exploration, there may be no objective to differentiate. Then look at the search space:

- Is it sorted or monotonic? Use binary search.
- Does it have overlapping subproblems? Use dynamic programming.
- Is it a graph, grid, or transition system? Use BFS or DFS with a visited state.
- Is the answer a choice of local steps? Test whether a greedy proof exists before committing.

## 5. Mutate the state incrementally: sliding windows

A sliding window is a way to avoid recomputing the state of a window from scratch.

Instead of rebuilding a frequency map at every position:

```text
recompute counts for every window  -> O(n * k)
add right, remove left             -> O(1) state update per move
```

There are two main window shapes.

### Fixed-size window

Use the window size when the problem requires an exact permutation or an exact-length pattern.

For [Permutation in String](./33-permutation-in-string/):

- the window size is exactly `len(s1)`;
- a permutation of `s1` must have the same number of characters;
- move the window one step at a time: add the new right character, remove the old left character, compare the frequency maps.

The size is fixed because there is no optimization over length. The answer is a yes/no question about a known length.

### Variable-size window

Use a variable window when the answer can be longer than the target and the goal is to optimize the length.

For [Minimum Window Substring](./51-minimum-window-substring/):

- expand `right` until the window contains at least every required character;
- then shrink `left` while it remains valid;
- record the smallest valid window;
- a valid window can contain extra characters, so the comparison is `windowMap[c] >= tMap[c]` for every required character, not map equality.

The expansion finds a valid window. The shrinking finds the minimum one. You keep the smaller only when it improves the current best.

### Which sliding window is it?

| If the problem says... | Window | Rule |
| --- | --- | --- |
| "Is a permutation/anagram of `p` present?" | Fixed, size `len(p)` | Add right, remove left, compare exact counts |
| "Longest substring with a validity condition" | Variable | Expand right, shrink left until valid, track the best |
| "Minimum window containing at least these characters" | Variable | Expand until valid, shrink while valid, compare at-least counts |

The key insight is the same in all three: the window's state is **mutable**. Moving the window should update the state, not rebuild it.

See [Minimum Window Substring](./51-minimum-window-substring/), [Permutation in String](./33-permutation-in-string/), [Longest Substring Without Repeating Characters](./31-longest-substring-without-repeating-characters/), and [Longest Repeating Character Replacement](./32-longest-repeating-character-replacement/).

## 6. Binary search: exact match vs predecessor

Binary search is not only for "find this exact value."

### Exact target

When searching for an exact value:

```text
arr[mid] == target  -> found
arr[mid] <  target  -> search right
arr[mid] >  target  -> search left
```

### Largest value `<= target`

When the problem asks for the largest timestamp at or before a query, you are searching for the **rightmost** value that satisfies `<=`:

```text
arr[mid] <= target  -> record candidate, move left = mid + 1
arr[mid] >  target  -> move right = mid - 1
```

The simple rule: if you move the left pointer, you are searching the right side; if you move the right pointer, you are searching the left side.

The last recorded candidate is the largest `<= target`. There is no need for a separate `maximum` variable, because each accepted candidate moves the search interval to the right and the data is sorted.

Use `left <= right` with the inclusive template. `left < right` can skip a one-element interval, which may be the only candidate.

This is the search in [Time Based Key-Value Store](./54-time-based-key-value-store/). Binary search is also the right tool when the answer itself is monotonic and can be tested: see [Searching the Answer](./techniques/binary-search-on-answer.md) and [Koko Eating Bananas](./26-koko-eating-bananas/).

### Use order you already have

If the data is sorted, or arrives sorted, you do not need a scan:

- timestamps increase in TimeMap;
- arrays may be sorted before the search;
- search spaces may be ordered even when no array is given.

First ask whether an order exists. If it does not, ask whether sorting or defining a monotonic predicate can create one.

## 7. Sentinels: start impossible, then check whether you found anything

A sentinel is the initial value of a best-so-far tracker before any real candidate arrives.

The rule:

- For a minimum, start with a value larger than any possible answer: `float("inf")`, or `amount + 1` when the maximum possible answer is `amount`.
- For a maximum, start with a value smaller than any possible answer: `float("-inf")`, or `0` when every possible answer is non-negative.
- The sentinel must be **impossible as a real answer**. If it could be a real answer, you cannot tell "not found" apart from a legitimate minimum or maximum.

Examples:

- [Coin Change](./52-coin-change/): the minimum coin count can be at most `amount`, so `amount + 1` means "unreachable"; if `dp[amount]` is still the sentinel, return `-1`.
- [Container With Most Water](./55-container-with-most-water/): area is non-negative, so `maximum = 0` is safe.
- [Minimum Window Substring](./51-minimum-window-substring/): `start = end = -1` means no valid window was found; a real answer can start at index `0`.
- [Time Based Key-Value Store](./54-time-based-key-value-store/): `result = ""` is the problem's "no value" result.

The sentinel also gives you a way to know whether the tracker ever changed. If it did not, return the problem's "not found" value instead of leaking the sentinel.

See [Sentinel Initialization](./techniques/sentinel-initialization.md).

## 8. When subproblems repeat: dynamic programming

Greedy commits to one local choice. Dynamic programming keeps the alternatives and reuses the answers to smaller problems.

Use DP when:

- the problem has optimal substructure;
- the same subproblem appears through many paths;
- a greedy choice has no proof or fails on a small counterexample.

In [Coin Change](./52-coin-change/), the recurrence is:

```text
F(amount) = 1 + min(F(amount - coin)) for every coin <= amount
```

The `1` is the coin just used, not its denomination. The table starts with `F(0) = 0` and fills upward so every smaller remainder is already known.

If the state space is small and you need all alternatives, backtracking may be the right tool. If the search space is a graph or grid, BFS/DFS with a visited state may be the right tool.

Compare greedy, DP, and backtracking in [Common Mistakes: Assuming a greedy algorithm always finds the global optimum](./common-mistakes.md#assuming-a-greedy-algorithm-always-finds-the-global-optimum).

## 9. Graphs, grids, and identity maps

When the data is a graph or state machine, the visited check is part of the algorithm, not an optimization.

- **Reachable components / flood fill:** BFS or DFS with a visited set. See [Number of Islands](./39-number-of-islands/).
- **Shortest path with unweighted edges:** BFS by layers. See [Rotting Oranges](./44-rotting-oranges/).
- **Cycle detection / dependency order:** DFS with path state or Kahn's topological sort. See [Course Schedule](./47-course-schedule/) and [Course Schedule II](./48-course-schedule-ii/).
- **Deep copying a cyclic graph:** an `old -> new` identity map. Create the clone, **register it before recursing**, then append cloned neighbors. See [Clone Graph](./53-clone-graph/).

The general pattern for a cycle is: create the shell, register its identity, recurse for dependencies, then fill in the references when the recursive calls return.

## Pattern selector

Use this as a starting point, then prove the invariant for the actual problem.

| If you see... | Try... | Watch out for... |
| --- | --- | --- |
| Pair sum, unsorted | Hash map of complements | Same-element pairing; check before insert |
| Pair sum, sorted | Two pointers | Moving the wrong side; duplicates |
| Nearest smaller/larger element | Monotonic stack | Strict vs non-strict comparisons |
| Top k / kth / dynamic min or max | Heap | Heap direction and stale entries |
| Intervals / scheduling | Sort + heap or greedy | Start vs end tie order |
| Exact permutation in a string | Fixed-size sliding window | Window size must equal `len(target)` |
| Minimum substring with extra characters | Variable sliding window | At-least counts, not exact equality |
| Sorted array or timestamp list | Binary search | Inclusive bounds and duplicate handling |
| Largest value `<= target` | Predecessor binary search | Record candidate and move right |
| Optimal choices with overlapping states | Dynamic programming | Base case and impossible sentinel |
| Local choice with a dominance proof | Greedy elimination | No proof means no guarantee |
| Graph/grid connectivity or flood fill | BFS/DFS with visited | Mark visited before enqueue/recursion |
| Shortest unweighted path in a graph/grid | BFS by layers | Mark visited before enqueue |
| Cyclic deep copy | Identity map + register before recurse | Key by node, not by value |
| Need to try choices and undo them | Backtracking (or DP when states repeat) | Exponential branching |
| Monotonic feasibility check | Binary search on the answer | Bounds and per-check cost |

## Questions to ask before coding

- What is the brute force, and what is its complexity?
- What work is repeated? Lookup, state construction, pair checking, subproblem exploration?
- Can the data be sorted, or is it already sorted by something useful?
- Can the state be updated incrementally as a pointer moves?
- Is there a formula for the objective? Does a boundary move prove a candidate is dominated?
- Is the search space ordered or monotonic? Can it be binary-searched?
- Are the subproblems overlapping? Would a table beat recomputation?
- Is the structure a graph, grid, or transition system? What is the visited state?
- Is there a cycle? Does identity need an `old -> new` map?
- What is the sentinel, and how will I know if nothing was found?
- What invariant stays true after every step?

## Common traps

Most wrong answers are one of these:

- Using a greedy local choice without a proof. See [Greedy Elimination](./techniques/greedy-elimination.md).
- Recomputing window state instead of adding/removing one element.
- Using exact frequency equality when the problem allows extra characters.
- Using `right - left + 1` for a distance between positions.
- Returning the first binary-search candidate instead of the rightmost valid one.
- Using a sentinel that could also be a real answer.
- Copying nodes without copying their references, or copying a graph without a visited map.
- Letting a `break` assume sorted input when the input is not sorted.

The full catalog is in [Common Mistakes](./common-mistakes.md).

## To remember

The brute force shows you the candidate space. The better solution usually does one of four things:

1. **Stores** repeated answers in a data structure.
2. **Orders** the data so a linear or logarithmic scan becomes possible.
3. **Proves** a candidate is dominated and eliminates it.
4. **Reuses** state or subproblem answers instead of recomputing them.

When there is no formula to exploit, search the state space with the structure it actually has: binary search when it is ordered, DP when subproblems overlap, BFS/DFS when it is a graph. Always name the invariant and the sentinel before writing the loop.
