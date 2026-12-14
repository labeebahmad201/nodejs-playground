# Container With Most Water: Two Pointers with Greedy Elimination

*The area is `width × height`, and the height is limited by the shorter wall. The maximum possible width is at the two ends, so start there. After recording the current area, discard the shorter wall: every pair that uses it with a closer partner has less width and no more height, so it can never beat the current area. Move the taller wall only when the other side is shorter; ties can move either way.*

Part of the [`leetcode/`](../) section. The pointer movement is an application of [Greedy Elimination](../techniques/greedy-elimination.md), implemented with [Two Pointers from Both Ends](../techniques/two-pointers-from-both-ends.md).

## The problem

> You are given an integer array `height` of length `n`. There are `n` vertical lines drawn such that the two endpoints of the `i`th line are `(i, 0)` and `(i, height[i])`.
>
> Find two lines that together with the x-axis form a container that holds the most water. Return the maximum amount of water the container can store.
>
> You may not slant the container.

```text
Example 1
Input:  height = [1, 8, 6, 2, 5, 4, 8, 3, 7]
Output: 49
Explanation: The two lines at indices 1 and 8 have width 7 and the shorter height is 7, so the area is 7 * 7 = 49.
```

```text
Example 2
Input:  height = [1, 1]
Output: 1
```

The constraints are `n == height.length`, `2 <= n <= 10^5`, and `0 <= height[i] <= 10^4`.

Problem link: [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) (LeetCode 11).

## The formula

For two lines at indices `left` and `right` with `left < right`:

```text
width = right - left
height = min(height[left], height[right])
area = width * height
```

The shorter line is the bottleneck. A taller line on one side cannot raise the water level past the shorter line on the other side.

### Why the width is `right - left`, not `right - left + 1`

The array indices are **positions of lines**, not cells in a window.

```text
index:  0   1   2   3   4
line:   |   |   |   |   |
```

The distance between the line at index `0` and the line at index `4` is `4`, not `5`. The line at index `0` is at position `0`; the line at index `4` is at position `4`.

If both pointers point at the same line, `right - left = 0`. That is correct: one line cannot form a container with itself. The formula `right - left + 1` would give width `1`, which is off by one.

## Brute force: check every pair

The direct solution tries every pair of lines:

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        maximum = 0

        for left in range(len(height)):
            for right in range(left + 1, len(height)):
                area = (right - left) * min(height[left], height[right])
                maximum = max(maximum, area)

        return maximum
```

This is correct, but it is `O(n^2)`. With `n = 10^5`, there can be roughly five billion pairs, which is too slow. It also does a lot of repeated work: for each `left`, it tests every possible `right` even though many of those pairs are dominated by the widest pair.

The two-pointer version avoids considering all pairs by eliminating a line that can never be part of a better answer.

## The two-pointer idea

Start with the widest possible container:

```text
left = 0
right = len(height) - 1
```

This gives the maximum width any pair can have. Record its area. Then one pointer has to move inward, so the width will decrease by `1` or more. Which pointer should move?

The shorter wall is the limiting height. If it stays, moving the other pointer inward only makes the width smaller while the shorter wall still caps the height. So the shorter wall is the one to discard.

```text
if height[left] <= height[right]:
    left += 1       # discard the shorter/equal left wall
else:
    right -= 1      # discard the shorter right wall
```

The larger wall stays because it might pair with a better interior wall later.

This is **[greedy elimination](../techniques/greedy-elimination.md)**: make a local decision that discards a candidate which cannot improve the answer. It is not a guess about which wall "seems" better; the inequality below is what makes the greedy move safe.

## Why discarding the shorter wall is safe

Suppose `height[left] <= height[right]`. The current area is:

```text
current = (right - left) * height[left]
```

Consider any pair that uses `left` with a closer partner `j` where `left < j < right`:

- The width is `j - left`, which is strictly smaller than `right - left`.
- The height is `min(height[left], height[j])`, which is at most `height[left]`, because `height[left]` is already the shorter wall (or equal).

So:

```text
area(left, j) <= (j - left) * height[left]
              <= (right - left) * height[left]
              =  current
```

The middle inequality is strict when `height[left] > 0` and equal when `height[left] == 0`; either way, no closer partner of `left` can be larger than the current `(left, right)` area. Since `left` cannot be part of a better answer, it can be discarded. The same argument applies symmetrically when `height[right] < height[left]`.

This is why moving the **shorter** wall is safe, and why moving the **taller** wall is not. Example:

```text
height = [2, 3, 10, 10]
```

At `left = 0` (height `2`) and `right = 3` (height `10`), the area is `3 * 2 = 6`. The left wall is shorter, so the safe move is to discard it. The taller right wall at index `3` is still needed: it can pair with the `10` at index `2` for area `1 * 10 = 10`. If the taller right wall were discarded instead, that better pair would be lost.

## What about equal heights?

Suppose:

```text
height[left] == height[right]
```

Both walls are the same height, so both are bottlenecks. For any closer partner of `left`, the width is smaller and the height is at most `height[left]`. For any closer partner of `right`, the width is smaller and the height is at most `height[right]`.

Therefore either endpoint can be discarded safely:

```python
if height[left] <= height[right]:
    left += 1
