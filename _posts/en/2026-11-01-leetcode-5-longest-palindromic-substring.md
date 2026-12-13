---
lang: en
author: SnailTowardThesun
title: "LeetCode No.5: Longest Palindromic Substring"
categories: LeetCode
tags: [Medium, Dynamic Programming, String, Palindrome, Top 150]
---

> There are two equivalent ways to identify palindromes: interval DP ("equal endpoints with a palindromic interior") and expanding around centers. The former has an easy-to-prove transition and computes palindromicity for all substrings as a byproduct, while the latter has smaller constants—both converge at `O(n²)`.

## Problem

LeetCode 5. Longest Palindromic Substring

Difficulty: **Medium**

Given a string `s`, return the longest palindromic substring in `s`. If there are multiple longest palindromic substrings, return any one of them.

Constraints:

- `1 <= s.length <= 1000`
- `s` consist of only digits and English letters

### Examples

```text
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.
```

```text
Input: s = "cbbd"
Output: "bb"
```

## Approach

### Interval DP: The Recursive Structure of Palindromes

Let `dp[i][j]` be whether `s[i..j]` is a palindrome. The definition of a palindrome is naturally recursive: **matching endpoints, and still a palindrome after stripping both ends**:

- Length 1: `dp[i][i] = True`;
- Length 2 or 3: matching endpoints suffice (0 or 1 character in between cannot break symmetry)—when `j - i < 3`, no interior lookup is needed;
- Longer: `dp[i][j] = (s[i] == s[j]) and dp[i+1][j-1]`.

Enumerate **substring length** from `2` to `n` in the outer loop and left endpoint `i` in the inner loop, ensuring shorter interior substrings are already computed before `dp[i][j]`. Track the starting index and length of the longest palindrome found along the way.

### A `==` Typo: Caught by `ruff`

In the first draft, "set `False` when `s[i] != s[j]`" was accidentally written as `dp[i][j] == False`—**a comparison instead of an assignment**. It happened not to fail only because `dp` is initialized to all `False`, so the no-op comparison left the value `False` anyway. Bugs like this—dead statements masked by initial values—are notoriously hard to spot by eye, yet `ruff` immediately flagged it via `B015` (useless comparison) and `E712` (comparison to `False`). Fixing it to `=` makes the intent explicit rather than relying on an initialization coincidence.

### Two Pitfalls While Constructing Max-Length Test Data

To cover the `1000`-character upper bound, I tried to hand-craft a "long string with a unique palindrome in the middle." Two attempts failed brute-force verification:

1. `"abc"*332 + "aba" + "abc"` — the seam `"aba" + "abc"` unexpectedly formed the 4-character palindrome `"baab"`, longer than the intended `"aba"`;
2. `"ab"*498 + ...` — even worse: **an alternating string is itself a giant 995-character palindrome** (`"abab...a"` equals its reverse).

Only `"abc"*332 + "q"*7 + "abc"` passed an `O(n³)` brute-force check confirming a unique longest palindrome of length `7`. Lesson learned: always verify extreme test inputs by brute force before turning them into assertions—intuition is unreliable on combinatorial string patterns.

### Complexity Analysis

- Time Complexity: `O(n^2)` — nested enumeration over length and left endpoint, `O(1)` per cell
- Space Complexity: `O(n^2)`; expand-around-center achieves `O(1)` space, and Manacher's algorithm achieves `O(n)` time

## Implementation

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        if len(s) < 2:
            return s

        n = len(s)
        dp = [[False] * n for _ in range(n)]
        for i in range(n):
            dp[i][i] = True

        max_len = 1
        begin = 0

        for length in range(2, n + 1):  # Enumerate substring length
            for i in range(n):  # Enumerate left endpoint
                j = length + i - 1  # Right endpoint
                if j >= n:
                    break

                if s[i] != s[j]:
                    dp[i][j] = False  # Originally mistyped as == (no-op, masked by False init)
                else:
                    if j - i < 3:  # Length 2 or 3: equal endpoints suffice
                        dp[i][j] = True
                    else:
                        dp[i][j] = dp[i + 1][j - 1]  # Depends on interior substring
                if dp[i][j] and j - i + 1 > max_len:
                    max_len = j - i + 1
                    begin = i

        return s[begin : begin + max_len]


def test_solution() -> None:
    solution = Solution()
    # Official examples (accept any valid answer when not unique)
    assert solution.longestPalindrome("babad") in ("bab", "aba")
    assert solution.longestPalindrome("cbbd") == "bb"
    # Edge cases: single char / two distinct chars
    assert solution.longestPalindrome("a") == "a"
    assert solution.longestPalindrome("ac") in ("a", "c")
    assert solution.longestPalindrome("bb") == "bb"
    # Unique answer: full-string palindromes (odd/even length) and middle palindromes
    assert solution.longestPalindrome("abcba") == "abcba"
    assert solution.longestPalindrome("abccba") == "abccba"
    assert solution.longestPalindrome("forgeeksskeegfor") == "geeksskeeg"
    assert solution.longestPalindrome("abacab") == "bacab"
    assert solution.longestPalindrome("aaaa") == "aaaa"
    # When no palindrome of length >= 2 exists, any single character is valid (property check)
    r = solution.longestPalindrome("abcda")
    assert len(r) == 1 and r in "abcda"
    # Upper-bound length inputs: all-identical string; periodic "abc" with a unique long palindrome (brute-force verified)
    assert solution.longestPalindrome("a" * 1000) == "a" * 1000
    assert solution.longestPalindrome("abc" * 332 + "q" * 7 + "abc") == "q" * 7
```

### Code Walkthrough

- Looping over length in the outer loop rather than left endpoint is the standard interval-DP order: `dp[i+1][j-1]` is shorter than `dp[i][j]`, so shorter substrings must be computed first;
- `j - i < 3` handles both length-2 and length-3 base cases in a single condition without separate initialization;
- Ambiguous inputs (such as `"babad"`) use `in ("bab", "aba")` to accept any valid answer, while exact assertions are reserved for inputs with a unique longest palindrome;
- Both max-length test cases (all-identical characters and periodic filler with a unique palindrome block) were verified for uniqueness by brute force.

## Summary

- The recursive structure of palindromes—"equal endpoints + palindromic interior"—maps directly to interval DP, with length-ordered enumeration guaranteeing dependency readiness;
- Dead statements masked by table initialization (like `==` instead of `=`) evade manual inspection but are caught instantly by a linter—the stronger the DP table's initial semantics, the more suspicious you should be of "works by coincidence";
- Hand-crafted extreme test cases (long strings, unique palindromes) must be verified by brute force before entering the test suite: alternating strings are giant palindromes themselves, and seam boundaries can sprout unexpected short palindromes.
