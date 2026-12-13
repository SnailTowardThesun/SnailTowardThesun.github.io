---
lang: en
author: SnailTowardThesun
title: "LeetCode No.53: Maximum Subarray"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming]
---

> Kadane's algorithm boils down to one core decision at each step: start a new subarray at the current element, or extend the previous one? Just take the larger of the two.

## Problem

LeetCode 53. Maximum Subarray

Difficulty: **Medium**

Given an integer array, find the contiguous non-empty subarray with the largest sum and return its sum.

### Examples

```
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: The subarray [4,-1,2,1] has the largest sum.
```

## Approach

### Kadane's Dynamic Programming

- `local`: maximum subarray sum ending at the current element.
- Transition: `local = max(nums[i], local + nums[i])`.
- `global`: the largest `local` seen so far.

When the previous segment has a positive sum, extending it helps; when it's negative, it's better to start fresh from the current element.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Auxiliary Space Complexity**: O(1) for the C++ rolling-variable version, O(n) for the Python DP-array version.

## Implementation

C++ uses rolling variables (O(1) space), while Python uses a DP array (O(n) space, storing the state at every index). Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt53-cpp" name="lt53" checked>
  <input type="radio" id="lt53-py" name="lt53">
  <div class="lang-tab-nav">
    <label for="lt53-cpp">C++</label>
    <label for="lt53-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int maxSubArray(vector<int>& nums) {
        int global = nums[0];
        int local = nums[0];
        int size = nums.size();
        for (int i = 1; i < size; i++) {
            local = nums[i] > local + nums[i] ? nums[i] : local + nums[i];
            global = local > global ? local : global;
        }
        return global;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        n = len(nums)
        dp = [0] * n
        dp[0] = nums[0]
        for i in range(1, n):
            # Extend the previous subarray (beneficial when dp[i-1] > 0) or start fresh; take the larger
            if nums[i] > nums[i] + dp[i - 1]:
                dp[i] = nums[i]
            else:
                dp[i] = nums[i] + dp[i - 1]
        return max(dp)
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Both versions express the exact same transition: `local` in C++ corresponds to `dp[i]` in Python, except C++ only retains the previous step's state; `global` corresponds to `max(dp)` in Python.
- The Python version explicitly stores the best sum ending at each index, making it easy to follow and debug; keeping only the previous step would likewise reduce extra space to O(1).
- All-negative arrays need no special casing: the optimal subarray simply consists of the single largest element (`[-2,-1]` → `-1`).

## Test Cases

C++ side:

```cpp
TEST(Daily, 53) {
    Solution s;
    vector<int> nums1 = {-2, 1, -3, 4, -1, 2, 1, -5, 4};
    EXPECT_EQ(s.maxSubArray(nums1), 6);
    vector<int> nums5 = {-2, -1};
    EXPECT_EQ(s.maxSubArray(nums5), -1);
}
```

Python side (HOT 100 version):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.maxSubArray([-2, 1, -3, 4, -1, 2, 1, -5, 4]) == 6
    assert solution.maxSubArray([1]) == 1
    assert solution.maxSubArray([5, 4, -1, 7, 8]) == 23

    # ---- All-negative arrays: must pick at least one element, answer is the largest single element ----
    assert solution.maxSubArray([-1]) == -1
    assert solution.maxSubArray([-2, -1]) == -1

    # ---- Negative element bridged by positive segments on both sides ----
    assert solution.maxSubArray([1, -2, 3]) == 3
    assert solution.maxSubArray([2, -1, 2]) == 3
```

## Summary

1. At each step, decide whether to "start fresh" or "extend".
2. `local` tracks the current subarray, while `global` tracks the best sum seen so far.
3. Both versions run in O(n) time; the C++ rolling-variable version uses O(1) auxiliary space, and the Python DP-array version uses O(n).
