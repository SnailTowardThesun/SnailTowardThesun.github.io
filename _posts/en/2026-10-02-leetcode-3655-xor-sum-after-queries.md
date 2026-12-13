---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3655: XOR After Range Multiplication Queries II"
categories: LeetCode
tags: [Medium, Array, Bit Manipulation, Simulation]
---

> For range multiplication updates with step size `k`, simulate them directly and then compute the XOR sum of the entire array. Remember to take the modulo during multiplication to prevent overflow.

## Problem

LeetCode 3655. XOR After Range Multiplication Queries II

Difficulty: **Medium**

You are given an integer array `nums` and a 2D integer array `queries`, where `queries[i] = [l, r, k, v]`.
For each query, multiply every `k`-th element of `nums` from index `l` to `r` inclusive (i.e., `l, l+k, l+2k, ...`) by `v`, and take the result modulo `10^9 + 7`.
After all operations are complete, return the bitwise XOR sum of all elements in `nums`.

### Examples

```
Example 1:
Input: nums = [1, 1, 1], queries = [[0, 2, 1, 4]]
Output: 4
Explanation: After the query, nums becomes [4, 4, 4], and the XOR result is 4 ^ 4 ^ 4 = 4.
```

## Approach

### Brute-Force Simulation + XOR Sum

1. Iterate through each query `[l, r, k, v]`, starting at `l` and stepping by `k` up to `r`, multiplying each element by `v` modulo `10^9 + 7`.
2. After processing all queries, iterate through the array to compute the XOR sum of all elements.

Be sure to use `int64_t` to avoid multiplication overflow.

### Complexity Analysis

- **Time Complexity**: O(q × (r - l) / k), where q is the number of queries.
- **Space Complexity**: O(1), modifying the array in place.

## Implementation

```cpp
class Solution {
private:
    const int mod = 1e9 + 7;

public:
    int xorAfterQueries(vector<int> &nums, vector<vector<int> > &queries) {
        for (auto query: queries) {
            int64_t l = query[0], r = query[1], k = query[2], v = query[3];
            for (int i = l; i <= r; i += k) {
                nums[i] = (nums[i] * v) % mod;
            }
        }

        int ret = nums[0];
        for (int i = 1; i < nums.size(); i++) {
            ret ^= nums[i];
        }
        return ret;
    }
};
```

### Code Walkthrough

- `(nums[i] * v) % mod`: Takes the modulo after multiplication to prevent `int` overflow.
- `for (int i = l; i <= r; i += k)`: Range traversal with step size `k`.
- Finally, `ret ^= nums[i]` computes the bitwise XOR sum.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3655) {
    Solution s;
    std::vector<int> nums{1, 1, 1};
    std::vector<std::vector<int> > queries{{0, 2, 1, 4}};

    auto ret = s.xorAfterQueries(nums, queries);
    EXPECT_EQ(ret, 4);
}
```
{% endraw %}

## Summary

This problem can be solved directly by simulation. Key points:

1. Range traversal with step size `k`: `for (i = l; i <= r; i += k)`;
2. Modular multiplication by `10^9 + 7` using `int64_t` to avoid overflow;
3. Computing the XOR sum over the entire array at the end.
