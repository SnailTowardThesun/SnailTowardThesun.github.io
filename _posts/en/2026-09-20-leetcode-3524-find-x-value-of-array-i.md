---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3524: Find X Value of Array I"
categories: LeetCode
tags: [Medium, Array, Prefix Sum]
---

> Operation wrappers in weekly contest problems are often just a disguise: deleting a prefix and a suffix while leaving a non-empty remainder is simply enumerating every non-empty contiguous subarray. Once you see through that reduction, the problem becomes a classic "count by ending index" DP.

## Problem

LeetCode 3524. Find X Value of Array I (Weekly Contest 446)

Difficulty: **Medium**

You are given an array of **positive integers** `nums` and a positive integer `k`.

You are allowed to perform an operation **once** on `nums`, where in each operation you can remove any **non-overlapping** prefix and suffix from `nums` such that `nums` remains **non-empty** (either the prefix or suffix, or both, may be empty).

The **x-value** of `nums` is defined as the number of ways to perform this operation so that the **product** of the remaining elements leaves a remainder of `x` when divided by `k`. Return an array `result` of size `k`, where `result[x]` is the x-value of `nums` for `0 <= x < k`.

### Examples

```
Example 1:
Input: nums = [1,2,3,4,5], k = 3
Output: [9,2,4]

Example 2:
Input: nums = [1,2,4,8,16,32], k = 4
Output: [18,1,2,0]

Example 3:
Input: nums = [1,1,2,1,1], k = 2
Output: [9,6]
```

## Approach

### Step 1: Strip Away the Operation Wrapper (Crucial Step)

After "removing a prefix and a suffix while leaving the array non-empty," what remains is always a **non-empty contiguous subarray** `[l, r]`. Conversely, choosing any non-empty subarray `[l, r]` uniquely determines the operation (remove the prefix before `l` and the suffix after `r`).

This is a one-to-one correspondence, so:

```
result[x] = number of non-empty subarrays whose product mod k equals x
```

The problem immediately simplifies to counting subarrays grouped by remainder.

### Step 2: Why Not Prefix Products + Division?

Subarray sums can be handled quickly via "difference of prefix sums," but products modulo `k` have **no equivalent shortcut**: dividing prefix products requires modular inverses, which only exist when the remainder is coprime to `k`. Here `k` is not guaranteed to be prime (e.g., `k = 4`), so modular inverses may not exist.

### Step 3: DP Grouped by Ending Position

Define:

```
dp[r] = number of subarrays ending at the current position whose product mod k equals r
```

When processing a new element `num`, let `val = num % k`. Subarrays ending at the current position come from only two sources:

1. **Start fresh**: the single-element subarray containing only `num` → `next[val] += 1`;
2. **Extend**: append `num` to a subarray ending at the previous position. If the old subarray had remainder `r`, the new remainder is `(r * val) % k`:

```
next[(r * val) % k] += dp[r]
```

By modular arithmetic `(a * b) mod k = ((a mod k) * (b mod k)) mod k`, we only ever track remainders—even when `num` is as large as 10⁹.

At each position, add `next` into the total answer array `ret`. Since every subarray is classified once by its unique ending index, the sum across all positions gives the exact total count.

### Two Implementation Details

1. **Use `long long` for counts**: there are `n(n+1)/2` non-empty subarrays; when `n` reaches 10⁵, that is roughly 5 × 10⁹, exceeding 32-bit `int`.
2. **Cast intermediate products safely**: `(1LL * val * r) % k`. Even though `k <= 5` here fits in `int`, widening to `long long` is good defensive practice and carries over safely to larger-`k` variants (such as the follow-up problem 3525).

### Complexity Analysis

- **Time Complexity**: O(n · k). With `k <= 5`, this is effectively O(n).
- **Space Complexity**: O(k) using rolling arrays, independent of `n`.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    vector<long long> resultArray(vector<int> &nums, int k) {
        // ret[r]: total count of subarrays across all positions with product % k == r
        vector<long long> ret(k, 0);

        // dp[r]: count of subarrays ending at the previous index with product % k == r
        vector<long long> dp(k, 0);
        for (auto num : nums) {
            int val = num % k;
            vector<long long> next_dp(k, 0);
            // Subarray consisting solely of the current element
            next_dp[val] += 1;

            // Extend every subarray ending at the previous index with the current element
            for (int r = 0; r < k; r++) {
                if (dp[r] > 0) {
                    int next_val = (1LL * val * r) % k;
                    next_dp[next_val] += dp[r];
                }
            }

            // Accumulate subarrays ending at the current index into the global answer
            for (int r = 0; r < k; r++) {
                ret[r] += next_dp[r];
            }

            dp = std::move(next_dp);
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- Creating a zero-initialized `next_dp` each iteration naturally implements rolling DP: once the iteration finishes, `std::move` transfers it into `dp` without copying the vector.
- `if (dp[r] > 0)` is a minor optimization: negligible when `k <= 5`, but helpful for skipping unreachable zero states in larger-`k` variants.
- `dp` depends only on the previous index rather than storing a 2D table; historical counts are already folded into `ret`, a standard technique for turning a 2D table sum into an on-the-fly accumulation.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3524) {
    Solution s;
    vector<int> nums{1, 2, 3, 4, 5};
    int k = 3;
    auto ret = s.resultArray(nums, k);
    EXPECT_EQ(vector<long long>({9, 2, 4}), ret);

    // Example 2: 21 non-empty subarrays in total, grouped by remainder as [18,1,2,0]
    vector<int> nums2{1, 2, 4, 8, 16, 32};
    EXPECT_EQ(vector<long long>({18, 1, 2, 0}), s.resultArray(nums2, 4));

    // Example 3
    vector<int> nums3{1, 1, 2, 1, 1};
    EXPECT_EQ(vector<long long>({9, 6}), s.resultArray(nums3, 2));

    // Edge case: k = 1, every subarray product mod 1 is 0, n(n+1)/2 = 6 subarrays total
    vector<int> nums4{7, 8, 9};
    EXPECT_EQ(vector<long long>({6}), s.resultArray(nums4, 1));
}
```
{% endraw %}

## Summary

This problem has two hurdles: first, **translating the problem statement** from "number of prefix/suffix removals" into "number of non-empty subarrays"; without that reduction, the wording gets in the way. Second, recognizing that modular multiplication **cannot mimic prefix-sum subtraction** because modular inverses may not exist, which points directly to linear DP grouped by ending index. That DP skeleton—*start fresh* + *transition from previous ending states* + *accumulate per position*—is a universal template for counting subarrays with a target property, whether sums, XORs, or products.
