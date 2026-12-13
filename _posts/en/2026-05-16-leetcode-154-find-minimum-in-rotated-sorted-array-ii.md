---
lang: en
author: SnailTowardThesun
title: "LeetCode No.154: Find Minimum in Rotated Sorted Array II"
categories: LeetCode
tags: [Hard, Array, Binary Search]
---

> Duplicate elements can degrade the efficiency of binary search. This problem demonstrates how to perform binary search effectively even when duplicates are present.

## Problem

LeetCode 154. Find Minimum in Rotated Sorted Array II

Difficulty: **Hard**

Suppose an array of length `n` sorted in ascending order is rotated between `1` and `n` times.

Given the sorted rotated array `nums` that may contain duplicates, return the minimum element of this array.

### Examples

```
Example 1:
Input: nums = [1,3,5]
Output: 1

Example 2:
Input: nums = [2,2,2,0,1]
Output: 0
```

## Approach

This problem is a follow-up to LeetCode 153 where the array may contain duplicate elements. We can solve it using a modified binary search.

### Core Idea

1. **Binary Search Logic**:
   - Compare `nums[mid]` and `nums[right]`.
   - If `nums[mid] < nums[right]`, the right half is sorted, so the minimum lies in the left half (including `mid`).
   - If `nums[mid] > nums[right]`, the left half is sorted, so the minimum lies in the right half (excluding `mid`).
   - If `nums[mid] == nums[right]`, we cannot determine which half contains the minimum, so we shrink the search space by decrementing `right` (`right--`).

2. **Why Duplicates Require Special Handling**:
   - When `nums[mid] == nums[right]`, it is impossible to tell whether the minimum lies in the left or right half.
   - For example, compare `[3,3,1,3]` and `[3,1,3,3]`: at `mid = 1`, `nums[mid] = 3` and `nums[right] = 3`.
   - Thus, we can only safely eliminate the rightmost element via `right--` (since `nums[mid]` still retains that value).

### Walkthrough

Taking Example 2 (`nums = [2,2,2,0,1]`) as an example:

```
Step 1: Initialize
left = 0, right = 4

Step 2: First iteration
mid = 0 + (4 - 0) / 2 = 2
nums[2] = 2, nums[4] = 1
Since 2 > 1, the minimum is in the right half
left = mid + 1 = 3

Step 3: Second iteration
left = 3, right = 4
mid = 3 + (4 - 3) / 2 = 3
nums[3] = 0, nums[4] = 1
Since 0 < 1, the minimum is in the left half (including mid)
right = mid = 3

Step 4: Termination
left = 3, right = 3, loop ends
Return nums[3] = 0

Final result: 0
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int findMin(vector<int> &nums) {
        int left = 0, right = nums.size() - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == nums[right]) {
                right--;
            } else if (nums[mid] < nums[right]) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }

        return nums[left];
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Initialization**: `left = 0`, `right = nums.size() - 1`.
2. **Loop Condition**: Continue while `left < right`.
3. **Midpoint Calculation**: `mid = left + (right - left) / 2` (prevents integer overflow).
4. **Branching**:
   - If `nums[mid] == nums[right]`, the minimum's side cannot be determined, so `right--`.
   - If `nums[mid] < nums[right]`, the minimum is in the left half (`right = mid`).
   - Otherwise, the minimum is in the right half (`left = mid + 1`).
5. **Return Value**: When the loop ends, `left == right`, pointing to the minimum element.

### Complexity Analysis

- **Time Complexity**: O(log n) on average, and O(n) in the worst case (when all elements are identical).
- **Space Complexity**: O(1), using only constant extra space.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 154) {
    Solution s;

    // Test case 1
    auto eg1 = vector<int>{2, 2, 2, 0, 1};
    EXPECT_EQ(s.findMin(eg1), 0);

    // Test case 2
    auto eg2 = vector<int>{1, 3, 5};
    EXPECT_EQ(s.findMin(eg2), 1);

    // Test case 3
    auto eg3 = vector<int>{3, 3, 1, 3};
    EXPECT_EQ(s.findMin(eg3), 1);

    // Test case 4
    auto eg4 = vector<int>{1, 1, 1, 1};
    EXPECT_EQ(s.findMin(eg4), 1);
}
```
{% endraw %}

## Summary

This problem is a classic variation of binary search. When duplicate elements are present, we need to handle the `nums[mid] == nums[right]` case carefully. Although the worst-case time complexity degrades to O(n), it remains an efficient O(log n) on average and illustrates the flexibility of binary search in handling edge cases.
