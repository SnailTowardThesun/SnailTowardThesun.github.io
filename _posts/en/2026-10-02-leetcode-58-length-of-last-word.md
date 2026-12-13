---
lang: en
author: SnailTowardThesun
title: "LeetCode No.58: Length of Last Word"
categories: LeetCode
tags: [Easy, String]
---

> Scan backward from the end: skip trailing spaces first, then count characters until the next space—two `while` loops suffice without splitting the entire string.

## Problem

LeetCode 58. Length of Last Word

Difficulty: **Easy**

Given a string consisting of words and spaces, return the length of the last word in the string.

### Examples

```
Input: "Hello World"                 Output: 5
Input: "   fly me   to   the moon  " Output: 4
Input: "luffy is still joyboy"       Output: 6
```

## Approach

### Reverse Scan

1. Start from the last character and skip all trailing spaces.
2. Continue moving backward, counting consecutive non-space characters until a space or the start of the string is reached.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int lengthOfLastWord(string s) {
        int count = 0;
        int i = s.length() - 1;

        while (i >= 0 && s[i] == ' ') i--;
        while (i >= 0 && s[i] != ' ') {
            count++;
            i--;
        }
        return count;
    }
};
```

## Test Cases

```cpp
TEST(Daily, 58) {
    Solution s;
    EXPECT_EQ(s.lengthOfLastWord("Hello World"), 5);
    EXPECT_EQ(s.lengthOfLastWord("   fly me   to   the moon  "), 4);
    EXPECT_EQ(s.lengthOfLastWord("a"), 1);
}
```

## Summary

1. Scanning backward naturally locates the last word.
2. Skipping spaces before counting ensures trailing spaces have no effect.
3. O(n) time and O(1) space.
