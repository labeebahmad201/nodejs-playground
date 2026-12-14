# Time Based Key-Value Store: Binary Search the Latest Timestamp

*Each key owns a list of `(value, timestamp)` pairs. Timestamps arrive in increasing order, so appending keeps every list sorted. `get` binary-searches for the rightmost timestamp at or before the query: record every valid candidate, move right to look for a later one, and move left when the midpoint is too new. The last recorded value is the answer.*

Part of the [`leetcode/`](../) section. The search is the rightmost-valid variant of [Binary Search](../04-binary-search/).

## The problem

> Design a time-based key-value data structure that can store multiple values for the same key at different timestamps and retrieve the key's value at a certain timestamp.
>
> Implement the `TimeMap` class:
>
> - `TimeMap()` initializes the object.
> - `set(String key, String value, int timestamp)` stores the key with the value at the given timestamp.
> - `get(String key, int timestamp)` returns a value such that `set` was called previously with `timestamp_prev <= timestamp`. If there are multiple such values, return the value with the largest `timestamp_prev`. If there are no values, return `""`.

```text
set("foo", "bar", 1)
get("foo", 1)      -> "bar"
get("foo", 3)      -> "bar"

set("foo", "bar2", 4)
get("foo", 4)      -> "bar2"
get("foo", 5)      -> "bar2"
```

```text
set("love", "high", 10)
set("love", "low", 20)

get("love", 5)     -> ""
get("love", 10)    -> "high"
get("love", 15)    -> "high"
get("love", 20)    -> "low"
get("love", 25)    -> "low"
```

The constraints include `1 <= key.length, value.length <= 100`, `1 <= timestamp <= 10^7`, and at most `2 * 10^5` calls to `set` and `get`.

The important guarantee is:

> All the timestamps of `set` are strictly increasing.

That guarantee is what lets `set` append and what makes the per-key list sorted without any explicit sort.

