---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3653: XOR After Range Multiplication Queries I"
categories: LeetCode
tags: [Medium, Array, Bit Manipulation, Simulation]
---

> Multiply elements in a range at step size `k` modulo `10^9 + 7` and then compute the XOR sum of the entire array—a straightforward simulation problem.

## Problem

LeetCode 3653. XOR After Range Multiplication Queries I

Difficulty: **Medium**

You are given an integer array `nums` and a query array `queries`, where `queries[i] = [l, r, k, v]`.
For each query, perform the following operation on `nums`: multiply every element at step size `k` in the range `[l, r]` by `v`, taking the result modulo `10^9 + 7`. After executing all queries, compute and return the bitwise XOR of all elements in the array.

### Examples

```
Example 1:
Input: nums = [1, 1, 1], queries = [[0, 2, 1, 4]]
Output: 4
Explanation: After the query, nums becomes [4, 4, 4], and the XOR result is 4 ^ 4 ^ 4 = 4.
```

## Approach

### Brute-Force Simulation + XOR Sum

1. Iterate through each query and multiply elements in `[l, r]` with step size `k` by `v` modulo `10^9 + 7`.
2. After all queries finish, traverse the array to compute the XOR sum.
3. Store query parameters in `int64_t` to avoid multiplication overflow.

### Complexity Analysis

- **Time Complexity**: O(q × (r - l) / k).
- **Space Complexity**: O(1), modifying the array in place.

## Implementation

```cpp
class Solution {
   public:
    int xorAfterQueries(std::vector<int>& nums, std::vector<std::vector<int> >& queries) {
        int mod = 1e9 + 7;
        // Process each query
        for (auto query : queries) {
            int64_t l = query[0], r = query[1], k = query[2], v = query[3];
            // Multiply elements in range [l, r] with step size k
            for (int i = l; i <= r; i += k) {
                nums[i] = (nums[i] * v) % mod;
            }
        }

        // Compute the XOR result of all elements
        int ret = nums[0];
        for (int i = 1; i < nums.size(); i++) {
            ret ^= nums[i];
        }
        return ret;
    }
};
```

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3653) {
    Solution s;
    std::vector<int> nums{1, 1, 1};
    std::vector<std::vector<int> > queries{{0, 2, 1, 4}};

    auto ret = s.xorAfterQueries(nums, queries);
    EXPECT_EQ(ret, 4);
}
```
{% endraw %}

## Summary

This problem shares the same approach as No. 3655: directly simulate the queries and compute the XOR sum, paying attention to modular multiplication and integer type overflow.
