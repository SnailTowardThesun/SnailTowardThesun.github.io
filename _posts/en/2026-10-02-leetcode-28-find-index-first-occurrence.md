---
lang: en
author: SnailTowardThesun
title: "LeetCode No.28: Find the Index of the First Occurrence in a String"
categories: LeetCode
tags: [Easy, String]
---

> Filter out most starting indices by checking the first character first, then compare character by character where the first characters match—brute-force matching is the easiest approach to write bug-free on an interview whiteboard.

## Problem

LeetCode 28. Find the Index of the First Occurrence in a String

Difficulty: **Easy**

Given two strings `haystack` and `needle`, return the index of the first occurrence of `needle` in `haystack`, or `-1` if `needle` is not part of `haystack`.

### Examples

```
Input: haystack = "sadbutsad", needle = "sad"    Output: 0
Input: haystack = "leetcode", needle = "leeto"   Output: -1
```

## Approach

### Brute-Force Matching (First-Character Pruning)

1. Only enumerate starting indices `i ∈ [0, n - m]` that have enough remaining characters to fit `needle`.
2. Only compare character by character when `haystack[i]` matches `needle[0]`.
3. If all characters match, return `i` immediately; otherwise continue to the next starting index.

### Complexity Analysis

- **Time Complexity**: O(n × m) in the worst case; KMP can optimize this to O(n + m).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int strStr(string haystack, string needle) {
        int n = haystack.length();
        int m = needle.length();

        for (int i = 0; i < n - m + 1; i++) {
            if (haystack.at(i) == needle.at(0)) {
                bool is_equal = true;
                for (int j = 0; j < m; j++) {
                    if (haystack.at(i + j) != needle.at(j)) {
                        is_equal = false;
                        break;
                    }
                }
                if (is_equal) return i;
            }
        }
        return -1;
    }
};
```

### Code Walkthrough

- The loop upper bound `n - m + 1` guarantees at least `m` characters remain from the starting index.
- After `break`, the outer loop advances to the next starting index, which is the "fallback on mismatch" of brute-force matching.

## Test Cases

```cpp
TEST(TOP150, 28) {
    Solution s;
    EXPECT_EQ(s.strStr("sadbutsad", "sad"), 0);
    EXPECT_EQ(s.strStr("leetcode", "leeto"), -1);
}
```

## Summary

1. Enumerate valid starting indices and prune by checking the first character first;
2. Use the boundary `n - m + 1` to prevent out-of-bounds access;
3. Switch to KMP when linear time complexity is required.

## Supplement: Top 150 C++ Implementation

Below is the implementation from the current Top 150 source code, synced to `cplusplus/questions/28.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    int strStr(string haystack, string needle) {
        auto ret = -1;

        int n = haystack.length();
        int m = needle.length();

        for (int i = 0; i < n - m + 1; i++) {
            if (haystack.at(i) == needle.at(0)) {
                auto is_equal = true;
                for (int j = 0; j < m; j++) {
                    if (haystack.at(i + j) != needle.at(j)) {
                        is_equal = false;
                        break;
                    }
                }

                if (is_equal) {
                    return i;
                }
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from the earlier version above, this section reflects the current version.
- Key comments from the source code (if any) are preserved to make it easy to cross-reference variable meanings and boundary handling.
