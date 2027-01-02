# Revision Notes

Quick observations from revision passes: the mistake, the fix, and the useful detail to remember. Full explanations stay in each problem's README.

## Techniques

- **Binary search template — inclusive bounds (`left` and `right` are both valid candidates):**
  - Initialize `left = 0`, `right = len(nums) - 1`.
  - Loop `while left <= right` — `<=` makes sure the final single element is also checked.
  - Compute `mid = (left + right) // 2`.
  - Compare `nums[mid]` with `target`:

    ```text
    nums[mid] == target  ->  found; return mid
    nums[mid] <  target  ->  target is to the right  ->  left = mid + 1
    nums[mid] >  target  ->  target is to the left   ->  right = mid - 1
    ```

  - Why the moves discard whole halves:

    ```text
    sorted array:   [ ... < target ... | mid | ... > target ... ]
                         left       mid       right

    nums[mid] < target:  discard mid and everything left   -> left = mid + 1
    nums[mid] > target:  discard mid and everything right  -> right = mid - 1
    ```

    Sortedness makes the comparison rule out `mid` plus one entire side. Using `mid ± 1` removes `mid` itself and guarantees the interval shrinks every iteration.
  - When the loop exits, `left > right` means the candidate interval is empty; return `-1`.

  See [Binary Search](./04-binary-search/).
- **Range pre-check before binary search — test the endpoints first:**
  - For a sorted range with endpoints `first` and `last`, the target can only be inside when `first <= target <= last`.
  - If `target < first` or `target > last`, the target is outside the whole range — skip the binary search and eliminate that range.

    ```text
    sorted row:  [ first  ...  ...  last ]

    target < first  ->  outside left   -> skip / eliminate row
    target > last   ->  outside right  -> skip / eliminate row
    first <= target <= last  ->  maybe inside  -> run binary search
    ```

  - In Search a 2D Matrix, a row's first and last values identify whether that row can contain the target and whether the inner binary search is worth calling:
    - Outside the row's endpoint range → eliminate the row.
    - `target == first` → immediate match, no binary search needed.
    - Otherwise inside the range → binary search within the row.

  See [Search a 2D Matrix](./07-search-a-2d-matrix/).
- **Two-level binary search on a sorted matrix:** if rows are non-decreasing and each row's first value is greater than the previous row's last, row ranges are disjoint and increasing (and the first column is sorted too). Binary search the rows using each row's endpoints, then binary search inside the single candidate row. With `m` rows and `n` columns (a row has `n` values, a column has `m`), the cost is `O(log m) + O(log n) = O(log(m · n))` because `log(m · n) = log m + log n`, with O(1) extra space. See [Search a 2D Matrix](./07-search-a-2d-matrix/).
- **Truncate toward zero:** use `int(a / b)` or `math.trunc(a / b)` when the result must round toward zero for both signs (`int(2.6) == 2`, `int(-2.6) == -2`). `//` floors (`-7 // 2 == -4`) and `math.ceil` is not truncation. See [Evaluate RPN](./03-evaluate-rpn/).
- **LIFO matching — use a stack:** when the most recently opened item must be resolved first, scan left to right and keep unmatched items on a stack. In Valid Parentheses, the last opening bracket must close first, so each closing bracket only needs to match and pop the top. See [Valid Parentheses](./02-valid-parentheses/).
- **Stack for RPN/postfix evaluation:** operands can pile up before their operator appears, and the latest two are consumed first. Push each operand; on an operator, pop `right` then `left`, compute, and push the result. A valid expression leaves one value on the stack. See [Evaluate RPN](./03-evaluate-rpn/).
- **Precompute on write, not on query:** when we own incremental accumulation, store the derived answer as data arrives so queries don't rescan history. In Min Stack, each frame stores `(value, min_so_far)`; `getMin()` reads the top snapshot and `pop()` restores the previous one. See [Min Stack](./01-min-stack/).
- **Update a running optimum from the previous best:** to get a new min/max/optimum as values arrive, compare only the new value with the previous best, not all prior values; if there is no previous best, the new value is the best. In Min Stack, save that prefix best with each frame so popping restores it. See [Min Stack](./01-min-stack/).
- **Floyd's cycle detection — relative speed closes the gap:** once both pointers are inside a cycle, `fast` gains one node on `slow` per iteration, so the forward distance from `fast` to `slow` shrinks by 1 until it reaches 0 and they meet. Without a cycle, `fast` reaches `None`. This uses O(1) extra space; when checking before moving, start `slow = head` and `fast = head.next` so they are not already equal. See [Linked List Cycle](./05-linked-list-cycle/).
- **Visited set for cycle detection:** the non-Floyd alternative walks the list and stores node references in a set; revisiting the same node means a cycle. It is O(n) time and O(n) space; store node identities, not `.val`, because duplicate values are not cycles. See [Linked List Cycle](./05-linked-list-cycle/).
- **In-place linked-list reversal (prev / curr / next):** start `prev = None`, `curr = head`; while `curr`, save `next_node = curr.next`, reverse `curr.next = prev`, then advance `prev = curr` and `curr = next_node`. `prev` starts as the old head's new successor and ends as the new head; return `prev`. O(n) time, O(1) extra space. See [Reverse Linked List](./06-reverse-linked-list/).
- **Save pointers by role before rewiring:** in linked-list problems, whenever you update a pointer, first name and save each reference you still need according to its role (`next_node = curr.next`, `prev`, etc.). Explicit variables make pointer flips easy to follow and avoid `node.next.next` chains that add cognitive load; `next_node` also avoids shadowing Python's built-in `next()`. See [Reverse Linked List](./06-reverse-linked-list/).
- **Stack-based linked-list reversal:** push every node onto a stack, then pop and relink in reverse order (commonly with a dummy node and tail pointer). It is O(n) extra space, compared with O(1) for in-place rewiring. See [Reverse Linked List](./06-reverse-linked-list/).
- **Fixed-gap two pointers for nth from end:** when a singly linked list has no backward links, keep two pointers a fixed n steps apart. Advance `fast` n nodes first, then move both together until `fast` reaches the last node. The gap never changes, so `slow` stops immediately before the target; stopping at the last node (rather than past it) preserves that predecessor. Count the initial steps and loop condition together, because different variants put `slow` on the target instead. See [Remove Nth Node From End of List](./09-remove-nth-node-from-end/).
- **Dummy node for head mutations:** removing a singly linked node requires updating its predecessor, which the head does not have. Put a dummy node before the head and start the pointers at `dummy`; then removing the head uses the same assignment (`slow.next = slow.next.next`) as removing a middle node, and returning `dummy.next` gives the new head (or `None` if the only node was removed). See [Remove Nth Node From End of List](./09-remove-nth-node-from-end/).
- **Dense array + index map for O(1) set operations:** keep a duplicate-free list of values and a dictionary that records where each value lives in that list. The dictionary gives O(1) membership checks and index lookup; the list gives O(1) indexing so a random index can pick any value uniformly. Keep the dictionary's index and the list slot in sync on every insert and remove. Costs O(n) space and average O(1) time per operation. See [Insert Delete GetRandom O(1)](./08-insert-delete-getrandom-o1/).
- **Swap-with-last deletion:** when an unordered array-backed collection must remove an element in O(1), move the last value into the removed value's slot, then pop the end. Update the moved value's stored index and delete the removed value's map entry. If the value is already last, just pop it. This avoids shifting the rest of the array or leaving a hole. See [Insert Delete GetRandom O(1)](./08-insert-delete-getrandom-o1/).
- **Random sampling from a dense list:** random helpers return a position, not an element from a set, so keep values in a dense list with no duplicates. Pick a random valid index and return the value at that position; every element then has equal probability. Python's `random.randint(a, b)` includes both endpoints, while `random.randrange(a, b)` excludes `b`. See [Insert Delete GetRandom O(1)](./08-insert-delete-getrandom-o1/).
- **Find the rotation pivot with binary search:** in a rotated sorted array of distinct values, compare `nums[mid]` with `nums[right]`. If `nums[mid] > nums[right]`, `mid` is in the upper/first part, so the minimum is to the right: set `left = mid + 1`. Otherwise `mid` is in the lower/second part and may be the minimum itself: set `right = mid`, keeping `mid`. Loop `while left < right` so the range closes to one index and cannot get stuck when `left == right`; return `left`. O(log n) time, O(1) space. See [Search in Rotated Sorted Array](./10-search-in-rotated-sorted-array/).
- **Search a rotated sorted array after finding the pivot:** the pivot is the rotation point (the minimum index) where the lower sorted half starts. It splits a rotated array into sorted halves `[0, pivot - 1]` and `[pivot, len(nums) - 1]`; if the array is unrotated, `nums[0] < nums[-1]` and the whole array is sorted. Check the target against a half's inclusive endpoints to choose which half to binary search, and return `-1` when no range matches or the search misses. Pivot search plus binary search stays O(log n) with O(1) space. See [Search in Rotated Sorted Array](./10-search-in-rotated-sorted-array/).
- **Order terminology — non-decreasing vs. strictly increasing:** *non-decreasing* allows equal neighbors (`nums[i] <= nums[i + 1]`, duplicates allowed); *strictly increasing* forbids equality (`nums[i] < nums[i + 1]`, all distinct). Similarly, *non-increasing* allows equality (`>=`) and *strictly decreasing* forbids it (`>`). Say "non-decreasing" when duplicates are permitted, as in Merge Two Sorted Lists; "sorted" alone is ambiguous. See [Merge Two Sorted Lists](./12-merge-two-sorted-lists/).
- **Defer dependencies with a two-pass build:** when creating objects that link to objects not created yet, don't chase dependencies during creation — that turns a simple pass into a recursive walk and can create duplicates. First create every object and store an identity map (`original -> copy`), then wire the cross-links in a second pass using the completed map. Copy List with Random Pointer uses this to resolve `random` in O(n) instead of chasing a chain of not-yet-created nodes. See [Copy List with Random Pointer](./13-copy-list-with-random-pointer/).
- **Backtracking template (choose → recurse → undo):** record the path when a solution is found, otherwise try each valid choice by appending it, recursing with the updated state, and popping it so sibling branches see the parent state again. A call may have multiple independent choices, so validate each choice separately rather than collapsing them into `if/else`.

  ```python
  def backtrack(state, path):
      if solution_found:
          ans.append(...)
          return

      for choice in choices:
          if valid(choice):
              path.append(choice)
              backtrack(updated_state, path)
              path.pop()
  ```

  See [Generate Parentheses](./14-generate-parentheses/).
- **Start from the smallest/trivial example, not just the given one:** shrink the input to its simplest forms before working the provided example. Smaller cases are easier to reason about and expose edge cases — for a linked list, think about one node and `None`/empty; for Generate Parentheses, try `n = 0` and `n = 1` (and `n = 2` before `n = 3`). Fixating on the given example alone can mislead and cost time. See [Generate Parentheses](./14-generate-parentheses/).
- **Generation problems imply a decision tree — draw it and derive constraints forward:** when the task is to generate all possibilities (not count or optimize) and each position offers choices, the structure is a tree. Draw it explicitly instead of holding level-wise branches in your head. Derive constraints while building the tree from the choices (e.g. "why can't we start with `)`?" → a `)` needs an earlier `(`, so track a balance state) rather than reverse-engineering constraints from finished outputs, which mixes branch structure and constraints into a jumble. See [Generate Parentheses](./14-generate-parentheses/).
- **Monotonic stack for pending "next greater/smaller" questions:** when every element is looking for its own next qualifying element, rescanning the array for each one repeats work (O(n²)). Keep unresolved candidates on a stack and let each new arrival resolve all of them it can: pop and record answers, then push the current element as a new pending question. Store `(value, index)` when comparison needs the value and the answer needs the distance; stop at the first top that does not qualify because the stack invariant guarantees entries below are even less likely to qualify. Each index is pushed once and popped at most once, so the total is O(n) time and O(n) space. See [Daily Temperatures](./15-daily-temperatures/).
- **Three-way comparison around the top/current value:** when processing a new value against a stack top or pivot, enumerate all three relations — less, equal, greater — and decide the action for each. This derives behavior and edge cases beyond the given example; examples can hide equal-value cases. In Online Stock Span, `top > price` starts a new block while `top <= price` absorbs (equality is included because the span is "less than or equal"). See [Online Stock Span](./16-online-stock-span/).
- **Monotonic stack with consolidated blocks:** when each stack entry summarizes a contiguous block as `(value, span)`, a new value that dominates the top (`top <= value`) pops and adds the block's span, then pushes the combined block. Popped blocks are never needed again because any future span reaching them must pass through the new block, which already contains their counts. Amortized O(1) per call, O(n) space. See [Online Stock Span](./16-online-stock-span/).
- **Need both ends of a singly linked list? Index the nodes in an array so two pointers can work:** the clue is needing to alternate elements from the front and back (e.g. `L0 → Ln → L1 → Ln-1`). A singly linked list only walks forward, so store the node references in an array — not their values, because you still relink the original nodes — and run `left`/`right` pointers inward. Guard the odd middle so the same node is not appended twice. Cost is O(n) time and O(n) space; mutating the input saves memory, while a pure version must duplicate nodes, which is not feasible for large inputs. See [Reorder List](./17-reorder-list/).
- **Alternatively, split at the middle, reverse the second half, then interleave — O(1) extra space:** same "need the back" clue, but instead of storing, reverse the second half so its elements are reachable from the front. Find the middle with slow/fast, keep the node before `slow`, and cut `prev.next = None` so the first half stops before the second (that node before `slow` is required to delink). Reverse with `prev = None`, `curr = slow`: save `curr.next` before rewiring `curr.next = prev`, then advance `prev = curr`, `curr = next`; when the loop ends `prev` is the new head. Merge the two halves with a dummy/tail node so the head is not a special case, interleaving one node from each and attaching the remainder with `curr1 or curr2`. On even lengths the middle node can belong to either half without changing the result. See [Reorder List](./17-reorder-list/).
- **Merging k sorted lists? Use a min-heap for the next smallest head:** the two-list merge compares two heads; with k lists the next output node is the minimum of k current heads. Scanning all k heads per output is `O(Nk)`. A min-heap turns extract-min into `O(log k)`, and after popping one list's head you only need to push that list's next node, so every node is pushed/popped once: `O(N log k)` time and `O(k)` space (one node per non-empty list in the heap). Store `(node.val, counter, node)` — the counter is a unique tiebreaker so equal values never make Python compare `ListNode` objects (`TypeError`), and the node payload lets you append it and push `node.next`. Build the output with dummy/tail. See [Merge k Sorted Lists](./18-merge-k-sorted-lists/).
- **Check nullability of every value at runtime, not just what the editor suggests:** a variable annotated `ListNode | None` — or read from `list[ListNode | None]` — can actually be `None` even if autocomplete treats it like a node. Before dereferencing, ask "can this be null here?" and guard accordingly (e.g. `if l:` before pushing a list head; `if node.next:` before reading `node.next.val`). A missing null check fails at runtime, so make checking possible values a habit while writing. See [Merge k Sorted Lists](./18-merge-k-sorted-lists/).
- **When distance and speed both vary, compare the derived arrival time:** for catch-up/convergence problems, collapse each object to the single quantity that answers "when does it get there?" In Car Fleet, a car's solo time to the target is `(target - position) / speed`; speed alone is insufficient because a faster car farther behind can arrive later than a slow car near the target. Sort by position so "ahead" and "behind" are ordered, then scan from the target backwards: the front car starts a fleet, and every car behind whose time is `<=` the fleet's time joins that fleet (equal time means arriving together). Only when time is larger does it start a new fleet. Sorting drives the `O(n log n)` cost; the scan is `O(n)`. See [Car Fleet](./19-car-fleet/).
- **Read inequalities left to right, in the same order as the roles:** when writing or checking a comparison, put the subject first and read it in that direction with role-named variables — e.g. `behind_time <= lead_time` reads "the car behind arrives no later than the lead, so it catches up." Mentally flipping the operands reverses the inequality (`behind >= lead`) and leads to the wrong branch. State the condition once in the direction that matches the domain fact. See [Car Fleet](./19-car-fleet/).
- **Sort records together when fields belong to one item:** if parallel arrays describe the same objects (e.g. `position[i]` and `speed[i]`), pair them into tuples/records before sorting so associated values travel with the sort key. Sorting one array alone silently misaligns every other field. See [Car Fleet](./19-car-fleet/).
- **Duplicate check — set for speed, sort for lower extra memory:** a set remembers values seen so far; membership is `O(1)` average, so one pass is `O(n)` expected time and `O(n)` space, exits early on the first repeat, and leaves the input untouched. Sorting instead groups duplicates next to each other, so a neighbor scan detects any repeat; total time is dominated by `O(n log n)` sort, it mutates the input, and Python's Timsort still uses temporary pointers but less extra memory than a set. Choose the set when time/no-mutation matters (usually preferred), sort when memory is tight or data is already nearly sorted; `sorted(nums)` keeps the input intact but costs `O(n)` space like the set. See [Contains Duplicate](./21-contains-duplicate/).
- **Neighbor comparisons need a boundary — start at index 1 or guard `i - 1 >= 0`:** comparing `nums[i]` with `nums[i - 1]` at `i = 0` has no previous element. Python's `nums[-1]` silently wraps to the last element: on a single-element list it compares the element with itself and returns a false duplicate. Other languages raise out-of-bounds. Use `for i in range(1, len(nums))` (cleanest), keep the `i - 1 >= 0` guard, or loop the forward form over `range(len(nums) - 1)`. See [Contains Duplicate](./21-contains-duplicate/).
- **Multiple candidates with unknown end? Keep them on a stack until an ending event resolves them:** when each element can start a range/rectangle whose right endpoint is unknown, don't discard older starts when a new one arrives — both are still open candidates. Store unresolved `(value, start)` entries on a monotonic stack. An incoming element that breaks the stack's order (shorter bar) closes every waiting start taller than it: pop them in LIFO order, compute each area with `height * (current_index - start)` (the current index is the first one outside), and let the new element inherit the earliest popped `start` so the smaller-height rectangle still covers the same span. Leftover entries drain at the end using the array length as the closing boundary. Each entry is pushed once and popped once, so this replaces an `O(n²)` scan of all ranges with `O(n)` time and `O(n)` space. See [Largest Rectangle in Histogram](./20-largest-rectangle-in-histogram/).
- **Pair sum → complement lookup, not pair enumeration:** brute force tries every pair, `O(n²)`. Rewrite the condition `x + y = target` as `x = target - y`: for the current value there is exactly one needed partner, not a range of candidates. A map from seen `value → index` answers "do we have that partner, and where?" in average `O(1)`, giving one pass `O(n)` time and `O(n)` space. The same repeated-scan removal echoes monotonic stacks, but the map is a pure search over all seen values with no ordering constraint, while a monotonic stack waits to resolve a LIFO subset of pending candidates when an incoming value matches its condition. Use a set only if existence is enough; Two Sum needs indices so the payload must be the index. See [Two Sum](./22-two-sum/).
- **Membership checks need `in` or an explicit sentinel:** check `if complement in seen`, not the truthiness of `seen.get(complement)`, because a valid stored index `0` is falsy and would be treated as missing. `defaultdict` is also dangerous here: indexing `seen[complement]` on a missing key fabricates a default entry (`0`), making an absent complement look present. Plain `dict` with `in` avoids both traps. See [Two Sum](./22-two-sum/).
- **Anagram = equal frequency counts, not equal order:** sorting both strings exposes counts by grouping equal characters, costing `O(n log n)`. Counting characters in one pass gives `O(n)` expected time with space proportional to distinct characters (`O(1)` for lowercase English, `O(k)` for Unicode). Either build one difference map (`+1` for `s`, `-1` for `t`, check every value is zero) or two frequency maps and compare them. An early `len(s) != len(t)` check is an `O(1)` fast rejection. See [Valid Anagram](./23-valid-anagram/).
- **Comparing two frequency maps — one map loop plus equal distinct-key count is enough:** if every entry in `sMap` has the same positive frequency in `tMap`, and `len(sMap) == len(tMap)`, then the key sets must be identical: `tMap` cannot hold an extra unmatched character without some `sMap` character being absent or mismatched. The check over `sMap` catches that mismatch (`tMap` is a `defaultdict`, so missing `tMap[char]` returns `0 != freq`). Example: `s = "ab"`, `t = "ap"` have the same number of distinct keys, but when you check `b` you get frequency `0` in `tMap` and return `False`; you do not need a second loop over `tMap` to look for `p`. Without the equal distinct-key check, checking only `sMap` is wrong: `s = "a"`, `t = "ab"` would return `True` and miss the extra `b`. Because all frequencies in `sMap` are positive, key count + matching counts for all `s` keys implies matching total lengths too. See [Valid Anagram](./23-valid-anagram/).
- **Reusable helper — exact frequency-map equality (`isMapEqual`):** comparing two character-count maps exactly (as in Valid Anagram and Permutation in String) needs an explicit helper; do not compare only lengths or assume matching keys.

  ```python
  def isMapEqual(m1: dict[str, int], m2: dict[str, int]) -> bool:
      if len(m1) != len(m2):
          return False

      for char, freq in m1.items():
          if m2.get(char, 0) != freq:
              return False

      return True
  ```

  - `if len(m1) != len(m2): return False` — compares the number of **distinct keys**, not total characters; maps with different key counts cannot be equal, so reject immediately. (A stale zero-count key inflates this length — delete zero entries, or this check gives a false negative.)
  - `for char, freq in m1.items():` — iterate every key/value in the first map. Once key counts are equal, checking one map is enough: if all `m1` keys match in `m2`, `m2` cannot have an extra key without some `m1` key being absent or mismatched.
  - `m2.get(char, 0)` — read the partner frequency with an explicit default of `0`; a key missing from `m2` means zero occurrences, which differs from any positive `freq` in `m1`. Using `.get` also avoids mutating a `defaultdict` by inserting a missing zero entry during a lookup.
  - `if ... != freq: return False` — return on the first mismatch; checking both maps separately is unnecessary because key sets are already forced equal.
  - `return True` — every key in `m1` matched exactly, so both maps represent the same multiset; define the helper as a method with `self` when inside a `Solution` class and call `self.isMapEqual(...)`.
  - Assumes every key present has a positive count; in sliding-window maps, delete keys whose count drops to `0` so this assumption and the length check stay valid. See [Permutation in String](./33-permutation-in-string/).
- **Question whether an optimization genuinely reduces work:** `isMapEqual` relies on the caller deleting zero-count keys, then does one length check and one pass. Making the helper self-contained by scrubbing zero entries from both maps would loop over `m1` and `m2` to delete them, then loop again to compare — three passes for something the caller can maintain in `O(1)` when a count reaches zero; checking keys on both maps separately is likewise a second pass. The hidden precondition is the trade-off: keeping the invariant where the map changes is cheaper than defensive cleanup passes, while a self-contained helper is safer if callers cannot be trusted. Count the passes and name the invariant before adding “safety” code — sometimes an extra optimization/guard only adds complexity and work. See [Permutation in String](./33-permutation-in-string/).
- **Top-k selection — a size-k heap avoids sorting everything:** when only the k largest/smallest are needed, sorting all n candidates does `O(n log n)` work to position elements that will be discarded. Maintain a heap of size k instead: push each candidate, and if size exceeds k pop the root. For "k most frequent" use a **min-heap** keyed by frequency so the root is the least frequent candidate and is the one evicted; a max-heap exposes the best candidate, not the worst. Heap operations cost `O(log k)`, giving `O(n + u log k)` total (`u` unique candidates) and `O(k)` heap space beyond the frequency map. See [Top K Frequent Elements](./24-top-k-frequent-elements/).
- **“kth largest in sorted order” vs “kth largest distinct” — read the wording before deduplicating:**
  - **Sorted order:** keep duplicates; every occurrence occupies its own position. `sorted(nums)[-k]`.
  - **Distinct:** remove duplicates first, then take the kth largest of the unique values.
  - Example `nums = [3, 3, 2, 1]`, `k = 2`:

    ```text
    sorted order:  [3, 3, 2, 1]  -> 2nd largest = 3
    distinct:      [3, 2, 1]     -> 2nd largest = 2
    ```

  - Only convert `nums` to a `set` if the problem explicitly says **distinct**; otherwise deduplicating silently changes the rank of every element after a duplicate.
  - For a size-`k` min-heap, push every element in `nums` (including duplicates); the root is the kth largest in sorted order. See [Kth Largest Element in an Array](./38-kth-largest-element-in-an-array/).
- **Heap top-k complexity — count both pushes and pops:**
  - The heap holds at most `k` elements, so each push and each pop costs `O(log k)`.
  - Every incoming element is pushed once: `O(log k)` per element.
  - When the heap exceeds size `k`, one element is popped: also `O(log k)`.
  - Across `n` elements, account for up to `n` pushes **and** up to `n` pops:

    ```text
    pushes:  O(n log k)
    pops:    O(n log k)    (upper bound: at most n removals)
    total:   O(2n log k) = O(n log k)    (drop the constant 2)
    ```

  - **Nuance — not every element is popped:** the first `k` elements enter without removal; in a top-k loop, roughly `n - k` elements are popped (for `k = 1`, `n - 1` are popped and the root remains). Worst-case complexity still uses the upper bound of up to `n` pops, so `O(n log k)` is valid.
  - With a frequency map (`O(n)` build, `u` unique elements), the total is `O(n + u log k)`.

  See [Top K Frequent Elements](./24-top-k-frequent-elements/).
