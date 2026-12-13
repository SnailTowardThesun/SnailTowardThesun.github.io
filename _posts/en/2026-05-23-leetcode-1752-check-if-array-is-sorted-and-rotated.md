---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1752: Check if Array Is Sorted and Rotated"
categories: LeetCode
tags: [Easy, Array]
---

> Array rotation is a common operation used in circular queues, round-robin scheduling, and similar scenarios. Understanding the properties of rotated arrays makes solving related problems straightforward.

## Problem

LeetCode 1752. Check if Array Is Sorted and Rotated

Difficulty: **Easy**

Given an array `nums`, return `true` if the array was originally sorted in non-decreasing order, then rotated some number of positions (including zero). Otherwise, return `false`.

There may be duplicates in the original array.

Note: An array `A` rotated by `x` positions results in an array `B` of the same length such that `B[i] == A[(i + x) % A.length]` for every valid index `i`.

### Examples

```
Example 1:
Input: nums = [3,4,5,1,2]
Output: true
Explanation: [1,2,3,4,5] is the original sorted array.
You can rotate the array by x = 3 positions to begin on the element of value 3: [3,4,5,1,2].

Example 2:
Input: nums = [2,1,3,4]
Output: false
Explanation: There is no sorted array once rotated that can make nums.

Example 3:
Input: nums = [1,2,3,4]
Output: true
Explanation: [1,2,3,4] is the original sorted array.
You can rotate the array by x = 0 positions (no rotation) to make nums.
```

## Approach

### Counting Inversions (Break Points)

The key to this problem is recognizing the structural property of a sorted and rotated array.

### Core Idea

1. **Property of Rotated Sorted Arrays**: A sorted array after rotation has at most one "break point" where `nums[i] > nums[i + 1]`
2. **Circular Check**: Because the array is rotated circularly, the wrap-around pair `nums[n - 1] > nums[0]` must also be checked
3. **Decision Condition**: If the total number of break points is `<= 1`, return `true`

### Step-by-Step Walkthrough

Take `nums = [3,4,5,1,2]` as an example:

```
Traverse the array:
3 <= 4 ✓
4 <= 5 ✓
5 > 1 ✗ (found 1 break point)
1 <= 2 ✓
2 <= 3 ✓ (wrap-around check)

Total break points: 1, return true
```

Take `nums = [2,1,3,4]` as an example:

```
Traverse the array:
2 > 1 ✗ (found 1st break point)
1 <= 3 ✓
3 <= 4 ✓
4 > 2 ✗ (found 2nd break point)

Total break points: 2, return false
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    bool check(vector<int>& nums) {
        int n = static_cast<int>(nums.size());
        int count = 0;
        
        for (int i = 0; i < n; ++i) {
            if (nums[i] > nums[(i + 1) % n]) {
                ++count;
            }
        }
        
        return count <= 1;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Initialization**: Store array length `n` and initialize the counter `count` to `0`
2. **Linear Scan**: For each index `i`, check whether `nums[i] > nums[(i + 1) % n]`
3. **Wrap-Around Check**: Use the modulo operator `% n` to seamlessly compare the last element with the first
4. **Return Result**: Return `true` if `count <= 1`, and `false` otherwise

### Complexity Analysis

- **Time Complexity**: O(n), requiring only a single pass through the array
- **Space Complexity**: O(1), using only a constant number of variables

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1752) {
    Solution s;

    // Test case 1: rotated array
    auto nums1 = vector<int>{3, 4, 5, 1, 2};
    EXPECT_TRUE(s.check(nums1));

    // Test case 2: not a rotated sorted array
    auto nums2 = vector<int>{2, 1, 3, 4};
    EXPECT_FALSE(s.check(nums2));

    // Test case 3: fully sorted (0 rotations)
    auto nums3 = vector<int>{1, 2, 3, 4};
    EXPECT_TRUE(s.check(nums3));

    // Test case 4: contains duplicate elements
    auto nums4 = vector<int>{2, 2, 2, 3, 1};
    EXPECT_TRUE(s.check(nums4));

    // Test case 5: single element
    auto nums5 = vector<int>{1};
    EXPECT_TRUE(s.check(nums5));

    // Test case 6: two elements
    auto nums6 = vector<int>{1, 2};
    EXPECT_TRUE(s.check(nums6));
    auto nums7 = vector<int>{2, 1};
    EXPECT_TRUE(s.check(nums7));
}
```
{% endraw %}

## Summary

The crux of this problem lies in understanding the invariant of a rotated sorted array:

1. **Break Point Concept**: A rotated sorted array has at most one adjacent drop (`nums[i] > nums[i + 1]`)
2. **Circular Property**: Remember to check the wrap-around comparison `nums[n - 1] > nums[0]`
3. **Validation Rule**: The array is valid if and only if the count of drops is `<= 1`

This is a great exercise for building intuition around rotated arrays. While the code is concise, the circular break-point insight behind it is quite clever.
