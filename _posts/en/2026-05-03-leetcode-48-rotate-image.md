---
lang: en
author: SnailTowardThesun
title: "LeetCode No.48: Rotate Image"
categories: LeetCode
tags: [Medium, Matrix, Simulation]
---

> Rotate an image in place by transposing first and then reversing each row, avoiding any extra space allocation.

## Problem

LeetCode 48. Rotate Image

Difficulty: **Medium**

You are given an `n x n` 2D `matrix` representing an image, rotate the image by **90** degrees (clockwise).

You have to rotate the image **in-place**, which means you have to modify the input 2D matrix directly.

### Examples

```text
Example 1:
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
```

```text
Example 2:
Input: matrix = [[1,2,3,4],[5,6,7,8],[9,10,11,12],[13,14,15,16]]
Output: [[13,9,5,1],[14,10,6,2],[15,11,7,3],[16,12,8,4]]
```

Image rotation is a fundamental operation in computer graphics and image processing. This "two-step transformation" is commonly used in photo viewers, digital frames, and similar applications.

## Approach

There is a classic "two-step" solution to this problem that requires no extra storage space.

### Core Idea

1. **Diagonal Flip (Transpose)**: Swap `matrix[i][j]` and `matrix[j][i]` across the main diagonal.
2. **Row Reversal**: Reverse each row, which acts as a horizontal mirror.

### Two-Step Walkthrough

Taking the matrix from Example 1:

```text
Original matrix:
1 2 3
4 5 6
7 8 9
```

**Step 1: Diagonal Flip (Transpose)**

```text
1 4 7
2 5 8
3 6 9
```

**Step 2: Reverse Each Row**

```text
7 4 1
8 5 2
9 6 3
```

This produces the matrix rotated 90 degrees clockwise!

### Why Does This Work?

- **Diagonal Flip**: Mirrors the matrix across its main diagonal, swapping rows and columns.
- **Row Reversal**: Mirrors each row horizontally (left-to-right).
- Combining these two operations achieves a 90-degree clockwise rotation.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    void rotate(vector<vector<int>>& matrix) {
        int n = matrix.size();

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < i; j++) {
                std::swap(matrix[i][j], matrix[j][i]);
            }
        }

        for (int i = 0; i < n; i++) {
            std::reverse(matrix[i].begin(), matrix[i].end());
        }
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Get matrix size** (line 29): `n = matrix.size()`.
2. **Diagonal flip** (lines 31-35): Iterate through the lower triangle and swap `matrix[i][j]` with `matrix[j][i]`.
   - Note that the inner loop uses `j < i` to avoid swapping elements back.
3. **Reverse each row** (lines 37-39): Use `std::reverse` to reverse each row in place.

### Complexity Analysis

- **Time Complexity**: O(n²), as the entire matrix is traversed twice.
- **Space Complexity**: O(1), since the matrix is modified in place without extra space.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 48) {
    Solution s;
    auto matrix = vector<vector<int>>{{1,2,3},{4,5,6},{7,8,9}};
    s.rotate(matrix);
}
```
{% endraw %}

## Summary

The key to this problem is understanding the two-step combination of "transpose + reverse each row." It rotates the matrix in place without allocating additional memory, demonstrating how breaking a complex transformation down into simple steps leads to clean, practical algorithms.
