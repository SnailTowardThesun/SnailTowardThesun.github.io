---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3741: Minimum Distance Between Three Equal Elements II"
categories: LeetCode
tags: [Easy, Hash Table, Array]
---

> The "minimum distance" among equal elements can be found by grouping indices by value in a hash table and taking differences along each index list; the twist here is multiplying the span across one skipped occurrence by 2.

## Problem

LeetCode 3741. Minimum Distance Between Three Equal Elements II

Difficulty: **Easy**

Given an integer array `nums`, compute the minimum distance among equal elements in the array. Specifically, for each element, locate positions of other elements with the same value, compute the distance between them, and return the minimum over all such distances. Return `-1` if no value repeats enough times.

### Examples

```
Example 1:
Input: nums = [1, 2, 1, 1, 3]
Output: 6
Explanation: Element 1 appears at indices 0, 2, and 3. Taking indices 0 and 2 gives a difference of 2, multiplied by 2 equals 4;
             taking adjacent indices 2 and 3 gives a difference of 1, but this problem evaluates pairs spaced by 2 positions—(0, 2) and (2, 3)—via
             (values[j] - values[j-2]) * 2, which gives (3 - 0) * 2 = 6.
```

## Approach

### Hash Table Grouping + Strided Difference

1. Use a hash table `container` to record all occurrence indices (in strictly increasing order) for each distinct value.
2. For each value's index list `values`, iterate `j` starting from 2 and compute `(values[j] - values[j - 2]) * 2`.
3. Track the global minimum `ret`.
4. If `ret` remains `INT_MAX`, return `-1`; otherwise return `ret`.

### Complexity Analysis

- **Time Complexity**: O(n), iterating once over the array and once over the grouped index lists.
- **Space Complexity**: O(n), storing all indices in the hash table.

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

### Code Walkthrough

- `container[nums[i]].push_back(i)`: indices for the same value are naturally collected in increasing order.
- Starting `j` at 2, `values[j] - values[j-2]` computes the span between two occurrences separated by one intermediate occurrence.
- Multiplying by 2 matches the problem's distance definition.

## Test Cases

```cpp
TEST(Daily, 3741) {
    Solution s;
    vector<int> nums{1, 2, 1, 1, 3};
    auto ret = s.minimumDistance(nums);
    EXPECT_EQ(ret, 6);
}
```

## Summary

The key is **grouping indices by value and computing strided differences**:

1. Group indices of equal values into sorted lists via a hash table;
2. Traverse each list and compute `(values[j] - values[j-2]) * 2`;
3. Take the global minimum, or return `-1` if no valid triplet exists.
