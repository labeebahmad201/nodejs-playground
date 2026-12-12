# Course Schedule II: Kahn's Algorithm Builds the Order

*The next course you can take is exactly a course with no unresolved prerequisites. Count each course's indegree, queue every zero-indegree course, and process them. Finishing a course unlocks its dependents. If the queue empties before every course is processed, the remaining courses form a cycle.*

Part of the [`leetcode/`](../) section.

## The problem

> There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a_i, b_i]` indicates that you must take course `b_i` first if you want to take course `a_i`.
>
> Return the ordering of courses you should take to finish all courses. If there are many valid answers, return any of them. If it is impossible to finish all courses, return an empty array.

```text
Example 1
Input: numCourses = 2, prerequisites = [[1, 0]]
Output: [0, 1]
Explanation: Course 1 needs course 0 first.
```

```text
Example 2
Input: numCourses = 4, prerequisites = [[1, 0], [2, 0], [3, 1], [3, 2]]
Output: [0, 2, 1, 3]
Explanation: Another valid order is [0, 1, 2, 3].
```

```text
Example 3
Input: numCourses = 1, prerequisites = []
Output: [0]
```

The constraints are `1 <= numCourses <= 2000`, `0 <= prerequisites.length <= numCourses * (numCourses - 1)`, and `prerequisites[i].length == 2`.

Problem link: [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) (LeetCode 210).

## The dependency graph

For a pair `[course, prerequisite]`, the dependency is:

```text
course depends on prerequisite
```

Kahn's algorithm builds the graph in the direction that describes what a finished course **unlocks**:

```text
prerequisite -> dependent course
```

If `0` is a prerequisite for `1`, the edge is `0 -> 1`. Once `0` is taken, `1` may become available.

Each course also has an **indegree**: the number of prerequisites that are still unresolved. A course can be taken exactly when its indegree is `0`.

```text
indegree[0] = 0   no prerequisites
indegree[1] = 1   waiting on 0
```

The difference from the yes/no version of the problem is the output. Course Schedule (LeetCode 207) only asks whether an order exists. This problem asks for the order itself. Kahn's algorithm is a natural fit because it builds that order as courses become ready.

## The queue contains courses that are ready now

The algorithm is a readiness simulation:

1. Compute every course's indegree.
2. Put every course with indegree `0` into a queue. These can be taken immediately.
3. Pop a course, append it to the answer, and treat it as finished.
4. For every course that depends on it, decrement that course's indegree.
5. If a dependent's indegree reaches `0`, all of its prerequisites are now finished. Enqueue it.
6. Repeat until the queue is empty.

The cardinal rule is: **enqueue a course only when its indegree is `0`.** The queue is not a list of everything not yet taken; it is a list of courses whose dependencies are already satisfied.

## Example 1: a single dependency

```text
0 -> 1
indegree: 0: 0, 1: 1
queue: [0]
```

```text
pop 0
order: [0]
unlock 1: indegree[1] = 1 -> 0
queue: [1]

pop 1
order: [0, 1]
queue: []
```

Every course is processed. The answer is `[0, 1]`.

## Example 2: two prerequisites for one course

```text
0 -> 1 -> 3
0 -> 2 -> 3
```

The indegrees are:

```text
0: 0
1: 1  (waiting on 0)
2: 1  (waiting on 0)
3: 2  (waiting on 1 and 2)
```

The initial queue is `[0]`. Processing `0` unlocks both `1` and `2`:

```text
queue after 0: [1, 2]
```

Now there is a choice. Both `1` and `2` are valid next courses. Suppose the queue pops `1` first:

```text
pop 1
order: [0, 1]
unlock 3: indegree[3] = 2 -> 1
queue: [2]

pop 2
order: [0, 1, 2]
unlock 3: indegree[3] = 1 -> 0
queue: [3]

pop 3
order: [0, 1, 2, 3]
```

If the queue pops `2` first, the order is `[0, 2, 1, 3]`. Both are valid because both satisfy every dependency. The problem accepts any valid order.

## Example 3: no prerequisites

```text
numCourses = 1, prerequisites = []
indegree: [0]
queue: [0]
order: [0]
```

A course with no prerequisites starts ready. It does not need to appear in `prerequisites`; the indegree initialization covers it.

## A cycle leaves the queue empty

Consider:

```text
0 -> 1
^    |
|____|
```

Course `0` needs `1`, and course `1` needs `0`.

```text
indegree: 0: 1, 1: 1
queue: []
```

Neither course has indegree `0`, so the queue starts empty. The answer would be `[]`, and the processed count is `0`, not `2`.

The same thing happens if a cycle is hiding next to a valid course:

```text
0 <-> 1
2 isolated
```

```text
indegree: 0: 1, 1: 1, 2: 0
queue: [2]
```

Processing `2` gives `order = [2]`, but the queue is then empty with the cycle still unresolved. The processed count is `1`, not `3`, so the correct answer is `[]`, not the partial order `[2]`.

This is why the final check compares `len(order)` with `numCourses`. Queue emptiness alone is not enough: the queue can process the acyclic part and stop before the cycle.

## Why a cycle never reaches indegree zero

In a directed cycle, every course has at least one incoming edge from the previous course in the cycle. None of those prerequisites can be finished, because each one is also waiting on the cycle. So no course in the cycle ever loses its last incoming edge, and none is ever enqueued.

A course that merely depends on a cycle is also stuck: its prerequisite never finishes, so its indegree never reaches `0`. The leftover set therefore contains the cycle and everything blocked by it. If any course is left over, the order cannot include all courses.

## The code

```python
from collections import defaultdict, deque


