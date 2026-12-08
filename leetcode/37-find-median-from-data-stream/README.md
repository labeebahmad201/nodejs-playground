# Find Median from Data Stream: Two Heaps Around the Middle

*The stream arrives unsorted, but the median only needs the middle of the sorted order. Re-sorting on every query repeats an `O(n log n)` cost. Keep the lower half in a max-heap and the upper half in a min-heap; each insertion becomes a constant number of `O(log n)` heap operations, and the median sits at the roots.*

Part of the [`leetcode/`](../) section.

## The problem

> Design a data structure that supports adding integers from a data stream and finding the median of all elements so far.
>
> Implement the `MedianFinder` class:
>
> - `MedianFinder()` initializes the object.
> - `void addNum(int num)` adds the integer `num` from the data stream.
> - `double findMedian()` returns the median of all elements so far.
>
> The median is the middle value in an ordered list. For an even number of values, it is the average of the two middle values.

```text
Input
["MedianFinder","addNum","addNum","findMedian","addNum","findMedian"]
[[],[1],[2],[],[3],[]]

Output
[null,null,null,1.50000,null,2.00000]
```

```text
Input
["MedianFinder","addNum","findMedian","addNum","findMedian",
 "addNum","findMedian","addNum","findMedian","addNum","findMedian"]
[[],[-1],[],[-2],[],[-3],[],[-4],[],[-5],[]]

Output
[null,null,-1.00000,null,-1.50000,null,-2.00000,
 null,-2.50000,null,-3.00000]
```

The constraints are `-10^5 <= num <= 10^5`, and at most `5 * 10^4` calls are made to `addNum` and `findMedian`. `findMedian` is only called when at least one number has been added.

## The trap: the stream is not sorted

The numbers arrive in arbitrary order. The middle index of the input array is not the median:

```text
arrival order:  [5, 1, 9]
middle index:   1  ->  value 1
sorted order:   [1, 5, 9]
actual median:  5
```

This is the same problem-reading trap as assuming an unsorted input has a usable middle index. The fix is not to read the array by position; it is to maintain enough order to know the middle values.

## The naive version and its repeated cost

Append every number, then sort before answering:

```python
class MedianFinder:
    def __init__(self):
        self.nums = []

    def addNum(self, num: int) -> None:
        self.nums.append(num)

    def findMedian(self) -> float:
        self.nums.sort()
        n = len(self.nums)
        if n % 2:
            return self.nums[n // 2]
        return (self.nums[n // 2 - 1] + self.nums[n // 2]) / 2
```

`addNum` is `O(1)`, but every `findMedian` sorts the whole stream in `O(n log n)`. If `findMedian` is called thousands of times, the same ordering work is thrown away and recomputed.

Sorting once is not enough either: the next `addNum` can invalidate the sorted order. The data structure has to absorb insertions.

## Only the middle matters

After sorting, the median is either:

- the largest value in the lower half, when the count is odd;
- the average of the largest lower-half value and the smallest upper-half value, when the count is even.

That means the algorithm does not need the full sorted order. It only needs the boundary between the two halves:

```text
lower half                         upper half
[ ... smaller values ... ]  |  [ ... larger values ... ]
              largest low   |   smallest high
                    \               /
                     \             /
                      the median(s)
```

A **max-heap** exposes the largest value of the lower half at its root. A **min-heap** exposes the smallest value of the upper half at its root. Those are exactly the two values the median needs.

This is the central design observation: the stream is unsorted, but the median is a boundary between two halves, and heaps maintain boundaries efficiently.

## The invariant

Call the max-heap `left` and the min-heap `right`.

Two conditions must hold after every `addNum`:

1. **Ordering:** every value in `left` is less than or equal to every value in `right`. Equivalently, `-left[0] <= right[0]`.
2. **Size:** `len(left) == len(right)` or `len(left) == len(right) + 1`.

`left` is allowed to be one element larger. That extra element is the median when the total count is odd. `right` is never allowed to be larger than `left`.

The size condition keeps the median at the roots. The ordering condition keeps the two halves from crossing. Both are necessary. Maintaining only the sizes can leave a value from the upper half sitting at the top of the lower half.

