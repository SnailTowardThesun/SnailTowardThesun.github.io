---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3963: Create Grid With Exactly One Path"
categories: LeetCode
tags: [Easy, Constructive, Graph]
---

> Competitive programming features a classic class of "constructive problems": instead of comparing against a single canonical output, the judge runs a checker to verify that your output satisfies the required properties. In this problem, any valid grid passes.

## Problem

LeetCode 3963. Create Grid With Exactly One Path

Difficulty: **Easy**

You are given two integers `m` and `n`, representing the number of rows and columns of a grid, respectively. Construct any `m x n` grid consisting only of the characters `'.'` and `'#'`, where:

- `'.'` represents an empty cell;
- `'#'` represents an obstacle cell.

There must be **exactly one** valid path from the top-left cell `(0, 0)` to the bottom-right cell `(m - 1, n - 1)`. A valid path can only move right or down at each step, and can only pass through empty cells.

Return any grid that satisfies these conditions. **The answer is not unique**; the judge verifies that your constructed grid meets the requirements above, so it does not need to match the example outputs verbatim.

Constraints:

- `1 <= m, n <= 25`

### Examples

```
Input: m = 2, n = 3
Output: ["..#", "#.."]
Explanation: The unique path is (0,0) -> (0,1) -> (1,1) -> (1,2).

Input: m = 3, n = 3
Output: ["..#", "#..", "##."]
Explanation: The unique path is (0,0) -> (0,1) -> (1,1) -> (1,2) -> (2,2).

Input: m = 1, n = 4
Output: ["...."]
Explanation: The unique path is (0,0) -> (0,1) -> (0,2) -> (0,3).
```

## Approach

The first step is to translate "exactly one path" into constructive terms: **every reachable empty cell has only one incoming direction, with every branch blocked by `'#'`**. Assuming the destination is reachable, if every reachable cell (except the start) has only one reachable predecessor, the number of paths to the destination is 1—because paths can only move right or down, so each cell has at most two entrances, and blocking one leaves a single route.

Following this principle, the simplest construction is a `Γ`-shaped corridor:

- Fill row 0 completely with `'.'`: walk straight right from `(0, 0)` to `(0, n - 1)`;
- Fill every remaining row with `'#' * (n - 1) + '.'`: leave only the last column open, walking straight down from `(0, n - 1)` to `(m - 1, n - 1)`.

Correctness breaks down into two halves. **First half**: every cell directly below the top row is `'#'`, so while walking along row 0 you cannot drop down early and must move right all the way to the end; **second half**: once in the last column, the right side is the grid boundary and the cells below are `'.'`, so you can only walk straight down to the bottom. Thus the sole valid route across the entire grid is "`n - 1` steps right, then `m - 1` steps down", giving a path count of exactly 1.

Tracing `m = 2, n = 3` by hand gives `["...", "##."]`, with path `(0,0) -> (0,1) -> (0,2) -> (1,2)`. The examples use a zigzag corridor (`["..#", "#.."]`), and both constructions satisfy the property—since the judge uses a checker, fancy shapes earn no extra credit, and the simplest shape is the best.

Both degenerate cases are handled naturally by the exact same code without special branches: when `m = 1`, the loop runs zero times, leaving only the all-`'.'` top row; when `n = 1`, `'#' * 0` is an empty string, so each row degrades to `"."`, giving a single open column straight down.

### Complexity Analysis

In C++, each returned row string allocates its own storage, so both construction time and output space are `O(m·n)`. The Python implementation below reuses the immutable `line` string: it builds only two distinct rows and stores `m` references, taking `O(m + n)` construction time and in-memory output space (serializing or printing the grid character by character still takes `O(m·n)` time).

## Implementation

The C++ version is a direct translation of the Python construction (matching `"." * n` and `"#" * (n - 1) + "."` character for character). Switch tabs to view either:

<div class="lang-tabs">
  <input type="radio" id="lt3963-cpp" name="lt3963" checked>
  <input type="radio" id="lt3963-py" name="lt3963">
  <div class="lang-tab-nav">
    <label for="lt3963-cpp">C++</label>
    <label for="lt3963-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    vector<string> createGrid(int m, int n) {
        vector<string> ret;

        string top;
        string line;
        for (auto i = 0; i < n - 1; i++) {
            top += '.';
            line += '#';
        }

        top += '.';
        line += '.';

        ret.emplace_back(top);
        for (auto i = 0; i < m - 1; i++) {
            ret.emplace_back(line);
        }

        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def createGrid(self, m: int, n: int) -> list[str]:
        top = "." * n
        line = "#" * (n - 1) + "."
        ret = [top]
        for _ in range(m - 1):
            ret.append(line)
        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **One line of code expresses a topological decision**: `"#" * (n - 1) + "."` accomplishes two things at once—sealing the first `n - 1` columns (so you cannot step down early from the top row or enter those cells) and opening the last column (the vertical leg of the corridor). Constructive solutions have short code because every string operation maps directly to a step in the correctness proof;
