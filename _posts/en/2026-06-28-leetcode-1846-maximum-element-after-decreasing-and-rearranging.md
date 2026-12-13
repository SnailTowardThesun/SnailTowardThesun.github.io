---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1846: Maximum Element After Decreasing and Rearranging"
categories: LeetCode
tags: [Array, Greedy, Sorting]
---

> Array rearrangement and value adjustment appear frequently in data processing and optimization problems—this problem shows how to maximize a target value under constraints.

## Problem

**Title**: Maximum Element After Decreasing and Rearranging  
**Difficulty**: Medium  
**Problem ID**: 1846

You are given an array of positive integers `arr`. Perform some operations (possibly none) on `arr` so that it satisfies these conditions:

1. The value of the first element in `arr` must be `1`.
2. The absolute difference between any 2 adjacent elements must be less than or equal to `1`.

There are 2 types of operations that you can perform any number of times:
- Decrease the value of any element of `arr` to a smaller positive integer.
- Rearrange the elements of `arr` to be in any order.

Return the maximum possible value of an element in `arr` after performing the operations to satisfy the conditions.

### Examples

**Example 1**:
```
Input: arr = [2,2,1,2,1]
Output: 2
Explanation: We can rearrange arr to [1,2,2,2,1], which satisfies all conditions and has a maximum value of 2.
```

**Example 2**:
```
Input: arr = [100,1,1000]
Output: 3
Explanation: We can obtain [1,2,3], which satisfies all conditions and has a maximum value of 3.
```

**Example 3**:
```
Input: arr = [1,2,3,4,5]
Output: 5
Explanation: The array already satisfies the conditions, and the maximum element is 5.
```

## Approach

The core idea behind this problem is a **greedy algorithm**. Under the given constraints, we want the elements in the array to be as large as possible.

### Algorithm Steps

1. **Sorting**: First, sort the array in ascending order so we can process elements from smallest to largest and apply greedy adjustments cleanly.

2. **First Element**: By the problem constraints, the first element must be `1`. If the first element after sorting is not `1`, force it to `1`.

3. **Greedy Adjustment**: Iterate through the array from index `1` onward and check the difference between the current element and the previous element:
   - If the difference is greater than `1`, clamp the current element to `arr[i-1] + 1`
   - This keeps the adjacent difference at most `1` while keeping values as large as possible

4. **Final Result**: The last element of the array is the maximum possible value.

### Why Does This Work?

- After sorting, processing elements from smallest to largest ensures each position is bounded smoothly by the preceding elements
- Greedily clamping only when needed allows every element to reach its highest permissible value (`prev + 1`)
- Since we can only decrease values and never increase them, this greedy pass yields the optimal answer

### Complexity Analysis

- **Time Complexity**: O(n log n), dominated by sorting
- **Space Complexity**: O(1) extra space (excluding sorting stack space)

## Implementation

```cpp
class Solution {
public:
    int maximumElementAfterDecrementingAndRearranging(vector<int> &arr) {
        int n = arr.size();
        sort(arr.begin(), arr.end());
        if (arr[0] != 1) {
            arr[0] = 1;
        }

        for (int i = 1; i < n; i++) {
            if (abs(arr[i] - arr[i - 1]) > 1) {
                arr[i] = arr[i - 1] + 1;
            }
        }
        return arr[n - 1];
    }
};
```

### Code Walkthrough

1. Use `sort` to arrange the array in ascending order
2. Force the first element to `1` if it is not already `1`
3. Iterate through the array and greedily adjust each element
4. Return the last element of the array as the result

This problem demonstrates how a greedy strategy combined with sorting efficiently solves constrained optimization problems.
