---
lang: en
author: SnailTowardThesun
title: "LeetCode No.97: Interleaving String"
categories: LeetCode
tags: [Medium, Dynamic Programming, Two Sequences, String, Top 150]
---

> Interleaving String is the classic counterexample to "two-pointer greedy": when both strings offer the same character (ambiguity), picking either one greedily can fail, so both branches must be explored—and `(i, j)` in 2D DP tracks precisely how much of each prefix has been consumed.

## Problem

LeetCode 97. Interleaving String

Difficulty: **Medium**

Given strings `s1`, `s2`, and `s3`, find whether `s3` is formed by an **interleaving** of `s1` and `s2`. An interleaving of two strings `s` and `t` is a configuration where `s` and `t` are divided into `n` and `m` non-empty substrings respectively, such that `s = s1 + s2 + ... + sn`, `t = t1 + t2 + ... + tm`, `|n - m| <= 1`, and the interleaving is `s1 + t1 + s2 + t2 + ...` or `t1 + s1 + t2 + s2 + ...` (preserving relative order within each string).

Constraints:

- `0 <= s1.length, s2.length <= 100`
- `0 <= s3.length <= 200`
- `s1`, `s2`, and `s3` consist of lowercase English letters.

### Examples

```text
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbcbcac"
Output: True
```

```text
Input: s1 = "aabcc", s2 = "dbbca", s3 = "aadbbbaccc"
Output: False
```

```text
Input: s1 = "", s2 = "", s3 = ""
Output: True
```

## Approach

### State: How Much of Each Prefix Is Consumed

Every character of `s3` comes from either `s1` or `s2`, preserving their respective orders. Define `dp[i][j]` = whether the first `i + j` characters of `s3` can be formed by interleaving the first `i` characters of `s1` and the first `j` characters of `s2`. The answer is `dp[n1][n2]`.

- **Length check first**: if `n1 + n2 != n3`, return `False` immediately—interleaving never changes the total length;
- **Base cases**: `dp[0][0] = True`; the first column `dp[i][0]` requires the first `i` characters of `s1` to match the first `i` characters of `s3` character-by-character (consuming only `s1`), and symmetrically for the first row;
- **Transition**: the `(i + j)`-th character of `s3` has only two possible sources—

```text
dp[i][j] = (dp[i-1][j] and s3[i+j-1] == s1[i-1])    # taken from s1
        or (dp[i][j-1] and s3[i+j-1] == s2[j-1])    # taken from s2
```

### Why Two-Pointer Greedy Fails

Consider `s1 = "aa"`, `s2 = "ab"`, `s3 = "aaba"`: when scanning the second `a` of `s3`, both `s1` and `s2` can supply it—which one should you pick? Choosing the wrong branch leaves the upcoming `b` with nowhere to come from. **At an ambiguous character, either choice might lead to a valid solution or to a dead end**, so local information cannot decide; both branches must be tried. Each cell `(i, j)` of the DP table captures the full state of "how much of each prefix is consumed," covering every branching combination in one pass.

### Complexity Analysis

- Time Complexity: `O(n1 * n2)`
- Space Complexity: `O(n1 * n2)`, reducible to `O(n2)` with row-by-row rolling arrays

## Implementation

```python
class Solution:
    def isInterleave(self, s1: str, s2: str, s3: str) -> bool:
        n1, n2, n3 = len(s1), len(s2), len(s3)
        if n1 + n2 != n3:
            return False
        # dp[i][j]: whether s3[:i+j] can be formed by interleaving s1[:i] and s2[:j]
        dp = [[False] * (n2 + 1) for _ in range(n1 + 1)]
        dp[0][0] = True
        for i in range(1, n1 + 1):  # First column: consume only s1
            dp[i][0] = dp[i - 1][0] and s1[i - 1] == s3[i - 1]
        for j in range(1, n2 + 1):  # First row: consume only s2
            dp[0][j] = dp[0][j - 1] and s2[j - 1] == s3[j - 1]
        for i in range(1, n1 + 1):
            for j in range(1, n2 + 1):
                if dp[i - 1][j] and s1[i - 1] == s3[i + j - 1]:  # Take (i+j)-th char from s1
                    dp[i][j] = True
                elif dp[i][j - 1] and s2[j - 1] == s3[i + j - 1]:  # Take from s2 (try both on ambiguity)
                    dp[i][j] = True

        return dp[n1][n2]


def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.isInterleave("aabcc", "dbbca", "aadbbcbcac") is True
    assert solution.isInterleave("aabcc", "dbbca", "aadbbbaccc") is False
    assert solution.isInterleave("", "", "") is True
    # Boundary: one string is empty, so the other must equal s3 (including prefix mismatch)
    assert solution.isInterleave("", "abc", "abc") is True
    assert solution.isInterleave("", "abc", "abd") is False
    assert solution.isInterleave("abc", "", "abc") is True
    # Length mismatch returns False immediately (even if characters match)
    assert solution.isInterleave("ab", "cd", "abc") is False
    # Single characters and basic interleaving
    assert solution.isInterleave("a", "b", "ab") is True
    assert solution.isInterleave("a", "b", "ba") is True
    assert solution.isInterleave("ab", "cd", "acbd") is True
    # Ambiguous cases: when both sources can provide the same char, greedy (always picking one first) fails
    assert solution.isInterleave("aa", "ab", "aaba") is True
    assert solution.isInterleave("aa", "ab", "abaa") is True
    assert solution.isInterleave("aaa", "aaa", "aaaaaa") is True
    # Random case (expected value verified via memoized recursion)
    assert solution.isInterleave("aabc", "abad", "aababadc") is True
```

### Code Walkthrough

- Early exit on length mismatch avoids wasted index computations later;
- First-column / first-row "prefix chain" initialization propagates via `dp[i-1][0] and ...`—once any position mismatches, everything after it stays `False`, matching the semantics of "consuming only one string";
- Although the main transition is written as `if`/`elif`, the two conditions are **not mutually exclusive**: if either holds, `dp[i][j]` is `True`, and `elif` simply avoids assigning `True` twice;
- Converting between DP state indices and string indices (`s3[i+j-1]` vs. `s1[i-1]`) is the easiest place to make an off-by-one mistake, which small cases like `("ab", "cd", "acbd")` pin down directly.

## Summary

- The state for interleaving check is "how much of each prefix is consumed": the two incoming transitions into `dp[i][j]` correspond directly to the two possible origins of `s3`'s last character;
- Character ambiguity (when both strings share the current character) breaks greedy approaches and forces both paths to be tried—which is why this problem upgrades from two pointers to 2D DP;
- Checking lengths upfront, empty-string boundaries, and "characters match but total length mismatches" traps are the three must-test checkpoints for three-string problems like this.
