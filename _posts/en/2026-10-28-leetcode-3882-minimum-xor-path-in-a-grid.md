---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3882: Minimum XOR Path in a Grid"
categories: LeetCode
tags: [Medium, Bit Manipulation, DFS, Memoization, Pruning]
---

> XOR has no carries: any XOR combination of numbers in `0..1023` stays inside `0..1023`. This closed 10-bit value domain limits the cumulative XOR state along any path prefix to just 1024 possibilities — folding trillions of paths into a tiny state space.

## Problem

LeetCode 3882. Minimum XOR Path in a Grid

Difficulty: **Medium**

You are given a 2D integer array `grid` of size `m * n`. Starting from the **top-left** cell `(0, 0)`, you want to reach the **bottom-right** cell `(m - 1, n - 1)`, moving only **right or down** at each step.

The **cost** of a path is the **bitwise XOR** of all cell values along the path (including both the start and end cells). Return the **minimum** cost among all possible paths.

Constraints:

- `1 <= m == grid.length <= 1000`
- `1 <= n == grid[i].length <= 1000`
- `m * n <= 1000`
- `0 <= grid[i][j] <= 1023`

### Examples

```text
Input: grid = [[1,2],[3,4]]
Output: 6
Explanation: right→down gives 1⊕2⊕4 = 7; down→right gives 1⊕3⊕4 = 6, so the minimum is 6.
```

```text
Input: grid = [[6,7],[5,8]]
Output: 9
Explanation: 6⊕7⊕8 = 9; 6⊕5⊕8 = 11, minimum is 9.
```

```text
Input: grid = [[2,7,5]]
Output: 0
Explanation: Only one path exists in a single-row grid: 2⊕7⊕5 = 0.
```

## Approach

My submissions for this problem went through a classic "TLE → MLE → AC" evolution that is even more instructive than the final code itself.

### Attempt 1: Plain DFS Enumerating All Paths → TLE

The most direct approach is DFS exploring every right/down path and tracking the global minimum. The issue is that the number of paths is `C(m + n - 2, m - 1)`:

| Grid | Path count | Measured time |
| ---- | ------ | -------- |
| 10×10 | 48,620 | 0.013s |
| 12×12 | 705,432 | 0.185s |
| 13×13 | 2,704,156 | 0.716s |
| 31×32 (worst within constraints) | ≈2.3×10^17 | Impossible even in C++ |

Each `+1` on grid side length roughly quadruples runtime — pure exponential blowup. No constant-factor optimization can save this; we have to eliminate **overlapping subproblems**.

### Key Insight: Collapsing Paths into States

Once we reach cell `(x, y)`, the possible outcomes from there onward depend solely on the current **cumulative XOR** `pre`, completely independent of the exact route taken to arrive. Since `grid[i][j] <= 1023` (10 bits), XOR is closed on `0..1023` — `pre` can take at most **1024 values**.

So we collapse the state into a triple `(x, y, pre)` and memoize it in a `vis` set: the entire subtree of any state is expanded at most once. Total states are bounded by `m * n * 1024 ≈ 10^6`, dropping runtime from astronomical to milliseconds.

**Trap**: `pre` must be part of the state. Recording only `(x, y)` wrongly treats "reaching the same cell with different prefixes" as redundant — for `[[1,5],[6,3]]`, the minimum-sum path gives `7`, while the true optimal `1⊕6⊕3 = 4` lies on the branch explored second and would be wrongly pruned.

### Attempt 2: Tuple `set` Memoization → MLE

The state count was right, but the storage blew up: stuffing `(x, y, pre)` tuples into a Python `set` can hit ~`10^6` entries, peaking at **~90MB** (~200 bytes per tuple + hash slot) and exceeding the judge's memory limit.

### Final Version: `ret == 0` Optimality Pruning → AC

XOR values are non-negative, so **0 is the theoretical minimum possible answer**. The instant any path achieves an XOR of `0`, we can short-circuit all remaining exploration — nothing can beat `0`. Adding that single check got AC.

If test data were harder (answers rarely `0`), an alternative is replacing `vis` with a bitmask per cell: one 1024-bit integer per cell where bit `pre` marks whether `(x, y, pre)` has been visited. That is semantically identical to the tuple set while cutting memory from ~90MB to ~0.2MB (452KB / 1.7ms measured on a 31×32 grid).

### Complexity Analysis

