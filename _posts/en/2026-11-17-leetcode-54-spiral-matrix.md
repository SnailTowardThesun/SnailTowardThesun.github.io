---
lang: en
author: SnailTowardThesun
title: "LeetCode No.54: Spiral Matrix"
categories: LeetCode
tags: [Medium, Matrix, Simulation]
---

> Spiral traversal can peel off layers from the outside in. When only one row or one column remains, the opposite sides coincide, so it should only be traversed once.

## Problem

LeetCode 54. Spiral Matrix

Difficulty: **Medium**

Given an `m × n` matrix `matrix`, return all elements of the matrix in clockwise spiral order.

### Examples

```
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]

Input: matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12]]
Output: [1,2,3,4,8,12,11,10,9,5,6,7]
```

## Approach

### Layer-by-Layer Recursion

1. On each layer, collect the outermost ring in clockwise order: right → down → left → up;
2. Slice out the submatrix obtained by stripping the outer ring and recurse on the inner layers until the matrix is empty.

**Two boundary checks prevent duplicate collection**:

- Skip "left" when there is only one row (`m == 1`): the bottom row and top row are the same edge, so going back left would re-collect the top row;
- Skip "up" when there is only one column (`n == 1`): the left column and right column are the same edge, so going back up would re-collect the left column.

These boundary checks handle both single-row/single-column inputs and degenerate inner layers. For example, a `3×4` matrix has a `1×2` inner layer, and a `5×3` matrix has a `3×1` inner layer. Every recursive call runs the same checks, so inner layers are never double-counted either.

### Complexity Analysis

- **Time Complexity**: `O(mn·min(m, n))` in the worst case. Collecting the elements themselves takes `O(mn)`, but each layer copies the inner submatrix and concatenates the result via `ret + do_spiral(sub)`, which must be accounted for.
- **Extra Space Complexity**: `O(mn·min(m, n))` in the worst case, excluding the output. Before the recursion unwinds, every stack frame holds its own submatrix copy, so memory usage accumulates; the call stack itself is `O(min(m, n))`.

For example, an `N × N` square matrix copies `(N - 2)²`, `(N - 4)²`, ... elements across layers, totaling `Θ(N³)`. At maximum recursion depth, outer frames still hold their submatrices. Maintaining four boundary indices over the unvisited region avoids copying submatrices and concatenating results, achieving `O(mn)` time and `O(1)` extra space.

## Implementation

```python
class Solution:
    def spiralOrder(self, matrix: list[list[int]]) -> list[int]:
        def do_spiral(matrix: list[list[int]]) -> list[int]:
            if not matrix or not matrix[0]:
                return []

            m, n = len(matrix), len(matrix[0])
            ret = []

            # 1. Right: collect the top row
            for i in range(n):
                ret.append(matrix[0][i])

            # 2. Down: collect the right column (starting from the second row)
            for i in range(1, m):
                ret.append(matrix[i][n - 1])

            # 3. Left: collect the bottom row; skip on a single row where bottom == top
            if m > 1:
                for i in range(n - 2, -1, -1):
                    ret.append(matrix[m - 1][i])

            # 4. Up: collect the left column; skip on a single column where left == right
            if n > 1:
                for i in range(m - 2, 0, -1):
                    ret.append(matrix[i][0])

            # Strip the outer ring and recurse on the inner submatrix
            sub = [row[1 : n - 1] for row in matrix[1 : m - 1]]
            return ret + do_spiral(sub)

        return do_spiral(matrix)
```

### Code Walkthrough

- Typical symptoms when boundary checks are missing: `[[1,2,3]]` becomes `[1,2,3,2,1]` (duplicate on going left), and `[[1],[2],[3]]` becomes `[1,2,3,2]` (duplicate on going up).
- "Right" and "Down" need no extra guards: for a single row, going right already collects the entire row; for a single column, going right collects the top element and going down collects the rest, which is exact.
- Extracting the inner ring is a one-liner: `[row[1:n-1] for row in matrix[1:m-1]]`, shrinking both rows and columns inward by one.
- Compared with the iterative four-boundary approach (shrinking `top`/`bottom`/`left`/`right` pointers): the recursive version is clean and intuitive, but slicing submatrices and concatenating lists adds time and space overhead; the four-boundary iterative version only updates indices without copying, running in `O(mn)` time and `O(1)` extra space.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.spiralOrder([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) == [1, 2, 3, 6, 9, 8, 7, 4, 5]
    assert solution.spiralOrder([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12]]) == [
        1, 2, 3, 4, 8, 12, 11, 10, 9, 5, 6, 7,
    ]

    # ---- Single row / single column ----
    assert solution.spiralOrder([[1, 2, 3]]) == [1, 2, 3]
    assert solution.spiralOrder([[1], [2], [3]]) == [1, 2, 3]

    # ---- Inner ring degenerates to a single column (4x3 -> 2x1; 5x3 -> 3x1) ----
    assert solution.spiralOrder([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12]]) == [
        1, 2, 3, 6, 9, 12, 11, 10, 7, 4, 5, 8,
    ]
    assert solution.spiralOrder([[1, 2, 3], [4, 5, 6], [7, 8, 9], [10, 11, 12], [13, 14, 15]]) == [
        1, 2, 3, 6, 9, 12, 15, 14, 13, 10, 7, 4, 5, 8, 11,
    ]

    # ---- Multi-layer: 4x4 with two rings ----
    assert solution.spiralOrder([[1, 2, 3, 4], [5, 6, 7, 8], [9, 10, 11, 12], [13, 14, 15, 16]]) == [
        1, 2, 3, 4, 8, 12, 16, 15, 14, 13, 9, 5, 6, 7, 11, 10,
    ]
```

The repository version also covers single-element, `2×2`, and three-layer `5×5` recursive test cases (`python/hot100/matrix/hot100_54.py`).

## Summary

1. Each layer collects elements in right → down → left → up order, and inner layers may degenerate to a single row or column.
2. The main overhead of the recursive version comes from copying submatrices and concatenating results; iterative four-boundary shrinking lowers total time to `O(mn)` and extra space to `O(1)`.
