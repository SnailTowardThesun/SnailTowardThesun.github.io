---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2567: Minimum Score by Changing Two Elements"
categories: LeetCode
tags: [Medium, Array, Sorting, Greedy]
---

> Changing two chosen positions to the same value inside the range of the remaining elements forces the minimum absolute difference to zero while preserving the range of the remaining elements.

## Problem

LeetCode 2567. Minimum Score by Changing Two Elements

Difficulty: **Medium**

You are given an integer array `nums`. Across all pairs of distinct indices, the low score is the minimum absolute difference, the high score is the maximum absolute difference, and the score of `nums` is their sum. You can change the values of at most two elements in `nums` to any integer. Return the minimum possible score after changing two elements.

[LeetCode Problem Link](https://leetcode.com/problems/minimum-score-by-changing-two-elements/description/)

Constraints:

- `3 <= nums.length <= 10^5`
- `1 <= nums[i] <= 10^9`

### Examples

```text
Input: nums = [1,4,3]
Output: 0
Explanation: Change 1 and 4 to 3 so both the high and low scores become 0.

Input: nums = [1,4,7,8,5]
Output: 3
Explanation: Change 1 and 4 to 6 to get [6,6,7,8,5]. The low score is 0 and the high score is 8 - 5 = 3.
```

## Approach

### Fix the Two Positions to Modify

Let `lo` and `hi` be the minimum and maximum among the remaining `n - 2` elements. Regardless of what the two modified elements are changed to, the remaining elements stay in the array, so the high score is at least `hi - lo` and the low score is at least `0`. Setting both modified positions to the same integer inside `[lo, hi]` makes the low score `0` and the high score `hi - lo`, matching this lower bound exactly.

### Sort and Check Three Contiguous Windows

After sorting, any subset of `n - 2` kept elements spans at least `n - 2` sorted positions between its minimum and maximum. Therefore, you can always pick a contiguous block of `n - 2` sorted elements whose range is at most that of the arbitrary subset. There are only three contiguous windows of length `n - 2`, corresponding to the three choices below:

| Modified Positions | Range of Remaining Elements |
|--------------------|-----------------------------|
| Two largest | `nums[n-3] - nums[0]` |
| One largest and one smallest | `nums[n-2] - nums[1]` |
| Two smallest | `nums[n-1] - nums[2]` |

The minimum of these three values is the answer.

### Hand Trace of Example 2 (nums = [1,4,7,8,5] -> sorted [1,4,5,7,8])

- Drop two largest (7, 8): range `5 - 1 = 4`
- Drop one largest and one smallest (8, 1): range `7 - 4 = 3`
- Drop two smallest (1, 4): range `8 - 5 = 3`

Both of the last two windows yield the minimum score `3`. For instance, changing `8` and `1` to `5` gives a low score of `0` and a high score of `3`.

### Complexity Analysis

- Time complexity is `O(n log n)` for both implementations, dominated by sorting.
- Typical `std::sort` implementations in C++ use `O(log n)` stack space, while CPython's `list.sort()` uses `O(n)` temporary space in the worst case. Evaluating the three candidates takes `O(1)` extra space.

## Implementation

The C++ and Python solutions correspond line by line (sort + minimum of three expressions). Click the tabs to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt2567-cpp" name="lt2567" checked>
  <input type="radio" id="lt2567-py" name="lt2567">
  <div class="lang-tab-nav">
    <label for="lt2567-cpp">C++</label>
    <label for="lt2567-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int minimizeSum(vector<int>& nums) {
        int n = nums.size();
        sort(nums.begin(), nums.end());
        // Three choices: drop two largest / one largest and one smallest / two smallest
        return min(nums[n - 3] - nums[0], min(nums[n - 2] - nums[1], nums[n - 1] - nums[2]));
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def minimizeSum(self, nums: list[int]) -> int:
        nums.sort()
        # Three choices: drop two largest / one largest and one smallest / two smallest
        return min(nums[-3] - nums[0], nums[-2] - nums[1], nums[-1] - nums[2])
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Both versions sort the input array in place. Python's `nums[-3]` corresponds to C++'s `nums[n-3]`.
- When `n = 3`, only one element remains, so all three windows have a range of `0`.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.minimizeSum([1, 4, 3]) == 0
    assert solution.minimizeSum([1, 4, 7, 8, 5]) == 3

    # ---- All equal: range is already 0 ----
    assert solution.minimizeSum([1, 1, 1, 1]) == 0

    # ---- Minimum size n=3: all elements can be made equal, answer is always 0 ----
    assert solution.minimizeSum([1, 2, 3]) == 0

    # ---- n=4: keep two adjacent values ----
    assert solution.minimizeSum([1, 2, 3, 4]) == 1

    # ---- Each of the three endpoint choices is uniquely optimal ----
    assert solution.minimizeSum([1, 2, 3, 10, 20]) == 2
    assert solution.minimizeSum([1, 10, 11, 12, 100]) == 2
    assert solution.minimizeSum([1, 10, 20, 21, 22]) == 2
```

## Summary

Setting the two modified positions to the same number within the range of the remaining elements makes the total score equal to the range of the remaining elements. Sort the array and take the minimum range over the three contiguous windows of length `n - 2`.
