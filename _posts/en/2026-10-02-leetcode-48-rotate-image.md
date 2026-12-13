---
lang: en
author: SnailTowardThesun
title: "LeetCode No.48: Rotate Image"
categories: LeetCode
tags: [Medium, Matrix, Simulation]
---

> An in-place 90-degree clockwise rotation splits into two reversible operations: transpose along the main diagonal, then reverse each row—requiring no extra matrix.

## Problem

LeetCode 48. Rotate Image

Difficulty: **Medium**

Given an `n × n` 2D matrix representing an image, rotate the image by 90 degrees clockwise in-place.

### Examples

```
Input: [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
```

## Approach

### Transpose + Reverse Each Row

1. **Transpose**: Swap `matrix[i][j]` with `matrix[j][i]` along the main diagonal (traverse only one side—either the upper or lower triangle—to avoid swapping elements back).
2. **Reverse each row**: Move the `i`-th element of each row to index `n - 1 - i`.

An element originally at `(i, j)` moves to `(j, i)` after transposition, and then to `(j, n - 1 - i)` after row reversal, which is its exact position after a 90-degree clockwise rotation.

### Complexity Analysis

- **Time Complexity**: O(n²).
- **Space Complexity**: O(1).

## Implementation

Both C++ and Python use transpose + row reversal. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt48-cpp" name="lt48" checked>
  <input type="radio" id="lt48-py" name="lt48">
  <div class="lang-tab-nav">
    <label for="lt48-cpp">C++</label>
    <label for="lt48-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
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
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def rotate(self, matrix: list[list[int]]) -> None:
        n = len(matrix)

        # Traverse only the strictly upper triangle to avoid swapping twice
        for i in range(n):
            for j in range(i + 1, n):
                matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]

        for row in matrix:
            row.reverse()
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- The C++ version iterates over the strictly lower triangle, while Python iterates over the strictly upper triangle. Both ensure every off-diagonal pair is swapped once and diagonal elements stay in place.
- Both `std::reverse` and `row.reverse()` reverse each row in-place, using constant extra space.
- To rotate counter-clockwise instead, transpose first and then reverse the order of the rows (swap top and bottom rows moving inward).

## Test Cases

C++:

{% raw %}
```cpp
TEST(Daily, 48) {
    Solution s;
    auto matrix = vector<vector<int>>{{1,2,3},{4,5,6},{7,8,9}};
    s.rotate(matrix);
    const vector<vector<int>> expected{{7, 4, 1}, {8, 5, 2}, {9, 6, 3}};
    EXPECT_EQ(matrix, expected);
}
```
{% endraw %}

Python (hot100 version, including two invariant checks):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Examples ----
    m1 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    solution.rotate(m1)
    assert m1 == [[7, 4, 1], [8, 5, 2], [9, 6, 3]]

    m2 = [[5, 1, 9, 11], [2, 4, 8, 10], [13, 3, 6, 7], [15, 14, 12, 16]]
    solution.rotate(m2)
    assert m2 == [[15, 13, 2, 5], [14, 3, 4, 1], [12, 6, 8, 9], [16, 7, 10, 11]]

    # ---- Invariant: rotating 4 times (360°) restores the original matrix (5×5) ----
    m5 = [[i * 5 + j for j in range(5)] for i in range(5)]
    origin = [row[:] for row in m5]
    for _ in range(4):
        solution.rotate(m5)
    assert m5 == origin

    # ---- Invariant: rotating 2 times (180°) reverses the entire matrix ----
    m6 = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
    solution.rotate(m6)
    solution.rotate(m6)
    assert m6 == [[9, 8, 7], [6, 5, 4], [3, 2, 1]]
```

## Summary

1. A 90° clockwise rotation decomposes into a main-diagonal transpose followed by row-wise reversal.
2. Transposing over only the strictly upper or strictly lower triangle swaps each off-diagonal pair once.
3. Both steps modify the matrix in-place in O(n²) time and O(1) extra space.
