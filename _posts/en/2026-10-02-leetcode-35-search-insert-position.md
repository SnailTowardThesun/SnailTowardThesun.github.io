---
lang: en
author: SnailTowardThesun
title: "LeetCode No.35: Search Insert Position"
categories: LeetCode
tags: [Easy, Array, Binary Search]
---

> Essentially finding the first position `>= target` (`lower_bound`). Binary search runs in O(log n), and `left` is the answer when the loop ends.

## Problem

LeetCode 35. Search Insert Position

Difficulty: **Easy**

Given a sorted array of distinct integers and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

### Examples

```
Input: nums = [1,3,5,6], target = 5    Output: 2
Input: nums = [1,3,5,6], target = 2    Output: 1
Input: nums = [1,3,5,6], target = 7    Output: 4
```

## Approach

### Binary Search (`lower_bound`)

Find the "first position greater than or equal to `target`":
1. `nums[mid] < target`: the answer lies to the right, so `left = mid + 1`.
2. `nums[mid] >= target`: the answer may be `mid` or further left, so `right = mid - 1`.
3. When the loop ends, `left` points to the insert position; if `target` is greater than all elements, `left` naturally equals the array length.

The source file uses a linear scan, while binary search is its O(log n) optimization.

### Complexity Analysis

- **Time Complexity**: O(log n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int left = 0, right = nums.size() - 1;
        while (left <= right) {
            int mid = (left + right) / 2;
            if (nums[mid] < target) left = mid + 1;
            else right = mid - 1;
        }
        return left;
    }
};
```

### Code Walkthrough

- Has the exact same semantics as `std::lower_bound`; you can call it directly, though writing it by hand is recommended in interviews.

## Test Cases

```cpp
TEST(Daily, 35) {
    Solution s;
    vector<int> nums = {1, 3, 5, 6};
    EXPECT_EQ(s.searchInsert(nums, 5), 2);
    EXPECT_EQ(s.searchInsert(nums, 2), 1);
    EXPECT_EQ(s.searchInsert(nums, 7), 4);
    EXPECT_EQ(s.searchInsert(nums, 0), 0);
}
```

## Summary

1. The insert position is simply `lower_bound`;
2. After binary search narrows down the range, `left` is the answer and automatically covers inserting at the end;
3. O(log n) time and O(1) space.

## Addendum: Top 150 Early-Return Implementation

The Top 150 source file keeps an explicit match branch: returning `mid` immediately when `nums[mid] == target`. It still preserves `lower_bound` semantics while terminating early on a hit; when the target is absent, `left` after the loop still gives the insert position.

{% raw %}
```cpp
class Solution {
public:
    int searchInsert(vector<int>& nums, int target) {
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }

            if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return left;
    }
};
```
{% endraw %}

### Additional Notes

- Returning early on an exact hit reduces comparisons when the target exists.
- On a miss, `left` always points to the first position greater than `target`.
- When the array is empty, `right` is `-1`, the loop does not execute, and `left` is `0`.
