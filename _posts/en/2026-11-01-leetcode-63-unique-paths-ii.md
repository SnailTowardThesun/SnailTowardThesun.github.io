---
lang: en
author: SnailTowardThesun
title: "LeetCode No.63: Unique Paths II"
categories: LeetCode
tags: [Medium, Dynamic Programming, Grid, Counting, Top 150]
---

> Grid path-counting DP has a universal rule for obstacles: an obstacle cell always has `dp = 0`, so adding `0` during transitions naturally means "no paths from this direction"—no special cases needed for obstacle predecessors or boundary rows and columns.

## Problem

LeetCode 63. Unique Paths II

Difficulty: **Medium**

You are given an `m x n` integer array `grid`. There is a robot initially located at the top-left corner (`grid[0][0]`). The robot tries to move to the bottom-right corner (`grid[m-1][n-1]`). The robot can only move either **down or right** at any point in time.

An obstacle and space are marked as `1` or `0` respectively in `grid`. A path that the robot takes cannot include any square that is an obstacle. Return the number of possible unique paths that the robot can take to reach the bottom-right corner. The testcases are generated so that the answer will be `<= 2 * 10^9`.

Constraints:

- `m == obstacleGrid.length`, `n == obstacleGrid[i].length`
- `1 <= m, n <= 100`
- `obstacleGrid[i][j]` is `0` or `1`

### Examples

```text
Input: obstacleGrid = [[0,0,0],[0,1,0],[0,0,0]]
Output: 2
Explanation: There is one obstacle in the middle of the 3x3 grid above.
There are two ways to reach the bottom-right corner:
1. Right -> Right -> Down -> Down
2. Down -> Down -> Right -> Right
```

```text
Input: obstacleGrid = [[0,1],[0,0]]
Output: 1
```

## Approach

### From Obstacle-Free (62) to Obstacles: Just One Extra Rule

Without obstacles, Unique Paths (LeetCode 62) is purely a binomial coefficient `C(m+n-2, m-1)`. Adding obstacles breaks the closed-form combinatorics, bringing us back to DP: `dp[i][j] = number of paths reaching (i, j)`.

Handling obstacles requires only a single rule: **an obstacle cell always has `dp = 0`**. From this single invariant, every "seemingly special" case falls out automatically:

| Seemingly Special Case | What Actually Happens |
| ---- | ---- |
| Predecessor is an obstacle | That term in `top + left` is `0`, and adding `0` means no contribution from that direction |
| First row / first column | `top` or `left` is treated as `0`, reducing to a single-predecessor addition |
| Start cell is an obstacle | `dp[0][0]` stays `0`, propagating `0` across the entire table so the answer is naturally `0` |
| End cell is an obstacle | Same: `dp[m-1][n-1] = 0`, no early return required |

### Dead Code in the First Draft: Branching for Semantics You Already Get for Free

The first draft was correct, but its transition had four branches: checking whether the cell above or to the left was an obstacle, plus an extra `if/else` on the first row and column ("set to `0` if predecessor is `0`, else inherit"). Checking each branch line-by-line reveals that every single one collapses to `dp[i][j] = top + left`:

- "Predecessor is an obstacle, take the other side" ⟷ `0 + other side`;
- "Set to `0` if predecessor `dp` is `0`, else inherit" ⟷ `dp[i][j] = dp[i][j-1]` directly (`0` inherits `0`);
- Both predecessors are obstacles ⟷ `0 + 0`.

Initializing obstacles to `dp = 0` already encodes "unreachable" directly into the numbers, so transitions only need to add without re-interpreting obstacles. Both versions behave identically (verified across 200 random grids), while the simplified version cuts over 10 lines and 4 branch points—the fewer branches in DP code, the fewer places for bugs to hide.

### Complexity Analysis

- Time Complexity: `O(m * n)` — one addition per cell
- Space Complexity: `O(m * n)`; a row-by-row rolling array (`dp[j] += dp[j-1]`) compresses this to `O(n)`

