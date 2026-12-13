---
lang: en
author: SnailTowardThesun
title: "LeetCode No.120: Triangle"
categories: LeetCode
tags: [Medium, Dynamic Programming, Grid, Top 150]
---

> Row `i` of a triangle depends only on row `i-1`, so a rolling array takes just `O(n)` space. Path counting, minimum path sum, and Pascal's triangle all share this same transition skeleton—only the combining operator (`min`, addition, etc.) changes.

## Problem

LeetCode 120. Triangle

Difficulty: **Medium**

Given a `triangle` array, return the minimum path sum from top to bottom. For each step, you may move to an **adjacent number** of the row below—more formally, if you are on index `i` on the current row (`triangle[row][i]`), you may move to either index `i` or index `i + 1` on the next row.

Constraints:

- `1 <= triangle.length <= 200`
- `0 <= triangle[i].length < triangle.length` (row `0` has `1` element, row `i` has `i + 1` elements)
- `-10^4 <= triangle[i][j] <= 10^4`
- Follow up: use only `O(n)` extra space

### Examples

```text
Input: triangle = [[2],[3,4],[6,5,7],[4,1,8,3]]
Output: 11
Explanation: The minimum path sum from top to bottom is 2 + 3 + 5 + 1 = 11.
```

```text
Input: triangle = [[-10]]
Output: -10
```

## Approach

### State and Transition: A Grid DP with Tapered Edges

Let `dp[i][j]` be the minimum path sum from the top down to `(i, j)`. Compared with a full-grid minimum path sum (LeetCode 64), everything unique about a triangle lies along its **two edges**:

- **Left edge** (`j == 0`): can only arrive from directly above (`dp[i-1][0]`)—there is no upper-left neighbor;
- **Right edge** (`j == i`): can only arrive from upper-left (`dp[i-1][j-1]`)—there is no cell directly above;
- **Interior**: `dp[i][j] = min(dp[i-1][j-1], dp[i-1][j]) + triangle[i][j]`.

The answer is not a single bottom-right cell, but the **minimum across the entire last row**—any bottom-row cell is a valid endpoint, unlike a full grid with a fixed destination.

### Bottom-Up: Another Formulation That Saves Space for Free

Working upward from the second-to-last row: `dp[j] = min(dp[j], dp[j+1]) + triangle[i][j]`. This brings two advantages: both edge-boundary branches disappear (every cell naturally has two valid children below it), and space drops to a `O(n)` 1D array. This post presents the top-down DP code (whose boundary branches are more transparent for comparison), with the bottom-up version noted here.

### Anti-Greedy Trap: Small Numbers Can Lead You into a Pit

Consider `[[1],[2,100],[100,100,1]]`: greedily picking `2` (the smaller option) on row 1 forces you to step on `100` afterward, yielding `103`; the optimal `102` goes through the larger `100` on row 1 first. Local optima and global optima diverge sharply here—a test case well worth keeping on hand.

### Complexity Analysis

- Time Complexity: `O(n^2)` — where `n` is the number of rows (`n(n+1)/2` total elements)
- Space Complexity: `O(n^2)`, reducible to `O(n)` with a rolling array

## Implementation

```python
class Solution:
    def minimumTotal(self, triangle: list[list[int]]) -> int:
        n = len(triangle)
        dp = [[0] * i for i in range(1, n + 1)]
        for i in range(n):
            if i == 0:
                dp[0][0] = triangle[0][0]
                continue
            for j in range(i + 1):
                if j == 0:  # Left edge: can only come from directly above
                    dp[i][j] = dp[i - 1][j] + triangle[i][j]
                elif j == i:  # Right edge: can only come from upper-left
                    dp[i][j] = dp[i - 1][j - 1] + triangle[i][j]
                else:  # Interior: take the better of upper-left and directly above
                    dp[i][j] = min(dp[i - 1][j - 1], dp[i - 1][j]) + triangle[i][j]

        return min(dp[n - 1])


def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.minimumTotal([[2], [3, 4], [6, 5, 7], [4, 1, 8, 3]]) == 11  # 2+3+5+1
    assert solution.minimumTotal([[-10]]) == -10
    # Edge cases: single row / two rows
    assert solution.minimumTotal([[5]]) == 5
    assert solution.minimumTotal([[1], [2, 3]]) == 3
    # Anti-greedy: picking smaller 2 on row 1 yields 103; optimal 102 goes via larger 100
    assert solution.minimumTotal([[1], [2, 100], [100, 100, 1]]) == 102
    # Negative numbers (constraints allow -10^4): must take true min without 0-init pollution
    assert solution.minimumTotal([[-1], [-2, -3]]) == -4
    assert solution.minimumTotal([[1], [-5, -4]]) == -4
    # Uniform values: all paths have the same sum
    assert solution.minimumTotal([[3], [3, 3], [3, 3, 3]]) == 9
    # Random triangle (expected value verified via brute-force all-path DFS)
    assert solution.minimumTotal([[1], [-7, 6], [8, -4, 3], [-6, -1, -9, -4]]) == -19
```

### Code Walkthrough

- `dp` is allocated in a triangular shape (`i` columns on row `i` in 1-based terms), avoiding wasted rectangular padding;
- The two edge branches are the only difference from full-grid DP—the left edge lacks an upper-left predecessor and the right edge lacks an upper predecessor, each reducing to a single addition;
- The final answer is `min(dp[n-1])` rather than a fixed single cell;
- All expected values were verified by brute-force all-path DFS, including negative-number cases that guard against the classic bug of polluting `min` with `0`-initialized cells.

## Summary

- A triangle is a grid DP with tapered edges: the left edge checks directly above, the right edge checks upper-left, interior cells take `min`, and the answer is the `min` of the bottom row;
- A bottom-up implementation eliminates all boundary branches and compresses space to `O(n)`—both versions are worth writing once to feel the difference;
- Anti-greedy and negative-number cases are essential tests for minimum-path problems: the first verifies both predecessors are compared, and the second guards against `0`-initialization pollution in `min`.
