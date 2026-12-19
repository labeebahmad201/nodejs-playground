# Longest Increasing Subsequence: Cache the Best Pocket Ending at Each Index

*An increasing subsequence may skip elements, so sliding-window and Kadane resets do not apply. Let `dp[i]` be the length of the longest strictly increasing subsequence ending at index `i`. Every single element starts a pocket of length `1`; an earlier smaller value `nums[k]` offers its cached pocket `dp[k]`, which `nums[i]` can extend to `dp[k] + 1`. Keep the best length per ending index and track the global maximum.*

Part of the [`leetcode/`](../) section. The central distinction is in [Confusing a subsequence with a contiguous subarray](../common-mistakes.md#confusing-a-subsequence-with-a-contiguous-subarray); the `+1` encoding is in [Updating the current dp value while still adding it](../common-mistakes.md#updating-the-current-dp-value-while-still-adding-it).

## The problem

> Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

```text
Example 1
Input: nums = [10,9,2,5,3,7,101,18]
Output: 4
Explanation: The longest increasing subsequence is [2,3,7,101], therefore the length is 4.
```

```text
Example 2
Input: nums = [0,1,0,3,2,3]
Output: 4
Explanation: One longest increasing subsequence is [0,1,2,3], using indices 0, 1, 4, 5.
```

```text
Example 3
Input: nums = [7,7,7,7,7,7,7]
Output: 1
Explanation: Equal values cannot extend each other because the subsequence must be strictly increasing.
```

The constraints are `1 <= nums.length <= 2500` and `-10^4 <= nums[i] <= 10^4`.

Problem link: [Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) (LeetCode 300).

## Brute force: try every subsequence

A **subsequence** is formed by deleting zero or more elements without changing the order of the remaining elements. Each index is either kept or skipped. To check every possibility, recurse on that choice:

```python
def brute(i, prev, length):
    if i == n:
        return length

    skip = brute(i + 1, prev, length)

    take = length
    if nums[i] > prev:
        take = brute(i + 1, nums[i], length + 1)

    return max(skip, take)
```

Start with `brute(0, float("-inf"), 0)`. Strictly greater (`nums[i] > prev`) enforces increasing values, and `prev` records the last value chosen so far.

There are `2^n` include/exclude leaves. For `n = 2500`, that is far beyond anything executable: the search cannot finish. It also recomputes the same suffix decisions after many different prefixes.

## Why contiguous-subarray tools do not fit

A **subarray** uses a contiguous range of indices. A **subsequence** can have holes: it only requires chosen indices to be increasing, not adjacent. That difference rules out the usual contiguous tools.

| Tool | Model it assumes | Why it does not solve LIS |
| --- | --- | --- |
| Sliding window | A contiguous range `[left, right]` whose validity changes as ends move | A subsequence can skip an element inside the range; there is no single window to shrink |
| Kadane's algorithm | A contiguous subarray ending at the previous index, kept or restarted | The current value can combine with an earlier pocket even when the values between them are not increasing |
| Monotonic stack | Candidates that can be discarded once they are dominated for a nearest/next relation | LIS is a longest chain over arbitrary gaps, and earlier small values remain useful predecessors for many future values |

For Example 1:

```text
nums: [10, 9, 2, 5, 3, 7, 101, 18]

longest contiguous increasing subarray: [3, 7, 101]          length 3
longest increasing subsequence:         [2, 3, 7, 101]       length 4
                                        indices 2, 4, 5, 6
```

The subsequence uses `2` at index `2`, skips `5` at index `3`, and still uses `3` at index `4`. The sequence `2 -> 5 -> 3` is not increasing in a contiguous window, but the selected subsequence never chose `5` in the first place. A contiguous scan resets at the `5 -> 3` drop and loses the earlier `2`; a subsequence can leave it in its pocket for later.

### Why the monotonic stack attempt does not capture it

A monotonic stack works by discarding elements that can no longer be the answer for a local relation: for example, a shorter bar that is blocked on both sides, or a candidate that cannot be the nearest smaller element. LIS has no such nearest-neighbor relation. A later value may extend any earlier smaller pocket, and a value that looks superseded by something larger can still be the easier predecessor for a later value. Popping it discards a valid start or extension.

The fast LIS algorithm eventually uses a sorted `tails` array, but that is not a monotonic stack. It keeps one best tail per subsequence length and **replaces** a slot via binary search rather than popping a suffix while scanning.

## The observation: little pockets, one cached best per index

Look at what a valid increasing subsequence ending at each index of Example 1 can be:

```text
index:   0   1   2   3   4   5    6    7
nums:   10   9   2   5   3   7  101   18

index 2 (value 2):    [2]                 length 1
index 3 (value 5):    [2, 5]              length 2
index 4 (value 3):    [2, 3]              length 2
index 5 (value 7):    [2, 3, 7]           length 3   (also [2, 5, 7])
index 6 (value 101):  [2, 3, 7, 101]      length 4
index 7 (value 18):   [2, 3, 7, 18]       length 4
```

Each index is the end of a **pocket** — a subsequence that may leave gaps in the original array. We do not need to keep every pocket. For a fixed ending index `k`, every pocket ending at `k` shares the same last value `nums[k]`. If two pockets end at `k`, the longer one is always at least as useful: any future value that can extend the shorter one can also extend the longer one. So one cached number per ending index is enough:

> `dp[i]` is the length of the longest strictly increasing subsequence that **ends at index `i`**. It must include `nums[i]`.

This is the important difference from a global prefix answer. `dp[i]` is not "the longest increasing subsequence anywhere in `nums[0..i]`". It is specifically the best pocket whose last element is `nums[i]`.

### The recurrence

Every index starts a subsequence of length `1` consisting of itself:

```python
dp[i] = 1
```

To end a longer subsequence at `i`, take any earlier index `k < i` whose value is strictly smaller, and append `nums[i]` to the best pocket ending at `k`:

```python
if nums[k] < nums[i]:
    dp[i] = max(dp[i], dp[k] + 1)
```

In formula form:

```text
dp[i] = 1 + max({dp[k] : 0 <= k < i and nums[k] < nums[i]} ∪ {0})
answer = max(dp[i] for i in range(n))
```

The strict `<` is required. With `nums = [7, 7, 7, 7]`, no equal value can extend another, so every `dp[i]` stays `1`.

### Why the recurrence is correct

- **Base case:** a single element is always a strictly increasing subsequence of length `1`.
- **Any candidate:** suppose a valid subsequence ends at `i` and is longer than one element. Its previous selected index is some `k < i` with `nums[k] < nums[i]`. Removing `nums[i]` leaves a valid increasing subsequence ending at `k`, whose length is at most `dp[k]`. So the candidate length is at most `dp[k] + 1`.
- **Achievability:** for any valid `k`, appending `nums[i]` to the optimal subsequence ending at `k` produces a valid strictly increasing subsequence of length `dp[k] + 1` ending at `i`.
- **Completeness:** taking the maximum over all matching earlier indices and the base case `1` gives exactly the best pocket ending at `i`.

The global answer is `max(dp)` because the longest subsequence may end at any index, not necessarily the last index.

## The submitted code

The solution used this state and transition:

```python
class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        n = len(nums)
        dp = [1] * n
        longest = 0

        for i in range(n):
            longestSubsequenceForI = 0
            for k in range(i):
                if nums[k] < nums[i]:
                    longestSubsequenceForI = max(
                        longestSubsequenceForI, dp[k] + dp[i]
                    )

            dp[i] = max(dp[i], longestSubsequenceForI)
            longest = max(dp[i], longest)

        return longest
```

This is correct. The subtle line is `dp[k] + dp[i]`:

- `dp[i]` is initialized to `1`, the length of the one-element subsequence containing only `nums[i]`.
- `dp[i]` is not written until **after** the inner loop, so throughout the loop `dp[i]` is still `1`.
- Therefore `dp[k] + dp[i]` means `dp[k] + 1`.
- After the loop, `dp[i]` is updated once and `longest` records the best value seen anywhere.

The `for k in range(i)` bound is also right: `k` visits `0` through `i - 1`, so an index is only compared with earlier elements, never with itself.

The equivalent, clearer version writes `dp[i]` in place and uses the explicit `+1`:

```python
class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        n = len(nums)
        dp = [1] * n
        longest = 0

        for i in range(n):
            for k in range(i):
                if nums[k] < nums[i]:
                    dp[i] = max(dp[i], dp[k] + 1)

            longest = max(longest, dp[i])

        return longest
```

The difference matters if you move the update inside the loop. With `dp[i]` already updated and still adding `dp[i]`, the current element gets counted again on every later match. That is why the in-place version must use `dp[k] + 1`, not `dp[k] + dp[i]`. See [updating the current dp value while still adding it](../common-mistakes.md#updating-the-current-dp-value-while-still-adding-it).

## Trace of Example 1

Input: `nums = [10, 9, 2, 5, 3, 7, 101, 18]`

| `i` | `nums[i]` | Earlier smaller indices `k` with `dp[k]` | Best `dp[k] + 1` | `dp[i]` | One best pocket ending at `i` |
| ---: | ---: | --- | ---: | ---: | --- |
| 0 | 10 | none | — | 1 | `[10]` |
| 1 | 9 | none (`10 > 9`) | — | 1 | `[9]` |
| 2 | 2 | none | — | 1 | `[2]` |
| 3 | 5 | `k = 2` (`dp = 1`) | 2 | 2 | `[2, 5]` |
| 4 | 3 | `k = 2` (`dp = 1`) | 2 | 2 | `[2, 3]` |
| 5 | 7 | `k = 2` (1), `k = 3` (2), `k = 4` (2) | 3 | 3 | `[2, 3, 7]` or `[2, 5, 7]` |
| 6 | 101 | `k = 0` (1), `k = 1` (1), `k = 2` (1), `k = 3` (2), `k = 4` (2), `k = 5` (3) | 4 | 4 | `[2, 3, 7, 101]` |
| 7 | 18 | `k = 0` (1), `k = 1` (1), `k = 2` (1), `k = 3` (2), `k = 4` (2), `k = 5` (3); `k = 6` fails because `101 > 18` | 4 | 4 | `[2, 3, 7, 18]` |

The final `dp` array is `[1, 1, 1, 2, 2, 3, 4, 4]`, so the answer is `4`.

The `5` at index `3` is skipped by `[2, 3, 7, 101]`, while the `2` at index `2` is reused by both `[2, 5]` and `[2, 3]`. That is the pocket behavior: earlier cached endings remain available whenever a later value is larger than their last value.

## Cost

Let `n = len(nums)`.

| Approach | Time | Extra space | What it stores |
| --- | ---: | ---: | --- |
| Brute-force recursion | `O(2^n)` | `O(n)` recursion stack | Every include/exclude choice |
| `dp[i]` ending at `i` | `O(n^2)` | `O(n)` | Best pocket length per ending index |
| `tails` + binary search | `O(n log n)` | `O(n)` | Smallest tail per subsequence length |

For `n = 2500`, the DP inner loop performs `n(n - 1) / 2 = 3,123,750` comparisons, which is comfortably practical in Python. Space is one integer per index.

## Faster follow-up: `tails` and `bisect_left`

LIS is also the problem behind the `O(n log n)` patience-sorting algorithm. Instead of storing a best pocket for every ending index, keep:

> `tails[length - 1]` = the smallest possible tail value of any strictly increasing subsequence of length `length` seen so far.

`tails` is sorted. For each value `x`:

1. Find the leftmost position `pos` where `tails[pos] >= x` using `bisect_left`.
2. If no such position exists, append `x`: it extends the longest subsequence found so far.
3. Otherwise replace `tails[pos]` with `x`: the same length now has a smaller tail, which is at least as easy to extend later.

```python
from bisect import bisect_left

class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        tails = []

        for x in nums:
            pos = bisect_left(tails, x)

            if pos == len(tails):
                tails.append(x)
            else:
                tails[pos] = x

        return len(tails)
```

For Example 1, `tails` evolves as follows:

```text
10  -> [10]
9   -> [9]
2   -> [2]
5   -> [2, 5]
3   -> [2, 3]          replace 5
7   -> [2, 3, 7]
101 -> [2, 3, 7, 101]
18  -> [2, 3, 7, 18]   replace 101
```

The length is `4`. Note that `[2, 3, 7, 18]` is one valid increasing subsequence here, but `tails` generally stores tail values that do not all come from the same subsequence. It gives the length without directly reconstructing the chosen indices.

`bisect_left` is the strict version: a duplicate lands on the equal slot and replaces it instead of extending. Using `bisect_right` would allow equal values to append and would compute the longest **non-decreasing** subsequence instead.

## Edge cases

- **Single element `[5]`:** `dp = [1]`, answer `1`.
- **All equal `[7, 7, 7, 7]`:** no `<` match, so every `dp[i] = 1`; answer `1`.
- **Strictly decreasing `[5, 4, 3, 2, 1]`:** every pocket is a single element; answer `1`.
- **Strictly increasing `[1, 2, 3, 4]`:** each index extends the previous one, so `dp = [1, 2, 3, 4]`; answer `4`.
- **Duplicates mixed with increasing values `[0, 1, 0, 3, 2, 3]`:** `[0, 1, 2, 3]` uses indices `0, 1, 4, 5`; answer `4`.
- **Negative values `[-5, -4, -3]`:** only comparisons matter; answer `3`.
- **Answer not at the last index `[1, 2, 3, 0]`:** `dp = [1, 2, 3, 1]`; return `max(dp)` or the tracked `longest`, not `dp[-1]`.
- **Empty input:** outside the stated constraints (`n >= 1`). The tracked-`longest` version returns `0` without error; a direct `max(dp)` would raise on an empty list.

## Mistakes worth naming

- **Treating a subsequence as a contiguous subarray.** Sliding windows, Kadane's running subarray, and resets at a drop cannot represent pockets with holes. See [Confusing a subsequence with a contiguous subarray](../common-mistakes.md#confusing-a-subsequence-with-a-contiguous-subarray).
- **Adding `dp[i]` while also updating `dp[i]` in the inner loop.** The submitted `dp[k] + dp[i]` works only because `dp[i]` stays `1` until after the inner loop. Updating it in place with `dp[k] + dp[i]` double-counts the current element; use `dp[k] + 1`. See [Updating the current dp value while still adding it](../common-mistakes.md#updating-the-current-dp-value-while-still-adding-it).
- **Defining `dp[i]` as the global best prefix instead of the best pocket ending at `i`.** For `[5, 6, 1, 2]`, at `i = 3` (`2`), `k = 2` has `nums[2] = 1 < 2`, but the prefix best through index `2` is `[5, 6]`, ending at `6`, not at `1`. Appending `2` to that prefix would be invalid. `dp[k]` must describe a subsequence ending at `k`, not an arbitrary subsequence from the prefix.
- **Using `<=` instead of `<`.** Equal values cannot both appear in a strictly increasing subsequence; `[7, 7, 7]` would become length `3` instead of `1`.
- **Returning the last DP slot instead of the maximum.** The longest subsequence can end earlier; `[1, 2, 3, 0]` has answer `3`, while `dp[-1] = 1`.
- **Initializing every `dp[i]` to `0`.** A one-element subsequence has length `1`; with a zero base, an element with no smaller predecessor would contribute `0` instead of `1`.
- **Using `bisect_right` for the strict `tails` version.** It treats equal values as extendable and computes the longest non-decreasing subsequence instead.

## To remember

A subsequence is not a sliding window: it can skip elements, so think of each earlier index as a cached pocket whose last value can be extended later. Define `dp[i]` as the longest strictly increasing subsequence **ending at `i`**, start every index at `1`, and for every earlier smaller `nums[k]` update `dp[i]` with `dp[k] + 1`. Track the maximum over all indices. The direct DP is `O(n^2)` time and `O(n)` space; for the recognized LIS algorithm, keep the sorted `tails` array, replace at `bisect_left(tails, x)`, and return `len(tails)` in `O(n log n)` time.
