# Course Schedule: Directed Cycle Detection with a Path-Local DFS

*A course is finishable only if its dependency chain does not loop back on itself. A single global visited set cannot tell a shared prerequisite from a cycle, so the DFS needs a path-local set that is cleared on backtrack. Once a course is fully explored and safe, memoize it so later paths do not repeat the work.*

Part of the [`leetcode/`](../) section.

## The problem

> There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [a_i, b_i]` indicates that you must take course `b_i` first if you want to take course `a_i`.
>
> Return `true` if you can finish all courses. Otherwise, return `false`.

```text
Example 1
Input: numCourses = 2, prerequisites = [[1, 0]]
Output: true
Explanation: You must take course 0 first. Then you can take course 1.
```

```text
Example 2
Input: numCourses = 2, prerequisites = [[1, 0], [0, 1]]
Output: false
Explanation: Course 1 needs course 0, and course 0 needs course 1. Neither can start.
```

The constraints are `1 <= numCourses <= 2000`, `0 <= prerequisites.length <= 5000`, and `prerequisites[i].length == 2`.

Problem link: [Course Schedule](https://leetcode.com/problems/course-schedule/) (LeetCode 207).

## Model the prerequisites as a directed graph

Each course is a node. A prerequisite pair `[course, prerequisite]` is a directed edge:

```text
course -> prerequisite
```

The edge means "before this course, you must finish that prerequisite." The direction is a choice, as long as it is used consistently. The submitted solution builds `course -> prerequisite`.

A cycle in this graph means every course on the cycle is waiting for the next one, so none of them can start. A graph with no directed cycle is a DAG, and a DAG has a topological order: at least one course can be taken first, then the rest follow.

For Example 1:

```text
1 -> 0
```

Course `0` has no prerequisites, so it can be finished. Then `1` can be finished. The graph has no cycle, so the answer is `true`.

For Example 2:

```text
1 -> 0
^    |
|____|
```

Course `1` needs `0`, and `0` needs `1`. That is a cycle, so the answer is `false`.

Courses that never appear in `prerequisites` are isolated nodes. They have no dependencies and are always finishable. `defaultdict(list)` makes them return an empty list automatically.

## Why one global visited set is not enough

The obvious cycle-detection idea is to keep a `visited` set. If DFS reaches a node that is already in the set, report a cycle. That works for the simple `0 <-> 1` example, but it gives false positives on a diamond:

```text
        0
       / \
      1   2
       \ /
        3
```

The edges are `0 -> 1`, `0 -> 2`, `1 -> 3`, and `2 -> 3`. Each node is a course, and each edge points to a prerequisite. There is no cycle: `0` needs both `1` and `2`, and both of them need the same prerequisite `3`.

A DFS from `0` explores the left branch first:

```text
0 -> 1 -> 3
```

If `visited` keeps `0`, `1`, and `3` after that branch finishes, then the right branch `0 -> 2 -> 3` reaches `3` again and reports a cycle. But `3` is not on the current path anymore; it was simply shared by two branches.

The same false positive happens with two separate roots sharing a prerequisite:

```text
1 -> 2
4 -> 2
```

Course `2` is a prerequisite for two different courses. That is allowed. It is not a cycle.

The set cannot mean "every node ever seen." It has to mean "nodes on the current DFS path." A node seen on a different, already-finished path is not a cycle.

## Three states: unvisited, on the current path, safe

Directed cycle detection needs three states:

```text
unvisited  -> not explored yet
on path    -> on the current DFS path
safe       -> fully explored, no cycle, dependencies resolved
```

A cycle exists when DFS follows an edge back to a node on the current path. That is a back edge to the current recursion stack.

An edge to a **safe** node is not a cycle. It is a shared dependency that has already been resolved. Skipping it is the memoization step.

The submitted solution uses:

- `visited` as the on-path set.
- Clearing `courseGraph[course]` as the `safe` marker.

The second part is the optimization that avoids repeated work.

## DFS with a path-local visited set

```python
from collections import defaultdict


class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        courseGraph = defaultdict(list)

        for course, dep in prerequisites:
            courseGraph[course].append(dep)

        def dfs(course: int, visited: set[int]) -> bool:
            # Reaching a node on the current path is a back edge.
            if course in visited:
                return True

            visited.add(course)

            for courseDep in courseGraph[course]:
                if dfs(courseDep, visited):
                    return True

            # Every dependency finished without a cycle, so this course
            # is safe. Clearing its list memoizes that fact: a later
            # call sees no dependencies and returns False immediately.
            courseGraph[course] = []
            visited.remove(course)
            return False

        visited = set()
        for course in range(numCourses):
            if dfs(course, visited):
                return False

        return True
```

The order inside `dfs` matters:

1. Check `visited` before adding the course.
2. Add the course to the current path.
3. Explore every prerequisite.
4. Only after all of them return `False`, remove the course from the path and mark it safe.

Removing the course is the backtracking step. The `visited` set is not a record of everything ever explored; it is the current recursion stack.

The top-level loop is necessary because the graph can be disconnected. A cycle might be in a component that is not reachable from course `0`. Every course must be checked.

If a cycle is found, the function returns immediately. There is no need to clean up `visited` in that case, because the whole answer is already `false`.

## Why the repeated work happened

Consider a chain:

```text
0 -> 1 -> 2 -> 3
```

Without memoization, the top-level loop runs DFS from every course:

```text
dfs(0) explores 1, 2, 3
dfs(1) explores 2, 3 again
dfs(2) explores 3 again
dfs(3) has nothing to explore
```

The same safe suffix is recomputed from every starting point. In a graph with many shared paths, the number of paths can grow exponentially, so this is not just a small constant-factor waste. It can produce a time-limit error.

The fix is to remember that a course is safe after its first complete DFS:

```python
if course in safe:
    return False
