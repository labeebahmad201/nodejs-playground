# Greedy Elimination: Discard a Candidate Only After You Can Prove It Cannot Win

*Brute force compares every candidate. Greedy elimination avoids most of those comparisons by proving that one candidate cannot be part of a better answer, discarding it, and preserving the invariant that nothing discarded could have been optimal. The proof is the algorithm; the local move is not a guess.*

Part of the [`techniques/`](./) collection.

## The idea

A brute-force solution usually has a candidate space that is too large:

```text
all pairs of lines           O(n^2)
all pairs in a sorted array  O(n^2)
all subarrays                O(n^2)
```

Greedy elimination shrinks the space one candidate at a time:

```text
consider the current candidates
prove one candidate cannot be part of a better answer
discard that candidate
repeat
```

The important word is **prove**. If the proof is missing, the code is not a greedy algorithm; it is a guess that happens to pass some tests.

## Brute force vs elimination

For a pair-based problem:

```text
Brute force:
    for every left:
        for every right:
            measure(left, right)

Greedy elimination:
    start with the widest/extreme pair
    repeatedly discard one endpoint that cannot improve the answer
```

The second version does not inspect every pair. It inspects only the pairs formed by the endpoints it keeps, and it accounts for the discarded pairs through an inequality.

## The invariant

At every step, keep this true:

> No discarded candidate can be part of a strictly better answer than the best answer already seen, or than the best answer still reachable.

If the invariant holds, discarding is safe. If it does not, the algorithm can skip the optimum.

The invariant is what separates a correct elimination from a heuristic.

## Two proof shapes

Most elimination arguments look like one of these.

### 1. The discarded candidate is infeasible

The candidate cannot satisfy the condition with any remaining candidate.

Sorted two-sum is the clean example. With `left` at the smallest value and `right` at the largest:

```text
if nums[left] + nums[right] < target:
    left += 1
```

Why is `left` safe to discard? For every remaining `j <= right`:

```text
nums[left] + nums[j] <= nums[left] + nums[right] < target
```

The smallest value cannot reach the target with the largest remaining value, so it cannot reach it with any smaller one. It is infeasible, so discard it.

If the sum is too large:

```text
if nums[left] + nums[right] > target:
    right -= 1
```

For every remaining `i >= left`:

```text
nums[i] + nums[right] >= nums[left] + nums[right] > target
```

The largest value is too large with the smallest remaining value, so it is too large with every larger one. Discard `right`.

### 2. The discarded candidate is bounded by the current answer

The candidate might be feasible, but its best possible score cannot beat the current best.

[Container With Most Water](../55-container-with-most-water/) is the clean example. For `height[left] <= height[right]`, the current area is:

```text
current = (right - left) * height[left]
```

For any closer partner `j` of `left`:

```text
area(left, j) = (j - left) * min(height[left], height[j])
             <= (j - left) * height[left]
             <= (right - left) * height[left]
              = current
```

Every pair that uses `left` with a closer partner is bounded by the current area, so `left` cannot be part of a strictly better pair. Discard `left`.

The taller `right` stays because it may pair with a better interior wall later.

## Why the local move must match the proof

In Container With Most Water, the shorter wall is the discardable one because it caps the height. The taller wall is not discardable: a taller interior wall may pair with it for a better area.

Example:

```text
height = [2, 3, 10, 10]
```

At `left = 0` and `right = 3`, the current area is `3 * 2 = 6`. The safe elimination is the left `2`, because every pair using it is at most `6`. If the taller right `10` is discarded instead, the pair `10 * 10` at indices `2` and `3` is lost.

The local move is not "move the side that looks worse." It is "move the side whose elimination the inequality proves safe."

## Equal candidates

If two candidates are equally good but either can be discarded, a tie does not need a special branch. In Container With Most Water, when the walls are equal:

```python
if height[left] <= height[right]:
    left += 1
else:
    right -= 1
```

Both endpoints are bottlenecks. Any pair using either one with a closer partner has smaller width and no more height, so it cannot beat the current area. Moving either pointer is safe. The `<=` chooses left on a tie; `<` would choose right.

## How to derive an elimination rule

1. **Define the candidate space.** Usually pairs, intervals, or two boundaries.
2. **Start at an extreme.** Widest pair, smallest/largest values, both ends of a sorted array.
3. **Compare the current candidate with a one-step move.** What happens to the objective if one boundary moves inward?
4. **Bound every completion of the discarded candidate.** Show its best possible score is no better than the current candidate, or that it cannot satisfy the condition at all.
5. **Keep the other candidate.** It is the one that might still improve.
6. **Repeat until the candidate space is empty.**

If step 4 cannot be completed, the elimination is not justified.

## When it fails

**No monotonic structure.** If moving a boundary does not bound the objective, elimination can skip the optimum.

**The locally better choice is not globally safe.** Coin Change is the counterexample: taking the largest coin first looks locally efficient, but `coins = [1, 3, 4]`, `amount = 6` gives `4 + 1 + 1` (three coins) while `3 + 3` (two coins) is optimal. Greedy selection is not elimination unless a dominance proof exists.

**Discarding the wrong endpoint.** In Container With Most Water, discarding the taller wall looks harmless because the shorter wall caps the current area, but the taller wall may be needed for a future pair.

**Forgetting to record the current candidate before discarding.** The current area may be the maximum. Measure first, then eliminate.

## Cost

Elimination usually removes one candidate per step. If the candidate space has `n` boundary positions and each step removes one, the scan is `O(n)`.

That is the gain over brute force:

| Approach | Time | Space | What it does |
| --- | ---: | ---: | --- |
| Check every pair | `O(n^2)` | `O(1)` | Measures every candidate. |
| Greedy elimination | `O(n)` | `O(1)` | Proves one endpoint cannot win and discards it. |

The speedup comes from the proof, not from skipping steps for free.

## Mistakes worth naming

**Calling a greedy move safe without a dominance proof.** "It looks like the smaller one should go" is not an argument. State the inequality that bounds every pair using the discarded candidate.

**Eliminating the candidate that might still be useful.** In Container With Most Water, the taller wall must stay because it can pair with a taller interior wall.

**Forgetting the current candidate before moving.** The pair at the current boundaries is a real candidate and may be the answer. Record it before changing a pointer.

**Adding special-case logic for equal candidates.** If both candidates are equally constrained, either can be discarded. A tie branch is usually unnecessary.

**Applying elimination to unsorted data.** Sorted two-sum and timestamp searches rely on order. If the input is not ordered, the inequality that justifies the move may not hold.

**Confusing greedy selection with greedy elimination.** Selection picks the locally best option and hopes. Elimination proves a candidate cannot be part of the optimum and removes it.

## To remember

Greedy elimination starts with the brute-force candidate set and removes candidates that cannot win. The removal needs a proof: either the candidate is infeasible with every remaining partner, or every completion of it is bounded by the current best. The proof dictates which pointer moves. One candidate removed per step turns many `O(n^2)` scans into `O(n)`, but only when the dominance argument is real. See [Container With Most Water](../55-container-with-most-water/) and [Two Pointers from Both Ends](./two-pointers-from-both-ends.md) for concrete applications.