- Time Complexity: `O(m * n * 1024)` — each state is expanded at most once in `O(1)`
- Space Complexity: `O(m * n * 1024)` worst-case memoization storage (much smaller in practice thanks to `ret == 0` pruning)

## Implementation

```python
class Solution:
    def minCost(self, grid: list[list[int]]) -> int:
        ret = -1
        # Memoization: visited states (x, y, pre). pre must be in key — different XOR prefixes at the same cell are not equivalent
        vis = set()

        def dfs(x, y, grid: list[list[int]], pre=0) -> None:
            nonlocal ret
            m = len(grid)
            n = len(grid[0])

            state = (x, y, pre)
            if state in vis or ret == 0:  # Expand the subtree of a given state at most once
                return
            vis.add(state)

            pre ^= grid[y][x]
            if x == n - 1 and y == m - 1:
                if ret == -1 or pre < ret:
                    ret = pre
                return

            if x < n - 1:
                dfs(x + 1, y, grid, pre)
            if y < m - 1:
                dfs(x, y + 1, grid, pre)

        dfs(0, 0, grid, 0)

        return ret
```

### Code Walkthrough

- `if state in vis or ret == 0: return` packs two prunings in one line: memoization (skip already-explored state subtrees) and optimality pruning (`0` is the lower bound, so finding `0` fuses off the rest of the search immediately);
- `pre ^= grid[y][x]` folds the current cell into the running XOR before checking the destination, guaranteeing **both start and end cells are included** exactly once;
- Using `ret = -1` as an "unset" sentinel is safe because XOR results are always non-negative (`-1` never collides with a valid answer — never use `0` as the sentinel since `0` can be the true answer!);
- Guarding recursion with `x < n - 1` and `y < m - 1` prevents any out-of-bounds calls.

## Test Cases

Covers official examples, edge cases (`1×1`, single column, all zeros, max cell value), and trap cases specifically designed to break greedy/sum-based or `(x, y)`-only implementations:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.minCost([[1, 2], [3, 4]]) == 6  # Example 1: down→right 1^3^4=6 beats right→down 1^2^4=7
    assert solution.minCost([[6, 7], [5, 8]]) == 9  # Example 2: 6^7^8=9 beats 6^5^8=11
    assert solution.minCost([[2, 7, 5]]) == 0  # Example 3: single-row unique path 2^7^5=0
    # Edge cases: 1×1 / single column / all zeros
    assert solution.minCost([[5]]) == 5  # Start is destination; single cell
    assert solution.minCost([[1023]]) == 1023  # Value upper bound; sentinel must not be smaller or collide
    assert solution.minCost([[3], [1], [2]]) == 0  # Single column can only go down: 3^1^2=0
    assert solution.minCost([[0, 0], [0, 0]]) == 0  # All-zero grid
    # Traps: XOR is not addition, greedy/sum heuristics fail
    assert solution.minCost([[1, 1, 1]]) == 1  # Odd count of identical values: pairs cancel, one remains
    assert solution.minCost([[8, 8], [8, 8]]) == 8  # Path length m+n-1=3 is odd, three 8s don't cancel to 0
    assert solution.minCost([[1, 5], [6, 3]]) == 4  # Min-sum path 1,5,3 gives 7; true optimal is 1^6^3=4
    assert solution.minCost([[1023, 1], [2, 1023]]) == 1  # Two 1023s cancel each other out
    # Multi-path combinations (expected values verified via brute-force all-path enumeration)
    assert solution.minCost([[7, 1, 4], [2, 6, 3], [5, 0, 2]]) == 1  # 3×3 with 0
    assert solution.minCost(
        [[3, 10, 14, 6, 6], [12, 14, 9, 14, 8], [14, 8, 8, 8, 9], [1, 7, 8, 14, 8], [3, 13, 15, 8, 10]]
    ) == 2  # 5×5, optimal XOR is 2
```

## Summary

- Path enumeration blows up combinatorially (up to `C(61, 30) ≈ 2.3×10^17` paths within constraints), whereas `cell × XOR_value` has at most `~10^6` states — the 10-bit value bound is the author's intended hint to collapse paths into states;
- Memoization keys must include cumulative XOR `pre` (coordinates alone drop valid solutions); pick `-1` rather than `0` as the unset sentinel because `0` is a valid answer;
- `ret == 0` optimality pruning halts the search in one line once the non-negative lower bound is hit; for tighter memory limits, swap the tuple set for a per-cell bitmask (~0.2MB).