Problem link: [Time Based Key-Value Store](https://leetcode.com/problems/time-based-key-value-store/) (LeetCode 981).

## The data shape

One key can have many values over time, so each key needs a list:

```text
store["foo"] = [
    ("bar",  1),
    ("bar2", 4),
    ("bar3", 9),
]
```

The pair order is `(value, timestamp)`. The value is what a query returns; the timestamp is the search key.

Because timestamps are strictly increasing, the list is already sorted by timestamp:

```text
timestamps: 1, 4, 9
              ^     ^
           oldest  newest
```

`set` becomes an append:

```python
self.store[key].append((value, timestamp))
```

No sorting is needed. If timestamps were not guaranteed to increase, the list would not be sorted, and binary search would be invalid. In that case, the insertion would have to keep the list ordered, for example with `bisect.insort`, or each `get` would have to sort first.

## How the design falls out

The pieces follow directly from the requirements:

1. One key has many values over time, so each key needs a list of pairs.
2. Timestamps arrive in increasing order, so appending keeps that list sorted.
3. The query wants the largest timestamp `<= timestamp`, so it needs the **rightmost valid** entry, not any valid entry.
4. A valid midpoint is a candidate, not necessarily the answer. Record it and search right for a later one.
5. A midpoint that is too new rules out itself and everything to its right, because the list is sorted. Search left.

That is the whole design. The binary search is not looking for equality; it is looking for the boundary between "old enough" and "too new."

## What `get` must find

`get(key, timestamp)` wants the **rightmost** entry whose timestamp is at most the query:

```text
timestamps: 1   4   9
query:            5
valid:      yes yes no
answer:        ^
             timestamp 4
```

This is the predecessor search, or "rightmost `<=` target." It is not enough to find *any* valid timestamp. If several entries are valid, the latest one wins.

A linear scan from the end would work, but a key can have many entries and `get` can be called many times. Binary search reduces each query to `O(log n)`.

## The binary-search invariant

The array is sorted by timestamp ascending. Keep a search interval `[left, right]` and a `result` string.

At each midpoint:

- If `arr[mid].timestamp <= query`, the midpoint is a **valid candidate**, but a later entry may be even closer to the query. Record the value and move **right**:
  ```text
  left = mid + 1
  ```
- If `arr[mid].timestamp > query`, the midpoint is too new. Everything at and to its right is also too new, because the array is sorted. Move **left**:
  ```text
  right = mid - 1
  ```

The search continues until `left > right`. The last value recorded is the rightmost valid timestamp.

This is the direction rule that is easy to flip:

```text
valid candidate (<= query) -> search right for a later candidate
too new (> query)          -> search left for an older candidate
```

## Trace

For:

```text
arr = [("a", 1), ("b", 3), ("c", 4), ("d", 6)]
query = 5
```

| `left` | `right` | `mid` | Timestamp | Action | `result` |
| ---: | ---: | ---: | ---: | --- | --- |
| 0 | 3 | 1 | 3 | valid, record, move right | `"b"` |
| 2 | 3 | 2 | 4 | valid, record, move right | `"c"` |
| 3 | 3 | 3 | 6 | too new, move left | `"c"` |
| 3 | 2 | — | — | loop ends | `"c"` |

The answer is `"c"`, from timestamp `4`, the largest timestamp `<= 5`.

For `query = 0`, every midpoint is too new, so `right` keeps moving left, `left` eventually passes it, and `result` stays `""`.

For `query = 10`, every midpoint is valid, so the search keeps moving right and records the final entry.

## The code

This is the original solution, with the array type corrected to the pairs it actually stores:

```python
from collections import defaultdict


class TimeMap:
    def __init__(self):
        self.store = defaultdict(list)

    def set(self, key: str, value: str, timestamp: int) -> None:
        self.store[key].append((value, timestamp))

    def _binarySearch(
        self,
        arr: list[tuple[str, int]],
        timestamp: int,
    ) -> str:
        left = 0
        right = len(arr) - 1

        maximum = float("-inf")
        strVal = ""

        while left <= right:
            mid = (left + right) // 2

            if arr[mid][1] <= timestamp:
                if arr[mid][1] >= maximum:
                    strVal = arr[mid][0]
                    maximum = arr[mid][1]
                left = mid + 1
            else:
                right = mid - 1

        return strVal

    def get(self, key: str, timestamp: int) -> str:
        return self._binarySearch(self.store[key], timestamp)
```

`strVal = ""` is the sentinel for "no value found." The problem uses the empty string as the missing result, so no separate found flag is needed.

`self.store[key]` is safe because `store` is a `defaultdict(list)`. A missing key gives an empty list. The empty list has `left = 0` and `right = -1`, so the loop does not run and the function returns `""`.

## The maximum is redundant

The `maximum` variable is not wrong, but it is unnecessary. The binary search already guarantees that each accepted candidate is later than the previous one.

Here is why:

1. When `arr[mid][1] <= timestamp`, the code records it and sets `left = mid + 1`.
2. The entire search interval moves to the right of `mid`.
3. Any future accepted midpoint therefore has a larger index.
4. The array is sorted by timestamp, so a larger index means a larger or equal timestamp.

The last accepted candidate is therefore automatically the largest timestamp `<= query`. The `maximum` check cannot reject a later accepted candidate; it is always true when it matters.

The `strVal` assignment alone is enough:

```python
if arr[mid][1] <= timestamp:
    strVal = arr[mid][0]
    left = mid + 1
else:
    right = mid - 1
```

The simplified helper:

```python
def _binarySearch(
    self,
    arr: list[tuple[str, int]],
    timestamp: int,
) -> str:
    left = 0
    right = len(arr) - 1
    result = ""

    while left <= right:
        mid = (left + right) // 2

        if arr[mid][1] <= timestamp:
            result = arr[mid][0]
            left = mid + 1
        else:
            right = mid - 1

    return result
```

This is not just shorter. It removes a second source of truth. The search's movement already encodes "I am moving toward larger valid timestamps"; tracking `maximum` repeats that information.

Duplicate timestamps would make the `>=` versus `>` distinction visible, but the problem says timestamps are strictly increasing, so that case cannot occur. Even if duplicates were allowed, the `<=` branch keeps moving right, so the last accepted duplicate would overwrite the earlier one; a separate maximum still would not be needed.

## Why not return early on an exact match?

An early return like this is tempting:

```python
if arr[mid][1] == timestamp:
    return arr[mid][0]
```

Under LeetCode's strictly increasing timestamps, an exact match is unique, so this is safe. But it is not needed, and it is less general:

- If duplicate timestamps were allowed, an exact match in the middle might not be the latest value for that timestamp. Continuing right finds the rightmost one.
- The no-early-return version has one exit and one rule. It records the candidate and keeps searching right; if no later timestamp is valid, the exact match remains the answer.

The important mistake to avoid is returning as soon as `arr[mid][1] <= timestamp`. That returns the **first** valid timestamp found by the binary search, not necessarily the largest. The search must continue right after every valid candidate.

## Why `left <= right`?

Use `<=`, not `<`.

With `left < right`, a one-element interval never enters the loop. If that single element is the only valid candidate, the function returns `""` even though a value exists.

Example:

```text
arr = [("only", 5)]
query = 5
```

`left = 0`, `right = 0`. The loop condition `left <= right` enters and records `"only"`. The condition `left < right` would skip it.

The loop must keep running while a candidate interval exists, including the interval with one element.

## Edge cases

- **Missing key.** `defaultdict(list)` gives an empty list, so `get` returns `""`.
- **Query before the first timestamp.** Every midpoint is too new; `result` stays `""`.
- **Query after the last timestamp.** Every midpoint is valid; the final value is returned.
- **Exact timestamp.** The exact entry is recorded; the search continues right but finds nothing newer within the bound.
- **One entry.** `left <= right` checks it. `left < right` would miss it.
- **Empty store.** The same empty-list path returns `""`.
- **Timestamp gaps.** Binary search does not need every timestamp to exist; it finds the rightmost stored timestamp `<=` the query.
- **Defaultdict side effect.** Reading a missing key through `self.store[key]` inserts an empty list. It is harmless for this problem. Use `self.store.get(key, [])` if avoiding that mutation matters.
- **Unsorted timestamps.** The problem guarantees increasing timestamps. If that guarantee is removed, appending no longer keeps the list sorted, and binary search is invalid until the list is ordered.

## Cost

Let `n` be the number of values stored for the queried key.

- `set`: `O(1)` amortized. Appending to the key's list is constant-time on average; the timestamp guarantee means no search or insertion position is needed.
- `get`: `O(log n)`. Each iteration halves the search interval.
- Space: `O(N)` for all stored entries across all keys, where `N` is the total number of `set` calls.
- Auxiliary space for `get`: `O(1)`.

A linear backward scan would be `O(n)` per `get`. With many timestamps for one key and many queries, that becomes too slow. Binary search is the reason this data structure is efficient.

## Mistakes worth naming

**Returning the first valid value.** A midpoint with `timestamp <= query` is a candidate, not necessarily the answer. Record it and keep moving right. See [returning the first timestamp at or before the query](../common-mistakes.md#returning-the-first-timestamp-at-or-before-the-query).

**Using `left < right`.** The last one-element interval is still a candidate. Use `left <= right`. See [using a strict loop bound in a binary search](../common-mistakes.md#using-a-strict-loop-bound-in-a-binary-search).

**Moving the bounds in the wrong direction.** A valid candidate means search right for a later one; a timestamp that is too new means search left for an older one. See [reversing the bounds when binary searching timestamps](../common-mistakes.md#reversing-the-bounds-when-binary-searching-timestamps).

**Tracking a maximum that the search already guarantees.** After recording a valid midpoint, `left = mid + 1` moves the interval to later timestamps. The last accepted candidate is already the largest valid one. See [tracking a maximum in a sorted timestamp search](../common-mistakes.md#tracking-a-maximum-in-a-sorted-timestamp-search).

**Returning immediately on the first `<=` match.** This is the same bug as returning the first valid value. Only an exact-match return is safe under the problem's unique timestamps, and even that is unnecessary.

**Assuming the per-key list is sorted without the timestamp guarantee.** Appending is sorted because the problem says timestamps strictly increase. If that guarantee is absent, use an ordered insertion or sort before searching.

**Using `list[int]` for the array of pairs.** The list contains `(value, timestamp)` tuples, not integers. The annotation does not affect runtime, but it hides the shape the search depends on.

**Reading `arr[mid][0]` when the comparison is on `arr[mid][1]`.** Index `0` is the value; index `1` is the timestamp. The search compares timestamps and returns values.

## To remember

Store `(value, timestamp)` per key and append because timestamps arrive in increasing order. In `get`, binary-search for the rightmost timestamp `<= query`: record every valid candidate and move right, move left when the midpoint is too new, and use `left <= right` so the last element is checked. The last recorded value is the answer. No maximum tracker is needed, because moving right after each valid candidate already guarantees that the last one is the largest. The result is `O(log n)` per `get` and `O(1)` amortized per `set`.
