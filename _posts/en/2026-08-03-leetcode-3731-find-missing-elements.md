---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3731: Find Missing Elements"
categories: LeetCode
tags: [Easy, Sorting, Two Pointers]
---

> Finding missing elements is a common task in data processing, such as checking log sequences or validating ID continuity. Sorting the array and scanning the value range with a pointer efficiently locates every gap without requiring a hash table.

## Problem

LeetCode 3731. Find Missing Elements

Difficulty: **Easy**

You are given an integer array `nums` consisting of **distinct** integers. Originally, `nums` contained **every integer** within a certain range, but some integers might now be **missing**. Both the **smallest** and **largest** integers in that range are still present in `nums`.

Return a **sorted** list of all missing integers in that range in ascending order. If no integers are missing, return an empty list.

### Examples

```
Example 1:
Input: nums = [1, 4, 2, 5]
Output: [3]
Explanation: The smallest integer is 1 and the largest is 5. The full range is [1, 2, 3, 4, 5], so only 3 is missing.

Example 2:
Input: nums = [7, 8, 6, 9]
Output: []
Explanation: The smallest integer is 6 and the largest is 9. The full range is [6, 7, 8, 9], so nothing is missing.

Example 3:
Input: nums = [5, 1]
Output: [2, 3, 4]
Explanation: The smallest integer is 1 and the largest is 5, so 2, 3, and 4 are missing.
```

## Approach

The key observation is that **both the minimum and maximum values are guaranteed to exist**, so any missing integers must lie strictly between them. We simply scan the range `[min, max)` and check which numbers do not appear in the array.

### Core Idea: Sorting + Pointer Scan

1. **Sort**: Sort `nums` in ascending order so that `nums[0]` is the minimum, `nums.back()` is the maximum, and all existing elements are ordered.
2. **Scan the Value Range**: Iterate an integer `i` from `nums[0]` up to `nums.back() - 1` (the maximum is guaranteed to be present, so no check is needed).
3. **Pointer Matching**: Maintain a pointer `pos` tracking the current element to match in the sorted array.
   - If `i == nums[pos]`: `i` is present, so advance `pos`.
   - If `i != nums[pos]`: `i` is missing, so append it to the result.
4. Because all elements are guaranteed to be **distinct**, each `nums[pos]` is matched at most once after sorting, and `pos` moves forward monotonically without backtracking.

### Walkthrough Example

Take `nums = [1, 4, 2, 5]`. After sorting, it becomes `[1, 2, 4, 5]`:

```
i=1: nums[0]=1, match, pos -> 1
i=2: nums[1]=2, match, pos -> 2
i=3: nums[2]=4, mismatch, missing 3, ret=[3]
i=4: nums[2]=4, match, pos -> 3
(i=5 is not < 5, loop terminates)
Result: [3] ✓
```

### Complexity Analysis

- **Time Complexity**: `O(n log n + R)`, where `n` is the length of the array and `R = max - min` is the value range span. Sorting takes `O(n log n)` and scanning takes `O(R)`. Given `n ≤ 100` and `R ≤ 99`, this is very fast.
- **Space Complexity**: `O(1)` (excluding the output array), as sorting is performed in place.

### Comparison with Alternatives

| Approach | Time | Space | Notes |
|----------|------|-------|-------|
| Sorting + Pointer Scan (This solution) | `O(n log n + R)` | `O(1)` | No extra data structures needed |
| Hash Set | `O(n + R)` | `O(n)` | `O(1)` lookups, but requires extra space |
| Boolean Marker Array | `O(n + R)` | `O(R)` | Fast for small ranges via direct indexing |

This solution opts for sorting + pointer scan, avoiding the extra memory of a hash table while remaining fast under the problem constraints.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    vector<int> findMissingElements(vector<int>& nums) {
        vector<int> ret;

        sort(nums.begin(), nums.end());
        int pos = 0;
        for (auto i = nums[0]; i < nums.back(); i++) {
            if (i != nums[pos]) {
                ret.push_back(i);
            } else {
                pos++;
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Sorting**: `sort` orders `nums` ascendingly, placing the minimum first and the maximum last.
2. **Pointer Scan**: `pos` starts at `0`, while `i` iterates from the minimum to one less than the maximum. Advance `pos` on a match, or record `i` on a mismatch.
3. **Boundary**: The loop condition `i < nums.back()` skips checking the maximum (which always exists) and prevents out-of-bounds access on `pos`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3731) {
    Solution s;

    // Basic cases
    auto nums1 = vector<int>{1, 4, 2, 5};
    auto ans1 = vector<int>{3};
    EXPECT_EQ(s.findMissingElements(nums1), ans1);

    auto nums2 = vector<int>{7, 8, 6, 9};
    EXPECT_TRUE(s.findMissingElements(nums2).empty());  // No missing elements

    auto nums3 = vector<int>{5, 1};
    auto ans3 = vector<int>{2, 3, 4};
    EXPECT_EQ(s.findMissingElements(nums3), ans3);

    // Edge cases
    auto nums4 = vector<int>{1, 2, 3, 4, 5, 6, 7, 10};  // Missing 8, 9
    auto ans4 = vector<int>{8, 9};
    EXPECT_EQ(s.findMissingElements(nums4), ans4);

    auto nums5 = vector<int>{3, 4};  // Adjacent numbers, no missing elements
    EXPECT_TRUE(s.findMissingElements(nums5).empty());
}
```
{% endraw %}

## Summary

The idea here is straightforward: since both the minimum and maximum are present, any missing integers must fall strictly between them. After sorting, a single pointer sweeps through the value range and collects every missing number. Compared to using a hash set, this "sorting + two pointers" approach saves `O(n)` extra space and keeps the code clean. One subtle pitfall to avoid is the loop upper bound—using `i < nums.back()` instead of `<=` avoids both a redundant check on the maximum and an out-of-bounds read with `pos`.
