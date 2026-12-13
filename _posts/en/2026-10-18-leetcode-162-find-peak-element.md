---
lang: en
author: SnailTowardThesun
title: "LeetCode No.162: Find Peak Element"
categories: LeetCode
tags: [Medium, Array, Binary Search]
---

> As long as you keep moving "uphill" in an array, you are guaranteed to encounter a peak even without knowing where the summit is.

## Problem

LeetCode 162. Find Peak Element

Difficulty: **Medium**

You are given an integer array `nums` where adjacent elements are not equal. A peak element is an element that is strictly greater than its neighbors. The boundaries outside the array are treated as `-∞`, so a boundary element only needs to be greater than its single adjacent neighbor. Return the index of any peak element. Your algorithm must run in `O(log n)` time.

### Examples

```
Input: nums = [1,2,3,1]
Output: 2
Explanation: 3 is a peak element and your function should return the index number 2.

Input: nums = [1,2,1,3,5,6,4]
Output: 1 or 5
Explanation: Both 2 and 6 are peak elements, so returning either index is valid.
```

## Approach

### Binary Climbing

By comparing `nums[mid]` with `nums[mid + 1]`, we can tell whether the current position is going uphill or downhill:

1. If `nums[mid] < nums[mid + 1]`, the array is rising to the right. Moving along the ascending direction toward a right boundary of `-∞` guarantees that a peak exists in the right half, so set `left = mid + 1`.
2. Otherwise, the array is descending to the right, or `mid` itself is a peak. We cannot rule out `mid`, so set `right = mid`.
3. When `left == right`, the search interval narrows down to a single index guaranteed to be a peak, so we return it directly.

### Complexity Analysis

- **Time Complexity**: `O(log n)`, since half of the search range is discarded at each step.
- **Space Complexity**: `O(1)`.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int findPeakElement(vector<int>& nums) {
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;

        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < nums[mid + 1]) {
                left = mid + 1;  // A peak is guaranteed in the ascending direction.
            } else {
                right = mid;  // mid itself may be a peak, so do not discard it.
            }
        }

        return left;
    }
};
```
{% endraw %}

### Code Walkthrough

- `left < right` guarantees that `mid + 1` never goes out of bounds.
- When moving uphill, we discard `mid` and everything to its left; when moving downhill, we keep `mid`, ensuring a peak always remains inside the closed interval `[left, right]`.
- Because any peak index is acceptable, there is no need to compare peaks on the left and right sides to find the larger one.

## Test Cases

{% raw %}
```cpp
TEST(Top150, 162) {
    Solution s;
    vector<int> nums1{1, 2, 3, 1};
    EXPECT_EQ(s.findPeakElement(nums1), 2);

    vector<int> nums2{1, 2, 1, 3, 5, 6, 4};
    int peak = s.findPeakElement(nums2);
    EXPECT_TRUE(peak == 1 || peak == 5);

    vector<int> nums3{1};
    EXPECT_EQ(s.findPeakElement(nums3), 0);
}
```
{% endraw %}

## Summary

1. A peak only needs to be locally maximum, not globally maximum.
2. Distinct adjacent elements guarantee that the midpoint is always on a clear upward or downward slope.
3. The correctness of binary search relies on the loop invariant that the retained interval always contains at least one peak.
