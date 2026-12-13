---
lang: en
author: SnailTowardThesun
title: "LeetCode No.209: Minimum Size Subarray Sum"
categories: LeetCode
tags: [Medium, Array, Sliding Window]
---

> Positive elements are why the sliding window works: adding an element only increases the sum and removing one only decreases it, allowing the window to shrink monotonically without backtracking.

## Problem

LeetCode 209. Minimum Size Subarray Sum

Difficulty: **Medium**

Given an array of `n` positive integers `nums` and a positive integer `target`, find the minimal length of a contiguous subarray whose sum is greater than or equal to `target`. Return `0` if no such subarray exists.

### Examples

```
Input: target = 7, nums = [2,3,1,2,4,3]
Output: 2 (subarray [4,3])

Input: target = 11, nums = [1,1,1,1,1,1,1,1]
Output: 0
```

## Approach

### Sliding Window

1. Advance the right pointer to expand the window and accumulate `sum`.
2. While `sum >= target`, shrink from the left: record the window length, then subtract and advance the left pointer until `sum < target`.
3. If `result` remains `INT_MAX`, no valid subarray was found, so return `0`.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int n = nums.size();
        int left = 0, sum = 0;
        int result = INT_MAX;

        for (int right = 0; right < n; right++) {
            sum += nums[right];
            while (sum >= target) {
                result = min(result, right - left + 1);
                sum -= nums[left++];
            }
        }
        return result == INT_MAX ? 0 : result;
    }
};
```

### Code Walkthrough

- The inner `while` loop shrinks the window until it falls below `target`, capturing every minimal candidate right at the shrinking boundary.

## Test Cases

```cpp
TEST(TOP150, 209) {
    Solution s;
    vector<int> nums{2, 3, 1, 2, 4, 3};
    EXPECT_EQ(2, s.minSubArrayLen(7, nums));
}
```

## Summary

1. A fixed-condition sliding window problem on positive integers;
2. Expand right and shrink left so each pointer traverses the array at most once;
3. Distinguish between "target never reached" and "length 0".

## Addendum: Top 150 C++ Implementation

Below is the current implementation from the Top 150 source, synced to `cplusplus/questions/209.cpp`.

{% raw %}
```cpp
#include <climits>
#include <vector>

using namespace std;

class Solution {
   public:
    int minSubArrayLen(int target, vector<int>& nums) {
        int n = nums.size();
        int left = 0;
        int sum = 0;
        int result = INT_MAX;

        for (int right = 0; right < n; right++) {
            sum += nums[right];

            while (sum >= target) {
                result = min(result, right - left + 1);
                sum -= nums[left];
                left++;
            }
        }

        return result == INT_MAX ? 0 : result;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation stays in sync with the Top 150 source; if it differs from the earlier snippet above, treat this current version as canonical.
- Key source comments (where present) are preserved to clarify variable semantics and boundary handling.
