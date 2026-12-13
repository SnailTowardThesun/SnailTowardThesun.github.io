---
lang: en
author: SnailTowardThesun
title: "LeetCode No.11: Container With Most Water"
categories: LeetCode
tags: [Medium, Array, Two Pointers]
---

> Shrink two pointers inward from both ends, always moving the shorter side—this is the quintessential introductory problem for greedy two pointers.

## Problem

LeetCode 11. Container With Most Water

Difficulty: **Medium**

You are given an integer array `height` of length `n`, where each element represents a vertical line. Find two lines that together with the x-axis form a container holding the most water, and return the maximum area. You may not slant the container.

### Examples

```
Input: [1,8,6,2,5,4,8,3,7]
Output: 49

Input: [1,1]
Output: 1
```

## Approach

### Greedy Two Pointers

Area = `min(height[left], height[right]) × (right - left)`.

1. Start with two pointers at both ends, giving the maximum width.
2. Each step, move the shorter side inward: moving the taller side shrinks the width while keeping the height upper bound unchanged, so the area can never increase; only moving the shorter side can potentially find a taller line.
3. Track the maximum area along the way until the two pointers meet.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

Both C++ and Python share the same logic (converging two pointers, always moving the shorter line)—click the tabs below to switch:

<div class="lang-tabs">
  <input type="radio" id="lt11-cpp" name="lt11" checked>
  <input type="radio" id="lt11-py" name="lt11">
  <div class="lang-tab-nav">
    <label for="lt11-cpp">C++</label>
    <label for="lt11-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
public:
    int maxArea(vector<int>& height) {
        int i = 0;
        int j = height.size() - 1;
        int result = 0;
        while (i < j) {
            int area = (j - i) * min(height[i], height[j]);
            result = max(result, area);
            if (height[i] <= height[j]) i++;
            else j--;
        }
        return result;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def maxArea(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        ret = 0
        while left < right:
            # Record area before shrinking; area is bounded by the shorter line and the gap width
            ret = max(ret, min(height[left], height[right]) * (right - left))
            # Always move the shorter line: moving the taller one can never yield a larger area
            if height[left] > height[right]:
                right -= 1
            else:
                left += 1
        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Move the left pointer when `height[i] <= height[j]`, otherwise move the right pointer. When both sides have equal height, moving either side is valid (both implementations choose the left pointer for consistent behavior).
- **Record the area before shrinking**: the area at the current pointer pair must be calculated first—once shrunk, that exact width is gone.
- Greedy correctness in one sentence: no pair formed between the discarded shorter line and any line in between can exceed the current area (smaller width and no higher ceiling), so eliminating it is safe.

## Test Cases

C++:

```cpp
TEST(Daily, 11) {
    Solution s;
    vector<int> height1 = {1, 8, 6, 2, 5, 4, 8, 3, 7};
    EXPECT_EQ(s.maxArea(height1), 49);
    vector<int> height3 = {4, 3, 2, 1, 4};
    EXPECT_EQ(s.maxArea(height3), 16);
}
```

Python (hot100 version):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: lines of height 8 and 7 ----
    assert solution.maxArea([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49

    # ---- Official Example 2: minimum size ----
    assert solution.maxArea([1, 1]) == 1

    # ---- Additional case: equal heights at both ends ----
    assert solution.maxArea([4, 3, 2, 1, 4]) == 16

    # ---- Additional case: taller middle vs. wider ends ----
    assert solution.maxArea([1, 2, 1]) == 2

    # ---- Contains zero height: a zero-height line holds no water ----
    assert solution.maxArea([0, 5]) == 0

    # ---- Decreasing sequence: width-height trade-off, min(5,3)*2 = 6 ----
    assert solution.maxArea([5, 4, 3, 2, 1]) == 6
```

## Summary

1. Starting two pointers at both ends ensures we begin with the maximum width;
2. Always move the shorter side, since moving the taller side cannot yield a better solution;
3. O(n) time and O(1) space.