- **Streaming median — maintain the middle boundary with two heaps (lower max-heap + upper min-heap):**
  - `left` (max-heap) stores the lower half; `right` (min-heap) stores the upper half.
  - Two invariants after every insertion:
    - **Ordering:** every value in `left` `<=` every value in `right` (`-left[0] <= right[0]`).
    - **Size:** `len(left) == len(right)` or `len(left) == len(right) + 1` — `left` may hold one extra element, which is the median for odd counts.

    ```text
    lower half (max-heap)          upper half (min-heap)
    [ ... small values ... ]  |  [ ... large values ... ]
                  root = largest      root = smallest
                         \                /
                          median boundary
    ```

  - **Insertion (`O(log n)`):**
    1. Push `num` into `left` (store `-num` in Python to simulate a max-heap).
    2. Pop the largest from `left` and push it into `right` — enforces the ordering boundary.
    3. If `right` is now larger, pop its smallest and push it back into `left` — restores the size balance.
  - **Median query (`O(1)`):** even count → `(max(left) + min(right)) / 2`; odd count → `max(left)`. Read only the roots.
  - **Why:** sorting again on every query costs `O(n log n)` per median; two heaps maintain only the middle boundary while the stream arrives: `O(log n)` insertion, `O(1)` query, `O(n)` space. See [Find Median from Data Stream](./37-find-median-from-data-stream/).
- **Aggregate duplicates into unique keys before top-k selection:** the heap should receive one entry per distinct candidate with its aggregate weight, not one entry per raw occurrence. Iterating the original array pushes duplicates of the same key, which can fill the k slots and crowd out other valid answers — e.g. `[1,1,1,2,2,3]` with `k=2` would push `1` three times and could return `[1,1]` instead of `[1,2]`. Build the frequency map first, then iterate its items. See [Top K Frequent Elements](./24-top-k-frequent-elements/).
- **Return the heap payload, not the heap tuple:** heap entries are tuples like `(priority, item)`. Returning the heap directly (`[x for x in heap]`) yields tuples; unpack the payload: `[item for priority, item in heap]` (or `heappop(heap)[1]`). Check the container's element shape before returning. See [Top K Frequent Elements](./24-top-k-frequent-elements/).
- **Product except self = left product × right product, with no division:** the product of everything except index `i` splits into the product of all elements before `i` times the product of all elements after `i`. Compute both sides with running products in two passes. The empty product at the boundaries is `1`, the multiplicative identity; initializing running products to `0` would zero every result. This automatically handles zeros, where division fails (`[0, 1, 2]` → `[2, 0, 0]`). Time is `O(n)`, and storing one side in the output array then folding the other side into it during the second pass uses `O(1)` extra space beyond the required output. See [Product of Array Except Self](./25-product-of-array-except-self/).
- **Capture the running aggregate before updating it:** in each sweep, write the current running product into the answer slot first (`ans[i] = product`), then multiply by `nums[i]` for the next index. Updating first includes the current element on both sides and makes every answer the full product. Before starting the reverse sweep, reset the running product to the identity `1`; it must not reuse the finished total from the forward pass. See [Product of Array Except Self](./25-product-of-array-except-self/).
- **What “monotonic” means:** a function is **monotonically increasing** (non-decreasing) if `x1 < x2` implies `f(x1) <= f(x2)`; **strictly increasing** if `f(x1) < f(x2)`. It is **monotonically decreasing** (non-increasing) if `x1 < x2` implies `f(x1) >= f(x2)`; **strictly decreasing** if `f(x1) > f(x2)`. Flat regions are allowed for the non-strict forms, and a constant function is both non-decreasing and non-increasing. Strictly increasing/decreasing is automatically monotonic. In search problems, a boolean check is monotonic when it flips direction at most once over an ordered range, e.g. `False, False, True, True`: once true, all later values stay true (or the reverse). See [Koko Eating Bananas](./26-koko-eating-bananas/).
- **Binary search on the answer — one test must send you one way:** if the problem asks for the minimum/maximum value satisfying a check that is monotonic over an ordered candidate range, binary-search the range directly instead of listing candidates. The range can be implicit (`1..max(piles)`), so `left`, `right`, and `mid` are values, not array indices; `mid` is tested with the check. If `mid` works for a minimization question, record it and search lower (faster speeds cannot improve on it); if it fails, search higher (slower values will fail too). When the check costs `O(n)` over the input, total is `O(n log range)` — the check runs each iteration, so costs multiply, not add. See [Koko Eating Bananas](./26-koko-eating-bananas/).
- **Use integer division `//` for binary-search midpoints:** `mid = (left + right) // 2` (or `left + (right - left) // 2` to avoid overflow in fixed-width languages). Single `/` produces a float candidate, which corrupts value-based searches: `best` can become non-integer, and pointer updates (`mid ± 1`) drift into fractional bounds. See [Koko Eating Bananas](./26-koko-eating-bananas/).
- **Record the candidate answer, not the predicate's measurement:** in binary search on the answer, `best` stores the candidate value being tested (e.g. speed `mid`), not the feasibility metric computed for it (e.g. total hours). `best = min(best, hours)` compares speeds against hours and records the wrong units; use `best = min(best, mid)`. See [Koko Eating Bananas](./26-koko-eating-bananas/).
- **Palindrome with skipped characters — two inward pointers, no cleaned copy:** instead of filtering into a new string and reversing it (`O(n)` space), compare the first and last relevant characters and move two pointers inward. Before each comparison, skip non-alphanumeric characters on both sides (`isalnum()` — letters and digits, not `isalpha()`), compare after `.lower()` on both sides, then move `left += 1` and `right -= 1`. This keeps `O(n)` time and `O(1)` extra space. See [Valid Palindrome](./27-valid-palindrome/).
- **Bound every pointer skip loop:** when skipping ignored characters, the pointer can run past the string end — an all-punctuation string drives `left` to `n` and `right` to `-1`. Check bounds in every inner loop (`left < n`, `right >= 0`) and guard the comparison with `left < n and right >= 0 and left < right` (or bound each skip by the opposite pointer, `while left < right and ...`, and break when `left >= right`). Missing bounds raise `IndexError` or wrap to a negative index. See [Valid Palindrome](./27-valid-palindrome/).
- **Recursive tree height — an empty subtree returns 0 because it contributes no depth:** define `depth(None) = 0`, then `depth(node) = 1 + max(depth(node.left), depth(node.right))`. The `0` is the identity for this base case: it lets a leaf compute `1 + max(0, 0) = 1`, lets a one-child node compute `1 + max(0, h) = 1 + h`, and makes `None` contribute nothing instead of being counted as a node. Returning `1` for `None` would make every depth off by one. This is postorder DFS: both children must return before the parent combines them with `+1`; count nodes, not edges, and the root needs no extra addition. Time is `O(n)` (each node visited once) and recursion stack is `O(h)`. See [Maximum Depth of Binary Tree](./28-maximum-depth-of-binary-tree/).
- **Inverting a binary tree — swap pointers at every node and recurse:** a node's mirror is made by swapping its `left` and `right` child pointers and recursively inverting both subtrees. The base case `None` returns `None` immediately and stops control before any pointer access; a leaf naturally swaps `None` with `None` and returns unchanged. Mutate the existing nodes (`root.left, root.right = root.right, root.left`), then recurse on the new children (either preorder swap-then-recurse or postorder recurse-then-swap works), and return the original `root` — the root object does not change, only its pointers. Each node is visited once: `O(n)` time, `O(h)` recursion stack. See [Invert Binary Tree](./29-invert-binary-tree/).
- **One tree DFS can both update a global answer and return a different value upward:** separate what the parent needs from what the answer needs. In Diameter of Binary Tree, each node updates the global maximum with the path that **turns** at that node (`left_depth + right_depth`), then returns only the height of its deeper side (`1 + max(left_depth, right_depth)`) so its parent can continue a single downward path. Returning a path that bends on both sides would not fit the parent's one-sided extension; forgetting the global update loses paths not passing through the root. The empty-subtree base case returns `0` (contributes nothing), and the answer for a single node is `0` edges. See [Diameter of Binary Tree](./30-diameter-of-binary-tree/).
- **Avoid shared `nonlocal` state in tree DFS — return `(state_for_parent, best_so_far)` instead:** when a recursive tree function needs both a value for the parent and an aggregate answer for the subtree, return both as a pair instead of mutating an outer variable. For diameter, each call returns `(height, best_diameter_in_subtree)`: `None → (0, 0)`; `height = 1 + max(leftHeight, rightHeight)`; `best = max(leftBest, rightBest, leftHeight + rightHeight)`. The root discards the height and takes the best. This is the general tree-DP pattern: a pure function with an explicit contract, no `nonlocal`/global, same `O(n)` time and `O(h)` space (constant small tuple allocation per call). Annotate the pair as `tuple[int, int]` rather than `[int, int]`; returning a list still works at runtime but a tuple states the fixed two-value shape. See [Diameter of Binary Tree](./30-diameter-of-binary-tree/).
- **Comparing two trees recursively — handle `None` cases in order before values:** two trees match only if both their shape and corresponding values match. Use two null guards before reading any `val`:

  ```python
  if not p and not q:          # both empty -> equal
      return True

  if not p or not q:           # only one empty -> mismatch
      return False

  return (
      p.val == q.val
      and self.isSameTree(p.left, q.left)
      and self.isSameTree(p.right, q.right)
  )
  ```

  - **Why the order matters:** the first check handles `(None, None)`. Once it falls through, both-`None` is impossible, so `not p or not q` now means **exactly one** side is `None` → structural mismatch → `False`. If the `or` check came first, two empty trees would wrongly return `False`.
  - **Guard outcomes:**

    ```text
    p        q        result
    None     None     True   (first check)
    None     node     False  (second check)
    node     None     False  (second check)
    node     node     compare values and recurse
    ```

  - **When both nodes exist:** compare `p.val == q.val` and recurse on matching positions — `left` with `left`, `right` with `right` (not swapped). `and` short-circuits: all three must hold.
  - **Compact equivalent:** `if p is None or q is None: return p is q` (both `None` → `True`, one `None` → `False`); the explicit pair shows the reasoning more clearly.
  - **Cost:** `O(n)` time over corresponding nodes, `O(h)` recursion stack.

  See [Same Tree](./35-same-tree/).
- **General three-way pair template — both / exactly one / neither (XOR guard):** when an operation involves two optional (or boolean) inputs, handle the three states in this order:

  ```python
  if is_empty(a) and is_empty(b):
      return BOTH_RESULT          # e.g. True for equality

  if is_empty(a) or is_empty(b):
      return ONE_RESULT           # exactly one empty: the both-empty case already returned

  # neither is empty: run the normal logic
  ```

  - The `or` check means “exactly one” **only because** the `and` check already returned — that is the XOR pattern. A direct XOR test is `bool(a) != bool(b)` (for `None`: `(a is None) != (b is None)`), but it still needs the both-handled case ordered before any dereference.
  - Order matters: check the both-present/both-empty state first, then the exactly-one state, and only then use `a`/`b` as real values. If the `or` check runs first, `(None, None)` is misclassified as one-sided.
  - This pattern is general, not tree-specific: optional arguments, linked-list nodes, comparing objects, empty-string checks, etc. See [Same Tree](./35-same-tree/).
- **Fixed-size sliding window for substring anagrams/permutations:** if a permutation of `s1` must appear as a **contiguous** substring of `s2`, the window size is forced to `len(s1)` because every permutation has exactly that many characters. Build the target frequency map, fill the first window, compare maps, then slide one step at a time: add `s2[right]`, remove `s2[right - window_size]`, compare exact equality. Any match returns `True`; only after every window fails return `False`. If the question instead meant scattered characters anywhere in `s2`, that is a whole-string frequency check, not a window — read "substring"/contiguous carefully. Time is `O(n · alphabet)` (`O(n)` for lowercase English with alphabet ≤ 26) and space `O(alphabet)`. See [Permutation in String](./33-permutation-in-string/).
- **Delete zero-frequency keys in sliding-window maps:** when the outgoing character's count is decremented to `0`, `del windowMap[char]` immediately. Leaving a zero-count key keeps it in the map, so a length-based map equality check fails even when every real frequency matches (for example, `{'a': 1, 'c': 0}` has length 2 while `{'a': 1}` has length 1). Use `.get(char, 0)` when reading another map so lookups don't create missing keys. See [Permutation in String](./33-permutation-in-string/).
- **Common mistake — returning early inside a search loop:** a failed window only rules out that candidate, not the remaining ones. Do not `return False` on the first mismatch; keep sliding/scanning and return `False` only after the loop exhausts all candidates. Return `True` only inside the match branch, never on a mismatch. See [Permutation in String](./33-permutation-in-string/).
- **Always advance loop control variables:** in a `while` loop, update the pointer (`right += 1`) on every path or the loop never terminates; prefer `for right in range(...)` when possible. See [Permutation in String](./33-permutation-in-string/).
- **Sorted pair-sum — squeeze from both ends in `O(n)` time and `O(1)` space:** start with the smallest value at `left = 0` and the largest at `right = n - 1`; compute their sum. If it equals `target`, return both indices. If the sum is **too large** (`> target`), moving `left` inward can only make the sum even larger (its value only increases), so the only useful move is `right -= 1` to a smaller value; in fact `numbers[right]` cannot pair with any remaining index because every remaining left value is `>= numbers[left]`, so every such sum is `>=` the current too-large sum. If the sum is **too small** (`< target`), moving `right` inward makes `right` smaller and the sum even smaller, so the only useful move is `left += 1` to a larger value; `numbers[left]` cannot pair with any remaining index because every remaining right value is `<= numbers[right]`, so every such sum is `<=` the current too-small sum. Each move permanently discards one index. Stop when `left >= right` because the same element cannot be used twice. This beats binary-searching each complement (`O(n log n)`) and the hash-map Two Sum (`O(n)` time but `O(n)` space, violating the constant-space requirement). See [Two Sum II](./34-two-sum-ii-input-array-is-sorted/).
- **Variable-size sliding window for the longest valid substring:**
  - Expand with `right`: add `s[right]` to the window counts.
  - While the window breaks the constraint, shrink from `left` (decrement/remove outgoing character).
  - Once valid, record length `right - left + 1` (both ends inclusive), then advance `right`.
  - For “no repeating characters”: the window was valid before the add, so **only `s[right]` can become duplicated**; check just its count and shrink until it returns to `1`.
  - Time `O(n)`: `right` advances at most `n` times and `left` moves forward only, at most `n` times total (each character enters once, leaves at most once). Space `O(k)` for window frequency map (`k` distinct characters; effectively `O(1)` for fixed alphabet).

  See [Longest Substring Without Repeating Characters](./31-longest-substring-without-repeating-characters/).
- **Why nested loops are not automatically `O(n²)` — check whether the inner loop resets:**
  - True quadratic loop: inner loop restarts for every outer iteration:

    ```python
    for i in range(n):
        for j in range(n):   # n steps for each of n outer steps -> n * n = O(n²)
            ...
    ```

  - Sliding window: the inner `while` does **not** restart from `0` for each `right`; `left` only moves forward and never resets. Across all outer iterations the inner loop runs at most `n` times total.
  - Total work = `n` outer steps + at most `n` inner steps = `O(n)`. Count each pointer's **total movement over the whole run**, not its maximum per outer iteration.
- **Sliding window with a replacement budget — valid iff `window_size - mostFreq <= k`:**
  - For a window of length `L`, keeping the most frequent character (count `f`) and replacing every other character costs `L - f` replacements.
  - The **most frequent character is the cheapest target**: any less frequent target requires more replacements. Feasible means `L - mostFreq <= k` — equality is allowed because the budget is “at most `k`”.
  - Expand `right`, add its count, and update `mostFreq = max(mostFreq, freqMap[s[right]])`. While `window_size - mostFreq > k`, decrement `freqMap[s[left]]` and advance `left`. Track the longest feasible window.
  - **Why `mostFreq` is not lowered during shrinking:** removing characters only decreases counts, so it cannot create a new larger maximum. `mostFreq` is a **historical maximum**, not necessarily the current window’s exact max. Stale high values are safe for maximizing length: a window that slips through using stale `mostFreq` cannot be longer than an earlier valid window already achieved. (If exact validation of every window is required, recompute `max(freqMap.values())` — 26 keys for uppercase English is still `O(26n) = O(n)`, just an extra constant factor.)
  - Each character enters once and leaves at most once: `O(n)` time and `O(alphabet)` space (effectively `O(1)` for uppercase letters). See [Longest Repeating Character Replacement](./32-longest-repeating-character-replacement/).
- **BFS level-order traversal — snapshot the queue size before adding children:**
  - Use a `collections.deque`: `popleft()` removes from the front in `O(1)`; `append()` adds children to the back. (A Python `list.pop(0)` is `O(n)`.)
  - At the start of each level, record `level_size = len(queue)` **before** pushing any children. Process exactly that many nodes for the current level; newly appended children belong to the next level.
  - For each popped node: record `node.val` (not the node object), then append `node.left` / `node.right` only when they exist. After the loop, append the level list to the answer.
  - Guard `root is None` with `return []`.
  - Why snapshot: children join the same queue immediately; reading `len(queue)` dynamically inside the loop would mix levels. Time `O(n)` (each node enqueued/dequeued once); queue space `O(w)` where `w` is maximum tree width (worst case `O(n)`, small for skewed trees).

  See [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/).
- **Grid connected components / flood fill — scan, count a component once, mark all its cells:**
  - Treat each `"1"` as a node; edges connect horizontally/vertically adjacent land cells only (four directions; diagonals do not connect). An island is one connected component.
  - Outer pass: scan every cell; when an unvisited `"1"` is found, increment the island count and start DFS/BFS from it.
  - Flood fill: explore the four neighbors; check bounds **before** indexing (`0 <= nr < rows and 0 <= nc < cols`), check the cell equals `"1"` (grid values are strings), and skip already-visited cells.
  - **Mark visited when discovered**, before the recursive call/enqueue — not when finished. This prevents cycles/duplicate visits and stops the same island being counted again.
  - Never increment the count inside the flood fill; the outer scan starts it exactly once per component.
  - Complexity is `O(rows * cols)`: every cell is scanned once and each land cell's four neighbors are checked once because visited blocks repeats. Space `O(rows * cols)` for the visited set plus recursion/queue; mutating the grid (`"1" → "0"`) avoids the set but destroys input. Empty grid must return before `grid[0]`. See [Number of Islands](./39-number-of-islands/).
- **Max profit with one buy/sell — track running minimum buy and best profit separately:**
  - Brute force tries every buy with every later sell: `O(n²)`.
  - One-pass: initialize `buy = prices[0]`, `profit = 0`; for each later price `p`:
    1. Compute `p - buy` using the cheapest earlier day found so far, and update `profit = max(profit, p - buy)`.
    2. If `p < buy`, set `buy = p` for **future** days.
  - Why: for any selling day, the cheapest earlier buy maximizes its profit; a new lower price dominates older buys for all future sales. Keep `profit` separate — a cheaper buy does not erase an earlier profitable trade (e.g. `[2, 6, 1]` still returns `4`).
  - Compute profit **before** updating `buy` so the buy day is before the sell day. `profit` starts at `0` (not `-inf`) because losing trades are simply ignored; if prices only fall, answer is `0`. `O(n)` time, `O(1)` space. See [Best Time to Buy and Sell Stock](./43-best-time-to-buy-and-sell-stock/).
- **LRU cache — hash map + doubly linked list for `O(1)` get/put:**
  - **Hash map** `key -> Node`: finds/updates any entry in average `O(1)`.
  - **Doubly linked list** stores recency order; each node holds `key`, `value`, `next`, `prev`. Doubly linked is mandatory: removing a known node needs its predecessor in `O(1)`; singly linked would walk from head (`O(n)`), and an array/array-list shifts elements on removal (`O(n)`).
  - **Sentinels** `lru` (head) and `mru` (tail): `lru <-> least recent <-> ... <-> most recent <-> mru`. Real LRU = `lru.next`; MRU insertion point = `mru.prev`; sentinels avoid empty-list branches and are **not** in the map.
  - **Operations:** `get` hit → remove node, append at MRU end, return value; miss → `-1`. `put` existing key → remove, update value, append MRU. `put` new key → add node to map, append MRU; if `len(map) > capacity`, evict `lru.next` and delete its key from map (node stores key for this).
  - **Pointer surgery:** name the surroundings first (`nextNode`, `prev`) then rewire both directions; remove before append when moving an existing node (otherwise if already MRU, `mru.prev` is the node itself and it can self-link).
  - Average `O(1)` per `get`/`put`; space `O(capacity)`. See [LRU Cache](./40-lru-cache/).
- **When every element must be compared with every other, check whether sorting makes conflicts adjacent.**

  If checking one element requires scanning all other elements, that is `O(n²)` comparisons. Sorting by the relevant key can place every possible partner next to the current element, turning the work into one forward scan: `O(n log n)` sort plus `O(n)` scan.

  **Merge Intervals:** sort by start so overlapping intervals become contiguous; one forward scan merges each group. Without sorting, each interval must be checked against intervals both before and after it.

  **Car Fleet:** sort by position, then scan from the target side and compare only with the fleet ahead. Unsorted, each car would have to be compared with every other car.

  **Caveat:** sorting mutates the input and can lose original indices. Skip sorting if original order/identity matters. Samples may look sorted while other test cases are not, so sort unless the input is guaranteed sorted.

- **Scan-ahead pattern — consume consecutive matching elements into one group.**

  Sort first so every element that can join the current group is contiguous. Let `i` be the start of the current group and `k = i + 1` the scanner.

  While `k < n` and the next element still satisfies the merge condition, absorb it into the group, update the group's state, and increment `k`.

  When the condition fails, no later sorted element can match either. Append the group and jump `i = k` (not `i += 1`, or the next group starts inside an already-merged interval).

  **In Merge Intervals:** sorted starts make `merged[0] <= intervals[k][0]` automatic, so only `intervals[k][0] <= merged[1]` needs checking. Extend the end with `max(merged[1], intervals[k][1])`. Use `while`, not `if`, because extending the end can pull in more intervals. Common mistake: merging with `intervals[i][1]` of the fixed starting interval instead of `intervals[k][1]` of the interval being absorbed.

  See [Merge Intervals](./41-merge-intervals/).
- **Sliding window needs a monotonic objective; negative values break it for maximum subarray.**

  With positive values, expanding a window can only keep or increase the sum and shrinking can only keep or decrease it, but with negative values expanding can lower the sum and removing a negative prefix can raise it. Example: `[-2, 1, -3]` sums to `-4`, while removing `-2` leaves `-2`, which is larger. There is no simple "window is too big/invalid" test. (If all values were positive, the maximum subarray would simply be the whole array anyway.)

  The right model is Kadane's DP: for each index decide whether to extend the previous best suffix or start fresh at the current value.

- **Kadane's extend-or-restart rule.**

  Let `total` be the best sum of a subarray ending just before the current index. At `nums[k]`, the two options are `total + nums[k]` (extend) or `nums[k]` (start fresh). Extend when `total + nums[k] > nums[k]`, which simplifies to `total > 0`; otherwise restart.

  Update the global answer for the initial element and after **every** extension, because the maximum can occur mid-run before a later negative lowers the sum. Use `float("-inf")` as the initial answer, never `0`, because an all-negative array must return its least-negative element. `O(n)` time and `O(1)` extra space. See [Maximum Subarray](./46-maximum-subarray/).
- **Greedy interval scheduling (minimum removals): sort by start, keep the last interval `prev`, and on overlap keep whichever ends earlier.**

  Sorting by start turns all-pairs conflict checking (`O(n²)`) into `O(n log n)` sorting plus a single `O(n)` pass. Because sorted starts only move forward, the new interval can conflict only with the last kept interval `prev`; earlier kept intervals already end before `prev` starts.

  Overlap condition is strict: `curr[0] < prev[1]`. If equal, the intervals only touch at an endpoint, and this problem treats touching intervals as non-overlapping.

  On every overlap, one interval must be removed, so increment `counter`. To choose which to drop, keep the one ending **earlier**: it blocks less of the future and leaves more room for later intervals. If `curr[1] < prev[1]`, the current interval ends earlier, so replace `prev = curr`; otherwise keep `prev` unchanged.

  When there is no overlap (`curr[0] >= prev[1]`), keep both and advance `prev = curr` for the next comparison.

  A kept `prev` can still overlap a later interval; that is why the loop must keep comparing and replace `prev` whenever a later interval ends even earlier. Time `O(n log n)` (sort dominates), extra space `O(1)`. See [Non-overlapping Intervals](./69-non-overlapping-intervals/).
- **Sweep line — turn interval endpoints into events and scan them in time order.**

  **When to suspect it:** intervals or time ranges given in arbitrary order, a state (active count, overlap, resource usage) that changes only at starts/ends, and a question about a peak or minimum resources (meeting rooms, platforms, concurrent connections). The input is not a contiguous array window, so sliding window does not apply; what matters is the chronological trend of the state across the timeline.

  **Build the event list:** each interval contributes two events: `(start, +1)` and `(end, -1)`. Sort by time. For ties, process **end before start** (here `-1` sorts before `+1` using `key=lambda x: (x[0], x[1])`), because ending and starting at the same instant do not conflict. Scan events with a running `active` counter and update `peak = max(peak, active)`.

  **Why “minimum rooms” is the peak:** if `k` meetings overlap at an instant, at least `k` rooms are required; reusing rooms whenever an end frees one achieves exactly that peak. So minimum rooms = maximum number of simultaneously active meetings. `O(n log n)` time (sort `2n` events), `O(n)` space. See [Meeting Rooms II](./45-meeting-rooms-ii/).
