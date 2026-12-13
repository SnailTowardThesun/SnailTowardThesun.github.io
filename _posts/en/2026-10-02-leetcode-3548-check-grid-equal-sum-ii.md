---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3548: Equal Sum Grid Partition II"
categories: LeetCode
tags: [Hard, Matrix, Hash Table]
---

> Partition the grid into two parts with equal sums, allowing at most one cell to be removed from one part. Key formula: `2s = total` with no removal, and `2s - total = x` when removing `x`, checked in O(1) via a hash set.

## Problem

LeetCode 3548. Equal Sum Grid Partition II

Difficulty: **Hard**

You are given an `m × n` matrix `grid` of positive integers. Determine whether it is possible to make one horizontal or vertical cut to partition the grid into two sections such that:
- Both sections are non-empty.
- The sums of elements in both sections are equal, or become equal after removing at most one cell from one of the sections.
- After removing a cell, the remaining part of that section stays connected.

### Examples

```
Example 1:
Input: grid = [[5, 5, 6, 2, 2, 2]]
Output: true
Explanation: Make a vertical cut after the 1st column and remove the first 2 from the right part so its sum equals the left part (5+5=...).

Example 2:
Input: grid = [[1, 1], [1, 1]]
Output: true
Explanation: Cut horizontally or vertically; both parts have equal sums (no removal needed).
```

## Approach

### Sum Formula + Hash Set

Let the total sum be `total` and the sum of the first part be `s`:
- Without removing any cell: `s = total - s` → `2s - total = 0`
- Removing cell `x` from the first part: `s - x = total - s` → `2s - total = x`

While traversing the first part, record visited cell values in a hash set (pre-insert `0` to cover the no-removal case). At each split point, compute `x = 2s - total`; if `x` is in the set, the cut is valid.

We need to consider four cases: a horizontal cut removing from the upper/lower half, and a vertical cut removing from the left/right half. Each case traverses the grid in a different direction.

**Connectivity constraint**: When a section is a single row or single column, only its endpoints can be removed; when it has multiple rows and multiple columns, any cell can be removed while keeping the section connected.

### Complexity Analysis

- **Time Complexity**: O(m × n), traversing the grid once for each of the four cases.
- **Space Complexity**: O(m × n) for the hash set.

## Implementation

```cpp
class Solution {
   public:
    bool canPartitionGrid(vector<vector<int>>& grid) {
        int rows = grid.size();
        int cols = grid[0].size();

        long long total = 0;
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                total += grid[i][j];

        // Horizontal cut, removing from the upper part
        auto check_horizontal = [&]() {
            unordered_set<long long> s;
            s.insert(0);
            long long sum = 0;
            for (int i = 0; i < rows - 1; i++) {
                for (int j = 0; j < cols; j++) {
                    sum += grid[i][j];
                    s.insert(grid[i][j]);
                }
                long long x = 2 * sum - total;
                if (s.count(x)) {
                    int r = i + 1, c = cols;
                    if (x == 0) return true;
                    if (r == 1 && c > 1) {
                        if (grid[0][0] == x || grid[0][c-1] == x) return true;
                    } else if (c == 1 && r > 1) {
                        if (grid[0][0] == x || grid[i][0] == x) return true;
                    } else {
                        return true;
                    }
                }
            }
            return false;
        };

        // Similarly implement check_vertical, check_horizontal_lower, and check_vertical_right
        // ... (see source file for the complete code)

        if (check_horizontal()) return true;
        // ... the other three cases
        return false;
    }
};
```

### Code Walkthrough

- `x = 2 * sum - total`: Equals `0` when no cell is removed (pre-inserted into the set), and equals the removed cell's value otherwise.
- Connectivity: Only endpoints can be removed in a single row/column; any cell can be removed when both dimensions exceed 1.
- Four traversal directions cover all combinations of cut orientation and removal side.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3548) {
    Solution s;
    auto eg = vector<vector<int>>{{5, 5, 6, 2, 2, 2}};
    EXPECT_EQ(true, s.canPartitionGrid(eg));
}
```
{% endraw %}

## Summary

The core of this problem is converting "partition + remove one cell" into an algebraic equation:

1. No removal: `2s = total`; removing `x`: `2s - total = x`;
2. Record seen elements in a hash set to check if `x` exists in O(1);
3. Handle all four cut directions along with the endpoint connectivity constraint for single rows/columns.
