---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1143: Longest Common Subsequence"
categories: LeetCode
tags: [Medium, Dynamic Programming, String]
---

> The Longest Common Subsequence is the foundation behind diff tools, version comparison, and DNA sequence similarity: it cares not only about whether characters match, but also whether their relative order is preserved.

## Problem

LeetCode 1143. Longest Common Subsequence

Difficulty: **Medium**

Given two strings `text1` and `text2`, return the length of their **longest common subsequence**. If there is no common subsequence, return `0`.

A **subsequence** of a string is a new string generated from the original string with some characters (can be none) deleted without changing the relative order of the remaining characters.

Constraints:

- `1 <= text1.length, text2.length <= 1000`
- `text1` and `text2` consist of only lowercase English characters.

### Examples

```
Input: text1 = "abcde", text2 = "ace"
Output: 3
Explanation: The longest common subsequence is "ace" and its length is 3.

Input: text1 = "abc", text2 = "abc"
Output: 3
Explanation: The longest common subsequence is "abc" and its length is 3.

Input: text1 = "abc", text2 = "def"
Output: 0
Explanation: There is no such common subsequence, so the result is 0.
```

## Approach

### State Definition

Let `dp[i][j]` denote the length of the longest common subsequence between the first `i` characters of `text1` and the first `j` characters of `text2`. Because "first `i` characters" refers to a prefix length rather than an index `i`, empty strings are naturally represented at the boundary: both `dp[0][j]` and `dp[i][0]` are `0`.

### Transition Equation

Compare the last characters of the two prefixes:

- When `text1[i - 1] == text2[j - 1]`, this character can serve as the current end of the common subsequence, appended to the result after removing that character from both sides, so `dp[i][j] = dp[i - 1][j - 1] + 1`;
- When they are not equal, the common subsequence cannot end with both characters at the same time—at least one must be discarded—so we take the larger of the two choices: `dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])`.

Take `text1 = "abcde"` and `text2 = "ace"` as an example. When computing `i = 3, j = 3`, we compare `'c'` and `'e'`. Since they differ, we look back at `dp[2][3]` and `dp[3][2]`. The former already captures `"ac"`, and `dp[5][3]` eventually extends it to `"ace"`.

### Complexity Analysis

Let `m` and `n` be the lengths of the two strings. The 2D table has `(m + 1)(n + 1)` states, and each state requires only constant-time comparisons and assignment, so both time complexity and space complexity are `O(mn)`.

## Implementation

```python
class Solution:
    def longestCommonSubsequence(self, text1: str, text2: str) -> int:
        m, n = len(text1), len(text2)
        dp = [[0] * (n + 1) for _ in range(m + 1)]

        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if text1[i - 1] == text2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1] + 1
                else:
                    dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])

        return dp[m][n]
```

### Code Walkthrough

- **Plus-one dimensions**: `dp` has size `(m + 1) × (n + 1)`, where row 0 and column 0 represent empty prefixes and are naturally initialized to `0`;
- **Minus-one indexing**: `dp[i][j]` describes prefixes of lengths `i` and `j`, so accessing their last characters requires `text1[i - 1]` and `text2[j - 1]`;
- **Top-left on match**: `dp[i - 1][j - 1] + 1` ensures the matching character is consumed only once;
- **Max of top and left on mismatch**: corresponds to discarding the trailing character of `text1` or `text2` respectively while keeping the other side intact for matching.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # Official examples
    assert solution.longestCommonSubsequence("abcde", "ace") == 3  # "ace"
    assert solution.longestCommonSubsequence("abc", "abc") == 3  # Identical strings
    assert solution.longestCommonSubsequence("abc", "def") == 0  # No common characters

    # Edge cases and repeated characters
    assert solution.longestCommonSubsequence("a", "a") == 1  # Single matching character
    assert solution.longestCommonSubsequence("a", "b") == 0  # Single differing character
    assert solution.longestCommonSubsequence("aaaa", "aa") == 2  # Repeated chars cannot exceed shorter string count

    # Subsequence must preserve relative order
    assert solution.longestCommonSubsequence("abc", "cba") == 1  # Only one common character can be chosen
    assert solution.longestCommonSubsequence("abcde", "aec") == 2  # "ac", cannot pick out-of-order "aec"

    # Symmetric under argument swap
    assert solution.longestCommonSubsequence("ace", "abcde") == 3

    # Complex repetitions and interleaving
    assert solution.longestCommonSubsequence("abcba", "abcbcba") == 5  # "abcba"
    assert solution.longestCommonSubsequence("aabaa", "azbaa") == 4  # "abaa"
```

This test suite specifically targets three error-prone areas: repeated characters cannot be counted more times than they appear, common characters must preserve relative order, and the result must be symmetric when swapping the input arguments.

## Summary

- The key to LCS is framing the problem in terms of two prefixes. Defining `dp[i][j]` over prefix lengths rather than indices keeps boundary handling clean;
- Adding 1 from the top-left on a match and taking the max of top and left on a mismatch cleanly covers both "consume the current matching character" and "discard one trailing character";
- Adding out-of-order and repeated-character cases to tests catches transition logic bugs far better than relying solely on official examples.
