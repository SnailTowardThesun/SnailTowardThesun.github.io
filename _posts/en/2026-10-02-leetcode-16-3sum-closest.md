---
lang: en
author: SnailTowardThesun
title: "LeetCode No.16: 3Sum Closest"
categories: LeetCode
tags: [Medium, Array, Two Pointers, Sorting]
---

> A variant of 3Sum: instead of collecting triplets, only maintain the sum with the minimum difference from `target`—and return immediately if the difference hits 0.

## Problem

LeetCode 16. 3Sum Closest

Difficulty: **Medium**

Given an integer array `nums` and an integer `target`, find three integers in `nums` such that their sum is closest to `target`, and return the sum of the three integers. Assume that each input has exactly one solution.

### Examples

```
Input: nums = [-1,2,1,-4], target = 1
Output: 2
Explanation: The sum closest to target is 2 (-1 + 2 + 1 = 2).
```

## Approach

### Sorting + Two Pointers

1. After sorting, fix `nums[pos]` and scan the remaining range with two pointers.
2. At each step, compute the three-element sum `tmp` and update the answer if `abs(tmp - target) < abs(ret - target)`.
3. Move the left pointer if `tmp < target`; otherwise move the right pointer.
4. When `ret == target`, the difference is already 0—no closer sum is possible, so return immediately.

### Complexity Analysis

- **Time Complexity**: O(n²).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int threeSumClosest(vector<int>& nums, int target) {
        int ret = nums[0] + nums[1] + nums[2];
        sort(nums.begin(), nums.end());

        for (int pos = 0; pos < nums.size(); pos++) {
            int left = pos + 1, right = nums.size() - 1;
            while (left < right) {
                int tmp = nums[pos] + nums[left] + nums[right];
                if (abs(tmp - target) < abs(ret - target)) ret = tmp;
                if (ret == target) return ret;
                if (tmp < target) left++;
                else right--;
            }
        }
        return ret;
    }
};
```

### Code Walkthrough

- The blog version initializes `ret` with the sum of the first three elements (cleaner and safer against overflow than initializing with `INT_MAX`).
- Returning immediately upon hitting `target` is the standard pruning optimization for this problem.

## Test Cases

```cpp
TEST(Daily, 16) {
    Solution s;
    vector<int> nums1 = {-1, 2, 1, -4};
    EXPECT_EQ(s.threeSumClosest(nums1, 1), 2);
    vector<int> nums3 = {1, 1, 1, 0};
    EXPECT_EQ(s.threeSumClosest(nums3, -100), 2);
}
```

## Summary

1. The framework is identical to 3Sum; only the update condition differs.
2. Use the absolute difference to measure closeness.
3. Return immediately when the difference reaches 0.
