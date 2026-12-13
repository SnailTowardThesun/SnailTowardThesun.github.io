---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3546: Equal Sum Grid Partition I"
categories: LeetCode
tags: [Easy, Matrix, Prefix Sum]
---

> To check whether a horizontal or vertical cut can split a grid into equal halves, the core condition is `prefix_sum × 2 == total_sum`, accumulated row by row and column by column.

## Problem

LeetCode 3546. Equal Sum Grid Partition I

Difficulty: **Easy**

Given an `m × n` integer matrix `grid`, determine whether it can be partitioned along a row or column boundary by a single horizontal or vertical cut into two non-empty sections with equal element sums.

### Examples

```
Example 1:
Input: grid = [[54756, 54756]]
Output: true
Explanation: Cut vertically; both columns have sum 54756.

Example 2:
Input: grid = [[1, 4], [2, 3]]
Output: true
Explanation: Cut horizontally; both rows have sum 5.
```

## Approach

### Total Sum + Single-Pass Prefix Sum

1. Compute the total sum `total_sum` of the entire matrix.
2. Horizontal direction: accumulate row prefix sums; if `prefix_row_sum × 2 == total_sum` at any point, a valid horizontal cut exists.
3. Vertical direction: accumulate column prefix sums and check the same condition.
4. Helper-function variants can also use parity: if the total sum is odd, it can never be split evenly, allowing an early return.

The source file keeps three evolving versions: V1 prefix + suffix arrays, V2 total sum + single pass, and the final O(1)-space version.

### Complexity Analysis

- **Time Complexity**: O(m × n).
- **Space Complexity**: O(1), as the final version only needs accumulator variables.

## Implementation

```cpp
class Solution {
   public:
    bool canPartitionGrid(vector<vector<int>>& grid) {
        int rows = grid.size();
        int cols = grid[0].size();

        int64_t total_sum = 0;
        for (int i = 0; i < rows; i++) {
            for (int j = 0; j < cols; j++) total_sum += grid[i][j];
        }

        // Horizontal cut
        int64_t prefix_row_sum = 0;
        for (int i = 0; i < rows - 1; i++) {
            for (int j = 0; j < cols; j++) prefix_row_sum += grid[i][j];
            if (prefix_row_sum * 2 == total_sum) return true;
        }

        // Vertical cut
        int64_t prefix_col_sum = 0;
        for (int j = 0; j < cols - 1; j++) {
            for (int i = 0; i < rows; i++) prefix_col_sum += grid[i][j];
            if (prefix_col_sum * 2 == total_sum) return true;
        }

        return false;
    }
};
```

### Code Walkthrough

- Checking `× 2 == total` avoids computing suffix sums, which is the key to eliminating the suffix array.
- Notice the loop bounds `rows - 1` and `cols - 1`, ensuring both resulting sections are non-empty.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3546) {
    Solution s;
    vector<vector<int>> eg{{54756, 54756}};
    EXPECT_EQ(true, s.canPartitionGrid(eg));
}

TEST(Daily, 3546_2x2) {
    Solution s;
    vector<vector<int>> eg{{1, 4}, {2, 3}};
    EXPECT_EQ(true, s.canPartitionGrid(eg));
}
```
{% endraw %}

## Summary

1. Checking for an equal partition is equivalent to checking whether twice the prefix sum equals the total sum;
2. Check both row and column directions, with bounds excluding the last row/column;
3. An odd total sum allows early pruning.
