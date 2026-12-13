---
lang: en
author: SnailTowardThesun
title: "LeetCode No.396: Rotate Function"
categories: LeetCode
tags: [Medium, Array, Math]
---

> Optimize the maximum rotate function using prefix-style recurrence to avoid recomputing the total sum on every rotation.

## Problem

LeetCode 396. Rotate Function

Difficulty: **Medium**

You are given an integer array `nums` of length `n`. Assume `Bk` to be an array obtained by rotating `nums` by `k` positions clock-wise, we define the **rotation function** `F` on `nums` as follow:

`F(k) = 0 * Bk[0] + 1 * Bk[1] + ... + (n - 1) * Bk[n - 1]`.

Return the maximum value of `F(0), F(1), ..., F(n - 1)`.

### Examples

```text
Example 1:
Input: nums = [4,3,2,6]
Output: 26
Explanation:
F(0) = (0 * 4) + (1 * 3) + (2 * 2) + (3 * 6) = 0 + 3 + 4 + 18 = 25
F(1) = (0 * 6) + (1 * 4) + (2 * 3) + (3 * 2) = 0 + 4 + 6 + 6 = 16
F(2) = (0 * 2) + (1 * 6) + (2 * 4) + (3 * 3) = 0 + 6 + 8 + 9 = 23
F(3) = (0 * 3) + (1 * 2) + (2 * 6) + (3 * 4) = 0 + 2 + 12 + 12 = 26
So the maximum value of F(0), F(1), F(2), F(3) is F(3) = 26.
```

This problem illustrates a classic algorithmic optimization technique: mathematical derivation combined with a recurrence relation, an approach widely used in financial modeling, signal processing, and machine learning.

## Approach

The key is to derive the recurrence relation between `F(k)` and `F(k - 1)` so we can avoid redundant calculations.

### Core Idea (Full Mathematical Derivation)

**Definitions:**
- Original array: `nums[0], nums[1], ..., nums[n-1]`
- `totalSum = nums[0] + nums[1] + ... + nums[n-1]`
- `F(0) = 0*nums[0] + 1*nums[1] + 2*nums[2] + ... + (n-1)*nums[n-1]`

**After rotating clockwise by 1 position (equivalent to moving the last element to the front):**
`F(1) = 0*nums[n-1] + 1*nums[0] + 2*nums[1] + ... + (n-1)*nums[n-2]`

**Deriving `F(1) - F(0)`:**

```text
F(1) = 0*nums[n-1] + 1*nums[0] + 2*nums[1] + 3*nums[2] + ... + (n-1)*nums[n-2]
F(0) = 0*nums[0] + 1*nums[1] + 2*nums[2] + ... + (n-2)*nums[n-2] + (n-1)*nums[n-1]

F(1) - F(0) = [1*nums[0]+2*nums[1]+...+(n-1)*nums[n-2]] - [1*nums[1]+...+(n-2)*nums[n-2]+(n-1)*nums[n-1]]
            = nums[0] + nums[1] + nums[2] + ... + nums[n-2] - (n-1)*nums[n-1]
            = (totalSum - nums[n-1]) - (n-1)*nums[n-1]
            = totalSum - nums[n-1] - n*nums[n-1] + nums[n-1]
            = totalSum - n*nums[n-1]
```

**Thus we obtain the recurrence formula:**
`F(1) = F(0) + totalSum - n*nums[n-1]`

**Similarly, in general:**
`F(k) = F(k-1) + totalSum - n*nums[n-k]`

**Steps:**
1. Compute `F(0)` and `totalSum`.
2. Use the recurrence formula to compute `F(1), F(2), ..., F(n-1)` sequentially.
3. Track the maximum value.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int maxRotateFunction(vector<int>& nums) {
        int totalSum = 0;
        int helper = 0;
        for (int i = 0; i < nums.size(); i++) {
            totalSum += nums[i];
            helper += i * nums[i];
        }

        int ret = helper;
        for (int i = nums.size()-1; i >= 0; i--) {
            helper += totalSum - nums.size() * nums[i];
            ret = max(ret, helper);
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Compute initial values** (lines 63-68):
   - `totalSum`: sum of all elements in the array.
   - `helper`: initial value `F(0)`, i.e., `0*nums[0] + 1*nums[1] + ... + (n-1)*nums[n-1]`.

2. **Recurrence calculation** (lines 70-74):
   - Iterate backward from the last element.
   - Apply the formula: `helper += totalSum - n * nums[i]`.
   - Update the maximum value `ret` at each step.

### Complexity Analysis

- **Time Complexity**: O(n), requiring only two passes over the array.
- **Space Complexity**: O(1), using only a few scalar variables.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 396) {
    Solution s;
    auto nums = vector<int>{4,3,2,6};
    auto ret = s.maxRotateFunction(nums);
    EXPECT_EQ(26, ret);
}
```
{% endraw %}

## Summary

The crux of this problem is discovering the recurrence relation through mathematical derivation, reducing an O(n²) brute-force solution down to O(n). This "mathematical derivation + recurrence relation" pattern is essential for algorithmic optimization, demonstrating how algebraic insight can dramatically improve performance.
