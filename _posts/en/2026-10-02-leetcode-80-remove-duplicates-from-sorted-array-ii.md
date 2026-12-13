---
lang: en
author: SnailTowardThesun
title: "LeetCode No.80: Remove Duplicates from Sorted Array II"
categories: LeetCode
tags: [Medium, Array, Two Pointers]
---

> Add a "seen twice" flag to the standard deduplication two-pointer pattern: keep the second occurrence of a value and skip from the third onward. Generalizing to `k` occurrences only requires replacing the flag with a counter.

## Problem

LeetCode 80. Remove Duplicates from Sorted Array II

Difficulty: **Medium**

Given a sorted array, remove duplicates in-place such that each unique element appears at most twice, and return the new length using O(1) extra space.

### Examples

```
Input: nums = [1,1,1,2,2,3]
Output: 5, with the first five elements being 1,1,2,2,3

Input: nums = [0,0,1,1,1,1,2,3,3]
Output: 7, with the first seven elements being 0,0,1,1,2,3,3
```

## Approach

### Two Pointers + Duplicate Flag

- `startPosition`: end of the kept region; `isRepeated`: whether the current value has already appeared twice.
- When encountering a new value: write it to the next slot and reset the flag.
- When encountering the same value while the flag is `false`: this is its second occurrence, so write it and set the flag to `true`.
- When encountering the same value again: third occurrence or beyond, skip it.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int removeDuplicates(int A[], int n) {
        if (n == 0) return 0;
        int startPosition = 0;
        bool isRepeated = false;
        for (int i = 1; i < n; i++) {
            if (A[i] != A[startPosition]) {
                isRepeated = false;
                startPosition++;
                A[startPosition] = A[i];
            } else {
                if (isRepeated == false) {
                    startPosition++;
                    A[startPosition] = A[i];
                    isRepeated = true;
                }
            }
        }
        return startPosition + 1;
    }
};
```

### Code Walkthrough

- A more general pattern checks `nums[start - 2] != nums[i]`: as long as the element two positions back in the kept region differs, the current element can be written, which easily generalizes to keeping at most `k` duplicates.

## Test Cases

```cpp
TEST(Daily, 80) {
    Solution s;
    int A1[] = {1, 1, 1, 2, 2, 3};
    EXPECT_EQ(s.removeDuplicates(A1, 6), 5);
    int A2[] = {0, 0, 1, 1, 1, 1, 2, 3, 3};
    EXPECT_EQ(s.removeDuplicates(A2, 9), 7);
}
```

## Summary

1. Separate read and write pointers, using a flag to allow at most two occurrences per value;
2. Keep and mark the second occurrence, then skip subsequent duplicates;
3. Generalizing to `k` occurrences can be written by comparing against the `k`-th most recent kept element.
