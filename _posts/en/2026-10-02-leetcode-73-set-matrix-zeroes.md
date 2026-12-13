---
lang: en
author: SnailTowardThesun
title: "LeetCode No.73: Set Matrix Zeroes"
categories: LeetCode
tags: [Medium, Matrix, Hash Table]
---

> Use the first row to record which columns should be zeroed, and the first column to record which rows should be zeroed. Since both share the top-left corner, track whether the first row and first column originally contained a zero with two separate booleans.

## Problem

LeetCode 73. Set Matrix Zeroes

Difficulty: **Medium**

Given an `m × n` integer matrix, if an element is `0`, set its entire row and column to `0`'s. You must do it in place, and the follow-up asks for a constant extra space solution.

### Examples

```
Input: [[1,1,1],[1,0,1],[1,1,1]]
Output: [[1,0,1],[0,0,0],[1,0,1]]
```

## Approach

### First Row and Column as Markers

1. Determine whether the first row and first column originally contain any zero, and store those results in two booleans.
2. For the remaining cells, if `matrix[i][j]` is originally zero, write zero to its row header `matrix[i][0]` and column header `matrix[0][j]`. Zeros already present in the first row and first column naturally act as markers as well.
3. Update the inner cells based on the markers, and finally zero out the first row and first column according to the two booleans.

During the marking pass, we only write zeros into the first row and first column, leaving all other cells untouched. Batch zeroing begins only after all markers are recorded.

### Complexity Analysis

Both implementations scan the matrix a constant number of times, running in O(mn) time with O(1) extra space.

## Implementation

C++ folds the first-row and first-column checks into the marking pass, while Python inspects the first row and first column upfront. Both versions use constant extra space.

<div class="lang-tabs">
  <input type="radio" id="lt73-cpp" name="lt73" checked>
  <input type="radio" id="lt73-py" name="lt73">
  <div class="lang-tab-nav">
    <label for="lt73-cpp">C++</label>
    <label for="lt73-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    void setZeroes(vector<vector<int>>& matrix) {
        if (matrix.empty()) return;
        int m = matrix.size();
        int n = matrix[0].size();
        bool row = false, col = false;
        for (int i = 0; i < m; ++i)
            for (int j = 0; j < n; j++)
                if (matrix[i][j] == 0) {
                    if (i == 0) row = true;
                    if (j == 0) col = true;
                    matrix[i][0] = 0;
                    matrix[0][j] = 0;
                }
        for (int i = 1; i < m; ++i)
            for (int j = 1; j < n; j++)
                if (matrix[i][0] == 0 || matrix[0][j] == 0) matrix[i][j] = 0;
        if (row)
            for (int j = 0; j < n; ++j) matrix[0][j] = 0;
        if (col)
            for (int i = 0; i < m; ++i) matrix[i][0] = 0;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def setZeroes(self, matrix: list[list[int]]) -> None:
        m, n = len(matrix), len(matrix[0])
        first_row_zero = 0 in matrix[0]
        first_col_zero = any(row[0] == 0 for row in matrix)

        for i in range(1, m):
            for j in range(1, n):
                if matrix[i][j] == 0:
                    matrix[i][0] = matrix[0][j] = 0

        for i in range(1, m):
            for j in range(1, n):
                if matrix[i][0] == 0 or matrix[0][j] == 0:
                    matrix[i][j] = 0

        if first_row_zero:
            for j in range(n):
                matrix[0][j] = 0
        if first_col_zero:
            for i in range(m):
                matrix[i][0] = 0
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- C++ scans row by row, visiting the first row first and the first column of each row first. Therefore, when reading the original state of the first row and column, markers written by later cells have not overwritten them yet.
- Python computes `first_row_zero` and `first_col_zero` before writing any markers, then only scans the submatrix starting at `(1, 1)`.
- The first row and first column must be handled last; zeroing them early would erase the markers needed for the remaining rows and columns.

## Test Cases

C++ side:

{% raw %}
```cpp
TEST(Daily, 73) {
    Solution s;
    vector<vector<int>> matrix1 = {{1,1,1},{1,0,1},{1,1,1}};
    s.setZeroes(matrix1);
    EXPECT_EQ(matrix1[1], vector<int>({0,0,0}));
}
```
{% endraw %}

Python cases cover original zeros appearing inside the matrix, in the first row or first column, as well as all-zero and zero-free matrices.

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    m1 = [[1, 1, 1], [1, 0, 1], [1, 1, 1]]
    solution.setZeroes(m1)
    assert m1 == [[1, 0, 1], [0, 0, 0], [1, 0, 1]]

    m2 = [[0, 1, 2, 0], [3, 4, 5, 2], [1, 3, 1, 5]]
    solution.setZeroes(m2)
    assert m2 == [[0, 0, 0, 0], [0, 4, 5, 0], [0, 3, 1, 0]]

    # ---- Zeros in the first row / first column ----
    m3 = [[0, 2], [3, 4]]
    solution.setZeroes(m3)
    assert m3 == [[0, 0], [0, 4]]

    # ---- No zeros / all zeros ----
    m4 = [[1, 2], [3, 4]]
    solution.setZeroes(m4)
    assert m4 == [[1, 2], [3, 4]]

    m5 = [[0, 0], [0, 0]]
    solution.setZeroes(m5)
    assert m5 == [[0, 0], [0, 0]]

    first_row_only = [[1, 0, 3], [4, 5, 6]]
    solution.setZeroes(first_row_only)
    assert first_row_only == [[0, 0, 0], [4, 0, 6]]

    first_col_only = [[1, 2], [0, 4], [5, 6]]
    solution.setZeroes(first_col_only)
    assert first_col_only == [[0, 2], [0, 0], [0, 6]]
```

## Summary

1. Use the first row and first column as markers, while independently recording whether they originally contained any zero.
2. Finish marking first, then update the remaining cells, and finally handle the first row and first column.
