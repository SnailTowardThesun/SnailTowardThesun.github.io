---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2540: Minimum Common Value"
categories: LeetCode
tags: [Easy, Array, Two Pointers]
---

> The two-pointer technique is a powerful tool for sorted array problems, allowing us to find common elements efficiently by leveraging the sorted order.

## Problem

LeetCode 2540. Minimum Common Value

Difficulty: **Easy**

Given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, return the minimum integer common to both arrays. If there is no common integer amongst `nums1` and `nums2`, return `-1`.

### Examples

```
Example 1:
Input: nums1 = [1,2,3], nums2 = [2,4]
Output: 2
Explanation: The smallest element common to both arrays is 2, so we return 2.

Example 2:
Input: nums1 = [1,2,3,6], nums2 = [2,3,4,5]
Output: 2
Explanation: There are two common elements in the array 2 and 3 out of which 2 is the smallest, so 2 is returned.

Example 3:
Input: nums1 = [6,7,8,9], nums2 = [1,2,3,10]
Output: -1
Explanation: There are no common integers.
```

## Approach

This problem can be solved efficiently using the two-pointer technique.

### Core Idea

1. **Two Pointers**: Initialize two pointers at the beginning of each array.
2. **Compare Elements**:
   - If `nums1[i] == nums2[j]`, return this element (since both arrays are sorted, the first match is guaranteed to be the minimum common value).
   - If `nums1[i] < nums2[j]`, advance the pointer for `nums1`.
   - Otherwise, advance the pointer for `nums2`.
3. **Termination**: If either array is exhausted without finding a match, return `-1`.

### Walkthrough

Taking `nums1 = [1,2,3,6]`, `nums2 = [2,3,4,5]` as an example:

```
Initialize i=0, j=0
nums1[0]=1 < nums2[0]=2 -> i++

i=1, j=0
nums1[1]=2 == nums2[0]=2 -> Found! Return 2
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int getCommon(vector<int>& nums1, vector<int>& nums2) {
        int i = 0;
        int j = 0;
        while (i < nums1.size() && j < nums2.size()) {
            if (nums1[i] == nums2[j]) {
                return nums1[i];
            }

            if (nums1[i] < nums2[j]) {
                i++;
            } else {
                j++;
            }
        }

        return -1;
    }
};
```
{% endraw %}

### Complexity Analysis

- **Time Complexity**: O(m + n), where m and n are the lengths of the two arrays.
- **Space Complexity**: O(1).

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2540) {
    Solution s;

    // Test case 1: Basic case
    auto nums1 = vector<int>{1, 2, 3};
    auto nums2 = vector<int>{2, 4};
    EXPECT_EQ(s.getCommon(nums1, nums2), 2);

    // Test case 2: Multiple common values
    auto nums3 = vector<int>{1, 2, 3, 6};
    auto nums4 = vector<int>{2, 3, 4, 5};
    EXPECT_EQ(s.getCommon(nums3, nums4), 2);

    // Test case 3: No common value
    auto nums5 = vector<int>{6, 7, 8, 9};
    auto nums6 = vector<int>{1, 2, 3, 10};
    EXPECT_EQ(s.getCommon(nums5, nums6), -1);

    // Test case 4: Common value at the beginning
    auto nums7 = vector<int>{1, 3, 5};
    auto nums8 = vector<int>{1, 2, 4};
    EXPECT_EQ(s.getCommon(nums7, nums8), 1);

    // Test case 5: Common value at the end
    auto nums9 = vector<int>{1, 2, 5};
    auto nums10 = vector<int>{3, 4, 5};
    EXPECT_EQ(s.getCommon(nums9, nums10), 5);

    // Test case 6: Arrays with duplicate elements
    auto nums11 = vector<int>{2, 2, 3};
    auto nums12 = vector<int>{2, 2, 4};
    EXPECT_EQ(s.getCommon(nums11, nums12), 2);
}
```
{% endraw %}

## Summary

This problem is a classic application of the two-pointer technique. By taking advantage of the sorted order of both arrays, we can solve it in O(m + n) time and O(1) space. Although straightforward, it clearly demonstrates how effective two pointers can be on sorted arrays.
