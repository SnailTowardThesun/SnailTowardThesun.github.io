---
lang: en
author: SnailTowardThesun
title: "LeetCode No.909: Snakes and Ladders"
categories: LeetCode
tags: [Medium, BFS, Array, Matrix]
---

> Snakes and Ladders traces back to the ancient Indian board game *Moksha Patam*: ladders represent virtues, snakes represent vices, and reaching the top symbolizes liberation. In graph terms it is an implicit graph—squares are nodes, dice rolls are edges, and BFS finds the shortest path.

## Problem

LeetCode 909. Snakes and Ladders

Difficulty: **Medium**

You are given an `n x n` integer matrix `board` where the cells are labeled from `1` to `n^2` in a **Boustrophedon style** starting from the **bottom left** of the board (i.e., `board[n - 1][0]`) and alternating direction each row.

You start on square `1` of the board. In each move, starting from square `curr`, do the following:

- Choose a destination square `next` with a label in the range `[curr + 1, min(curr + 6, n^2)]`—simulating a 6-sided die roll, so regardless of board size there are at most 6 destinations (rolls past `n^2` are clamped);
- If `next` has a snake or ladder (`board` value `!= -1`), you **must** move to the destination of that snake or ladder; otherwise, you move to `next`;
- A snake or ladder triggers at most once per dice roll: if the destination is the start of another snake or ladder, you **do not** follow it further (no chaining);
- The game ends when you reach square `n^2`.

Return the least number of moves required to reach square `n^2`. If it is not possible to reach the square, return `-1`.

Constraints:

- `n == board.length == board[i].length`, `2 <= n <= 20`
- The values of `board[i][j]` are `-1` or in the range `[1, n^2]`
- Squares `1` and `n^2` are not the starting points of any snake or ladder

### Examples

```text
Input: board = [[-1,-1,-1,-1,-1,-1],
                [-1,-1,-1,-1,-1,-1],
                [-1,-1,-1,-1,-1,-1],
                [-1,35,-1,-1,13,-1],
                [-1,-1,-1,-1,-1,-1],
                [-1,15,-1,-1,-1,-1]]
Output: 4
Explanation:
- Move 1: roll 1 from square 1 to square 2, take ladder at 2 to square 15;
- Move 2: roll 2 from square 15 to square 17, take snake at 17 to square 13;
- Move 3: roll 1 from square 13 to square 14, take ladder at 14 to square 35;
- Move 4: roll 1 from square 35 to the final square 36. Return 4.
```

```text
Input: board = [[-1,-1],[-1,3]]
Output: 1
Explanation: Roll 3 to reach square 4 directly.
```

## Approach

### Shortest Path on an Implicit Graph

Model each square as a node, and add a directed edge of weight `1` from `curr` to the actual landing square after rolling the die and applying at most one snake/ladder teleport—the minimum number of dice rolls is the shortest path from square `1` to `n^2`. Since all edge weights are `1`, BFS explores layer by layer, and the depth at which `n^2` is first reached is the answer.

### The Only Implementation Trap: Boustrophedon Coordinate Mapping

Square labels do not follow row-major order: starting with `1` at `board[n-1][0]` (bottom-left), **the bottom row goes left-to-right, the row above goes right-to-left**, alternating upward. One concise conversion handles this:

```python
q, r = divmod(label - 1, n)
row = n - 1 - q          # count rows from bottom to top
col = r if q % 2 == 0 else n - 1 - r  # even rows go right, odd rows go left
```

`q` is the row offset from the bottom, and `r` is the offset within that row. Direction depends solely on the parity of `q`—an off-by-one here breaks everything downstream (the ladder `2->15`, snake `17->13`, and ladder `14->35` in Example 1 all rely on this mapping).

### Three BFS Rule Details

1. **Mandatory single teleport**: if `board` at the rolled square `next` is `!= -1`, the actual destination is that value; if that destination itself sits on another snake/ladder start, do **not** chain further—each transition is at most "one roll + one teleport";
2. **Mark visited on the actual destination**: `visited` tracks the post-teleport landing square rather than the raw dice roll `next`—different rolls can teleport into the same square, and tracking the landing square avoids both misses and duplicate work;
3. **Unreachable target**: if the queue empties before reaching `n^2` (for instance, a wall of snakes sending every path backward), return `-1`.

