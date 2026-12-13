---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2914: Minimum Number of Changes to Make Binary String Beautiful"
categories: LeetCode
tags: [Medium, String, Greedy]
---

> Concatenating even-length substrings means every boundary must fall at an even offset. Thus pairs at indices `(0,1)`, `(2,3)`, and so on are never split by a valid partition—this is the key to reducing the problem to independent pair checks.

## Problem

LeetCode 2914. Minimum Number of Changes to Make Binary String Beautiful

Difficulty: **Medium**

You are given a binary string `s` of even length `n`. A string is called **beautiful** if it is possible to partition it into one or more substrings such that each substring has an even length and contains only `'1'`s or only `'0'`s. You can change any character in `s` to `'0'` or `'1'` in one operation. Return the minimum number of changes required to make `s` beautiful.

### Examples

```text
Input: s = "1001"    Output: 2 (change to "1100", partitioned as "11" + "00")
Input: s = "10"      Output: 1
Input: s = "0000"    Output: 0
```

## Approach

### Pair Adjacent Characters

Because every valid substring has an even length, every segment must start at an even index. Adjacent pairs `(s[0], s[1])`, `(s[2], s[3])`, etc. are never split across boundaries. For the string to be beautiful, both characters in every pair must match. Conversely, if every adjacent pair matches, partitioning `s` into 2-character blocks immediately satisfies all requirements.

Each mismatched pair requires at least one flip, and the pairs are completely disjoint. Flipping either character in each mismatched pair achieves this lower bound, so the answer is simply the count of mismatched adjacent pairs.

### Complexity Analysis

- **Time Complexity**: `O(n)` in a single pass.
- **Space Complexity**: `O(1)`.

## Implementation

```python
class Solution:
    def minChanges(self, s: str) -> int:
        ret = 0
        # Pair adjacent characters: if they differ, flip either one (+1)
        for i in range(0, len(s), 2):
            if s[i] != s[i + 1]:
                ret += 1
        return ret
```

### Code Walkthrough

- `range(0, len(s), 2)` steps by 2 so `i` and `i + 1` form a pair; since `s` is guaranteed to have even length, `i + 1` never goes out of bounds.
- There is no need to construct the partition or mutate the string—counting mismatched pairs suffices.
- A generator expression works just as concisely: `sum(s[i] != s[i + 1] for i in range(0, len(s), 2))`.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.minChanges("1001") == 2
    assert solution.minChanges("10") == 1
    assert solution.minChanges("0000") == 0

    # ---- Minimum size ----
    assert solution.minChanges("00") == 0
    assert solution.minChanges("01") == 1

    # ---- Fully alternating: every pair needs one change ----
    assert solution.minChanges("0101") == 2
    assert solution.minChanges("1010") == 2

    # ---- Already valid / single mismatched pair ----
    assert solution.minChanges("1100") == 0
    assert solution.minChanges("110100") == 1  # "11"+"01"+"00", flip one in the middle pair
```

## Summary

1. Any even-length uniform substring can be further split into 2-character pairs, so checking adjacent pairs is sufficient.
2. Each pair is independent: 0 changes if equal, 1 change if different—the greedy choice is optimal.
3. Simply count mismatched pairs without modifying the string: `O(n)` time and `O(1)` extra space.