```

The submitted code stores that information by setting `courseGraph[course] = []`. An empty dependency list means "there is nothing left to explore," so a later call returns `False` immediately.

The first pass from `0` marks `3`, then `2`, then `1`, then `0` safe. Later top-level calls see the memoized empty lists and do no repeated work.

## The same memoization with a separate safe set

Clearing the adjacency list is compact, but it destroys the graph. If another part of the program needs the original dependencies, use a separate `safe` set instead:

```python
visited = set()
safe = set()


def dfs(course: int) -> bool:
    if course in visited:
        return True
    if course in safe:
        return False

    visited.add(course)

    for prerequisite in courseGraph[course]:
        if dfs(prerequisite):
            return True

    visited.remove(course)
    safe.add(course)
    return False
```

This version makes the three states explicit:

- `visited` is the current path.
- `safe` is the memo table of fully resolved courses.
- A node in neither set is unvisited.

It has the same `O(V + E)` time bound and does not mutate the input graph. The submitted clearing trick is equivalent for this problem, where the graph is only used inside `canFinish`.

## Trace: the diamond is not a cycle

Start with:

```text
0 -> 1 -> 3
0 -> 2 -> 3
```

```text
dfs(0): visited = {0}
dfs(1): visited = {0, 1}
dfs(3): visited = {0, 1, 3}
        3 has no prerequisites
        remove 3, mark 3 safe
back to 1
        remove 1, mark 1 safe
dfs(2): visited = {0, 2}
        dfs(3): 3 is safe, not on the current path -> no cycle
back to 2
        remove 2, mark 2 safe
back to 0
        remove 0, mark 0 safe
```

The second visit to `3` is an edge to a safe node. It is not a back edge. The answer is `true`.

## Trace: a real cycle

Start with:

```text
0 -> 1 -> 0
```

```text
dfs(0): visited = {0}
dfs(1): visited = {0, 1}
dfs(0): 0 is in visited -> cycle
        return True all the way up
```

The top-level loop receives `True` and returns `False`.

## Cost

Let `V = numCourses` and `E = len(prerequisites)`.

- Building the adjacency list costs `O(E)`.
- With memoization, each course is fully processed once, and each prerequisite edge is scanned once: `O(V + E)`.
- The `visited` set holds at most `V` courses on the current path.
- The graph holds `O(V + E)` entries.

Total time is `O(V + E)`, and extra space is `O(V + E)`.

Without the safe memoization, the same suffix can be explored from many starting points. The number of paths can be exponential in a dense DAG, which is why the repeated-work version can time out.

## The iterative alternative: Kahn's algorithm

If you want to avoid recursion, use Kahn's topological sort:

1. Build edges in the opposite direction, `prerequisite -> course`, and count each course's indegree.
2. Put every course with indegree `0` into a queue.
3. Pop a course, mark it taken, and decrement the indegree of every course that depends on it.
4. When a course's indegree reaches `0`, enqueue it.
5. If the number of taken courses is less than `numCourses`, the remaining courses form a cycle.

Kahn's algorithm also runs in `O(V + E)` time and `O(V + E)` space. It is iterative, so it avoids Python's recursion-depth limit on a long chain of courses.

## Mistakes worth naming

**Using one global visited set for the whole search.** A shared prerequisite is not a cycle. The set must contain only the nodes on the current DFS path. See the [common mistakes key](../common-mistakes.md#using-one-global-visited-set-for-directed-cycle-detection).

**Forgetting to remove a node when backtracking.** If a node stays in `visited` after its branch is finished, another branch that shares it will report a false cycle. Add before exploring, remove after all dependencies return.

**Checking the visited set after adding the current node.** The check has to happen before `visited.add(course)`. Otherwise every course sees itself as already visited.

**Not memoizing courses that are already safe.** Without a `safe` set or the `courseGraph[course] = []` trick, the same resolved subtree is explored again from every starting point. See [re-exploring courses that are already known to be finishable](../common-mistakes.md#re-exploring-courses-that-are-already-known-to-be-finishable).

**Starting DFS from only one course.** The graph can be disconnected. A cycle in another component is still a cycle, so loop over every course from `0` to `numCourses - 1`.

**Mixing up the edge direction.** `course -> prerequisite` and `prerequisite -> course` both encode the same dependency graph, but the traversal and indegree counts must use the same direction. Pick one and stay consistent.

**Assuming every course appears in `prerequisites`.** A course with no prerequisites may never be a key. `defaultdict(list)` returns an empty list for it, and the top-level loop still visits it.

**Using union-find for a directed cycle.** Union-find detects cycles in undirected graphs. Here the edges have direction, and a node can be shared without forming a cycle. Use DFS with path states or Kahn's algorithm.

**Forgetting Python's recursion limit.** `numCourses` can be `2000`. A single chain of 2000 courses can exceed the default recursion limit. If you keep the recursive DFS, raise the limit or use Kahn's algorithm.

## To remember

Model `[course, prerequisite]` as a directed edge from the course to its prerequisite. A directed cycle means the courses cannot all be finished. DFS needs a path-local `visited` set: add a course when entering it, remove it when backtracking. Reaching a `visited` node is a cycle; reaching a `safe` node is just a shared prerequisite. Memoize safe courses with a separate set or by clearing their adjacency list. With memoization, every course and edge is processed once, so the cost is `O(V + E)` time and `O(V + E)` space.
