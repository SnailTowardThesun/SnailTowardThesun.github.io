---
lang: en
author: SnailTowardThesun
title: "LeetCode No.52: N-Queens II"
categories: LeetCode
tags: [Hard, Backtracking]
---

> A queen attacks along its row, column, and two diagonals. Placing queens row by row eliminates row conflicts automatically, leaving only three sets—column index, row-minus-col, and row-plus-col—to check conflicts; the classic 8-queens puzzle has 92 solutions (counting symmetric solutions separately).

## Problem

LeetCode 52. N-Queens II

Difficulty: **Hard**

The **n-queens** puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other: no two queens share the same row, column, or diagonal.

Given an integer `n`, return the **number of distinct solutions** to the n-queens puzzle.

Constraints:

- `1 <= n <= 9`

### Examples

```text
Input: n = 4
Output: 2
Explanation: There are two distinct solutions to the 4-queens puzzle (mirror images of each other):

.Q..    ..Q.
...Q    Q...
Q...    ...Q
..Q.    .Q..
```

```text
Input: n = 1
Output: 1
```

## Approach

### Row-by-Row Placement Eliminates Row Conflicts Naturally

Belonging to the **Backtracking** section of the Top Interview 150, this problem sits in the same family as No.51 (N-Queens) but only counts valid configurations without outputting boards—making it the cleanest template for backtracking counting.

To place `n` queens into `n` rows, each row must hold exactly one queen. Let the recursion parameter be the row index `row`, advancing from `0` upward. Two queens can never share a row by construction, so row conflicts vanish structurally, leaving only columns and the two diagonal directions to track.

### Three Sets for O(1) Column and Diagonal Checks

Maintain three sets of occupied lines; a candidate column `i` is valid only if all three are unoccupied:

- `columns`: occupied **column indices** `i`;
- `diagonal1`: main diagonal (top-left to bottom-right) identifier `row - i` — this **difference** is constant along any main diagonal;
- `diagonal2`: anti-diagonal (top-right to bottom-left) identifier `row + i` — this **sum** is constant along any anti-diagonal.

On a `4 x 4` board, both diagonal identifiers are immediately clear (cells with the same value lie on the same diagonal):

```text
Main diagonal (row - col):       Anti-diagonal (row + col):

 0  -1  -2  -3                    0   1   2   3
 1   0  -1  -2                    1   2   3   4
 2   1   0  -1                    2   3   4   5
 3   2   1   0                    3   4   5   6
```

Moving one step down-right increments both `row` and `col`, leaving `row - col` unchanged; moving one step down-left increments `row` and decrements `col`, leaving `row + col` unchanged. Thus diagonal conflict checking reduces to a single integer set lookup, identical in shape to the column check.

### Count Without Storing the Board

Unlike No.51, we do not maintain a board representation: reaching `row == n` means all `n` rows have valid placements, so we return `1`. Place and mark, recurse to the next row, then unmark on backtrack—nothing more.

### Complexity Analysis

- Time Complexity: Conservative upper bound `O(n · n!)` — ignoring diagonal pruning, the state space is bounded by the permutation tree with an `n`-column scan at each internal node; actual work is much smaller.
- Space Complexity: `O(n)` for recursion depth and the three sets.

## Implementation

```python
class Solution:
    def totalNQueens(self, n: int) -> int:
        def backtrack(row: int) -> int:
            if row == n:
                return 1
            else:
                count = 0
                for i in range(n):
                    if i in columns or row - i in diagonal1 or row + i in diagonal2:
                        continue
                    columns.add(i)
                    diagonal1.add(row - i)
                    diagonal2.add(row + i)
                    count += backtrack(row + 1)
                    columns.remove(i)
                    diagonal1.remove(row - i)
                    diagonal2.remove(row + i)
                return count

        columns = set()
        diagonal1 = set()
        diagonal2 = set()
        return backtrack(0)
```

### Code Walkthrough

- Why difference and sum identify diagonals: `diagonal1` stores `row - i` (constant on each main diagonal) and `diagonal2` stores `row + i` (constant on each anti-diagonal). Each diagonal maps to a unique integer ID, so checking occupancy is just a set `in` lookup.
- Counting happens via return values: `row == n` returns `1` for one complete configuration, and the parent aggregates subtree counts via `count += backtrack(row + 1)`, avoiding any mutable global counter.
- Placement and removal are completely symmetric: three `add` calls before recursion and three `remove` calls after, keeping sibling branches isolated. The three-condition `if ... continue` at the top of the loop prunes conflicting columns before recursing.

## Test Cases

Covers both official examples and the known sequence for `n = 1..6, 8, 9` (`n = 2, 3` have no solutions, `n = 8` is the classic 92, and the upper bound `n = 9` is 352—the sequence `1, 0, 0, 2, 10, 4, 40, 92, 352` is OEIS A000170, with `n = 9 -> 352` cross-verified independently using both three-set backtracking and brute-force permutations):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 2: 1x1 board has 1 valid placement ----
    assert solution.totalNQueens(1) == 1

    # ---- n=2 / n=3: no solution (queens always attack each other) ----
    assert solution.totalNQueens(2) == 0
    assert solution.totalNQueens(3) == 0

    # ---- Official Example 1: 4-queens has exactly 2 solutions ----
    assert solution.totalNQueens(4) == 2

    # ---- n=5 / n=6: 10 / 4 ----
    assert solution.totalNQueens(5) == 10
    assert solution.totalNQueens(6) == 4

    # ---- n=8 classic 8-queens: 92 ----
    assert solution.totalNQueens(8) == 92

    # ---- n=9 upper bound: 352 (note: not 10; cross-verified by two independent scripts) ----
    assert solution.totalNQueens(9) == 352
```

All tests pass with `uv run pytest top150/backtracking/top150_52.py`.

## Summary

- Placing queens row by row eliminates row conflicts structurally, leaving three sets—`col`, `row - col`, and `row + col`—all queried in `O(1)`.
- Compared to No.51 (N-Queens), we only count instead of building boards: return `1` at `row == n` and sum up the call stack; the answers for `n <= 9` (`1, 0, 0, 2, 10, 4, 40, 92, 352`) form OEIS A000170.
- Symmetric `add`/`remove` operations paired with return-value aggregation allow backtracking to count solutions cleanly without global state.
