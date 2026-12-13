---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2770: Maximum Number of Jumps to Reach the Last Index"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming]
---

> Jump game problems are classic applications of dynamic programming, often used to model real-world tasks such as robot path planning and resource allocation.

## Problem

LeetCode 2770. Maximum Number of Jumps to Reach the Last Index

Difficulty: **Medium**

You are given a **0-indexed** array of integers `nums` of length `n` and an integer `target`.

You are initially positioned at index `0`. In one step, you can jump from index `i` to any index `j` such that `i < j < n` and `-target <= nums[j] - nums[i] <= target`.

Return the **maximum number of jumps** you can make to reach index `n - 1`. If there is no way to reach index `n - 1`, return `-1`.

### Examples

```text
Example 1:
Input: nums = [1,3,6,4,1,2], target = 2
Output: 3
Explanation: To go from index 0 to index n - 1 with the maximum number of jumps, you can perform the following jumping sequence:
- Jump from index 0 to index 1. 
- Jump from index 1 to index 3.
- Jump from index 3 to index 5.
It can be proven that there is no other jumping sequence that goes from 0 to n - 1 with more than 3 jumps. Hence, the answer is 3.

Example 2:
Input: nums = [1,3,6,4,1,2], target = 3
Output: 5

Example 3:
Input: nums = [1,3,6,4,1,2], target = 0
Output: -1
```

## Approach

This problem can be solved using dynamic programming with memoized search (top-down DP).

### Core Idea

1. **DP State Definition**:
   - Define `dp[i]` as the maximum number of jumps needed to reach index `i` starting from index `0`.
   - For each position `j`, iterate over all `i < j`. If `|nums[j] - nums[i]| <= target`, then `dp[j] = max(dp[j], dp[i] + 1)`.
   - Base case: `dp[0] = 0` (no jumps needed at the starting index).

2. **Memoized Search Implementation**:
   - Use recursion with memoization, tracing backward from the last index.
   - `container[j]` stores the maximum number of jumps from index `0` to index `j`.
   - If `container[j]` has already been computed, return it directly.
   - Otherwise, iterate through all `i < j` to find the maximum valid jump count.

### Algorithm Walkthrough

Taking `nums = [1,3,6,4,1,2]`, `target = 2` from Example 1:

```text
Step 1: Initialize
dp[0] = 0 (starting point)

Step 2: Compute dp[1]
Check i=0: |3-1|=2 <= 2 ✓
dp[1] = max(dp[1], dp[0]+1) = 1

Step 3: Compute dp[2]
Check i=0: |6-1|=5 > 2 ✗
Check i=1: |6-3|=3 > 2 ✗
dp[2] = -1 (unreachable)

Step 4: Compute dp[3]
Check i=0: |4-1|=3 > 2 ✗
Check i=1: |4-3|=1 <= 2 ✓, dp[3] = dp[1]+1 = 2
Check i=2: dp[2] = -1, skip

Step 5: Compute dp[4]
Check i=0: |1-1|=0 <= 2 ✓, dp[4] = dp[0]+1 = 1
Check i=1: |1-3|=2 <= 2 ✓, dp[4] = max(1, dp[1]+1) = 2
Check i=2: dp[2] = -1, skip
Check i=3: |1-4|=3 > 2 ✗

Step 6: Compute dp[5] (final answer)
Check i=0: |2-1|=1 <= 2 ✓, dp[5] = dp[0]+1 = 1
Check i=1: |2-3|=1 <= 2 ✓, dp[5] = max(1, dp[1]+1) = 2
Check i=2: dp[2] = -1, skip
Check i=3: |2-4|=2 <= 2 ✓, dp[5] = max(2, dp[3]+1) = 3
Check i=4: |2-1|=1 <= 2 ✓, dp[5] = max(3, dp[4]+1) = 3

Final result: dp[5] = 3
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int dfs(vector<int> &nums, int j, int target, vector<int> &container) {
        if (j == 0) {
            return 0;
        }

        int& res = container[j];
        if (res) {
            return res;
        }

        res = INT_MIN;
        for (int i = 0; i < j; i++) {
            if (abs(nums[i] - nums[j]) <= target) {
                res = max(res, dfs(nums, i, target, container) + 1);
            }
        }

        return res;
    }

    int maximumJumps(vector<int> &nums, int target) {
        auto container = vector<int>(nums.size());

        auto ret = dfs(nums, nums.size() - 1, target, container);

        return ret < 0 ? -1 : ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **`dfs` function**:
   - Parameters: the `nums` array, target index `j`, `target` threshold, and memoization array `container`.
   - Base case: returns `0` when `j == 0` (the start).
   - If `container[j]` is already computed, returns it directly.
   - Otherwise, checks all `i < j` to find the maximum number of jumps satisfying the condition.

2. **`maximumJumps` function**:
   - Creates the memoization array `container`.
   - Calls `dfs` to compute the maximum number of jumps from index `0` to the last index.
   - If the result is negative (unreachable), returns `-1`; otherwise, returns the result.

### Complexity Analysis

- **Time Complexity**: O(n²), due to examining all pairs `(i, j)` with `i < j`.
- **Space Complexity**: O(n), for the memoization array and recursion stack.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2770) {
    Solution s;

    // Test case 1
    auto nums1 = vector<int>{1, 3, 6, 4, 1, 2};
    auto target1 = 2;
    auto ret1 = s.maximumJumps(nums1, target1);
    EXPECT_EQ(ret1, 3);

    // Test case 2
    auto nums2 = vector<int>{1, 3, 6, 4, 1, 2};
    auto target2 = 3;
    auto ret2 = s.maximumJumps(nums2, target2);
    EXPECT_EQ(ret2, 5);

    // Test case 3
    auto nums3 = vector<int>{1, 3, 6, 4, 1, 2};
    auto target3 = 0;
    auto ret3 = s.maximumJumps(nums3, target3);
    EXPECT_EQ(ret3, -1);
}
```
{% endraw %}

## Summary

The key to this problem is formulating the dynamic programming state transition. With memoized search, we avoid redundant subproblem calculations and keep the time complexity at O(n²). This problem demonstrates a classic application of DP to path-jumping optimization and is a common interview topic.