## Python only has a min-heap

Python's `heapq` is a min-heap. To simulate a max-heap, negate every value on the way in:

```text
logical value:    6     12
stored value:    -6    -12
heap root:       -12  -> logical 12
```

So `left` is stored with negated numbers, and every value taken out of `left` must be negated again:

```python
heapq.heappush(left, -num)      # push into the max-heap
largest = -left[0]              # peek at the largest value
largest = -heapq.heappop(left)  # remove the largest value
```

The right heap is an ordinary min-heap, so it needs no sign changes.

## Insertion: push left, move the maximum right, then fix the size

The insertion routine uses one path instead of comparing the new value against both roots:

```python
heapq.heappush(self.left, -num)

moved = -heapq.heappop(self.left)
heapq.heappush(self.right, moved)

if len(self.left) < len(self.right):
    moved_back = heapq.heappop(self.right)
    heapq.heappush(self.left, -moved_back)
```

Each step has a job:

1. **Push into `left`.** The new value starts in the lower half.
2. **Move the largest value from `left` to `right`.** This is the ordering correction. The new value might belong in the upper half, and the largest value in the lower half is the only value that can violate the boundary.
3. **If `right` became larger, move its minimum back to `left`.** This restores the size condition.

The second step is not only about size. It is what guarantees that no value in `left` is greater than a value in `right`.

### Why the maximum must move even when the sizes look fine

Suppose the heaps currently contain:

```text
left:  [6]       (max-heap, root 6)
right: [11]      (min-heap, root 11)
```

The sizes are equal, and the ordering is correct: `6 <= 11`.

Now add `12`:

```text
push 12 into left:        left [6, 12], right [11]
move max 12 to right:     left [6],     right [11, 12]
right is larger:          move min 11 back
final:                    left [6, 11], right [12]
median:                   11
```

After the push, the sizes are unbalanced, but even if they were not, `12` would be wrong at the top of `left`: it belongs after `11`. Moving the maximum across the boundary fixes both the ordering and the eventual size.

### Why an `if` is enough instead of a `while`

Before `addNum`, the size invariant holds. One insertion increases the total by one. After pushing into `left` and moving one value to `right`, the only possible imbalance is:

```text
len(right) == len(left) + 1
```

One move from `right` back to `left` restores the state. The imbalance cannot be two or more because only one element was added and only one element was moved. A `while` loop is not wrong, but it is unnecessary and suggests a bound that does not exist.

## Trace: adding 1, 2, 3

The heaps below are written with their logical values, not the negated storage.

```text
add 1
  push left              left [1], right []
  move max 1 to right    left [], right [1]
  right is larger        move min 1 back
  final                  left [1], right []
  median                 1

add 2
  push left              left [1, 2], right []
  move max 2 to right    left [1], right [2]
  sizes equal            no move back
  median                 (1 + 2) / 2 = 1.5

add 3
  push left              left [1, 3], right [2]
  move max 3 to right    left [1], right [2, 3]
  right is larger        move min 2 back
  final                  left [1, 2], right [3]
  median                 2
```

The final sorted stream is `[1, 2, 3]`, so the median is `2`. The roots hold `2` on the left and `3` on the right; the odd count means the left root is the answer.

## Finding the median

Once the invariant holds, the query is constant time:

```python
if len(self.left) == len(self.right):
    return (-self.left[0] + self.right[0]) / 2
return -self.left[0]
```

There is no need to check `len(self.left) < len(self.right)`. The insertion routine maintains the invariant, so that case cannot occur. If it did, the median logic would be reading the wrong heap.

For the even case, use `/`, not `//`. The median of `1` and `2` is `1.5`, not `1`.

## The code

