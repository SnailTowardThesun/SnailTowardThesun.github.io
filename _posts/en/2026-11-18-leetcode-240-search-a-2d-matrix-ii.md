---
lang: en
author: SnailTowardThesun
title: "LeetCode No.240: Search a 2D Matrix II"
categories: LeetCode
tags: [Medium, Matrix, Search]
---

> In a matrix with sorted rows and columns, the top-right corner of the remaining region is the largest element in its row and the smallest in its column. One comparison eliminates an entire row or column.

## Problem

LeetCode 240. Search a 2D Matrix II

Difficulty: **Medium**

Given an `m × n` matrix where each row is sorted in non-decreasing order from left to right and each column is sorted in non-decreasing order from top to bottom, determine whether a target value `target` exists in the matrix.

### Examples

```
Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 5
Output: true

Input: matrix = [[1,4,7,11,15],[2,5,8,12,19],[3,6,9,16,22],[10,13,14,17,24],[18,21,23,26,30]], target = 20
Output: false
```

## Approach

### Staircase Search from the Top-Right

Starting at `(0, n - 1)`, every step sits at the top-right corner of the remaining search region. All candidates to its left are no greater than it, and all candidates below it are no smaller than it.

1. If the current value is greater than `target`, the remaining values in this column are all greater than `target`, so eliminate this column and move left.
2. If the current value is less than `target`, the remaining values in this row are all less than `target`, so eliminate this row and move down.
3. If the current value equals `target`, return `true`. Going out of bounds means the remaining region is empty, so return `false`.

You can also start from the bottom-left corner: move up when greater than `target`, and move right when less than `target`.

Problem 74 additionally guarantees that the first element of each row is greater than the last element of the previous row, allowing a single binary search over the flattened row-major sequence. Here, rows and columns are sorted independently, so flattening by rows is not necessarily sorted. Row-by-row binary search still works in `O(m log(n + 1))` time. For instance, on a single-row matrix, binary search takes `O(log(n + 1))` in the worst case, whereas staircase search takes `O(n)`.

### Complexity Analysis

- **Time Complexity**: `O(m + n)`, since each step eliminates one row or one column.
- **Space Complexity**: `O(1)`.

## Implementation

```python
class Solution:
    def searchMatrix(self, matrix: list[list[int]], target: int) -> bool:
        m, n = len(matrix), len(matrix[0])
        row, col = 0, n - 1
        while row < m and col >= 0:
            value = matrix[row][col]
            if value == target:
                return True

            if value > target:
                col -= 1
            else:
                row += 1

        return False
```

### Code Walkthrough

- Loop condition `row < m and col >= 0`: walking from top-right toward bottom-left; going out of bounds means the search space is exhausted.
- The search only moves left or down, visiting at most `m + n - 1` cells. If `target` is smaller than all elements, it moves left `n` times and exits; if larger than all elements, it moves down `m` times and exits.
- Symmetric version: start at the bottom-left `(m - 1, 0)`, move up when greater and right when smaller—the logic is completely symmetric.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    mx = [[1, 4, 7, 11, 15], [2, 5, 8, 12, 19], [3, 6, 9, 16, 22], [10, 13, 14, 17, 24], [18, 21, 23, 26, 30]]
    assert solution.searchMatrix(mx, 5) is True
    assert solution.searchMatrix(mx, 20) is False

    # ---- Four corners and out-of-range ----
    assert solution.searchMatrix(mx, 1) is True   # Top-left minimum
    assert solution.searchMatrix(mx, 30) is True  # Bottom-right maximum
    assert solution.searchMatrix(mx, 0) is False  # Smaller than minimum
    assert solution.searchMatrix(mx, 31) is False  # Larger than maximum

    # ---- Single row / single column / single element ----
    assert solution.searchMatrix([[1, 3, 5]], 5) is True
    assert solution.searchMatrix([[1, 3, 5]], 4) is False
    assert solution.searchMatrix([[1], [3], [5]], 3) is True
    assert solution.searchMatrix([[1]], 1) is True
```

## Summary

Starting from the top-right or bottom-left corner, each comparison eliminates one row or one column. Staircase search runs in `O(m + n)` time and `O(1)` extra space.
