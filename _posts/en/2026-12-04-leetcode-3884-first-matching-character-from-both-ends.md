---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3884: First Matching Character From Both Ends"
categories: LeetCode
tags: [Easy, String, Two Pointers]
---

> The indices of a symmetric pair always sum to `n - 1`, so the mirror of `s[i]` is `s[n - i - 1]`. Palindrome checks inspect the exact same pairs but require every pair to match; here, we stop at the very first matching pair.

## Problem

Given a string `s` of length `n` consisting only of lowercase English letters, return the smallest index `i` such that `s[i] == s[n - i - 1]`. If no such index exists, return `-1`. Constraints: `1 <= n <= 100`. [LeetCode 3884. First Matching Character From Both Ends (Easy)](https://leetcode.com/problems/first-matching-character-from-both-ends/description/)

### Examples

```text
s = "abcacbd" → 1.  Characters at index 1 and index 5 are both 'b'.
s = "abc"     → 1.  Index 1 is the exact middle, matching itself ('b').
s = "abcdab"  → -1. No symmetric pair of characters matches.
```

## Approach

Indices `i` and `n - i - 1` sit at equal distance from both ends, forming a symmetric pair. Incrementing `i` from `0`, each iteration compares the `i`-th character from the left with the `i`-th character from the right (`n - i - 1` acts as a right pointer moving leftward in lockstep). Because `i` increases monotonically, the first match immediately yields the smallest valid index.

We only need to scan up to `i = n // 2`. Any larger index `i` corresponds to a pair already checked earlier at `n - i - 1`; if that pair had matched, the function would already have returned.

When `n` is odd, `i = n // 2` is the center character, which always equals itself — so an odd-length string always has a solution. An even-length string has no center character, so all symmetric pairs can mismatch, in which case the loop finishes and returns `-1`.

For `"abcdab"` (`n = 6`, `n // 2 = 3`): `i = 0` compares `'a'` and `'b'`, `i = 1` compares `'b'` and `'a'`, and `i = 2` compares `'c'` and `'d'`. None match, so the function returns `-1`.

### Complexity Analysis

The loop runs at most `n // 2 + 1` times with one character comparison per iteration, giving `O(n)` time. Only three scalar variables (`n`, `half`, `i`) are used, for `O(1)` extra space.

## Implementation

```python
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        n = len(s)
        half = n // 2
        for i in range(half + 1):
            if s[i] == s[n-i-1]:
                return i
        return -1
```

### Code Walkthrough

`half` is the middle index, and `range(half + 1)` lets `i` iterate from `0` through `half`, paired with `n - i - 1`. On the first matching pair, `i` is returned immediately. If the loop completes naturally, no pair matched and `-1` is returned.

For even-length strings, `i == half` checks the same pair as `i == half - 1` in reverse order. If that pair matched, it would have already returned at `half - 1`, so that extra final check never changes the result.

On `"abcacbd"`, `i = 0` compares `'a'` vs `'d'` (mismatch), then `i = 1` compares `'b'` vs `'b'` (match) and returns `1`.

## Test Cases

Alongside the three official examples, we add boundary cases and exhaustively verify all strings of length 1 to 8 over `'a'`, `'b'`, `'c'` against a direct definition-based scan.

```python
solution = Solution()

# Official examples
assert solution.firstMatchingIndex("abcacbd") == 1
assert solution.firstMatchingIndex("abc") == 1
assert solution.firstMatchingIndex("abcdab") == -1

# Edge cases
assert solution.firstMatchingIndex("a") == 0
assert solution.firstMatchingIndex("ab") == -1
assert solution.firstMatchingIndex("abba") == 0
assert solution.firstMatchingIndex("abcde") == 2  # Odd length stops at exact center
assert solution.firstMatchingIndex("xyzzab") == 2  # Even length, innermost pair matches

# Exhaustive cross-check
words = [""]
for _ in range(8):
    words = [word + ch for word in words for ch in "abc"]
    for word in words:
        expected = next((i for i in range(len(word)) if word[i] == word[len(word) - i - 1]), -1)
        assert solution.firstMatchingIndex(word) == expected, word
```

## Summary

The mirror index of `s[i]` is `s[n - i - 1]`. Scanning the first half from left to right and returning on the first match finds the minimum index. Odd-length strings always match at or before the center, while only even-length strings can return `-1`.
