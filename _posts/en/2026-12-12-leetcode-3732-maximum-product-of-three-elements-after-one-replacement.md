---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3732: Maximum Product of Three Elements After One Replacement"
categories: LeetCode
tags: [Medium, Array, Greedy, Sorting]
---

> The sign of a product depends solely on the parity of negative factors, while its magnitude depends on absolute values. When we can freely inject a signed extreme value, the sign can always be balanced to positive, reducing the problem to picking the two largest absolute values.

## Problem

Given an integer array `nums`, you must replace **exactly one** element with any integer in the range `[-10^5, 10^5]`. After the replacement, choose three elements at distinct indices from the modified array and return the maximum possible product. Constraints: `3 <= nums.length <= 10^5`, `-10^5 <= nums[i] <= 10^5`. [LeetCode 3732. Maximum Product of Three Elements After One Replacement (Medium)](https://leetcode.com/problems/maximum-product-of-three-elements-after-one-replacement/description/)

### Examples

```text
nums = [-5, 7, 0]       → 3500000. Replace 0 with -10^5: (-5) * 7 * (-10^5) = 3500000.
nums = [-4, -2, -1, -3] → 1200000. Replace -1 or -2 with 10^5: (-4) * (-3) * 10^5 = 1200000.
nums = [0, 10, 0]       → 0.       Regardless of which index is replaced, at least one 0 remains, so the product is always 0.
```

## Approach

Let `a` and `b` be the two elements with the largest absolute values in the original array (at distinct indices). Since the array has length at least 3, there is always a third distinct index we can replace with a new value:

- If `a` and `b` have the same sign (or either is 0), replace the third position with `+10^5`;
- If `a` and `b` have opposite signs, replace the third position with `-10^5`.

The product of these three elements is guaranteed to be non-negative and equals `|a| * |b| * 10^5`.

Conversely, every element in the modified array has an absolute value of at most `10^5`. Thus, whether or not the chosen triplet includes the replaced element, its product magnitude cannot exceed `|a| * |b| * 10^5`. This value is therefore both achievable and a global upper bound. For arrays with at most one non-zero element like `[0, 10, 0]`, the second-largest absolute value is 0, and the formula likewise yields 0.

In implementation, take the absolute value of every element, sort in ascending order, and multiply the last two elements by `100000`. Note that the answer can reach `10^5 * 10^5 * 10^5 = 10^15`, exceeding the 32-bit signed integer range, so C++ must compute the product using 64-bit integers.

### Complexity Analysis

Copying and sorting the array of length `n` takes `O(n log n)` time, and storing the absolute-value array uses `O(n)` extra space.

## Implementation

C++ copies the elements into a `vector<int64_t>` before taking absolute values and sorting; Python builds the absolute-value list with a comprehension and sorts via `sorted`.

<div class="lang-tabs">
  <input type="radio" id="lt3732-cpp" name="lt3732-lang" checked>
  <input type="radio" id="lt3732-py" name="lt3732-lang">
  <div class="lang-tab-nav">
    <label for="lt3732-cpp">C++</label>
    <label for="lt3732-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <algorithm>
#include <cstdint>
#include <vector>

using namespace std;

class Solution {
   public:
    long long maxProduct(vector<int>& nums) {
        vector<int64_t> container(nums.begin(), nums.end());
        for (auto i = 0; i < container.size(); i++) {
            if (container[i] < 0) {
                container[i] = 0 - container[i];
            }
        }
        sort(container.begin(), container.end());

        return 100000 * container[container.size() - 1] * container[container.size() - 2];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def maxProduct(self, nums: list[int]) -> int:
        abs_nums = [abs(i) for i in nums]
        abs_nums = sorted(abs_nums)
        return 10**5 * abs_nums[-1] * abs_nums[-2]
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

The C++ solution widens the input to `int64_t` before negation and multiplication, so `100000 * container[...]` evaluates in 64-bit arithmetic without overflow; after sorting, `container.size() - 1` and `container.size() - 2` hold the largest and second-largest absolute values.

The Python solution computes `[abs(i) for i in nums]`, sorts ascending, and multiplies `abs_nums[-1]` and `abs_nums[-2]` by `10**5`; Python integers have arbitrary precision, so overflow is not a concern.

## Test Cases

Beyond the official examples and boundary extremes, we can brute-force all replacement positions and extreme replacement values (`-10^5`, `0`, `10^5`) on small arrays to cross-check the formula.

```python
from itertools import combinations, product

solution = Solution()

# Official examples
assert solution.maxProduct([-5, 7, 0]) == 3500000
assert solution.maxProduct([-4, -2, -1, -3]) == 1200000
assert solution.maxProduct([0, 10, 0]) == 0

# Edge cases: all zeros and overflow guard at extreme values
assert solution.maxProduct([0, 0, 0]) == 0
assert solution.maxProduct([-100000, 100000, 0]) == 10**15

# Brute-force verification on small arrays
for nums in product((-3, -1, 0, 2, 4), repeat=4):
    expected = max(
        a * b * c
        for idx in range(len(nums))
        for repl in (-100000, 0, 100000)
        for a, b, c in combinations(nums[:idx] + (repl,) + nums[idx + 1 :], 3)
    )
    assert solution.maxProduct(list(nums)) == expected, nums
```

## Summary

Because the replacement value can freely choose `+10^5` or `-10^5`, the signs of any two original elements never restrict us. Taking absolute values, sorting, and multiplying the top two by `10^5` gives the optimal answer.
