---
lang: en
author: SnailTowardThesun
title: "LeetCode No.17: Letter Combinations of a Phone Number"
categories: LeetCode
tags: [Medium, Backtracking, String]
---

> A phone keypad groups letters alphabetically on keys 2–9, with keys 7 and 9 holding four letters each. All letter combinations for a digit string form the Cartesian product of those letter sets.

## Problem

LeetCode 17. Letter Combinations of a Phone Number

Difficulty: **Medium**

Given a string containing digits from `2`-`9` inclusive, return **all** possible letter combinations that the number could represent. Return the answer in any order.

A mapping of digits to letters (just like on the telephone buttons) is given below:

- `2` → `"abc"`, `3` → `"def"`
- `4` → `"ghi"`, `5` → `"jkl"`
- `6` → `"mno"`, `7` → `"pqrs"`
- `8` → `"tuv"`, `9` → `"wxyz"`

Note that `0` and `1` do not map to any letters (the input is guaranteed not to contain them).

Constraints:

- `0 <= digits.length <= 4`
- `digits[i]` is a digit in the range `['2', '9']`

### Examples

```text
Input: digits = "23"
Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]
Explanation: Digit 2 maps to "abc" and digit 3 maps to "def", giving 3 x 3 = 9 pairwise combinations.
```

```text
Input: digits = ""
Output: []
Explanation: No digits were provided, so the result is an empty list (note: not [""]).
```

```text
Input: digits = "2"
Output: ["a","b","c"]
```

## Approach

### A Digit-by-Digit Decision Tree

This problem belongs to the Top 150 backtracking section and represents the most straightforward form of combination enumeration: treat each position of `digits` as one level of a decision tree, and at each level **pick exactly one** letter from the current digit's mapping to move down — unlike subset problems ("pick or skip"), there is no skip branch here, only "which one to pick". When the path reaches `len(digits)`, we record a complete combination; the expanded tree is literally the Cartesian product of the key letter sets (a manual expansion of `itertools.product`).

The implementation maintains a single shared `path`: append a letter, recurse on the next index, and pop on return. Strings are joined only at the leaves so we don't store intermediate suffix combinations at every level.

### Branching Factor Determined by the Mapping

Keys `7 -> "pqrs"` and `9 -> "wxyz"` have 4 letters each, while the other 6 keys have 3. The total number of combinations is the product of the letter counts for each digit: `"23"` produces `3 × 3 = 9`, `"79"` produces `4 × 4 = 16`, and the worst case is `4^n` — a maximum branching factor of 4, which directly gives the base `4` in the time complexity.

### Empty String: Guarded Outside Recursion

When `digits == ""`, we must immediately return `[]`. If it entered the recursion, the base check `index == len(digits)` (`0 == 0`) would trigger right at the root and erroneously yield `[""]` — a list containing one empty string. An empty input means "no combinations", not "one empty combination".

### Complexity Analysis

- Time Complexity: `O(4^n * n)` — at most 4 choices per digit gives up to `4^n` combinations, and joining/copying each takes `O(n)`.
- Space Complexity: `O(n)` for the recursion stack and shared path buffer, excluding the `O(n · 4^n)` output.

## Implementation

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        letters = ("", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz")
        ret: list[str] = []
        path: list[str] = []

        def backtrack(index: int) -> None:
            if index == len(digits):
                ret.append("".join(path))
                return
            for letter in letters[int(digits[index])]:
                path.append(letter)
                backtrack(index + 1)
                path.pop()

        backtrack(0)
        return ret
```

### Code Walkthrough

- Empty `digits` returns `[]` immediately to avoid emitting `[""]`;
- `letters[int(digits[index])]` looks up candidate letters for the current digit, with the tuple mapping constructed once;
- `path.append` and `path.pop` are paired symmetrically so sibling branches reuse the same buffer;
- `"".join(path)` at the leaf allocates an independent string, ensuring subsequent backtracking never mutates already-collected answers.

## Test Cases

Covers all three official examples plus four additional cases (`"234"` three-key count, `"7"` and `"9"` four-letter keys individually, and `"79"` with two adjacent four-letter keys — checking count, per-item length, and uniqueness):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: 2 x 3 pairs, 9 combinations ----
    assert sorted(solution.letterCombinations("23")) == sorted(["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"])

    # ---- Official Example 2: empty string is a key boundary, returns [] not [""] ----
    assert solution.letterCombinations("") == []

    # ---- Official Example 3: single digit, 3 choices ----
    assert sorted(solution.letterCombinations("2")) == sorted(["a", "b", "c"])

    # ---- "234": 3 letters each on keys 2/3/4 -> 3*3*3 = 27 combinations of length 3 ----
    result = solution.letterCombinations("234")
    assert len(result) == 27
    assert all(len(comb) == 3 for comb in result)
    assert len(set(result)) == 27  # no duplicates

    # ---- "7": single 4-letter key ----
    assert sorted(solution.letterCombinations("7")) == sorted(["p", "q", "r", "s"])

    # ---- "9": 4 letters ----
    result = solution.letterCombinations("9")
    assert len(result) == 4
    assert sorted(result) == sorted(["w", "x", "y", "z"])

    # ---- "79": two adjacent 4-letter keys -> 4*4 = 16 combinations of length 2 ----
    result = solution.letterCombinations("79")
    assert len(result) == 16
    assert all(len(comb) == 2 for comb in result)
    assert len(set(result)) == 16
```

All tests pass with `uv run pytest top150/backtracking/top150_17.py`.

## Summary

- Phone letter combinations = the Cartesian product of each digit's letter set: one level per digit, picking exactly one letter per level, making both backtracking and recursion traversals of this decision tree;
- An empty input must return `[]` before entering recursion — otherwise the base condition matches at the root and yields `[""]`;
- Using a shared path with leaf-only joining keeps auxiliary space at `O(n)` without storing intermediate partial results.
