---
lang: en
author: SnailTowardThesun
title: "LeetCode No.88: Merge Sorted Array"
categories: LeetCode
tags: [Easy, Array, Two Pointers]
---

> The canonical approach fills from the back in-place with O(1) extra space; this implementation merges into a temporary container first for a more intuitive flow.

## Problem

LeetCode 88. Merge Sorted Array

Difficulty: **Easy**

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, with lengths `m + n` (where the last `n` elements are placeholder zeros) and `n`, respectively. Merge `nums2` into `nums1` so that the result is stored in `nums1`.

### Examples

```
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]

Input: nums1 = [0], m = 0, nums2 = [1], n = 1
Output: [1]
```

## Approach

### Merge into a Temporary Container (Current Implementation)

1. Point `i` and `j` to the start of the valid elements in each array, and repeatedly append the smaller element into `container`.
2. Once either array is exhausted, append all remaining elements from the other array.
3. Use `move` to assign `container` back to `nums1`.

### Backward Three-Pointer Merge (Canonical O(1) Space)

Use three pointers `p1 = m - 1`, `p2 = n - 1`, and `p = m + n - 1`: compare `nums1[p1]` and `nums2[p2]` and place the larger value at `p`. The trailing empty slots of `nums1` serve as the write buffer without overwriting unprocessed elements; if `p2` finishes first, the front half of `nums1` is already in place.

### Complexity Analysis

- **Time Complexity**: O(m + n).
- **Space Complexity**: O(m + n) for the current implementation; O(1) when merging backward in-place.

## Implementation

```cpp
class Solution {
public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        vector<int> container;
        int i = 0, j = 0;

        while (i < m && j < n) {
            if (nums1[i] < nums2[j]) {
                container.emplace_back(nums1[i++]);
            } else {
                container.emplace_back(nums2[j++]);
            }
        }
        for (; i < m; i++) container.emplace_back(nums1[i]);
        for (; j < n; j++) container.emplace_back(nums2[j]);

        nums1 = move(container);
    }
};
```

### Code Walkthrough

- Three loops (main merge, remaining `nums1`, remaining `nums2`) cover all elements cleanly.
- `move` avoids a redundant copy of `container`.

## Test Cases

```cpp
TEST(TOP150, No88_MergeTwoSortedLists) {
    Solution solution;
    vector<int> nums1{1, 3, 5};
    vector<int> nums2{2, 4, 6};
    solution.merge(nums1, 3, nums2, 3);
    vector<int> expected{1, 2, 3, 4, 5, 6};
    EXPECT_EQ(nums1, expected);
}
```

## Summary

1. Merging two sorted sequences uses two pointers to pick the smaller element step by step;
2. Using a temporary container is straightforward at the cost of O(m + n) space;
3. The interview-standard approach fills from the back in-place with O(1) extra space.

## Addendum: Top 150 C++ Implementation

The following is the current implementation in the Top 150 source code, synced to `cplusplus/questions/88.cpp`.

{% raw %}
```cpp
#include <vector>

using namespace std;

class Solution {
   public:
    void merge(vector<int>& nums1, int m, vector<int>& nums2, int n) {
        vector<int> container;

        int i = 0, j = 0;

        for (; i < m && j < n;) {
            if (nums1[i] < nums2[j]) {
                container.emplace_back(nums1[i]);
                i++;
            } else {
                container.emplace_back(nums2[j]);
                j++;
            }
        }

        for (; i < m; i++) {
            container.emplace_back(nums1[i]);
        }

        for (; j < n; j++) {
            container.emplace_back(nums2[j]);
        }
        nums1 = std::move(container);
    }
};
```
{% endraw %}

### Additional Notes

- This implementation stays aligned with the Top 150 source code; if it differs from the earlier snippet above, this section reflects the current version.
- Key source comments (if any) are preserved to clarify variable roles and boundary handling.
