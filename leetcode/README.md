# LeetCode

*Pattern-based solutions to the problems I'm working through — one directory per problem, plus a `techniques/` folder for mechanisms that span several. The point isn't the accepted submission; it's naming the invariant or pattern clearly enough to recognize it somewhere else.*

The DSA track is deliberately separate from the topic notes: this is timed practice and pattern recognition, not runtime or architecture depth.

> **Pattern note:** [Previous Smaller Element](./techniques/previous-smaller-element.md) — a monotonic increasing stack that discards candidates that can never be the nearest smaller value, with an amortized `O(n)` scan. Original article: [Previous Smaller Element](https://medium.com/algorithms-digest/previous-smaller-element-e3996fb8be3c).

## Problems

| Id | # | Problem | Pattern | Notes |
| --- | --- | --- | --- | --- |
| 1 | 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Hash map of complements | [22-two-sum/](./22-two-sum) |
| 2 | 3 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Grow right, shrink left until unique | [31-longest-substring-without-repeating-characters/](./31-longest-substring-without-repeating-characters) |
| 73 | 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | Expand outward from odd and even centers; keep the best length and substring together | [73-longest-palindromic-substring/](./73-longest-palindromic-substring) |
| 3 | 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Two pointers from both ends; discard the shorter wall | [55-container-with-most-water/](./55-container-with-most-water) |
| 4 | 15 | [3Sum](https://leetcode.com/problems/3sum/) | Sort, fix one value, two-pointer the rest; skip duplicates in both places | [42-three-sum/](./42-three-sum) |
| 5 | 19 | [Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Fixed-gap two pointers | [09-remove-nth-node-from-end/](./09-remove-nth-node-from-end) ↻ |
| 6 | 20 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | LIFO matching | [02-valid-parentheses/](./02-valid-parentheses) |
| 7 | 21 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Dummy node + tail pointer | [12-merge-two-sorted-lists/](./12-merge-two-sorted-lists) ↻ |
| 8 | 22 | [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | Backtracking: choose, recurse, undo | [14-generate-parentheses/](./14-generate-parentheses) ↻↻ |
| 9 | 23 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Min-heap of the k current heads | [18-merge-k-sorted-lists/](./18-merge-k-sorted-lists) ↻↻ |
| 10 | 33 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Find the sorted half | [10-search-in-rotated-sorted-array/](./10-search-in-rotated-sorted-array) ↻↻↻ |
| 64 | 39 | [Combination Sum](https://leetcode.com/problems/combination-sum/) | Backtrack over candidate indices; reuse the same index, then let the loop advance | [64-combination-sum/](./64-combination-sum) |
| 74 | 45 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | BFS frontier by jump count; next layer ends at `max(index + nums[index])` | [74-jump-game-ii/](./74-jump-game-ii) |
| 66 | 46 | [Permutations](https://leetcode.com/problems/permutations/) | Backtrack by choosing any unused value for the next position; undo both `path` and `selected` | [66-permutations/](./66-permutations) |
| 76 | 48 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | Rotate each four-cell cycle in place with `(r, c) -> (c, n - 1 - r)`; move rings inward | [76-rotate-image/](./76-rotate-image) |
| 11 | 53 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Best suffix ending here: extend it or start fresh; drop negative prefixes | [46-maximum-subarray/](./46-maximum-subarray) |
| 70 | 55 | [Jump Game](https://leetcode.com/problems/jump-game/) | Walk a goal backward from the end; any index that can reach it becomes the new goal | [70-jump-game/](./70-jump-game) |
| 12 | 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) | Sort by start, absorb while the next start is inside, extend with the larger end | [41-merge-intervals/](./41-merge-intervals) |
| 60 | 57 | [Insert Interval](https://leetcode.com/problems/insert-interval/) | Sweep sorted intervals: append safe left intervals, merge while overlapping, flush the new interval | [60-insert-interval/](./60-insert-interval) |
| 65 | 70 | [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Bottom-up DP with shifted Fibonacci base cases; return `dp[n-1]` | [65-climbing-stairs/](./65-climbing-stairs) |
| 13 | 74 | [Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/) | Two-level binary search | [07-search-a-2d-matrix/](./07-search-a-2d-matrix) |
| 14 | 76 | [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Expand until every required count is met, then shrink while valid | [51-minimum-window-substring/](./51-minimum-window-substring) |
| 63 | 78 | [Subsets](https://leetcode.com/problems/subsets/) | Include/exclude each element with backtracking; copy the path at depth `n` | [63-subsets/](./63-subsets) |
| 67 | 79 | [Word Search](https://leetcode.com/problems/word-search/) | DFS over side-adjacent cells; start only at `word[0]`, mark the path, and undo the visit on return | [67-word-search/](./67-word-search) |
| 15 | 84 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Monotonic stack of open bars | [20-largest-rectangle-in-histogram/](./20-largest-rectangle-in-histogram) ↻↻↻ |
| 16 | 98 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) | Carry an open `(low, high)` range down the recursion | [50-validate-binary-search-tree/](./50-validate-binary-search-tree) |
| 17 | 100 | [Same Tree](https://leetcode.com/problems/same-tree/) | Compare shape and values together | [35-same-tree/](./35-same-tree) |
| 18 | 104 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Postorder: children first, max + 1 | [28-maximum-depth-of-binary-tree/](./28-maximum-depth-of-binary-tree) |
| 71 | 105 | [Construct Binary Tree from Preorder and Inorder Traversal](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | Root from preorder; inorder index gives the left-subtree count and the preorder split | [71-construct-binary-tree-from-preorder-and-inorder-traversal/](./71-construct-binary-tree-from-preorder-and-inorder-traversal) |
| 19 | 121 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Jump to each lower buy price; keep the best profit across the jump | [43-best-time-to-buy-and-sell-stock/](./43-best-time-to-buy-and-sell-stock) |
| 20 | 125 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Two pointers from both ends | [27-valid-palindrome/](./27-valid-palindrome) |
| 21 | 128 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | Set + start only at missing predecessors | [36-longest-consecutive-sequence/](./36-longest-consecutive-sequence) |
| 22 | 133 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | DFS with an old-to-new identity map; register the clone before visiting neighbors | [53-clone-graph/](./53-clone-graph) |
| 23 | 138 | [Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/) | Two passes + identity map | [13-copy-list-with-random-pointer/](./13-copy-list-with-random-pointer) ↻ |
| 24 | 139 | [Word Break](https://leetcode.com/problems/word-break/) | Dictionary-driven backtracking memoized by string index | [56-word-break/](./56-word-break) |
| 25 | 141 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Fast/slow pointers | [05-linked-list-cycle/](./05-linked-list-cycle) |
| 26 | 143 | [Reorder List](https://leetcode.com/problems/reorder-list/) | Index the nodes, then merge from both ends | [17-reorder-list/](./17-reorder-list) ↻↻ |
| 27 | 146 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | Hash map + doubly linked list, move hits to MRU | [40-lru-cache/](./40-lru-cache) |
| 28 | 150 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Stack evaluation | [03-evaluate-rpn/](./03-evaluate-rpn) |
| 29 | 153 | [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | Compare mid to the right end | [11-find-minimum-in-rotated-sorted-array/](./11-find-minimum-in-rotated-sorted-array) ↻↻↻ |
| 30 | 155 | [Min Stack](https://leetcode.com/problems/min-stack/) | Derived state + history | [01-min-stack/](./01-min-stack) ↻ |
| 31 | 167 | [Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Binary search the complement to the right | [34-two-sum-ii-input-array-is-sorted/](./34-two-sum-ii-input-array-is-sorted) |
| 57 | 198 | [House Robber](https://leetcode.com/problems/house-robber/) | Prefix DP: rob this house + best up to i-2, or skip and keep best up to i-1 | [57-house-robber/](./57-house-robber) |
| 32 | 200 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | BFS flood fill from each unvisited land cell | [39-number-of-islands/](./39-number-of-islands) |
| 33 | 206 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | In-place pointer rewiring | [06-reverse-linked-list/](./06-reverse-linked-list) |
| 34 | 207 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | Directed cycle detection with a path-local DFS and safe memoization | [47-course-schedule/](./47-course-schedule) |
| 62 | 208 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) | Hash-map children per prefix node; reuse the path on insert and require the terminal flag for search | [62-implement-trie-prefix-tree/](./62-implement-trie-prefix-tree) |
| 35 | 210 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) | Kahn's algorithm: indegrees, ready queue, and topological order | [48-course-schedule-ii/](./48-course-schedule-ii) |
| 36 | 215 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Min-heap bounded to k, evict the smallest | [38-kth-largest-element-in-an-array/](./38-kth-largest-element-in-an-array) |
| 37 | 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Sort neighbours or remember with a set | [21-contains-duplicate/](./21-contains-duplicate) |
| 38 | 226 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | DFS: swap children, then recurse | [29-invert-binary-tree/](./29-invert-binary-tree) |
| 61 | 230 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | Inorder traversal with an early exit; propagate the found signal up the recursion | [61-kth-smallest-element-in-a-bst/](./61-kth-smallest-element-in-a-bst) |
| 39 | 235 | [Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) | Follow BST ordering until the two targets split | [49-lowest-common-ancestor-of-a-binary-search-tree/](./49-lowest-common-ancestor-of-a-binary-search-tree) |
| 40 | 238 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Prefix and suffix products | [25-product-of-array-except-self/](./25-product-of-array-except-self) |
| 77 | 239 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Monotonic deque of indices: prune dominated tails, expire the front by index | [77-sliding-window-maximum/](./77-sliding-window-maximum) |
| 41 | 242 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | One signed frequency map | [23-valid-anagram/](./23-valid-anagram) |
| 42 | 253 | [Meeting Rooms II](https://neetcode.io/problems/meeting-schedule-ii) | Take the next minimum endpoint; free the room before starting at the same time | [45-meeting-rooms-ii/](./45-meeting-rooms-ii) |
| 43 | 295 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Two heaps: lower-half max-heap, upper-half min-heap | [37-find-median-from-data-stream/](./37-find-median-from-data-stream) |
| 78 | 297 | [Serialize and Deserialize Binary Tree](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) | Preorder with null markers; consume a token index and return where each subtree ends | [78-serialize-and-deserialize-binary-tree/](./78-serialize-and-deserialize-binary-tree) |
| 72 | 300 | [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | DP: best subsequence ending at each index; `tails` + `bisect_left` for `O(n log n)` | [72-longest-increasing-subsequence/](./72-longest-increasing-subsequence) |
| 44 | 322 | [Coin Change](https://leetcode.com/problems/coin-change/) | Bottom-up DP: fewest coins for every amount, reusing smaller amounts | [52-coin-change/](./52-coin-change) |
| 45 | 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Min-heap bounded to k by frequency | [24-top-k-frequent-elements/](./24-top-k-frequent-elements) ↻ |
| 46 | 380 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) | List + index map | [08-insert-delete-getrandom-o1/](./08-insert-delete-getrandom-o1) |
| 68 | 417 | [Pacific Atlantic Water Flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | Reverse DFS from both ocean borders; climb to equal-or-higher neighbors, then intersect the reachability grids | [68-pacific-atlantic-water-flow/](./68-pacific-atlantic-water-flow) |
| 47 | 424 | [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | Keep the majority, replace the rest | [32-longest-repeating-character-replacement/](./32-longest-repeating-character-replacement) |
| 69 | 435 | [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/) | Sort by start; on overlap keep the earlier finish | [69-non-overlapping-intervals/](./69-non-overlapping-intervals) |
| 48 | 543 | [Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | Postorder: height up, diameter at each node | [30-diameter-of-binary-tree/](./30-diameter-of-binary-tree) |
| 49 | 567 | [Permutation in String](https://leetcode.com/problems/permutation-in-string/) | Fixed-size anagram window | [33-permutation-in-string/](./33-permutation-in-string) |
| 58 | 572 | [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/) | Search candidate nodes; verify each with same-tree structural equality | [58-subtree-of-another-tree/](./58-subtree-of-another-tree) |
| 59 | 695 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) | DFS flood fill each unvisited land cell and count the component size | [59-max-area-of-island/](./59-max-area-of-island) |
| 50 | 704 | [Binary Search](https://leetcode.com/problems/binary-search/) | Halve the search space | [04-binary-search/](./04-binary-search) |
| 51 | 739 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Monotonic decreasing stack | [15-daily-temperatures/](./15-daily-temperatures) ↻↻ |
| 75 | 743 | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Dijkstra from `k` with a min-heap; finalize shortest arrival times and return the largest | [75-network-delay-time/](./75-network-delay-time) |
| 52 | 853 | [Car Fleet](https://leetcode.com/problems/car-fleet/) | Sort by position, compare arrival times | [19-car-fleet/](./19-car-fleet) ↻↻ |
| 53 | 875 | [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) | Binary search the answer | [26-koko-eating-bananas/](./26-koko-eating-bananas) |
| 54 | 901 | [Online Stock Span](https://leetcode.com/problems/online-stock-span/) | Stack of absorbed spans | [16-online-stock-span/](./16-online-stock-span) ↻↻ |
| 55 | 981 | [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) | Per-key sorted timestamp list + binary search for the latest timestamp at or before the query | [54-time-based-key-value-store/](./54-time-based-key-value-store) |
| 56 | 994 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Multi-source BFS; one layer per minute | [44-rotting-oranges/](./44-rotting-oranges) |

The `Id` column numbers the rows in order, so its last value is how many problems are written up so far; the `#` column is the LeetCode problem number.

`↻` in the Notes column marks a problem I want to re-solve later. `↻↻↻` marks one that needs repeated revision — more marks, more often.

Recurring mistakes that span problems are collected in the [common mistakes key](./common-mistakes.md).

## Techniques

Some mechanisms are bigger than the problem that first needed them. Those live in [`techniques/`](./techniques), worked out once and linked from the solutions that depend on them.

Seventeen notes so far. [Where the slow pointer lands](./techniques/fast-slow-pointers.md) works out the fast/slow middle loop, both middles for even lists, the `head.next` offset, and the guard inside the loop. [Splitting a linked list at the middle](./techniques/splitting-a-linked-list.md) covers the cut that turns one list into two. [Reversing instead of stacking](./techniques/reverse-instead-of-stack.md) compares the memory a stack costs with the mutation an in-place reverse costs. [Attaching the remainder after a merge](./techniques/merge-remainder.md) explains the `curr1 or curr2` line that finishes a merge. [Heap tuples](./techniques/heap-tuples.md) covers the priority, tiebreaker, payload entry that keeps a heap from comparing the payload. [Looking up the complement](./techniques/complement-lookup.md) rewrites a pair condition as a search for one exact value and stores what has been seen in a value-to-index map, check before insert. [Counting the difference](./techniques/frequency-difference.md) keeps one signed frequency map, increments over the source and decrements over the target, and reads equal multisets as an all-zero map. [Keeping only the best k](./techniques/bounded-heap.md) inverts the heap so its root is the weakest candidate kept, which is the only item a size-limited heap can afford to evict. [Searching the answer](./techniques/binary-search-on-answer.md) binary-searches a monotonic predicate over a candidate range, records the best feasible value, and covers the inclusive bounds, the check, and the cost. [Starting the best so far](./techniques/sentinel-initialization.md) explains the placeholder a tracker needs before it has seen a candidate, why that placeholder must never beat a real candidate, and how to tell whether anything was found. [Building from both ends](./techniques/prefix-suffix-products.md) runs a product forward and backward, captures it before updating, and turns "everything except this index" into a left half times a right half, with zeros handled by the empty product. [Multiplying a list](./techniques/list-aliasing.md) separates `[0] * n` from `[[0] * n] * n`, explains when a repeated reference is harmless, and shows the comprehension that gives each row its own object. [Two pointers from both ends](./techniques/two-pointers-from-both-ends.md) starts at the outside of a sequence and walks inward, showing why a reversed copy is only an addressing trick, how to skip characters that do not count, and why the loop stops before the pointers cross. [Character ranges without ord](./techniques/character-ranges.md) shows why a one-character string comparison such as `"a" <= ch <= "z"` is already a code-point range check, and when `ord` is still the right tool. [Previous smaller element](./techniques/previous-smaller-element.md) uses a monotonic increasing stack to discard candidates that can no longer be the nearest smaller value, with an amortized `O(n)` scan and a note on strict versus equal comparisons. [Recursion tree complexity](./techniques/recursion-tree-complexity.md) counts leaves for fixed branching (`b^d`, as in `2^n` subsets) and shrinking branching (`n!` permutations), separates tree work from leaf copying, and explains why `2^(log n)` is polynomial and why work per node still matters. [Greedy elimination](./techniques/greedy-elimination.md) starts from the brute-force candidate set, proves one candidate cannot be part of a better answer, then discards it, showing the dominance proof behind Container With Most Water and sorted two-sum and why a local greedy move without that proof is just a guess.

## How to add a problem

1. Pick the next number and name the directory `{n}-{slug}`.
2. Add the solution plus a `README.md` covering the key invariant, the complexity tradeoff, and what generalizes.
3. Add a row to the table above in LeetCode-number order, and renumber `Id` so the rows stay sequential from `1`.
