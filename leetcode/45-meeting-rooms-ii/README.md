# Meeting Rooms II: Sweep the Timeline, Free the Room First

*The answer is the peak number of meetings active at the same time. Once the intervals are plotted, the simulation becomes a walk through the endpoints in increasing order: at each step, take the next minimum endpoint. A start adds a room; an end frees one. When an end and a start share a time, process the end first: the room is free at that endpoint, so the next meeting can reuse it.*

Part of the [`leetcode/`](../) section.

## The problem

> Given an array of meeting time interval objects consisting of start and end times `[(start_1, end_1), (start_2, end_2), ...]` where `start_i < end_i`, find the minimum number of rooms required to schedule all meetings without any conflicts.
>
> Note: `(0, 8), (8, 10)` is **not** considered a conflict at `8`.

```text
Example 1
Input: intervals = [(0, 40), (5, 10), (15, 20)]
Output: 2

room 1: (0, 40)
room 2: (5, 10), (15, 20)
```

```text
Example 2
Input: intervals = [(4, 9)]
Output: 1
```

The constraints are `0 <= intervals.length <= 100,000` and `0 <= start_i < end_i <= 1,000,000`.

Problem link: [Meeting Rooms II](https://neetcode.io/problems/meeting-schedule-ii) (NeetCode calls it Meeting Schedule II; LeetCode 253).

## First instinct: the array hides the overlap

Reading the intervals one at a time makes the problem look sequential. The first meeting is `(0, 40)`, then `(5, 10)`, then `(15, 20)`. It is tempting to assign a room to the first meeting, then ask whether the second can reuse it, then the third.

The question is not how many intervals there are, and it is not the final room count after everything has ended. It is how many meetings are happening **at the same time**. Two meetings can overlap even if they are far apart in the input list.

The clearest way to see that is to draw the intervals on a number line.

## Plotting Example 1

```text
time       0     5     10    15    20          40
           │     │     │     │     │           │
(0, 40)    [===================================)
(5, 10)          [=====)
(15, 20)                     [=====)

active     1     2     1     2     1           0
```

The first meeting is active from `0` to `40`. The second starts while it is still running, so the room count rises from `1` to `2`. The second ends at `10`, freeing a room. The third starts at `15` and uses that freed room, so the count rises to `2` again. The third ends at `20`, and the first ends at `40`.

The busiest moments have two meetings active, so two rooms are necessary. One room would be enough at every other moment, but the schedule has to survive the busiest moment.

The same information as an event trace:

```text
time   event             active   peak
0      start (0, 40)       1        1
5      start (5, 10)       2        2
10     end   (5, 10)       1        2
15     start (15, 20)      2        2
20     end   (15, 20)      1        2
40     end   (0, 40)       0        2
```

The peak is `2`. That peak is the answer.

## The main observation: take the next minimum endpoint

The plot shows that the room count changes only at endpoints. Between two consecutive endpoints, no meeting starts or ends, so the count is constant. To simulate the whole day, we only need to visit the endpoints in increasing order.

At each step, the next thing that can change the count is the **minimum** endpoint that has not been processed yet:

- If the next minimum is a start, a meeting begins: `rooms += 1`.
- If the next minimum is an end, a meeting finishes: `rooms -= 1`.

That is the whole simulation. The input order is irrelevant. The meetings do not need to be matched to rooms, and an ending does not need to be paired with its own starting interval. We only need the next smallest value among all remaining starts and ends.

For Example 1, the next-minimum sequence is:

```text
remaining starts: 0, 5, 15
remaining ends:   10, 20, 40

next minimum: 0  (start)  -> rooms 1
              5  (start)  -> rooms 2
              10 (end)    -> rooms 1
              15 (start)  -> rooms 2
              20 (end)    -> rooms 1
              40 (end)    -> rooms 0
```

The maximum count in that walk is `2`.

So the observation that starts the solution is not "sort the intervals" by itself. It is: **the next event is always the next minimum endpoint.** Sorting is just how we make that minimum cheap to find. The only ambiguity is a tie between an end and a start at the same time, which is handled next.

## Why the peak is the answer

At any instant, suppose `k` meetings are active. Those `k` meetings all need different rooms, so at least `k` rooms are required. That is the lower bound.

It is also achievable. Whenever a meeting starts, give it any free room; whenever a meeting ends, mark that room free. At every instant, the number of rooms in use equals the number of active meetings, which never exceeds the peak. So the peak is enough. Therefore:

```text
minimum rooms = maximum number of simultaneously active meetings
```

That is why the problem reduces to counting the maximum overlap, not to tracking which specific room gets which meeting.

## The endpoint that decides the tie

The one ambiguity in "take the next minimum" is a tie. The statement says `(0, 8)` and `(8, 10)` do not conflict. The first meeting's room is free at exactly `8`, so the second meeting can use it immediately. The interval is effectively half-open: it includes the start and excludes the end.

That makes the equal-time case important. Consider:

```text
time       0                 10                20
           │                 │                 │
(0, 10)    [=================)
(10, 20)                     [=================)
```

If the end is processed first:

```text
active: 1  ->  0  ->  1     peak = 1
```

The room is freed at `10`, then reused immediately. One room is enough.

If the start is processed first:

```text
active: 1  ->  2  ->  1     peak = 2
```

The start is counted before the previous meeting has released its room. That is not a real conflict, but the simulation reports one. The answer becomes `2` instead of `1`.

This is the single most important ordering rule in the problem: **at the same time, an end comes before a start.**

## Two sorted streams

The main observation tells us what the implementation needs: repeatedly take the smaller of the next start and the next end. One way is to build a single list of events:

```python
events = []
for interval in intervals:
    events.append((interval.start, +1))
    events.append((interval.end, -1))
```

Then sort by time. But when two events share a time, the sort needs a second key so the `-1` end comes before the `+1` start. Getting that tie-break wrong is exactly the bug above.

Separate sorted arrays make the rule explicit and avoid the event objects:

```text
starts: [0, 5, 15]
ends:   [10, 20, 40]
```

Keep one pointer in each array. At every step, the next event is whichever value is smaller:

- If `ends[e] <= starts[s]`, the next event is an end. Free a room and advance `e`.
- Otherwise `ends[e] > starts[s]`, so the next event is a start. Take a room and advance `s`.

The `<=` is doing real work. When the values are equal, it chooses the end, which is the rule from the previous section. Using `<` would choose the start and overcount.

The pairing between a start and its own end is no longer stored, but the count does not need it. At any time:

```text
active = number of starts seen - number of ends seen
```

Every end is after its own start, so the number of ends seen cannot get ahead of the number of starts seen. The aggregate count is enough.

## The code

```python
class Solution:
    def minMeetingRooms(self, intervals: list[Interval]) -> int:
        if not intervals:
            return 0

        starts = sorted(interval.start for interval in intervals)
        ends = sorted(interval.end for interval in intervals)

        s = 0                  # next start to process
        e = 0                  # next end to process
        rooms = 0              # rooms in use at the current point
        peak = 0               # maximum rooms ever in use
        n = len(intervals)

        while s < n:
            # An end at the same time as a start frees the room
            # before the next meeting needs it.
            if e < n and ends[e] <= starts[s]:
                rooms -= 1
                e += 1
            else:
                rooms += 1
                peak = max(peak, rooms)
                s += 1

        return peak
```

`rooms` is the active count. A start increments it and records a new peak. An end decrements it. There is no need to update `peak` on an end, because freeing a room cannot create a larger maximum.

The loop processes every start. Some ends may still be unprocessed after the last start; they only decrease `rooms`, so they cannot change `peak`. The `e < n` guard is defensive. A version that drains the remaining ends is equivalent, but the extra loop is not needed for the answer.

## Pointer trace of Example 1

`starts = [0, 5, 15]`, `ends = [10, 20, 40]`.

```text
s=0, e=0: ends[0]=10 > starts[0]=0
          start -> rooms=1, peak=1

s=1, e=0: ends[0]=10 > starts[1]=5
          start -> rooms=2, peak=2

s=2, e=0: ends[0]=10 <= starts[2]=15
          end   -> rooms=1, e=1

s=2, e=1: ends[1]=20 > starts[2]=15
          start -> rooms=2, peak=2

s=3: no starts left
          stop, return peak=2
```

Notice that the algorithm does not wait for the first meeting's `40` before handling the later rooms. It only needs the next endpoint in sorted order.

## Pointer trace of the touching case

`starts = [0, 10]`, `ends = [10, 20]`.

```text
s=0, e=0: ends[0]=10 > starts[0]=0
          start -> rooms=1, peak=1

s=1, e=0: ends[0]=10 <= starts[1]=10
          end   -> rooms=0, e=1

s=1, e=1: ends[1]=20 > starts[1]=10
          start -> rooms=1, peak=1

s=2: stop, return 1
```

If the comparison were `<` instead of `<=`, the middle step would take the start branch first:

```text
s=1, e=0: ends[0]=10 < starts[1]=10 is false
          start -> rooms=2, peak=2
```

That is the one-room-too-many bug in code form.

## If you think in rooms instead of events

The same invariant has a heap implementation. Sort the intervals by start. Keep a min-heap of the end times of rooms currently in use. For each meeting:

- If the earliest end is `<=` the new start, that room is free. Pop it.
- Push the new meeting's end.
- The heap size is the number of rooms in use; track the maximum.

That version explicitly tracks which room is which, so it is useful when the problem asks for an assignment. This problem only asks for the count, so the sweep is smaller: it keeps the same `O(n log n)` time bound but does not maintain a heap.

## Cost

Let `n` be the number of intervals.

- Sorting `starts` and `ends` costs `O(n log n)` each, so `O(n log n)` total.
- The sweep visits each start and each end at most once, so `O(n)`.
- The two arrays hold `n` values each, so `O(n)` extra space.

Total time is `O(n log n)`, dominated by the sorts. Extra space is `O(n)`.

## Mistakes worth naming

**Processing a start before an end at the same time.** The room is free at the end time, so the end must win the tie. For `(0, 10)` and `(10, 20)`, the wrong order reports `2` rooms instead of `1`. See the [common mistakes key](../common-mistakes.md#processing-a-meeting-start-before-an-end-at-the-same-time).

**Sweeping in interval-input order.** The input order is not the timeline order. After plotting, the next event is the next minimum endpoint among all starts and ends. Sort both streams before sweeping; otherwise the room count changes at the wrong times.

**Returning `rooms` instead of `peak`.** By the end, the active count has fallen, often back to `0`. The answer is the maximum count seen during the sweep, not the count at the end.

**Using `<` instead of `<=`.** This is the same tie bug written as a comparison. With separate streams, `ends[e] <= starts[s]` means "the end is at least as early as the start," so it is the next event.

**Treating the end time as occupied.** A meeting that ends at `10` does not conflict with one that starts at `10`. The interval is half-open at the end. This is the problem's explicit rule, not an optional optimization.

**Sorting only one of the two arrays.** The sweep compares the next start with the next end. If either stream is unsorted, the comparison is between arbitrary values, and the simulated timeline is wrong.

**Confusing the number of meetings with the number of rooms.** Ten meetings that never overlap need one room. The answer depends on the busiest instant, not the total count.

**Forgetting the empty input.** With no intervals, no rooms are needed. Return `0` before indexing the sorted arrays.

## To remember

Put every start and every end on one timeline. A start takes a room and raises the active count; an end frees a room and lowers it. The maximum active count is the minimum number of rooms. Sort the starts and ends separately, sweep them with two pointers, and always process an end before a start at the same time. The sort costs `O(n log n)` time, the sweep costs `O(n)`, and the two arrays cost `O(n)` space.
