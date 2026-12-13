---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1260: Shift 2D Grid"
categories: LeetCode
tags: [Easy, Matrix, Simulation]
---

> A cyclic shift on a 2D grid is equivalent to flattening the matrix into 1D, rotating the array, and reshaping it back in row-major order—dimensionality reduction is a go-to trick for grid shifts.

## Problem

LeetCode 1260. Shift 2D Grid

Difficulty: **Easy**

Given a 2D `grid` of size `m x n` and an integer `k`, each shift moves every element one step to the right: elements in each row shift right by one position, the last element of a row moves to the beginning of the next row, and the last element of the last row moves to the beginning of the first row. Return the 2D grid after applying `k` shift operations.

### Examples

```
Example 1:
Input: grid = [[1,2,3],[4,5,6],[7,8,9]], k = 1
Output: [[9,1,2],[3,4,5],[6,7,8]]

Example 2:
Input: grid = [[1,2,3],[4,5,6],[7,8,9]], k = 9
Output: [[1,2,3],[4,5,6],[7,8,9]]
Explanation: m*n = 9, so k = 9 shifts a full cycle and returns the grid to its original state.
```

## Approach

### Flatten + Rotate + Reshape

Shifting the entire 2D grid to the right is fundamentally equivalent to laying out all elements in **row-major** order into a 1D sequence and performing a cyclic right rotation.

Steps:

1. Flatten the `m × n` grid in row-major order into a 1D vector `container`.
2. Compute the effective shift `step = k % (m * n)`, since full cycles wrap around via modulo.
3. Move the last `step` elements of `container` to the front (right-shifting by `step` positions) to build `helper`:
   `helper = container[end-step, end) + container[begin, end-step)`.
4. Reshape `helper` back into an `m`-row by `n`-column 2D grid and return it.

### Complexity Analysis

- **Time Complexity**: O(m × n), iterating over all elements a constant number of times.
- **Space Complexity**: O(m × n), for the auxiliary arrays used during flattening and rotation.

## Implementation

```cpp
class Solution {
   public:
    vector<vector<int>> shiftGrid(vector<vector<int>>& grid, int k) {
        int m = grid.size();
        int n = grid[0].size();
        vector<int> container;
        for (const auto& row : grid) {
            for (int v : row) {
                container.push_back(v);
            }
        }

        int step = k % (m * n);
        vector<int> helper;
        helper.insert(helper.end(), container.end() - step, container.end());
        helper.insert(helper.end(), container.begin(), container.end() - step);

        vector<vector<int>> result;
        for (int i = 0; i < m; i++) {
            vector<int> tmp;
            for (int j = 0; j < n; j++) {
                tmp.push_back(helper[i * n + j]);
            }
            result.push_back(tmp);
        }

        return result;
    }
};
```

### Code Walkthrough

- `step = k % (m * n)`: shifting is periodic, returning to the original state every `m*n` operations, so taking the remainder suffices.
- `container.end() - step` marks the rotation pivot, and two `insert` calls move the tail to the front.
- When reshaping, `helper[i * n + j]` maps the 1D index back to 2D coordinates.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1260) {
    Solution s;

    // Basic case
    auto grid1 = vector<vector<int>>{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    auto expected1 = vector<vector<int>>{{9, 1, 2}, {3, 4, 5}, {6, 7, 8}};
    EXPECT_EQ(s.shiftGrid(grid1, 1), expected1);

    // k equals m*n: shifts a full cycle back to original
    auto grid2 = vector<vector<int>>{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    auto expected2 = vector<vector<int>>{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}};
    EXPECT_EQ(s.shiftGrid(grid2, 9), expected2);

    // Edge case: single element, any large k reduces to 0
    auto grid3 = vector<vector<int>>{{1}};
    auto expected3 = vector<vector<int>>{{1}};
    EXPECT_EQ(s.shiftGrid(grid3, 100), expected3);

    // k = 0: unchanged
    auto grid4 = vector<vector<int>>{{3, 8, 1, 9}, {19, 7, 2, 5}, {4, 6, 11, 10}, {12, 0, 21, 13}};
    EXPECT_EQ(s.shiftGrid(grid4, 0), grid4);
}
```
{% endraw %}

## Summary

The key to this problem is treating the 2D grid as a 1D circular array, eliminating full cycles with modulo, and implementing a cyclic right shift by placing the tail before the head. Key takeaways:

1. Three-step pipeline: flatten → rotate (with modulo) → reshape;
2. `step = k % (m * n)` avoids redundant shifts;
3. Map 1D indices back to 2D structure via `i * n + j`.
