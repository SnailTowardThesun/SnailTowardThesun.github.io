---
lang: en
author: SnailTowardThesun
title: "LeetCode No.22: Generate Parentheses"
categories: LeetCode
tags: [Medium, Backtracking, String]
---

> Catalan numbers — the number of valid combinations of `n` pairs of parentheses is exactly `C_n`: 1, 2, 5, 14, 42, 132, 429, 1430...; the very same sequence also counts stack-sortable permutations and structurally distinct binary trees.

## Problem

LeetCode 22. Generate Parentheses

Difficulty: **Medium**

Given `n` pairs of parentheses, write a function to generate all combinations of **well-formed** parentheses.

Constraints:

- `1 <= n <= 8`

### Examples

```text
Input: n = 3
Output: ["((()))", "(()())", "(())()", "()(())", "()()()"]
```

```text
Input: n = 1
Output: ["()"]
```

## Approach

### Prefix Characterization of Validity

A parentheses string is valid if and only if **every prefix has at least as many left parentheses as right parentheses**, and there are exactly `n` of each in total — during a left-to-right scan, an unmatched closing parenthesis never appears, and by the end, all parentheses are paired. In the Top 150 list, this problem falls under backtracking: rather than generating every possible string and filtering afterward, we fold the validity invariant directly into the construction and only expand valid branches.

### Two Branching Rules for Backtracking

While building the string, maintain the counts of placed left parentheses (`open`) and right parentheses (`close`). At each step, there are at most two choices:

1. `open < n`: we have not used all `n` left parentheses yet, so we can place `(`;
2. `close < open`: the number of right parentheses has not caught up to the left ones (the exact prefix validity condition), so we can place `)`.

Since every step preserves validity, every leaf of the search tree is guaranteed to be a valid combination — no post-hoc validation is needed. When the current string reaches length `2n`, we record the result and backtrack to explore the remaining branches. The number of valid combinations for `n` pairs is the Catalan number `C_n` (for `n = 1..8`: 1, 2, 5, 14, 42, 132, 429, 1430).

### Complexity Analysis

- Time Complexity: `O(n · C_n) = O(4^n / sqrt(n))` — there are `C_n = O(4^n / n^(3/2))` results, and joining each string takes `O(n)`.
- Space Complexity: `O(n)` for the recursion stack and shared path buffer, excluding the output list.

## Implementation

```python
class Solution:
    def generateParenthesis(self, n: int) -> list[str]:
        ret: list[str] = []
        path: list[str] = []

        def backtrack(left: int, right: int) -> None:
            if len(path) == 2 * n:
                ret.append("".join(path))
                return
            if left < n:
                path.append("(")
                backtrack(left + 1, right)
                path.pop()
            if right < left:
                path.append(")")
                backtrack(left, right + 1)
                path.pop()

        backtrack(0, 0)
        return ret
```

### Code Walkthrough

- `left` and `right` track the counts of placed opening and closing parentheses; branches are entered only when `left < n` or `right < left`;
- `path` is a shared list of characters — append, recurse, and pop — avoiding holding multiple string prefixes simultaneously on the call stack;
- Once `len(path) == 2 * n`, we join the characters and return immediately; since every search path is unique, results are appended directly without needing a set for deduplication.

## Test Cases

Covers both official examples and three scale boundaries (`n = 2` checked exhaustively, plus Catalan count assertions for `n = 4` and the upper constraint `n = 8`):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: n=3, 5 combinations (Catalan number C_3 = 5) ----
    assert sorted(solution.generateParenthesis(3)) == sorted(["((()))", "(()())", "(())()", "()(())", "()()()"])

    # ---- Official Example 2: n=1 ----
    assert sorted(solution.generateParenthesis(1)) == ["()"]

    # ---- n=2: Catalan number C_2 = 2, enumerate all ----
    assert sorted(solution.generateParenthesis(2)) == ["(())", "()()"]

    # ---- n=4: Catalan number C_4 = 14, count assertion ----
    assert len(solution.generateParenthesis(4)) == 14

    # ---- n=8: Upper constraint, Catalan number C_8 = 1430, count assertion ----
    assert len(solution.generateParenthesis(8)) == 1430

    # ---- Count alone isn't enough: all results must be unique, prefix-valid, and balanced ----
    for n, expected in enumerate((1, 2, 5, 14, 42, 132, 429, 1430), start=1):
        result = solution.generateParenthesis(n)
        assert len(result) == len(set(result)) == expected
        for parentheses in result:
            assert len(parentheses) == 2 * n
            balance = 0
            for char in parentheses:
                balance += 1 if char == "(" else -1
                assert balance >= 0
            assert balance == 0
```

All tests pass with `uv run pytest top150/backtracking/top150_22.py`.

## Summary

- Validity can be enforced during construction: folding the prefix invariant (`left >= right` at every prefix) into the branching rules ensures every leaf is valid, eliminating "generate all and filter";
- Counts are passed as recursion parameters while the shared path is appended before recursing and popped afterward, joining strings only when collecting an answer;
- The number of valid combinations for `n` pairs is the Catalan number `C_n` — exactly 1430 when `n = 8`, making count assertions the cheapest sanity check for backtracking correctness.
