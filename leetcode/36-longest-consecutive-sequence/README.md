# Longest Consecutive Sequence: Start Only at Sequence Beginnings

*The sequence does not have to be contiguous in the input. Put every number in a set, then start counting only at numbers whose predecessor is absent. That check identifies the unique smallest element of each run, so every other number is skipped and each run is traversed once.*

Part of the [`leetcode/`](../) section. This uses the same set-membership idea as [`21-contains-duplicate`](../21-contains-duplicate/), but here the set is used to follow a run of consecutive values rather than to detect a repeat.

## The problem

> Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence.
>
> You must write an algorithm that runs in `O(n)` time.

```text
Example 1
Input:  nums = [100,4,200,1,3,2]
Output: 4
Explanation: The longest consecutive sequence is [1,2,3,4], so its length is 4.

Example 2
Input:  nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
Explanation: The longest consecutive sequence is [0,1,2,3,4,5,6,7,8], length 9.

Example 3
Input:  nums = []
Output: 0
```

The constraints are `0 <= nums.length <= 10^5` and `-10^9 <= nums[i] <= 10^9`.

## "Consecutive" means values, not positions

This is the first trap. A consecutive sequence is a set of values like:

```text
x, x + 1, x + 2, x + 3
```

It does **not** have to appear as a contiguous subarray. In Example 1, `1, 2, 3, 4` are scattered through the input:

```text
nums = [100, 4, 200, 1, 3, 2]
```

They are still one sequence because their values are consecutive. The input order is irrelevant; only the values matter.

Duplicates also do not make a sequence longer. `[1, 1, 2, 3]` has the consecutive sequence `1, 2, 3`, whose length is `3`, not `4`.

## Sorting first: the useful brute force

Sorting makes consecutive values adjacent, so a scan can find the runs:

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        values = sorted(set(nums))

        best = 0
        streak = 0
        previous = None

        for value in values:
            if previous is not None and value == previous + 1:
                streak += 1
            else:
                streak = 1

            best = max(best, streak)
            previous = value

        return best
```

This is easy to reason about, but it costs `O(n log n)` time because of the sort. LeetCode 128 asks for `O(n)`, so this is a useful comparison, not the accepted solution.

The pitfalls in the sorting version are worth naming:

- **Duplicates must be removed or skipped.** Without `set`, `[1,1,2,3]` would count four values even though only three distinct values form the run.
- **The count is not just `right - left + 1` unless the range contains no duplicates and no gaps.** After sorting, it is safer to compare each value with the previous distinct value.
- **Sorting changes the input if done in place.** `sorted(...)` returns a new list and uses `O(n)` extra space. In-place sorting can avoid the copy, but still costs `O(n log n)` time.
- **The sort dominates the complexity.** Even a perfectly linear scan afterward cannot make the whole algorithm `O(n)`.

The sorting attempt identifies this correctly: sorting exposes the runs, but it does not meet the required time bound.

## The hash-set idea

We need two operations:

1. Ask whether a number exists.
2. Follow a run by repeatedly asking for the next number.

A **set** supports both with average `O(1)` membership tests:

```python
numsSet = set(nums)
```

It is tempting to call this a hash-map solution, but a set is the right structure here. A set is a hash table that stores keys only. We do not need counts or stored indices, so a full dictionary would carry information the algorithm never uses.

The set also removes duplicates automatically. Every distinct value is considered once.

## The key observation: a run has one beginning

A number `num` is the **start** of a consecutive sequence exactly when its predecessor is missing:

```text
num - 1 not in numsSet
```

For example, in `[1, 2, 3, 4, 100]`:

```text
1   -> 0 is absent   -> start of a run
2   -> 1 is present  -> not a start
3   -> 2 is present  -> not a start
4   -> 3 is present  -> not a start
100 -> 99 is absent  -> start of a run
```

Every run has exactly one smallest value, so exactly one number per run passes this check. That is what makes the linear solution possible.

The condition is easy to reverse by accident. If you write:

```text
if (num - 1) in numsSet:
```

you are selecting numbers that have a predecessor, which means they are **inside** a run, not at its beginning. Starting there misses the earlier members of the run and can return a length that is too small.

## Extending a run

Once a start is found, walk upward:

```python
length = 0
current = num

while current in numsSet:
    length += 1
    current += 1
