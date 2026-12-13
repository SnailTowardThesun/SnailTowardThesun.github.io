---
lang: en
author: SnailTowardThesun
title: "LeetCode No.153: Find Minimum in Rotated Sorted Array"
categories: LeetCode
tags: [Medium, Array, Binary Search]
---

> Binary search is one of the most fundamental and important algorithms in computer science. On sorted data, its lookup efficiency far exceeds linear scanning, making it indispensable in database indexing, compiler design, and beyond.

## Problem

LeetCode 153. Find Minimum in Rotated Sorted Array

Difficulty: **Medium**

Suppose an array of length `n` sorted in ascending order is rotated between `1` and `n` times.

Given the sorted rotated array `nums` of unique elements, return the minimum element of this array.

You must write an algorithm that runs in `O(log n)` time.

### Examples

```
Example 1:
Input: nums = [3,4,5,1,2]
Output: 1
Explanation: The original array was [1,2,3,4,5] rotated 3 times. The minimum element is 1.

Example 2:
Input: nums = [4,5,6,7,0,1,2]
Output: 0
Explanation: The original array was [0,1,2,4,5,6,7] rotated 4 times. The minimum element is 0.

Example 3:
Input: nums = [11,13,15,17]
Output: 11
Explanation: The original array was [11,13,15,17] rotated 4 times. The minimum element is 11.
```

## Approach

Since the problem requires O(log n) time complexity, we use binary search.

### Core Idea

1. **Binary Search Logic**:
   - Compare `nums[mid]` and `nums[right]`.
   - If `nums[mid] < nums[right]`, the right half is sorted, so the minimum lies in the left half (including `mid`).
   - If `nums[mid] >= nums[right]`, the left half is sorted (or `mid == right`), so the minimum lies in the right half (excluding `mid`).

2. **Algorithm Steps**:
   - Initialize `left = 0`, `right = nums.size() - 1`.
   - While `left < right`:
     - Compute `mid = left + (right - left) / 2`.
     - If `nums[mid] < nums[right]`, set `right = mid`.
     - Otherwise, set `left = mid + 1`.
   - Return `nums[left]`.

### Walkthrough

Taking Example 2 (`nums = [4,5,6,7,0,1,2]`) as an example:

```
Step 1: Initialize
left = 0, right = 6

Step 2: First iteration
mid = 0 + (6 - 0) / 2 = 3
nums[3] = 7, nums[6] = 2
Since 7 >= 2, the minimum is in the right half
left = mid + 1 = 4

Step 3: Second iteration
left = 4, right = 6
mid = 4 + (6 - 4) / 2 = 5
nums[5] = 1, nums[6] = 2
Since 1 < 2, the minimum is in the left half (including mid)
right = mid = 5

Step 4: Third iteration
left = 4, right = 5
mid = 4 + (5 - 4) / 2 = 4
nums[4] = 0, nums[5] = 1
Since 0 < 1, the minimum is in the left half (including mid)
right = mid = 4

Step 5: Termination
left = 4, right = 4, loop ends
Return nums[4] = 0

Final result: 0
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int findMin(vector<int>& nums) {
        int left = 0, right = nums.size() - 1;
        while (left < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] < nums[right]) {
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
   - If `nums[mid] < nums[right]`, the right half is sorted, so the minimum is in the left half (`right = mid`).
   - Otherwise, the minimum is in the right half (`left = mid + 1`).
5. **Return Value**: When the loop ends, `left == right`, pointing to the minimum element.

### Complexity Analysis

- **Time Complexity**: O(log n), halving the search interval in each iteration.
- **Space Complexity**: O(1), using only constant extra space.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 153) {
    Solution s;

    // Test case 1
    auto nums1 = vector<int>{3, 4, 5, 1, 2};
    EXPECT_EQ(s.findMin(nums1), 1);

    // Test case 2
    auto nums2 = vector<int>{4, 5, 6, 7, 0, 1, 2};
    EXPECT_EQ(s.findMin(nums2), 0);

    // Test case 3
    auto nums3 = vector<int>{11, 13, 15, 17};
    EXPECT_EQ(s.findMin(nums3), 11);

    // Test case 4
    auto nums4 = vector<int>{5, 1, 2, 3, 4};
    EXPECT_EQ(s.findMin(nums4), 1);
}
```
{% endraw %}

## Summary

This problem is a classic application of binary search. The key lies in understanding the structure of a rotated sorted array and using the relationship between `nums[mid]` and `nums[right]` to locate the minimum element. Mastering this binary search variant is very valuable for coding interviews.
