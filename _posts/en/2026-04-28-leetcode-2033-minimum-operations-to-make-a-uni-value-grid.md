---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2033: Minimum Operations to Make a Uni-Value Grid"
categories: LeetCode
tags: [Medium, Matrix, Sorting]
---

> Aligning all elements to a single value reduces to minimizing Manhattan distance to the median—a classic application of statistics in algorithms.

## Problem

LeetCode 2033. Minimum Operations to Make a Uni-Value Grid

Difficulty: **Medium**

You are given a 2D integer grid `grid` where `grid[i][j]` is the value at row `i` and column `j`.

In one operation, you can add `x` to or subtract `x` from any element in `grid` any number of times (including zero):
- If `grid[i][j] >= x`, you can decrease `grid[i][j]` by `x`
- If `grid[i][j] <= x`, you can increase `grid[i][j]` by `x`

Return the minimum number of operations to make the grid uni-value (every element equal). If it is not possible, return `-1`.

### Examples

```
Example 1:
Input: grid = [[2,4],[6,8]], x = 2
Output: 4
Explanation:
We can make every element equal to 4 using the following operations:
- grid[0][0]: add 2 twice from 2 -> 4 (2 operations)
- grid[0][1]: subtract 2 zero times from 4 -> 4 (0 operations)
- grid[1][0]: subtract 2 once from 6 -> 4 (1 operation)
- grid[1][1]: subtract 2 twice from 8 -> 4 (2 operations)
Total: 4 operations
```

```
Example 2:
Input: grid = [[1,2],[3,4]], x = 2
Output: -1
Explanation: 1%2=1, 2%2=0, 3%2=1, 4%2=0, so the elements cannot be unified.
```

## Approach

This is a classic **median greedy** problem. The core idea is that adjusting all elements to the median minimizes the total number of operations.

### Core Idea

1. **Feasibility Check**: Every element must leave the same remainder modulo `x`; otherwise they can never become equal, so return `-1`.
2. **Flatten and Sort**: Flatten the 2D grid into a 1D array and sort it.
3. **Pick the Median**: The median is the optimal target value that minimizes total operations.
4. **Compute Total Operations**: Sum the distances from all elements to the median and divide by `x`.

### Why Choose the Median?

It is a classic mathematical result that **the median minimizes the sum of absolute deviations**:

> On a number line, the sum of absolute distances from all points to the median is minimal.

**Intuition**:
- Choosing a target smaller than the median forces the points on the right to move farther.
- Choosing a target larger than the median forces the points on the left to move farther.
- The median balances the total movement across both sides.

### Feasibility Check Principle

Since each element can only change by multiples of `x`, all elements must belong to the same **congruence class modulo x**. That is:

```
grid[i][j] = k * x + r
```

where `r` is the remainder (`0 <= r < x`). For all elements to reach the same value, they must share the same remainder `r`.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int minOperations(vector<vector<int>>& grid, int x) {
        int m = grid.size();
        int n = grid[0].size();

        int t = grid[0][0] % x;

        vector<int> container(m*n, 0);
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] % x != t) {
                    return -1;
                }
                container[i*n+j] = grid[i][j];
            }
        }

        sort(container.begin(), container.end());
        int median = container[m * n / 2];

        int ret = 0;
        for (auto i : container) {
            ret += abs(i - median);
        }

        return ret / x;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Feasibility check** (lines 10-18): Traverse the grid and verify every element has the same remainder modulo `x` as the first element.
2. **Flatten storage** (lines 12, 17): Store the 2D grid elements in a 1D array in row-major order.
3. **Sort and find median** (lines 20-21): Sort the array and pick the middle element as the median.
4. **Count operations** (lines 23-26): Accumulate the distances from each element to the median, then divide by `x`.

### Complexity Analysis

- **Time Complexity**: O(m * n * log(m * n)), dominated by sorting.
- **Space Complexity**: O(m * n), to store the flattened array.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2033) {
    Solution s;
    auto grid = vector<vector<int>> {{2,4},{6,8}};
    auto x = 2;
    auto ret = s.minOperations(grid, x);
    EXPECT_EQ(4, ret);
}
```
{% endraw %}

## Summary

The core steps for this problem are:
1. **Modular feasibility check**: All elements must be congruent modulo `x` to be unified.
2. **Median greedy strategy**: Targeting the median minimizes total operations.
3. **Operation count**: Divide the sum of absolute differences by `x` to get the final answer.

By sorting and picking the median, the problem is solved cleanly in O(m * n * log(m * n)) time—a neat showcase of mathematical reasoning in algorithm design.
