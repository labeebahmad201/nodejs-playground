# Sentinel Initialization: The Starting Value in a Tracker

*Before the first candidate arrives, a tracker holds a placeholder. That placeholder is the sentinel, and it must never be a better answer than a real candidate.*

Part of the [`techniques/`](./) collection.

## The idea

You are scanning data and keeping a best value in a variable. You need two things: a starting value for the tracker, and a way to know whether a real candidate ever replaced it. The starting value is the sentinel. It is not data from the input; it is a placeholder for "nothing found yet."

The sentinel must never be a better answer than a real candidate. If it is, the candidate that should win cannot replace it, and the tracker returns the sentinel instead of the answer. That is the whole rule.

## The rule

For a minimum, start at or above every candidate: `float("inf")` or a known upper bound. For a maximum, start at or below every candidate: `float("-inf")` or a known lower bound. Then any candidate that should improve the answer can replace the sentinel.

[Koko Eating Bananas](../26-koko-eating-bananas) starts the minimum speed at `max(piles)`, a known feasible upper bound. Every other speed is at most that value, so a smaller feasible speed can replace it. If no smaller speed exists, `max(piles)` is already the answer. Starting at 0 fails because no positive speed can replace 0; `min(0, 4)` is 0, and the function returns 0.

## Knowing whether anything was found

The sentinel also answers a second question: did the scan find a real candidate? If a pure placeholder survives the scan, the tracker has no answer. Returning `float("inf")` from a minimum or `float("-inf")` from a maximum is not a real value; it is the placeholder leaking out.

There are two clean ways to handle that. Use `None` and check it explicitly, or use a separate boolean that flips when the first candidate arrives. A known bound avoids the problem only when the bound itself is a valid answer, as `max(piles)` is in Koko.

```python
best = None
for value in candidates:
    if best is None or value < best:
        best = value
```

The `is None` check has to come first. Without it, `value < None` raises `TypeError`.

## Other starting points

The first element is another option: `best = items[0]`, then scan from index 1. It is correct for a non-empty sequence and needs no sentinel. It fails on an empty sequence and requires indexing or a `next` call.

A known bound is the best option when the problem gives one. It is an integer, it is a valid fallback, and it needs no separate found flag. The bound must actually be valid; an infeasible bound is just a wrong answer waiting to be returned.

## What goes wrong

`best = 0` for a minimum of positive values returns 0. Every positive candidate is larger, so nothing replaces the sentinel. `best = 0` for a maximum of negative values has the same problem in the other direction.

`best = float("-inf")` for a minimum is the infinity version of the same bug: every finite candidate is larger, so nothing replaces it. The sentinel has to be on the correct side of the candidate range.

Returning the sentinel when no candidate exists gives the caller infinity or negative infinity. Decide what "not found" means before choosing the initial value.

`best = items[0]` on an empty sequence raises `IndexError`. `best = None` without the `is None` guard raises `TypeError`.

Tracking the wrong quantity defeats the sentinel. In Koko, `best = min(best, hours)` tracks hours instead of speed; the initialization is fine, but the variable no longer holds the answer.

## To remember

The sentinel is the value the tracker holds before it has seen a real candidate. It must never be a better answer than a candidate: above the range for a minimum, below it for a maximum. If the sentinel can survive the scan, you also need a way to say "not found."
