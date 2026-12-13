---
lang: en
author: SnailTowardThesun
title: "LeetCode No.242: Valid Anagram"
categories: LeetCode
tags: [Easy, String, Hash Table]
---

> Anagram detection is a fundamental building block for spell checkers and word clouds, with sorting and frequency counting as its two classic approaches.

## Problem

LeetCode 242. Valid Anagram

Difficulty: **Easy**

Given two strings `s` and `t`, return `true` if `t` is an **anagram** of `s`, and `false` otherwise.

An anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

Follow-up: What if the inputs contain Unicode characters? How would you adapt your solution to such a case?

### Examples

```
Input: s = "anagram", t = "nagaram"
Output: true

Input: s = "rat", t = "car"
Output: false
```

## Approach

### Sort and Compare

The essence of an anagram is having **the exact same characters, merely in a different order**. Sorting eliminates ordering differences, so we can simply sort and compare.

1. **Fast path**: If `s == t`, identical strings are trivially anagrams—return `true`;
2. **Length guard**: Strings of different lengths can never be anagrams—return `false`;
3. **Sort and compare**: `sort` both strings and compare character by character, returning `false` on any mismatch.

Follow-up thought: For Unicode characters, a fixed 26-element array no longer suffices; switch to an `unordered_map` for frequency counting, keeping the same logic with an unbounded key space.

### Complexity Analysis

- **Time Complexity**: O(n log n), where n is the string length, dominated by sorting.
- **Space Complexity**: O(log n), for the sorting recursion stack.

## Implementation

```cpp
class Solution {
   public:
    bool isAnagram(string s, string t) {
        if (s == t) {
            return true;
        }

        if (s.length() != t.length()) {
            return false;
        }

        sort(s.begin(), s.end());
        sort(t.begin(), t.end());
        for (auto i = 0; i < s.length(); i++) {
            if (s.at(i) != t.at(i)) {
                return false;
            }
        }

        return true;
    }
};
```

### Code Walkthrough

- **Two early returns**: Immediately accept equal strings and reject unequal lengths to skip unnecessary sorting.
- **Equivalence after sorting**: Two strings are anagrams if and only if they are identical once sorted—the theoretical foundation of this algorithm.
- **Follow-up adaptability**: When the character set grows, swap a fixed frequency array for a hash table; the sorting approach itself already supports arbitrary character sets out of the box.

## Test Cases

```cpp
TEST(top150, 242) {
    Solution solution;
    auto s = "anagram", t = "nagaram";
    auto ret = solution.isAnagram(s, t);
    EXPECT_TRUE(ret == true);
}
```

## Summary

1. Anagrams ⟺ identical after sorting;
2. Different lengths can be rejected upfront before sorting;
3. O(n log n) time; if O(n) time is needed, use a 26-slot frequency array.
