---
lang: en
author: SnailTowardThesun
title: "LeetCode No.238: Product of Array Except Self"
categories: LeetCode
tags: [Medium, Array, Prefix Sum]
---

> Multiplying the product of elements to the left and to the right of an index yields the product except self. Using the multiplicative identity `1` for an empty side handles the ends cleanly as well.

## Problem

LeetCode 238. Product of Array Except Self

Difficulty: **Medium**

Given an integer array `nums`, return an array `answer` such that `answer[i]` equals the product of all elements of `nums` except `nums[i]`. The algorithm must run in O(n) time without using division. Follow-up: solve it in O(1) extra space (excluding the output array).

### Examples

```
Input: nums = [1,2,3,4]
Output: [24,12,8,6]

Input: nums = [-1,1,0,-3,3]
Output: [0,0,9,0,0]
```

## Approach

### Prefix Product × Suffix Product

C++ dual-array implementation:

1. `left` array: accumulates prefix products from left to right, where `left[i]` includes `nums[i]`.
2. `right` array: accumulates suffix products from right to left.
3. The first position takes `right[n-2]`, the last takes `left[n-2]`, and middle positions take `left[i-1] × right[n-i-2]`.

More space-efficient approach: write the prefix products directly into the output array, then sweep from right to left while maintaining the suffix product in a single variable and multiplying in-place—achieving O(1) extra space excluding the output array.

### Complexity Analysis

- C++ dual-array version: O(n) time, O(n) extra space.
- Python output-reuse version: O(n) time, O(1) extra space (excluding output).

## Implementation

C++ uses the dual-array version (`left`/`right` prefix and suffix products), while Python uses the space-saving output-reuse version (writing prefix products into the answer and multiplying a running suffix variable on the way back). Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt238-cpp" name="lt238" checked>
  <input type="radio" id="lt238-py" name="lt238">
  <div class="lang-tab-nav">
    <label for="lt238-cpp">C++</label>
    <label for="lt238-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    vector<int> productExceptSelf(vector<int>& nums) {
        vector<int> left;
        vector<int> right;
        int n = nums.size();

        left.push_back(nums[0]);
        right.push_back(nums[n - 1]);
        for (int i = 1; i < n; i++) {
            left.push_back(nums[i] * left[left.size() - 1]);
        }

        for (int i = n - 2; i >= 0; i--) {
            right.push_back(nums[i] * right[right.size() - 1]);
        }

        vector<int> ret;
        ret.push_back(right[n - 2]);
        for (int i = 1; i < n - 1; i++) {
            ret.push_back(left[i - 1] * right[n - i - 2]);
        }
        ret.push_back(left[n - 2]);
        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def productExceptSelf(self, nums: list[int]) -> list[int]:
        n = len(nums)
        ret = [1] * n

        left = 1  # Product of all elements to the left of index i (excluding itself)
        for i in range(n):
            ret[i] = left
            left *= nums[i]

        right = 1  # Product of all elements to the right of index i (excluding itself)
        for i in range(n - 1, -1, -1):
            ret[i] *= right
            right *= nums[i]

        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Because `right` is accumulated in reverse order, its index maps to `n - i - 2`.
- The Python version avoids a second array: prefix products go into `ret` first, and the suffix product is carried in a scalar variable as we multiply in reverse—reusing the output array as the intermediate buffer for O(1) extra space.
- Whenever a prefix or suffix contains a zero, its product becomes zero. If the input has exactly one zero, only that zero's index ends up with a non-zero answer.
- Dividing the total product by each element violates the no-division constraint and requires special-casing zeros. Both this post and the `hot100` Python solution in the repo use prefix/suffix products to avoid both pitfalls.

## Test Cases

C++ side:

```cpp
TEST(TOP150, No238_ProductExceptSelf) {
    Solution solution;
    vector<int> nums{1, 2, 3, 4};
    auto ret = solution.productExceptSelf(nums);
    vector<int> expected{24, 12, 8, 6};
    EXPECT_EQ(ret, expected);
}
```

Python side (HOT 100 version):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.productExceptSelf([1, 2, 3, 4]) == [24, 12, 8, 6]
    assert solution.productExceptSelf([-1, 1, 0, -3, 3]) == [0, 0, 9, 0, 0]

    # ---- Two zeros: all-zero output ----
    assert solution.productExceptSelf([0, 4, 0]) == [0, 0, 0]

    # ---- Single zero at the start or end, testing empty prefix and empty suffix ----
    assert solution.productExceptSelf([0, 2, 3]) == [6, 0, 0]
    assert solution.productExceptSelf([2, 3, 0]) == [0, 0, 6]

    # ---- Minimum size ----
    assert solution.productExceptSelf([2, 3]) == [3, 2]

    # ---- Negative numbers ----
    assert solution.productExceptSelf([-2, 3]) == [3, -2]
```

You can use a brute-force "multiply all other elements for each index" reference implementation to cross-check the prefix/suffix version; tests should cover negatives, leading/trailing zeros, and multiple zeros.

## Summary

1. Split the product into left and right halves to avoid division.
2. The C++ dual-array version uses O(n) extra space, while the Python output-reuse version achieves O(1) extra space.
3. Inputs containing zeros are handled naturally by prefix and suffix products with no special cases.
