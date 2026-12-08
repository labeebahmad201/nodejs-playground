# Anchor and Skip: Scan One Group at a Time

*Some scans partition an array into groups defined relative to one element. Instead of carrying a running boundary through every index, park on the group's anchor, scan over every element that belongs to it, then jump to the first element that does not. The outer loop runs once per group; the inner loop consumes the group.*

Part of the [`techniques/`](./) section. The worked problem is [`19-car-fleet`](../19-car-fleet/), where each group is a fleet of cars that arrive together.

## The shape

The backward version is:

```python
i = n - 1

while i >= 0:
    anchor = a[i]
    # Use the group headed by `a[i]`.

    j = i - 1
    while j >= 0 and belongs(a[j], anchor):
        j -= 1

    # `j` is now the first index outside the group.
    i = j
```

The forward version is the mirror image:

```python
i = 0

while i < n:
    anchor = a[i]

    j = i + 1
    while j < n and belongs(a[j], anchor):
        j += 1

    i = j
```

The important part is not the direction. It is the two-level shape:

- The **outer loop** selects an anchor and runs once per group.
- The **inner loop** advances over the members of that anchor's group.
- When the inner loop stops, `j` is the first element that does not belong.
- `i = j` starts the next group at that element.

The anchor stays fixed for the whole inner scan. That is what makes the group well defined: every member is compared with the same group head, not with the element immediately before it.

## What `j` means after the inner loop

In the backward version, the inner loop decrements `j` while the current element belongs to the anchor's group. There are two ways it can stop:

```text
j >= 0   -> a[j] is the first element outside the group
j == -1  -> the group reached the start of the array
```

Setting `i = j` is the correct handoff:

- If `j >= 0`, the next group starts exactly at that non-member.
- If `j == -1`, the outer loop ends.

Setting `i = j - 1` would skip the first non-member, because it would move past the element that should become the next anchor. Setting `i = i - 1` would re-enter the group that was just consumed.

## Why it is still linear

The inner loop only moves `j` in one direction. Once it passes an index, that index is never inspected again. The outer loop jumps directly to the next unvisited anchor. With `n` elements:

- Every index is visited at most once by the inner scan.
- The outer loop runs once per group, and there are at most `n` groups.
- The total work is `O(n)`.

There is no extra array and no recursion. The only extra state is the anchor and the two indexes.

If the input has to be sorted first, the sort dominates and the total is `O(n log n)`. In Car Fleet, sorting by position is what makes "ahead" and "behind" meaningful.

## Car Fleet

The canonical example is [Car Fleet](../19-car-fleet/). After sorting cars by position from back to front, each car is reduced to its solo arrival time:

```text
position:   0     3     5     8    10
time:      12h    3h    7h    1h    1h
```

Scan from the right. The anchor is the front car of the current fleet. Every car behind it whose arrival time is less than or equal to the anchor's time catches that fleet and joins it.

```text
anchor at 10 (1h)   fleet 1
  j = 8 (1h)        1h <= 1h, join
  j = 5 (7h)        7h > 1h, stop
  i = 5

anchor at 5 (7h)    fleet 2
  j = 3 (3h)        3h <= 7h, join
  j = 0 (12h)       12h > 7h, stop
  i = 0

anchor at 0 (12h)   fleet 3
  j = -1            reached the start
  i = -1            done
```

The answer is three fleets.

The condition is `time[j] <= anchor_time`, not `time[j] < anchor_time`. Equal times arrive together, so they belong to the same fleet. The condition is also based on the anchor, not on the previous car. A chain of "less than the car immediately ahead" comparisons would not identify the fleet head correctly.

## Anchor-and-skip versus one running state

The same Car Fleet scan can be written with one loop and one running maximum:

```python
fleet_time = -1.0
fleets = 0

for time in reversed(times):
    if time > fleet_time:
        fleets += 1
        fleet_time = time
```

Both versions are `O(n)` after sorting. The difference is how the group is represented:

- The **single loop** turns the group into a running maximum. A new group starts whenever the current value exceeds the maximum seen so far. It is shorter, uses fewer variables, and is usually the version to write in an interview when the group condition reduces to a scalar.
- **Anchor and skip** keeps the group explicit. The outer loop is one group, the inner loop is that group's members, and the index after the inner loop is the next anchor. It is clearer when the condition is naturally phrased as "does this element belong to the element at `i`?" or when you need the group boundaries, the group size, or another action per group.

Anchor and skip is not asymptotically better. It is a way to make the grouping visible in the control flow. Reach for it when the grouping is the part you need to reason about, not merely a count you can collapse into a running maximum.

## Common mistakes

**Leaving out the inner bound.** The condition must be `j >= 0 and belongs(...)` in the backward version. If the call comes first, `a[-1]` reads the end of the array and the scan can loop or compare against the wrong element. See [the right-bound mistake](../common-mistakes.md#forgetting-the-right-bound-check-when-decrementing-right).

**Updating the anchor inside the inner loop.** The anchor must stay fixed for the whole group. If it changes, the membership test changes halfway through and the group is no longer well defined.

**Using `i = j - 1` instead of `i = j`.** After the inner loop, `j` is the first element outside the group, so it is already the next anchor. Subtracting one skips it.

**Counting every member as a group.** The fleet or group count belongs in the outer loop, which runs once per anchor. Incrementing inside the inner loop counts elements, not groups.

**Comparing against the previous element instead of the anchor.** A chain of pairwise comparisons can produce a different partition from the one defined by the group head. In Car Fleet the fleet's time is the head car's time, so that is the value the membership test must use.

**Forgetting to establish the order first.** Anchor and skip assumes the array is already in the order that makes "ahead" or "behind" meaningful. In Car Fleet, sorting by position comes before the scan.

## To remember

Pick the group's anchor, scan over its members, then jump to the first element that does not belong. The outer loop runs once per group; the inner loop consumes the group. The post-loop `j` is the next anchor, not an index to adjust. The pattern is `O(n)` after any required sort, and its value is explicit grouping rather than a faster asymptotic bound.