- **Zero special cases as a litmus test for construction quality**: `m = 1` runs the loop zero times and `n = 1` degenerates via `'#' * 0 == ""`, so one piece of code covers the entire `1 <= m, n <= 25` range uniformly. If a construction is asymmetric across rows and columns (such as a zigzag assuming `m >= 2`), you are forced to write extra branches for single-row or single-column grids;
- **Direct translation in C++**: appending `top += '.'` and `line += '#'` `n - 1` times inside the loop and adding the final `'.'` matches Python's `"." * n` and `"#" * (n - 1) + "."` character by character. You could also write `string(n, '.')` and `string(n - 1, '#') + "."` using constructors, but keeping the lockstep loop makes the contrast between "all-open top row" and "last-column-only obstacle rows" immediately visible;
- **Correctness first, elegance second**: the example's zigzag shape is equally valid, though its proof takes more work (checking every corner). The right workflow for constructive problems is: write down the minimal shape that satisfies the property -> prove it holds -> only switch shapes if the proof gets stuck.

## Test Cases

Because the answer is not unique, tests cannot compare against a fixed grid; instead, we replicate the judge checker locally. The property validator has two layers: format checks (row count, row length, allowed characters) plus DP path counting (`dp[i][j]` = number of right/down-only paths from `(0, 0)` to `(i, j)` through `'.'` cells, requiring the bottom-right count to equal 1).

```python
def count_paths(grid: list[str]) -> int:
    """Count right/down paths from (0,0) to (m-1,n-1) through '.' cells (matches judge checker logic)."""
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    dp[0][0] = 1 if grid[0][0] == "." else 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == "#":
                continue
            if i > 0:
                dp[i][j] += dp[i - 1][j]
            if j > 0:
                dp[i][j] += dp[i][j - 1]
    return dp[m - 1][n - 1]


def assert_valid_grid(grid: list[str], m: int, n: int) -> None:
    """Answer is not unique: validate properties like the judge instead of comparing exact output."""
    assert isinstance(grid, list), f"Expected list[str], got {type(grid).__name__}"
    assert len(grid) == m, f"Expected {m} rows, got {len(grid)}"
    assert all(isinstance(row, str) and len(row) == n for row in grid), f"Each row must have length {n}"
    assert all(set(row) <= {".", "#"} for row in grid), "Only '.' and '#' are allowed"
    assert count_paths(grid) == 1, "There must be exactly one path from top-left to bottom-right"


def test_solution() -> None:
    solution = Solution()

    # ---- Official examples (non-unique answers, validated by properties) ----
    assert_valid_grid(solution.createGrid(2, 3), 2, 3)
    assert_valid_grid(solution.createGrid(3, 3), 3, 3)
    assert_valid_grid(solution.createGrid(1, 4), 1, 4)

    # ---- Minimum grid: 1x1, the path is just the starting cell itself ----
    assert_valid_grid(solution.createGrid(1, 1), 1, 1)

    # ---- Single row / single column: any '#' blocks the only path, must be all '.' ----
    assert_valid_grid(solution.createGrid(1, 25), 1, 25)
    assert_valid_grid(solution.createGrid(25, 1), 25, 1)

    # ---- Minimum square 2x2: all '.' gives two paths, must use an obstacle to restrict to one ----
    assert_valid_grid(solution.createGrid(2, 2), 2, 2)

    # ---- Narrow strips: many branches, obstacles must be placed cleanly ----
    assert_valid_grid(solution.createGrid(2, 25), 2, 25)
    assert_valid_grid(solution.createGrid(25, 2), 25, 2)

    # ---- Upper bound 25x25 ----
    assert_valid_grid(solution.createGrid(25, 25), 25, 25)
```

Each case targets a specific failure mode: "single row / single column" catches over-eagerly placing an obstacle on the sole corridor (it must be all `'.'`); "2x2" catches an all-empty grid—which has two paths, a classic bug from conflating "a path exists" with "exactly one path exists"; "narrow strips" stress-tests degenerate branches; and "1x1" pins down the minimum size (start equals end, and `'#'` would drop the path count to zero). The checker itself was sanity-checked against known grids—3 paths for an all-`'.'` 2x3 grid, 6 paths (`C(4, 2)`) for an all-`'.'` 3x3 grid, and 0 for a single `'#'` cell—before using it to validate the solution.

On the C++ side (`cplusplus/questions/3963.cpp`), Google Test implements the matching `countPaths` + `expectValidGrid` helpers with a one-to-one test suite. The only difference is using `long long` for the DP counts—an empty 25x25 grid has `C(48, 24) ≈ 7.6e13` paths, overflowing 32-bit `int`, so the checker should be written to general judge standards rather than assuming the output count is always 1.

## Summary

- Start constructive problems by translating the condition: "exactly one path" ⇔ "every reachable cell has only one incoming way", then pick the minimal shape—a `Γ`-shaped corridor solves all grid sizes in five lines of code;
- When answers are non-unique, tests must adapt too: instead of comparing exact outputs, build a local checker (format validation + DP path count == 1), which also double-checks your understanding of the problem statement;
- Good constructions avoid special cases: `m = 1` runs the loop zero times and `n = 1` reduces `'#' * 0` to the empty string, so degenerate inputs are absorbed naturally by the same code—if a construction needs special-casing, you probably haven't found the simplest shape yet.
