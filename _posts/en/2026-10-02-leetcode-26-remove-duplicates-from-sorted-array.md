---
lang: en
author: SnailTowardThesun
title: "LeetCode No.26: Remove Duplicates from Sorted Array"
categories: LeetCode
tags: [Easy, Array, Two Pointers]
---

> A classic fast-and-slow pointer pattern: the slow pointer writes, the fast pointer scans, and whenever a new distinct value is found, it is copied right after the slow pointer.

## Problem

LeetCode 26. Remove Duplicates from Sorted Array

Difficulty: **Easy**

Given a sorted array, remove the duplicates in-place such that each unique element appears only once, and return the new length using O(1) extra space.

### Examples

```
Input: nums = [1,1,2]
Output: 2, with the first two elements being 1,2

Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5, with the first five elements being 0,1,2,3,4
```

## Approach

### Fast and Slow Pointers

- `i` is the slow pointer marking the end of the deduplicated prefix kept so far.
- `j` is the fast pointer scanning through the array.
- If `nums[i] == nums[j]`: it's a duplicate, so advance `j`.
- Otherwise: copy `nums[j]` to `i + 1` and advance both pointers.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int removeDuplicates(int A[], int n) {
        if (n <= 1) return n;
        int i = 0, j = 1;
        while (j < n) {
            if (A[i] == A[j]) j++;
            else A[++i] = A[j++];
        }
        return i + 1;
    }
};
```

### Code Walkthrough

- If the length is 0 or 1, return it directly; otherwise the new length is `i + 1` (converting 0-based index to count).

## Test Cases

```cpp
TEST(Daily, 26) {
    Solution s;
    int A2[] = {0, 0, 1, 1, 1, 2, 2, 3, 3, 4};
    EXPECT_EQ(s.removeDuplicates(A2, 10), 5);
    int A4[] = {1, 2};
    EXPECT_EQ(s.removeDuplicates(A4, 2), 2);
}
```

## Summary

1. Adjacent duplicates in a sorted array can be removed in a single pass with read/write two pointers.
2. Only write to the slot after the slow pointer when a distinct value is encountered.
3. Return the slow pointer index plus one.
