---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2609: Construct Product Matrix"
categories: LeetCode
tags: [Medium, Matrix, Prefix Sum]
---

> A 2D version of "Product of Array Except Self": flatten the matrix mentally, store suffix products directly in the result matrix, and multiply by prefix products in O(1) extra space.

## Problem

LeetCode 2609. Construct Product Matrix

Difficulty: **Medium**

Given a 0-indexed 2D integer matrix `grid` of size `m × n`, define the product matrix where each element at `(i, j)` is the product of all elements in `grid` except `grid[i][j]`, modulo `12345`. Return the resulting product matrix of the same size.

### Examples

```
Input: grid = [[1,2],[3,4]]
Output: Matrix where each cell is the product of all other elements mod 12345
- (0,0): 2×3×4 = 24
- (0,1): 1×3×4 = 12
- (1,0): 1×2×4 = 8
- (1,1): 1×2×3 = 6
```

## Approach

### Prefix Product × Suffix Product, Reusing the Result Matrix

Treating the matrix in row-major order as a 1D sequence of length `m × n`, the answer at each position equals `prefix_product × suffix_product` (both excluding the current element).

Two passes suffice without extra prefix/suffix arrays:
1. **First pass (bottom-right → top-left)**: Maintain a running `suffix` product; write `suffix` into `result[i][j]` first, then multiply `suffix` by `grid[i][j]`. After this pass, `result[i][j]` holds the exact suffix product for `(i, j)`.
2. **Second pass (top-left → bottom-right)**: Maintain a running `prefix` product; multiply `result[i][j]` by `prefix`, then update `prefix` by multiplying with `grid[i][j]`.

The source file also retains V1 (brute force with zero-count special cases) and V2 (explicit prefix/suffix arrays) implementations.

### Complexity Analysis

- **Time Complexity**: O(m × n).
- **Space Complexity**: O(1), excluding the output matrix.

## Implementation

```cpp
class Solution {
   public:
    vector<vector<int>> constructProductMatrix(vector<vector<int>>& grid) {
        int row = grid.size();
        int col = grid[0].size();
        const int MOD = 12345;

        vector<vector<int>> result(row, vector<int>(col, 0));

        // First pass: store suffix products
        long long suffix = 1;
        for (int i = row - 1; i >= 0; i--) {
            for (int j = col - 1; j >= 0; j--) {
                result[i][j] = static_cast<int>(suffix);
                suffix = suffix * grid[i][j] % MOD;
            }
        }

        // Second pass: multiply by prefix products
        long long prefix = 1;
        for (int i = 0; i < row; i++) {
            for (int j = 0; j < col; j++) {
                result[i][j] = static_cast<int>(result[i][j] * prefix % MOD);
                prefix = prefix * grid[i][j] % MOD;
            }
        }

        return result;
    }
};
```

### Code Walkthrough

- Storing `suffix` before multiplying by `grid[i][j]` ensures the current element is excluded from `result[i][j]`.
- Modulo `12345` is applied at every step using `long long` intermediates to prevent overflow.
- Prefix and suffix products naturally exclude the current cell without division, handling zero elements seamlessly.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2609) {
    Solution s;
    auto target = std::vector<std::vector<int>>{{10, 20}, {18, 16}, {17, 14}, {16, 9}, {14, 6}};
    auto ret = s.constructProductMatrix(target);
    EXPECT_EQ(ret.size(), 5);
}
```
{% endraw %}

## Summary

1. Flatten the matrix in row-major order so each cell equals `prefix_product × suffix_product`;
2. Reuse the output matrix to store suffix products, avoiding O(n) extra space;
3. Take modulo at every step to avoid overflow, and avoid division so zeros work naturally.