```

For `num = 1` and the set `{1, 2, 3, 4, 100}`, the loop counts `1`, `2`, `3`, and `4`, then stops at `5`. The length is `4`.

The loop does not need a separate "gap" check. The moment `current` is missing, the run has ended. The `while current in numsSet` condition is the gap check.

## Why only start at beginnings?

This is the difference between `O(n)` and `O(n^2)`.

Suppose the input is `[1, 2, 3, 4, 5]` and we extend from every number:

```text
start at 1: count 1, 2, 3, 4, 5  -> 5 steps
start at 2: count 2, 3, 4, 5     -> 4 steps
start at 3: count 3, 4, 5        -> 3 steps
start at 4: count 4, 5           -> 2 steps
start at 5: count 5              -> 1 step
```

Total work:

```text
5 + 4 + 3 + 2 + 1 = 15
```

For `n` values, that is `1 + 2 + ... + n = n(n + 1) / 2`, which is `O(n^2)`. The algorithm repeatedly traverses the same tail of the same sequence.

With the start check, only `1` passes `num - 1 not in numsSet`. The loop counts the whole sequence once:

```text
start at 1: count 1, 2, 3, 4, 5  -> 5 steps
2, 3, 4, 5: skipped because their predecessors exist
```

Total work is `5` steps, not `15`.

More generally:

- The outer loop visits each distinct number once.
- The inner loop runs only for sequence starts.
- Each distinct number belongs to exactly one run.
- Therefore, across all inner loops, every number is counted at most once.

Outer work plus inner work is `O(n)`.

## Iterate over the set, not the original array

This is a subtle but important point. If the input contains duplicates:

```text
nums = [1, 2, 3, 1, 2, 3]
```

and you iterate over the original list, the value `1` appears twice. Both copies pass the start check and both traverse the same run:

```text
first 1  -> count 1, 2, 3
second 1 -> count 1, 2, 3
```

That is repeated work. With many duplicates of the same start, this can degrade toward `O(n^2)`.

Iterating over the set fixes it:

```text
for num in numsSet:
```

The set has one copy of each distinct value, so each possible start is processed once. The length is also unaffected by duplicates, because duplicates do not add new values to the run.

Set iteration order is arbitrary. That is fine: the answer is the maximum length, and every sequence is still found exactly once regardless of the order in which the starts are visited.

## The code

```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        numsSet = set(nums)
        maximum = 0

        for num in numsSet:
            # A sequence start has no predecessor in the set.
            if (num - 1) not in numsSet:
                length = 0
                current = num

                # Extend upward until the next value is missing.
                while current in numsSet:
                    length += 1
                    current += 1

                maximum = max(maximum, length)

        return maximum
```

`maximum = 0` handles the empty input without a special case: the loop never runs and `0` is returned.

The variable `current` is a copy of `num`. The outer loop variable is not mutated, so the next iteration still works with the next value from the set.

## Dry run on Example 1

```text
nums = [100, 4, 200, 1, 3, 2]
numsSet = {1, 2, 3, 4, 100, 200}
```

One possible iteration order:

| `num` | `num - 1` in set? | Action | Length | `maximum` |
| --- | --- | --- | --- | --- |
| 100 | 99 is absent | Start at 100; extend to 100 | 1 | 1 |
| 4 | 3 is present | Skip, `4` is inside a run | — | 1 |
| 200 | 199 is absent | Start at 200; extend to 200 | 1 | 1 |
| 1 | 0 is absent | Start at 1; count 1, 2, 3, 4 | 4 | 4 |
| 3 | 2 is present | Skip | — | 4 |
| 2 | 1 is present | Skip | — | 4 |

The longest run is `1, 2, 3, 4`, so the result is `4`.

The set's iteration order is not guaranteed, but the result is. If the set happened to visit `1` first, the run would be found immediately; if it visited `4` first, `4` would be skipped and `1` would still be found later.

## Complexity

Let `n = len(nums)`.

- Building the set: `O(n)` average.
- Outer loop: `O(n)` over the distinct values.
- Inner `while` loops: each distinct value is counted by at most one run, so the total is `O(n)`.
- Set membership: `O(1)` average per lookup.
- Total time: **`O(n)` average / expected**.
- Auxiliary space: **`O(n)`** for the set.

The `O(n)` time is average-case because hash-set lookups rely on hashing. In a pathological collision scenario, lookups could degrade, but Python's set is designed for average `O(1)` membership and this is the expected solution for the problem.

The sorted alternative is `O(n log n)` time and `O(n)` space for the sorted copy.

## Edge cases

- **Empty input:** returns `0`.
- **One value:** returns `1`.
- **All duplicates:** `[5,5,5]` becomes `{5}`, so the answer is `1`.
- **No consecutive values:** `[10,30,50]` has three runs of length `1`, so the answer is `1`.
- **Negative values:** works without changes; `[-3,-2,-1]` has length `3`.
- **Crossing zero:** `[-2,-1,0,1]` has length `4`; there is no special boundary at zero.
- **Already sorted input:** works; sorting was never required.
- **Values with large gaps:** the set only contains the given values, so a gap such as `1` to `10^9` costs nothing beyond the two membership checks.
- **Duplicates inside a run:** `[1,2,2,3]` becomes `{1,2,3}` and has length `3`.
- **Sequence scattered through the array:** works because membership is by value, not by index.
- **Set iteration order:** arbitrary but irrelevant to the maximum.

Do **not** iterate over `range(min(nums), max(nums) + 1)`. A single huge gap can make that range enormous even when the input has only two values. The set is proportional to the number of distinct input values, not to the numeric span.

## Mistakes this problem exposes

### Reversing the start condition

Wrong:

```text
if (num - 1) in numsSet:
```

Correct:

```text
if (num - 1) not in numsSet:
```

If the predecessor exists, the current number is inside a run. The sequence begins at the number whose predecessor is absent. Reversing the condition can undercount because the smallest value of each run is skipped.

### Extending from every number

Even with the correct set, starting a `while` loop at every distinct number repeats work:

```text
[1, 2, 3, 4, 5]
1 -> 5 steps
2 -> 4 steps
3 -> 3 steps
4 -> 2 steps
5 -> 1 step
```

The sum is quadratic. The start check ensures that only `1` enters the loop.

### Iterating over the original array

If the input has duplicate values, iterating over `nums` processes the same start multiple times. Iterate over `numsSet` so each distinct value is considered once.

### Unnecessary indexing

Instead of:

```python
for i in range(len(nums)):
    num = nums[i]