else:
    right -= 1
```

The `<=` moves the left pointer when the heights are equal. Using `<` instead would move the right pointer on a tie. Both are correct. The tie choice changes which equal endpoint remains, not the maximum area.

For `height = [2, 1, 3, 1, 2]`:

```text
left = 0, right = 4: width 4, min height 2, area 8
```

Moving left gives the interval `[1, 3, 1, 2]`. Moving right gives `[2, 1, 3, 1]`. In both cases, the best area inside the remaining interval is `4`, so the overall maximum stays `8`. The placement of the equal wall that stays does not change the maximum.

## Trace of Example 1

`height = [1, 8, 6, 2, 5, 4, 8, 3, 7]`

| `left` | `right` | Width | Min height | Area | `maximum` | Move |
| ---: | ---: | ---: | ---: | ---: | ---: | --- |
| 0 | 8 | 8 | 1 | 8 | 8 | left |
| 1 | 8 | 7 | 7 | 49 | 49 | right |
| 1 | 7 | 6 | 3 | 18 | 49 | right |
| 1 | 6 | 5 | 8 | 40 | 49 | left |
| 2 | 6 | 4 | 6 | 24 | 49 | left |
| 3 | 6 | 3 | 2 | 6 | 49 | left |
| 4 | 6 | 2 | 5 | 10 | 49 | left |
| 5 | 6 | 1 | 4 | 4 | 49 | left |
| 6 | 6 | — | — | — | 49 | stop |

The answer is `49`, from the lines at indices `1` and `8`.

## The code

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        maximum = 0

        left = 0
        right = len(height) - 1

        while left < right:
            area = (right - left) * min(height[left], height[right])
            maximum = max(maximum, area)

            # Discard the shorter wall. The taller wall may still
            # pair with a better interior wall later.
            if height[left] <= height[right]:
                left += 1
            else:
                right -= 1

        return maximum
```

`maximum = 0` is a safe sentinel because heights are non-negative, so every area is at least `0`. If every height is `0`, the answer is `0`.

The loop condition is `left < right`, not `left <= right`. When `left == right`, the width is `0`, so there is no container to measure. The `<=` version would compute an extra area of `0`, which is harmless but unnecessary.

## Cost

- Time: `O(n)`. Each iteration moves one pointer inward, and the pointers can move at most `n - 1` times before they meet.
- Space: `O(1)`. Only `left`, `right`, `maximum`, and `area` are stored.
- Brute force comparison: `O(n^2)` time and `O(1)` space.

## Edge cases

- **`n == 2`.** One iteration checks the only pair.
- **All heights equal.** The area is widest at the two ends, so the first iteration wins; the pointers can move either way on every tie.
- **All heights zero.** Every area is `0`; returns `0`.
- **A zero-height wall.** `min` makes the area `0`; the pointer on that side moves.
- **Increasing or decreasing heights.** The shorter side is always the lower end; the algorithm still scans inward and keeps the maximum.
- **Very tall interior wall with short ends.** The ends are discarded only after their side is the shorter one; the taller interior wall remains available for later pairs.

## Mistakes worth naming

**Moving the taller wall.** The shorter wall is the bottleneck. Discarding the taller wall can lose a pair with a tall interior line. In `[2, 3, 10, 10]`, discarding the right `10` instead of the left `2` loses the optimal `10 * 10` pair. See [moving the taller wall inward](../common-mistakes.md#moving-the-taller-wall-inward).

**Using `right - left + 1` for the width.** The indices are line positions, not cell counts. The distance from index `0` to index `4` is `4`, and the same index gives width `0`. See [using the wrong width formula for container area](../common-mistakes.md#using-the-wrong-width-formula-for-container-area).

**Stalling or adding special handling when the heights are equal.** Both equal walls are bottlenecks; either pointer can move. `<=` picks the left pointer, `<` would pick the right. No special tie branch is needed. See [stalling when the two container walls are equal](../common-mistakes.md#stalling-when-the-two-container-walls-are-equal).

**Moving a pointer before recording the area.** The widest pair is the first pair checked. If you move first and then compute, you can skip the initial container or compare after the width has already shrunk. Compute, update `maximum`, then move. See [moving a pointer before recording the area](../common-mistakes.md#moving-a-pointer-before-recording-the-area).

**Returning the last computed area instead of the maximum.** The final iteration is the narrowest container, not necessarily the best one. Keep the running maximum.

**Using brute force for the constraints.** Every pair is `O(n^2)`, which is too slow for `n = 10^5`. The two-pointer elimination is what reduces it to `O(n)`.

**Forgetting that the height is the minimum.** Using `max(height[left], height[right])` or the taller wall as the water level overstates the area. The shorter wall caps the container.

## To remember

The container area is `(right - left) * min(height[left], height[right])`. Start at the two ends for maximum width. Record the area, then discard the shorter wall: any pair using that shorter wall with a closer partner has less width and no more height, so it cannot improve the answer. On equal heights either pointer may move. Each iteration removes one line, so the scan is `O(n)` time and `O(1)` space.
