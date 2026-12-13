---
lang: en
author: SnailTowardThesun
title: "LeetCode No.33: Search in Rotated Sorted Array"
categories: LeetCode
tags: [Medium, Array, Binary Search]
---

> Binary search is one of the most frequently tested algorithms in interviews, and mastering its variations is crucial. Searching in a rotated sorted array is an essential extension of standard binary search.

## Problem

LeetCode 33. Search in Rotated Sorted Array

Difficulty: **Medium**

There is an integer array `nums` sorted in ascending order (with distinct values).

Prior to being passed to your function, `nums` is possibly rotated at an unknown pivot index `k` (`0 <= k < nums.length`).

Given the array `nums` after the possible rotation and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not in `nums`.

You must write an algorithm with `O(log n)` runtime complexity.

### Examples

```
Example 1:
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4

Example 2:
Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1

Example 3:
Input: nums = [1], target = 0
Output: -1
```

## Approach

### Binary Search

The key insight for this problem is that even after rotation, at least one half of the array remains sorted.

### Core Idea

1. **Identify the Sorted Half**: Compare `nums[0]` and `nums[mid]`
2. **Narrow Down the Range for `target`**: Based on which half is sorted and whether `target` falls within that sorted range, decide which direction to search
3. **Iterate**: Keep halving the search space until `target` is found or the range becomes empty

### Step-by-Step Walkthrough

Take `nums = [4,5,6,7,0,1,2], target = 0` as an example:

```
Initial: left=0, right=6
mid = (0+6)/2 = 3, nums[3]=7

Check: nums[0]=4 <= nums[3]=7, so the left half [4,5,6,7] is sorted
target=0 is not in [4,7), so search the right half
left = mid + 1 = 4

left=4, right=6
mid = (4+6)/2 = 5, nums[5]=1

Check: nums[4]=0 <= nums[5]=1, so the left half [0,1] is sorted
target=0 is in [0,1), so search the left half
right = mid - 1 = 4

left=4, right=4
mid = (4+4)/2 = 4, nums[4]=0

Target found! Return 4
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int search(vector<int>& nums, int target) {
        if (nums.empty()) {
            return -1;
        }

        auto left = 0;
        auto right = nums.size() - 1;
        while (left <= right) {
            auto mid = (left + right) / 2;
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[0] <= nums[mid]) {
                if (nums[0] <= target && target < nums[mid]) {
                    right = mid - 1;
                } else {
                    left = mid + 1;
                }
            } else {
                if (nums[mid] < target && target <= nums[nums.size() - 1]) {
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

### Code Walkthrough

1. **Edge Case**: If the array is empty, return `-1` immediately
2. **Binary Search Loop**:
   - Compute the midpoint `mid`
   - If `nums[mid] == target`, return `mid`
   - If the left half is sorted (`nums[0] <= nums[mid]`), check whether `target` lies within `[nums[0], nums[mid])`
   - Otherwise the right half is sorted, so check whether `target` lies within `(nums[mid], nums[n - 1]]`
3. **Not Found**: Return `-1` after the loop finishes

### Complexity Analysis

- **Time Complexity**: O(log n), as the search space is halved in each iteration
- **Space Complexity**: O(1), using only a constant number of variables

## Test Cases

{% raw %}
```cpp
TEST(Daily, 33) {
    Solution s;

    auto nums1 = vector<int>{4, 5, 6, 7, 0, 1, 2};
    EXPECT_EQ(s.search(nums1, 0), 4);
    EXPECT_EQ(s.search(nums1, 3), -1);

    auto nums2 = vector<int>{1};
    EXPECT_EQ(s.search(nums2, 0), -1);
    EXPECT_EQ(s.search(nums2, 1), 0);

    auto nums3 = vector<int>{5, 1, 2, 3, 4};
    EXPECT_EQ(s.search(nums3, 3), 3);
    EXPECT_EQ(s.search(nums3, 1), 1);
}
```
{% endraw %}

## Summary

The core of this problem lies in understanding the structure of a rotated sorted array:

1. **Half-Sorted Property**: Even when rotated, one half of the search interval is always sorted
2. **Determining the Sorted Side**: Compare the boundary element with the midpoint element
3. **Choosing the Search Direction**: Check if `target` falls inside the sorted interval to decide which half to discard

No matter how the array is rotated, the binary search paradigm still applies—you just need one extra check to determine which half can contain `target`. Mastering this problem lays a solid foundation for handling other binary search variants.