class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        prereqToDependent = defaultdict(list)
        indegree = [0] * numCourses

        for dependentCourse, prereq in prerequisites:
            prereqToDependent[prereq].append(dependentCourse)
            indegree[dependentCourse] += 1

        queue = deque(
            course for course in range(numCourses) if indegree[course] == 0
        )

        order = []

        while queue:
            course = queue.popleft()
            order.append(course)

            for dependentCourse in prereqToDependent[course]:
                indegree[dependentCourse] -= 1
                if indegree[dependentCourse] == 0:
                    queue.append(dependentCourse)

        if len(order) != numCourses:
            return []

        return order
```

The indegree array is initialized for every course, including courses that never appear in `prerequisites`. That is what makes isolated courses part of the order. A `defaultdict(int)` works only if every course is explicitly inserted with `0` first; a dense array is simpler here because the labels are exactly `0` through `numCourses - 1`.

The graph uses `prerequisite -> dependent` because processing a prerequisite is what unlocks its dependents. When a course is popped, every outgoing edge represents a dependency that has just been satisfied.

## Cost

Let `V = numCourses` and `E = len(prerequisites)`.

- Building the graph and indegrees costs `O(E)`.
- Every course enters the queue at most once and is processed once: `O(V)`.
- Every prerequisite edge is scanned once: `O(E)`.
- The graph uses `O(V + E)` space, the indegree array uses `O(V)`, and the queue and order use `O(V)`.

Total time is `O(V + E)`, and extra space is `O(V + E)`.

## Kahn's algorithm versus DFS

DFS can also produce a topological order: run a postorder DFS and reverse the result. It needs the path-local `visiting` set from Course Schedule (LeetCode 207) to detect cycles.

Kahn's algorithm is often more direct when the problem asks for the order:

- It builds the answer in the order courses become available.
- It is iterative, so it avoids Python's recursion-depth limit on a long chain.
- Cycle detection is built into the processed count: a cycle leaves nodes with no zero indegree.

The tradeoff is that Kahn's algorithm needs the graph in the `prerequisite -> dependent` direction and an indegree array. DFS needs a `visiting` set and a reversal of the postorder. Both are `O(V + E)`.

## Mistakes worth naming

**Initializing indegrees only for courses that appear in `prerequisites`.** Courses with no prerequisites can be missing from the initial queue, so they never appear in the order. That looks like a cycle even when there is none. See the [common mistakes key](../common-mistakes.md#initializing-indegrees-only-for-courses-that-appear-in-prerequisites).

**Returning the partial order when the queue empties.** A cycle can leave a non-empty prefix of valid courses. The queue stopping does not prove success; compare `len(order)` with `numCourses` and return `[]` on a mismatch. See [returning a partial topological order when a cycle remains](../common-mistakes.md#returning-a-partial-topological-order-when-a-cycle-remains).

**Enqueueing a dependent before its indegree reaches zero.** A course is ready only when all of its prerequisites are finished. Decrement the indegree, check for `0`, and enqueue only then.

**Building the graph in one direction and decrementing in the other.** If the adjacency list is `prerequisite -> dependent`, process a prerequisite and decrement its dependents. If it is `dependent -> prerequisite`, the decrement logic has to change accordingly. Pick one direction and stay consistent.

**Confusing indegree with outdegree.** Indegree counts unresolved prerequisites coming **into** a course. Outdegree counts the courses that this course unlocks. The queue is seeded from indegree `0`, not outdegree `0`.

**Forgetting isolated courses.** A course that never appears in `prerequisites` still belongs in the answer. Initializing `indegree` for all `numCourses` labels handles it.

**Assuming the order is unique.** Many topological orders can be valid. The queue's FIFO order picks one; any order that respects every edge is accepted.

**Using DFS without path-local cycle detection.** A global visited set produces false positives on shared prerequisites. If you choose DFS instead of Kahn, keep the `visiting` set local to the current path and remove nodes on backtrack.

## To remember

Build `prerequisite -> dependent` edges and count each course's indegree. Queue every course with indegree `0`, then repeatedly pop a ready course, append it to the order, and decrement its dependents. Enqueue a dependent only when its indegree reaches `0`. If every course is processed, the order is valid. If some are left, they are in or blocked by a cycle, so return `[]`. The cost is `O(V + E)` time and `O(V + E)` space.
