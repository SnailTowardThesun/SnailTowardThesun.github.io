---
lang: en
author: SnailTowardThesun
title: "LeetCode No.221: Maximal Square"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming, Matrix]
---

> 221 is a classic introduction to 2D DP: anchor each square by its bottom-right corner—the largest side length achievable at a cell is governed by the minimum of its left, top, and top-left neighbors, because `min` guarantees all three sides are long enough simultaneously.

## Problem

LeetCode 221. Maximal Square

Difficulty: **Medium**

Given an `m x n` binary `matrix` filled with `'0'`s and `'1'`s, find the largest square containing only `'1'`s and return its area.

Constraints: `1 <= m, n <= 300`, and `matrix[i][j]` is `'0'` or `'1'`.

### Examples

```text
Input: matrix = [["1","0","1","0","0"],
               ["1","0","1","1","1"],
               ["1","1","1","1","1"],
               ["1","0","0","1","0"]]
Output: 4
Explanation: There is a 2x2 square of '1's (e.g., rows 3-4, columns 3-4) with area 4.

Input: matrix = [["0","1"],["1","0"]]
Output: 1
Explanation: The largest square of '1's has side length 1, so the area is 1.

Input: matrix = [["0"]]
Output: 0
```

## Approach

**2D Dynamic Programming** (`O(m·n)` time, `O(m·n)` space)—define the state anchored at the **bottom-right corner**.

### State: Anchor at the Bottom-Right Corner, Turn "Find a Square" into "Count Side Length"

- `f[i+1][j+1]`: the side length of the largest all-`'1'` square whose **bottom-right corner** is `matrix[i][j]`.
- Padding `f` with an extra row and column of `0`s acts as **sentinels**, eliminating special boundary checks.
- When `matrix[i][j] == '0'`, `f` stays `0`—it cannot end any square.

### Transition: `min` of Three Neighbors

When `matrix[i][j] == '1'`:

```text
f[i+1][j+1] = min(f[i][j], f[i][j+1], f[i+1][j]) + 1
```

Intuition: if you remove the bottom-right cell from a square of side length `k`, you are left with **three** overlapping squares of side length `k-1` anchored at the top-left, top, and left neighbors. All three directions must reach at least `k-1` for the new square to grow to `k`, hence `min(...) + 1`. Whichever side is shortest caps the square size.

### Tracing the `f` Table on Example 1

```text
matrix:            f:
1 0 1 0 0          1 0 1 0 0
1 0 1 1 1          1 0 1 1 1
1 1 1 1 1    →     1 1 1 2 2
1 0 0 1 0          1 0 0 1 0
```

The key cell is row 3, column 4: its top-left, top, and left neighbors are `1, 1, 1`, so `min + 1 = 2`—the square grows to side length 2 here for the first time, and the cell to its right likewise gets `2`. With `max(f) = 2`, the area is `2² = 4`.

### Complexity Analysis

- **Time Complexity**: `O(m·n)`, `O(1)` transition per cell.
- **Space Complexity**: `O(m·n)`; since transitions only reference the previous row, a rolling array can optimize this to `O(n)`.

## Implementation

```python
class Solution:
    def maximalSquare(self, matrix: list[list[str]]) -> int:
        m, n = len(matrix), len(matrix[0])
        # Pad f with an extra row and column of 0s as sentinels;
        # f[i+1][j+1] stores the max side length ending at (i, j)
        f = [[0] * (n + 1) for _ in range(m + 1)]
        for i, row in enumerate(matrix):
            for j, ch in enumerate(row):
                if ch == "1":
                    # Constrained by the smallest of top-left, top, and left;
                    # all three must reach k-1 to expand to k
                    f[i + 1][j + 1] = min(f[i][j], f[i][j + 1], f[i + 1][j]) + 1
        return max(map(max, f)) ** 2
```

### Code Walkthrough

- **Sentinel row and column**: allocating `f` as `(m+1) x (n+1)` initialized to `0` naturally represents "no `1`s outside the boundary," so the first row and column use the exact same transition with zero `if i == 0` branches.
- **Why `min` instead of `max`**: a square requires all four sides to be intact; whichever of the three neighbors is smallest becomes the bottleneck—the classic weakest-link rule.
- **Squaring at the end**: `f` stores side lengths, so `max(map(max, f)) ** 2` finds the global maximum side length and squares it; an all-`'0'` matrix keeps `f` all zero and returns `0`.
- **String characters, not integers**: `matrix[i][j]` holds `'1'`/`'0'` strings, so check `== "1"` directly without converting to `int`.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()
    # Official example 1: 2x2 square, area 4
    assert (
        solution.maximalSquare(
            [["1", "0", "1", "0", "0"], ["1", "0", "1", "1", "1"], ["1", "1", "1", "1", "1"], ["1", "0", "0", "1", "0"]]
        )
        == 4
    )
    # Official example 2: side length 1, area 1
    assert solution.maximalSquare([["0", "1"], ["1", "0"]]) == 1
    # Official example 3: all 0s, area 0
    assert solution.maximalSquare([["0"]]) == 0
    # All-1 3x3 matrix: side length 3, area 9
    assert solution.maximalSquare([["1"] * 3 for _ in range(3)]) == 9
    # Single row: max side length 1
    assert solution.maximalSquare([["1", "1", "1"]]) == 1
    # Single column: max side length 1
    assert solution.maximalSquare([["1"], ["1"]]) == 1
    # Diagonal 1s: non-adjacent, area 1
    assert solution.maximalSquare([["1", "0"], ["0", "1"]]) == 1
```

## Summary

1. The core of "Maximal Square" is anchoring the DP state at the **bottom-right corner**: `f = min(top-left, top, left) + 1`, where `min` enforces that all three directions support expansion.
2. Adding a sentinel row and column of zeros lets boundary cells share the exact same transition as interior cells with zero special cases.
3. Related problems: 85 (Maximal Rectangle) builds row histograms + monotonic stacks on top of this idea, and 1277 (Count Square Submatrices with All Ones) uses the exact same `f` table—learn to count squares first, then rectangles.
