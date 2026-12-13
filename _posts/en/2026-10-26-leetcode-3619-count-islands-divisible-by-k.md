---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3619: Count Islands With Total Value Divisible by K"
categories: LeetCode
tags: [Medium, Union Find, Graph, Grid]
---

> Land cells here hold arbitrary positive integers rather than just 1: build on the grid Union Find from No.200 by adding one step—accumulating values per root—then count components whose sum is divisible by k.

## Problem

LeetCode 3619. Count Islands With Total Value Divisible by K

Difficulty: **Medium**

You are given an `m x n` matrix `grid` and a positive integer `k`.

An **island** is a maximal 4-directionally connected (horizontally or vertically) group of cells with **positive** integers (representing land); cells with value `0` represent water.

The **total value** of an island is the sum of the values of all cells in the island.

Return the number of islands whose total value is divisible by `k`.

Constraints:

- `1 <= m, n <= 1000`
- `1 <= m * n <= 10^5`
- `0 <= grid[i][j] <= 10^6`
- `1 <= k <= 10^6`

### Examples

```
Input: grid = [[0,2,1,0,0],
               [0,5,0,0,5],
               [0,0,1,0,0],
               [0,1,4,7,0],
               [0,2,0,0,8]], k = 5
Output: 2
Explanation: The four islands have total values 8, 5, 15, and 8; 5 and 15 are divisible by 5.

Input: grid = [[3,0,3,0],
               [0,3,0,3],
               [3,0,3,0]], k = 3
Output: 6
Explanation: Six single-cell islands, each with total value 3, which is divisible by 3.
```

## Approach

This uses the same grid Union Find pattern as No.200 (Number of Islands), with one twist: instead of counting all connected components, we count components whose **sum of cell values is divisible by `k`**. So right after unioning neighbors, we add a **per-root value aggregation** pass.

### Coordinate Flattening and Unioning

Flatten cell `(i, j)` to the 1D index `i * n + j`. Scan the grid and, for each **land cell**, union it with its four adjacent land neighbors (up, down, left, right).

The crucial predicate here: **land can be any positive integer**, so the land check must be `grid[i][j] != 0`—never `== "1"` like in No.200, and certainly not `== 1`.

### Aggregating Total Value by Root

Once unioning finishes, every island corresponds to a unique root node. Scan the grid again and accumulate each land cell's value into `dic[uf.find(index)]`—using the component root as the key and the island's running total as the value, `find` naturally routes every cell of an island to the same bucket.

### Counting

Iterate over all values in `dic` and increment the counter whenever `value % k == 0`. Water cells never enter `dic`, so there is nothing to exclude; when `k = 1`, every sum is divisible by 1, reducing the task to counting total islands.

Tracing Example 1: the four island roots accumulate sums `8, 5, 15, 8`; `5` and `15` are divisible by `5`, giving `2`.

### Complexity Analysis

Let the grid size be `m × n` and `α` be the inverse Ackermann function. Both unioning and aggregation perform constant work per cell, giving `O(mn · α(mn))` time complexity, while `parent`, `rank`, and the aggregation dictionary use `O(mn)` space.

## Implementation

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        root_x, root_y = self.find(x), self.find(y)
        if root_x == root_y:
            return

        if self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        elif self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1


class Solution:
    def countIslands(self, grid: list[list[int]], k: int) -> int:
        if len(grid) == 0:
            return 0

        if len(grid[0]) == 0:
            return 0

        m, n = len(grid), len(grid[0])
        uf = UnionFind(m * n)
        for i in range(m):
            for j in range(n):
                if grid[i][j] == 0:
                    continue
                if j > 0:
                    if grid[i][j - 1] != 0:
                        uf.union(i * n + j, i * n + j - 1)
                if j < n - 1:
                    if grid[i][j + 1] != 0:
                        uf.union(i * n + j, i * n + j + 1)
                if i > 0:
                    if grid[i - 1][j] != 0:
                        uf.union(i * n + j, (i - 1) * n + j)
                if i < m - 1:
                    if grid[i + 1][j] != 0:
                        uf.union(i * n + j, (i + 1) * n + j)
        dic = {}
        for i in range(m):
            for j in range(n):
                if grid[i][j] != 0:
                    root = uf.find(i * n + j)
                    if dic.get(root, None) is None:
                        dic[root] = grid[i][j]
                    else:
                        dic[root] += grid[i][j]

        ret = 0
        for _, v in dic.items():
            if v % k == 0:
                ret += 1
        return ret
