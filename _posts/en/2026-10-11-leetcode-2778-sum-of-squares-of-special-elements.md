---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2778: Sum of Squares of Special Elements"
categories: LeetCode
tags: [Easy, Array, Enumeration]
---

> Divisors always come in pairs; the condition "index divides length" carves out the divisor sequence of the array, and squaring lets each factor leave its mark.

## Problem

LeetCode 2778. Sum of Squares of Special Elements

Difficulty: **Easy**

You are given a **1-indexed** integer array `nums` of length `n`. An element `nums[i]` of `nums` is called **special** if `i` divides `n`, i.e., `n % i == 0`. Return the **sum of the squares** of all **special** elements of `nums`.

### Examples

```
Input: nums = [1,2,3,4]
Output: 21
Explanation: n = 4. Indices 1, 2, and 4 divide 4, corresponding to elements 1, 2, and 4.
             Sum of squares = 1*1 + 2*2 + 4*4 = 21.

Input: nums = [2,7,1,19,18,3]
Output: 63
Explanation: n = 6. Indices 1, 2, 3, and 6 divide 6, corresponding to elements 2, 7, 1, and 3.
             Sum of squares = 2*2 + 7*7 + 1*1 + 3*3 = 63.
```

## Approach

This is a straightforward simulation of the problem definition. The main detail is translating 1-based indexing in the problem statement into 0-based array access in code.

1. Let `n = nums.size()`, and iterate `i` from `1` to `n`.
2. If `n % i == 0`, then the 1-indexed position `i` is special, corresponding to `nums[i-1]` in 0-indexed code.
3. Add `nums[i-1] * nums[i-1]` to the running total.
4. Return the accumulated sum after the loop finishes.

Tracing `nums = [1,2,3,4]` (`n = 4`):

```
i = 1: 4 % 1 == 0 ✓ -> 1*1 = 1
i = 2: 4 % 2 == 0 ✓ -> 2*2 = 4
i = 3: 4 % 3 != 0 ✗
i = 4: 4 % 4 == 0 ✓ -> 4*4 = 16
Result = 1 + 4 + 16 = 21
```

### Complexity Analysis

- **Time Complexity**: O(n), a single pass over the array.
- **Space Complexity**: O(1), using only constant extra space.

## Implementation

```cpp
class Solution {
public:
    int sumOfSquares(vector<int>& nums) {
        int n = nums.size();
        int ret = 0;
        for (int i = 1; i <= n; i++) {
            if (n % i == 0) {
                ret += nums[i-1] * nums[i-1];
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- **1-indexed to 0-indexed conversion**: The loop variable `i` tracks the 1-based index from the problem description, so accessing the array requires `nums[i-1]`, which is the only easy-to-miss detail.
- **Modulo check**: `n % i == 0` tests directly whether the index divides `n`, without needing to precompute divisors.
- **Overflow safety**: With `n <= 50` and `nums[i] <= 50`, the maximum sum of squares is at most 50 * 2500 = 125000, which easily fits in `int`.

## Test Cases

```cpp
TEST(Daily, 2778) {
    Solution s;

    // n = 3, special indices are 1 and 3: 1*1 + 3*3 = 10
    vector<int> nums1 = {1, 2, 3};
    EXPECT_EQ(s.sumOfSquares(nums1), 10);

    // Official Example: n = 4, special indices are 1, 2, 4: 1 + 4 + 16 = 21
    vector<int> nums2 = {1, 2, 3, 4};
    EXPECT_EQ(s.sumOfSquares(nums2), 21);

    // Official Example: n = 6, special indices are 1, 2, 3, 6: 4 + 49 + 1 + 9 = 63
    vector<int> nums3 = {2, 7, 1, 19, 18, 3};
    EXPECT_EQ(s.sumOfSquares(nums3), 63);
}
```

## Summary

1. Simulate the definition directly: accumulate squares for every index `i` where `n % i == 0`.
2. Remember to convert 1-based `i` to 0-based `nums[i-1]`.
3. Time complexity is O(n), space complexity is O(1), and `int` safely holds the maximum result.
