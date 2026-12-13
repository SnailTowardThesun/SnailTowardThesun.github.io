---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1848: Minimum Distance to the Target Element"
categories: LeetCode
tags: [Easy, Array]
---

> In a standard (non-circular) array, the distance between two indices is simply `|i - j|`, so a single pass tracking the minimum suffices.

## Problem

LeetCode 1848. Minimum Distance to the Target Element

Difficulty: **Easy**

Given a **0-indexed** integer array `nums` and two integers `target` and `start`, find an index `i` such that `nums[i] == target` and `abs(i - start)` is minimized. Return the minimum value of `abs(i - start)`.

### Examples

```
Example 1:
Input: nums = [1, 2, 3, 4, 5], target = 5, start = 3
Output: 1
Explanation: nums[4] = 5, |4 - 3| = 1.

Example 2:
Input: nums = [1], target = 1, start = 0
Output: 0
```

## Approach

### Single Pass Tracking the Minimum

Because the array is not circular, the distance between two positions is just the absolute difference of their indices.

1. Initialize `ret = INT_MAX`.
2. Traverse the array; whenever `nums[i] == target`, update `ret = min(ret, abs(i - start))`.
3. Return `ret`.

### Complexity Analysis

- **Time Complexity**: O(n), single pass.
- **Space Complexity**: O(1), only constant extra variables.

## Implementation

```cpp
class Solution {
   public:
    int getMinDistance(vector<int>& nums, int target, int start) {
        int ret = INT_MAX;
        for (int i = 0; i < nums.size(); ++i) {
            if (nums[i] == target) {
                ret = min(ret, abs(i - start));
            }
        }
        return ret;
    }
};
```

### Code Walkthrough

- `abs(i - start)`: direct index distance in a non-circular array.
- Check every index where `nums[i] == target` and maintain the minimum distance.

## Test Cases

```cpp
TEST(Daily, 1848) {
    Solution s;
    auto nums = vector<int>{1, 2, 3, 4, 5};
    auto target = 5, start = 3;
    auto ret = s.getMinDistance(nums, target, start);
    EXPECT_EQ(ret, 1);
}
```

## Summary

This problem represents the most basic form of array index distance:

1. Non-circular array -> distance = `|i - j|`
2. Circular array -> distance = `min(|i - j|, n - |i - j|)`

A single linear scan maintaining the minimum is all it takes, making it a great starting point for array distance problems.
