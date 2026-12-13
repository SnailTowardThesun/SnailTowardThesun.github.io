---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1254: Number of Closed Islands"
categories: LeetCode
tags: [Medium, Union Find, Graph, Grid]
---

> Adding a single sentinel node to a grid connectivity problem turns "touching the border" into an ordinary merge: every border-touching land cell joins the sentinel's component, and subtracting it at the end leaves only closed islands.

## Problem

LeetCode 1254. Number of Closed Islands

Difficulty: **Medium**

Given a 2D `grid` consists of `0`s (land) and `1`s (water).

An **island** is a maximal 4-directionally connected group of `0`s and a **closed island** is an island **totally** (all left, top, right, bottom) surrounded by `1`s—meaning no cell of the island touches the grid border.

Return the number of **closed islands**.

Constraints:

- `1 <= grid.length, grid[i].length <= 100`
- `0 <= grid[i][j] <= 1`

### Examples

```text
Input: grid = [[1,1,1,1,1,1,1,0],
               [1,0,0,0,0,1,1,0],
               [1,0,1,0,1,1,1,0],
               [1,0,0,0,0,1,0,1],
               [1,1,1,1,1,1,1,0]]
Output: 2
Explanation: The gray regions are two closed islands because they are completely surrounded by 1s.

Input: grid = [[0,0,1,0,0],[0,1,0,1,0],[0,1,1,1,0]]
Output: 1

Input: grid = [[1,1,1,1,1,1,1],
               [1,0,0,0,0,0,1],
               [1,0,1,1,1,0,1],
               [1,0,1,0,1,0,1],
               [1,0,1,1,1,0,1],
               [1,0,0,0,0,0,1],
               [1,1,1,1,1,1,1]]
Output: 2
```

## Approach

This is a classic grid connectivity problem. Beyond flooding border islands with DFS/BFS, we can solve it cleanly with Union Find.

### Sentinel Node: Turning "On the Border" into a Merge

The definition of a closed island can be flipped around: **not closed = touching the grid border**. As soon as any land cell lies on one of the four outer edges, its entire connected component cannot be completely surrounded by water.

So we designate index `0` as a sentinel (which also happens to be the index of the top-left grid cell) and union every land cell on all four borders with the sentinel. Every "border-touching island" ends up in the sentinel's component.

### Merging Adjacent Land

Scan the entire matrix; for each cell with value `0`, only attempt to union with its **left** and **up** neighbors—because its right and bottom neighbors will connect back to it when it is their turn, ensuring every adjacent land pair is processed once.

### Counting Closed Islands

After all merges finish, collect the deduplicated root nodes of all land cells to get the total number of land components. If the sentinel's root appears in that set (meaning at least one border-touching island exists), subtract 1. What remains is the exact number of closed islands surrounded by water.

Tracing Example 2, `grid = [[0,0,1,0,0],[0,1,0,1,0],[0,1,1,1,0]]`: all land along the borders merges with the sentinel into one component, while the center land at `(1,2)` is surrounded by `1`s and forms its own component. Deduplicating yields 2 roots; subtracting the sentinel component gives `1`.

### Complexity Analysis

For an `m × n` matrix, let `α` be the inverse Ackermann function (practically constant with path compression and union by rank). Each cell performs a constant number of `union`/`find` operations, giving `O(mn·α(mn))` time complexity. The `parent` and `rank` arrays take `O(mn)` space.

## Implementation

