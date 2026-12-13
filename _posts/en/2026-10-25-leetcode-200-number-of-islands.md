---
lang: en
author: SnailTowardThesun
title: "LeetCode No.200: Number of Islands"
categories: LeetCode
tags: [Medium, Union Find, Graph, Grid]
---

> The key to grid-based Union Find is coordinate compression `i*n+j`: four-directional adjacency turns into pairwise `union` operations, and the number of islands is simply the count of distinct roots among all land cells.

## Problem

LeetCode 200. Number of Islands

Difficulty: **Medium**

Given an `m x n` 2D binary grid `grid` which represents a map of `'1'`s (land) and `'0'`s (water), return the number of islands.

An **island** is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are all surrounded by water.

Constraints:

- `1 <= m, n <= 300`
- `grid[i][j]` is `'0'` or `'1'`

### Examples

```text
Input: grid = [["1","1","1","1","0"],
               ["1","1","0","1","0"],
               ["1","1","0","0","0"],
               ["0","0","0","0","0"]]
Output: 1

Input: grid = [["1","1","0","0","0"],
               ["1","1","0","0","0"],
               ["0","0","1","0","0"],
               ["0","0","0","1","1"]]
Output: 3
Explanation: The three islands are in the top-left (4 cells), center (1 cell), and bottom-right (2 cells).
```

## Approach

This is a classic grid connected-component counting problem. Both DFS flooding and BFS expansion work, but here we use Union Find: without modifying the original grid, we dynamically maintain which cells belong to the same island as disjoint-set relationships.

### Coordinate Compression

Because Union Find operates on integer IDs, we flatten `(i, j)` into a 1D index `i * n + j`, mapping all `m × n` cells bijectively to `0 .. m*n-1`. Neighbor indices in the four cardinal directions differ by a simple constant offset:

- Up `(i-1)*n + j`, Down `(i+1)*n + j`
- Left `i*n + j - 1`, Right `i*n + j + 1`

### Merging Adjacent Land

Scan the grid and, for each land cell, merge it with any adjacent land cells in the four directions. Every pair of adjacent land cells is processed twice (A finds B, and B finds A), which is harmless because `union` returns immediately when two nodes already share a root; checking only up and left cuts those operations in half.

### Counting Islands

Once merging finishes, one island = one connected component of land = one root node. Collecting the `find` root of every land cell into a `set` removes duplicates, and the size of that set is the number of islands. Water cells stay in their own singletons and are excluded because they are never queried during counting.

Tracing Example 2: the 4 land cells in the top-left merge into one component (root `0`), the single center cell `(2,2)` has no adjacent land and stays by itself (root `12`), and `(3,3)` with `(3,4)` merge into a third component (root `18`). Deduplicating gives `{0, 12, 18}`, returning `3`.

### Complexity Analysis

For an `m × n` grid, let `α` be the inverse Ackermann function (practically constant under path compression + union by rank). Each cell performs a constant number of `union`/`find` operations, yielding `O(mn·α(mn))` time complexity. The `parent` and `rank` arrays occupy `O(mn)` space.

## Implementation

```python
class UnionFind:
    def __init__(self, n):
        self._parent = list(range(n))
        self._rank = [0] * n

    def find(self, x):
        if self._parent[x] != x:
            self._parent[x] = self.find(self._parent[x])

        return self._parent[x]

    def union(self, x, y):
        root_x, root_y = self.find(x), self.find(y)
        if root_x == root_y:
            return

        if self._rank[root_x] > self._rank[root_y]:
            self._parent[root_y] = root_x
        elif self._rank[root_x] < self._rank[root_y]:
            self._parent[root_x] = root_y
        else:
            self._parent[root_y] = root_x
            self._rank[root_x] += 1


class Solution:
    def numIslands(self, grid: list[list[str]]) -> int:
        m = len(grid)
        n = len(grid[0])
        uf = UnionFind(m * n)

        for i in range(m):
            for j in range(n):
                if grid[i][j] == "0":
                    continue

                # up, bottom, left, right
                if i > 0:  # up
                    if grid[i - 1][j] == "1":
                        uf.union(i * n + j, (i - 1) * n + j)
                if i < m - 1:
                    if grid[i + 1][j] == "1":
                        uf.union(i * n + j, (i + 1) * n + j)
                if j > 0:
                    if grid[i][j - 1] == "1":
                        uf.union(i * n + j, i * n + j - 1)
                if j < n - 1:
                    if grid[i][j + 1] == "1":
                        uf.union(i * n + j, i * n + j + 1)

        dic = set()
        for i in range(m):
            for j in range(n):
                if grid[i][j] == "1":
                    dic.add(uf.find(i * n + j))
        return len(dic)
```

