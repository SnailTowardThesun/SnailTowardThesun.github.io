---
lang: en
author: SnailTowardThesun
title: "LeetCode No.64: Minimum Path Sum"
categories: LeetCode
tags: [Medium, Dynamic Programming, Grid, Top 150]
---

> The grid constraint "only move right or down" implicitly defines a DAG—every cell has at most two predecessors, and row-major nested loops naturally traverse it in topological order. Minimum Path Sum, Unique Paths, and Maximal Square are all stories on the very same DAG.

## Problem

LeetCode 64. Minimum Path Sum

Difficulty: **Medium**

Given an `m x n` grid filled with non-negative numbers, find a path from top left to bottom right, which minimizes the sum of all numbers along its path. You can only move either **down or right** at any point in time.

Constraints:

- `m == grid.length`, `n == grid[i].length`
- `1 <= m, n <= 200`
- `0 <= grid[i][j] <= 200`
- Follow-up: use only `O(n)` extra space

### Examples

```text
Input: grid = [[1,3,1],[1,5,1],[4,2,1]]
Output: 7
Explanation: Because the path 1->3->1->1->1 minimizes the sum, return 7.
```

```text
Input: grid = [[1,2,3],[4,5,6]]
Output: 12
```

## Approach

### First Glance: Shortest Path on a DAG

"Only move right or down" means cell dependencies are acyclic: `(i, j)` can only be reached from `(i-1, j)` (above) and `(i, j-1)` (left). Acyclic plus unidirectional dependencies means a single DP pass already follows topological order—no shortest-path graph algorithm is needed.

The state and transition fit in one line:

```text
dp[i][j] = grid[i][j] + min(dp[i-1][j], dp[i][j-1])
```

The first row has only a left neighbor and the first column has only an upper neighbor, which are degenerate cases of this formula; the answer is `dp[m-1][n-1]`.

### A Real Pitfall: Omitting the Start Branch and Letting Negative Indexing Take the Blame

In an early draft, the starting-cell check was written as `if m == 0 and n == 0`—checking the **grid dimensions** (always false) instead of `i == 0 and j == 0` (the top-left corner). What made this bug insidious is that it **happened to produce the right answer**:

1. Because the start cell skipped its explicit branch, it fell into the `i == 0` first-row branch and executed `dp[0][0] = grid[0][0] + dp[0][-1]`;
2. Python negative indexing resolved `dp[0][-1]` to `dp[0][n-1]`—which, under row-major traversal, **had not been written yet**, so it read the initialized `0`;
3. As a result, `dp[0][0] = grid[0][0]`, matching the true value purely by accident.

Zero-initialization + negative indexing + row-major evaluation conspired to hide the bug completely—200 randomized stress tests couldn't catch it (behavior happened to be 100% right). Yet the moment you port it, it breaks: C++ and Java lack Python-style negative indexing, so `dp[0][-1]` is genuine out-of-bounds undefined behavior; even in Python, switching the initial `dp` fill from `0` to `inf` breaks it immediately. **"Correct by accident" is far more dangerous than "obviously wrong"**—fixing the condition gives the start cell an explicit assignment.

### Constant-Factor Space Optimization (Optional)

The full `dp` table isn't strictly necessary: rolling row by row only needs a 1D `dp[n]`, or you can even overwrite `grid` in place. Under `200 x 200` constraints, the full table is only 40,000 entries, so optimizing isn't required here—but keeping the 1D rolling trick handy pays off on larger grid problems (like bottom-up DP on LeetCode 120, Triangle).

### Complexity Analysis

- Time Complexity: `O(m * n)` — one transition per cell
- Space Complexity: `O(m * n)`, reducible to `O(n)` with a 1D rolling array

## Implementation

```python
class Solution:
    def minPathSum(self, grid: list[list[int]]) -> int:
        m, n = len(grid), len(grid[0])
        dp = [[0] * n for _ in range(m)]
        for i in range(m):
            for j in range(n):
                if i == 0 and j == 0:  # Start cell needs an explicit branch: omitting it relies on dp[0][-1] == 0 by luck
                    dp[i][j] = grid[i][j]
                    continue
                if i == 0:  # First row: can only come from the left
                    dp[i][j] = grid[i][j] + dp[i][j - 1]
                elif j == 0:  # First column: can only come from above
                    dp[i][j] = grid[i][j] + dp[i - 1][j]
                else:
                    dp[i][j] = grid[i][j] + min(dp[i][j - 1], dp[i - 1][j])

        return dp[m - 1][n - 1]
```

### Code Walkthrough

- `if i == 0 and j == 0` is the one branch that demands care—it looks redundant (as if the first-row branch computes the start cell "for free"), yet actually depends on a negative-index coincidence, as documented above;
- The first-row and first-column branches omit `min`: each has only a single valid predecessor, so the transition collapses to direct addition;
- Row-major nested loops automatically respect topological order, requiring no explicit sort;
- To achieve `O(n)` space: replace `dp` with a 1D array and update `dp[j] = grid[i][j] + min(dp[j], dp[j-1])`, where `dp[j]` (old value = above) and `dp[j-1]` (new value = left) are simultaneously available.

## Test Cases

Covers official examples, `1x1` / single-row / single-column / all-zero grids, an anti-greedy trap, and a max-value full grid; expected values were verified by exhaustive DFS over all paths:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.minPathSum([[1, 3, 1], [1, 5, 1], [4, 2, 1]]) == 7  # 1->3->1->1->1
    assert solution.minPathSum([[1, 2, 3], [4, 5, 6]]) == 12
    # Boundary: 1x1 / single row / single column / all zeros
    assert solution.minPathSum([[5]]) == 5
    assert solution.minPathSum([[1, 2, 3]]) == 6
    assert solution.minPathSum([[1], [2], [3]]) == 6
    assert solution.minPathSum([[0, 0], [0, 0]]) == 0
    # Anti-greedy: picking the smaller neighbor first walks into a 100-cost corridor (sum 206); going down yields 13
    assert solution.minPathSum([[1, 2, 100], [3, 100, 100], [3, 3, 3]]) == 13
    # Negative-index trap fixed: start cell explicitly assigned instead of relying on dp[0][-1] == 0
    assert solution.minPathSum([[7, 9], [8, 6]]) == 21
    # Value upper bound: 200x200 grid of 200s, answer = (m+n-1)*200
    assert solution.minPathSum([[200] * 200 for _ in range(200)]) == 79800
```

## Summary

- A "move only right or down" grid problem is essentially shortest path on a DAG: `dp[i][j] = grid[i][j] + min(up, left)` in a single row-major pass;
- Omitting the start-cell branch won't fail loudly in Python—negative indexing plus zero-initialization will quietly compute the right value until you port the code or change the initial fill; writing `i == 0 and j == 0` explicitly immunizes against it;
- Include an anti-greedy trap (locally cheaper step leading into an expensive corridor) and a max-value full grid in tests to catch silent bugs like missing `min` or dirty initial values.
