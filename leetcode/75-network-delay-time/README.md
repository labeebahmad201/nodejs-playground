# Network Delay Time: Dijkstra from One Source, Answer Is the Largest Finalized Distance

*The signal reaches each node along its shortest path from `k`. Those shortest-path times are what Dijkstra's algorithm finalizes in increasing order from a min-heap. The last node to receive the signal determines the answer, so after every node is visited the answer is the largest finalized time, not the smallest; if the heap empties before all `n` nodes are visited, some node is unreachable and the answer is `-1`.*

> **Which solution is mine:** [My solution: Dijkstra with a min-heap](#my-solution-dijkstra-with-a-min-heap) is the solution I wrote, with the missing imports, the unused distance map, and the pre-push visited check cleaned up.

Part of the [`leetcode/`](../) section. Dijkstra's heap-order discipline is also discussed in [Heap tuples](../techniques/heap-tuples.md). The common implementation mistakes tied to this problem are in [Returning inside the neighbor loop](../common-mistakes.md#returning-inside-the-neighbor-loop), [Pushing already-visited neighbors into the heap](../common-mistakes.md#pushing-already-visited-neighbors-into-the-heap), and [Using defaultdict without importing it](../common-mistakes.md#using-defaultdict-without-importing-it).

## The problem

> You are given a network of `n` nodes, labeled from `1` to `n`. You are also given `times`, a list of travel times as directed edges `times[i] = (u_i, v_i, w_i)`, where `u_i` is the source node, `v_i` is the target node, and `w_i` is the time it takes for a signal to travel from source to target.
>
> We will send a signal from a given node `k`. Return the minimum time it takes for all the `n` nodes to receive the signal. If it is impossible for the signal to reach all `n` nodes, return `-1`.

```text
Example 1
Input: times = [[2,1,1],[2,3,1],[3,4,1]], n = 4, k = 2
Output: 2
Explanation: The signal reaches node 1 in 1 unit and node 3 in 1 unit.
             From node 3 it reaches node 4 in 2 units total.
             All nodes have received the signal by time 2.
```

```text
Example 2
Input: times = [[1,2,1]], n = 2, k = 1
Output: 1
```

```text
Example 3
Input: times = [[1,2,1]], n = 2, k = 2
Output: -1
Explanation: The signal starts at node 2. The only edge starts at node 1,
             so node 1 can never be reached from node 2.
```

The constraints are `1 <= k <= n <= 100`, `1 <= times.length <= 6000`, `times[i].length == 3`, `1 <= u_i, v_i <= n`, `u_i != v_i`, `0 <= w_i <= 100`, and all pairs `(u_i, v_i)` are unique. The graph is directed.

Problem link: [Network Delay Time](https://leetcode.com/problems/network-delay-time/) (LeetCode 743).

## Why Dijkstra here?

The question asks for the minimum time for the signal to reach every node. That is a shortest-path problem on a weighted graph:

```text
edge u -> v with weight w:
time to reach v through u = shortest_time_to_u + w
```

Two things make the edge weights essential:

- **BFS does not fit.** BFS works when every edge costs the same. Here an edge can cost anywhere from `0` to `100`, so minimizing the number of edges does not minimize the elapsed time.
- **DFS does not fit either.** A DFS can reach a node through a long path first and either mark it too early or need to revisit it whenever a shorter path appears. The graph can also contain cycles.

The difference is easy to see with a direct expensive edge and a longer cheap path:

```text
times = [[1, 4, 10], [1, 2, 1], [2, 3, 1], [3, 4, 1]], n = 4, k = 1

1 -> 4 by one edge:      time 10
1 -> 2 -> 3 -> 4:        time 1 + 1 + 1 = 3
```

A BFS that counted edges would prefer the direct edge; the minimum-time answer uses the three-edge path. Dijkstra works because all edge weights are non-negative: it removes the smallest tentative time from a min-heap, finalizes that node, and only then relaxes its outgoing edges. When a node is popped for the first time, no later path can reach it more cheaply.

There is also the shape of the answer:

- Every node receives the signal at its own shortest distance from `k`.
- The signal spreads through all paths at the same time.
- The whole network has received the signal when the **slowest** node receives it.

So after running single-source shortest paths from `k`, the answer is:

```text
max(shortest_distance[k][v]) for every node v
```

If any node is unreachable, that maximum is undefined; that is the `-1` case.

## Build the directed adjacency list

`times` is an edge list, so first convert it into an adjacency list:

```python
from collections import defaultdict

graph = defaultdict(list)

for source, target, time in times:
    graph[source].append((time, target))
```

The edge is **directed**: `source -> target`, not both ways. `defaultdict(list)` also handles nodes that never appear as a source; they simply have an empty list.

The `(time, target)` order is deliberate. It matches the order used in the heap, `(elapsed_time, node)`, and it is the order unpacked by:

```python
for nodeTime, target in graph[node]:
```

`defaultdict` needs its own import:

```python
from collections import defaultdict
import heapq
```

## The Dijkstra state

```python
minHeap = [(0, k)]
visited = set()
longest = 0
```

- **`minHeap`** holds tentative `(time, node)` entries. The starting node `k` is reachable at time `0`, so it goes in first.
- **`visited`** is the set of nodes whose shortest distance has been finalized. It is not merely the set of nodes that have ever been seen in the heap.
- **`longest`** is the largest finalized shortest distance seen so far.

There is no `distances` map in the final code. A general Dijkstra implementation often keeps one to support decrease-key or to answer distance queries, but this problem only needs:

1. the finalized time of each node when it is popped, and
2. whether all `n` nodes have been finalized.

The heap can contain duplicate entries for a node. The first pop of a node is its shortest distance; later entries are stale and skipped by `visited`.

## My solution: Dijkstra with a min-heap

```python
from collections import defaultdict
import heapq


class Solution:
    def networkDelayTime(self, times: list[list[int]], n: int, k: int) -> int:
        graph = defaultdict(list)

        for source, target, time in times:
            graph[source].append((time, target))

        minHeap = [(0, k)]
        visited = set()
        longest = 0

        while minHeap:
            time, node = heapq.heappop(minHeap)

            if node in visited:
                continue

            visited.add(node)
            longest = max(longest, time)

            for nodeTime, target in graph[node]:
                if target in visited:
                    continue
                heapq.heappush(minHeap, (time + nodeTime, target))

        return longest if len(visited) == n else -1
```

The key lines:

- **`minHeap = [(0, k)]`** — the source is reached at time `0`; this also ensures `k` is eventually added to `visited`.
- **`time, node = heapq.heappop(minHeap)`** — always process the smallest tentative arrival time.
- **`if node in visited: continue`** — discard stale duplicate heap entries before updating `longest` or relaxing edges.
- **`visited.add(node)`** — finalize the node.
- **`longest = max(longest, time)`** — record the latest finalized shortest arrival time.
- **`if target in visited: continue`** — avoid pushing an edge into a node whose shortest distance is already finalized.
- **`heapq.heappush(minHeap, (time + nodeTime, target))`** — the neighbor's tentative time is the current finalized time plus the edge's travel time.
- **`return longest if len(visited) == n else -1`** — only report a time if every node was reached; otherwise report `-1`.

The `return` belongs **after** the `while` loop. Putting it inside the neighbor `for` loop is a classic indentation mistake and is recorded in [Returning inside the neighbor loop](../common-mistakes.md#returning-inside-the-neighbor-loop).

## Why the first pop is final

Dijkstra's invariant is:

> When a node is popped from the min-heap with the smallest tentative time, that time is its shortest distance from the source.

The intuition is the same as always choosing the nearest unknown point:

- The heap contains all candidate paths discovered so far, sorted by total time.
- The smallest candidate is at the root.
- Any undiscovered alternative to that node would have to pass through another node whose tentative time is at least as large; adding non-negative edge weights cannot make the total smaller.
- Therefore no future pop can improve the distance of a node that has already been finalized.

This is also why `visited` is a set of **finalized** nodes. A node can be discovered through several paths and pushed several times; only the first pop is final.

The graph allows zero weights (`0 <= w_i <= 100`), so the condition is **non-negative**, not strictly positive. Zero-weight edges can create equal effective times and heap ties, but they still cannot make a later path cheaper than a finalized node. A negative edge would break the argument and require a different algorithm.

## Why the answer is `longest`

Suppose the shortest distances from `k` are:

```text
node 1: 5
node 2: 0
node 3: 12
node 4: 7
```

The signal takes `5`, `0`, `12`, and `7` units to reach the four nodes. Since the signal travels along all paths at once, every node has received it only after the slowest one is reached:

```text
max(5, 0, 12, 7) = 12
```

Dijkstra pops nodes in non-decreasing shortest-distance order, so `longest` ends up equal to the last finalized distance. Keeping `max(longest, time)` is explicit and safe even if the order is being inspected while reading the code.

The starting node `k` is popped at time `0`, so it is included in `visited` and in the `n`-node count.

## Why `-1` when fewer than `n` nodes are visited

If some nodes cannot be reached from `k`, their edges never enter the heap. The heap eventually becomes empty while `len(visited) < n`.

Returning `longest` in that situation would be wrong: the time may look reasonable, but it only describes the reachable part of the network. The final check is:

```python
return longest if len(visited) == n else -1
```

Example 3 makes this concrete:

```text
times = [[1, 2, 1]], n = 2, k = 2
```

The heap starts with `(0, 2)`. Node `2` has no outgoing edges, so the heap becomes empty with only `{2}` visited. `len(visited) = 1`, which is not `2`, so the answer is `-1`.

## Trace of Example 1

```text
times = [[2,1,1], [2,3,1], [3,4,1]]
n = 4, k = 2
```

The adjacency list is:

```text
2 -> (1, 1), (1, 3)
3 -> (1, 4)
```

The run proceeds as follows:

| Pop | Visit | `longest` | Pushes from this node | Heap after |
| --- | --- | ---: | --- | --- |
| `(0, 2)` | `2` | `0` | `(1, 1)`, `(1, 3)` | `(1, 1)`, `(1, 3)` |
| `(1, 1)` | `1` | `1` | none | `(1, 3)` |
| `(1, 3)` | `3` | `1` | `(2, 4)` | `(2, 4)` |
| `(2, 4)` | `4` | `2` | none | empty |

All four nodes are visited, so the answer is `longest = 2`.

The times popped are `0, 1, 1, 2`, already in non-decreasing order. The largest of those is `2`, which is the time the slowest node receives the signal.

## Trace of Example 2

```text
times = [[1, 2, 1]]
n = 2, k = 1
```

```text
heap = [(0, 1)]
pop (0, 1): visited = {1}; push (1, 2)
pop (1, 2): visited = {1, 2}; longest = 1
heap is empty
len(visited) = 2 == n
return 1
```

## Trace of Example 3

```text
times = [[1, 2, 1]]
n = 2, k = 2
```

```text
heap = [(0, 2)]
pop (0, 2): visited = {2}; node 2 has no outgoing edges
heap is empty
len(visited) = 1 != 2
return -1
```

## Skipping visited neighbors before pushing

The submitted version pushed every neighbor of a finalized node and relied only on the pop-time check:

```python
for nodeTime, target in graph[node]:
    heapq.heappush(minHeap, (time + nodeTime, target))
```

That is correct because the pop-time check still discards visited nodes, but it can add heap entries for nodes that are already finalized. The final code checks before pushing:

```python
for nodeTime, target in graph[node]:
    if target in visited:
        continue
    heapq.heappush(minHeap, (time + nodeTime, target))
```

This is an efficiency/cleanliness improvement, not a replacement for the pop-time check. A target that is not visited yet can still be reached from two different frontier nodes before either path is popped:

```text
times = [[2,1,1], [2,3,1], [1,4,1], [3,4,1]], n = 4, k = 2
```

After node `2` is finalized, nodes `1` and `3` are both queued at time `1`. When `1` is popped, it pushes `(2, 4)`. When `3` is popped, node `4` is still not visited, so it pushes `(2, 4)` again. The first `(2, 4)` finalizes node `4`; the second copy is later discarded by:

```python
if node in visited:
    continue
```

So the pre-push check removes edges to already-finalized nodes, while the pop-time check handles duplicate tentative entries to nodes that were unvisited when they were pushed. Both guards serve different jobs. See [Pushing already-visited neighbors into the heap](../common-mistakes.md#pushing-already-visited-neighbors-into-the-heap).

## Cost

Let `V = n` and `E = len(times)`.

- Building the adjacency list takes `O(E)` time and `O(V + E)` space.
- Each node is finalized once, so there are at most `V` useful pops.
- Each edge can be pushed at most once, so there are `O(E)` pushes and at most `O(E)` stale pops.
- Each heap operation costs `O(log E)` in the worst case because the heap can hold `O(E)` entries.
- The total time is `O(V + E log E)` (commonly simplified to `O(E log E)` for this sparse graph). A distance-map Dijkstra with fewer duplicate pushes is often written `O((V + E) log V)`.
- Space is `O(V + E)` for the adjacency list, visited set, and heap.

For this problem `V <= 100` and `E <= 6000`, so the heap version is comfortably fast.

## Edge cases

- **Single node:** `n = 1`, `k = 1`, no edges needed. The source is popped at `0`, all nodes are visited, and the answer is `0`.
- **Unreachable node:** Example 3 returns `-1` because `len(visited) != n`.
- **Source has no outgoing edges:** If `n > 1`, only the source is visited, so the answer is `-1`.
- **Direct edge versus longer cheap path:** Weighted shortest paths are required; edge count alone is not enough.
- **Zero-weight edge:** Allowed by the constraints. Dijkstra still works for non-negative weights, including ties; the visited check prevents duplicate processing.
- **Cycles:** Non-negative cycles cannot lower a finalized time, and `visited` prevents reprocessing the same node indefinitely.
- **Duplicate heap entries:** The first pop is the shortest one; later entries are skipped by `visited`.
- **Starting node counting:** `k` is pushed at time `0`, so it is added to `visited` on the first pop. The comparison is `len(visited) == n`, not `n - 1`.

## Lessons and mistakes worth naming

- **Why Dijkstra:** edge weights are not uniform, so the minimum-time path is not the minimum-edge path. A min-heap processes the smallest tentative time first and finalizes each node once.
- **The answer is a maximum of shortest distances:** every node has its own shortest arrival time; the whole network is done when the slowest node is reached.
- **Checking reachability is separate from finding the maximum:** if some nodes are never visited, return `-1` instead of the partial maximum.
- **Return indentation:** `return longest if ...` must be outside both loops. Inside the neighbor `for` loop, it returns after the first neighbor of the first popped node; if that node has no neighbors, the function can return `None`. See [Returning inside the neighbor loop](../common-mistakes.md#returning-inside-the-neighbor-loop).
- **Pre-push visited check:** handy for avoiding dead heap entries, but the pop-time visited check is still required for duplicate tentative paths. See [Pushing already-visited neighbors into the heap](../common-mistakes.md#pushing-already-visited-neighbors-into-the-heap).
- **Imports:** `defaultdict` comes from `collections`, and `heapq` is separate. See [Using defaultdict without importing it](../common-mistakes.md#using-defaultdict-without-importing-it).
- **Unused state:** the original `distances = {}` was never read or written. Remove it or use it deliberately for distance relaxation; do not keep it as if it were powering the algorithm.

## To remember

Run Dijkstra from `k` with a min-heap of `(time, node)`. Pop the smallest tentative time, skip nodes already finalized, record `time` as that node's shortest arrival time, and push `(time + edge_time, neighbor)` for its edges. After the heap empties, return the largest recorded time if every node was visited; otherwise return `-1`.

The key shift from unweighted BFS is that **edge travel times are the distance**, not the number of edges. The key shift from a single shortest path is that the answer is the **slowest** of all shortest arrival times.
