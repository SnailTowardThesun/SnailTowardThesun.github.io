---
lang: en
author: SnailTowardThesun
title: "LeetCode No.41: First Missing Positive"
categories: LeetCode
tags: [Hard, Array, Hash Table]
---

> Treat the array itself as a hash table: value `x` belongs at index `x - 1`. After placing elements in position, the first index that holds the wrong value gives the answer `index + 1`.

## Problem

LeetCode 41. First Missing Positive

Difficulty: **Hard**

Given an unsorted integer array `nums`, return the smallest positive integer that is not present in `nums`. You must implement an algorithm that runs in O(n) time and uses O(1) auxiliary space.

### Examples

```
Input: nums = [1,2,0]       Output: 3
Input: nums = [3,4,-1,1]    Output: 2
Input: nums = [7,8,9,11,12] Output: 1
```

## Approach

### In-Place Hashing

An array of length `n` can hold at most `n` distinct positive integers, so the answer must lie in `[1, n + 1]`. We place each value `x` in `[1, n]` at its corresponding index `x - 1`.

1. Iterate through each position. While the current value is in `[1, n]` and its target slot does not already hold the same value, swap the two elements.
2. Re-check the current position after each swap because the incoming element may also belong in `[1, n]`. Stop when the target slot already has the same value to avoid infinite loops on duplicates.
3. Scan the array again. The first index where `nums[i] != i + 1` gives the answer `i + 1`. If every position matches, return `n + 1`.

### Complexity Analysis

- **Time Complexity**: O(n), because each valid swap places at least one element into its final position, so at most `n` swaps occur in total.
- **Space Complexity**: O(1).

## Implementation

Both C++ and Python use in-place hashing (cyclic swap). Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt41-cpp" name="lt41" checked>
  <input type="radio" id="lt41-py" name="lt41">
  <div class="lang-tab-nav">
    <label for="lt41-cpp">C++</label>
    <label for="lt41-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int firstMissingPositive(vector<int>& nums) {
        int n = nums.size();
        for (int i = 0; i < n; ++i) {
            while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                int target = nums[i] - 1;
                std::swap(nums[i], nums[target]);
            }
        }
        for (int i = 0; i < n; ++i) {
            if (nums[i] != i + 1) return i + 1;
        }
        return n + 1;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def firstMissingPositive(self, nums: list[int]) -> int:
        n = len(nums)
        for i in range(n):
            # Stop when the target slot already holds the same value to avoid infinite swaps on duplicates
            while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
                j = nums[i] - 1
                nums[i], nums[j] = nums[j], nums[i]

        for i in range(n):
            if nums[i] != i + 1:
                return i + 1
        return n + 1
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- C++ checks whether `nums[i]` is within `[1, n]` before computing `nums[i] - 1`, avoiding signed integer overflow on `INT_MIN`.
- Skipping swaps when the target slot already holds the same value handles both already-placed elements and duplicate numbers.
- Both implementations mutate the input array in-place and use only a constant number of extra variables.

## Test Cases

The C++ regression test covers 32-bit integer boundaries:

```cpp
#include <limits>

TEST(Daily, 41) {
    Solution s;
    vector<int> nums{std::numeric_limits<int>::min(), std::numeric_limits<int>::max(), 1};
    EXPECT_EQ(s.firstMissingPositive(nums), 2);
}
```

Python (aligned with the repository hot100 version using in-place hashing):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Examples ----
    assert solution.firstMissingPositive([1, 2, 0]) == 3
    assert solution.firstMissingPositive([3, 4, -1, 1]) == 2
    assert solution.firstMissingPositive([7, 8, 9, 11, 12]) == 1

    # ---- All 1..n present: answer is n+1 ----
    assert solution.firstMissingPositive([1]) == 2
    assert solution.firstMissingPositive([2, 1]) == 3

    # ---- Duplicates: [1,1] is missing 2 ----
    assert solution.firstMissingPositive([1, 1]) == 2
    assert solution.firstMissingPositive([2, 2, 1]) == 3

    # ---- Same index requires chained swaps to place elements in position ----
    assert solution.firstMissingPositive([2, 3, 4, 1]) == 5

    # ---- All negative / large values: answer is 1 ----
    assert solution.firstMissingPositive([-5, -3]) == 1
    assert solution.firstMissingPositive([100, 200]) == 1
```

## Summary

1. The answer must lie in `[1, n + 1]`, allowing the array itself to act as a hash table.
2. Swap elements into index `x - 1`, guarding against infinite loops on duplicates.
3. Scan for the first index where `nums[i] != i + 1`.
