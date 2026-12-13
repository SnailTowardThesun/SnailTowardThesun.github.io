---
lang: en
author: SnailTowardThesun
title: "LeetCode No.39: Combination Sum"
categories: LeetCode
tags: [Medium, Backtracking, Array]
---

> Viewed through the unbounded knapsack "coin change" lens, this problem is the enumeration counterpart to Coin Change II: dynamic programming counts the ways to make `target` with unlimited coins, while backtracking lists every combination—two sides of the same coin.

## Problem

LeetCode 39. Combination Sum

Difficulty: **Medium**

Given an array of **distinct** integers `candidates` and a target integer `target`, return a list of all **unique combinations** of `candidates` where the chosen numbers sum to `target`. You may return the combinations in **any order**.

The **same** number may be chosen from `candidates` an **unlimited number of times**. Two combinations are unique if the frequency of at least one of the chosen numbers is different.

Constraints:

- `1 <= candidates.length <= 30`
- `2 <= candidates[i] <= 40`, and all elements of `candidates` are distinct
- `1 <= target <= 40`
- The test cases are generated such that the number of unique combinations is less than 150.

### Examples

```text
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation: 2 and 3 are candidates, and 2 + 2 + 3 = 7; 7 is also a candidate, and 7 = 7.
These are the only two combinations.
```

```text
Input: candidates = [2,3,5], target = 8
Output: [[2,2,2,2],[2,3,3],[3,5]]
```

```text
Input: candidates = [2], target = 1
Output: []
```

## Approach

In the Top Interview 150, this problem falls under **Backtracking** and serves as the canonical template for combination sum search: sorting combined with `start`-indexed backtracking.

### Where Duplicates Come From: Combination vs. Permutation

The problem asks for **combinations**: `[2, 2, 3]` and `[2, 3, 2]` have the exact same frequencies and count as one solution. If every recursive level scanned from index `0` (permutation-style enumeration), the same multiset would be collected in multiple orders—`[2, 2, 3]`, `[2, 3, 2]`, and `[3, 2, 2]` would yield three duplicate "solutions." Duplicates arise because **order leaks into the search**. Sorting and deduplicating afterward works, but is costly and inelegant; the clean fix is structural—guarantee every combination has a single unique generation path.

### The `start` Index: Enforcing Non-Decreasing Indices

Pass a `start` index into the recursion so the current level only considers `candidates[start..]`. After picking index `i`, the next level starts at `i` or later, forcing the index sequence along any path to be **non-decreasing**. Paths that turn backward like `[2, 3, 2]` (indices `0, 1, 0`) cannot occur structurally, so every valid combination is generated once and only once.

### Passing `i` Instead of `i + 1`: Unlimited Reuse

In subset-style backtracking (where each element can be chosen at most once), the next level receives `i + 1`. Here, **unlimited reuse** is allowed, so we pass `i`—letting the next level pick `candidates[i]` again, which is how the two `2`s in `2 + 2 + 3` are formed. That single-character difference separates "unique-element subsets/combinations" from "combination sum."

### Sort-Then-Prune: `break` Past the Remaining Target

Sort `candidates` in ascending order upfront—the output order is arbitrary, so sorting does not alter the solution set. Inside the loop, as soon as `candidates[i] > remaining`, every later candidate is even larger, so we `break` out of the entire loop, pruning an entire subtree rather than a single branch.

### Complexity Analysis

- Time Complexity: Exponential — proportional to the search tree size bounded by the candidates and `target` (having fewer than 150 valid combinations does not bound failed branches, making sorting and pruning essential).
- Space Complexity: `O(N + target / min(candidates))`, where `N` is the number of candidates, accounting for the `sorted` copy/sorting overhead, recursion stack, and current path (excluding the output).

## Implementation

```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        candidates = sorted(candidates)  # Sort ascending to enable pruning.
        ret: list[list[int]] = []
        path: list[int] = []

        def backtrack(start: int, remaining: int) -> None:
            if remaining == 0:  # Current sum matches target; save a copy of path.
                ret.append(path[:])
                return
            for i in range(start, len(candidates)):
                # Prune: array is sorted, so all subsequent candidates also exceed remaining.
                if candidates[i] > remaining:
                    break
                path.append(candidates[i])
                backtrack(i, remaining - candidates[i])  # Pass i (not i+1) to allow reuse.
                path.pop()

        backtrack(0, target)
        return ret
```

### Code Walkthrough

- Tracking `remaining` (the remaining deficit) instead of a running sum (`remaining == target - current_sum`) is equivalent, yet condenses the base case to `remaining == 0` and combines selection with subtraction in `remaining - candidates[i]`—one fewer variable and one fewer comparison.
- Placing `break` before `path.append`: sorting ensures every candidate past `i` also exceeds `remaining`, terminating the entire loop at this level so an `O(n log n)` sort pays off by pruning whole subtrees.
- `ret.append(path[:])` stores a **copy**: `path` is mutated in-place throughout the traversal, so appending a reference would cause subsequent `path.pop()` calls to erase already collected combinations.

## Test Cases

Covers the three official examples and four additional boundary cases (single-element repetition, unsorted input giving identical results, parity impossibility, and mixed combinations):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: 2+2+3 and 7 ----
    assert sorted(sorted(x) for x in solution.combinationSum([2, 3, 6, 7], 7)) == [[2, 2, 3], [7]]

    # ---- Official Example 2: exactly three combinations ----
    assert sorted(sorted(x) for x in solution.combinationSum([2, 3, 5], 8)) == [
        [2, 2, 2, 2],
        [2, 3, 3],
        [3, 5],
    ]

    # ---- Official Example 3: smallest candidate 2 > target 1, no solution ----
    assert solution.combinationSum([2], 1) == []

    # ---- Repeated single element: 3+3+3 = 9 ----
    assert sorted(sorted(x) for x in solution.combinationSum([3], 9)) == [[3, 3, 3]]

    # ---- Unsorted input: same solutions as Official Example 1 ----
    assert sorted(sorted(x) for x in solution.combinationSum([7, 3, 2], 7)) == [[2, 2, 3], [7]]

    # ---- Impossible target: 2a + 4b = 11 has no non-negative integer solution ----
    assert solution.combinationSum([2, 4], 11) == []

    # ---- Mixed repetition: 5+5+5 and 5+10 ----
    assert sorted(sorted(x) for x in solution.combinationSum([5, 10], 15)) == [[5, 5, 5], [5, 10]]
```

All tests pass with `uv run pytest top150/backtracking/top150_39.py`.

## Summary

- Combination deduplication comes from search structure, not a result set: the `start` index enforces non-decreasing indices so every combination has a single generation path.
- Passing `i` vs. `i + 1` marks the boundary between problem types: `i` allows unlimited reuse (Combination Sum / unbounded knapsack), while `i + 1` allows at most one use per element (Subsets / 0-1 knapsack).
- Sorting is a prerequisite investment for pruning: `break` when `candidates[i] > remaining` cuts off entire subtrees, and tracking `remaining` keeps both termination and state transition to a single line.