### Code Walkthrough

- **String `'1'` vs. integer `1`**: Grid cells here are strings, so land checks must use `grid[i][j] == "1"`. Writing `== 1` in the counting loop compares a string to an integer—always `False`, causing every input to return `0`. Having one loop check `"1"` and the other check `1` is an easy bug to plant.
- **The multiplication sign in the right-neighbor index**: In `i * n + j + 1`, `i` is multiplied by `n`. Mistyping it as `i + n + j + 1` points to an unrelated cell: if that wrong target happens to be water or part of the same island, tests pass by sheer luck; if it lands on a different island, two separate islands get silently merged and the count drops by 1. A typo that passes partial test cases is far harder to spot than a crash.
- **Re-checking for land during counting**: `find` works on water cells too, so we must filter with `== "1"` again when collecting roots to avoid counting water components.
- **Redundant but safe two-way merging**: Checking all four directions merges each adjacent pair twice, and the early `root_x == root_y` check in `union` handles the duplicate safely. Checking only up and left cuts those calls in half.
- **Safe recursion depth for `find`**: Union by rank caps tree height at `O(log n)`, so even at the `300 × 300` maximum grid size, recursion depth remains well below Python's limit.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # Official examples
    assert (
        solution.numIslands(
            [
                ["1", "1", "1", "1", "0"],
                ["1", "1", "0", "1", "0"],
                ["1", "1", "0", "0", "0"],
                ["0", "0", "0", "0", "0"],
            ]
        )
        == 1
    )
    assert (
        solution.numIslands(
            [
                ["1", "1", "0", "0", "0"],
                ["1", "1", "0", "0", "0"],
                ["0", "0", "1", "0", "0"],
                ["0", "0", "0", "1", "1"],
            ]
        )
        == 3
    )

    # Edge cases
    assert solution.numIslands([["1"]]) == 1  # Single land cell
    assert solution.numIslands([["0"]]) == 0  # Single water cell
    assert solution.numIslands([["0", "0"], ["0", "0"]]) == 0  # All water
    assert solution.numIslands([["1", "1"], ["1", "1"]]) == 1  # All land, whole grid is one island
    assert solution.numIslands([["1", "0"], ["0", "1"]]) == 2  # Diagonal neighbors are not connected
    assert solution.numIslands([["0", "1"], ["1", "0"]]) == 2  # Anti-diagonal likewise
    assert solution.numIslands([["1", "0", "1", "1", "0"]]) == 2  # Single row: only horizontal neighbors connect
    assert solution.numIslands([["1"], ["1"], ["0"], ["1"]]) == 2  # Single column: only vertical neighbors connect

    # Snake path: alternating directions form a single connected island
    assert (
        solution.numIslands(
            [
                ["1", "1", "1"],
                ["0", "0", "1"],
                ["1", "1", "1"],
                ["1", "0", "0"],
                ["1", "1", "1"],
            ]
        )
        == 1
    )

    # Ring of land: the water hole in the middle does not split the island
    assert solution.numIslands([["1", "1", "1"], ["1", "0", "1"], ["1", "1", "1"]]) == 1

    # Checkerboard: no adjacent land cells, each forms its own island
    assert (
        solution.numIslands(
            [
                ["1", "0", "1", "0"],
                ["0", "1", "0", "1"],
                ["1", "0", "1", "0"],
                ["0", "1", "0", "1"],
            ]
        )
        == 8
    )
```

The diagonal, single-row, and single-column cases pin down "only horizontal and vertical neighbors connect"; the snake and ring grids verify winding paths are not broken apart; and the checkerboard case checks the converse—that non-adjacent land cells are never mistakenly merged. These are precisely the cases where index typos surface first.

## Summary

- The three-step grid Union Find playbook: compress coordinates with `i*n+j`, `union` adjacent land cells, and count deduplicated land roots—without mutating the input grid.
- Both high-frequency pitfalls on this problem hide in small details: comparing string `'1'` against integer `1` (always false), and the `*` in `i*n+j+1`. Both manifest as "some cases pass" rather than crashes; only tests covering diagonals, single rows/columns, and checkerboards catch them reliably.
- Closely related to No. 1254 (Number of Closed Islands): that problem adds a sentinel node to exclude border-touching components while reusing the exact same coordinate compression and merging strategy.