### Complexity Analysis

- Time Complexity: `O(n^2)` (each of the `n^2` squares is enqueued at most once, testing 6 transitions each)
- Space Complexity: `O(n^2)` (`visited` set + queue)

## Implementation

```python
from collections import deque


class Solution:
    def snakesAndLadders(self, board: list[list[int]]) -> int:
        n = len(board)
        n2 = n * n

        def label_to_pos(label: int) -> tuple[int, int]:
            # Boustrophedon label -> (row, col): bottom-up rows, alternating direction per row
            q, r = divmod(label - 1, n)
            row = n - 1 - q
            col = r if q % 2 == 0 else n - 1 - r
            return row, col

        visited = {1}
        queue = deque([(1, 0)])  # (square label, dice rolls so far)
        while queue:
            curr, steps = queue.popleft()
            for nxt in range(curr + 1, min(curr + 6, n2) + 1):
                r, c = label_to_pos(nxt)
                # Must follow a snake/ladder if present, and at most once (no chaining)
                dest = board[r][c] if board[r][c] != -1 else nxt
                if dest == n2:
                    return steps + 1
                # Track the post-teleport destination as visited, not the raw dice roll next
                if dest not in visited:
                    visited.add(dest)
                    queue.append((dest, steps + 1))
        return -1
```

### Code Walkthrough

- Writing `label_to_pos` as a nested helper rather than inline expressions keeps the parity branching in one place across all 6 transitions;
- Storing `(square, rolls)` tuples directly in the queue avoids extra level-size bookkeeping—the BFS depth is the roll count;
- `min(curr + 6, n2) + 1` folds the "rolls beyond `n^2` are invalid" boundary right into the loop range without an extra `if`;
- Returning immediately upon hitting `n^2` skips unnecessary visited/enqueue work—`n^2` is guaranteed not to start any snake or ladder, so landing on it ends the game.

## Test Cases

Covers both official examples and four edge cases (blank board in one roll, unreachable board locked by snakes, bypassing a back-sending snake, and mandatory ladder teleport):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: alternating ladder/snake usage, 4 moves ----
    board = [
        [-1, -1, -1, -1, -1, -1],
        [-1, -1, -1, -1, -1, -1],
        [-1, -1, -1, -1, -1, -1],
        [-1, 35, -1, -1, 13, -1],
        [-1, -1, -1, -1, -1, -1],
        [-1, 15, -1, -1, -1, -1],
    ]
    assert solution.snakesAndLadders(board) == 4

    # ---- Official Example 2: reach finish in 1 roll ----
    assert solution.snakesAndLadders([[-1, -1], [-1, 3]]) == 1

    # ---- Blank board: n^2 = 4, roll 3 to reach finish directly ----
    assert solution.snakesAndLadders([[-1, -1], [-1, -1]]) == 1

    # ---- Squares 3..8 all have snakes back to 2: all paths blocked, unreachable ----
    assert solution.snakesAndLadders([[2, 2, -1], [2, 2, 2], [-1, -1, 2]]) == -1

    # ---- Square 4 has a snake back, but 3 + 6 reaches 9 directly: bypass in 2 moves ----
    assert solution.snakesAndLadders([[-1, -1, -1], [-1, -1, 2], [-1, -1, -1]]) == 2

    # ---- Landing on a ladder start must teleport: roll 2 onto ladder 3 -> directly 4 ----
    assert solution.snakesAndLadders([[4, -1], [-1, 3]]) == 1
```

`uv run pytest top150/graph_bfs/top150_909.py` passes all tests.

## Summary

- The minimum dice rolls in Snakes and Ladders is a shortest path on an implicit graph: squares are nodes, dice transitions are unit-weight edges, and BFS finds the optimum on first contact;
- Boustrophedon coordinate mapping (bottom-up + alternating row direction) is the single most critical implementation trap, cleanly handled by `divmod` + parity check;
- Each of the three rule subtleties ("mandatory teleport, single hop only, visited on destination") maps to a concrete edge case—encoding rules into tests is far more reliable than keeping them in your head.
