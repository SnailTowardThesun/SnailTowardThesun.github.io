---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3551: Minimum Swaps to Sort by Digit Sum"
categories: LeetCode
tags: [Medium, Sorting, Greedy]
---

> Permutation cycles yield an elegant result: a misplaced cycle of length `k` needs at least `k - 1` swaps to resolve; counting minimum swaps thus reduces to counting cycles rather than scanning for elements to place each round.

## Problem

LeetCode 3551. Minimum Swaps to Sort by Digit Sum

Difficulty: **Medium** (Weekly Contest 450 Q2)

You are given an array `nums` of **distinct** positive integers.

You need to sort the array in **ascending order** based on the **sum of the digits** of each number; if two numbers have the same digit sum, the smaller number comes first.

Return the **minimum number of swaps** required to rearrange `nums` into this sorted order.

A swap is defined as exchanging the values at two different positions in the array.

Constraints: `1 <= nums.length <= 10^5`, `1 <= nums[i] <= 10^9`, and `nums` consists of distinct positive integers.

### Examples

```
Input: nums = [37,100]
Output: 1
Explanation: The digit sums are [10,1], so the target order is [100,37].
             Swapping 37 and 100 takes 1 swap.

Input: nums = [22,14,33,7]
Output: 0
Explanation: The digit sums are [4,5,6,7], so the array is already sorted.

Input: nums = [18,43,34,16]
Output: 2
Explanation: The digit sums are [9,7,7,7], so the target order is [16,34,43,18].
             Swapping 18 with 16 and 43 with 34 takes 2 swaps.
```

## Approach

The core idea is **Sorting + Permutation Cycle Decomposition**.

1. For each number, build a tuple `(digitSum, value, originalIndex)`.
2. Sort by `(digitSum ascending, value ascending)` to obtain the target arrangement.
3. The mapping between the target arrangement and the original array forms a permutation. Decomposing this permutation into disjoint cycles, each cycle of length `k` requires at least `k - 1` swaps.
4. Use a `visited` array to track visited indices, traverse all cycles, and accumulate `len - 1`.

Taking `nums = [18,43,34,16]` as an example:

```
Original:   18(origin 0), 43(origin 1), 34(origin 2), 16(origin 3)
Digit sums: 9, 7, 7, 7
Sorted:     16(origin 3), 34(origin 2), 43(origin 1), 18(origin 0)

origin = [3, 2, 1, 0]
Cycles: (0 -> 3 -> 0), (1 -> 2 -> 1)
Each cycle has length 2 and needs 1 swap, so the answer is 2.
```

In the code, `container[j][2]` stores the original index of the element that belongs at target rank `j`, so following it traces the inverse of the target permutation. Since a permutation and its inverse have the exact same cycle decomposition, the counted cycles and total swaps remain identical.

### Complexity Analysis

- **Time Complexity**: `O(n log n)`, dominated by sorting; digit-sum calculation and cycle traversal are both `O(n)`.
- **Space Complexity**: `O(n)`, for storing the tuples and the `visited` array.

## Implementation

```cpp
class Solution {
   public:
    int minSwaps(vector<int>& nums) {
        auto digitSum = [](int n) {
            int sum = 0;
            while (n != 0) {
                sum += n % 10;
                n /= 10;
            }
            return sum;
        };

        int n = nums.size();
        vector<array<int, 3>> container;
        container.reserve(n);
        for (int i = 0; i < n; i++) {
            container.emplace_back(array<int, 3>{digitSum(nums[i]), nums[i], i});
        }

        sort(container.begin(), container.end(), [](const array<int, 3>& a, const array<int, 3>& b) {
            if (a[0] == b[0]) {
                return a[1] < b[1];
            }

            return a[0] < b[0];
        });

        int ret = 0;
        vector<bool> visited(n, false);
        for (int i = 0; i < n; i++) {
            if (visited[i]) {
                continue;
            }

            int len = 0;
            for (int j = i; !visited[j]; j = container[j][2]) {
                visited[j] = true;
                ++len;
            }

            ret += len - 1;
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Tuple sorting**: `digitSum` serves as the primary key and the number's value as the secondary key, directly matching the tie-breaking rule.
- **Preserving original indices**: sorting scrambles the positions, so the third element of each tuple records the original index for cycle traversal.
- **Swaps per cycle**: a cycle of length `len` can be restored in `len - 1` swaps; fixed points (length 1) contribute `0`.
- **Initialize the answer**: `ret` must be initialized to `0`, otherwise accumulating into it causes undefined behavior.
- **Avoid debug I/O**: do not print the sorted tuples in the submission, as extra I/O can slow down maximum-constraint test cases.

## Test Cases

```cpp
TEST(Daily, 3551) {
    Solution s;

    // Official Example 1: digit sums [10,1], target order [100,37]
    vector<int> nums1 = {37, 100};
    EXPECT_EQ(1, s.minSwaps(nums1));

    // Official Example 2: already sorted by digit sum, no swaps needed
    vector<int> nums2 = {22, 14, 33, 7};
    EXPECT_EQ(0, s.minSwaps(nums2));

    // Official Example 3: tie-break by value; swap 18/16 and 43/34
    vector<int> nums3 = {18, 43, 34, 16};
    EXPECT_EQ(2, s.minSwaps(nums3));

    // A permutation cycle of length 4 requires at least 3 swaps
    vector<int> nums4 = {277993448, 416038674, 616955867, 539372283};
    EXPECT_EQ(3, s.minSwaps(nums4));
}
```

## Summary

1. Convert custom sorting rules into an explicit target permutation before calculating swap cost.
2. Under arbitrary swaps, the minimum number of swaps to sort is governed by permutation cycles: each cycle of length `k` requires `k - 1` swaps.
3. Comparing the original array and the target array via either the permutation or its inverse yields the exact same cycle structure and answer.