## Implementation

```python
class Solution:
    def uniquePathsWithObstacles(self, obstacleGrid: list[list[int]]) -> int:
        m, n = len(obstacleGrid), len(obstacleGrid[0])
        # dp[i][j] = number of paths reaching (i, j); obstacles stay 0, so adding 0 means unreachable from that direction
        dp = [[0] * n for _ in range(m)]
        for i in range(m):
            for j in range(n):
                if obstacleGrid[i][j] == 1:
                    continue  # Obstacle: keep 0 (if start/end is an obstacle, answer is naturally 0)
                if i == 0 and j == 0:
                    dp[i][j] = 1  # Reachable start cell has exactly 1 path
                    continue
                top = dp[i - 1][j] if i > 0 else 0
                left = dp[i][j - 1] if j > 0 else 0
                dp[i][j] = top + left
        return dp[m - 1][n - 1]
```

### Code Walkthrough

- `continue` keeps obstacle cells at their initialized `0`—the only statement in the entire solution that "knows" about obstacles;
- `top` and `left` use conditional expressions for out-of-bounds directions, eliminating separate branches for the first row and column;
- No early `return 0` is needed when the start cell is an obstacle: `dp[0][0] = 0` propagates cleanly through the whole table;
- For a 1D rolling-array version, use `dp[j] = 0 if grid[i][j] else dp[j] + dp[j-1]`, remembering to reset the first column when blocked by an obstacle.

## Test Cases

Covers official examples, `1x1`, blocked start/end cells, single-row/single-column mid-blockers, obstacle-free combinatorial reduction, a wall with a single gap, and random obstacle grids verified by brute-force DFS:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.uniquePathsWithObstacles([[0, 0, 0], [0, 1, 0], [0, 0, 0]]) == 2
    assert solution.uniquePathsWithObstacles([[0, 1], [0, 0]]) == 1
    # Edge cases: 1x1 (including start cell as obstacle)
    assert solution.uniquePathsWithObstacles([[0]]) == 1
    assert solution.uniquePathsWithObstacles([[1]]) == 0
    # Single row / single column: an obstacle in the middle blocks the whole path
    assert solution.uniquePathsWithObstacles([[0, 0, 0]]) == 1
    assert solution.uniquePathsWithObstacles([[0, 1, 0]]) == 0
    assert solution.uniquePathsWithObstacles([[0], [1], [0]]) == 0
    # End cell is an obstacle: still 0 even one step away (e.g., small grids like [[0,1]])
    assert solution.uniquePathsWithObstacles([[0, 0], [0, 1]]) == 0
    assert solution.uniquePathsWithObstacles([[0, 1]]) == 0
    # No obstacles reduces to combinations: 3x3 = C(4,2) = 6
    assert solution.uniquePathsWithObstacles([[0, 0, 0], [0, 0, 0], [0, 0, 0]]) == 6
    # Wall with only one gap: all paths are forced through the same column
    assert solution.uniquePathsWithObstacles([[0, 0, 0], [1, 1, 0], [0, 0, 0]]) == 1
    # Random obstacle grids (expected values verified via brute-force DFS path counting)
    assert solution.uniquePathsWithObstacles([[0, 0, 1, 0], [0, 1, 0, 0], [0, 0, 0, 0]]) == 1
    assert solution.uniquePathsWithObstacles([[0, 0], [1, 0], [0, 0], [0, 0]]) == 1
```

## Summary

- Obstacle DP needs only one rule: keep obstacle cells at `dp = 0` and let addition handle the rest—blocked predecessors, grid boundaries, and blocked start/end cells are all absorbed by adding `0`;
- The four-branch first draft and the one-line simplified transition behave identically: any check already guaranteed by initialization semantics is dead code, and flatter DP code is less error-prone;
- Small "end-is-obstacle" grids like `[[0,1]]` are worth keeping in the test suite—they simultaneously pin down the start branch, the final cell read, and obstacle propagation.
