---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1267: Count Servers that Communicate"
categories: LeetCode
tags: [Medium, Array, Matrix, Counting]
---

> Many matrix problems do not need DFS: when connectivity is defined purely by sharing a row or column, two 1D count arrays capture everything — collapsing 2D connectivity into 1D counting is a classic dimensionality-reduction trick.

## Problem

LeetCode 1267. Count Servers that Communicate

Difficulty: **Medium**

You are given a map of a server center, represented as an `m x n` integer matrix `grid`, where:

- `grid[i][j] = 1` means there is a server at cell `(i, j)`;
- `grid[i][j] = 0` means there is no server at that cell.

Two servers are said to communicate if they are on the **same row or on the same column**. Return the number of servers that communicate with any other server.

Constraints:

- `1 <= m, n <= 250`
- `grid[i][j]` is either `0` or `1`

### Examples

```text
Input: grid = [[1,0],[0,1]]
Output: 0
Explanation: No servers can communicate with others.
```

```text
Input: grid = [[1,0],[1,1]]
Output: 3
Explanation: All three servers can communicate with at least one other server.
```

```text
Input: grid = [[1,1,0,0],[0,0,1,0],[0,0,1,0],[0,0,0,1]]
Output: 4
Explanation: The two servers in the first row can communicate with each other; the two servers in the third column can communicate with each other;
the server at the bottom right corner can't communicate with any other server.
```

## Approach

### Key Insight: Connectivity Reduces to Row & Column Counts

Communication requires sharing a row or a column — meaning whether a server can communicate depends **solely on whether another server exists in its row or column**, regardless of the shape or size of any connected component. A knee-jerk connected-components approach (DFS, BFS, or Union Find, counting components of size ≥ 2) works, but it is overkill: two 1D count arrays are all we need.

### Two Linear Passes

1. First pass: count the number of servers in each row (`row_cnt`) and each column (`col_cnt`);
2. Second pass: for each cell with `grid[i][j] == 1`, if `row_cnt[i] > 1` or `col_cnt[j] > 1`, then at least one other server shares its row or column, so increment the answer;
3. Return the total count.

There is also a practical reason to avoid DFS: with `m` and `n` up to 250, a winding snake-like component can reach over 60,000 cells, blowing past naive recursive stack limits (Python's default recursion limit is only 1000). The counting approach uses zero recursion and avoids this entirely.

### Complexity Analysis

- Time Complexity: `O(m * n)` (two linear passes over the grid).
- Space Complexity: `O(m + n)` (row and column count arrays).

## Implementation

The C++ and Python implementations mirror each other directly with matching variable names — click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt1267-cpp" name="lt1267" checked>
  <input type="radio" id="lt1267-py" name="lt1267">
  <div class="lang-tab-nav">
    <label for="lt1267-cpp">C++</label>
    <label for="lt1267-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int countServers(vector<vector<int>>& grid) {
        int ret = 0;
        int m = grid.size();
        int n = grid[0].size();

        vector<int> row_cnt(m, 0);
        vector<int> col_cnt(n, 0);
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    row_cnt[i] += 1;
                    col_cnt[j] += 1;
                }
            }
        }

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (grid[i][j] == 1) {
                    if (row_cnt[i] > 1 || col_cnt[j] > 1) {
                        ret += 1;
                    }
                }
            }
        }
        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def countServers(self, grid: list[list[int]]) -> int:
        m, n = len(grid), len(grid[0])

        row_cnt = [0] * m
        col_cnt = [0] * n
        for i in range(m):
            for j in range(n):
                if grid[i][j] == 1:
                    row_cnt[i] += 1
                    col_cnt[j] += 1

        ret = 0
        for i in range(m):
            for j in range(n):
                if grid[i][j] == 1 and (row_cnt[i] > 1 or col_cnt[j] > 1):
                    ret += 1

        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Two count arrays decompose the 2D query ("is there another server in the same row or column?") into two 1D lookups — each cell needs only two array accesses in the second pass;
- The check uses logical OR rather than AND: having a peer in either the row or the column suffices, without needing to locate that peer;
- An isolated server has `row_cnt[i] == col_cnt[j] == 1`, failing both conditions and being excluded naturally;
- An all-ones matrix is the upper bound: every row and column count is at least 2 (assuming `m, n >= 2`), so all servers are counted.

## Test Cases

Covers all three official examples plus representative edge cases (single server, full row, full column, isolated diagonal, and communicating corners with an isolated center):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: no shared row or column, all isolated ----
    assert solution.countServers([[1, 0], [0, 1]]) == 0

    # ---- Official Example 2: all three communicate ----
    assert solution.countServers([[1, 0], [1, 1]]) == 3

    # ---- Official Example 3: two communicating groups + one isolated ----
    assert solution.countServers([[1, 1, 0, 0], [0, 0, 1, 0], [0, 0, 1, 0], [0, 0, 0, 1]]) == 4

    # ---- Minimum size: single server cannot communicate ----
    assert solution.countServers([[1]]) == 0

    # ---- Multiple servers in a single row / single column: all counted ----
    assert solution.countServers([[1, 1, 1]]) == 3
    assert solution.countServers([[1], [1], [1]]) == 3

    # ---- Diagonal placement: distinct rows and columns, all isolated ----
    assert solution.countServers([[1, 0, 0], [0, 1, 0], [0, 0, 1]]) == 0

    # ---- Four corners communicate, center isolated: count only the corners ----
    assert solution.countServers([[1, 0, 1], [0, 1, 0], [1, 0, 1]]) == 4
```

On the C++ side, `TEST(Daily, 1267)` asserts the same 9 cases and passes via `./tests --gtest_filter='Daily.1267'`.

## Summary

- Row/column connectivity naturally supports dimensionality reduction: two 1D count arrays capture all necessary state without DFS or Union Find;
- Two linear passes — count first, then decide — reduce each cell's check to two array lookups in `O(m · n)` time and `O(m + n)` space;
- Recursive approaches risk stack overflow on `250 × 250` snake-like components, which the iterative counting approach sidesteps completely.
