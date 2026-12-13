---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2333: Minimum Sum of Squared Difference"
categories: LeetCode
tags: [Medium, Array, Binary Search, Greedy]
---

> Minimizing squared error sits at the heart of least squares in statistics and MSE loss in machine learning. With only unit adjustments allowed here, greedily shaving the largest differences first becomes optimal.

## Problem

LeetCode 2333. Minimum Sum of Squared Difference

Difficulty: **Medium**

You are given two positive **0-indexed** integer arrays `nums1` and `nums2` of length `n`.

You can perform two types of operations on `nums1` any number of times (possibly zero):

- **Type 1**: Pick any index `i` and increment `nums1[i]` by 1, at most `k1` times in total;
- **Type 2**: Pick any index `i` and decrement `nums1[i]` by 1, at most `k2` times in total.

Return the minimum possible sum of squared differences `Σ(nums1[i] - nums2[i])^2` after performing the operations.

Constraints: `1 <= n <= 10^5`, `1 <= nums1[i], nums2[i] <= 10^5`, `0 <= k1, k2 <= 10^9`.

### Examples

```
Example 1:
Input: nums1 = [1,2,3,4], nums2 = [2,10,20,19], k1 = 0, k2 = 0
Output: 579
Explanation: No operations allowed: |1-2|² + |2-10|² + |3-20|² + |4-19|² = 1 + 64 + 289 + 225 = 579.

Example 2:
Input: nums1 = [1,4,10,12], nums2 = [5,8,6,9], k1 = 1, k2 = 1
Output: 43
Explanation: Absolute differences are [4,4,4,3]. Using 2 operations to reduce two 4s down to 3
             gives [3,3,4,3], with squared sum = 9 + 9 + 16 + 9 = 43.
```

## Approach

### Core Idea: Bucket Counting + Greedy Peak Shaving

Two key observations drive the solution:

1. **Positions are independent**: Modifying `nums1[i]` does not affect any other index, and whether we add or subtract 1 depends only on the sign of `nums1[i] - nums2[i]`. Thus the combined budget `step = k1 + k2` can be pooled together: each step simply reduces some `|nums1[i] - nums2[i]|` by 1 (down to 0).
2. **Diminishing marginal returns**: Decreasing a difference `d` by 1 reduces the sum of squares by `d^2 - (d-1)^2 = 2d - 1`, which grows with `d`. Hence every step should target the largest current difference—greedy "peak shaving."

Simulating with a heap takes O(n log n), but since the maximum possible difference is bounded by `M = 10^5`, a **bucket array** `arr[d]` counting how many indices have difference `d` lets us sweep from large to small and shift counts down in bulk in amortized O(n + M) time.

### Hand-Traced Example

Using our test case: `nums1 = [7,11,4,19,11,5,6,1,8]`, `nums2 = [4,7,6,16,12,9,10,2,10]`, `k1 = 3`, `k2 = 6`.

The absolute differences are `[3,4,2,3,1,4,4,1,2]`, giving bucket counts `1:2, 2:2, 3:2, 4:3` with total budget `step = 9`:

1. Bucket `d = 4` has 3 items; move all to `d = 3`, spending 3 steps (6 left) → `3:5, 2:2, 1:2`;
2. Bucket `d = 3` has 5 items; move all to `d = 2`, spending 5 steps (1 left) → `2:7, 1:2`;
3. Bucket `d = 2` moves 1 item to `d = 1`, spending 1 step (0 left) → `2:6, 1:3`.

Final answer: `6 × 2² + 3 × 1² = 24 + 3 = 27`.

### Complexity Analysis

- **Time Complexity**: O(n + M), where `M = 10^5` is the upper bound on differences—O(n) to populate buckets and O(M) to sweep and shift counts.
- **Space Complexity**: O(M), for the bucket array.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    long long minSumSquareDiff(vector<int> &nums1, vector<int> &nums2, int k1, int k2) {
        int n = nums1.size();
        long long ret = 0;
        vector<long long> arr(1e5 + 1, 0);

        // Bucket count: arr[d] = number of positions with absolute difference d
        for (auto i = 0; i < n; i++) {
            arr[abs(nums1[i] - nums2[i])]++;
        }

        // Greedy peak shaving: shift counts from largest difference down one tier at a time until budget runs out
        int step = k1 + k2;
        for (int i = arr.size() - 1; i > 0 && step > 0; i--) {
            int change = step < arr[i] ? step : arr[i];
            step -= change;
            arr[i-1] += change;
            arr[i] -= change;
        }

        // Accumulate squared differences
        for (auto i = 0; i < arr.size(); i++) {
            ret += i * i * arr[i];
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- Each index of `arr` represents a difference value and stores its frequency, populated in a single pass.
- Inside the sweep loop, `change = min(step, arr[i])` either empties the entire bucket or exhausts the remaining budget, avoiding one-by-one simulation.
- The loop condition `i > 0` ensures differences never drop below 0 (`arr[0]` is a valid final bucket).
- The return value uses `long long` because summing `n` squares up to `(1e5)^2` can reach `10^15`, easily overflowing a 32-bit `int`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2333) {
    Solution s;

    // Even with leftover budget, differences stop at 0
    vector<int> nums1{7,11,4,19,11,5,6,1,8};
    vector<int> nums2{4,7,6,16,12,9,10,2,10};
    auto k1 = 3, k2 = 6;
    EXPECT_EQ(s.minSumSquareDiff(nums1, nums2, k1, k2), 27);

    // Example 1: zero budget
    vector<int> a1{1,2,3,4}, b1{2,10,20,19};
    EXPECT_EQ(s.minSumSquareDiff(a1, b1, 0, 0), 579);

    // Example 2: two-step peak shaving
    vector<int> a2{1,4,10,12}, b2{5,8,6,9};
    EXPECT_EQ(s.minSumSquareDiff(a2, b2, 1, 1), 43);
}
```
{% endraw %}

## Summary

- Since each step's gain `2d - 1` increases monotonically with `d`, greedily reducing the largest difference is provably optimal.
- When the maximum value range `M` is small, bucket counting improves heap simulation from O(n log n) to O(n + M)—a standard optimization for bounded value ranges.
- Both `k1 + k2` and the squared sum can exceed `int`, so using `long long` for the return value is the most critical implementation detail.
