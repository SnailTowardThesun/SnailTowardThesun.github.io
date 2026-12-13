---
lang: en
author: SnailTowardThesun
title: "LeetCode No.33: Search in Rotated Sorted Array"
categories: LeetCode
tags: [Medium, Array, Binary Search]
---

> The key to binary search on a rotated array: at every midpoint, at least one half is guaranteed to be strictly sorted—check whether `target` falls within that sorted half before deciding which side to search.

## Problem

LeetCode 33. Search in Rotated Sorted Array

Difficulty: **Medium**

A strictly increasing array with distinct elements is rotated at some pivot index `k`. Given the rotated array and an integer `target`, return the index of `target` if it exists, or `-1` otherwise. The algorithm must run in O(log n) time.

### Examples

```
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4

Input: nums = [5,1,2,3,4], target = 3
Output: 3
```

## Approach

### Modified Binary Search

After picking midpoint `mid`, at least one of `[left, mid]` and `[mid, right]` remains sorted:

1. If `nums[0] <= nums[mid]`: the left half is sorted.
   - If `target` lies in `[nums[0], nums[mid])`, search the left half; otherwise search the right half.
2. Otherwise: the right half is sorted.
   - If `target` lies in `(nums[mid], nums[n - 1]]`, search the right half; otherwise search the left half.

### Complexity Analysis

- **Time Complexity**: O(log n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        if (nums.empty()) return -1;

        int left = 0, right = nums.size() - 1;
        while (left <= right) {
            int mid = (left + right) / 2;
            if (nums[mid] == target) return mid;

            if (nums[0] <= nums[mid]) {  // Left half is sorted
                if (nums[0] <= target && target < nums[mid]) right = mid - 1;
                else left = mid + 1;
            } else {  // Right half is sorted
                if (nums[mid] < target && target <= nums[nums.size() - 1]) left = mid + 1;
                else right = mid - 1;
            }
        }
        return -1;
    }
};
```

### Code Walkthrough

- Strict and non-strict inequalities separate the boundaries cleanly so `mid` itself is never re-included.

## Test Cases

```cpp
TEST(Daily, 33) {
    Solution s;
    auto nums3 = vector<int>{5, 1, 2, 3, 4};
    EXPECT_EQ(s.search(nums3, 3), 3);
    EXPECT_EQ(s.search(nums3, 1), 1);
}
```

## Summary

1. Rotation preserves the invariant that at least one half is sorted, which makes binary search possible.
2. Identify the sorted half first, then test whether `target` falls within its value range.
3. Time complexity remains O(log n) throughout.

## Addendum: Top 150 Dynamic Interval Implementation

The Top 150 source file checks which half is sorted using the current window endpoints `nums[left]` and `nums[right]` rather than fixed `nums[0]` and `nums[n - 1]`. The underlying algorithm is identical, while dynamic endpoints describe the active closed interval `[left, right]` directly and make the narrowed boundaries more intuitive.

{% raw %}
```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        int left = 0;
        int right = static_cast<int>(nums.size()) - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target) {
                return mid;
            }

            if (nums[left] <= nums[mid]) {
                // Left half [left, mid] is sorted.
                if (nums[left] <= target && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else {
                // Right half [mid, right] is sorted.
                if (nums[mid] < target && target <= nums[right]) {
                    left = mid + 1;
                } else {
                    right = mid - 1;
                }
            }
        }

        return -1;
    }
};
```
{% endraw %}

### Key Takeaways

- `nums[left] <= nums[mid]` handles both single-element halves and unrotated arrays.
- The value range check on the sorted half must include the outer endpoint; because `nums[mid] == target` has already returned early, `target < nums[mid]` safely excludes `mid` on the left side.
- This version also runs in `O(log n)` time and `O(1)` space.
