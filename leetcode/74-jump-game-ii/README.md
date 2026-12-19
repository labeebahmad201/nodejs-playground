# Jump Game II: Expand the Farthest Reachable Frontier

*Taking the maximum jump from the current index is a guess that can land on a weak index. Group indices by how many jumps it takes to reach them instead. With `jumps` jumps, the new frontier is a contiguous layer `[near, far]`; one more jump can start from any index in that layer, so the next frontier ends at `max(candidateIndex + nums[candidateIndex])`. Each layer costs one jump. Stop as soon as `far` reaches the last index.*

> **Which solution is mine:** [My solution: the frontier scan](#my-solution-the-frontier-scan) is the code I wrote and submitted. The DP block in the baseline section is only for comparison.

Part of the [`leetcode/`](../) section. This is the minimum-jump counterpart to [Jump Game](../70-jump-game/): both read `nums[i]` as a maximum jump length, but here the goal is the fewest jumps rather than reachability. The shared greedy trap is in [Taking the largest jump from every index](../common-mistakes.md#taking-the-largest-jump-from-every-index); the two code mistakes are in [Using the window end instead of the candidate index](../common-mistakes.md#using-the-window-end-instead-of-the-candidate-index) and [Running one extra jump after reaching the last index](../common-mistakes.md#running-one-extra-jump-after-reaching-the-last-index).

## The problem

> You are given a 0-indexed array of integers `nums` of length `n`. You are initially positioned at `nums[0]`.
>
> Each element `nums[i]` represents the maximum length of a forward jump from index `i`. In other words, if you are at `nums[i]`, you can jump to any `nums[i + j]` where `0 <= j <= nums[i]` and `i + j < n`.
>
> Return the minimum number of jumps to reach `nums[n - 1]`. The test cases are generated such that you can reach `nums[n - 1]`.

```text
Example 1
Input: nums = [2,3,1,1,4]
Output: 2
Explanation: The minimum number of jumps to reach the last index is 2.
             Jump 1 step from index 0 to 1, then 3 steps to the last index.
```

```text
Example 2
Input: nums = [2,3,0,1,4]
Output: 2
```

The constraints are `1 <= nums.length <= 10^4`, `0 <= nums[i] <= 1000`, and the last index is guaranteed to be reachable.

Problem link: [Jump Game II](https://leetcode.com/problems/jump-game-ii/) (LeetCode 45).

## First instinct: jump as far as the current index allows

From the current index, the largest jump looks like the quickest way to cover distance. But the landing index matters more than the distance covered by the first jump.

For `nums = [2, 3, 1, 1, 4]`:

```text
index:  0   1   2   3   4
nums:   2   3   1   1   4

take the maximum jump from 0:
0 --2 steps--> 2 --1 step--> 3 --1 step--> 4    3 jumps

take the shorter jump to a stronger index:
0 --1 step--> 1 --3 steps--> 4                  2 jumps
```

Index `2` is farther from the start than index `1`, but `nums[2] = 1` is weak, while `nums[1] = 3` reaches the end immediately. The maximum jump is a maximum, not an instruction to use all of it.

Even "maximize the capacity at the next landing" is not the right rule for every layer. For `[2, 1, 0]`, the largest capacity in the first layer is at index `1`, but jumping to index `2` finishes in one jump even though its capacity is `0`; index `2` is already the target. The frontier algorithm does not commit to one landing right away. It examines every index reachable within the current jump count and keeps the farthest **absolute** index any of them can reach.

## Baseline: DP or BFS over all jump edges

A direct way to find the minimum jumps is to treat indices as graph nodes. From index `i`, there is an edge to every `j` with `i < j <= i + nums[i]`. A shortest-path BFS or a DP over those edges is correct:

```python
class Solution:
    def jump(self, nums: list[int]) -> int:
        n = len(nums)
        inf = float("inf")
        dp = [inf] * n
        dp[0] = 0

        for i in range(n):
            for j in range(i + 1, min(n, i + nums[i] + 1)):
                dp[j] = min(dp[j], dp[i] + 1)

        return dp[-1]
```

The worst case is `O(n^2)` time and `O(n)` space, because one index can connect to `O(n)` later indices. The frontier version below avoids materializing all those edges: it only needs to know how far each jump layer can reach.

## The frontier: one layer per jump

Instead of tracking the minimum jumps to every index, track the range of indices reachable with the current number of jumps:

- `jumps`: how many jumps the current layer represents.
- `near`: the first index in the current layer.
- `far`: the farthest index reachable using `jumps` jumps.
- `farthest`: the maximum absolute index reachable by one more jump from any index in `[near, far]`.

The initial state is:

```python
near = far = jumps = 0
```

With zero jumps, only index `0` is reachable. The current layer is the single index `[0, 0]`.

One expansion does:

```python
farthest = 0

for candidateIndex in range(near, far + 1):
    farthest = max(farthest, candidateIndex + nums[candidateIndex])

near = far + 1
far = farthest
jumps += 1
```

The key expression is:

```text
candidateIndex + nums[candidateIndex]
```

That is the farthest **position** reachable from that candidate, not just its jump capacity. If a candidate at index `i` has capacity `nums[i]`, it can reach every index up to `i + nums[i]`.

After the loop, `farthest` is the new `far`. The next layer starts immediately after the old `far`:

```text
old layer:   [near ............. far]
next layer:                    [far + 1 ............. farthest]
```

The order of these two assignments matters:

```python
near = far + 1        # uses the old far
far = farthest        # now replace far
```

If `far = farthest` were done first and `near = far + 1` used the new value, the next layer would skip the layer it just discovered.

## Why the layers are contiguous ranges

The scan does not need a queue of individual indices. The reachable indices after each jump count form a contiguous frontier:

1. With zero jumps, the reachable set is `{0}`, so `far = 0`.
2. Suppose `far` is the farthest index reachable with `jumps` jumps. Every index in the next layer starts after `far`, and any candidate `i` in the current layer can jump to every index from `i` up to `i + nums[i]`.
3. If some candidate reaches `i + nums[i]`, then all indices between the old `far + 1` and that reach are legal landings in one jump. The maximum of those reaches is the new `far`, so the next layer is exactly `[old far + 1, new far]`.
4. Indices before `near` were processed in earlier layers. Their furthest reach was already used to build the current `far`, so none of them can extend beyond the current frontier; only the new layer can push it forward.

Each expansion therefore represents exactly one additional jump. The first time `far >= n - 1`, the last index is reachable, and `jumps` is the minimum.

Decompose the reasoning into two directions:

- **Can reach in `jumps`:** by induction, the candidates in `near..far` are reachable with `jumps` jumps, and a candidate that gives `farthest` can reach every index up to it with one more jump.
- **Cannot reach sooner:** the previous `far` ended before the new layer; any index greater than that old `far` was not reachable in fewer jumps. So when the new frontier covers `n - 1`, the jump count is minimal.

## Why `candidateIndex + nums[candidateIndex]` is required

The wrong expression uses the current window's end as the starting point:

```python
farthest = max(farthest, far + nums[candidateIndex])   # wrong
```

`far` is the same for every candidate in the layer, so this expression compares only `nums[candidateIndex]` and gives every candidate the same starting offset. It overestimates candidates before `far` by `far - candidateIndex`.

For `nums = [2, 2, 0, 1, 0]`:

```text
after the first jump:
near = 1, far = 2
candidates:
  index 1: nums[1] = 2  -> absolute reach 1 + 2 = 3
  index 2: nums[2] = 0  -> absolute reach 2 + 0 = 2

correct farthest = 3
wrong farthest   = max(2 + 2, 2 + 0) = 4
```

The correct next layer is `[3, 3]`, and from index `3` the jump to index `4` takes a third jump. The wrong expression claims index `4` is reachable in two jumps, returning `2` instead of `3`.

The same idea explains an equal-capacity tie: a capacity of `1` at index `3` reaches index `4`, while a capacity of `1` at index `4` reaches index `5`. The farther-right candidate has the same capacity but a farther starting position.

## My solution: the frontier scan

**This is the solution I wrote and submitted.** The DP block above is only a baseline for comparison.

```python
class Solution:
    def jump(self, nums: list[int]) -> int:
        near = far = jumps = 0
        n = len(nums)

        while far < n - 1:
            farthest = 0

            for candidateIndex in range(near, far + 1):
                farthest = max(
                    farthest,
                    candidateIndex + nums[candidateIndex],
                )

            near = far + 1
            far = farthest
            jumps += 1

        return jumps
```

The important parts:

- **`while far < n - 1`:** the target is index `n - 1`. Once `far` reaches or passes it, the last index is reachable and no extra jump is needed. Using `while far < n` enters an extra iteration. At best it adds one to `jumps`; because `farthest` is reset to `0`, an empty or non-advancing range can also collapse `far` and make the loop repeat.
- **`farthest = 0` inside the loop:** each layer computes a fresh maximum over its own candidates. Do not carry a previous layer's reach into this variable.
- **`for candidateIndex in range(near, far + 1)`:** `range` excludes the stop, so `far + 1` is required to include `far`. This visits every index in the current layer.
- **`candidateIndex + nums[candidateIndex]`:** the landing position, not just the jump length.
- **`near = far + 1` before `far = farthest`:** preserve the old frontier boundary before moving it forward.
- **`jumps += 1`:** one expansion of the frontier is exactly one jump.

`farthest = 0` is a safe baseline because every index and jump capacity is nonnegative, and the problem guarantees that a reachable last index always has a candidate that advances the frontier. `farthest = far` is an equivalent defensive baseline because the current layer's end is already reachable; it still does not make an unreachable input terminate.

## Trace of Example 1

Input: `nums = [2, 3, 1, 1, 4]`

| Iteration | Layer `[near, far]` | Candidate reaches `i + nums[i]` | New `farthest` | `jumps` after | Next layer |
| ---: | --- | --- | ---: | ---: | --- |
| 1 | `[0, 0]` | `0 + 2 = 2` | 2 | 1 | `[1, 2]` |
| 2 | `[1, 2]` | `1 + 3 = 4`, `2 + 1 = 3` | 4 | 2 | `[3, 4]` |

After iteration 2, `far = 4 = n - 1`, so the loop stops. The answer is `2`.

The second iteration shows the key choice: index `1` has capacity `3` and index `2` has capacity `1`; their absolute reaches are `4` and `3`, so index `1` extends the frontier to the last index.

## Trace of Example 2

Input: `nums = [2, 3, 0, 1, 4]`

| Iteration | Layer `[near, far]` | Candidate reaches `i + nums[i]` | New `farthest` | `jumps` after |
| ---: | --- | --- | ---: | ---: |
| 1 | `[0, 0]` | `0 + 2 = 2` | 2 | 1 |
| 2 | `[1, 2]` | `1 + 3 = 4`, `2 + 0 = 2` | 4 | 2 |

The zero at index `2` cannot extend the frontier, but index `1` can. The scan considers the whole layer, so a zero candidate does not block the answer. The result is `2`.

## Trace of the expression mistake

Input: `nums = [2, 2, 0, 1, 0]`

Correct frontier expansion:

| Iteration | Layer | Reaches | New `far` | `jumps` |
| ---: | --- | --- | ---: | ---: |
| 1 | `[0, 0]` | `0 + 2 = 2` | 2 | 1 |
| 2 | `[1, 2]` | `1 + 2 = 3`, `2 + 0 = 2` | 3 | 2 |
| 3 | `[3, 3]` | `3 + 1 = 4` | 4 | 3 |

The answer is `3`. With the wrong `far + nums[i]` expression, iteration 2 computes `max(2 + 2, 2 + 0) = 4`, so `far` becomes `4`, `jumps` stays `2`, and the loop stops with the wrong answer `2`.

## Cost

Let `n = len(nums)`.

| Approach | Time | Extra space | Why |
| --- | ---: | ---: | --- |
| DP over all jump edges | `O(n^2)` | `O(n)` | Each index can update up to `O(n)` later indices |
| Explicit BFS on all edges | `O(n^2)` | `O(n)` | The `i -> i + 1 .. i + nums[i]` graph can have `O(n^2)` edges |
| Frontier scan | `O(n)` | `O(1)` | Each index appears in exactly one layer |

The inner loop ranges `[near, far]` are disjoint. After each layer, `near` becomes the old `far + 1`, and on a reachable input the new `far` is at least the old `far + 1`. An index is therefore scanned at most once across the whole run. The outer loop runs at most `n - 1` times, but its total inner work is bounded by `n`.

The code only reads `nums` and stores a constant number of integer variables.

## Edge cases

- **Single element `[0]`:** `far = 0 = n - 1`, so the loop does not run; answer `0`.
- **Two elements `[1, 0]`:** the layer `[0, 0]` reaches index `1`; answer `1`.
- **Direct jump to the end `[2, 0, 0]`:** index `0` reaches index `2` in one jump; answer `1`.
- **All ones `[1, 1, 1, 1]`:** each layer advances one index; answer `3`.
- **Capacity larger than the remaining distance `[5, 0]`:** `farthest` becomes `5`, which passes `n - 1 = 1`; answer `1`.
- **Zero in the middle `[2, 3, 0, 1, 4]`:** the zero candidate does not extend the frontier, but another index in the same layer does; answer `2`.
- **Maximum-jump trap `[2, 3, 1, 1, 4]`:** jumping the maximum from index `0` lands at index `2` and takes three jumps; the optimum takes two.
- **Wrong starting offset `[2, 2, 0, 1, 0]`:** the correct answer is `3`; using `far + nums[i]` gives `2`.
- **Last index not at the end of a layer:** stop when `far >= n - 1`, not when `near == far` or when an exact index is found.
- **Unreachable input:** outside the problem promise. If no candidate advances `far`, the loop can stall with `farthest = 0`; the official tests guarantee reachability.
- **Empty input:** outside the constraints (`n >= 1`); the code returns `0` without entering the loop.

## Lessons: being far is not the same as reaching far

The important nuance is that **the farthest landing available from the current index is not automatically the best place to continue from.** Two separate quantities matter:

1. **Where the candidate is** — its starting index.
2. **How far it can jump** — `nums[candidateIndex]`.

The number that combines them for frontier expansion is the absolute reach:

```text
candidateIndex + nums[candidateIndex]
```

A candidate can be farther from the start and still be worse if its capacity is small:

```text
nums = [2, 3, 1, 1, 4]

from index 0, the candidates are index 1 and index 2:
index 1: 1 + 3 = 4
index 2: 2 + 1 = 3
```

Index `2` is the farther landing, but index `1` reaches farther overall. This is the difference between "the farthest place I can land right now" and "the farthest place this jump layer can eventually reach."

The starting index also breaks ties. For two candidates in the same layer with the same capacity, and neither already at the target, the one farther to the right reaches farther:

```text
index 3 with nums[3] = 1 reaches 4
index 4 with nums[4] = 1 reaches 5
```

Same jump capacity, different starting positions, different absolute reach.

There is a second layer to the lesson: a large capacity is not automatically useful if the target is already within reach. In `[2, 1, 0]`, the largest capacity after index `0` is at index `1`, but index `2` is already the last index, so jumping directly to it finishes in one jump. The algorithm is not maximizing capacity; it is expanding the reachable frontier and stopping when the frontier covers the target.

The same distinction applies to the stopping condition. Reaching the last index is the goal, not a place from which another jump is required. The target is `n - 1`, so the loop must continue only while `far < n - 1`. If it uses `far < n`, then even after the frontier covers the last index, it enters another layer and increments `jumps` one more time. That is an overcount: the last landing was the answer, not a new departure point. Because `farthest` is reset to `0`, an empty extra layer can also collapse `far` and make the loop repeat.

This is why the solution does not pick a single "best" landing greedily. It scans the whole current layer and maximizes `candidateIndex + nums[candidateIndex]`.

The mistakes documented for this problem are the code-level versions of these distinctions: [Taking the largest jump from every index](../common-mistakes.md#taking-the-largest-jump-from-every-index), [Using the window end instead of the candidate index](../common-mistakes.md#using-the-window-end-instead-of-the-candidate-index), and [Running one extra jump after reaching the last index](../common-mistakes.md#running-one-extra-jump-after-reaching-the-last-index). The layer-boundary mistakes below—updating `far` before `near = far + 1`, and not resetting `farthest`—are window-maintenance errors; they change which candidates belong to the layer even though they do not directly choose a landing.

## Mistakes worth naming

- **Jumping as far as possible right now.** In `[2, 3, 1, 1, 4]`, taking the maximum jump from index `0` goes to index `2`, whose capacity is only `1`, and takes three jumps instead of two. The frontier algorithm considers every index in the layer and maximizes absolute reach. See [Taking the largest jump from every index](../common-mistakes.md#taking-the-largest-jump-from-every-index).
- **Using `far + nums[candidateIndex]` instead of `candidateIndex + nums[candidateIndex]`.** `far` is a fixed window boundary, not a candidate's starting position. The wrong expression overestimates candidates before `far` and returns `2` for `[2, 2, 0, 1, 0]` instead of `3`. See [Using the window end instead of the candidate index](../common-mistakes.md#using-the-window-end-instead-of-the-candidate-index).
- **Looping while `far < n`.** The target is `n - 1`. One extra iteration after reaching the last index can add a jump; with an empty range and `farthest = 0`, it can collapse `far` and repeat. See [Running one extra jump after reaching the last index](../common-mistakes.md#running-one-extra-jump-after-reaching-the-last-index).
- **Replacing `far` before computing `near = far + 1`.** `near` must use the old frontier's end. Updating `far` first skips the newly discovered layer.
- **Forgetting to reset `farthest` for each layer.** The maximum must be computed from the current layer's candidates, not inherited from an earlier layer.
- **Treating `nums[i]` as an exact jump length.** It is a maximum: from `i` you may land on any index up to `i + nums[i]`. This is why a layer can reach every index between the old frontier and the new farthest.

## To remember

Do not jump greedily from one index to its maximum reach. Instead, advance one BFS layer per jump: the current layer is `[near, far]`, each candidate `i` extends the frontier to `i + nums[i]`, and the next layer starts at the old `far + 1` and ends at the maximum of those reaches. Stop when `far` reaches or passes `n - 1`. The scan is `O(n)` time and `O(1)` extra space.

The transferable lesson is broader than this problem: when a candidate has both a **position** and a **capacity**, compare the combined absolute outcome, not the capacity alone. A farther landing with a weak capacity can be worse than a nearer landing with a strong capacity, and two equal capacities are not equal if their starting indices differ.

The last index is a destination, not a new starting point. Once `far >= n - 1`, stop: using `far < n` would enter another layer and count one extra jump.
