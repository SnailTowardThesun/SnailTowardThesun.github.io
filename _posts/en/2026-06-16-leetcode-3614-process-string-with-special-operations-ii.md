---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3614: Process String with Special Operations II"
categories: LeetCode
tags: [String, Simulation]
---

> Reverse thinking is a sharp tool in algorithm design: when forward construction is too costly, tracing backward from the target index often reduces an exponential problem to linear time.

## Problem

**LeetCode 3614. Process String with Special Operations II**

Difficulty: Hard

You are given a string `s` consisting of lowercase English letters and the special characters `*`, `#`, and `%`, along with an integer `k`. Process each character in `s` from left to right:

- Lowercase letter: append it to the end of the result
- `*`: remove the last character of the result string (if it is non-empty)
- `#`: duplicate the current result string and append it to itself (doubling its length)
- `%`: reverse the current result string in place

Return the `k`-th character (0-indexed) of the final processed string. If `k >= final length`, return `'.'`.

### Examples

**Example 1:**
```
Input: s = "a#b%*", k = 1
Output: "a"
Explanation:
  a → "a"
  # → "aa"
  b → "aab"
  % → "baa"
  * → "ba"
  ret[1] = 'a'
```

**Example 2:**
```
Input: s = "cd%#*#", k = 3
Output: "d"
Explanation:
  c → "c"
  d → "cd"
  % → "dc"
  # → "dcdc"
  * → "dcd"
  # → "dcddcd"
  ret[3] = 'd'
```

**Example 3:**
```
Input: s = "z*#", k = 0
Output: "."
Explanation:
  z → "z"
  * → ""
  # → ""
  Length is 0, so k = 0 is out of bounds; return '.'.
```

## Approach

This problem shares the same operation rules as Problem 3612, with a crucial difference: 3612 asks for the entire final string, whereas 3614 only asks for the `k`-th character, with `k` up to 10^15.

**Core Challenge**: The `#` operation (`ret += ret`) causes the string length to grow exponentially. For instance, 60 `#` operations would reach length 2^60, so direct simulation inevitably results in MLE.

**Solution: Reverse Backtracking**

Since we only need the `k`-th character, there is no need to construct the full string. Instead, we trace backward from the final state, mapping the target index `k` step by step back to an original character in the input.

**Algorithm Steps:**

1. **Forward Pass**: Track only the final string length `len` (using `long long`) without storing characters
   - Lowercase letter: `len++`
   - `*`: `len = max(0, len - 1)`
   - `#`: `len *= 2`
   - `%`: `len` remains unchanged

2. **Bounds Check**: If `k >= len`, return `'.'`

3. **Backward Pass**: Traverse `s` from back to front while maintaining `curK` and `len`:
   - **Lowercase letter `c`**: It was appended at the last step at index `len - 1`. If `curK == len - 1`, the answer is `c`; otherwise `len--`
   - **`*`**: A trailing character was removed, so reversing it increments `len++` without affecting `curK`
   - **`#`**: Doubling operation—the first half and second half are identical. Set `len /= 2`; if `curK >= len`, it lies in the second half, so map `curK -= len`
   - **`%`**: Reversal operation—index `curK` maps to `len - 1 - curK`

## Implementation

{% raw %}
```cpp
class Solution {
public:
    char processStr(string s, long long k) {
        long long len = 0;
        for (char c : s) {
            if (c >= 'a' && c <= 'z') {
                len++;
            } else if (c == '*' && len > 0) {
                len--;
            } else if (c == '#') {
                len *= 2;
            }
        }
        if (k >= len) {
            return '.';
        }

        long long curK = k;
        for (int i = (int)s.size() - 1; i >= 0; --i) {
            char c = s[i];
            if (c >= 'a' && c <= 'z') {
                if (curK == len - 1) {
                    return c;
                }
                len--;
            } else if (c == '*') {
                len++;
            } else if (c == '#') {
                len /= 2;
                if (curK >= len) {
                    curK -= len;
                }
            } else if (c == '%') {
                curK = len - 1 - curK;
            }
        }
        return '.';
    }
};
```
{% endraw %}

### Complexity Analysis

- **Time Complexity**: O(n), one forward scan plus one backward scan over the string
- **Space Complexity**: O(1), using only `len` and `curK` without storing the string

## Summary

The essence of this problem is shifting from forward thinking ("build the entire string") to reverse thinking ("track where the target index came from"):

1. Doubling via `#` causes exponential growth, making forward simulation infeasible
2. During reverse backtracking, each operation has a clean index-mapping rule
3. Tracking only a single index `curK` brings space complexity down from O(2^n) to O(1)

For problems where a string grows exponentially but only a specific index is queried, reverse backtracking is the standard technique.
