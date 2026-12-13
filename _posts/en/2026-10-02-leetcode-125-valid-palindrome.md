---
lang: en
author: SnailTowardThesun
title: "LeetCode No.125: Valid Palindrome"
categories: LeetCode
tags: [Easy, String, Two Pointers]
---

> Clean the data first, then check: palindrome comparison itself takes only O(n), while the real work here lies in preprocessing to keep only alphanumeric characters in lowercase.

## Problem

LeetCode 125. Valid Palindrome

Difficulty: **Easy**

Given a string, determine whether it is a palindrome considering only alphanumeric characters and ignoring cases.

### Examples

```
Input: "A man, a plan, a canal: Panama"
Output: true (cleaned to "amanaplanacanalpanama")

Input: "race a car"
Output: false (cleaned to "raceacar")
```

## Approach

### Preprocessing + Two Pointers

1. Traverse the original string: keep lowercase letters and digits as-is, convert uppercase letters to lowercase, and discard all other characters.
2. Compare from both ends inward on the cleaned string using two pointers, returning `false` if any mismatch is found.

As a follow-up optimization, two pointers can skip invalid characters directly on the original string without extra storage, achieving O(1) space.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(n) for the cleaned string; O(1) with in-place two pointers.

## Implementation

```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        string helper = "";
        for (char i : s) {
            if (i >= 'a' && i <= 'z') {
                helper += i;
            } else if (i >= 'A' && i <= 'Z') {
                helper += (char)tolower(i);
            } else if (i >= '0' && i <= '9') {
                helper += i;
            }
        }

        for (int i = 0, j = (int)helper.size() - 1; i < j; i++, j--) {
            if (helper[i] != helper[j]) return false;
        }
        return true;
    }
};
```

### Code Walkthrough

- The three valid character classes are handled separately, calling `tolower` only on uppercase letters.

## Test Cases

```cpp
TEST(top150, 125) {
    Solution s;
    EXPECT_TRUE(s.isPalindrome("A man, a plan, a canal: Panama"));
    EXPECT_FALSE(s.isPalindrome("race a car"));
    EXPECT_TRUE(s.isPalindrome("0P") == false);
}
```

## Summary

1. Clean first, then compare—separating responsibilities;
2. Use inward two pointers during the comparison phase;
3. Skip invalid characters in place on the original string when O(1) space is required.

## Appendix: Top 150 C++ Implementation

Below is the current Top 150 source implementation, synced to `cplusplus/questions/125.cpp`.

{% raw %}
```cpp
#include <cctype>
#include <vector>

using namespace std;

class Solution {
   public:
    bool isPalindrome(string s) {
        string helper = "";
        for (auto i : s) {
            if (i >= 'a' && i <= 'z') {
                helper += i;
            } else if (i >= 'A' && i <= 'Z') {
                helper += tolower(i);
            } else if (i >= '0' && i <= '9') {
                helper += i;
            }
        }

        for (int i = 0, j = helper.size() - 1; i < j; i++, j--) {
            if (helper[i] != helper[j]) {
                return false;
            }
        }

        return true;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation stays aligned with the Top 150 source; if it differs from the earlier version above, treat this section as the current reference.
- Key comments from the source (if any) are preserved for checking variable meanings and edge-case handling.