```python
class UnionFind:
    """Union Find with path compression and union by rank."""

    def __init__(self, n: int) -> None:
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> None:
        root_x, root_y = self.find(x), self.find(y)
        if root_x == root_y:
            return

        # Union by rank: attach the shorter tree under the taller one to avoid degenerating into a linked list
        if self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        elif self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1


class Solution:
    def closedIsland(self, grid: list[list[int]]) -> int:
        m, n = len(grid), len(grid[0])
        uf = UnionFind(m * n)
        land = 0

        # Merge all border land cells into sentinel node 0: their islands touch the outer edge
        for i in range(m):
            if grid[i][0] == land:
                uf.union(i * n, 0)
            if grid[i][n - 1] == land:
                uf.union(i * n + n - 1, 0)
        for j in range(1, n - 1):
            if grid[0][j] == land:
                uf.union(j, 0)
            if grid[m - 1][j] == land:
                uf.union((m - 1) * n + j, 0)

        # Each cell only needs to merge left and up to cover every adjacent land pair
        for i in range(m):
            for j in range(n):
                if grid[i][j] != land:
                    continue
                if i > 0 and grid[i - 1][j] == land:
                    uf.union(i * n + j, (i - 1) * n + j)
                if j > 0 and grid[i][j - 1] == land:
                    uf.union(i * n + j, i * n + j - 1)

        # Count distinct land component roots, then exclude any "border island" sharing a root with sentinel 0
        roots = {uf.find(i * n + j) for i in range(m) for j in range(n) if grid[i][j] == land}
        total = len(roots)
        if uf.find(0) in roots:
            total -= 1
        return total
```

### Code Walkthrough

- **Reusing node `0` as the sentinel**: The top-left cell is itself a border cell, so reusing its index as the sentinel avoids allocating `m*n + 1` nodes.
- **Handling the four borders separately**: Left and right columns are processed for each `i`, while top and bottom rows run from `j = 1` to `n - 2` so the four corners are not unioned twice (duplicate unions are harmless, this just saves a few calls).
- **Merging only left and up**: Every adjacent land pair is visited once; water cells (`grid[i][j] != land`) are skipped immediately.
- **Meaning of `uf.find(0) in roots`**: If the sentinel's root appears in the set of land roots, at least one border-touching land component exists and must be subtracted from the total. If the entire grid is water (`1`), `roots` is empty and the function returns `0`.
- **Path compression + union by rank**: Combining both keeps the amortized cost per operation nearly constant, handling the `100 × 100` upper bound effortlessly.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # Official examples
    assert (
        solution.closedIsland(
            [
                [1, 1, 1, 1, 1, 1, 1, 0],
                [1, 0, 0, 0, 0, 1, 1, 0],
                [1, 0, 1, 0, 1, 1, 1, 0],
                [1, 0, 0, 0, 0, 1, 0, 1],
                [1, 1, 1, 1, 1, 1, 1, 0],
            ]
        )
        == 2
    )
    assert solution.closedIsland([[0, 0, 1, 0, 0], [0, 1, 0, 1, 0], [0, 1, 1, 1, 0]]) == 1
    assert (
        solution.closedIsland(
            [
                [1, 1, 1, 1, 1, 1, 1],
                [1, 0, 0, 0, 0, 0, 1],
                [1, 0, 1, 1, 1, 0, 1],
                [1, 0, 1, 0, 1, 0, 1],
                [1, 0, 1, 1, 1, 0, 1],
                [1, 0, 0, 0, 0, 0, 1],
                [1, 1, 1, 1, 1, 1, 1],
            ]
        )
        == 2
    )

    # Edge cases
    assert solution.closedIsland([[1]]) == 0  # No land
    assert solution.closedIsland([[0]]) == 0  # Single land cell touches the border
    assert solution.closedIsland([[0, 0], [0, 0]]) == 0  # All land necessarily touches the border
    assert solution.closedIsland([[1, 1, 1], [1, 0, 1], [1, 1, 1]]) == 1  # Single cell fully surrounded by water
    assert solution.closedIsland([[1, 1], [1, 0]]) == 0  # Corner land cell still touches the grid edge
```

This test suite covers three easy-to-miss pitfalls: all-water returns `0`, a single land cell on the border is not closed, and a corner cell surrounded by water on only two sides is still not a closed island.

## Summary

- Determining closed islands is equivalent to excluding all connected components that touch the grid border; a sentinel node converts the border condition into an ordinary union with zero special cases in the main logic.
- The two keys to grid-based Union Find are coordinate compression `i * n + j` and merging only left and up so every adjacent pair is handled once.
- Cases like "corner land cells" are the easiest to overlook in testing—border checks must cover all four edges, or missing any edge will misclassify border islands as closed.
