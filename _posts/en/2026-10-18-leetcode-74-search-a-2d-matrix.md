---
lang: en
author: SnailTowardThesun
title: "LeetCode No.74: Search a 2D Matrix"
categories: LeetCode
tags: [Medium, Matrix, Binary Search]
---

> When each row is sorted and its first element exceeds the previous row's last element, a 2D matrix behaves like a flattened sorted 1D array; binary searching rows first and columns second is equally clean.

## Problem

LeetCode 74. Search a 2D Matrix

Difficulty: **Medium**

You are given an `m x n` integer matrix `matrix` with the following two properties:

- Each row is sorted in non-decreasing order.
- The first integer of each row is greater than the last integer of the previous row.

Given an integer `target`, return `true` if `target` is in `matrix` or `false` otherwise.

### Examples

```
Input: matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 3
Output: true

Input: matrix = [[1,3,5,7],[10,11,16,20],[23,30,34,60]], target = 13
Output: false
```

## Approach

### Binary Search on Rows + Binary Search on Columns

Because rows are strictly ordered globally, `target` can only appear in a single candidate row if it exists:

1. **Locate the row**: Binary search by comparing `target` against the first and last element of `matrix[mid]`:
   - `target < matrix[mid].front()`: `target` can only be in an upper row.
   - `target > matrix[mid].back()`: `target` can only be in a lower row.
   - Otherwise, `mid` is the candidate row.
2. **Search within the row**: Run standard binary search on the candidate row.

### Complexity Analysis

- **Time Complexity**: `O(log m + log n)`.
- **Space Complexity**: `O(1)`.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    bool searchMatrix(vector<vector<int>>& matrix, int target) {
        if (matrix.empty() || matrix[0].empty()) {
            return false;
        }

        int top = 0;
        int bottom = static_cast<int>(matrix.size()) - 1;
        int targetRow = -1;

        // First binary search: use each row's first and last elements to locate the only row that can contain target.
        while (top <= bottom) {
            int mid = top + (bottom - top) / 2;
            if (target < matrix[mid].front()) {
                bottom = mid - 1;
            } else if (target > matrix[mid].back()) {
                top = mid + 1;
            } else {
                targetRow = mid;
                break;
            }
        }

        if (targetRow == -1) {
            return false;
        }

        // Second binary search: search for target within the sorted row.
        int left = 0;
        int right = static_cast<int>(matrix[targetRow].size()) - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (matrix[targetRow][mid] == target) {
                return true;
            }

            if (matrix[targetRow][mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return false;
    }
};
```
{% endraw %}

### Code Walkthrough

- Locating the candidate row via binary search preserves logarithmic time without scanning row endpoints linearly.
- The selected row satisfies `front <= target <= back`, covering boundary hits cleanly.
- The second pass is a standard closed-interval binary search, identical to searching a 1D sorted array.

## Test Cases

{% raw %}
```cpp
TEST(Top150, 74) {
    Solution s;
    vector<vector<int>> matrix{{1, 3, 5, 7},
                               {10, 11, 16, 20},
                               {23, 30, 34, 60}};
    EXPECT_TRUE(s.searchMatrix(matrix, 3));
    EXPECT_TRUE(s.searchMatrix(matrix, 1));
    EXPECT_TRUE(s.searchMatrix(matrix, 60));
    EXPECT_FALSE(s.searchMatrix(matrix, 13));
    EXPECT_FALSE(s.searchMatrix(matrix, 0));
}
```
{% endraw %}

## Summary

1. Global row-major ordering allows binary searching rows directly.
2. Row binary search checks row bounds (`front`/`back`), while column binary search checks `mid`; the two passes are independent.
3. Total time `O(log m + log n)` equals `O(log(mn))` on the flattened matrix.
