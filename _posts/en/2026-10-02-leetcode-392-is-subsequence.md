---
lang: en
author: SnailTowardThesun
title: "LeetCode No.392: Is Subsequence"
categories: LeetCode
tags: [Easy, String, Two Pointers]
---

> Subsequences do not need to be contiguous, so greedy matching works: always pick the earliest occurrence in `t` for the current character of `s` to leave maximum room for the rest.

## Problem

LeetCode 392. Is Subsequence

Difficulty: **Easy**

Given two strings `s` and `t`, return `true` if `s` is a subsequence of `t`, or `false` otherwise (i.e., `s` can be formed from `t` by deleting some characters without disturbing the relative order of the remaining characters).

### Examples

```
Input: s = "abc", t = "ahbgdc"
Output: true

Input: s = "axc", t = "ahbgdc"
Output: false
```

## Approach

### Two Pointers Greedy

1. Scan `s` and `t` with pointers `s_p` and `t_p`, respectively.
2. When `s[s_p] == t[t_p]`, advance `s_p`.
3. Advance `t_p` regardless of whether the characters match.
4. `s` is a subsequence of `t` if and only if `s_p` reaches the end of `s`.

For the follow-up where `t` is fixed and many `s` queries arrive, precompute for every position in `t` the next occurrence index of each character (using a table + binary search or DP jump table), allowing each query `s` to be matched in O(|s|) jumps.

### Complexity Analysis

- **Time Complexity**: O(n), where `n` is the length of `t`.
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    bool isSubsequence(string s, string t) {
        size_t s_p = 0, t_p = 0;
        while (s_p < s.size() && t_p < t.size()) {
            if (s[s_p] == t[t_p]) s_p++;
            t_p++;
        }
        return s_p == s.size();
    }
};
```

### Code Walkthrough

- Advancing `t_p` monotonically reflects the greedy choice: matching the current character at the earliest possible position is always optimal.

## Test Cases

```cpp
TEST(top150, 392) {
    Solution s;
    EXPECT_TRUE(s.isSubsequence("abc", "ahbgdc"));
    EXPECT_FALSE(s.isSubsequence("axc", "ahbgdc"));
    EXPECT_TRUE(s.isSubsequence("", "anything"));  // Empty string is a subsequence of any string
}
```

## Summary

1. Use two pointers in a single pass, advancing `s_p` on each match.
2. Greedily match at the earliest occurrence in `t`.
3. For many queries against a fixed `t`, preprocess a next-character position table.

## Supplement: Top 150 C++ Implementation

Below is the current Top 150 implementation, synced to `cplusplus/questions/392.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    bool isSubsequence(string s, string t) {
        size_t s_p = 0;
        size_t t_p = 0;
        while (s_p < s.size() && t_p < t.size()) {
            if (s[s_p] == t[t_p]) {
                s_p++;
            }

            t_p++;
        }

        return s_p == s.size();
    }
};
```
{% endraw %}

### Additional Notes

- This matches the Top 150 source code; if it differs from an earlier snippet above, this section is the current canonical version.
- Key comments from the source (if any) are preserved to clarify variable meanings and boundary handling.