- **Reusable interval insight: sorting by start time creates chronological order.**

  Sorting intervals by start makes overlap detection local instead of global. Once ordered chronologically, every interval that can overlap, merge, or conflict with the current one is adjacent or nearby rather than scattered anywhere in the input. Comparing the current interval against all others costs `O(n²)`; after an `O(n log n)` sort, a single forward scan comparing with the previous/current interval is enough.

  **Why start time is the useful key:** the overlap decision depends on the next interval’s start relative to the current end. If the next start is greater than the current end, no later interval can overlap either, because all later starts are even larger. That one-way boundary is what lets you stop, close a group, or jump ahead safely.

  **Same insight across interval problems:**

  **Merge Intervals:** sort by start; overlapping intervals become contiguous, so extend the current merged interval while the next start is at most its end.

  **Non-overlapping Intervals:** sort by start; compare each interval only with the last kept interval and keep whichever ends earlier on overlap.

  **Meeting Rooms II:** sort all start/end endpoints chronologically (ends before starts on a tie) and track the peak active count with a running counter.

  Always sort unless the input is explicitly guaranteed sorted; sample examples can look pre-sorted while other test cases are not.
- **Prerequisite graph cycle detection: DFS with a path-local visiting set.**

  Represent prerequisites as a directed graph: an edge from a course to each prerequisite it depends on. All courses can be finished exactly when the graph has no directed cycle (it is a DAG, so a topological order exists).

  During DFS, `visited` must mean **nodes on the current recursion path**, not all nodes ever seen. Add the course before exploring dependencies and remove it after returning, on both success and failure. If DFS reaches a course already in the path set, that is a back edge and therefore a cycle, so that branch returns `False`.

  A single global visited set would falsely report a cycle for a diamond such as `0` needing `1` and `2`, while both `1` and `2` need the shared prerequisite `3`: the second branch reaches `3` again, but `3` is not on the current path anymore.

  If a course has no dependencies, the loop body does nothing and it is finishable. If any dependency returns `False`, stop exploring that course and propagate `False`.
- **Memoize proven-safe DFS results — otherwise repeated subgraphs cause TLE.**

  With only the path-local set, the same acyclic dependency chain can be explored again from many different starting courses; that can blow up from `O(V + E)` to far more work on graphs with many shared prerequisites.

  Once a dependency is fully explored and proven safe, cache it: either keep a separate `done`/`safe` set, or as in this solution clear its adjacency list (`courseToPreReq[dependency] = []`) so later calls return `True` immediately without walking its dependencies again. Only cache after success; an in-progress or failed node is not safe yet.

  Building an adjacency map (`defaultdict(list)` mapping each course to its prerequisite list) also makes dependency lookup `O(1)` instead of scanning the original 2D prerequisite array each time. Standard alternatives are three-color DFS (unvisited, visiting, done) or Kahn's topological sort with indegrees, which avoids recursion depth issues. With memoization, time is `O(V + E)` and space is `O(V + E)`. See [Course Schedule](./47-course-schedule/).
- **Topological ordering with DFS: three states and postorder append.**

  Track two sets: `visiting` = nodes on the current recursion path; `visited` = nodes fully processed and proven safe. If DFS reaches a node in `visiting`, there is a back edge and therefore a cycle. If it reaches a node in `visited`, that node is already resolved: skip it and do not append it again.

  Be careful with the boolean’s meaning. In the Course Schedule II code, `dfs` returns `hasCycle`: `True` means a cycle was found, `False` means no cycle on that branch. Hitting `visited` returns `False` (no cycle here), so the parent continues checking its other prerequisites; it only breaks on `True`. Hitting `visiting` returns `True` (cycle detected).

  Add a course to `visiting` before exploring its prerequisites, and remove it when backtracking. If any prerequisite returns `True`, break and propagate `True` without marking the course safe. Otherwise mark it in `visited` and append it to the answer **after** all prerequisites have been processed (postorder). Since prerequisites are appended before the course that depends on them, the answer is in valid topological order. If any outer-loop DFS finds a cycle, return `[]`; otherwise return the collected order. Time and space are `O(V + E)`. Kahn’s indegree-queue algorithm is an iterative alternative. See [Course Schedule II](./48-course-schedule-ii/).
- **Time-based key/value store — append-only per-key time series plus predecessor binary search.**

  A key can have many values over time, so the map goes from `key` to a list of `(value, timestamp)` pairs. Timestamps are strictly increasing for `set`, so appending each new pair keeps every key's list sorted by timestamp automatically; `set` is `O(1)`. There is no sort step, and if timestamps were not guaranteed increasing, binary search would be invalid.

  `get(key, timestamp)` wants the value with the **largest timestamp that is `<=` the query**, which is a predecessor / floor query: the rightmost valid entry in the sorted list, not just any valid entry.

  Binary search with a candidate variable: let `mid = (left + right) // 2`. If the midpoint timestamp equals the query, return its value immediately. If it is smaller than the query, it is a valid candidate, so record `ans = value` and search right (`left = mid + 1`) for an even later valid timestamp. If it is larger than the query, the midpoint and everything to its right are too new, so search left (`right = mid - 1`). When the pointers cross, return the last recorded candidate; an empty string means no timestamp was `<=` the query (or the key is absent). `get` is `O(log m)` where `m` is the number of entries for that key; total space is `O(total writes)`. See [Time Based Key-Value Store](./54-time-based-key-value-store/).

## LeetCode 20: Valid Parentheses

Problem: [Valid Parentheses](./02-valid-parentheses/)

```python
elif stack[-1] != close_to_open[char]:
    return False
else:
    stack.pop()  # omitted in my attempt
```

- **Mistake:** Forgot `stack.pop()` in the matching branch. Matched openings stayed on the stack, so even `"()"` returned `False`.
- **Cause:** The plan mentioned popping, but the code only checked the top match. Under time pressure I skipped the small dry run that would have caught it.
- **Fix:** Pop on every match. Recheck the four outcomes: `"()"` pops cleanly, `")"` fails on an empty stack, `"([)]"` fails on a top mismatch, and `"("` fails on a leftover stack.
- **Good insight — `dict.values()`:** `open_brackets = close_to_open.values()` returns a live `dict_values` view — not a list/array and not the dictionary itself. `char in open_brackets` checks values without building a list; `char in close_to_open` checks keys. The view supports iteration and `in`, is not indexable, and its membership scans values; for a small three-entry map that is fine, but use a `set` or reverse map for large or hot lookups.
- **Check next time:** Trace `"()"` and one nested valid case before finishing, and confirm every branch performs its state change.

## LeetCode 155: Min Stack

Problem: [Min Stack](./01-min-stack/)

```python
minimum = value if not self.stack else min(self.stack[-1][1], value)
self.stack.append((value, minimum))
```

- **Good insight — snapshot the minimum:** each frame stores `(value, min_so_far)`, computed from the new value and the previous top's minimum. `getMin()` reads the top frame's snapshot; `pop()` reveals the previous snapshot, so every operation stays O(1).
- **Python detail — empty list operations:** `[].pop()` raises `IndexError: pop from empty list`, and `[][-1]` raises `IndexError: list index out of range`. LeetCode guarantees `pop`, `top`, and `getMin` are called on a non-empty stack, so this solution needs no empty guards; just know the failure mode if adding them.

## LeetCode 150: Evaluate Reverse Polish Notation

Problem: [Evaluate Reverse Polish Notation](./03-evaluate-rpn/)

```python
for token in tokens:                 # iterate input, not stack
    ...
    right = stack.pop()              # first pop is the right operand
    left = stack.pop()
    stack.append(int(left / right))  # truncate toward zero
```

- **Mistake:** Looped over `stack` instead of `tokens` — a plan-to-code slip under speed, not a misunderstanding of RPN. The stack starts empty and is the workspace, not the input.
- **Fix:** Iterate `tokens` directly; pop `right` then `left` (the first pop is the right operand).
- **Good insight — `set` from a list:** `set(['+', '/', '-', '*'])` works: `set()` accepts any iterable, so no repeated `add` calls are needed. The set literal `{'+', '/', '-', '*'}` is shorter and avoids the temporary list; membership is average O(1).
- **Good insight — division truncates toward zero:** `int(left / right)` truncates (`int(2.6) == 2`, `int(-2.6) == -2`), while `//` floors (`-7 // 2 == -4`). `math.ceil` is not truncation (`ceil(2.6) == 3`, `ceil(-2.6) == -2`), and `ceil(int(x))` is redundant. Use `int(left / right)` or `math.trunc(left / right)`.
- **Check next time:** Trace the first token, test a negative division, and test a non-commutative expression like `["5", "3", "-"]`.

## LeetCode 704: Binary Search

Problem: [Binary Search](./04-binary-search/)

```python
while left <= right:          # inclusive range: check the last candidate
    mid = (left + right) // 2
    ...
    left = mid + 1            # skip tested mid; else right = mid - 1
```

- **Good insight — sortedness buys halving:** sorted `nums` plus O(log n) means compare `nums[mid]` and discard one side. Return the **index**, not the value, or `-1` after the loop if absent.
- **Loop condition matches the interval:** `right = len(nums) - 1` makes `[left, right]` inclusive, so use `left <= right`; a single remaining element still gets checked.
- **Exclude the checked midpoint:** `left = mid + 1` and `right = mid - 1` skip the tested `mid` and keep the range shrinking; keeping `mid` is only for variants that require it.
- **Python syntax:** I reached for `else if`; Python uses `elif`.
- **Check next time:** Trace `[5]` with target `5` and `3`, and test targets at the first and last indices.

## LeetCode 141: Linked List Cycle

Problem: [Linked List Cycle](./05-linked-list-cycle/)

```python
slow = head
fast = slow.next          # distinct: equality is checked before moving
while fast:
    if slow == fast:
        return True       # mistakenly returned False here
    slow = slow.next
    fast = fast.next.next if fast.next else None
```

- **Mistake:** Returned `False` in the `slow == fast` branch — a truthy-branch slip, not a pointer-logic error. Fix: return `True` when they meet; return `False` only when the loop ends.
- **Start on different nodes:** because this variant checks equality at the top before moving, starting both at `head` would falsely flag every non-empty list; use `fast = slow.next` (or check after moving).
- **Why they meet in a cycle:** once both enter the cycle, `fast` gains one node per iteration; the forward gap from `fast` to `slow` shrinks by 1 each step until 0. Without a cycle, `fast` reaches `None` and the loop exits.
- **Safe two-step:** `while fast` ensures `fast` exists; `fast.next.next if fast.next else None` guards the last node and also serves as the no-cycle exit.
- **Alternative — visited set:** store node references in a set; a repeat means a cycle. O(n) time/O(n) space; values can repeat in an acyclic list, so never track `.val`.
- **Check next time:** Test empty, single node without a cycle, single-node self-loop, `[1,2]` cycle, and duplicate values without a cycle; verify the meeting branch returns `True`.

## LeetCode 206: Reverse Linked List

Problem: [Reverse Linked List](./06-reverse-linked-list/)

```python
prev = None
curr = head
while curr:
    next_node = curr.next   # save before breaking the link
    curr.next = prev
    prev = curr
    curr = next_node
return prev                 # new head
```

