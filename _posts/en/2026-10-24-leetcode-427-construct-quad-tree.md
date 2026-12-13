---
lang: en
author: SnailTowardThesun
title: "LeetCode No.427: Construct Quad Tree"
categories: LeetCode
tags: [Medium, Tree, Divide and Conquer, Recursion]
---

> A Quad Tree is binary search for the 2D world: image compression, spatial indexing, and game collision detection all encode "stop subdividing when a region is uniform" into a data structure—either one node describes the whole region, or it splits into four quadrants recursively.

## Problem

LeetCode 427. Construct Quad Tree

Difficulty: **Medium**

Given a `n × n` matrix `grid` of `0`'s and `1`'s only (`n` is a power of 2, `n == 2^x` where `0 <= x <= 6`), represent `grid` with a Quad-Tree and return its root.

Each node has `val`, `isLeaf`, and four child pointers `topLeft`, `topRight`, `bottomLeft`, and `bottomRight`. Construction rules:

- If the current grid has the same value (all `1`'s or all `0`'s), set `isLeaf = True`, set `val` to the value of the grid, and set the four children to `Null`;
- Otherwise, set `isLeaf = False` (in this case `val` can be any value and is ignored by the judge), divide the current grid into four sub-grids, and recursively construct the four children.

Output is serialized in level-order traversal, where each node is `[isLeaf, val]` with children ordered `topLeft`, `topRight`, `bottomLeft`, `bottomRight`, and leaf nodes are not expanded further.

### Examples

```
Input: grid = [[0,1],[1,0]]
Output: [[0,1],[1,0],[1,1],[1,1],[1,0]]

Input: grid = [[1,1,1,1,0,0,0,0],
               [1,1,1,1,0,0,0,0],
               [1,1,1,1,1,1,1,1],
               [1,1,1,1,1,1,1,1],
               [1,1,1,1,0,0,0,0],
               [1,1,1,1,0,0,0,0],
               [1,1,1,1,0,0,0,0],
               [1,1,1,1,0,0,0,0]]
Output: [[0,1],[1,1],[0,1],[1,1],[1,0],null,null,null,null,[1,0],[1,0],[1,1],[1,1]]
```

## Approach

Standard divide and conquer: `dfs(r0, c0, r1, c1)` processes the **half-open** submatrix with top-left `(r0, c0)` and bottom-right `(r1, c1)`.

1. **Uniformity check**: scan the region with `all()`. If every cell has the same value, immediately return a leaf node—this is the sole base case, and it naturally covers `1×1` regions as well (a single cell is trivially uniform);
2. **Quarter split**: otherwise split at the row and column midpoints `(r0+r1)//2` and `(c0+c1)//2` into four quadrants recursively, attaching the children in top-left, top-right, bottom-left, bottom-right order;
3. **Any `val` for non-leaf nodes**: ignored by the judge, conventionally `True`.

### Two Practical Pitfalls

- **The column start for bottom-left is `c0`, not `r0`**: with four dense recursive calls, passing a row start where a column start belongs during copy-paste is very hard to spot by eye—and at the top-level call `r0 == c0 == 0`, hiding the bug completely;
- **`all()` is vacuously `True` on an empty range**: mixed-up bounds can produce an empty region with `r0 == r1`. Instead of raising an error, `all()` silently returns `True` and fabricates a **phantom leaf node** from `grid[r0][c0]`, producing extra nodes out of nowhere. Only test cases catch this kind of silent misalignment.

### Complexity Analysis

Time `O(n² log n)`: each recursion level scans at most `O(n²)` cells across `log n` levels. You can achieve `O(n²)` with 2D prefix sums for `O(1)` uniformity checks, though that is unnecessary given `n <= 64`. Space `O(log n)` for the recursion stack.

## Implementation

```python
from leetcode_common import QuadNode


class Solution:
    def construct(self, grid: list[list[int]]) -> QuadNode:
        def dfs(r0, c0, r1, c1):
            # All cells equal -> leaf node (naturally holds for 1x1 regions)
            if all(grid[r0][c0] == grid[i][j] for i in range(r0, r1) for j in range(c0, c1)):
                return QuadNode(grid[r0][c0] == 1, True)
            # Otherwise split at row/col midpoints into four quadrants (half-open intervals)
            rm, cm = (r0 + r1) // 2, (c0 + c1) // 2
            return QuadNode(
                True, False,
                dfs(r0, c0, rm, cm),        # topLeft
                dfs(r0, cm, rm, c1),        # topRight
                dfs(rm, c0, r1, cm),        # bottomLeft (column start is c0!)
                dfs(rm, cm, r1, c1),        # bottomRight
            )

        return dfs(0, 0, len(grid), len(grid))
```

### Code Walkthrough

- **Half-open intervals `[r0, r1) × [c0, c1)`** paired with midpoint splits reassemble seamlessly into the original grid with zero `±1` boundary headaches;
- **One-line uniformity check with `all()`**: the generator expression evaluates lazily and short-circuits on the first differing cell;
- **`QuadNode` comes from the shared `leetcode_common` library**, managed alongside `ListNode` and `TreeNode` rather than duplicated per solution;
- Debug serialization uses `quad_to_list` from the shared library to produce level-order `[isLeaf, val]` lists matching the official output format.

## Test Cases

```python
# Official Example 1: non-leaf root with four leaf children
assert _normalize(quad_to_list(solution.construct([[0, 1], [1, 0]]))) == [
    [0, 1], [1, 0], [1, 1], [1, 1], [1, 0]]

# Boundary: 1x1 matrix is itself a leaf node
assert _normalize(quad_to_list(solution.construct([[0]]))) == [[1, 0]]

# Uniform grid: always a single leaf node regardless of size
assert _normalize(quad_to_list(solution.construct([[1, 1], [1, 1]]))) == [[1, 1]]

# 4x4 with only top-left corner set to 0: root and topLeft are non-leaf; topLeft's topLeft is a 0-leaf
grid = [[1] * 4 for _ in range(4)]
grid[0][0] = 0
assert _normalize(quad_to_list(solution.construct(grid))) == [
    [0, 1], [0, 1], [1, 1], [1, 1], [1, 1], [1, 0], [1, 1], [1, 1], [1, 1]]
```

Two notes on test design: first, **the judge ignores `val` on non-leaf nodes**, so `_normalize` normalizes non-leaf `val` to `1` before comparison to avoid false failures across different choices; second, **the single-corner difference test** specifically exercises the path where only one quadrant recurses—the exact detector for swapped quadrant arguments like `bottomLeft`. Official Example 2's `8×8` grid is also included in the full test suite (using an equivalent null-stripped level-order representation).

## Summary

- Quad Tree = 2D divide and conquer: uniform regions become leaves, otherwise split into four quadrants recursively; half-open intervals + midpoints eliminate off-by-one bugs;
- The four child calls are a copy-paste minefield—writing `r0` instead of `c0` for `bottomLeft`'s column start is an easy typo that `r0 == c0 == 0` at the top level hides completely;
- `all()` returns `True` on empty intervals—misaligned bounds won't crash, they will silently fabricate bogus leaf nodes, making solid test cases your last line of defense.
