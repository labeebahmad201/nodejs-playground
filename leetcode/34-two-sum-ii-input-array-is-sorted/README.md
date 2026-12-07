# Two Sum II: Binary Search the Complement to the Right

*The array is sorted, so the complement of each number can be found with binary search instead of a hash map. Search only to the right: any pair whose smaller index is `i` is found when the loop reaches `i`, so searching left would only repeat work. Starting at `i + 1` also prevents using the same element twice.*

Part of the [`leetcode/`](../) section. This is the sorted-array, constant-space version of [`22-two-sum`](../22-two-sum/), and it uses the same halving idea as [`04-binary-search`](../04-binary-search/).

## The problem

> Given a **1-indexed** array of integers `numbers` that is already sorted in non-decreasing order, find two numbers that add up to a specific `target` number. Let these two numbers be `numbers[index1]` and `numbers[index2]` where `1 <= index1 < index2 <= numbers.length`.
>
> Return the indices of the two numbers, `index1` and `index2`, added by one as an integer array `[index1, index2]`.
>
> The tests are generated such that there is exactly one solution. You may not use the same element twice. Your solution must use only constant extra space.

```text
Example 1
Input:  numbers = [2,7,11,15], target = 9
Output: [1,2]
Explanation: 2 + 7 = 9.

Example 2
Input:  numbers = [2,3,4], target = 6
Output: [1,3]
Explanation: 2 + 4 = 6.

Example 3
Input:  numbers = [-1,0], target = -1
Output: [1,2]
Explanation: -1 + 0 = -1.
```

The constraints are `2 <= numbers.length <= 3 * 10^4`, `-1000 <= numbers[i] <= 1000`, `numbers` is sorted in non-decreasing order, and `-1000 <= target <= 1000`.

The indices in the answer are **1-based**, while Python indexes are **0-based**. The conversion happens only at the return.

## Why not a hash map?

The usual Two Sum solution stores each number's index in a hash map and looks up `target - current`:

```text
time:  O(n)
space: O(n)
```

That violates this problem's constant-space requirement. The sorted order is the extra structure that lets us avoid the map.

The output itself is a two-element list, which is `O(1)` extra space. The restriction is about the working storage used to find the pair.

## The complement idea

For each number `numbers[i]`, the other number must be:

```text
complement = target - numbers[i]
```

If the complement exists later in the array, the pair is found. If it does not exist, `numbers[i]` cannot be part of any valid pair.

Because the array is sorted, "does the complement exist later?" is a binary-search question, not a scan.

## Why search only to the right?

Suppose a valid pair uses indices `j < i`. When the outer loop reached `j`, it searched the range `j + 1 ... n - 1`, which includes `i`. So the pair would already have been found.

That is why the current index only needs to look right:

```text
at index i: search numbers[i + 1 : n]
```

Searching left would be redundant. It might return the same pair a second time, but it cannot find a new pair that the earlier, smaller index did not already cover.

Example:

```text
numbers = [1, 2, 8, 11]
target  = 9
```

- At `i = 0`, `numbers[i] = 1`, complement `8` is on the right and is found.
- At `i = 2`, `numbers[i] = 8`, complement `1` is on the left. We do not need to search left because the pair was already found from index `0`.

This is the point the original reasoning makes: if the left side had a value that paired with the current one, the complement search from that left value would have caught it.

## Why start at `i + 1`?

The problem says the same element may not be used twice. Starting the search at `i + 1` enforces that.

If the search started at `i`, then for `numbers = [3, 3]` and `target = 6`, the first iteration could pair index `0` with itself and return `[1, 1]`, which is invalid. Starting at `i + 1` forces the second `3` to be a different index.

If the complement equals `numbers[i]` and there is another copy later, binary search on the right still finds it. Duplicates are allowed; reusing the same index is not.

## The binary search

The helper searches a sorted subarray with inclusive bounds:

```python
def binarySearch(nums, l, r, t):
    while l <= r:
        mid = (l + r) // 2

        if nums[mid] == t:
            return mid
        elif t < nums[mid]:
            r = mid - 1
        else:
            l = mid + 1

    return -1
```

`-1` is a sentinel meaning "not found." The caller checks for it before converting the index.

The bounds are `l = i + 1` and `r = n - 1`. If `i` is the last index, then `l = n` and `r = n - 1`, so the loop does not run and the helper returns `-1`.

