---
lang: en
author: SnailTowardThesun
title: "LeetCode No.79: Word Search"
categories: LeetCode
tags: [Medium, Backtracking, Matrix]
---

> Word search on a grid is essentially a path search: cells are nodes and adjacent cells are connected by edges. Beyond matching characters, you must track which cells belong to the current path—and undo those marks whenever you backtrack to try another route.

## Problem

LeetCode 79. Word Search

Difficulty: **Medium**

Given an `m x n` grid of characters `board` and a string `word`, return `true` if `word` exists in the grid, or `false` otherwise.

The word can be constructed from letters of **sequentially adjacent** cells, where adjacent cells are horizontally or vertically neighboring. **The same letter cell may not be used more than once.**

Constraints:

- `1 <= m, n <= 6`
- `1 <= word.length <= 15`
- `board` and `word` consist of only lowercase and uppercase English letters (case-sensitive).

### Examples

```text
Input: board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]], word = "ABCCED"
Output: true
Explanation: A(0,0) -> B(0,1) -> C(0,2) -> C(1,2) -> E(2,2) -> D(2,1) forms a valid adjacent path.
```

```text
Input: board = same as Example 1, word = "SEE"
Output: true
Explanation: S(1,3) -> E(2,3) -> E(2,2), starting from the S on the right and turning downward.
```

```text
Input: board = same as Example 1, word = "ABCB"
Output: false
Explanation: After A -> B -> C, returning to B would reuse (0,1), which is not allowed.
```

```text
Input: board = [["a","b"],["c","d"]], word = "abcd"
Output: false
Explanation: After a -> b, the only neighbors of b are the already visited a and d, with no c, so the path fails at the second step.
```

## Approach

In the Top Interview 150 collection, this problem falls under **Backtracking** and serves as a classic introduction to grid-based backtracking: instead of choosing from a prebuilt candidate list, **the choices at each step are the four orthogonal neighbors of the current cell**.

### Enumerating Starting Cells and Advancing with DFS

Use a nested loop over the entire grid: every cell where `board[i][j] == word[0]` is a potential starting point for a valid path, so we launch DFS from each cell. Inside DFS, first check whether the current character matches `word[index]`; if not, return immediately. If it matches the last character, we have found the word; otherwise, mark the current cell as visited and recurse into all four directions. Once a match is found, we stop searching further, but every active frame still restores the board before returning.

### Marking to Prevent Reuse, Restoring to Keep State Clean

The "no cell used twice" rule is enforced via in-place marking: upon entering a cell, save its original letter and overwrite it with `'#'` (the input contains only English letters, so `'#'` never collides). **Whether the search succeeds or fails, restore the original letter before returning**—this is the "undo choice" step at the heart of backtracking.

Restoring is non-negotiable: leftover marks from a failed branch pollute the board and cause later valid branches to falsely fail. The test suite specifically includes `word = "ABCESEEE"`: a buggy implementation that marks without restoring **still passes Official Example 1**, yet wrongly returns `False` on this case—making it a targeted guard against missing cleanup.

### Complexity Analysis

- Time Complexity: `O(m · n · 3^L)`, where `L` is the length of `word`. There are at most `m · n` starting cells; the first step has up to 4 directions, and each subsequent step never goes back to the immediately preceding cell, leaving at most 3 directions.
- Space Complexity: `O(L)` for the recursion stack; in-place marking avoids allocating a separate `visited` matrix.

## Implementation

```python
class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        m, n = len(board), len(board[0])
        if len(word) > m * n:
            return False

        def dfs(i: int, j: int, index: int) -> bool:
            if board[i][j] != word[index]:
                return False
            if index == len(word) - 1:
                return True

            letter = board[i][j]
            board[i][j] = "#"  # Input has only English letters, so "#" never conflicts with word.
            found = False
            for di, dj in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                ni, nj = i + di, j + dj
                if 0 <= ni < m and 0 <= nj < n and dfs(ni, nj, index + 1):
                    found = True
                    break
            board[i][j] = letter  # Restore on both success and failure so the board remains intact.
            return found

        for i in range(m):
            for j in range(n):
                if dfs(i, j, 0):
                    return True
        return False
```

### Code Walkthrough

- Check the character match first, then check if we have reached the end of `word`; the `'#'` sentinel can never match the next character, preventing cell reuse.
- A direction tuple unifies iterating over the four neighbors and only recurses on in-bounds coordinates.
- On success, record `found = True` and break out of the direction loop so the original character is always restored before returning, avoiding short-circuiting past cleanup.
- Return `False` immediately when `len(word) > m * n`; the input board is left untouched after the call, allowing consecutive searches for different words.

## Test Cases

Covers the three official examples, an extra example, and edge cases (mixed case, full-board lowercase word, single-cell hit/miss, and the `ABCESEEE` backtracking cleanup case):

```python
def test_solution() -> None:
    solution = Solution()
    assert not solution.exist([["a", "a"], ["A", "A"]], "aaa")

    # ---- Official Example 1: ABCCED succeeds along A(0,0)->B->C->C->E->D ----
    assert solution.exist([["A", "B", "C", "E"], ["S", "F", "C", "S"], ["A", "D", "E", "E"]], "ABCCED")

    # ---- Official Example 2: SEE starts from S(1,3) -> E(2,3) -> E(2,2) ----
    assert solution.exist([["A", "B", "C", "E"], ["S", "F", "C", "S"], ["A", "D", "E", "E"]], "SEE")

    # ---- Official Example 3: ABCB would have to reuse the already visited B, false ----
    assert not solution.exist([["A", "B", "C", "E"], ["S", "F", "C", "S"], ["A", "D", "E", "E"]], "ABCB")

    # ---- Extra example: 2x2 lowercase board, no adjacent c after b, false ----
    assert not solution.exist([["a", "b"], ["c", "d"]], "abcd")

    # ---- Case sensitivity: lowercase abcced does not match Example 1 board, false ----
    assert not solution.exist([["A", "B", "C", "E"], ["S", "F", "C", "S"], ["A", "D", "E", "E"]], "abcced")

    # ---- Single-cell board: hit ----
    assert solution.exist([["a"]], "a")

    # ---- Single-cell board: miss ----
    assert not solution.exist([["a"]], "b")

    # ---- Mandatory backtracking case: word = "ABCESEEE" ----
    # After C, one E branch leads to a dead end; we must unmark and backtrack to try the other E.
    # Programmatically verified: a buggy version that marks without restoring returns False here
    # while still passing Official Example 1—this case catches that exact bug.
    assert solution.exist([["A", "B", "C", "E"], ["S", "F", "E", "S"], ["A", "D", "E", "E"]], "ABCESEEE")

    # ---- Both success short-circuit and failure backtracking must restore the board ----
    board = [["A", "B"], ["C", "D"]]
    original = [row.copy() for row in board]
    for word, expected in (("ABD", True), ("ABA", False), ("ACDB", True), ("ABCD", False)):
        assert solution.exist(board, word) == expected
        assert board == original
```

All tests pass with `uv run pytest top150/backtracking/top150_79.py`.

## Summary

- Word Search = enumerate starting cells + grid DFS backtracking: mark to prevent reuse, restore to keep state clean, and short-circuit on match—get these three right and the problem is solved.
- Restoring the mark is the soul of backtracking and the easiest step to miss: the `ABCESEEE` test proves that omitting cleanup can slip past the official examples while failing on residual marks from dead-end branches.
- The `O(m · n · 3^L)` bound ("4 directions on the first step, at most 3 afterward without turning back") is the standard complexity metric for grid backtracking; its follow-up, No.212 (Word Search II), layers Trie pruning on top of this same pattern.
