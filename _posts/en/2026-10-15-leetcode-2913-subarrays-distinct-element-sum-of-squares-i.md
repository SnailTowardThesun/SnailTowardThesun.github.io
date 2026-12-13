---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2913: Subarrays Distinct Element Sum of Squares I"
categories: LeetCode
tags: [Easy, Array, Hash Table, Enumeration]
---

> The follow-up version (2914) increases the array length limit to `10^5`, pushing you from an `O(n^2)` brute force to the contribution method—clarifying the problem with brute force first and then optimizing is a classic problem-solving workflow.

## Problem

LeetCode 2913. Subarrays Distinct Element Sum of Squares I

Difficulty: **Easy**

You are given a **0-indexed** integer array `nums`.

The **distinct count** of a subarray of `nums` is defined as follows:

- Let `nums[i..j]` be a subarray of `nums` consisting of all the indices from `i` to `j` such that `0 <= i <= j < nums.length`. Then the **number of distinct values** in `nums[i..j]` is called the distinct count of `nums[i..j]`.

Return the **sum of the squares** of distinct counts of **all** subarrays of `nums`.

### Examples

```
Input: nums = [1,2,1]
Output: 15
Explanation: The six subarrays have distinct counts 1, 1, 1, 2, 2, and 2.
             Sum of squares = 1 + 1 + 1 + 4 + 4 + 4 = 15

Input: nums = [2,2]
Output: 3
Explanation: The three subarrays [2], [2], and [2,2] all have distinct count 1, so sum of squares = 3.
```

## Approach

Because the input size is very small (`n <= 100`), we can simply brute-force all subarrays. The key is the enumeration order—**fix the left endpoint and expand the right endpoint**—so the deduplication set can be maintained incrementally.

1. The outer loop enumerates the subarray's **left endpoint** `i`.
2. The inner loop expands the **right endpoint** `j` starting from `i`, maintaining the distinct values in an `unordered_set` with amortized `O(1)` updates per element.
3. At each step, add the square of the current set size to the answer.

Tracing `nums = [1,2,1]` by hand:

```
i = 0: j=0 {1}       → 1² = 1
       j=1 {1,2}     → 2² = 4
       j=2 {1,2}     → 2² = 4
i = 1: j=1 {2}       → 1² = 1
       j=2 {2,1}     → 2² = 4
i = 2: j=2 {1}       → 1² = 1
Result = 1 + 4 + 4 + 1 + 4 + 1 = 15
```

**Common pitfall**: the inner loop must start at `j = i`, not `0`. Starting from `0` creates invalid subarrays where `j < i` and repeatedly re-counts prefixes starting from index 0—for instance, `[1,2]` would incorrectly produce 10 instead of 6.

### Complexity Analysis

- **Time Complexity**: `O(n^2)`, enumerating all subarrays with amortized `O(1)` hash set insertion per element.
- **Space Complexity**: `O(n)`, as the hash set stores at most `n` distinct elements.

## Implementation

```cpp
class Solution {
public:
    int sumCounts(vector<int>& nums) {
        int ret = 0;
        int n = nums.size();

        for (int i = 0; i < n; i++) {
            unordered_set<int> tmp;
            for (int j = i; j < n; j++) {
                tmp.insert(nums[j]);
                ret += tmp.size() * tmp.size();
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Enumeration order**: fixing `i` first and expanding `j` ensures each inner step only adds one new element without ever rolling back the set—a staple pattern for "subarray + incremental maintenance" problems.
- **Deduplicating with `unordered_set`**: `tmp.size()` always equals the number of distinct values in the current subarray, as inserting duplicates leaves the size unchanged.
- **Overflow check**: when `n = 100` and all elements are distinct, the upper bound of the answer is around `8.7 * 10^6`, which fits easily in `int` without needing `long long`.

## Test Cases

```cpp
TEST(Daily, 2913) {
    Solution s;

    // Official Example 1: distinct counts of the 6 subarrays are 1, 1, 1, 2, 2, 2
    vector<int> nums1 = {1, 2, 1};
    EXPECT_EQ(s.sumCounts(nums1), 15);

    // Official Example 2: all 3 subarrays have distinct count 1
    vector<int> nums2 = {2, 2};
    EXPECT_EQ(s.sumCounts(nums2), 3);

    // Hand-calculated case: subarrays of [1,2] are [1], [2], [1,2] -> 1 + 1 + 4 = 6
    vector<int> nums3 = {1, 2};
    EXPECT_EQ(s.sumCounts(nums3), 6);

    // Edge case: single-element array
    vector<int> nums4 = {7};
    EXPECT_EQ(s.sumCounts(nums4), 1);
}
```

## Summary

1. Fixing the left endpoint and expanding the right endpoint lets the deduplication set update incrementally, forming a foundational pattern for subarray counting problems.
2. The inner loop must start at `j = i`; starting at `0` double-counts invalid subarrays.
3. For `n <= 100`, an `O(n^2)` brute force is plenty; only the follow-up (2914) requires optimizing with the contribution method.
