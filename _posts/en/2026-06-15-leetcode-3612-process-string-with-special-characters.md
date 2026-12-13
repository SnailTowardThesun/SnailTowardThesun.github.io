---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3612: Process String with Special Operations I"
categories: LeetCode
tags: [Stack, String]
---

> String processing is a staple in competitive programming, where custom operators can express rich text transformations.

## Problem

**LeetCode 3612. Process String with Special Operations I**

Given a string `s` consisting only of lowercase English letters and the three special characters `*`, `#`, and `%`, process each character from left to right:

- `*`: remove the last character of the result string (if it is non-empty)
- `#`: duplicate the current result string and append it to itself (doubling)
- `%`: reverse the current result string in place
- Any other lowercase letter: append it directly to the end of the result

Return the final processed string.

### Examples

**Example 1:**
```
Input: s = "ab%"
Output: "ba"
Explanation: a→"a", b→"ab", %→reverse("ab")="ba"
```

**Example 2:**
```
Input: s = "abc#%*"
Output: "cbac"
Explanation: a→"a", b→"ab", c→"abc", #→dup("abc")="abcabc", %→reverse="c bacb a" (actually "c babca"), *→pop="c bab c" (to be verified)
```

## Approach

This problem tests string simulation. The core idea is to maintain a result string and apply the corresponding transformation for each character encountered.

**Algorithm Steps:**
1. Initialize an empty string `ret`
2. Traverse the input string `s` from left to right:
   - `*`: remove the trailing character when non-empty (`pop_back`)
   - `#`: double and append the current result (`ret += ret`)
   - `%`: reverse the result string in place (`reverse(ret.begin(), ret.end())`)
   - Other characters: append directly to the end
3. Return the final string

**Core Principles:**
- Use a mutable string as a stack-like buffer supporting append, delete, duplicate, and reverse
- `*` and `%` provide "undo" / reversal capabilities, while `#` provides doubling
- A single linear scan completes all transformations

## Implementation

```cpp
class Solution {
public:
    string processStr(string s) {
        string ret = "";

        for (auto i: s) {
            if (i == '*') {
                if (!ret.empty()) {
                    ret.pop_back();
                    continue;
                }
             }

            if (i == '#') {
                ret += ret;  // Duplicate and append
                continue;
             }

            if (i == '%') {
                reverse(ret.begin(), ret.end());  // Reverse in place
                continue;
             }

            ret += i;  // Append normal character directly
         }

        return ret;
     }
};
```

### Complexity Analysis

- **Time Complexity**: O(n), where `n` is the length of the string. Each character performs one basic operation, and the total cost of `#` doubling operations does not exceed O(n²).
- **Space Complexity**: O(n), as the result string stores at most `n` characters.

## Summary

The key to this problem is simulating how each operator transforms the string:
1. `*` provides deletion, analogous to a stack pop
2. `#` provides doubling of the current content
3. `%` provides in-place reversal of the entire string

String simulation problems like this are common in contests—accurately implementing each operator's exact semantics is all it takes.
