---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2089: Find Target Indices After Sorting Array"
categories: LeetCode
tags: [Easy, Array, Sorting]
---

> Sorting groups equal elements into a contiguous range: simply knowing how many elements are strictly smaller than `target` and how many equal `target` determines the exact index range, making even sorting unnecessary.

## Problem

LeetCode 2089. Find Target Indices After Sorting Array

Difficulty: **Easy**

You are given a **0-indexed** integer array `nums` and a target element `target`.

A **target index** is an index `i` such that `nums[i] == target`.

Return a list of the target indices of `nums` after sorting `nums` in **non-decreasing** order. If there are no target indices, return an **empty** list. The returned list must be sorted in **increasing** order.

### Examples

```
Input: nums = [1,2,5,2,3], target = 2
Output: [1,2]
Explanation: After sorting, nums is [1,2,2,3,5].
The indices where nums[i] == 2 are 1 and 2.

Input: nums = [1,2,5,2,3], target = 3
Output: [3]

Input: nums = [1,2,5,2,3], target = 5
Output: [4]
```

## Approach

### Sorting + Linear Scan

Once sorted, all elements equal to `target` sit in one contiguous block:

1. Sort the array in non-decreasing order.
2. Scan from left to right and record every index where `nums[i] == target`.
3. Break early once `nums[i] > target`, as all remaining elements are strictly larger.

### Optimization: Counting Without Sorting

Looking closer, the answer depends solely on two counts:

- `less`: the number of elements strictly smaller than `target`, which gives the starting index.
- `equal`: the number of elements equal to `target`, which gives the length of the range.

The result is simply all integers in `[less, less + equal - 1]`, obtainable in a single linear pass without modifying or sorting the array.

### Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|----------|----------------|------------------|
| Sort + Scan | `O(n log n)` | `O(log n)` (sort stack space) |
| Counting | `O(n)` | `O(1)` (excluding output array) |

## Implementation

```cpp
class Solution {
public:
    vector<int> targetIndices(vector<int> &nums, int target) {
        vector<int> ret;

        sort(nums.begin(), nums.end());
        for (int i = 0; i < nums.size(); i++) {
            if (nums[i] == target) {
                ret.emplace_back(i);
            }

            if (nums[i] > target) {
                break;
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Early exit**: Breaking when `nums[i] > target` avoids unnecessary checks on larger elements in the sorted array.
- **Increasing order**: Scanning left to right naturally produces indices in ascending order.
- **Empty result**: If no element equals `target`, `ret` remains empty as required.

## Test Cases

```cpp
TEST(Daily, 2089) {
    Solution s;
    vector<int> nums{1, 2, 5, 2, 3};
    int target = 2;
    auto ret = s.targetIndices(nums, target);
    EXPECT_EQ(ret.size(), 2);
}
```

## Summary

- Sorting places equal values into a contiguous segment, turning index lookup into finding a start position and count.
- Counting elements less than and equal to `target` improves complexity from `O(n log n)` to `O(n)` and keeps the input intact.
- Breaking once elements exceed the target is a clean micro-optimization on sorted arrays.
