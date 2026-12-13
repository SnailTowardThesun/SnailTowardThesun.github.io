---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2574: Left and Right Sum Differences"
categories: LeetCode
tags: [Easy, Array, Prefix Sum]
---

> The prefix sum technique is commonly used to compute array range sums quickly and is very practical in array operations.

## Problem

LeetCode 2574. Left and Right Sum Differences

Difficulty: **Easy**

Given a 0-indexed integer array `nums`, find a 0-indexed integer array `answer` where:
- `answer.length == nums.length`
- `answer[i] = |leftSum[i] - rightSum[i]|`

Where:
- `leftSum[i]` is the sum of elements to the left of index `i` in the array `nums`. If there is no such element, `leftSum[i] = 0`.
- `rightSum[i]` is the sum of elements to the right of index `i` in the array `nums`. If there is no such element, `rightSum[i] = 0`.

Return the array `answer`.

### Examples

```
Example 1:
Input: nums = [10,4,8,3]
Output: [15,1,11,22]
Explanation:
The array leftSum is [0,10,14,22] and the array rightSum is [15,11,3,0].
The array answer is [|0 - 15|, |10 - 11|, |14 - 3|, |22 - 0|] = [15,1,11,22].

Example 2:
Input: nums = [1]
Output: [0]
Explanation:
The array leftSum is [0] and the array rightSum is [0].
The array answer is [|0 - 0|] = [0].
```

## Approach

This problem can be solved straightforwardly and efficiently using prefix sum arrays.

### Core Idea

1. Build a `leftSum` array where `leftSum[i]` represents the sum of `nums[0..i-1]`.
2. Build a `rightSum` array where `rightSum[i]` represents the sum of `nums[i+1..n-1]`.
3. Iterate through the array and compute `answer[i] = |leftSum[i] - rightSum[i]|`.

### Step-by-Step Walkthrough

Taking Example 1 with `nums = [10,4,8,3]`:

```
Step 1: Compute left prefix sums
leftSum[0] = 0 (no elements on the left)
leftSum[1] = leftSum[0] + nums[0] = 0 + 10 = 10
leftSum[2] = leftSum[1] + nums[1] = 10 + 4 = 14
leftSum[3] = leftSum[2] + nums[2] = 14 + 8 = 22

Step 2: Compute right prefix sums
rightSum[3] = 0 (no elements on the right)
rightSum[2] = rightSum[3] + nums[3] = 0 + 3 = 3
rightSum[1] = rightSum[2] + nums[2] = 3 + 8 = 11
rightSum[0] = rightSum[1] + nums[1] = 11 + 4 = 15

Step 3: Compute absolute differences
answer[0] = |0 - 15| = 15
answer[1] = |10 - 11| = 1
answer[2] = |14 - 3| = 11
answer[3] = |22 - 0| = 22

Final result: [15,1,11,22]
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    vector<int> leftRightDifference(vector<int> &nums) {
        int n = nums.size();

        vector<int> left_pre(n, 0);
        for (int i = 1; i < n; i++) {
            left_pre[i] = nums[i - 1] + left_pre[i - 1];
        }

        vector<int> right_pre(n, 0);
        for (int i = n - 2; i >= 0; i--) {
            right_pre[i] = nums[i + 1] + right_pre[i + 1];
        }

        vector<int> ret;
        for (int i = 0; i < n; i++) {
            ret.push_back(abs(left_pre[i] - right_pre[i]));
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Compute left prefix sums**: `left_pre[i]` stores the sum of `nums[0..i-1]`, computed from left to right.
2. **Compute right prefix sums**: `right_pre[i]` stores the sum of `nums[i+1..n-1]`, computed from right to left.
3. **Compute absolute differences**: Iterate over all indices and compute `|left_pre[i] - right_pre[i]|`.

### Complexity Analysis

- **Time Complexity**: O(n), requiring three linear passes (left prefix sums, right prefix sums, and final differences).
- **Space Complexity**: O(n), for storing the prefix sum arrays.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2574) {
    Solution s;
    vector<int> nums{10, 4, 8, 3};
    auto ret = s.leftRightDifference(nums);
    EXPECT_EQ(vector<int>({15,1,11,22}), ret);
}
```
{% endraw %}

## Summary

This is a classic prefix sum problem. By precomputing the prefix sums from both sides, we can find the absolute difference at every position in O(n) time. Although it uses O(n) extra space, the code is clean, intuitive, and easy to follow. As a follow-up, you can think about how to optimize the extra space down to O(1) by tracking the running left sum and total sum.