```

### Code Walkthrough

- **The land check must be `!= 0`**: during implementation, writing `== 1` by mistake caused only neighbors with value `1` to be merged—so two adjacent `2`s stayed separate instead of forming one island. Incredibly, both official examples still passed by luck: after splitting Example 1, two single-cell islands of `5` happened to remain divisible by `5`, keeping the answer at `2`, while Example 2 consists entirely of isolated single-cell islands so the bug never fired. It took a crafted case like `[[2, 2]], k = 4` (neither cell divisible on its own, sum divisible) to expose it;
- **`find` is the natural aggregation key**: every cell in the same island resolves to the same `find` root, so keying `dic` by root computes per-component sums without explicitly enumerating component members;
- **Re-filter land during aggregation**: just as in No.200's counting pass, `find` is valid on water cells too, so we must check `!= 0` again before accumulating—otherwise a water cell would enter `dic` with value `0`, creating a bogus "value-0 island" where `0 % k == 0` is always true and inflating the count;
- **Defensive empty-grid guards**: checking `len(grid) == 0` and `len(grid[0]) == 0` goes beyond the constraints (`m, n >= 1`) as defensive coding and can be omitted on LeetCode.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # Official examples
    assert (
        solution.countIslands(
            [
                [0, 2, 1, 0, 0],
                [0, 5, 0, 0, 5],
                [0, 0, 1, 0, 0],
                [0, 1, 4, 7, 0],
                [0, 2, 0, 0, 8],
            ],
            5,
        )
        == 2
    )
    assert solution.countIslands([[3, 0, 3, 0], [0, 3, 0, 3], [3, 0, 3, 0]], 3) == 6

    # Edge cases
    assert solution.countIslands([[0, 0], [0, 0]], 5) == 0  # All water, no islands
    assert solution.countIslands([[0]], 1) == 0  # Single water cell
    assert solution.countIslands([[5]], 5) == 1  # Single land cell with value == k
    assert solution.countIslands([[5]], 3) == 0  # Single land cell not divisible by k
    assert solution.countIslands([[1, 0], [0, 1]], 1) == 2  # Diagonals are disconnected -> two islands
    assert solution.countIslands([[1000000]], 1000000) == 1  # Upper value bound

    # Divisibility applies to the total sum, not individual cells: each 2 fails % 4, sum 4 passes
    assert solution.countIslands([[2, 2]], 4) == 1
    # Counterexample: separated by water, two single-cell islands of 2 each fail % 4
    assert solution.countIslands([[2, 0, 2]], 4) == 0

    # Sum must cover the whole island: 3 horizontal cells sum to 3 (divisible), 2 cells sum to 2 (not)
    assert solution.countIslands([[1, 1, 1]], 3) == 1
    assert solution.countIslands([[1, 1]], 3) == 0

    # Snake-shaped island: 2+1+1+3+1+1 = 9, must not miss cells around turns
    assert solution.countIslands([[0, 2, 1], [0, 1, 0], [3, 1, 1]], 9) == 1

    # Snake island spanning 4 rows: 1+6+2+10 = 19 divisible by k; single-cell 11 and 8 are not
    assert solution.countIslands([[0, 0, 0], [0, 0, 1], [11, 0, 6], [0, 10, 2], [0, 0, 0], [8, 0, 0]], 19) == 1

    # k = 1: every total value is divisible, reducing to total island count (4 islands in Example 1)
    assert (
        solution.countIslands(
            [
                [0, 2, 1, 0, 0],
                [0, 5, 0, 0, 5],
                [0, 0, 1, 0, 0],
                [0, 1, 4, 7, 0],
                [0, 2, 0, 0, 8],
            ],
            1,
        )
        == 4
    )
```

The test suite targets three semantics: **sum semantics** (`[[2, 2]], k = 4` directly catches the `== 1` typo by requiring both cells to merge and their sum to be divisible—failing either condition fails the test); **connectivity semantics** (diagonals do not connect, `0` is water, winding snakes stay intact); and **degenerate semantics** (`k = 1` must equal the exact island count `4`, catching any accidental split or over-merge).

## Summary

- The grid Union Find template carries straight over from No.200: flatten coordinates and union adjacent land cells, adding just one extra step—"aggregate values keyed by `find` root, then check divisibility";
- The biggest trap is the land predicate: cell values can be any positive integer, and an `== 1` typo can slip right past both official examples—cases like `[[2, 2]], k = 4` (individual cells non-divisible, sum divisible) are the only reliable detector;
- Water cells must be filtered out during aggregation too, because `0 % k == 0` is always true and would create phantom islands—`!= 0` matters just as much during aggregation as during unioning.
