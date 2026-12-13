---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3411: Maximum Subarray With Equal Products"
categories: LeetCode
tags: [Easy, Array, Enumeration, Math]
---

> For any two positive integers, their product always equals `gcd * lcm`. With three or more numbers, that identity can break — for example, `2 * 3 * 4 = 24`, while `gcd(2, 3, 4) * lcm(2, 3, 4) = 1 * 12 = 12`.

## Problem

Given an array of positive integers `nums`, return the length of the longest contiguous subarray whose elements satisfy `prod(subarray) == gcd(subarray) * lcm(subarray)`. Constraints: `2 <= nums.length <= 100`, `1 <= nums[i] <= 10`. [LeetCode 3411. Maximum Subarray With Equal Products (Easy)](https://leetcode.com/problems/maximum-subarray-with-equal-products/description/)

### Examples

```text
[1, 2, 1, 2, 1, 1, 1] → 5
[2, 3, 4, 5, 6]       → 3
[1, 2, 3, 1, 4, 5, 1] → 5
```

In the first example, the last five elements `[1, 2, 1, 1, 1]` have product `2`, GCD `1`, and LCM `2`, satisfying the equality. Both length-6 subarrays and the full array contain two `2`s, pushing the product to `4` while the LCM stays `2`.

## Approach

Fix the left endpoint and expand the right endpoint one element at a time. Maintain the running product, GCD, and LCM of the current window as `product`, `divisor`, and `multiple`. Appending a new element `x` requires just three updates:

| Window Quantity | Updated Value After Appending `x` |
| --- | --- |
| Product | `product * x` |
| GCD | `gcd(divisor, x)` |
| LCM | `lcm(multiple, x)` |

In the second example, starting from `3`, extending to `[3, 4, 5]` gives product `60`, GCD `1`, and LCM `60`, updating the best length to `3`. Extending to `6` raises the product to `360` while LCM remains `60`, so the best answer stays unchanged.

### Why Start the Answer at Length 2

For any two positive integers `a` and `b`, the identity `a * b == gcd(a, b) * lcm(a, b)` always holds. Since the input has at least two elements, `best` can be initialized to `2`. The outer loop covers every starting index and the inner loop checks every subarray of length at least `2` from that start, guaranteeing we examine the longest valid subarray.

### Complexity Analysis

An array of length `n` has `n(n - 1) / 2` subarrays of length at least `2`. Under constant-time arithmetic, time complexity is `O(n²)` using a constant number of variables. Counting bit-width, the product can reach `10ⁿ` (`O(n)` bits), which Python's arbitrary-precision integers represent exactly up to `10¹⁰⁰`.

## Implementation

```python
from math import gcd, lcm


class Solution:
    def maxLength(self, nums: list[int]) -> int:
        best = 2
        for left, first in enumerate(nums):
            product = divisor = multiple = first
            for right in range(left + 1, len(nums)):
                value = nums[right]
                product *= value
                divisor = gcd(divisor, value)
                multiple = lcm(multiple, value)
                if product == divisor * multiple:
                    best = max(best, right - left + 1)
        return best
```

### Code Walkthrough

When the window contains only `first`, all three running values start equal to `first`. Each inner iteration incorporates `nums[right]` before testing `product == divisor * multiple`, so all three quantities consistently represent the closed interval `[left, right]` of length `right - left + 1`.

## Test Cases

```python
solution = Solution()
assert solution.maxLength([6, 6]) == 2
assert solution.maxLength([4, 9, 5, 7]) == 4
assert solution.maxLength([1] * 100) == 100
assert solution.maxLength([10] * 100) == 2
```

The last two cases have the same length but opposite extremes: all `1`s keep all three quantities equal to `1` across the entire array, while all `10`s keep GCD and LCM at `10`, matching the product only for length `2`.

## Summary

The two-number GCD–LCM identity gives a guaranteed lower bound of 2. By fixing the left endpoint and incrementally updating product, GCD, and LCM, even the maximum `n = 100` checks only 4,950 subarrays.
