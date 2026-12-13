---
lang: en
author: SnailTowardThesun
title: "LeetCode No.34: Find First and Last Position of Element in Sorted Array"
categories: LeetCode
tags: [Medium, Array, Binary Search]
---

> Binary search does more than check existence—by continuing to shrink left or right after hitting a match, it pinpoints the exact boundaries of duplicate elements.

## Problem

LeetCode 34. Find First and Last Position of Element in Sorted Array

Difficulty: **Medium**

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value. If `target` is not found in the array, return `[-1, -1]`. You must write an algorithm with `O(log n)` runtime complexity.

### Examples

```
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]

Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]

Input: nums = [], target = 0
Output: [-1,-1]
```

## Approach

### Two Opposite-Direction Binary Searches

Standard binary search returns immediately upon finding any `target`, but here we need both endpoints, so we keep narrowing the search window after a hit:

1. **Find the left boundary**: Whenever `nums[mid] == target`, record `mid` and set `right = mid - 1` to keep searching leftward for a smaller index.
2. **Check existence**: If the first pass finds nothing, `target` is absent, so return `[-1, -1]` immediately.
3. **Find the right boundary**: Whenever `nums[mid] == target`, record `mid` and set `left = mid + 1` to keep searching rightward for a larger index.

The second pass can initialize `left` directly to `first`, since the rightmost occurrence cannot precede the leftmost one.

### Complexity Analysis

- **Time Complexity**: `O(log n)`, consisting of two independent binary searches.
- **Space Complexity**: `O(1)`, using only a constant number of index variables.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    vector<int> searchRange(vector<int>& nums, int target) {
        if (nums.empty()) {
            return {-1, -1};
        }

        int first = -1;
        int last = -1;
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;

        // First pass: keep shrinking left even on a match so first ends up at the leftmost index.
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                first = mid;
            }

            if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        if (first == -1) {
            return {-1, -1};
        }

        left = first;
        right = static_cast<int>(nums.size()) - 1;

        // Second pass: keep shrinking right even on a match so last ends up at the rightmost index.
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                last = mid;
            }

            if (nums[mid] <= target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return {first, last};
    }
};
```
{% endraw %}

### Code Walkthrough

- The first pass branches on `nums[mid] < target`, shrinking `right` both when `nums[mid] > target` and when `nums[mid] == target`, converging on the leftmost position.
- The second pass branches on `nums[mid] <= target`, advancing `left` on a match as well, converging on the rightmost position.
- `left + (right - left) / 2` avoids potential integer overflow when computing `mid`.

## Test Cases

{% raw %}
```cpp
TEST(Top150, 34) {
    Solution s;
    vector<int> nums{5, 7, 7, 8, 8, 10};
    EXPECT_EQ(s.searchRange(nums, 8), (vector<int>{3, 4}));
    EXPECT_EQ(s.searchRange(nums, 7), (vector<int>{1, 2}));
    EXPECT_EQ(s.searchRange(nums, 11), (vector<int>{-1, -1}));

    vector<int> allSame{2, 2, 2, 2};
    EXPECT_EQ(s.searchRange(allSame, 2), (vector<int>{0, 3}));
}
```
{% endraw %}

## Summary

1. Finding duplicate boundaries splits cleanly into two binary searches: leftmost occurrence and rightmost occurrence.
2. Recording the match without returning early allows the interval to continue shrinking toward the desired boundary.
3. Running two passes keeps the overall runtime at `O(log n)`.