```python
import heapq


class MedianFinder:
    def __init__(self):
        self.left = []   # max-heap of the lower half, stored negated
        self.right = []  # min-heap of the upper half

    def addNum(self, num: int) -> None:
        heapq.heappush(self.left, -num)

        moved = -heapq.heappop(self.left)
        heapq.heappush(self.right, moved)

        if len(self.left) < len(self.right):
            moved_back = heapq.heappop(self.right)
            heapq.heappush(self.left, -moved_back)

    def findMedian(self) -> float:
        if not self.left:
            raise ValueError("findMedian() called before addNum()")

        if len(self.left) == len(self.right):
            return (-self.left[0] + self.right[0]) / 2

        return -self.left[0]
```

The empty guard is defensive. LeetCode guarantees that `findMedian` is called only after at least one `addNum`, so it never runs in the judge. Returning `0` would be misleading because `0` is a real value that a stream can contain; raising an error makes the invalid call explicit.

## Cost

Let `n` be the number of values added so far.

- `addNum` performs three heap operations, plus two more when the right heap overshoots. Each heap operation is `O(log n)`, so `addNum` is `O(log n)`.
- `findMedian` reads at most two roots, so it is `O(1)`.
- The two heaps together hold `n` values, so the space is `O(n)`.

Each heap holds about `n / 2` values. Its height is `log(n / 2) = log n - 1`, which is still `O(log n)`; the constant difference does not change the bound.

## Other designs

A sorted list with `bisect.insort` keeps the data ordered and answers the median in `O(1)`, but insertion shifts elements and costs `O(n)`. It is a reasonable choice for small streams because it is simple and has good constants.

A balanced binary search tree or an order-statistics tree supports insertion, deletion, and rank queries in `O(log n)`, but Python's standard library does not provide one. The two-heap design gets the middle values without implementing a full tree.

The two-heap design is the useful middle ground: `O(log n)` insertion, `O(1)` query, and only the standard library.

## Edge cases

- **Empty stream:** LeetCode does not call `findMedian` before `addNum`. A defensive guard should raise or return an explicit “no median” value, not `0`.
- **One value:** `left` holds it, `right` is empty, and the median is `left[0]` after removing the negation.
- **Two values:** the heaps have one value each, so the median is their average.
- **Duplicates:** heaps do not deduplicate. Equal values are fine; the ordering condition allows equality on both sides.
- **Negative values:** negation still works. The sign is restored on the way out.
- **All equal values:** every comparison is equal, so the heaps can split the copies arbitrarily; the root values still give the correct median.
- **Repeated `findMedian` calls:** the query does not mutate either heap, so it can be called as often as needed.

## Mistakes

**Reading the top of a heap with `heap[-1]`.** A heap is not a stack. The root is `heap[0]`; `heap[-1]` is the last slot of the underlying list, not the minimum or maximum. The `-1` habit comes from `stack[-1]`, where the top really is the last element.

**Forgetting the minus sign on the max-heap.** `left[0]` stores the negated value. Peeking with `left[0]` and returning it gives the wrong sign; use `-left[0]`. The same applies when popping from `left` to move a value to `right`.

**Using integer division for the even case.** `//` truncates the decimal part. The median of `1` and `2` is `1.5`, so the average must use `/`.

**Using a `while` loop for the rebalance.** One insertion changes the count by one, so one correction is enough. The loop is not automatically wrong, but it hides the size bound and is unnecessary here.

**Balancing the sizes without preserving the ordering.** If you only move a value from one heap to the other to make the sizes equal, you can leave a larger value in `left` than in `right`. The push-left/move-max sequence is what keeps the boundary correct.

**Reversing the heap roles.** The lower half needs a max-heap so its root is the largest lower value. The upper half needs a min-heap so its root is the smallest upper value. Swapping them puts the wrong values at the boundary.

**Treating the middle input index as the median.** The stream is unsorted. The middle position has no meaning until the values are ordered, and sorting on every query is the cost the two-heap design is avoiding.

## To remember

Keep the lower half in a max-heap and the upper half in a min-heap. Maintain two things: every value in `left` is less than or equal to every value in `right`, and `left` is either the same size as `right` or exactly one larger. Insert by pushing into `left`, moving its maximum to `right`, and moving the minimum back only if `right` overshoots. The median is at the roots: one value for an odd count, the average of both roots for an even count. Insertion is `O(log n)`, the query is `O(1)`, and the space is `O(n)`.
