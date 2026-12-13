---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2840: Check if Strings Can be Made Equal With Operations II"
categories: LeetCode
tags: [Medium, String, Hash Table]
---

> "Swapping only when the index difference is even" is equivalent to "rearranging even and odd indices independently," which can be checked in a single pass with frequency counting.

## Problem

LeetCode 2840. Check if Strings Can be Made Equal With Operations II

Difficulty: **Medium**

You are given two strings `s1` and `s2` of length `n`, consisting of lowercase English letters. You may apply the following operation any number of times on either string: choose two indices `i` and `j` such that `i < j` and `j - i` is even, and swap the two characters. Determine whether the two strings can be made equal.

### Examples

```
Example 1:
Input: s1 = "abcdba", s2 = "cabdab"
Output: true

Example 2:
Input: s1 = "abe", s2 = "bea"
Output: false
```

## Approach

### Parity-Grouped Counting

Key observation: `j - i` is even if and only if `i` and `j` have the same parity. Therefore:
- Characters at even indices can only be rearranged among even indices.
- Characters at odd indices follow the same rule, and the two groups never interfere with each other.

Thus, we only need to check whether `s1` and `s2` have the exact same character multiset at even indices and the exact same character multiset at odd indices.

Counting implementation: maintain two size-26 frequency arrays; in a single pass, increment counts for `s1` and decrement counts for `s2`. The multisets match if and only if all counts end at `0`.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1), using two fixed-size arrays.

## Implementation

```cpp
class Solution {
   public:
    bool checkStrings(string s1, string s2) {
        vector<int> even_counts(26, 0);
        vector<int> odd_counts(26, 0);

        for (int i = 0; i < s1.length(); i++) {
            if (i % 2 == 0) {
                even_counts[s1[i] - 'a']++;
                even_counts[s2[i] - 'a']--;
            } else {
                odd_counts[s1[i] - 'a']++;
                odd_counts[s2[i] - 'a']--;
            }
        }

        for (int i = 0; i < 26; i++) {
            if (even_counts[i] != 0 || odd_counts[i] != 0) return false;
        }
        return true;
    }
};
```

### Code Walkthrough

- The source file also keeps a sorting-based version (O(n log n)); the counting approach here is its linear-time optimization.
- Combining `+1` and `-1` into a single array avoids counting and comparing two separate tables.

## Test Cases

```cpp
TEST(Daily, 2840) {
    Solution s;
    EXPECT_TRUE(s.checkStrings("abcdba", "cabdab"));
}
```

## Summary

1. Even difference ⟺ same parity, so even and odd positions rearrange independently.
2. Check whether the character multisets match across both parity groups.
3. Frequency counting achieves O(n) time and O(1) space.
