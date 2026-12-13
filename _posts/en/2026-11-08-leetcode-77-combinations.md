---
lang: en
author: SnailTowardThesun
title: "LeetCode No.77: Combinations"
categories: LeetCode
tags: [Medium, Backtracking]
---

> C(n, k) is the k-th entry in row n of Pascal's triangle—Pascal's identity C(n, k) = C(n - 1, k) + C(n - 1, k - 1) is the exact recursive split of "include or skip this element," sharing the same foundation as this decomposition.

## Problem

LeetCode 77. Combinations

Difficulty: **Medium**

Given two integers `n` and `k`, return all possible combinations of `k` numbers chosen from the range `[1, n]`.

You may return the answer in **any order**.

Constraints:

- `1 <= n <= 20`
- `1 <= k <= n`

### Examples

```text
Input: n = 4, k = 2
Output: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
Explanation: All possible 2-number combinations from [1, n], totaling C(4, 2) = 6.
```

```text
Input: n = 1, k = 1
Output: [[1]]
```

## Approach

This problem belongs to the **Backtracking** section of the Top Interview 150.

### Combinations Are Unordered: Keep Paths Strictly Increasing

In permutations, `[1, 2]` and `[2, 1]` are two distinct answers; in combinations, they represent the same set `{1, 2}` because order does not matter. Naive enumeration without ordering constraints produces every combination multiple times in different permutations. Rather than filtering with a deduplication set, we enforce uniqueness in the search structure itself: require numbers along `path` to be **strictly increasing**, so every combination is generated once in canonical ascending order.

### Shared Path + Remaining-Count Pruning

Define `backtrack(start)` so the next element can only be chosen from `start..n`, with all recursive frames sharing a single `path`:

1. After picking `value`, recurse starting at `value + 1` to keep the path strictly increasing.
2. When `remaining = k - len(path)` numbers are still needed, the current choice can be at most `n - remaining + 1`; any larger value leaves too few candidates to complete the combination and is pruned immediately.
3. Once `k` numbers are collected, append a copy of `path` and return; pop the chosen value upon backtracking.

This pruning guarantees that every visited prefix can be extended into a valid combination, without creating suffix slices or storing intermediate subproblem results.

### Complexity Analysis

- Time Complexity: `O(C(n, k) · k)` — there are `C(n, k)` combinations, each taking `O(k)` to copy.
- Space Complexity: `O(k)` for the recursion stack and shared `path`, excluding the output.

## Implementation

```python
class Solution:
    def combine(self, n: int, k: int) -> list[list[int]]:
        ret: list[list[int]] = []
        path: list[int] = []

        def backtrack(start: int) -> None:
            remaining = k - len(path)
            if remaining == 0:
                ret.append(path.copy())
                return
            # After picking value, at least remaining - 1 numbers must remain available.
            for value in range(start, n - remaining + 2):
                path.append(value)
                backtrack(value + 1)
                path.pop()

        backtrack(1)
        return ret
```

### Code Walkthrough

- When `remaining == 0`, `path.copy()` saves an independent snapshot so subsequent backtracking does not mutate stored results.
- Because the upper bound of `range(start, n - remaining + 2)` is exclusive, the largest candidate actually visited is `n - remaining + 1`.
- Passing `value + 1` to the next recursive call guarantees each number appears at most once and in strictly increasing order.
- When `k == n`, pruning restricts the loop to the single full-selection path; when `k == 1`, it naturally enumerates all singletons with no special cases needed.

## Test Cases

Covers the two official examples and three boundary cases (`k = 3` spot-checking first and last combinations, `k = n` forced full selection, and upper bound `n = 20, k = 1`):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: n=4, k=2, C(4,2)=6 combinations ----
    assert sorted(solution.combine(4, 2)) == [[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]

    # ---- Official Example 2: n=1, k=1, single combination ----
    assert sorted(solution.combine(1, 1)) == [[1]]

    # ---- n=5, k=3: C(5,3)=10, spot-check boundary combinations ----
    result_5_3 = sorted(solution.combine(5, 3))
    assert len(result_5_3) == 10
    assert [1, 2, 5] in result_5_3  # Widest span: smallest start and largest end
    assert [3, 4, 5] in result_5_3  # Latest possible starting point

    # ---- k=n: must pick all of [1, n], single combination ----
    assert sorted(solution.combine(4, 4)) == [[1, 2, 3, 4]]

    # ---- Upper bound n=20, k=1: 20 single-element combinations ----
    result_20_1 = sorted(solution.combine(20, 1))
    assert len(result_20_1) == 20
    assert result_20_1 == [[i] for i in range(1, 21)]

    # ---- Exhaustive comparison against stdlib for small n to catch bound, missing, or duplicate bugs ----
    from itertools import combinations

    for n in range(1, 9):
        for k in range(1, n + 1):
            assert sorted(map(tuple, solution.combine(n, k))) == list(combinations(range(1, n + 1), k))
```

All tests pass with `uv run pytest top150/backtracking/top150_77.py`.

## Summary

- Generating combinations in ascending order using a `start` parameter eliminates duplicates without extra storage.
- The number of remaining slots determines the candidate upper bound, pruning branches that can never reach length `k`.
- A shared `path` avoids slicing and intermediate result allocations, achieving `O(k)` auxiliary space and `O(k · C(n, k))` time.
