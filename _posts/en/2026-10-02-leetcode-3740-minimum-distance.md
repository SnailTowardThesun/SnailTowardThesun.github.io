---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3740: Minimum Distance Between Three Equal Elements I"
categories: LeetCode
tags: [Easy, Hash Table, Array]
---

> After grouping equal elements' indices by value, taking differences two positions apart along each index list and multiplying by 2 directly yields the required minimum distance.

## Problem

LeetCode 3740. Minimum Distance Between Three Equal Elements I

Difficulty: **Easy**

Given an integer array `nums`, compute the minimum distance among equal elements in the array. Specifically, for each element, locate positions of other elements with the same value, compute the distance between them, and return the minimum over all such distances. Return `-1` if there are no qualifying duplicate elements.

### Examples

```
Example 1:
Input: nums = [1, 2, 1, 1, 3]
Output: 6
```

## Approach

### Hash Table Grouping + Strided Difference

1. Use a hash table to record all occurrence indices (in increasing order) for each value.
2. For each value's index list `values`, iterate `j` starting from 2 and compute `(values[j] - values[j - 2]) * 2`.
3. Track the global minimum `ret`.
4. If `ret` remains `INT_MAX`, return `-1`; otherwise return `ret`.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(n), for storing indices in the hash table.

## Implementation

```cpp
class Solution {
public:
    int minimumDistance(vector<int>& nums) {
        unordered_map<int, std::vector<int>> container;
        for (int i = 0; i < nums.size(); ++i) {
            container[nums[i]].push_back(i);
        }

        int ret = INT_MAX;
        for (auto i : container) {
            auto values = i.second;
            for (int j = 2; j < values.size(); ++j) {
                ret = min(ret, (values[j] - values[j - 2]) * 2);
            }
        }

        return ret == INT_MAX ? -1 : ret;
    }
};
```

## Test Cases

```cpp
TEST(Daily, 3740) {
    Solution s;
    vector<int> nums{1,2,1,1,3};
    auto ret = s.minimumDistance(nums);
    EXPECT_EQ(ret, 6);
}
```

## Summary

This problem uses the same approach as No.3741: group indices by value and take the minimum of `(values[j] - values[j-2]) * 2`.