## The code

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        def binarySearch(nums: list[int], l: int, r: int, t: int) -> int:
            while l <= r:
                mid = (l + r) // 2

                if nums[mid] == t:
                    return mid
                elif t < nums[mid]:
                    r = mid - 1
                else:
                    l = mid + 1

            return -1

        n = len(numbers)

        for i in range(0, n):
            complement = target - numbers[i]
            index = binarySearch(numbers, i + 1, n - 1, complement)

            if index != -1:
                return [i + 1, index + 1]

        return []
```

The outer loop considers each possible smaller index. The helper searches only the larger indices, so the pair is always returned in increasing order: `i < index`.

The final `return []` is a fallback. The problem guarantees exactly one solution, so it is not reached for valid inputs.

## Dry run

Use `numbers = [2, 7, 11, 15]`, `target = 9`.

At `i = 0`:

```text
numbers[0] = 2
complement = 9 - 2 = 7
search range = indices 1..3
```

Binary search:

```text
l = 1, r = 3
mid = 2 -> numbers[2] = 11 > 7  -> r = 1
mid = 1 -> numbers[1] = 7       -> found
```

Return:

```text
[i + 1, index + 1] = [1, 2]
```

The answer is `[1, 2]`, matching `2 + 7 = 9`.

## Cost

Let `n = len(numbers)`.

- The outer loop runs `n` times.
- Each binary search takes `O(log n)`.
- Total time: `O(n log n)`.
- Extra space: `O(1)`.

The binary search is iterative, so it does not use recursion stack space. The only variables are `i`, `complement`, `l`, `r`, and `mid`.

For `n = 3 * 10^4`, `n log n` is comfortably within the limits.

## Alternative: two pointers

The sorted order also supports an `O(n)` solution with `O(1)` space:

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

Why it works:

- If `numbers[left] + numbers[right] < target`, then `numbers[left]` is too small to pair with any index at or before `right`; every such sum is no larger. So discard `left`.
- If the sum is greater than `target`, then `numbers[right]` is too large to pair with any index at or after `left`; every such sum is no smaller. So discard `right`.

Each step removes one index permanently, so the loop is `O(n)`.

The binary-search solution is the one documented as the main solution because it follows the complement reasoning directly. The two-pointer version is the usual optimal follow-up when the interviewer asks to improve the time.

## Edge cases

- **Negative numbers:** The array is still sorted, and the complement arithmetic works unchanged.
- **Duplicate values:** A duplicate is fine as long as the two copies have different indices. Starting at `i + 1` allows that.
- **Two elements:** The first iteration searches the second element; the pair is found or the loop ends.
- **Target smaller than every possible sum:** No pair is found; the fallback returns `[]`.
- **Target larger than every possible sum:** Same behavior.
- **`numbers[i] * 2 == target`:** The search starts after `i`, so a second copy is required. Using the same index is not allowed.
- **Exactly one solution:** Guaranteed by the problem, so the first found pair can be returned immediately.

## Common mistakes

**Searching from index `0`.** That can reuse the same element and return `[i + 1, i + 1]`. Start at `i + 1`.

**Searching the left side too.** It is redundant: the pair would already have been found when the smaller index was the outer-loop index. It doubles the work without finding anything new.

**Returning 0-based indices.** The problem wants 1-based indices, so add `1` to both the outer index and the binary-search result.

**Using a hash map.** It gives `O(n)` time but `O(n)` space, which violates the constant-space requirement.

**Forgetting that the array is sorted.** Binary search is only valid because the input is non-decreasing. If it were unsorted, this approach would be wrong.

**Using exclusive bounds incorrectly.** The helper uses inclusive `l` and `r`, so the loop condition is `l <= r`, the left move is `mid + 1`, and the right move is `mid - 1`.

**Assuming the values are positive.** They can be negative; the comparison logic still works.

## To remember

For each `i`, compute `target - numbers[i]` and binary-search for it only in `numbers[i + 1:]`. The right side is the only place a new pair can be found; the left side was covered by earlier iterations, and `i + 1` prevents reusing the same element. Return 1-based indices. The binary-search version is `O(n log n)` time and `O(1)` space; the two-pointer version improves the time to `O(n)` while keeping the same space.
