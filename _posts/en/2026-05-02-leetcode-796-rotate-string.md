---
lang: en
author: SnailTowardThesun
title: "LeetCode No.796: Rotate String"
categories: LeetCode
tags: [Easy, String]
---

> Check string rotation with concatenation: `s + s` contains every rotation of `s`, giving an elegant linear-time solution.

## Problem

LeetCode 796. Rotate String

Difficulty: **Easy**

Given two strings `s` and `goal`, return `true` if and only if `s` can become `goal` after some number of shifts on `s`.

A shift on `s` consists of moving the leftmost character of `s` to the rightmost position.

### Examples

```
Example 1:
Input: s = "abcde", goal = "cdeab"
Output: true
Explanation:
After one shift, "abcde" becomes "bcdea".
After another shift, "bcdea" becomes "cdeab".
It takes 2 shifts in total to obtain "cdeab".
```

```
Example 2:
Input: s = "abcde", goal = "abced"
Output: false
Explanation: No number of shifts on s can produce "abced".
```

This technique resembles the idea behind a ring buffer, turning a linear string into a circular structure—a pattern commonly used in practice for circular queues, sliding windows, and similar problems.

## Approach

This problem has a remarkably clever solution that avoids simulating any actual rotations.

### Core Idea

1. **Length Check**: If `s` and `goal` have different lengths, return `false` immediately.
2. **String Concatenation**: Concatenate `s` with itself—`s + s` contains every possible rotation of `s`.
3. **Substring Check**: Check whether `goal` is a substring of `s + s`.

### Why Does This Work?

Take `s = "abcde"` as an example:

- `s + s = "abcdeabcde"`
- This string contains every possible rotation:
  - `"abcde"` (0 shifts)
  - `"bcdea"` (1 shift)
  - `"cdeab"` (2 shifts)
  - `"deabc"` (3 shifts)
  - `"eabcd"` (4 shifts)

So all we need to do is check whether `goal` appears inside `s + s`!

## Implementation

```cpp
class Solution {
public:
    bool rotateString(string s, string goal) {
        if (s.length() != goal.length()) {
            return false;
        }

        string combined = s + s;
        return combined.find(goal) != string::npos;
    }
};
```

### Code Walkthrough

1. **Length check** (lines 34-37): First compare the lengths of `s` and `goal`; if they differ, return `false` directly.
2. **Concatenate strings** (line 39): Build `s + s`, which contains all possible rotations.
3. **Find substring** (line 40): Use `find` to check if `goal` is a substring of `combined`, where `string::npos` indicates it was not found.

### Complexity Analysis

- **Time Complexity**: O(n), as both string concatenation and substring search run in linear time.
- **Space Complexity**: O(n), for storing the concatenated string `s + s`.

## Test Cases

```cpp
TEST(Daily, 796) {
    Solution sl;
    auto s = "abcde", goal = "cdeab";
    EXPECT_TRUE(sl.rotateString(s, goal));
}
```

## Summary

The key insight here is noticing that `s + s` contains every possible rotation of `s`. Rather than simulating rotations step by step, we can solve the problem cleanly with string concatenation and a substring search. It is a great example of how spotting a structural invariant can turn a problem into a concise, elegant solution.