```

write:

```text
for num in numsSet:
```

The index is not used for anything. Iterating the set is shorter and directly expresses the intent: consider each distinct value once.

### Confusing consecutive values with a contiguous subarray

`[100, 4, 200, 1, 3, 2]` contains `1, 2, 3, 4` even though those values are not adjacent in the input. "Consecutive" describes the values, not their positions.

### Forgetting duplicates in the sorting version

Sorting `[1, 1, 2, 3]` gives adjacent equal values. A naive counter can treat the duplicate as another step and return `4`. Deduplicate first, or skip equal neighbors.

### Using a hash map when a set is enough

A dictionary can work, but the algorithm never needs a value associated with each key. A set stores exactly what is needed and makes the intent clearer.

### Trying to use the numeric range

Scanning from the minimum value to the maximum value is `O(max - min)`, which can be much larger than `O(n)`. For example, `[1, 10^9]` has two elements but a billion-wide range. The set avoids this entirely.

## Interview revision notes

| Question | Answer |
| --- | --- |
| What does "consecutive" mean? | Values differ by `1`; input positions do not matter. |
| Why use a set? | Average `O(1)` membership and automatic deduplication. |
| How do we find a run's start? | `num - 1 not in numsSet`. |
| Why not start at every number? | The same run gets traversed repeatedly, giving `O(n^2)`. |
| Why iterate over the set? | It removes duplicates, so each distinct start is processed once. |
| What is the time complexity? | `O(n)` average: outer loop plus total inner traversal. |
| What is the space complexity? | `O(n)` for the set. |
| What is the sorting alternative? | `O(n log n)` time and `O(n)` space for the sorted copy. |

## What generalizes

This is the **hash-set run detection** pattern:

1. Put the values in a set.
2. Find a canonical start condition.
3. Walk the run once.
4. Skip everything that is not a start.

The canonical start is what prevents repeated work. The same shape appears in problems that ask for the length of consecutive values, the start and end of ranges, or the number of connected numeric groups.

The broader lesson from this problem is:

> Don't just ask how to perform an operation efficiently. Ask whether you are performing the same operation repeatedly.

Sorting makes each run easy to see, but its `O(n log n)` cost is the tradeoff. The set plus the start check is what gives linear expected time: it identifies each run once and then walks it once.

## To remember

A run of consecutive values has exactly one smallest element, and that element is the only one whose predecessor is missing. Put all values in a set, iterate over the set, and start counting only when `num - 1 not in numsSet`. Extend with `current += 1` while `current` is in the set. This visits each distinct value once, so the total is `O(n)` average time and `O(n)` space. The start condition is `not in`, not `in`, and iterating the set instead of the original array is what prevents duplicate work.