- **In-place idea:** reverse one arrow at a time. `prev` is the head of the already-reversed prefix (the next target for `curr.next`), `curr` is the node being processed; after the loop `prev` points at the old tail, the new head, and `curr` is `None`.
- **Why `prev = None`:** the original head becomes the new tail, so its `next` becomes `None`; `prev` starts as that missing successor.
- **Micro technique — save pointers by role:** Name and save each reference before rewiring (`next_node = curr.next`, `prev`). Explicit variables make the pointer flips easy to follow and avoid cognitive load from `node.next.next` chains; here `next_node` must be saved before `curr.next = prev` or the unprocessed suffix is lost (`next_node` also avoids shadowing Python's `next`).
- **Alternative — stack reversal:** push every node, then pop and relink (typically with a dummy node and tail pointer); O(n) extra space versus O(1) for in-place rewiring.
- **Check next time:** Return `prev` (not `head` or `curr`); test empty, single node, two nodes, and confirm the old head's `next` is `None`.

## LeetCode 74: Search a 2D Matrix

Problem: [Search a 2D Matrix](./07-search-a-2d-matrix/)

```python
top = 0
bottom = len(matrix) - 1   # last index, not the row count
cols = len(matrix[0])

while top <= bottom:       # inclusive: still check one remaining row
    mid = (top + bottom) // 2
    row = matrix[mid]
    if row[0] == target:
        return True
    if row[0] <= target <= row[-1] and self.binarySearch(row, target, 0, cols - 1):
        return True
    if row[0] < target:
        top = mid + 1       # target can only be in later rows
    else:
        bottom = mid - 1    # target can only be in earlier rows
return False
```

- **Mistake — count vs. zero-based index:** set `bottom = len(matrix)` instead of `len(matrix) - 1`, treating the row count as the last row index and risking a probe past the final row. Fix: initialize both outer `bottom` and inner `right` to `len - 1`. **Check next time:** test a single-row matrix and a target beyond the last row.
- **Observation — dimensions:** with `m = len(matrix)` rows and `n = len(matrix[0])` columns, a row has `n` values, a column has `m` values, and there are `m · n` cells.
- **Why rows are binary-searchable:** rows are sorted **non-decreasing** (equal or increasing; duplicates allowed, not strictly increasing), and each row's first value is greater than the previous row's last, so row ranges are disjoint and increasing and the first column is sorted. Binary search the rows first, then the selected row.
- **Range pre-check:** at `mid`, compare the target with `row[0]` and `row[-1]`: `row[0] == target` is an immediate hit; `row[0] <= target <= row[-1]` makes this the only candidate row, so only then run the inner binary search (a miss there is conclusive because row ranges are disjoint); `target < row[0]` sets `bottom = mid - 1`, and `target > row[-1]` sets `top = mid + 1`. Endpoints are inclusive.
- **Inclusive loops:** use `top <= bottom` and `left <= right`; when only one row, column, or cell remains, the interval still contains a candidate and must be checked.
- **Complexity:** O(log m) outer + O(log n) inner = O(log(m · n)) using `log(m · n) = log m + log n`; O(1) extra space.

## LeetCode 33: Search in Rotated Sorted Array

Problem: [Search in Rotated Sorted Array](./10-search-in-rotated-sorted-array/)

```python
# WRONG pivot search: right = mid - 1 skips mid, which may be the minimum
while left <= right:
    mid = (left + right) // 2
    if nums[mid] > nums[right]:
        left = mid + 1
    else:
        right = mid - 1

# RIGHT pivot search: stop at left == right; keep mid when it may be the minimum
left, right = 0, len(nums) - 1
while left < right:                  # not <=: stop when pointers meet
    mid = (left + right) // 2
    if nums[mid] > nums[right]:
        left = mid + 1               # mid is in the upper half; minimum is right
    else:
        right = mid                  # keep mid: it may be the minimum
pivot = left                         # start of the lower sorted half
...
# rotated: search [pivot, n - 1] if nums[pivot] <= target <= nums[-1],
# otherwise search [0, pivot - 1]; return -1 fallback
```

```python
# WRONG search branches: unrotated target outside range falls through and returns None
if nums[0] < nums[-1]:
    if nums[0] <= target <= nums[-1]:
        return self.binarySearch(nums, target, 0, len(nums) - 1)
else:
    if nums[pivot] <= target <= nums[-1]:
        return self.binarySearch(nums, target, pivot, len(nums) - 1)
    else:
        return self.binarySearch(nums, target, 0, pivot - 1)

# RIGHT search branches: fallback covers every path not returned above
if nums[0] < nums[-1]:
    if nums[0] <= target <= nums[-1]:
        return self.binarySearch(nums, target, 0, len(nums) - 1)
else:
    if nums[pivot] <= target <= nums[-1]:
        return self.binarySearch(nums, target, pivot, len(nums) - 1)
    else:
        return self.binarySearch(nums, target, 0, pivot - 1)
return -1
```

- **Mistake — wrong loop bound and skipping `mid`:** first used `while left <= right` with `right = mid - 1`, which discards `mid` even though it may be the minimum; keeping `right = mid` with `left <= right` instead never ends when `left == right` because `mid == right` and `right` stops moving. Fix: use `while left < right`, keep `mid` on the lower-half branch, skip it on the upper-half branch, and return `left` when the pointers meet.
- **Wrong-code trace:** on `[4, 5, 0, 1, 2]`, the wrong loop lands on `mid = 2` (value `0`), takes `else` because `0 <= nums[4]`, sets `right = 1`, and discards the minimum; it returns index `0` (value `4`) instead of index `2` (value `0`).
- **Why each branch moves that way:** if `nums[mid] > nums[right]`, `mid` sits in the upper/first half and `nums[right]` is already smaller, so the minimum is strictly to the right and `left = mid + 1` is safe. Otherwise `mid` is in the lower/second half, so the minimum is at `mid` or to its left; `right = mid` preserves the candidate.
- **Detect whether rotation happened:** in an ascending distinct array, `nums[0] < nums[-1]` means it is unrotated, so the whole array is sorted. A rotated array has a smaller value moved to the end, so `nums[0] > nums[-1]`; use the pivot to distinguish the two sorted halves.
- **Search the relevant sorted half:** `pivot = findPivot(nums)` is the index where the lower/second sorted half starts. If `nums[pivot] <= target <= nums[-1]`, binary search `[pivot, len(nums) - 1]`; otherwise binary search the upper half `[0, pivot - 1]`. Range checks choose the half without guessing, and binary search returns `-1` if the target is absent.
- **Nested if trap and fallback:** in the wrong search block above, the unrotated branch has no return for a target outside `nums[0] <= target <= nums[-1]`, so it falls through and implicitly returns `None`. Combining the conditions with `and` avoids the nested branch, but the range check then skips binary search, so keep an explicit final `return -1` (or a return on every branch) to satisfy the `int` return contract.
- **Complexity and checks:** O(log n) for pivot search plus O(log n) for the half search, O(1) extra space. Test targets in each half, missing targets, unrotated arrays (target inside and outside range), and single-element arrays; trace the pivot loop at `left == right` to confirm termination.

## LeetCode 380: Insert Delete GetRandom O(1)

Problem: [Insert Delete GetRandom O(1)](./08-insert-delete-getrandom-o1/)

```python
self.list.append(val)
self.map[val] = len(self.list) - 1      # insert: remember where the value lives

# remove non-last: pop last, fill the hole, update moved index, delete key
last_val = self.list.pop()
idx = self.map[val]
self.list[idx] = last_val
self.map[last_val] = idx
del self.map[val]
```

- **Good insight — two structures for two jobs:** the map gives O(1) membership and index lookup; the list gives O(1) index-based random sampling. Keep each map index pointing at the matching list slot and keep both lengths equal. Because the list is dense and duplicate-free, a uniform random index gives every value equal probability.
- **Swap-with-last removal:** if `idx == len(self.list) - 1`, simply pop and `del self.map[val]`. Otherwise pop the last value, write it into the removed value's index, update `self.map[last_val] = idx`, then delete the removed key. This avoids O(n) shifting and wasted holes; set order does not matter.
- **Map consistency:** after moving `last_val`, its old index is stale—update its map entry. Also delete the removed value's key, or future `insert`/`remove` calls report the wrong result.
- **Python detail — `random.randint` is inclusive:** import `random` (not `math`); `random.randint(0, len(self.list) - 1)` includes both endpoints and picks uniformly from valid indices. `random.randrange(0, len(self.list))` is the equivalent half-open call. `getRandom` is guaranteed to be called when the set is non-empty.
- **Complexity and checks:** average O(1) per operation, O(n) space. Test removing a middle element, the last element, and the only element; verify the moved value's map entry and both return-value paths (`False` for duplicate insert or missing removal).

## LeetCode 19: Remove Nth Node From End of List

Problem: [Remove Nth Node From End of List](./09-remove-nth-node-from-end/)

```python
dummy = ListNode(0)
dummy.next = head
slow = fast = dummy          # start at dummy, not head
for _ in range(n):
    fast = fast.next
while fast and fast.next:    # stop when fast is last; slow stays before target
    slow = slow.next
    fast = fast.next
slow.next = slow.next.next if slow.next else None
return dummy.next
```

- **Mistake — wrong starting node:** Initially wrote `slow = fast = head` (left commented in the code), contradicting the planned variant. With the dummy predecessor variant, starting at `head` shifts the gap when `n == list length`, so head removal (and the one-node list) fails. Fix: start both at `dummy`. **Check next time:** match pointer start to the variant; test removing the head and the only node.
- **Deletion needs the predecessor:** a singly linked node is removed by changing the node before it, so `slow` must stop one node before the target. `slow.next = slow.next.next` skips the target; the `if slow.next else None` guard is defensive for a missing successor.
- **Dummy node:** `dummy.next = head` gives the head a predecessor, so removing the head, the last node, or the only node uses the same code. Discard dummy at the end by returning `dummy.next`.
- **Off-by-one and stop condition:** advance `fast` n nodes from `dummy`, then move both until `fast` is the last node (`fast.next is None`). The gap stays n, so `slow` is the predecessor. When `n == length`, the initial advance lands `fast` on the last node and `slow` stays at `dummy`; `while fast and fast.next` stops there and guards against reading `.next` on `None`. Going past the last node would move `slow` onto the target.
- **Complexity and checks:** O(L) time (n advance steps plus at most L - n pair steps), O(1) extra space. Test middle, last (`n = 1`), head (`n = length`), and single-node cases; confirm `slow` is before the target and `dummy.next` is returned.

## LeetCode 153: Find Minimum in Rotated Sorted Array

Problem: [Find Minimum in Rotated Sorted Array](./11-find-minimum-in-rotated-sorted-array/)

```python
left, right = 0, len(nums) - 1
while left < right:                  # stop at one remaining candidate
    mid = (left + right) // 2
    if nums[mid] > nums[right]:
        left = mid + 1               # mid cannot be the minimum
    else:
        right = mid                  # keep mid: it may be the minimum
return nums[left]                    # left == right, the pivot
```

- **Good insight — stop when one candidate remains:** the loop condition `left < right` is not about being unable to tell which half remains once `left == right`. The point is that no half-selection decision is needed anymore: the single remaining index has never been ruled out, so it is already guaranteed to be the minimum. The comparison is only for shrinking the candidate range while more than one candidate exists.
- **Why not `left <= right`:** at `left == right`, `mid == left == right`, so `nums[mid] > nums[right]` is false, the `else` branch sets `right = mid`, and the range does not change — infinite loop. We should not run another elimination decision when only one candidate is left.
- **Why `right = mid` (not `mid - 1`):** in the `else` branch, `nums[mid] <= nums[right]`, so `mid` itself may be the minimum and must remain in the inclusive range. In the other branch, `nums[mid] > nums[right]` proves `mid` is not the minimum, so `left = mid + 1` is safe.
- **Return `nums[left]` or `nums[right]`:** both are equivalent. When the loop ends, `left == right`, and both pointers have converged on the pivot (the minimum index). Returning `nums[left]` is just convention, not because `left` is more reliable.
- **Complexity:** O(log n) time because each iteration discards roughly half the range; O(1) space.

## LeetCode 21: Merge Two Sorted Lists

Problem: [Merge Two Sorted Lists](./12-merge-two-sorted-lists/)

```python
curr1, curr2 = list1, list2
dummy = ListNode(0)
tail = dummy

while curr1 and curr2:
    if curr1.val < curr2.val:
        next_node = curr1.next
        node = curr1
        curr1 = next_node
    else:
        next_node = curr2.next
        node = curr2
        curr2 = next_node

    tail.next = node
    node.next = None          # break the old link before appending
    tail = tail.next

tail.next = curr1 or curr2    # one remainder is guaranteed
return dummy.next
```

- **Problem shape:** both input lists are sorted non-decreasing (equal values allowed), and the output must reuse the original nodes in non-decreasing order. Reusing nodes avoids allocations: O(m + n) time, O(1) auxiliary space for the dummy/tail/pointers.
- **Dummy node removes the head special case:** with `dummy = ListNode(0)` and `tail = dummy`, every append is the same `tail.next = node`; without a dummy, the first node has no predecessor and needs a separate `head = node` branch. Return `dummy.next`, not `tail` (which ends at the last node).
- **Pick one node, detach it, append it, advance `tail`:** save `next_node = curr.next` before moving `curr` forward, attach the chosen node with `tail.next = node`, set `node.next = None` to sever its old connection to the rest of its list, then `tail = tail.next`. Forgetting to save `next` loses the remainder; forgetting `node.next = None` leaves the appended node pointing into the untaken suffix, causing duplicates/cycles or a broken chain. Ties go to the `else` branch (`curr2`), which is fine because either equal node preserves non-decreasing order.
- **Why `tail.next = curr1 or curr2` is safe — one-by-one consumption:** each loop iteration consumes exactly one node from exactly one list, and the loop only runs while both `curr1` and `curr2` are non-null. The moment one pointer becomes `None`, the loop stops; the other pointer was non-null to enter that iteration and was not advanced, so it still points at its non-null remainder. Both pointers cannot become `None` on the same iteration because one append advances only one list. Thus, after the loop at least one list remains to attach. Since that remainder is already sorted and its head is at least the last appended value, attaching the whole chain preserves order.
- **Good insight — `or` is safe even if both lists are exhausted:** `tail.next = curr1 or curr2` does not require one remainder to be non-null. Python's `or` returns the first truthy operand, or the last operand if all are falsy, so `None or None` evaluates to `None` — no error. Assigning `tail.next = None` correctly terminates the merged list, and `return dummy.next` yields `None` for the empty result. This covers the case where both inputs are empty (the only way both are `None` there); a node is truthy, so `curr1 or curr2` means "`curr1` if not `None`, otherwise `curr2`", not a boolean.
- **Check next time:** test one list empty, both lists empty, lists of different lengths, ties/duplicates, and list1 entirely smaller or larger than list2; confirm `node.next = None`, `tail = tail.next`, and `return dummy.next`.

## LeetCode 138: Copy List with Random Pointer

Problem: [Copy List with Random Pointer](./13-copy-list-with-random-pointer/)

```python
dummy = Node(0)
tail = dummy
curr = head
original_to_copy = {}

# Pass 1: create every copy and chain `next`; record original -> copy.
while curr:
    tail.next = Node(curr.val)
    original_to_copy[curr] = tail.next
    tail = tail.next
    curr = curr.next

# Pass 2: wire randoms now that every copy exists.
curr = head
copy = dummy.next
while curr:
    copy.random = original_to_copy[curr.random] if curr.random else None
    curr = curr.next
    copy = copy.next

return dummy.next
```

- **Main idea — separate creating from connecting:** a copy's `random` can point at a node that has not been created yet. Resolving that immediately turns the copy loop into a walk that chases dependencies, risks creating the same node more than once, and blows up the logic. Instead, pass 1 creates every copied node and chains `next`; pass 2 connects all `random` pointers once every copy already exists. This is the general pattern for building objects with dependencies: create all objects first, wire references later.
- **Identity map `original_to_copy`:** the key is the original node object, not its value. Duplicate values exist in the list, so a value-keyed map cannot distinguish two different nodes with the same `val`. With object-identity hashing (Python's default when `__eq__`/`__hash__` are not overridden), `original_to_copy[curr.random]` finds the exact copy for that node in O(1). Fill the map as each copy is created so pass 2 never creates a duplicate copy.
- **Dummy and tail:** `dummy` anchors the new list so the head is always `dummy.next`; `tail` is the append point (`tail.next = Node(curr.val); tail = tail.next`). Remember to move `tail`, or the next append overwrites the previous link. Keep `curr` on the original list to drive traversal.
- **Second pass moves both pointers together:** reset `curr = head` and start `copy = dummy.next`. Copies were appended in the same order and count as originals, so advancing `curr` and `copy` in lockstep keeps each copy paired with its original while setting `copy.random`. The result's pointers reference copies (never original nodes), which is what makes the copy deep.
- **Edge case — `random` can be `None`:** guard with `original_to_copy[curr.random] if curr.random else None`. Doing `original_to_copy[curr.random]` when `curr.random is None` raises `KeyError` because `None` was never inserted as a key. An empty input (`head is None`) skips both loops and returns `dummy.next`, which is `None`.
- **Edge cases to test:** empty list; single node whose `random` is `None` or points to itself; random pointers pointing forward, backward, and to duplicates; all randoms `None`; verify every result `random` points at a copy, not an original node.
- **Habit — always consider `None` in lookups:** whenever looking something up (map, array, pointer), consciously ask whether the result or key can be missing/`None` and handle that branch before using it. This is a general defensive-programming check, not specific to this problem. The missing-`None` guard here was caught by a read-through/dry run of the finished code — the second pass after writing is where subtle null and naming bugs surface; copying variable names exactly instead of retyping also avoids silent typos.
- **Complexity:** O(n) time — two linear passes over the list — and O(n) space for the n copied nodes plus the `original_to_copy` map.

## LeetCode 22: Generate Parentheses

Problem: [Generate Parentheses](./14-generate-parentheses/)

**High importance:** this is the core backtracking/generation pattern — enumerate all valid choices by walking a decision tree and pruning invalid prefixes early.

```python
ans = []

def backtrack(openB: int, closeB: int, path: list[str]) -> None:
    if openB == closeB == n:
        ans.append("".join(path))    # snapshot the path
        return

    if openB < n:                    # budget: at most n opening brackets
        path.append("(")
        backtrack(openB + 1, closeB, path)
        path.pop()

    if openB > closeB:               # balance: never close without an open
        path.append(")")
        backtrack(openB, closeB + 1, path)
        path.pop()

backtrack(0, 0, [])
return ans
```

Alternative version using the choices-loop template:

```python
ans = []

def backtrack(openB: int, closeB: int, path: list[str]) -> None:
    if openB == closeB == n:
        ans.append("".join(path))
        return

    for choice in ["(", ")"]:
        if choice == "(" and openB < n:
            path.append("(")
            backtrack(openB + 1, closeB, path)
            path.pop()
        elif choice == ")" and openB > closeB:
            path.append(")")
            backtrack(openB, closeB + 1, path)
            path.pop()

backtrack(0, 0, [])
return ans
```

- **Generation, not optimization or counting:** the problem asks for every well-formed string of `n` pairs, not the best one and not how many there are. Think in terms of a decision tree: each node is a prefix/state `(openB, closeB)`, each edge appends one bracket, and each valid leaf is one answer. Backtracking is just a depth-first walk that refuses to extend a prefix that can never become valid.
- **Explore forward from the choices; don't reverse-engineer the tree from the output:** if you start with the finished strings stacked on top of each other, you notice the first position is always `(` and the last is always `)`, which makes you wonder why those constraints exist. That way of working starts from the answers and turns the derivation into a jumble: the branch structure and its constraints are mixed together. Instead, get into exploratory mode while building the tree: at each position there are two options, `(` or `)`, so unrestricted backtracking would offer both at every index. Ask "why can't we start with `)`?" — the answer supplies the constraint itself: a `)` cannot appear without a matching earlier `(`, so we need a count and a state (`openB > closeB`). By the time the decision tree is drawn, the constraints are understood, not reverse-engineered from the output.
- **Start with the smallest example to understand the shape and edge cases:** before reasoning from a larger provided example like `n = 3`, try `n = 1` (only `"()"`) and `n = 2` (two choices), then consider `n = 0` (`[""]`). Small cases are much easier to make sense of and make edge cases visible; fixating on the given example can mislead and waste time. The same habit applies elsewhere — for a linked list, ask what happens with one node and with `None`. See [Start from the smallest/trivial example](#techniques).
- **Choices at each position mean a tree — draw it:** whenever a problem is about generating all possibilities (not counting or optimizing) and each position has choices, that is a tree structure. Write the decision tree down and examine the branches explicitly; otherwise you try to hold level-wise branches in your head and mix them up.
- **Two conditions with two different jobs:** `openB < n` bounds openings so the tree is finite and no more than `n` pairs are produced; `openB > closeB` keeps the balance so a `)` is only placed when there is an unmatched `(`. One is a budget, the other is correctness. Both can be true at the same node (e.g. `openB = 1, closeB = 0` with `n >= 2`), so both choices must be reachable. In the direct version that means two independent `if`s; in the choices loop, `if choice == "(" and openB < n` / `elif choice == ")" and openB > closeB` is fine because the `choice` guards are mutually exclusive per iteration. What fails is a shared state-only `if/else` (for example, "if can close, close; else open") that never checks each choice's own validity.
- **Choices loop still needs validity checks:** iterating `for choice in ["(", ")"]` is not enough by itself; the `openB < n` and `openB > closeB` checks are what reject invalid choices. When a choice fails its check, the loop simply skips it — no append, no recursive call — which is the intended pruning.
- **One choice per branch; always undo `path`:** each branch appends exactly one bracket, recurses, then `path.pop()` restores the parent prefix before the sibling branch runs. Forgetting a `pop` leaves stale characters in `path` and corrupts every later branch. The counts do not need restoring because they are passed by value as arguments; only the mutable shared `path` needs undo.
- **Base case and path copy:** `openB == closeB == n` uses Python's chained comparison and means all `n` opens and `n` closes were used. Record `"".join(path)` — a new immutable string snapshot — not `path` itself; storing the list would keep a reference that later `pop()` calls mutate. `path` holds characters, so its annotation should be `list[str]`.
- **Backtracking template:** both versions follow the choose → recurse → undo template stored in [Techniques](#techniques); the two independent `if`s and the choices loop are equivalent ways to express it.
- **Complexity — base and exponent:** a naive full binary tree has at most 2 choices at each of the `2n` character positions, so it has `2^(2n) = 4^n` leaves: base = branching factor (`2` choices), exponent = decision depth (`2n` characters, because `n` pairs = `2n` brackets — not `n`). Validity pruning removes most branches; the number of valid answers is the `n`-th Catalan number `C(n) = C(2n, n) / (n + 1)`, which grows like `4^n / (n^(3/2) √π)`. Each answer has length `2n` and is joined in O(n), so total time is O(n · C(n)); recursion stack and path are O(n), plus the O(n · C(n)) output.
- **Check next time:** test `n = 1` → `["()"]`, `n = 2` → `["(())", "()()"]`, `n = 3` → 5 Catalan strings, and `n = 0` → `[""]`; verify both choices are explored when both are valid, every branch has its `pop()`, and the recorded answer is copied.

## LeetCode 739: Daily Temperatures

Problem: [Daily Temperatures](./15-daily-temperatures/)

```python
stack = []                       # pending (temperature, index) pairs
ans = [0] * n

for i in range(n):
    temp = temperatures[i]
    if not stack or stack[-1][0] >= temp:
        stack.append((temp, i))
    elif stack[-1][0] < temp:
        while stack and stack[-1][0] < temp:   # `stack and` is required
            _, index = stack.pop()
            ans[index] = i - index
        stack.append((temp, i))                # current also needs an answer

return ans
```

- **Main insight — keep pending questions instead of rescanning:** the brute-force version scans right from every day to find the next warmer temperature, which is O(n²) when temperatures keep dropping. Notice that one new temperature can answer several earlier days at once (for example, day `72` resolves `71` and `69`). Put all unresolved days on a stack and let each arriving temperature pop and resolve every pending day it beats. This is the monotonic-stack framework for "next greater element" problems: pending candidates stay on the stack until something resolves them.
- **Stack stores both value and index:** comparison needs the temperature (`stack[-1][0] < temp`), while the answer needs the distance `i - index`. Tuples `(temp, i)` carry both. Keep the stack temperatures non-increasing from bottom to top: push when the stack is empty or top `>= temp`; only a strictly warmer current temperature (`top < temp`) resolves waiting days. An equal temperature is not warmer, so it waits on the stack too.
- **Resolve the old, then push the new:** when the arriving temperature resolves several days, pop each in a loop and set `ans[index] = i - index`. After the loop, push the current day anyway — resolving previous days does not answer the current day's own question, so it still needs a future warmer temperature. Every day is pushed exactly once.
- **Why the inner loop stops when it does:** if the current temperature beats the top, pop and continue checking the next top. If `top >= temp`, stop: because the stack is non-increasing bottom to top, every entry below the top is at least as warm, so none of them can be beaten by `temp` either. This is what makes the total work linear.
- **Common mistake — guard the stack before indexing:** the inner loop must be `while stack and stack[-1][0] < temp`, not `while stack[-1][0] < temp`. After popping the last pending element, `stack` is empty, and the next condition evaluation would raise `IndexError` on `stack[-1]`. Python short-circuits `and`, so once `stack` is empty the right side is never evaluated. The outer `if not stack or ...` guard exists for the same reason.
- **Branch structure:** `if not stack or stack[-1][0] >= temp` pushes; `elif stack[-1][0] < temp` resolves and then pushes. The two branches are mutually exclusive because the top is either `>= temp` (wait) or `< temp` (resolve); `if/elif` makes that clear and avoids re-testing the element just pushed.
- **Good insight — cleanup loop is redundant:** `ans` starts as `[0] * n`, so any indices still on the stack at the end have no warmer future day and are already `0`. The explicit `while stack: ans[index] = 0` loop is unnecessary; leaving the stack non-empty does not affect the result. Removing it simplifies the implementation without changing behavior.
- **Complexity:** O(n) time — each index is pushed once and popped at most once, so the inner `while` does at most `n` pops across the entire outer loop; O(n) space for the stack and result array.
- **Check next time:** test a single day, strictly increasing temperatures (every day resolves the previous one, last stays `0`), strictly decreasing or all-equal temperatures (everything stays `0`, stack holds all entries), and duplicates (equal is not warmer); verify `ans` is initialized to zeros and the current day is pushed after popping.

## LeetCode 901: Online Stock Span

Problem: [Online Stock Span](./16-online-stock-span/)

```python
class StockSpanner:
    def __init__(self):
        self.stack = []          # (price, span), prices strictly decreasing

    def next(self, price: int) -> int:
        if not self.stack or self.stack[-1][0] > price:
            self.stack.append((price, 1))
            return 1

        total_span = 1
        while self.stack and self.stack[-1][0] <= price:
            _, span = self.stack.pop()
            total_span += span
        self.stack.append((price, total_span))
        return total_span
```

- **Problem shape:** the span of today is the number of consecutive days ending today (including today) whose price is `<=` today's price. Walking backward on every `next` call rescans the same history and costs O(n) per call, O(n²) total. The stack compresses history into blocks `(price, span)`: each entry summarizes a contiguous run of days ending at that price, with every price in the block `<=` that price.
- **Three-way comparison relative to the top:** for a new price against the stack top, only three cases exist — `top > price` (the new price starts its own block of span 1), `top == price` (equal counts as `<=`, so it is absorbed), and `top < price` (absorbed). Equality must be absorbed because the span definition is "less than or equal"; the loop condition is therefore `<=`. This is a useful general habit: enumerate less/equal/greater relative to the current/top value instead of tracing only the given example, because examples can be traps that hide equal-value and boundary cases.
- **Consolidate popped spans:** when `top <= price`, pop each block and add its span to `total_span`, which starts at `1` for today itself. Keep popping while `stack` is non-empty and the new top is also `<= price`; then push `(price, total_span)` and return it. A single `if` is not enough — one price can absorb several blocks. For `7, 2, 1, 2`, the last `2` absorbs `(1, 1)` and `(2, 1)`, giving span `3`, not `2`.
- **Why popped blocks never need to be revisited:** any future price that could reach a popped block must first pass through the current block. If the future price is below the current price, it stops at the current block and never sees the popped ones; if it is at or above the current price, it absorbs the current block, whose span already includes the popped blocks. So the stack is a compressed history and the old entries can be discarded.
- **Stack invariant:** prices in the stack strictly decrease from bottom to top (equal prices are absorbed). The first top with `top > price` is the blocker where the backward run stops; everything below it is even higher and cannot be absorbed either.
- **Empty stack, guards, and `self`:** the first call has an empty stack and returns `1`. The inner loop must be `while self.stack and self.stack[-1][0] <= price`; after popping the last block, `self.stack[-1]` would raise `IndexError` without the `self.stack` guard (short-circuit `and` prevents it). The outer `if not self.stack or ...` guard does the same. Remember `self.` on every attribute/method access inside the class — forgetting `self` is a common Python class mistake.
- **Simplification and typing:** the original first two branches (empty stack and `top > price`) perform the same action, so they combine into `if not self.stack or self.stack[-1][0] > price`. The branches are exhaustive: either the stack is empty, `top > price`, or `top <= price`, so no extra `else` is needed. Returning the local `total_span` is equivalent to returning `self.stack[-1][1]` and is simpler. The stack stores tuples, so its annotation should be `list[tuple[int, int]]`, not `list[int]`.
- **Complexity:** amortized O(1) per `next` call and O(n) total across `n` calls — each block is pushed once and popped at most once; O(n) space in the worst case (strictly decreasing prices keep every day as its own block).
- **Edge cases and comparison with Daily Temperatures:** first call → `1`; strictly decreasing prices → every span `1`, stack grows to `n`; strictly increasing prices → spans `1, 2, 3, ...`, stack stays at one entry; equal prices → spans `1, 2, 3, ...` because equality is absorbed. Daily Temperatures asks for the first *strictly* warmer day, so equal values wait and the comparison is `>`; here the span is "less than or equal", so equal values are absorbed and the comparison is `<=`. The boundary condition must come from the definition, not from the pattern.
- **Check next time:** test the first call on an empty stack, strictly decreasing/increasing/equal prices, and a price that absorbs multiple blocks; verify the `while` loop (not `if`), the `self.stack` guard, `self.` usage, and that the returned span matches the pushed block's span.

## LeetCode 143: Reorder List

Problem: [Reorder List](./17-reorder-list/)

`O(n)` space — collect the nodes in an array, then pick from both ends:

```python
nodes = []
curr = head
while curr:
    nodes.append(curr)
    curr = curr.next

left, right = 0, len(nodes) - 1
dummy = tail = ListNode(0)

while left <= right:
    tail.next = nodes[left]
    tail = tail.next
    left += 1

    if left <= right:
        tail.next = nodes[right]
        tail = tail.next
        right -= 1

tail.next = None
return dummy.next
```

`O(1)` extra space — split at the middle, reverse the second half, then interleave:

```python
slow = fast = head
prev = None

while fast:
    prev = slow
    slow = slow.next
    fast = fast.next.next if fast.next else None

if prev:
    prev.next = None                 # cut the link before slow

prev = None
curr = slow
while curr:
    nxt = curr.next                  # save before rewiring
    curr.next = prev
    prev = curr
    curr = nxt                       # prev is the reversed head

curr1, curr2 = head, prev
dummy = tail = ListNode(0)

while curr1 and curr2:
    tail.next = curr1
    next1 = curr1.next
    curr1.next = None
    curr1 = next1
    tail = tail.next

    tail.next = curr2
    next2 = curr2.next
    curr2.next = None
    curr2 = next2
    tail = tail.next

tail.next = curr1 or curr2
return dummy.next
```

- **Clue — two ends of a singly linked list:** the target alternates between the first and last remaining nodes, which is naturally a two-pointer problem (`left` from the front, `right` from the back). A singly linked list only moves forward, so either give yourself random access (array of nodes) or turn the back into the front (reverse the second half).
- **Why the array works:** store the node objects, not their values, so relinking still changes the original list. After collecting, `left`/`right` move inward and a dummy/tail chain builds the answer. The odd middle is why the right pick is guarded after advancing `left`: once `left == right`, that node was just consumed as the left pick and must not be appended a second time. Time `O(n)`, space `O(n)`.
- **Why the reverse works in O(1) space:** the same "take from the back" clue, but reversing the second half turns its back into its front, so two forward-walking pointers can interleave the halves. Time `O(n)`, extra space `O(1)`.
- **Delinking needs the node before `slow`:** the split is not just finding the middle; the first half must stop there. Track `prev` as the node before `slow` while fast/slow walk, then cut `prev.next = None`. Without the cut, walking `curr1` through the first half runs into the second half. (`slow` need not be null-checked while `fast` is truthy because `slow` is behind `fast`; `fast.next` may be null, so guard the second fast step.)
- **Reversal invariants:** `prev` starts as `None` so the old head becomes the new tail; save `curr.next` before overwriting it with `prev`; after moving `curr` forward, update `prev = curr`. When the loop ends, `curr` is `None` and `prev` is the head of the reversed half — that is the pointer used as `curr2`.
- **Merge details:** a dummy node plus `tail` removes the head-is-special case. For each picked node, save its `next` first, break its old link, then advance `curr1`/`curr2` and `tail`. The loop stops when either half is empty; `tail.next = curr1 or curr2` attaches the remaining chain (already in the right order).
- **Even-length middle can belong to either half:** with the `prev`-cut split above, even lengths get balanced halves (e.g. `1 2 3 4` splits into `1 2` and `3 4`); splitting at `slow.next` after a right-middle loop leaves the first half longer. Both still interleave correctly because leftover nodes are appended at the end; I checked on paper that the middle node can go to either side without changing the result.
- **Purity vs mutation:** changing the input in place saves memory; a pure version would need to duplicate nodes, which is not feasible for large inputs. The problem expects in-place modification; `return dummy.next` is only a convenience for local testing and is ignored by LeetCode.
- **Check next time:** test `[1]`, `[1, 2]`, `[1, 2, 3]`, `[1, 2, 3, 4]`, `[1..5]`, and empty; verify the split actually cuts the link, the reversed head is `prev` (not `curr`), the final tail terminates, and the middle of an odd list appears exactly once.

## LeetCode 23: Merge k Sorted Lists

Problem: [Merge k Sorted Lists](./18-merge-k-sorted-lists/)

```python
import heapq


class Solution:
    def mergeKLists(self, lists: list[ListNode | None]) -> ListNode | None:
        minHeap = []
        counter = 0

        for l in lists:
            if l:                                          # list head can be None
                heapq.heappush(minHeap, (l.val, counter, l))
                counter += 1

        dummy = ListNode(0)
        tail = dummy

        while minHeap:
            _, _, node = heapq.heappop(minHeap)
            tail.next = node
            tail = tail.next

            if node.next:                                  # push the successor, not node
                heapq.heappush(minHeap, (node.next.val, counter, node.next))
                counter += 1

        tail.next = None
        return dummy.next
```

- **Thinking through the cost first:** with k sorted lists, each output position needs the minimum of k current heads. Comparing all k heads per node gives `O(Nk)`; a min-heap makes the minimum `O(log k)` (pop), and only the popped list's next node needs pushing (`O(log k)`), giving `O(N log k)` time and `O(k)` extra space. The heap holds at most one node per list, not all N nodes.
- **Why the tuple carries three things:** `node.val` orders the heap; `counter` is a unique tiebreaker so equal values do not fall through to comparing `ListNode` objects (which raises `TypeError`); `node` is the payload used to append the node and find its successor. Increment `counter` on every push so ties never share a counter.
- **Common mistake — pushing the current node again instead of `node.next`:** in the first draft I pushed `(node.val, counter, node)` instead of `(node.next.val, counter, node.next)`. The heap never drains, the same nodes keep getting popped and re-pushed, the loop never ends, and appending to `tail` keeps consuming memory. The successor is the only new candidate from that list.
- **Common mistake — missing the `None` check when seeding the heap:** `lists` has type `list[ListNode | None]`, so an entry can be `None` (or the lists array can be empty). Without `if l:` before `l.val`, the first loop crashes on a null head. Check what values a variable can actually hold, not what the editor/autocomplete implies.
- **Dummy/tail and the final cut:** the dummy keeps the first append from being special; `tail = tail.next` after each append is required or every append overwrites `dummy.next`. `tail.next = None` ends the result and is harmless; the invariant already implies the last popped node has no successor (otherwise it would have been pushed), so the cut is not strictly necessary.
- **Check next time:** test `lists = []` → `None`, `lists = [None]` → `None`, a single list, multiple lists with empty/`None` entries, duplicate values across lists (counter tiebreaker), and negative values; verify the heap empties and no node is re-pushed endlessly.

## LeetCode 853: Car Fleet

Problem: [Car Fleet](./19-car-fleet/)

```python
cars = [(position[i], speed[i]) for i in range(len(position))]
cars.sort(key=lambda x: x[0])

fleetCount = 0
i = len(cars) - 1

while i >= 0:
    fleetCount += 1
    k = i - 1
    ttaForLead = (target - cars[i][0]) / cars[i][1]

    while k >= 0 and ttaForLead >= (target - cars[k][0]) / cars[k][1]:
        k -= 1

    i = k

return fleetCount
```

- **Crucial insight — compare time to target, not speed:** each car's solo arrival time is `(target - position) / speed`, which folds distance and speed into one number. Two cars with different speeds and distances (e.g. 4 away at speed 4 and 2 away at speed 2) both take 1 hour, so they are in the same fleet. A car behind joins the fleet ahead iff its arrival time is `<=` the fleet's arrival time (equal counts: it catches up at the target). A larger time cannot catch up and starts a new fleet.
- **Why sorting is required:** "ahead" and "behind" are defined by position, not by input order. Sorting by position puts every car's potential followers directly before it and the cars ahead after it, so scanning from the target backwards sees all candidates for the current fleet contiguously. Unsorted input would force checking scattered cars behind/ahead; plotting on a number line is already sorting. Pair `(position, speed)` before sorting so the speed stays with its car.
- **How the scan works:** start at the car closest to the target (`i = len(cars) - 1`) and count one fleet for it. The inner loop skips every car behind whose time is `<=` the lead car's time (`ttaForLead >= ttaBehind`); when it stops, `k` points at the first car that cannot catch this fleet, so setting `i = k` makes it the next fleet's lead. The fleet's arrival time is its frontmost car's time (the maximum in the group). The same rule can be written with a running maximum: scan from the target backwards, and start a new fleet only when `time > fleet_time` (then set `fleet_time = time`).
- **Inequality-direction mistake:** `ttaForLead >= ttaForCars[k]` reads left to right as "the lead's time is at least the follower's time", i.e. the follower arrives earlier or at the same time and joins the fleet. Reading it backwards as "the car behind must take greater time" flips the condition and breaks the logic. Write role-named values and read the inequality in the order written.
- **Bounds guard is required:** the inner loop must check `k >= 0` before indexing `cars[k]`. When a fleet absorbs every car down to index 0, `k` becomes `-1`; without the guard the next iteration indexes outside the logical range (`cars[-1]` silently wraps in Python, and eventually raises `IndexError`) and can loop/crash. This was a common mistake.
- **Duplicate positions / tiebreaker:** all positions are unique under the problem constraints, so no tiebreaker is needed. Sorting by `position` alone is sufficient; `(position, speed)` tuples still keep the pair intact.
- **Mechanical slips to watch:** I misspelled `len` as `lens` and once dropped a parenthesis when appending a tuple. Slow down slightly on syntax and double-check parentheses/function names before running.
- **Complexity:** sorting is `O(n log n)`, the scan is `O(n)` (each car is visited once by the outer/inner pointer movement), and the paired array is `O(n)` space.
- **Check next time:** test a single car → `1`; all cars same speed → `n`; faster cars all stuck behind a slow leader → `1`; equal arrival times join the same fleet; verify the `k >= 0` guard on the final fleet, compare arrival times rather than speeds, and keep speeds paired with positions while sorting.

## LeetCode 217: Contains Duplicate

Problem: [Contains Duplicate](./21-contains-duplicate/)

Sorting approach:

```python
nums.sort()

for i in range(len(nums)):
    if i - 1 >= 0 and nums[i - 1] == nums[i]:
        return True

return False
```

- **Two valid techniques — set vs. sort:** the set approach stores seen values; checking `if num in seen` before `seen.add(num)` finds duplicates in one pass. Expected time is `O(n)` with `O(n)` space, and it exits at the first duplicate without changing the input. Sorting brings equal values adjacent, then a neighbor scan finds them: `O(n log n)` time (dominated by the sort), lower extra memory (in-place mutation, though Timsort may still allocate temporary pointers), and no early exit before sorting finishes. The set is usually superior for speed and non-mutation; sorting is worth choosing when extra memory is tight or the data is nearly sorted. I chose sorting here for practice with the less direct approach.
- **Why the backward check with a guard is clean:** comparing `nums[i]` with `nums[i - 1]` avoids indexing `nums[i + 1]` at the last element, which would go out of bounds in languages that do not wrap. The first element has no previous value, so the guard `i - 1 >= 0` skips it. Even cleaner is `for i in range(1, len(nums))`, which starts at the second element and needs no guard.
- **Negative-index trap:** without the guard, at `i = 0` Python evaluates `nums[-1]`, wrapping to the last element. On a single-element list that compares the element with itself and falsely returns `True`; on larger lists it checks the wrong pair. Avoid relying on Python's wraparound for neighbor comparisons.
- **Forward comparison alternative:** `for i in range(len(nums) - 1): if nums[i] == nums[i + 1]` also works, but the loop must stop at `len(nums) - 1` or the final iteration goes out of bounds. Backward comparison with `range(1, len(nums))` avoids thinking about the last index.
- **Don't assign `nums = nums.sort()`:** `list.sort()` returns `None`; calling it on its own line sorts in place and keeps `nums` as the list.
- **Complexity:** sorting `O(n log n)` time and `O(1)`–`O(n)` auxiliary (Timsort temporaries); the scan is `O(n)` time. Set version is `O(n)` expected time and `O(n)` space.
- **Check next time:** test empty `[]` → `False`, single `[1]` → `False` (the wraparound trap), `[1, 2, 3, 1]` → `True`, `[1, 2, 3]` → `False`, and all-equal values; verify `return False` is after the loop and neighbors are compared only when a previous index exists.

## LeetCode 84: Largest Rectangle in Histogram

Problem: [Largest Rectangle in Histogram](./20-largest-rectangle-in-histogram/)

**Version 1 — every column keeps its own start candidate (my original):**

```python
stack = []
maximum = 0
n = len(heights)

for i in range(n):
    maximum = max(maximum, heights[i])

    start = -1
    while stack and stack[-1][0] > heights[i]:
        h, idx = stack.pop()
        area = (i - idx) * h
        maximum = max(maximum, area)
        start = idx                # earliest start among the popped taller bars

    if start != -1:
        stack.append((heights[i], start))

    stack.append((heights[i], i))  # else we end up comparing i with i

while stack:
    h, idx = stack.pop()
    area = (n - idx) * h
    maximum = max(area, maximum)

return maximum
```

**Version 2 — single push (recommended implementation):**

```python
stack = []
maximum = 0
n = len(heights)

for i in range(n):
    maximum = max(maximum, heights[i])

    start = i
    while stack and stack[-1][0] > heights[i]:
        h, idx = stack.pop()
        area = (i - idx) * h
        maximum = max(maximum, area)
        start = idx                # earliest start among the popped taller bars

    stack.append((heights[i], start))  # own index if no pop, inherited start otherwise

while stack:
    h, idx = stack.pop()
    area = (n - idx) * h
    maximum = max(area, maximum)

return maximum
```

- **Why a stack — unresolved starts with unknown ends:** the brute-force view starts at every index and extends right (`O(n²)`). Watching that scan reveals the key fact: older starting points cannot be discarded when a new bar arrives, because every one of them is still a candidate whose right end is unknown. The moment a bar drops below a waiting height, that waiting rectangle cannot extend any further; the current index is its ending boundary. Many waiting starts can close at once, so keep them on a stack and resolve them together when the ending bar shows up.
- **Both versions are correct — the dominance nuance:** when a bar closes taller bars, Version 1 pushes `(h, earliest_start)` and also `(h, i)`. Same height, with `earliest_start < i`; for any future right boundary, the inherited candidate is always wider, so its area is `>=` the area of the own-index candidate. Therefore the `(h, i)` entry can never be the unique maximum. Keeping it is still correct and matches the mental model that every column can start a rectangle, but it is a dominated duplicate.
- **How Version 2 collapses the two pushes:** initialize `start = i`, overwrite it with each popped `idx`, then append `(heights[i], start)` once after the loop. If nothing was popped, `start = i` is the column's own candidate; if taller bars were popped, `start` is the earliest popped index and the inherited candidate already dominates the own-index one at the same height. One entry carries both ideas.
- **Which implementation to use:** Version 2 is better as code — one entry per unresolved height/start, fewer pushes/pops, and no dominated duplicates. Version 1 still `O(n)` (at most two pushes per index, each entry popped once), but duplicate equal-height entries can accumulate on patterns like `[1, 2, 1, 2, ...]`, adding unnecessary work and stack space. Both are `O(n)` time and `O(n)` space; Version 2 has the tighter constant and cleaner invariant.
- **Stack invariant and what `(height, start)` means:** entries hold the height and the leftmost start index the rectangle can cover. Heights are non-decreasing from bottom to top. While the current height is at least the top height, the top rectangle can still extend, so the current bar is just another candidate. When the current height is smaller, pop every taller entry, compute its area, and move `start` left.
- **Why the last popped start is inherited:** multiple pops happen for one drop: pop the most recent start first, then older ones, so the last `start` set is the earliest left edge among all rectangles just closed. The current shorter bar can cover that entire span at its lower height. Starting the inherited candidate at the current index would lose all the width gained leftward.
- **Append only after the while loop:** in the first attempt I appended the tuple before processing the drop; then the top was the current bar itself, so the comparison essentially compared the bar with itself and hid the taller entries below. Process all pops first, then push: Version 1 pushes the inherited candidate (if any) and the column's own candidate; Version 2 pushes once with `start`.
- **Equal heights:** the strict `>` check leaves equal bars as separate stack entries. The earliest equal bar eventually yields the widest rectangle; later equal entries only yield narrower ones. Using `>=` also works only if the current bar inherits the popped equal bar's `start`; popping equal heights without inheriting loses width.
- **Final drain:** bars still in the stack never met a shorter bar, so their right edge is the last index. Pop every remaining entry and compute width `n - idx` (since `n == lastIndex + 1`, equivalent to `lastIndex - idx + 1`). Dropping the drain misses most rectangles in an increasing histogram.
- **Width off-by-one:** inside the main loop `i` is already the first column outside the closed rectangle, so width is `i - idx` with no `+1`. In the drain, `n` is one past the last index, so `n - idx` gives the inclusive width.
- **Single-bar candidate and zero sentinel:** `maximum = 0` is safe because areas are non-negative; `maximum = max(maximum, heights[i])` makes the one-bar rectangle explicit, though pop/drain calculations also cover it. The explicit check is cheap insurance and handles a single-bar input cleanly.
- **Complexity:** both are `O(n)` time. Version 2 pushes and pops each bar once; Version 1 pushes at most two entries per index (inherited + own candidate) and each entry is popped at most once. Both use `O(n)` space, with Version 1 possibly holding extra dominated entries.
- **Check next time:** test `[2, 1, 5, 6, 2, 3]` → `10` (one drop at `2` closes both `6` and `5`), increasing `[1, 2, 3, 4]`, equal `[5, 5, 5]`, zeros `[2, 0, 2]`, and a single bar; verify both versions agree, the inherited earliest `start`, the append-after-while order, and the different width formulas for the main loop vs. drain.

## LeetCode 1: Two Sum

Problem: [Two Sum](./22-two-sum/)

```python
seen = {}

for i in range(len(nums)):
    complement = target - nums[i]
    if complement in seen:
        return [seen[complement], i]
    seen[nums[i]] = i

return []
```

- **From pair enumeration to complement lookup:** the brute-force version pairs each `i` with every `j > i`, which is `O(n²)`. Solving `x + y = target` for the partner gives the only value that can complete the current one: `complement = target - nums[i]`. Rewriting the condition turns "check all pairs" into "look up one exact value." Searching the array for that value is still `O(n²)`, which is why the hash map is the actual improvement.
- **Map, not set — and values → indices:** the answer needs the positions of both elements, so store `value → index`. A set answers only whether a partner exists; storing `index → value` reverses the question and `complement in seen` would test indices instead of values. Return `[seen[complement], i]`: the stored index came earlier, so the result is in increasing order.
- **Check before inserting:** insert `seen[nums[i]] = i` only after the failed lookup. Inserting first lets an element pair with itself: `[3]` with target `6` would store `3 → 0`, find its own complement, and return `[0, 0]`, which reuses the same index. Checking first guarantees the map contains only indices strictly before `i`.
- **Duplicates and overwrites:** `[3, 3]` with target `6` works because the first `3` is stored and the second finds it. If a value repeats before its complement arrives, the later occurrence overwrites the earlier index, which is still valid; use `seen.setdefault(nums[i], i)` if the earliest occurrence's index is required.
- **Map vs. monotonic stack — same one-pass motivation, different job:** both replace an `O(n²)` pattern of rescanning the array for every element with one pass plus a data structure. The monotonic stack holds an ordered subset of unresolved candidates and waits for an incoming value to resolve them in LIFO order; the map stores every previously seen value by its exact key, so the current element asks a direct membership/lookup question with no ordering constraint. The stack is a pending-resolution structure; the map is a search structure.
- **`in`, `get`, and `defaultdict` pitfalls:** use `if complement in seen`; checking truthiness of `seen.get(complement)` fails when the stored index is `0`, because `0` is falsy. A `defaultdict` is wrong here if you access a missing key as `seen[complement]`, since that creates a default entry and makes the complement appear present. Plain `dict` with `in` (or `.get(complement, -1) != -1`) avoids both issues.
- **The trailing `return []`:** under the problem's guarantee of exactly one solution, the loop always returns. The empty list is a defensive fallback for invalid inputs/type checkers, not a reachable case on valid tests.
- **Complexity:** `O(n)` expected time — one pass with average `O(1)` membership and insertion — and `O(n)` space for the map. Brute force is `O(n²)` time and `O(1)` space; sorting plus two pointers is `O(n log n)` and needs `(value, index)` pairs because sorting destroys the original positions, so it is longer and slower than the map here.
- **Check next time:** test `[2, 7, 11, 15]`, target `9` → `[0, 1]`; `[3, 2, 4]`, target `6` → `[1, 2]` (never pair the same element with itself); `[3, 3]`, target `6` → `[0, 1]`; negative values and zeros; verify `complement in seen` is used (especially when an index `0` is stored), insert happens after the lookup, and the indices are returned in order.

## LeetCode 242: Valid Anagram

Problem: [Valid Anagram](./23-valid-anagram/)

```python
from collections import defaultdict


class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        sMap = defaultdict(int)
        tMap = defaultdict(int)

        for char in s:
            sMap[char] += 1

        for char in t:
            tMap[char] += 1

        if len(sMap) != len(tMap):
            return False

        for char, freq in sMap.items():
            if tMap[char] != freq:
                return False

        return True
```

- **Anagram insight:** order does not matter; two strings are anagrams iff every character has the same frequency in both. Sorting both strings and comparing is easy but costs `O(n log n)`. Building frequency maps takes `O(n)` expected time and space proportional to distinct characters (`O(1)` for lowercase English, `O(k)` for Unicode). A `26`-element array indexed by `ord(c) - ord('a')` is the fastest constant-space variant when the lowercase-only constraint is guaranteed; maps handle arbitrary Unicode unchanged.
- **Why only one map needs to be iterated:** after checking `len(sMap) == len(tMap)`, iterating `sMap` and comparing each count in `tMap` is enough. Every `sMap` frequency is positive, so if a character from `s` is missing in `t`, `tMap[char]` is `0` (created by `defaultdict`) and `0 != freq` returns `False`. If all `sMap` entries match and the distinct-key count is equal, the key sets must be identical — `tMap` cannot have an extra character without one of `sMap`'s characters being missing or mismatched. Example: `s = "ab"`, `t = "ap"` have equal map lengths; checking `b` yields `tMap['b'] == 0` and fails, so you never need a second loop to search for `p` in `sMap`.
- **Why the equal-key-count check is required for that shortcut:** without `len(sMap) == len(tMap)`, iterating only `sMap` can miss extra characters in `t`. For `s = "a"`, `t = "ab"`, every `sMap` entry matches (`a: 1`) but `t` has an unmatched `b`. With the check, map lengths differ (`1` vs `2`) and the function returns `False` immediately.
- **Why the map-length check also covers equal unique-character counts with wrong multiplicities:** `s = "aa"`, `t = "a"` both have one distinct key, so the loop reaches `tMap['a'] == 1 != 2` and returns `False`. Full string lengths need not be checked separately for correctness, though an early `if len(s) != len(t): return False` is a cheap fast path before building maps.
- **`defaultdict` nuance:** `defaultdict(int)` is appropriate for counting because incrementing a new character starts from `0`. In the comparison loop, reading a missing key via `tMap[char]` inserts `char: 0` into `tMap`, but the mismatch returns immediately so it does not affect correctness; `tMap.get(char, 0)` avoids that write if you prefer no mutation during lookup.
- **A one-map alternative:** accumulate the signed difference in one `defaultdict(int)` — `+1` for characters in `s`, `-1` for characters in `t` — then check every value is `0`. That avoids building two maps and naturally catches length differences (a nonzero sum leaves a nonzero entry), and `len(s) != len(t)` can still short-circuit first.
- **Complexity:** building each map is linear in its string length and the single comparison loop is `O(distinct chars)`; total `O(|s| + |t|)` time and `O(distinct(s) + distinct(t))` space. Sorting comparison is `O(n log n)` time and `O(n)` extra space for lists.
- **Check next time:** test `"anagram"` / `"nagaram"` → `True`, `"rat"` / `"car"` → `False`, `"ab"` / `"ap"` → `False`, `"a"` / `"ab"` → `False` (map lengths differ), `"aa"` / `"a"` → `False` (same unique count, frequency mismatch), empty strings, case differences (`"A"` vs `"a"`), and duplicate-heavy strings; verify the map-length check happens before the one-map loop and `defaultdict` is imported.

## LeetCode 347: Top K Frequent Elements

Problem: [Top K Frequent Elements](./24-top-k-frequent-elements/)

```python
import heapq
from collections import defaultdict


class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        freqMap = defaultdict(int)
        for num in nums:
            freqMap[num] += 1

        minHeap = []
        for num, freq in freqMap.items():
            heapq.heappush(minHeap, (freq, num))
            if len(minHeap) > k:
                heapq.heappop(minHeap)

        return [num for freq, num in minHeap]
```

- **Why a size-k min-heap beats sorting:** computing frequencies is unavoidable, but sorting all unique elements by frequency costs `O(u log u)` (up to `O(n log n)`) even though only the top k are wanted. Keep a heap of size k: push `(freq, num)` for each unique element, and whenever `len(minHeap) > k`, pop the minimum. The root is the least frequent candidate, so popping it discards exactly the element least likely to belong in the top k. A max-heap would expose the most frequent element and cannot efficiently remove the smallest.
- **Why min-heap, not max-heap:** with a size-k heap, the one element to evict is the smallest frequency; a min-heap puts that element at the top in `O(1)` and removes it in `O(log k)`. Python's `heapq` is a min-heap, which is exactly what is needed here; negating priorities would create a max-heap and make eviction awkward.
- **Tuple shape and tie-breaking:** store `(freq, num)` so comparison is by frequency first. If two elements tie in frequency, Python compares their `num` values; since `num` values are unique keys from `freqMap`, the tuple never falls through to an unorderable object, so no separate counter is needed here (unlike merge-k-lists where the payload is a `ListNode`). Ties in the final top k may be returned in any order, which the problem allows.
- **Why the single `if` is enough:** each iteration pushes exactly one entry, so the heap can grow to at most `k + 1`; one pop restores size `k`. No `while` loop is needed. At the end the heap holds k elements with the largest frequencies.
- **Iterate the frequency map, not the raw array:** pushing directly from `nums` would push the same number once per occurrence — e.g. `[1, 1, 1, 2, 2, 3]` with `k = 2` would push `1` three times and could fill both slots with duplicates, losing `2`. The frequency map has one entry per unique value with its full count, so the heap sees each candidate exactly once.
- **Common mistake — returning tuples instead of numbers:** `minHeap` contains `(freq, num)` pairs, so `[num for num in minHeap]` returns `[(3, 1), (2, 2)]`, not `[1, 2]`. Unpack the payload: `[num for freq, num in minHeap]`, or pop and take index `1`: `heapq.heappop(minHeap)[1]`. Match the return type to the problem (`list[int]` here).
- **Complexity:** building `freqMap` is `O(n)`; each of the `u` unique elements is pushed once and popped at most once in `O(log k)`, so total time is `O(n + u log k)` (worst-case `O(n log n)` when `k ≈ u`). Space is `O(u)` for the frequency map plus `O(k)` for the heap, i.e. `O(n)` worst case.
- **Alternatives and edge cases:** `collections.Counter` plus `heapq.nlargest(k, freqMap, key=freqMap.get)` is a compact alternative, and bucket sort by frequency can achieve `O(n)`; the size-k heap is the standard interview trade-off. Test `[1,1,1,2,2,3]`, `k=2` → `[1,2]` in any order; `k=1`; all elements identical; `k` equal to the number of unique values; negative numbers; and ties in frequency. Verify duplicate keys were not pushed multiple times and the result contains integers, not tuples.

## LeetCode 238: Product of Array Except Self

Problem: [Product of Array Except Self](./25-product-of-array-except-self/)

```python
product = 1
ans = [1] * len(nums)

for i, num in enumerate(nums):
    ans[i] = product        # product of everything left of i
    product *= num

product = 1

for i in range(len(nums) - 1, -1, -1):
    ans[i] *= product       # multiply by product of everything right of i
    product *= nums[i]

return ans
```

- **The decomposition:** every other index is either left of `i` or right of `i`, so `answer[i] = left_product[i] * right_product[i]`. Write the boundary products as `1` because the empty product is the multiplicative identity (`left[0] = 1`, `right[n-1] = 1`). For `[1, 2, 3, 4]`, left products are `1, 1, 2, 6`, right products are `24, 12, 4, 1`, and the answers are `24, 12, 8, 6`.
- **Two sweeps with running products:** the forward sweep stores the product of everything before `i` in `ans[i]`, then multiplies `nums[i]` in for the next index. The backward sweep starts with `product = 1`, multiplies `ans[i]` by the right-side product, then updates with `nums[i]`. Capture before update is essential: updating first puts `nums[i]` into both sides. Reset `product` to `1` before the backward sweep for the same reason; do not reuse the forward total or initialize to `0`.
- **O(1) extra space by reusing the output:** `ans` first holds the left products, then each slot is overwritten with `left[i] * right[i]` during the backward pass. Each index is read before its old value is overwritten, and only a scalar `product` is needed besides the required output array. Building a separate suffix array still works in `O(n)` time but uses `O(n)` extra space; the output array itself is not counted toward the follow-up's space bound.
- **Zeros come for free:** no division is used. A zero anywhere on a side makes that side's product `0`, which propagates naturally: `[0, 1, 2]` → `[2, 0, 0]` (only the zero's own index has no zero on either side), and `[0, 0, 3]` → `[0, 0, 0]`. The division approach would raise or require zero-count branches, and the problem forbids division anyway.
- **Reverse-loop boundary:** `range(len(nums) - 1, -1, -1)` includes both the last index and index `0`. `range(len(nums) - 1, 0, -1)` stops before `0`, leaving `ans[0]` with only its left product `1`; `range(len(nums) - 2, -1, -1)` skips the last index. `enumerate` handles the forward sweep cleanly.
- **Complexity and edge cases:** two linear passes, `O(n)` time; `O(1)` extra space beyond the `O(n)` output. Test `[1, 2, 3, 4]` → `[24, 12, 8, 6]`, `[0, 1, 2]` → `[2, 0, 0]`, `[0, 0, 3]` → `[0, 0, 0]`, `[a, b]` → `[b, a]`, negative values, and all ones; verify both passes capture before updating and the backward running product resets to `1`.

## LeetCode 875: Koko Eating Bananas

Problem: [Koko Eating Bananas](./26-koko-eating-bananas/)

```python
import math


class Solution:
    def minEatingSpeed(self, piles: list[int], h: int) -> int:
        maximum = max(piles)
        left = 1
        right = maximum
        best = maximum

        while left <= right:
            mid = (left + right) // 2          # integer candidate speed

            hours = 0
            for pile in piles:
                hours += math.ceil(pile / mid)  # partial hour counts as full

            if hours <= h:
                best = min(best, mid)           # record the speed, not hours
                right = mid - 1                 # feasible: try slower
            else:
                left = mid + 1                  # too slow: try faster

        return best
```

- **Binary-search the speed — each test tells you which way to go:** there is no formula for the speed, so pick a candidate `k` and simulate: each pile takes `ceil(pile / k)` hours (a partial hour still costs a full hour and cannot spill into the next pile), total = sum over piles. If total `<= h`, speed `mid` works. Since a faster speed can only take the same or fewer hours (`ceil(pile / k)` never rises with `k`), every faster speed also works — but we want the **minimum** speed, so no faster speed can beat `mid`: record `best = min(best, mid)` and move `right = mid - 1` to try something slower. If total `> h`, `mid` is too slow, and every slower speed would take at least as long: move `left = mid + 1` to try faster. Nothing faster or slower can surprise you in the other direction; that one-way behavior is the monotonicity property, and it is why we can discard half the speed range on every check.
- **Candidate range and bounds:** `left = 1` (speed 0 makes no progress) and `right = max(piles)` (at that speed every pile takes one hour, and faster than the largest pile cannot reduce any pile below one hour). `best` starts at `max(piles)`, which is feasible under the constraints `h >= len(piles)`, and is replaced by smaller feasible speeds. Use inclusive `while left <= right` so the final remaining candidate is tested rather than skipped.
- **Example and invariant:** for `[3, 6, 7, 11]`, `h = 8`, speed 3 takes `1 + 2 + 3 + 4 = 10` hours (too slow → go faster), speed 4 takes `1 + 2 + 2 + 3 = 8` (works → record 4 and look slower). At every step the unchosen half cannot contain a better answer, so when the pointers cross `best` is the minimum feasible speed.
- **Complexity — outer iterations times inner cost:** binary search over `1..max(piles)` takes `O(log(maxPile))` iterations, and each feasibility check scans all `n` piles in `O(n)`, so total time is `O(n log(maxPile))` — the costs multiply because the `O(n)` check runs inside each `O(log M)` iteration, it is not `O(n + log M)`. Extra space is `O(1)`. Testing speeds linearly would be `O(n · maxPile)`.
- **Common mistake — non-integer midpoint:** `mid = (left + right) / 2` gives a float. In a value-based search that can make `best` fractional, and `right = mid - 1` / `left = mid + 1` become fractional bounds. Always use `mid = (left + right) // 2` (or `left + (right - left) // 2`).
- **Common mistake — recording hours instead of speed:** `best = min(best, hours)` compares total hours against candidate speeds, wrong units. The answer is a speed, so record `best = min(best, mid)`. Similarly, updating the pointer direction based on the wrong comparison (`hours <= h` is feasible → go slower) flips the answer.
- **Ceiling detail and optional tweaks:** the ceiling is per pile — `ceil(30 / 18) + ceil(11 / 18) + ... = 2 + 1 + 2 + 1 + 2 = 8`, not `ceil(88 / 18)`. `math.ceil(pile / mid)` works for the constraints; `(pile + mid - 1) // mid` avoids float division entirely and removes the `math` import. Breaking the loop once `hours > h` is a constant-factor optimization only.
- **Check next time:** test `[3, 6, 7, 11]`, `h = 8` → `4`; `[30, 11, 23, 4, 20]`, `h = 5` → `30`; same piles with `h = 6` → `23`; a single pile; all piles equal; `h == len(piles)` (answer is max pile); verify `//` for `mid`, `best` records `mid` not `hours`, feasible moves `right = mid - 1`, and the inclusive loop tests the last candidate.

## LeetCode 125: Valid Palindrome

Problem: [Valid Palindrome](./27-valid-palindrome/)

```python
left = 0
n = len(s)
right = n - 1

while left < right:
    while left < n and not s[left].isalnum():
        left += 1

    while right >= 0 and not s[right].isalnum():
        right -= 1

    if left < n and right >= 0 and left < right and s[left].lower() != s[right].lower():
        return False

    left += 1
    right -= 1

return True
```

- **Two pointers instead of clean-and-reverse:** a palindrome compares the first relevant character with the last, the second with the second-last, and so on. Building a filtered lowercase copy and reversing it is `O(n)` time but `O(n)` extra space. Advancing `left` and `right` inward and skipping ignored characters does the same comparisons in the original string with `O(n)` time and `O(1)` extra space.
- **Skip before comparing, and skip on both ends:** alphanumeric means letters **and digits**; use `isalnum()` (not `isalpha()`, which drops numbers). Before each comparison, advance `left` past non-alphanumeric characters and retreat `right` past them; otherwise punctuation and spaces get compared as if they mattered (`"a, a"` would fail). Compare with `.lower()` on both sides so case differences disappear (`"Aa"` is a palindrome), then move both pointers inward.
- **Boundary checks in the skip loops:** `left` can walk past the end and `right` can fall below 0, especially for an all-punctuation string like `","` or `".,"`. The skip loops must guard `left < n` and `right >= 0`, and the comparison should also check `left < n and right >= 0 and left < right` before indexing. Without these checks Python raises `IndexError` or silently wraps a negative index. An alternative is bounding each skip by the opposite pointer (`while left < right and not ...`) and breaking when `left >= right`.
- **Loop condition `left < right`, not `<=`:** when both pointers meet, the remaining center character matches itself — there is no pair left to check. Stop once the pointers cross; the strict condition also avoids an unnecessary self-comparison. For `" "` or `"."`, all punctuation is skipped and the function returns `True` for the empty filtered string.
- **Move both pointers after a successful comparison:** forgetting `left += 1` and `right -= 1` leaves the loop on the same matching pair forever. If a mismatch is found, return `False` immediately; only return `True` after the loop ends without mismatch.
- **Common slips:** misspelling `isalnum` (e.g. `isalphanum` raises `AttributeError`), using `isalpha` so digits are skipped, lowercasing only one side, comparing before skipping, or forgetting the bounds inside either skip loop.
- **Complexity and edge cases:** `O(n)` time because each pointer moves only inward and visits each character at most once; `O(1)` extra space. Test `"A man, a plan, a canal: Panama"` → `True`, `"race a car"` → `False`, `" "` → `True`, `".,"` → `True`, `"a..a"` → `True`, `"a..b"` → `False`, `"Aa"` → `True`, `"0P0"` → `True`, `"0P"` → `False`; verify skip bounds and `isalnum` spelling.

## LeetCode 104: Maximum Depth of Binary Tree

Problem: [Maximum Depth of Binary Tree](./28-maximum-depth-of-binary-tree/)

```python
def dfs(node: TreeNode | None) -> int:
    if not node:
        return 0

    return 1 + max(dfs(node.left), dfs(node.right))

return dfs(root)
```

- **Depth means nodes, not edges:** an empty tree has depth `0`, a leaf has depth `1`, and a three-node path has depth `3` even though it has only two edges. Rename `dfs(node)` mentally as "height of the subtree rooted at `node`"; the root's subtree height is the tree's maximum depth.
- **Why the base case returns `0`:** an empty subtree has no nodes, so it must contribute no depth. With `depth(None) = 0`, a leaf evaluates `1 + max(0, 0) = 1`, a one-child node evaluates `1 + max(0, h) = 1 + h`, and a two-child node evaluates `1 + max(left_height, right_height)`. The null base case absorbs both leaf and one-child cases, so no separate branches are needed. Returning `1` for `None` would count an empty child as a node and make every depth off by one.
- **Postorder DFS recurrence:** a node cannot answer until both children return their heights, so the calls run left, then right, then combine at the parent with `1 + max(left, right)`. The `+1` counts the current node; it belongs inside every non-null call, including the root's. Do not add another `+1` in `return dfs(root)` — the root is not special.
- **`if not node` vs. `if node is None`:** both work because a `TreeNode` is truthy; `is None` is more explicit about the base case and avoids relying on an object's boolean value.
- **Complexity and alternatives:** every node is visited once, so time is `O(n)`. The recursion stack holds at most the tree height: `O(log n)` for a balanced tree, `O(n)` for a skewed one. BFS level counting or an iterative stack can achieve `O(n)` time with explicit `O(n)` space instead of recursion.
- **Check next time:** test empty tree → `0`, single node → `1`, `[3, 9, 20, null, null, 15, 7]` → `3`, `[1, null, 2]` → `2`, a long left-only or right-only chain, and a balanced tree; verify the empty base returns `0`, each node adds exactly `1`, both child depths are compared with `max`, and the root is not counted twice.

## LeetCode 226: Invert Binary Tree

Problem: [Invert Binary Tree](./29-invert-binary-tree/)

```python
class Solution:
    def invertTree(self, root: TreeNode | None) -> TreeNode | None:
        if not root:
            return None

        root.left, root.right = root.right, root.left
        self.invertTree(root.left)
        self.invertTree(root.right)

        return root
```

- **Inversion is a local pointer swap applied everywhere:** at each node, exchange its `left` and `right` child pointers, then recursively invert both subtrees. The node objects and values do not move; only the pointers change. Swapping root values instead would leave the deeper structure unmirrored. The root object stays the same, so returning `root` at the end is correct.
- **Base case stops before dereferencing `None`:** `if not root: return None` handles an empty tree and intercepts every null child so the code never accesses `left`/`right` on `None`. A leaf swaps `None` with `None` and its two recursive calls immediately return `None`; no separate leaf branch is needed. `if root is None` is an explicit alternative.
- **Swap order and simultaneous assignment:** `root.left, root.right = root.right, root.left` evaluates the right-hand side before assigning, so both original children are preserved. Writing `root.left = root.right` followed by `root.right = root.left` would overwrite the original left pointer and attach the same subtree to both sides. Swap-before-recurse (preorder) and recurse-before-swap (postorder) both produce the mirror, as long as both subtrees are processed.
- **Recurse on both new children:** after the swap, `root.left` is the old right subtree and `root.right` is the old left subtree; calling `invertTree` on both mirrors each. Forgetting one side leaves half the tree uninverted.
- **Complexity and alternatives:** each node is visited once, so time is `O(n)`; recursion stack is `O(h)`, where `h` is tree height (`O(log n)` balanced, `O(n)` skewed). A BFS queue or explicit stack can invert iteratively in `O(n)` time and `O(n)` space.
- **Check next time:** test `root = None` → `None`, a single node → itself, `[2, 1, 3]` → `[2, 3, 1]`, `[4, 2, 7, 1, 3, 6, 9]` → `[4, 7, 2, 9, 6, 3, 1]`, and left-only/right-only chains; verify both subtrees are recursed, the tuple swap preserves both children, the base case stops on `None`, and the original `root` is returned.

## LeetCode 543: Diameter of Binary Tree

Problem: [Diameter of Binary Tree](./30-diameter-of-binary-tree/)

**Version 1 — global/nonlocal maximum:**

```python
from typing import Optional


class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
        maximum = 0

        def dfs(node: Optional[TreeNode]) -> int:
            if not node:
                return 0

            nonlocal maximum
            leftDepth = dfs(node.left)
            rightDepth = dfs(node.right)

            maximum = max(maximum, leftDepth + rightDepth)

            return 1 + max(leftDepth, rightDepth)

        dfs(root)
        return maximum
```

**Version 2 — return both height and subtree best (pure, no shared state):**

```python
def dfs(node: Optional[TreeNode]) -> tuple[int, int]:
    if not node:
        return (0, 0)

    leftDepth, leftBest = dfs(node.left)
    rightDepth, rightBest = dfs(node.right)

    depth = 1 + max(leftDepth, rightDepth)
    best = max(leftDepth + rightDepth, leftBest, rightBest)

    return (depth, best)

_, maxPathLength = dfs(root)
return maxPathLength
```

- **Two different jobs in one DFS:** each node must (1) update the answer using the longest path that **turns** at this node — `leftDepth + rightDepth` — and (2) return to its parent only the height of its deeper subtree — `1 + max(leftDepth, rightDepth)`. The parent needs a one-sided downward height so it can extend a path through itself; it cannot use a path that already bends on both sides. Confusing the returned height with the overall answer is the central mistake.
- **Why the candidate is `leftDepth + rightDepth` with no `+1`:** diameter is measured in **edges**. The two child calls return heights measured in nodes, which from the current node's perspective are exactly the edge counts down the left and right sides. A path turning at the current node goes down the left side and down the right side, so its length is the sum of those two edge counts. The current node is the turning point, not an edge — adding `1` there counts a node and overcounts every diameter. For `[1, 2, 3, 4, 5]`, the root gets left depth `2` and right depth `1`, candidate `3`, which is the answer.
- **Why the return is `1 + max(leftDepth, rightDepth)`:** when returning to the parent, the path can only continue down **one** side of this node. Choose the deeper child (`max`), then add `1` for the current node in the height of this subtree. In Version 1 the root's returned height is computed but unused; the answer comes from `maximum`. In Version 2 the root discards the height component (`_`) and takes `maxPathLength`.
- **Base case and single node:** in Version 1 `None` returns `0`; in Version 2 `None` returns `(0, 0)` — height `0`, best path `0`. A leaf has `leftDepth = 0, rightDepth = 0`, candidate `0`, and returns height `1`. A single-node tree correctly returns `0` because it has no edges. This matches the maximum-depth base case where an empty subtree contributes `0`.
- **Version 1 — `nonlocal maximum`:** `maximum` is defined outside the nested `dfs`; assigning to it inside requires `nonlocal maximum` (otherwise Python treats it as a new local and raises `UnboundLocalError`). Initialize it to `0` since a diameter is non-negative. Call `dfs(root)` for its side effect of updating `maximum`, then return `maximum` — not the height returned by `dfs(root)`.
- **Version 2 — no global state:** each call returns `(height, best_diameter_in_subtree)`: combine the two children with `best = max(leftDepth + rightDepth, leftBest, rightBest)` and return `(1 + max(leftDepth, rightDepth), best)`. The path is considered in exactly one of three places: turns at this node (`leftDepth + rightDepth`), lies wholly in the left subtree (`leftBest`), or lies wholly in the right subtree (`rightBest`). No `nonlocal` or outer variable is needed, so each call is pure and the contract is explicit; the cost is a small constant tuple allocation per node. Same `O(n)` time and `O(h)` stack. Annotate the return type as `tuple[int, int]` rather than `[int, int]`; `[int, int]` is not a proper Python type annotation, even though returning a list works at runtime.
- **Why bottom-up avoids `O(n²)`:** checking every node by recomputing both subtree heights from scratch repeats work, worst case `O(n²)` on a skewed tree. Returning each child's height once and reusing it at the parent visits every node once: `O(n)` time, `O(h)` recursion stack (`O(log n)` balanced, `O(n)` skewed). An iterative postorder stack can avoid recursion at `O(n)` space.
- **Check next time:** test both versions on `root = None` → `0`, single node → `0`, `[1, 2, 3, 4, 5]` → `3`, `[1, 2]` → `1`, a left-only chain → `n - 1`, `[1, 2, 3, 4, 5, 6, 7]` → `4` (perfect binary tree, path leaf → root → leaf has 4 edges); verify the max path may not pass through the root, the candidate has no `+1`, the return has `1 + max`, and Version 1 returns `maximum` while Version 2 returns the second tuple component rather than `dfs(root)`'s height.

## LeetCode 567: Permutation in String

Problem: [Permutation in String](./33-permutation-in-string/)

```python
from collections import defaultdict


class Solution:
    def isMapEqual(self, m1: dict[str, int], m2: dict[str, int]) -> bool:
        if len(m1) != len(m2):
            return False

        for char, freq in m1.items():
            if m2.get(char, 0) != freq:
                return False

        return True

    def checkInclusion(self, s1: str, s2: str) -> bool:
        if len(s1) > len(s2):
            return False

        s1Map = defaultdict(int)
        windowMap = defaultdict(int)

        for char in s1:
            s1Map[char] += 1

        windowSize = len(s1)
        for right in range(windowSize):
            windowMap[s2[right]] += 1

        if self.isMapEqual(s1Map, windowMap):
            return True

        right = windowSize
        n = len(s2)

        while right < n:
            windowMap[s2[right]] += 1
            windowMap[s2[right - windowSize]] -= 1

            if windowMap[s2[right - windowSize]] == 0:
                del windowMap[s2[right - windowSize]]

            if self.isMapEqual(s1Map, windowMap):
                return True

            right += 1

        return False
```

- **Read the problem correctly — contiguous substring, not scattered characters:** my first interpretation treated `s2` as containing `s1`'s characters anywhere (a subsequence/whole-string condition), which led toward an "at least these frequencies" check. But a permutation of `s1` has exactly `len(s1)` characters and must occupy consecutive positions in `s2`, so the task is a fixed-size sliding window with **exact** frequency equality (`s1 = "ab"`, `s2 = "eidboaoo"`: both characters exist but never in one window → `False`).
- **Fixed-size window mechanics:** first reject `len(s1) > len(s2)` (`False`; also guarantees the initial window fill stays in bounds). Build `s1Map`, fill the first window `s2[0:windowSize]`, and compare. Then set `right = windowSize` (the first character that has not entered yet); each slide adds `s2[right]` and removes the character leaving on the left at index `right - windowSize`. Compare after every update; return `True` on any exact match, `False` only after the loop ends.
- **Exact map-equality helper:** check `len(m1) != len(m2)` first (number of distinct keys), then iterate one map and compare `m2.get(char, 0)` with `freq`. Equal distinct-key count plus matching values on every key means the maps are equal; `.get(char, 0)` treats a missing key as count `0` without mutating `m2` (unlike `defaultdict` bracket access, which would insert a zero entry). Define it as a method with `self` and call `self.isMapEqual(...)`; forgetting `self` in the signature is a common Python slip.
- **Common mistake — zero-frequency keys:** when the outgoing character's count drops to `0`, delete it with `del windowMap[char]`. A leftover zero entry stays in the dictionary, so `len(windowMap)` includes a stale key and the length check reports unequal maps even when all real counts match.
- **Common mistake — returning too early:** if the first window (or any single window) does not match, do **not** return `False`; more windows remain. Return `False` only after all windows are checked, and return `True` only when `isMapEqual` succeeds. Returning `True` on a mismatch or `False` on the first miss both break the search.
- **Common mistake — loop never advances:** the `while right < n` loop needs `right += 1` at the end; forgetting it causes an infinite loop. Using `for right in range(windowSize, n)` removes that risk; otherwise always verify the loop control variable changes on every path.
- **Complexity:** building `s1Map` and the first window is `O(len(s1))`; each of the `O(n)` windows does `O(1)` expected dict updates plus a comparison over at most the alphabet size `k` (≤ 26 for lowercase English). Total `O(n · k)`, which is `O(n)` for the fixed alphabet; extra space `O(k)`, effectively `O(1)` here.
- **Check next time:** test `s1 = "ab"`, `s2 = "eidbaooo"` → `True` (`"ba"` window); `s1 = "ab"`, `s2 = "eidboaoo"` → `False`; `s1` longer than `s2` → `False`; equal lengths; single-character strings; repeated letters (`"aab"` / `"aba"`); verify zero-count keys are deleted, the loop continues after a failed window, `right` advances, `self.isMapEqual` is called with `self`, and `False` is returned only after all windows.

## LeetCode 167: Two Sum II — Input Array Is Sorted

Problem: [Two Sum II - Input Array Is Sorted](./34-two-sum-ii-input-array-is-sorted/)

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        left = 0
        right = len(numbers) - 1

        while left < right:
            total = numbers[left] + numbers[right]

            if total == target:
                return [left + 1, right + 1]
            elif total < target:
                left += 1
            else:
                right -= 1

        return []
```

- **Why not binary search each complement:** for each `numbers[i]`, the needed partner is `target - numbers[i]`. Because the array is sorted, one could binary-search for that complement to the right — `O(log n)` per index, so `n` candidates × `log n` = `O(n log n)` time (`O(1)` space). Two pointers do it in one linear inward sweep, `O(n)` time.
- **Why not hash map:** the classic Two Sum map is `O(n)` time but `O(n)` space, which violates this problem's constant-extra-space requirement. Sorted order is the extra structure that lets two pointers replace the map.
- **Squeezing logic:** at `left` and `right`, if `total < target`, every pairing of `numbers[left]` with an index `k < right` has `numbers[k] <= numbers[right]`, so its sum is also `< target`; `left` can be discarded (`left += 1`). If `total > target`, every pairing of `numbers[right]` with an index `k > left` has `numbers[k] >= numbers[left]`, so its sum is also `> target`; `right` can be discarded (`right -= 1`). Each move permanently removes one candidate index.
- **Loop condition and return indices:** use `while left < right`, not `<=`, because the same element cannot be used twice (`left == right` would pair an element with itself). The array is 0-indexed in Python but output is **1-based**, hence `[left + 1, right + 1]`. The final `return []` is a defensive fallback; the problem guarantees a solution.
- **Complexity and edge cases:** `O(n)` time — each pointer moves inward and the window shrinks by one per iteration, at most `n - 1` iterations — and `O(1)` extra space. Duplicates are fine (`[3, 3]`, `6` → `[1, 2]`); negatives work (`[-1, 0]`, `-1` → `[1, 2]`). Test `[2, 7, 11, 15]`, `9` → `[1, 2]`; `[2, 3, 4]`, `6` → `[1, 3]`; `[-1, 0]`, `-1` → `[1, 2]`; and verify the `left < right` guard and 1-based conversion.

## LeetCode 100: Same Tree

Problem: [Same Tree](./35-same-tree/)

```python
class Solution:
    def isSameTree(self, p: TreeNode | None, q: TreeNode | None) -> bool:
        if not p and not q:
            return True

        if not p or not q:
            return False

        return (
            p.val == q.val
            and self.isSameTree(p.left, q.left)
            and self.isSameTree(p.right, q.right)
        )
```

**What “same” means:** same shape **and** same value at every corresponding position. It is structural equality, not `p is q` (object identity). Matching values alone are not enough if one tree has a child where the other has `None`.

**Step 1 — handle `None` with two ordered guards:**

```python
if not p and not q:      # both empty -> equal
    return True

if not p or not q:       # only one empty -> not equal
    return False
```

```text
p       q        outcome
None    None     True    (first guard)
None    node     False   (second guard)
node    None     False   (second guard)
node    node     continue to value comparison
```

- **Why the order matters:** the first guard handles both-`None` and returns. Once execution passes it, both-`None` is impossible, so `not p or not q` means **exactly one** side is `None` → structural mismatch → `False`.
- **If the order is reversed:** putting the `or` guard first would reject two empty trees (`False`) instead of returning `True`. Both guards must also run before `p.val`/`q.val`, or one side may be dereferenced.
- **Compact equivalent:** `if p is None or q is None: return p is q` — both `None` gives `True`, one `None` gives `False`. The explicit pair makes the reasoning clearer.

**Step 2 — both nodes exist, compare and recurse:**

```python
return (
    p.val == q.val
    and self.isSameTree(p.left, q.left)
    and self.isSameTree(p.right, q.right)
)
```

- `and` short-circuits: return `True` only if the values match **and** the left subtrees match **and** the right subtrees match.
- Pair matching positions: `left` with `left`, `right` with `right`. Comparing left with right checks mirror symmetry, not sameness.

**Where the recursion comes from:** first write what “same” means for one pair of nodes — compare their values. Then notice the exact same comparison must be repeated for `(p.left, q.left)` and `(p.right, q.right)`. That repetition is the signal to call the function recursively on smaller subproblems instead of duplicating the comparison code by hand. The `None` guards are the base cases that stop the recursion; the recursive calls handle arbitrary depth.

**Cost:** `O(n)` time over corresponding nodes (each pair checked once); `O(h)` recursion stack for tree height; no extra structures.

**Check next time:**

```text
(None, None)                    -> True
(None, node) / (node, None)     -> False
[1, 2, 3] vs [1, 2, 3]         -> True
[1, 2, 1] vs [1, 1, 2]         -> False   (same shape, values swapped)
[1, 2]    vs [1, None, 2]      -> False   (same values, different shape)
[1, 2, 3] vs [1, 3, 2]         -> False   (left/right shapes swapped)
single node, same/different value -> True / False
```

## LeetCode 3: Longest Substring Without Repeating Characters

Problem: [Longest Substring Without Repeating Characters](./31-longest-substring-without-repeating-characters/)

```python
from collections import defaultdict


class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        freqMap = defaultdict(int)

        left = 0
        right = 0
        n = len(s)
        longest = 0

        while right < n:
            freqMap[s[right]] += 1

            if freqMap[s[right]] > 1:
                while left < n and freqMap[s[right]] > 1:
                    freqMap[s[left]] -= 1
                    left += 1

            longest = max(longest, right - left + 1)

            right += 1

        return longest
```

**Idea — keep a valid window instead of restarting:** brute force checks every substring and repeats the overlapping middle chunk for each starting index. Keep the current window `s[left..right]` with a frequency map instead. Expand `right`; if adding `s[right]` creates a duplicate, shrink from `left` until the duplicate is gone, then update `longest` with `right - left + 1` (both indices inclusive).

**Steps per outer iteration:**

1. Add `s[right]` to `freqMap`: `freqMap[s[right]] += 1`.
2. While `freqMap[s[right]] > 1`: decrement `freqMap[s[left]]` and increment `left`.
3. Update `longest = max(longest, right - left + 1)` — only after shrinking.
4. Advance `right += 1`.

**Why only the entering character can become duplicated:**

- Before the add, the window is valid, so every count is `0` or `1`.
- Adding `s[right]` can only increase that character's count; no other frequency changed.
- Therefore check only `freqMap[s[right]] > 1` — no need to scan the whole map.
- Use `while`, not `if`: several old characters may need to leave before the previous occurrence of `s[right]` leaves too.

**Length and timing:**

- Use `right - left + 1`, not `right - left`: both ends are inclusive.
- Update `longest` **after** shrinking; before shrinking the window may still contain the duplicate.
- Initialize `longest = 0`; lengths are non-negative, and an empty string returns `0`.

**Why the nested loop is still `O(n)`:**

```text
true O(n²):  outer n iterations × inner n iterations = n * n = O(n²)
this code:   outer right moves ≤ n steps
             inner left moves ≤ n steps total across the whole run
             total = O(n) + O(n) = O(n)
```

`left` starts at `0` and only moves forward — it never resets per outer iteration. Each character enters the map once and leaves at most once. Nested loops multiply only when the inner loop restarts from scratch each time; here its total work across all outer iterations is bounded by `n`. Space is `O(k)` for the frequency map (`k ≤ n`; for a fixed alphabet, effectively `O(1)`).

**Why not jump `left = right` or clear the map on a duplicate:** that throws away the valid suffix after the previous occurrence. For `"abca"`, when the second `a` arrives, removing just the old `a` leaves `"bca"` (length 3); jumping to the new `a` leaves length 1. Shrinking one step at a time finds exactly `left = previous_occurrence + 1`.

**Common mistakes:**

- Forgetting `right += 1` → infinite loop.
- Starting `right` at the last index instead of `0`.
- Updating `longest` before shrinking → counts invalid windows.
- Using `if` instead of `while` → not enough characters removed.
- Forgetting `left += 1` after decrementing the outgoing frequency → infinite shrink loop.
- Forgetting the defensive `left < n` guard; the duplicate disappears before `left` passes `right`, so `left ≤ right < n`.
- Starting `longest` negative or at `1` (breaks empty/single-character cases).
- Alternative: a last-position map `char -> last index` lets you jump `left = max(left, last[char] + 1)` without the shrink loop.

**Check next time:**

```text
"abcabcbb" -> 3
"bbbbb"    -> 1
"pwwkew"   -> 3   (substring, not subsequence)
""         -> 0
all unique -> len(s)
"abba"     -> 2
```

Verify `longest` updates after shrinking, `right` advances each iteration, `left` only moves forward, and the inner loop performs at most `n` removals total.

## LeetCode 215: Kth Largest Element in an Array

Problem: [Kth Largest Element in an Array](./38-kth-largest-element-in-an-array/)

```python
import heapq


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        minheap = []

        for num in nums:
            heapq.heappush(minheap, num)
            if len(minheap) > k:
                heapq.heappop(minheap)

        return minheap[0] if minheap else -1
```

- **Approach — bounded min-heap of size `k`:** sorting gives the kth largest at `sorted(nums)[-k]` in `O(n log n)`, but orders everything. Keep only the `k` best candidates: push each number; whenever the heap exceeds `k`, pop its smallest element. The heap ends with the `k` largest values, and its root is the smallest of those — the kth largest. Use a **min-heap** even though we want the largest, because the value we must evict is the smallest; a max-heap exposes the largest and would remove the wrong end.
- **Mistake — using `set(nums)` conflates kth largest with kth largest distinct:** the statement says kth largest in **sorted order**, not kth largest distinct. Duplicates occupy separate sorted positions. For `[3, 3, 2, 1]`, `k = 2`: sorted order `[3, 3, 2, 1]` gives `3`, while deduplicating to `[3, 2, 1]` gives `2`. Iterate over `nums` directly so duplicates take their own heap slots; only deduplicate if the problem explicitly asks for distinct elements.
- **Common mistake — returning `minheap[-1]` instead of `minheap[0]`:** the min-heap root (the kth largest) is index `0`; index `-1` is just some last internal slot and has no rank meaning. Return `minheap[0]`.
- **Common mistake — confusing heap direction / eviction:** for the k largest keep a min-heap and pop the minimum when size exceeds `k`; for k smallest keep a max-heap. The `if len(minheap) > k` (not `while`) is sufficient because each iteration adds one element, so size is at most `k + 1`.
- **Empty fallback `-1`:** constraints guarantee `1 <= k <= len(nums)`, so the heap is never empty on valid input. The guard is defensive only; note `-1` can be a valid answer with negative numbers, so real production code might raise on empty instead.
- **Complexity:** `O(n log k)` time — `n` pushes each `O(log k)` plus up to `n - k` pops each `O(log k)` — and `O(k)` space for the heap. Sorting is `O(n log n)`; quickselect averages `O(n)` time but can degrade to `O(n²)` worst case.
- **Check next time:** `[3, 2, 1, 5, 6, 4]`, `k = 2` → `5`; `[3, 2, 3, 1, 2, 4, 5, 5, 6]`, `k = 4` → `4` (duplicates count); `[3, 3, 3]`, `k = 2` → `3`; `k = 1` → maximum; `k = n` → minimum; negative values; and verify the set was not used, the root is `minheap[0]`, and `len > k` pops exactly one.

## LeetCode 295: Find Median from Data Stream

Problem: [Find Median from Data Stream](./37-find-median-from-data-stream/)

```python
import heapq


class MedianFinder:
    def __init__(self):
        self.maxHeap = []   # lower half, stored negated
        self.minHeap = []   # upper half

    def addNum(self, num: int) -> None:
        heapq.heappush(self.maxHeap, -num)

        maxNum = -heapq.heappop(self.maxHeap)
        heapq.heappush(self.minHeap, maxNum)

        while len(self.maxHeap) < len(self.minHeap):
            minVal = heapq.heappop(self.minHeap)
            heapq.heappush(self.maxHeap, -minVal)

    def findMedian(self) -> float:
        if len(self.maxHeap) == len(self.minHeap):
            return (-self.maxHeap[0] + self.minHeap[0]) / 2

        return -self.maxHeap[0]
```

**State and invariants:**

- `maxHeap` = lower half (max-heap via negation); `minHeap` = upper half (normal min-heap).
- **Ordering:** every value in `maxHeap` is `<=` every value in `minHeap` (`-maxHeap[0] <= minHeap[0]`).
- **Size:** `len(maxHeap) == len(minHeap)` (even) or `len(maxHeap) == len(minHeap) + 1` (odd). The extra value in `maxHeap` is the median on odd counts.

**Insertion flow — why push left, move its max right, then maybe move right's min back:**

1. Push `-num` into `maxHeap`.
2. Pop `maxHeap`'s logical maximum (`-heappop(maxHeap)`) and push it into `minHeap`.
3. If `minHeap` is now larger, pop its minimum and push it back into `maxHeap`.

**Two separate reasons for these moves:**

- **Reason 1 — create and maintain the two halves; don't pile everything into one heap.** Starting from empty with `2`, pushing to `maxHeap` then moving its max to `minHeap` seeds the upper half, and the size rebalance moves it back so `left` holds the odd median (`left = [2]`, `right = []`). Without the cross-move, every value would stay in `maxHeap`, leaving `minHeap` empty and no lower/upper boundary.
- **Reason 2 — restore ordering when a new value belongs in the upper half.** With `2`, `3`, `4` added in order:

  ```text
  add 2: left [2]        right []      -> push 2 right, right bigger -> move 2 back left
  add 3: left [2,3] -> move max 3 -> right [3]       -> left [2] | right [3]    median 2.5
  add 4: left [2,4] -> move max 4 -> right [3,4]     -> right bigger -> move min 3 back
         final left [2,3] (root 3) | right [4]        -> median 3
  ```

  Moving the maximum from `left` to `right` is the ordering correction: the new value might be too large for the lower half, and the largest lower-half value is the one that can violate `left <= right`. Moving the minimum back from `right` when `right` is larger restores the size invariant.

**Median query:**

- Even count (`len` equal): `(max(left) + min(right)) / 2` = `(-maxHeap[0] + minHeap[0]) / 2`.
- Odd count (`left` larger by one): `max(left)` = `-maxHeap[0]`.
- Both are `O(1)` root peeks; no re-sorting.

**Common mistakes / minor symbols:**

- **Forgetting negation on `maxHeap`:** Python `heapq` is a min-heap. Store `-num` on push, negate again on pop (`-heapq.heappop(maxHeap)`), and negate on peek (`-maxHeap[0]`). One missing sign breaks both heap direction and the median value.
- **Dropping the rebalance step:** if `minHeap` ends up larger than `maxHeap`, the odd median is in the wrong heap. `while len(maxHeap) < len(minHeap)` runs at most once under the invariant; an `if` is also sufficient.
- **Trying to choose the heap with `num <= root` instead of the push/pop path:** that introduces extra cases; always push to `maxHeap`, move its max to `minHeap`, then rebalance sizes.
- **Unused fields:** `self.counter` was not needed; plain heaps are enough. `addNum` returns `None`; `findMedian` returns a `float` (use `/ 2`).
- **Missing `heapq` import / wrong method names:** `__init__`, `addNum`, `findMedian` are fixed by the problem.

**Complexity:** each `addNum` does a constant number of `O(log n)` heap pushes/pops → `O(log n)`; each `findMedian` is `O(1)` root access; total space `O(n)`. This beats re-sorting the stream on every query (`O(n log n)` per median) and supports streaming input.

**Check next time:** test adding `[1, 2]` → medians `1`, `1.5`; then `3` → `2`; duplicates and negative values; verify the ordering and size invariants after every insertion, `addNum` returns `None`, and all signs on `maxHeap` operations are present.

## LeetCode 424: Longest Repeating Character Replacement

Problem: [Longest Repeating Character Replacement](./32-longest-repeating-character-replacement/)

```python
from collections import defaultdict


class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        mostFreq = 0
        n = len(s)
        left = right = 0
        freqMap = defaultdict(int)
        longest = 0

        while right < n:
            freqMap[s[right]] += 1
            mostFreq = max(mostFreq, freqMap[s[right]])

            size = right - left + 1
            if size - mostFreq <= k:
                longest = max(longest, size)

            while right - left + 1 - mostFreq > k:
                freqMap[s[left]] -= 1
                # mostFreq = max(mostFreq, freqMap[s[left]])  # no effect: reduced count <= old max
                left += 1

            right += 1

        return longest
```

**Core budget idea:**

- For a window of length `L`, keep its most frequent character (`f` copies) and replace every other character with it.
- Minimum replacements needed = `L - f = window_size - mostFreq`.
- Window is feasible iff `window_size - mostFreq <= k` — equality is allowed because we can perform **at most** `k` operations.
- The most frequent character is always the cheapest target: targeting a less frequent character only increases `L - f`. Example `AAABB`, `k = 2`: keep 3 A's, replace 2 B's → `AAAAA`, length 5.

**Sliding window steps:**

1. Expand: add `s[right]` to `freqMap`.
2. Update `mostFreq = max(mostFreq, freqMap[s[right]])`.
3. Compute `size = right - left + 1`; if `size - mostFreq <= k`, record `longest = max(longest, size)`.
4. While `right - left + 1 - mostFreq > k`, decrement `freqMap[s[left]]` and advance `left`.
5. Advance `right += 1`; return `longest` (initialized to `0`).

**Why `mostFreq` is not reduced when shrinking — the subtle part:**

- On expansion, only `s[right]`'s count changed; no other character can become the new maximum, so checking its count is enough.
- On shrinking, counts only decrease; lowering a frequency can never create a larger maximum. Writing `mostFreq = max(mostFreq, freqMap[s[left]])` inside the shrink loop is a no-op — the reduced count cannot beat the stored maximum.
- `mostFreq` becomes a **historical maximum**, not necessarily the exact maximum of the current window. That is still safe for the answer: if stale `mostFreq` lets a window pass `size - mostFreq <= k`, that window's length cannot exceed an earlier valid window's length that achieved that `mostFreq`.
  - Example `s = "AAB"`, `k = 0`: after `"AA"`, `mostFreq = 2`, `longest = 2`. Adding `B` gives `"AAB"` (`3 - 2 = 1 > 0`), remove left `A` → `"AB"` (`2 - 2 = 0` passes, but `"AB"` isn't truly valid). Its length `2` was already achieved by valid `"AA"`, so `longest` is not overestimated.
  - If every window must be strictly valid, recompute `max(freqMap.values())` when shrinking; scanning 26 uppercase keys is `O(26 * n) = O(n)` with an extra constant, while historical `mostFreq` avoids that scan.

**Why it is `O(n)`:** `right` visits each index once and `left` only moves forward, at most `n` steps total; each step does `O(1)` map work. Space is `O(alphabet)` — effectively `O(1)` for 26 uppercase English letters. Brute force generates all substrings and recounts frequencies, `O(n²)`.

**Common mistakes:** using `< k` instead of `<= k` (equality is feasible); spending budget on the most frequent character instead of replacing the outliers; forgetting to update `mostFreq` when `s[right]` enters; trying to lower `mostFreq` on shrink (or recomputing it unnecessarily for the historical-max approach); forgetting `right += 1`; forgetting `left += 1` while shrinking; and not tracking the maximum length.

**Check next time:** test `"ABAB"`, `k = 2` → `4`; `"AABABBA"`, `k = 1` → `4`; `"AAAB"`, `k = 1` → `4` (replace one outlier); `"ABCD"`, `k = 0` → `1`; all one character → `len(s)`; single character; and verify the `<= k` boundary, the historical `mostFreq` behavior, and both pointer increments.

## LeetCode 102: Binary Tree Level Order Traversal

Problem: [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

```python
import collections


class Solution:
    def levelOrder(self, root: TreeNode | None) -> list[list[int]]:
        if not root:
            return []

        q = collections.deque()
        q.append(root)
        ans = []

        while q:
            level = []
            levelNodesCount = len(q)

            for i in range(levelNodesCount):
                node = q.popleft()
                level.append(node.val)

                if node.left:
                    q.append(node.left)
                if node.right:
                    q.append(node.right)

            ans.append(level)

        return ans
```

**BFS/level grouping:**

- Queue starts with `root`; BFS visits nodes level by level.
- At the start of each level, record `levelNodesCount = len(q)` **before** pushing children. Process exactly that many nodes in the `for` loop — those are the current level.
- As each node is popped, record its value in `level` and append its existing children to the back of the queue. Those children are not read until the next `while` iteration.
- After finishing the level, `ans.append(level)` and continue until the queue is empty.

**Why snapshot the queue size:** once you push children while processing the current level, the queue mixes current-level siblings and next-level children. The pre-recorded count tells you where the current level ends; calling `len(q)` dynamically inside the loop would swallow the next level.

**Nuances and common mistakes:**

- **Append `node.val`, not `node`:** return type is `list[list[int]]`; `level.append(node)` stores a `TreeNode` object, not its integer value.
- **Deque methods:** `q.append(...)` adds to the back; `q.popleft()` removes from the front. There is no `nq` method — import `collections` / `deque`, use `append` and `popleft`.
- **Empty tree:** if `root` is `None`, return `[]` immediately — do not enqueue `None`.
- **Missing child guard:** only append `node.left` / `node.right` when truthy; appending `None` crashes when popped.
- **Forgetting `ans.append(level)`** loses the built level; forgetting `return ans` loses everything.
- **Using `len(q)` after pushing children** or hardcoding powers of two mixes or skips levels.

**Complexity:** `O(n)` time — each node is enqueued and dequeued exactly once. Extra queue space is `O(w)` where `w` is the maximum number of nodes at any level (tree width); `w` is `O(n)` worst case (balanced/full tree), while a skewed tree keeps queue size small. Output takes `O(n)` space.

**Check next time:** test `root = None` → `[]`; single node → `[[1]]`; `[3, 9, 20, null, null, 15, 7]` → `[[3], [9, 20], [15, 7]]`; a skewed left/right chain; verify `node.val` is appended, `append`/`popleft` are used, the queue length is captured before processing, and a level is appended once per level.

## LeetCode 200: Number of Islands

Problem: [Number of Islands](./39-number-of-islands/)

```python
from typing import List


class Solution:
    def numIslands(self, grid: List[List[str]]) -> int:
        n = len(grid)
        if n == 0:
            return 0

        cols = len(grid[0])
        rows = n
        visited = set()

        def dfs(r: int, c: int):
            directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]

            for nR, nC in directions:
                row, col = r + nR, c + nC
                if (
                    0 <= row < rows
                    and 0 <= col < cols
                    and grid[row][col] == "1"
                    and (row, col) not in visited
                ):
                    visited.add((row, col))
                    dfs(row, col)

        islandCount = 0

        for row in range(rows):
            for col in range(cols):
                if grid[row][col] == "1" and (row, col) not in visited:
                    islandCount += 1
                    visited.add((row, col))
                    dfs(row, col)

        return islandCount
```

**Model the grid as connected components:**

- Each `"1"` is a graph node; edges connect land cells sharing a side — up, down, left, right. Diagonals do **not** connect, and the grid does not wrap at edges (outer edges are water).
- An island is one connected component of land. The outer scan looks for an unvisited `"1"`; each one found starts exactly one new island, then DFS/BFS consumes every connected land cell by marking it visited.
- Do not increment `islandCount` inside `dfs`; DFS is only expanding the island already counted.

**DFS details:**

- `directions` holds the four neighbor offsets `(0, 1)`, `(0, -1)`, `(1, 0)`, `(-1, 0)` — one for each side.
- For each neighbor: check bounds first, then `grid[row][col] == "1"`, then `(row, col) not in visited`.
- Mark the cell visited **before** recursing (`visited.add(...); dfs(...)`) and mark the island's starting cell visited before calling `dfs`. If you mark after returning, cycles in the grid revisit cells, duplicate work, and may recurse forever.
- Empty grid guard: `if len(grid) == 0: return 0` must come before `cols = len(grid[0])`.

**Nuances and common mistakes:**

- **Values are strings:** grid cells are `"1"` / `"0"`, not integers `1` / `0`.
- **Bounds before indexing:** a negative row/column in Python wraps to the opposite edge (`grid[-1][...]` is the last row) instead of raising. Check `0 <= row < rows and 0 <= col < cols` **before** reading `grid[row][col]`.
- **Visited before recursion:** forgetting to add the starting cell in the outer loop (or adding neighbors only after calling DFS) causes the start to be re-entered or silent double work.
- **Only four directions:** diagonals create false connections; e.g. two diagonal `"1"` cells are two islands.
- **Recursive depth on dense grids:** a full `300 × 300` all-land grid has depth up to `90,000` recursive calls, which can hit Python's recursion limit; an explicit stack/DFS or `deque` BFS avoids that. Mutating visited cells to `"0"` removes the visited set but destroys the input.

**Complexity:** `O(rows * cols)` time — the outer scan touches each cell once, and each land cell is added to `visited` once and checks its four neighbors once; overlapping DFS starts are skipped by `visited`, so there is no extra full-grid pass per island. Space `O(rows * cols)` for the visited set (worst case all land) plus recursion/queue space.

**Check next time:** test the two examples (`1` island and `3` islands); a single `"1"` → `1`; all `"0"` → `0`; diagonal `"1"`s only → separate islands; empty grid `[]` → `0`; verify bounds come first, cells are compared as strings, start and neighbors are marked before DFS, and `islandCount` increments only in the outer scan.

## LeetCode 121: Best Time to Buy and Sell Stock

Problem: [Best Time to Buy and Sell Stock](./43-best-time-to-buy-and-sell-stock/)

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        buy = prices[0]
        profit = 0

        for i in range(1, len(prices)):
            profit = max(prices[i] - buy, profit)

            if prices[i] < buy:
                buy = prices[i]

        return profit
```

**One-pass idea:**

- At each day, the best earlier buy is the **minimum price seen so far**.
- Compute profit using that running minimum: `prices[i] - buy`.
- Keep the best `profit` seen anywhere; then if today's price is lower than `buy`, update `buy = prices[i]` for future days.

**Why both operations are needed:**

- A cheaper price dominates every previous higher buy for all **future** sells.
- But a cheap price does not erase a profitable trade that already existed before it: `[2, 6, 1]` records `6 - 2 = 4`, then `buy` becomes `1` with no later sale — the answer stays `4`.
- Compute profit **before** updating `buy`; profit for day `i` must use an earlier day as buy, never the same day.

**Sentinel and boundary details:**

- `profit = 0` is the right sentinel: a negative trade is ignored, and if prices only decrease the answer is `0`.
- Start `i` at `1` since `prices[0]` is the initial `buy`; `i = 0` would only contribute `0 - buy` (usually negative, but unnecessary).
- Updating `buy` before or after computing profit does not change maximum if `profit` starts `0` (same-day trade gives `0`), but computing profit first keeps the buy-before-sell contract explicit.

**Complexity:** brute force checks all buy/sell pairs in `O(n²)` time. This scan is `O(n)` time and `O(1)` extra space.

**Check next time:** test `[7, 1, 5, 3, 6, 4]` → `5`; `[7, 6, 4, 3, 1]` → `0`; `[2, 6, 1]` → `4` (do not reset profit); `[1, 2]` → `1`; `[2, 1]` → `0`; single price → `0`; negative values in a test case; verify the profit calculation happens before the cheaper-buy update and `profit` is initialized to `0`.

## LeetCode 146: LRU Cache

Problem: [LRU Cache](./40-lru-cache/)

```python
class Node:
    def __init__(self, key: int, value: int, next=None, prev=None):
        self.key = key
        self.value = value
        self.next = next
        self.prev = prev


class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.map: dict[int, Node] = {}

        self.lru = Node(0, 0)
        self.mru = Node(0, 0)
        self.lru.next = self.mru
        self.mru.prev = self.lru

    def get(self, key: int) -> int:
        if key in self.map:
            node = self.map[key]
            self.removeNode(node)
            self.appendNode(node)
            return node.value
        return -1

    def appendNode(self, node: Node) -> None:
        nextN = self.mru
        prev = self.mru.prev

        node.next = nextN
        node.prev = prev

        nextN.prev = node
        prev.next = node

    def removeNode(self, node: Node) -> None:
        nextN = node.next
        prev = node.prev

        prev.next = nextN
        nextN.prev = prev

    def put(self, key: int, value: int) -> None:
        if key in self.map:
            node = self.map[key]
            self.removeNode(node)
            node.value = value
        else:
            node = Node(key, value)
            self.map[key] = node

        self.appendNode(node)

        if len(self.map) > self.capacity:
            deleted = self.lru.next
            self.removeNode(deleted)
            del self.map[deleted.key]
```

**Why hash map + doubly linked list:**

- **Map (`key -> Node`)** solves lookup: checking/setting a key is average `O(1)`.
- **Doubly linked list** solves recency ordering: moving a node to most-recently-used, or evicting least-recently-used, is pointer rewiring only — `O(1)`.
- **Singly linked list fails:** unlinking a known node needs its predecessor; without a `prev` pointer you must walk from the head, `O(n)`.
- **Array / dynamic array fails:** removing an arbitrary element leaves a hole and shifting remaining elements is `O(n)`, breaking the `O(1)` requirement.
- **A frequency/count map alone fails:** LRU is about when a key was last used, not how many times; it needs an ordering structure.
- **Node stores its `key`:** when eviction removes the LRU node from the list, you need its key to delete `map[key]`.

**Sentinels and order:**

```text
lru <-> least recent <-> ... <-> most recent <-> mru
```

- `lru` and `mru` are dummy nodes with no map entry; real LRU is `lru.next`, real MRU is `mru.prev`.
- Sentinels make empty-cache insertion/removal use the same pointer code as any other node, with no null-neighbor branches.
- `get` hit: remove node, append node to MRU end, return its value. Miss: return `-1`.
- `put` existing: remove node, update value, append to MRU end (size unchanged).
- `put` new: create node, add to map, append to MRU end; if `len(map) > capacity`, evict `lru.next` and `del map[deleted.key]`.
- Use `len(self.map)` instead of a separate `size` counter: number of active real nodes equals map entries; sentinels are not in the map.

**Pointer surgery — name the surroundings first:**

- For **remove**: save `nextN = node.next` and `prev = node.prev`, then `prev.next = nextN` and `nextN.prev = prev`. Both directions are rewired; no need to touch the removed node.
- For **append at MRU**: `nextN = self.mru`, `prev = self.mru.prev`; connect `node.next = nextN`, `node.prev = prev`; then surroundings `nextN.prev = node`, `prev.next = node` (four-pointer rule: two outgoing, two incoming).
- **Remove before append when updating/moving an existing node:** if the node is already the MRU (`mru.prev == node`) and you read `mru.prev` before removing, appending it would make it point to itself and corrupt links.

**Complexity:** `get` and `put` are average `O(1)` (few pointer updates plus `O(1)` map operations); space is `O(capacity)` for nodes and map entries.

**Check next time:** test capacity `1` (`put(1,1)`, `put(2,2)` evicts `1`); `get` miss returns `-1`; repeated `get` moves recency; updating an existing key changes value without growing size; eviction always removes `lru.next`; the MRU-end order after moves; node key deletion from map; sentinel links stay intact for the first insert and last removal.

## LeetCode 56: Merge Intervals

Problem: [Merge Intervals](./41-merge-intervals/)

```python
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
        intervals.sort(key=lambda x: x[0])

        n = len(intervals)
        ans = []
        i = 0

        while i < n:
            merged = intervals[i]
            k = i + 1

            while k < n and intervals[k][0] <= merged[1]:
                merged = [merged[0], max(merged[1], intervals[k][1])]
                k += 1

            ans.append(merged)
            i = k

        return ans
```

**Why sorting changes the cost**

Without sorting, each interval must be compared with every other interval, including ones before and after it; that is `O(n²)` comparisons. Sort by **start** (`intervals.sort(key=lambda x: x[0])`) and every interval that can overlap the current group is immediately ahead of it. The problem becomes one forward scan.

Samples can look pre-sorted (`[1,3],[2,6],[8,10],[15,18]`); other test cases are not, so always sort unless guaranteed. Total cost becomes `O(n log n)` for sorting plus `O(n)` for the scan.

**How the scan works**

1. Sort intervals by start.
2. Start at `i = 0`; take `merged = intervals[i]` as the current group and `k = i + 1` as the scanner.
3. While `k < n` and `intervals[k][0] <= merged[1]`, extend the end with `merged = [merged[0], max(merged[1], intervals[k][1])]` and increment `k`.
4. When the loop stops, append `merged` and set `i = k` to the first unconsumed interval.

Because starts are sorted, `intervals[k][0] >= merged[0]` is always true; only the end boundary can fail. Once `intervals[k][0] > merged[1]`, every later start is even larger, so no later interval can overlap. Use `max` for the end because the next interval can be nested (`[1,4]` with `[2,3]` stays `[1,4]`) or extend past (`[1,4]` with `[2,6]` becomes `[1,6]`). Use `while`, not `if`, because extending `merged[1]` can pull in further intervals (`[1,3]` with `[2,6]` becomes `[1,6]`, which may then absorb `[5,8]`).

```text
intervals = [[1,3],[2,6],[8,10],[15,18]]

i=0  merged=[1,3]
k=1  [2,6]: start 2 <= end 3   becomes merged=[1,6], k=2
k=2  [8,10]: start 8 > end 6   stop; append [1,6]; i=2
i=2  merged=[8,10]             append [8,10]; i=3
i=3  merged=[15,18]            append [15,18]; i=4
```

**Common mistake**

Writing `max(merged[1], intervals[i][1])` merges against the fixed starting interval `i` instead of the interval being absorbed. For `[1,3]` and `[2,10]`, that keeps `[1,3]` and drops the extension. The update must use `intervals[k][1]`.

**Complexity:** sorting dominates with `O(n log n)` time; the scan is `O(n)` because each interval is consumed once. Output takes `O(n)` space; the scan itself uses `O(1)` extra.

**Method takeaway:** derive code from the mental model and whiteboard invariant (sort, scan ahead while overlapping, close and jump to the next group) instead of trying code variants and hoping. A concrete invariant avoids slow trial-and-error.

**Check next time:** test `[[1,3],[2,6],[8,10],[15,18]]` gives `[[1,6],[8,10],[15,18]]`; `[[1,4],[4,5]]` gives `[[1,5]]` (touching endpoints overlap); unsorted input; nested `[[1,10],[2,3]]` gives `[[1,10]]`; and a single interval. Verify sorting by start, `max` using `intervals[k][1]`, the `while` continuing after extension, and `i = k` jumping past consumed intervals.

## LeetCode 53: Maximum Subarray

Problem: [Maximum Subarray](./46-maximum-subarray/)

```python
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        n = len(nums)
        largest = float("-inf")

        i = 0
        while i < n:
            total = nums[i]
            largest = max(largest, total)

            k = i + 1
            while k < n and total + nums[k] > nums[k]:
                total = total + nums[k]
                largest = max(largest, total)
                k += 1

            i = k

        return largest
```

**Why sliding window does not work**

Sliding window needs the objective to move predictably when a boundary moves so there is a valid condition for shrinking. Negative values break that: expanding can lower the sum, and removing a negative prefix can raise it. For `[-2, 1, -3]`, the total is `-4`; removing `-2` leaves `-2`, which is larger. There is no size-based or validity-based reason to shrink. If every value were positive, the whole array sum would be the answer anyway, so a window would be unnecessary.

**The decision at each element**

At `nums[k]`, there are two choices: extend the running total (`total + nums[k]`) or start a new subarray at `nums[k]`. Pick whichever is larger. The condition

```text
total + nums[k] > nums[k]
```

simplifies to `total > 0`. So extend while the running total is positive; when it is zero or negative, start fresh at `k`. This is Kadane's algorithm written with an outer start pointer and an inner scanner.

**Algorithm steps**

1. Initialize `largest = float("-inf")` and `i = 0`.
2. Take `total = nums[i]` and update `largest = max(largest, total)` immediately, because a single element can be the whole answer.
3. Set scanner `k = i + 1`.
4. While `k < n` and `total + nums[k] > nums[k]`, add `nums[k]` to `total`, update `largest`, and increment `k`.
5. When the loop stops, `k` is the first element not included; set `i = k` and repeat.
6. Return `largest`.

**Trace on `[5, 4, -1, 7, 8]`**

```text
i=0 total=5, largest=5
k=1 5+4 > 4   extend: total=9,  largest=9,  k=2
k=2 9-1 > -1  extend: total=8,  largest=9,  k=3
k=3 8+7 > 7   extend: total=15, largest=15, k=4
k=4 15+8 > 8  extend: total=23, largest=23, k=5
return 23
```

**Common mistakes**

- **`largest = 0` sentinel:** for `[-3, -1, -2]`, no subarray sum beats `0`, so the function returns `0` instead of the correct `-1`. Use `float("-inf")` (or initialize with `nums[0]`).
- **Not recording `total` before the inner loop:** a single element that cannot profitably extend to the next one would never be recorded. For `[-1]` or a lone peak, the starting value is the answer.
- **Updating `largest` only after the inner loop:** the maximum can happen midway through extensions before a later negative element lowers the total. Update at every extension.
- **Forgetting `k < n` in the inner condition:** `nums[k]` runs past the end.
- **Forgetting `k += 1`:** infinite inner loop.
- **Wrong comparison:** `total + nums[k] > total` checks whether `nums[k]` is positive, so it refuses to absorb small negatives; the decision is between extending and starting fresh, i.e. compare against `nums[k]` (equivalently test `total > 0`).
- **Forgetting `i = k`:** the outer loop would reprocess already-consumed elements; skip directly to the first unconsumed index.

**Complexity:** `O(n)` time. Each index is visited once: when the inner loop stops at `k`, the outer loop jumps `i = k` and never goes backward. Extra space is `O(1)`. The brute force over all `(left, right)` subarrays is `O(n²)` even with a running sum.

**Check next time:** test `[-2,1,-3,4,-1,2,1,-5,4]` gives `6`; `[1]` gives `1`; `[5,4,-1,7,8]` gives `23`; all-negative `[-3,-1,-2]` gives `-1` (sentinel check); `[0]` gives `0`; and a case with a negative element inside a positive run. Verify `-inf` initialization, recording the starting element, `k < n`, `k += 1`, updating `largest` on every extension, and skipping with `i = k`.

## LeetCode 435: Non-overlapping Intervals

Problem: [Non-overlapping Intervals](./69-non-overlapping-intervals/)

```python
class Solution:
    def eraseOverlapIntervals(self, intervals: list[list[int]]) -> int:
        n = len(intervals)
        if n == 0:
            return 0

        intervals.sort(key=lambda x: x[0])

        prev = intervals[0]
        counter = 0

        for i in range(1, n):
            curr = intervals[i]

            if curr[0] < prev[1]:
                if curr[1] < prev[1]:
                    prev = curr
                counter += 1
            else:
                prev = curr

        return counter
```

**Why sorting is the first step**

Without sorting, an overlapping interval can be anywhere, so comparing each interval with all others costs `O(n²)`. Sort by start (`intervals.sort(key=lambda x: x[0])`) and intervals that can conflict become adjacent in start order. Now the current interval only needs to be compared with the last kept interval `prev`; earlier kept intervals already end before `prev` starts, so they cannot overlap the current one. Cost becomes `O(n log n)` sort plus `O(n)` scan.

**Overlap and greedy removal**

The overlap test is `curr[0] < prev[1]`. It must be strict `<`: intervals that only touch at an endpoint, such as `[1, 2]` and `[2, 3]`, are non-overlapping in this problem (`2 < 2` is false).

When they overlap, one of the two must be removed, so `counter += 1` always happens inside this branch. Which one to keep?

Keep the interval that **ends earlier**, because it leaves more room for future intervals and is less likely to overlap later ones. The later-ending interval blocks more future starts and can never be better.

- If `curr[1] < prev[1]`, the current interval ends earlier: keep it and set `prev = curr` (replacing the interval that ended later).
- Otherwise `prev` ends earlier or at the same time: keep `prev` unchanged and drop `curr`.

**No overlap:** `curr[0] >= prev[1]`. Both can stay; advance `prev = curr` so the next interval is compared with the latest kept one.

**Important nuance — a kept `prev` can still conflict later**

Keeping the earlier-ending interval does not guarantee it will never overlap another interval; it only leaves more room. Example `[1,5], [2,6], [3,4]`:

```text
prev=[1,5], counter=0
i=1  curr=[2,6]: 2 < 5 overlap; 6 < 5 false -> keep prev [1,5]; counter=1
i=2  curr=[3,4]: 3 < 5 overlap; 4 < 5 true  -> replace prev=[3,4]; counter=2
answer: 2 removals (dropped [2,6] and [1,5]; kept [3,4])
```

At `i=1`, `prev = [1,5]` is kept because it ends earlier than `[2,6]`. Yet at `i=2`, `[3,4]` overlaps `[1,5]` too (`3 < 5`), and now `[3,4]` ends earlier (`4 < 5`), so `prev` must be replaced. This is why the loop cannot assume a kept interval is final and must keep checking while updating `prev`.

**Complexity:** `O(n log n)` time for sorting and `O(n)` for the scan; `O(1)` extra space besides sorting.

**Common mistakes:** using `<=` instead of `<` (would remove touching intervals when they should coexist); forgetting `prev = curr` in the no-overlap branch; forgetting to replace `prev` when the current interval ends earlier; incrementing `counter` only in one of the conflict subcases instead of every overlap; and assuming a kept `prev` can never overlap a later interval.

**Check next time:** test `[[1,2],[2,3],[3,4],[1,3]]` gives `1`; `[[1,2],[2,3]]` gives `0`; `[[1,2],[1,2],[1,2]]` gives `2`; `[[1,5],[2,6],[3,4]]` gives `2` (with `prev` replaced by `[3,4]`); unsorted input; verify sorting by start, strict `<`, `prev = curr` on no overlap, and replacing `prev` when the current interval ends earlier.

## LeetCode 253: Meeting Rooms II

Problem: [Meeting Rooms II](./45-meeting-rooms-ii/)

```python
class Solution:
    def minMeetingRooms(self, intervals: List[Interval]) -> int:
        events = []
        for interval in intervals:
            events.append((interval.start, 1))
            events.append((interval.end, -1))

        events.sort(key=lambda x: (x[0], x[1]))

        meetingRooms = 0
        maxRooms = 0

        for event in events:
            if event[1] == 1:
                meetingRooms += 1
            else:
                meetingRooms -= 1

            maxRooms = max(maxRooms, meetingRooms)

        return maxRooms
```

**Recognizing the sweep-line pattern**

The input order is irrelevant; a meeting’s overlap with another can happen anywhere on the timeline. What matters is how the number of active meetings changes as time moves forward. State changes happen only at endpoints: a start increases activity by 1, an end decreases it by 1. Whenever a problem asks for a peak or minimum resource count across overlapping intervals (meeting rooms, platforms, concurrent connections), consider sorting events by time and sweeping across them.

**Turning intervals into events**

Each interval `(start, end)` creates two events: `(start, +1)` and `(end, -1)`. Sort all events by time. Because every event is processed in chronological order, a running counter tracks how many meetings are active at that instant.

**The same-time tie rule**

Meetings `(0, 8)` and `(8, 10)` do not conflict: at time `8`, the first meeting has ended, so its room is free for the second. Therefore an ending event must be processed **before** a starting event at the same timestamp. Sorting by `(time, delta)` works because `-1` comes before `+1`. If starts were processed first, the counter would temporarily count both meetings and overestimate the required rooms.

For `(1, 2)` and `(2, 3)`:

```text
events sorted with end first: (1,+1), (2,-1), (2,+1), (3,-1)
active count: 0, 1, 0, 1, 0
peak = 1 room
```

**Why minimum rooms is the maximum simultaneous count**

At any instant, if `k` meetings are active, they need `k` distinct rooms, so at least `k` rooms are necessary. Conversely, assigning any free room whenever a meeting starts and freeing it when the meeting ends uses exactly the active count at every moment, never exceeding the peak. Therefore:

```text
minimum rooms required = maximum simultaneous active meetings
```

The question asks for a minimum, but the algorithm tracks the maximum of the running counter. They are the same number: the maximum simultaneous overlap is the smallest capacity that can schedule everything.

**Trace on `[(0, 40), (5, 10), (15, 20)]`**

```text
events: (0,+1) (5,+1) (10,-1) (15,+1) (20,-1) (40,-1)
active:    1     2      1       2       1       0
peak:      1     2      2       2       2       2
return 2
```

**Complexity**

There are `2n` events; sorting costs `O(n log n)` and the sweep is `O(n)`. Event list space is `O(n)`.

**Common mistakes**

- Sorting only by time and letting `+1` come before `-1` at a tie; this counts touching meetings as overlapping and inflates the room count.
- Using interval lists as `interval[0]` when the input consists of `Interval` objects; use `interval.start` and `interval.end`.
- Decrementing/incrementing in the opposite direction or forgetting to update `maxRooms`; updating after every event is simple and safe, while the critical parts are the counter transitions and tie order.
- Forgetting to sort events; input is not guaranteed chronological.
- Confusing the requested “minimum rooms” with the minimum of the counter: the answer is the counter’s maximum.
- Empty interval list returns `0` because `maxRooms` starts at `0`.

**Check next time:** test `[]` gives `0`; `[(4, 9)]` gives `1`; `[(0, 40), (5, 10), (15, 20)]` gives `2`; `[(0, 8), (8, 10)]` gives `1` (tie handling); three mutually overlapping meetings give `3`; verify end-before-start sorting, running count updates, and that the answer is the peak count.

## LeetCode 207 & 210: Course Schedule I & II

Problems:
- [Course Schedule](./47-course-schedule/) (LeetCode 207): return `True` if all courses can be finished, `False` otherwise.
- [Course Schedule II](./48-course-schedule-ii/) (LeetCode 210): return a valid course ordering, or `[]` if impossible.

**Course Schedule I — can all courses be finished?**

Problem: [Course Schedule](./47-course-schedule/)

```python
from collections import defaultdict


class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        courseToPreReq = defaultdict(list)
        for course, preReq in prerequisites:
            courseToPreReq[course].append(preReq)

        visited = set()

        def canDoCourse(course: int) -> bool:
            if course in visited:
                return False

            visited.add(course)
            ans = True

            for dependency in courseToPreReq[course]:
                ans = canDoCourse(dependency)
                if not ans:
                    break
                else:
                    courseToPreReq[dependency] = []

            visited.remove(course)
            return ans

        counter = 0
        for course in range(numCourses):
            if canDoCourse(course):
                counter += 1

        return counter == numCourses
```

**Graph model**

Each course is a node; a prerequisite pair `[course, preReq]` adds a directed edge from `course` to `preReq`. All courses can be completed iff the directed graph has no cycle. A cycle means every course in it waits for another course in the same cycle, so none can start. A DAG has a topological ordering and is finishable.

`defaultdict(list)` maps each course to its prerequisite list, so dependency lookup is `O(1)` per course instead of scanning the original 2D prerequisite array every time. Courses absent from the map have no prerequisites and return an empty list automatically.

**Why `visited` must be path-local**

`visited` represents the current DFS path (recursion stack), not every node ever seen. Add the course at entry, and always `visited.remove(course)` before returning — on both success and failure.

If DFS reaches a course already in `visited`, it found a back edge to the current path: that is a cycle, so return `False`.

A global visited set would be wrong for shared prerequisites. The rule is: a cycle exists only when DFS reaches a node that is **still on the current recursion path**. Reaching a node that was finished earlier on another branch is safe, not a cycle.

**Diagram 1 — a real cycle:**

```text
0
└── 1
    └── 0    (0 is already on the current path: back edge, cycle, return False)
```

**Diagram 2 — shared prerequisite, not a cycle:**

```text
1
├── 2        (also a prerequisite of 1)
├── 3
│   └── 2    (path 1 -> 3 -> 2: 2 is not being revisited on this path)
└── 4
```

Here `2` is a prerequisite for both `1` and `3`. Along the path `1 -> 3 -> 2`, node `2` is visited once on that path — it is not on the current recursion path as an ancestor, so there is no back edge and no cycle. Seeing the same course from another branch is fine; only revisiting a node that is still on the current DFS path is a cycle. Result: `True`.

**Diagram 3 — a cycle reached through a shared branch:**

```text
1
├── 2
│   └── 4
│       └── 2    (2 is still on current path [1, 2, 4]: back edge, cycle, return False)
├── 3
└── 4
```

The `1` fan-out to `[2, 3, 4]` does not matter: as soon as DFS follows `1`, then `2`, then `4`, then `2` again while `2` is still in `visited`, the cycle is detected and that branch returns `False`.

**Why the dependency-clearing line matters (avoiding TLE)**

Without memoization, the same already-proven dependency chain can be explored again from every starting course or branch; with up to 2000 courses, this repeated work caused TLE.

Inside the loop, after `canDoCourse(dependency)` returns `True`, the code sets `courseToPreReq[dependency] = []`. That marks the dependency as safe: future calls see no prerequisites and return `True` immediately without re-walking its subgraph. Only memoize **after** a dependency is proven safe; an in-progress or failed node must not be cached as complete.

Standard alternatives: a separate `done`/`safe` set with three states (unvisited, visiting, done), or Kahn's topological sort with indegrees, which is iterative and avoids recursion depth issues for long chains.

**Outer loop and result**

Try `canDoCourse` for every course `0..numCourses-1`. Every successful starting course increments `counter`. All courses are finishable iff `counter == numCourses`. If any course lies on or depends on a cycle, its DFS returns `False`, so `counter` cannot reach `numCourses`. (You can return `False` immediately on the first failed start for an early exit, since all courses must finish.)

**Common mistakes**

- Using a global visited set instead of a path-local set; this falsely flags diamond shared prerequisites as cycles.
- Forgetting `visited.remove(course)`, so the course stays marked on future paths.
- Forgetting to clear memoized dependencies after success, causing repeated traversal and TLE.
- Returning `True` when the dependency is found in `visited`; hitting a node on the current path means a cycle, so return `False`.
- Treating cycles in disconnected components as impossible: every course is tried from the outer loop; a disconnected cycle still causes a failure count.
- Using a list/array lookup per course instead of an adjacency map, adding extra scanning overhead.

**Complexity — why memoization makes it linear**

Let `V = numCourses` (number of nodes/courses) and `E = len(prerequisites)` (number of dependency edges).

Building the adjacency map takes `O(E)`, not `O(V + E)`: the loop visits only the `E` prerequisite pairs once, and each `defaultdict(list)` lookup/append is average `O(1)`. There is no loop over all `V` courses during the build, and keys for courses never seen in `prerequisites` are not created (they appear lazily as empty lists only when accessed later). If instead you preallocated a list of `V` empty lists with `[[] for _ in range(V)]`, that initialization alone would cost `O(V)`.

After the map is built, the outer loop still runs `V` times, once per course. Why is the total not `O(V * E)`? Because that would require every one of those `V` iterations to scan all `E` dependencies. Memoization prevents that.

Consider a long chain where course `0` depends on course `1`, which depends on `2`, and so on through `V - 1`. On the first outer iteration, `canDoCourse(0)` walks the entire chain: all `E` edges are explored once, and each dependency is memoized by clearing its list after success. When the outer loop later reaches courses `1`, `2`, ..., `V - 1`, each `canDoCourse` call returns `True` immediately — its dependency list is already empty, so the inner DFS work is `O(1)` per later call.

In other words, the `V` outer calls are `O(V)` total, and the dependency edges are explored once across the whole run, not once per outer iteration: `O(E)` total edge work. So the traversal is `O(V + E)`, and the full time including building the map is `O(E)` build plus `O(V + E)` traversal = `O(V + E)` overall.

Space: the adjacency map stores `E` prerequisite entries (plus up to `V` keys at most, including lazily created empty lists) which is `O(V + E)` worst case; the recursion stack and path-local `visited` set hold at most `V` courses (`O(V)`). Total space is `O(V + E)`.

**Without memoization:** starting a fresh DFS from every course re-walks already-proven chains over and over. For a chain of `V` courses, the first start walks `V` courses, the next walks `V - 1`, then `V - 2`, and so on: about `V² / 2` steps instead of `V + E`. That repeated work is what caused TLE at `V = 2000`. Memoization turns each course/edge from "revisited from many starts" into "processed once."

**Check next time:** test `numCourses = 2, prerequisites = [[1,0]]` gives `True`; `[[1,0],[0,1]]` gives `False`; a diamond shared prerequisite `[[1,3],[2,3],[0,1],[0,2]]` gives `True`; isolated courses give `True`; self-loop `[[0,0]]` gives `False`; a long chain and a disconnected cycle; verify `visited.remove` on every return path, memoization only after success, and `counter == numCourses`.

---

**Course Schedule II — return the ordering**

Problem: [Course Schedule II](./48-course-schedule-ii/)

**Intuition — the answer is collected on the way back, in reverse of the exploration path.**

DFS starts from a course and walks down to its prerequisites until it reaches a course with none. That deepest prerequisite must be taken first. A course cannot be added to the answer until every prerequisite below it has been resolved, so we append each course only on the way back out of recursion (postorder).

The exploration path goes top-down from dependent course to prerequisite, but the collected answer is built bottom-up from prerequisite to dependent — exactly the order courses should be taken. For example, if course 3 depends on 2, 2 depends on 1, and 1 depends on 0, DFS explores 3, then 2, then 1, then 0, and appends 0, 1, 2, 3 while backtracking. That reversed/postorder collection is the main intuition; cycle detection and memoization protect the traversal.

```python
from collections import defaultdict


class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        preq: dict[int, list[int]] = defaultdict(list)

        for p in prerequisites:
            preq[p[0]].append(p[1])

        visiting = set()
        visited = set()

        def dfs(course: int, ans: list[int]) -> bool:
            if course in visiting:
                return True

            if course in visited:
                return False

            visiting.add(course)

            hasCycle = False
            for c in preq[course]:
                hasCycle = dfs(c, ans)
                if hasCycle:
                    break

            visiting.remove(course)

            if not hasCycle:
                visited.add(course)
                ans.append(course)

            return hasCycle

        ans = []
        for course in range(numCourses):
            if dfs(course, ans):
                return []

        return ans
```

**What this problem adds over Course Schedule I**

Course Schedule I only asks whether all courses can be completed. This problem also requires the actual ordering. A course and all its prerequisites form a graph; if it is acyclic (a DAG), a topological order gives the sequence in which prerequisites always appear before the course that needs them.

The graph direction is `course -> prerequisite`, built from each pair `[course, prereq]`. With this direction, a DFS that explores all prerequisites of a course and then appends the course itself on the way back produces prerequisites-first order.

**The two sets mean different things**

`visiting` is the current recursion path. `visited` is the set of courses that have been fully processed and proven safe.

If DFS reaches a node already in `visiting`, it has looped back to an ancestor on the current path: a cycle exists, so return `True` (`hasCycle`).

If DFS reaches a node already in `visited`, that course is already resolved and is not a cycle: return `False`. This is memoization — the parent receives “no cycle here” and continues checking its other prerequisites, without re-exploring or re-appending this course.

The boolean meaning is the reverse of the previous problem’s convention: here `dfs` returns whether a cycle was found (`True` = bad), not whether a course is doable.

**The DFS order**

1. If the course is in `visiting`, return `True` (cycle).
2. If the course is in `visited`, return `False` (already safe).
3. Add the course to `visiting`.
4. Recurse into every prerequisite. If any recursive call returns `True`, stop the loop because the cycle has already been found.
5. Remove the course from `visiting`.
6. If no cycle was found, add it to `visited` and append it to `ans` (postorder).
7. Return whether a cycle was found.

The postorder append is the key: prerequisites are appended while unwinding before the current course, so the course appears after everything it depends on. For `numCourses = 2, prerequisites = [[1, 0]]`: DFS from `1` visits `0` first and appends `0`, then appends `1`; the answer is `[0, 1]`.

**Outer loop and cycles**

Try every course `0..numCourses-1`; already-visited courses return immediately. If any starting DFS returns `True`, a cycle exists somewhere (possibly in a disconnected component), so no valid ordering can include every course: return `[]` immediately. Otherwise return `ans`.

With no prerequisites, each course is visited and appended in order, giving `[0, 1, ..., numCourses - 1]`.

**Common mistakes**

- Swapping the boolean semantics: returning `True` for a visited-safe node or `False` for a cycle. `visited` must return `False` (no cycle, continue), and `visiting` must return `True` (cycle, stop).
- Forgetting to remove the course from `visiting` on backtrack, causing later branches to see false cycles.
- Appending a course before recursing into its prerequisites; that puts dependent courses before their prerequisites and produces an invalid topological order.
- Forgetting to add a completed course to `visited`, so it can be appended multiple times or re-explored from another path.
- Returning the partially built `ans` after a cycle is found; the answer must be `[]`, not a partial order.
- Not checking all courses in the outer loop, which misses cycles in disconnected components.

**Complexity**

Building the adjacency map is `O(E)` over prerequisite pairs, same as Course Schedule I. In the DFS, each course enters `visiting`/`visited` at most once and each prerequisite edge is examined at most once, because a course in `visited` returns immediately. So DFS is `O(V + E)` total, and the full time is `O(V + E)`.

Space is `O(V + E)` for the adjacency map, plus `O(V)` for `visiting`, `visited`, the recursion stack, and `ans`. Kahn’s algorithm with indegrees is an iterative alternative with the same complexity and no recursion-depth risk.

**Check next time:** test `numCourses = 2, prerequisites = [[1,0]]` gives `[0,1]`; a chain `[[1,0],[2,1],[3,2]]` gives `[0,1,2,3]`; cycle `[[1,0],[0,1]]` gives `[]`; self-loop `[[0,0]]` gives `[]`; disconnected cycle returns `[]`; no prerequisites returns `[0,1,...,n-1]`; verify `visited` returns `False`, `visiting` returns `True`, postorder append happens only after prerequisites, and a cycle returns empty array immediately.

## LeetCode 981: Time Based Key-Value Store

Problem: [Time Based Key-Value Store](./54-time-based-key-value-store/)

```python
class TimeMap:
    def __init__(self):
        self.map: dict[str, list[tuple[str, int]]] = defaultdict(list)

    def set(self, key: str, value: str, timestamp: int) -> None:
        self.map[key].append([value, timestamp])

    def get(self, key: str, timestamp: int) -> str:
        arr = self.map[key]
        left = 0
        right = len(arr) - 1
        ans = ""

        while left <= right:
            mid = (left + right) // 2

            if arr[mid][1] == timestamp:
                return arr[mid][0]
            elif arr[mid][1] < timestamp:
                ans = arr[mid][0]
                left = mid + 1
            else:
                right = mid - 1

        return ans
```

**Key insight — multiple values per key form a sorted timeline**

A key does not map to one value; it maps to many values at different timestamps. Store a map from `key` to a list of `(value, timestamp)` pairs. Because the problem guarantees timestamps are strictly increasing for `set`, appending a new pair keeps each key's list sorted by timestamp. That makes `set` an `O(1)` append with no sort needed.

The list is effectively a per-key time series, and the timestamp is the sorted key used for searching. If timestamps were not guaranteed increasing, appending would not keep the list sorted and binary search would be invalid.

**What `get` is searching for**

`get(key, timestamp)` must return the value attached to the **largest timestamp that is less than or equal to the query timestamp**. This is a predecessor/floor search: among all valid entries, return the rightmost one in timestamp order.

```text
timestamps:  1   4   9
query:           5
valid:      yes yes  no
answer:        ^
             timestamp 4
```

Return `""` if the key is missing or no stored timestamp is `<=` the query.

**Binary search with a candidate**

1. Look up `arr = self.map[key]` (empty list if the key is new); set `left = 0`, `right = len(arr) - 1`, and `ans = ""`.
2. While `left <= right`, compute integer `mid = (left + right) // 2`.
3. If `arr[mid][1] == timestamp`, return `arr[mid][0]` immediately.
4. If `arr[mid][1] < timestamp`, this entry is valid but a later one may be closer: record `ans = arr[mid][0]` and search right (`left = mid + 1`).
5. If `arr[mid][1] > timestamp`, this entry and everything to its right are too new: search left (`right = mid - 1`).
6. When the pointers cross, return the last recorded `ans`.

**Example trace**

```text
set("foo", "bar", 1)
set("foo", "bar2", 4)

get("foo", 3): arr=[[bar,1],[bar2,4]]
  mid=0 ts=1 < 3: ans="bar", left=1
  mid=1 ts=4 > 3: right=0
  loop ends -> "bar"

get("foo", 4): mid=1 ts=4 == 4 -> "bar2"
get("foo", 0): ts values > 0, ans stays "" -> ""
```

**Common mistakes**

- Forgetting to record `ans` when `arr[mid][1] < timestamp`: only returning on an exact timestamp match loses the latest earlier value for queries between timestamps.
- Moving the wrong way: a smaller timestamp means search right for a larger (closer) timestamp; a larger timestamp means search left. The goal is the rightmost valid timestamp, not any valid one.
- Using `/` instead of `//` for `mid`; a fractional index fails.
- Off-by-one in the loop/pointers (`left <= right`, `mid + 1`, `mid - 1`); using `mid` without excluding it could loop forever.
- Assuming the store is one value per key; each key needs a list of values because old values remain retrievable by earlier timestamps.
- Sorting inside `get` or scanning the list linearly; both waste time when append ordering already gives sorted timestamps and binary search gives `O(log m)`.

**Complexity**

- `set`: `O(1)` average append into the key's list.
- `get`: `O(log m)` where `m` is the number of entries stored for that key (binary search over that key's timeline).
- Space: `O(total number of set calls)` for all stored values/timestamps, plus the key map.

**Check next time:** test `set("foo", "bar", 1)`, `set("foo", "bar2", 4)`, then `get("foo", 1)` gives `"bar"`, `get("foo", 3)` gives `"bar"`, `get("foo", 4)` gives `"bar2"`, `get("foo", 5)` gives `"bar2"`, `get("missing", 1)` gives `""`; test query earlier than the first timestamp; verify candidate recording, pointer directions, exact-match early return, and `//` midpoint.
