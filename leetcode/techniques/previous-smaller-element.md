# Previous Smaller Element: A Monotonic Increasing Stack

*For each index, the brute-force scan walks left until it finds a smaller value. A stack keeps only the candidates that can still become someone's answer. When a new value arrives, every candidate that is greater than or equal to it is discarded: the new value is closer, and no larger, so the old candidate can never be the nearest smaller value again.*

Part of the [`leetcode/`](../) techniques.

> **Original article:** [Previous Smaller Element](https://medium.com/algorithms-digest/previous-smaller-element-e3996fb8be3c)

## The problem

Given an array `nums`, for every index `i`, find the nearest index `j < i` such that `nums[j] < nums[i]`. That value is the **previous smaller element** (PSE) for `i`. If no such index exists, the answer is usually a sentinel such as `-1`.

“Previous” means nearest to the left, not any earlier value. For `[1, 6, 5, 4]`:

```text
index    value    previous smaller
0        1        none        -> -1
1        6        1           -> 1
2        5        1           -> 1
3        4        1           -> 1
```

The answer is `[-1, 1, 1, 1]`. The value `6` is not the answer for `5`, even though it is immediately to the left, because it is larger. The scan keeps moving left until it reaches `1`.

## The brute-force scan

For each `i`, start at `i - 1` and walk left:

```python
answer = [-1] * len(nums)

for i in range(len(nums)):
    for j in range(i - 1, -1, -1):
        if nums[j] < nums[i]:
            answer[i] = nums[j]
            break
```

The inner loop can visit every earlier element. With an array such as `[5, 4, 3, 2, 1]`, every element scans all the way to the start without finding a smaller value, so the work is `O(n^2)`. Arrays of equal values behave the same way when “smaller” is strict.

The question is whether all of those earlier elements need to be remembered.

## The candidate that can never win

Look at `[1, 12, 11]`. For `12`, the previous smaller element is `1`. For `11`, the scan goes left: `12` is larger, so it is skipped, and `1` is the answer. The same `1` serves both positions.

That means `12` does not need to be kept for `11`. In fact, once a closer, no-larger value exists, the older value is **dominated**. Any future element to the right that could have used `12` can use `11` instead: `11` is closer, and it is not larger. If a future value is smaller than or equal to `11`, then it is also smaller than or equal to `12`; if it is larger than `11`, then `11` is a valid answer and is closer than `12`.

This is the same elimination idea as a bounded heap. The heap throws away candidates that cannot be in the final top `k`; the stack throws away candidates that cannot be the nearest smaller value. Both are keeping only the values that still have a chance.

## The stack invariant

Maintain a stack of candidate values whose order is **strictly increasing** from bottom to top. The stack stores the surviving values from left to right, with the most recent candidate on top.

For each new value `x`:

1. Pop every value on top that is greater than or equal to `x`. Those values are dominated by `x` and can never be a previous smaller element again.
2. After the pops, the top of the stack is the nearest surviving value to the left. Because the stack is increasing and every value `>= x` was removed, the top is smaller than `x`. That is the PSE.
3. If the stack is empty, there is no previous smaller value; record the sentinel `-1`.
4. Push `x`. It becomes a candidate for future elements to its right.

The important part is not just that the stack is sorted. It is that the top is the **closest** surviving candidate. Stack order follows array order: values are pushed as the scan moves right, so the top is always the most recent surviving value to the left.

## Trace of `[1, 6, 5, 4]`

```text
start: stack = []

i = 0, x = 1
  nothing to pop
  stack empty -> PSE = -1
  push 1 -> stack = [1]

i = 1, x = 6
  top 1 < 6, so nothing to pop
  top is 1 -> PSE = 1
  push 6 -> stack = [1, 6]

i = 2, x = 5
  6 >= 5, pop 6
  top is 1 -> PSE = 1
  push 5 -> stack = [1, 5]

i = 3, x = 4
  5 >= 4, pop 5
  top is 1 -> PSE = 1
  push 4 -> stack = [1, 4]

answer = [-1, 1, 1, 1]
```

The `6` disappears when `5` arrives, and the `5` disappears when `4` arrives. They are not needed: `1` is still the nearest value that is smaller than either of them.

## The code

```python
def previous_smaller(nums: list[int]) -> list[int]:
    answer = [-1] * len(nums)
    stack: list[int] = []  # values, increasing from bottom to top

    for i, x in enumerate(nums):
        # Equal values are not "smaller", so they are popped too.
        while stack and stack[-1] >= x:
            stack.pop()

        if stack:
            answer[i] = stack[-1]

        stack.append(x)

    return answer
```

The stack holds values because the answer is a value. If the problem asks for the **index** of the previous smaller element, store indices instead and compare through the array:

```python
def previous_smaller_index(nums: list[int]) -> list[int]:
    answer = [-1] * len(nums)
    stack: list[int] = []  # indices, increasing by nums[index]

    for i, x in enumerate(nums):
        while stack and nums[stack[-1]] >= x:
            stack.pop()

        if stack:
            answer[i] = stack[-1]

        stack.append(i)

    return answer
```

Do not mix the two representations. A stack of values cannot return an index, and a stack of indices must compare `nums[stack[-1]]`, not the index itself.

## Duplicates and strictness

The comparison in the `while` condition encodes the definition:

- For a **strictly smaller** previous element, pop while `stack[-1] >= x`. An equal value is not smaller, so it should not become the answer.
- For a **smaller-or-equal** previous element, pop while `stack[-1] > x`. An equal value is acceptable, so it stays.

The same distinction appears in every monotonic-stack problem. The inequality is not an implementation detail; it is the problem statement translated into code.

## Complexity

Each element is pushed exactly once. Each element is popped at most once. The `while` loop can pop many values in one iteration, but across the whole scan there are at most `n` pops. The nested loop is therefore amortized `O(1)` per element, and the total time is `O(n)`.

The stack can hold every element in the worst case, such as a strictly increasing array where nothing is ever popped. The extra space is `O(n)`.

## Where the same stack appears

The pattern changes only by direction and inequality:

| Need | Scan | Stack order | Pop while |
| --- | --- | --- | --- |
| Previous smaller | left to right | increasing | `top >= x` |
| Previous greater | left to right | decreasing | `top <= x` |
| Next smaller | right to left | increasing | `top >= x` |
| Next greater | right to left | decreasing | `top <= x` |

In this repository:

- [Daily Temperatures](../15-daily-temperatures) uses a stack of unresolved indices to find the next greater temperature.
- [Largest Rectangle in Histogram](../20-largest-rectangle-in-histogram) uses previous and next smaller boundaries to find how far each bar can extend.
- [Online Stock Span](../16-online-stock-span) absorbs previous spans into the current day’s span, which is the same candidate-elimination idea.

The [bounded heap](./bounded-heap.md) note makes the same trade in a different structure: keep only the candidates that can still affect the answer.

## Mistakes

**Forgetting to pop dominated candidates.** If `6` stays on the stack when `5` arrives, the stack is no longer increasing, and `6` can be returned as a previous smaller element for a later value even though `5` is closer and smaller. The `while` loop is the algorithm, not an optimization.

**Using `>` when the answer must be strictly smaller.** An equal value remains on top and gets recorded as the answer, but it is not smaller. Use `>=` for strict PSE and `>` only when equal values count. See the [common mistakes key](../common-mistakes.md#using-the-wrong-inequality-in-a-monotonic-stack).

**Comparing indices as if they were values.** With an index stack, the comparison is `nums[stack[-1]] >= x`, and the answer is `stack[-1]`. Reading `stack[-1]` as the value is a type-level mistake that can silently produce the wrong answer.

**Assuming the stack top is the global minimum.** The stack top is the nearest surviving smaller candidate, not the minimum of everything seen so far. The global minimum might be farther left and not be the nearest.

**Thinking the nested loop is quadratic.** The outer loop runs `n` times, but each element enters and leaves the stack once. The total number of pops is bounded by `n`, so the scan is amortized `O(n)`.

**Using a sentinel that can be a real value.** `-1` is safe only if the array cannot contain `-1` or if the output contract allows it. If values can be negative, use `None` or an index sentinel that cannot collide with real data.

## To remember

Keep an increasing stack of surviving candidates. Before recording an answer, pop every value `>=` the current value because the current value is closer and no larger. The new top is the previous smaller element; an empty stack means none. Push the current value and continue. Each value is pushed and popped once, so the whole scan is `O(n)` time and `O(n)` space.
