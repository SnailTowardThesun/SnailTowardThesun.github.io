---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3761: Minimum Absolute Distance Between Mirror Pairs"
categories: LeetCode
tags: [Easy, Hash Table, Math]
---

> Watch out for leading zeros in digit-reversal (mirror) problems: reversing 120 yields 21 rather than 021. Recording "reversed value → index" in a hash table lets us find the minimum pair distance in a single pass.

## Problem

LeetCode 3761. Minimum Absolute Distance Between Mirror Pairs

Difficulty: **Easy**

Given an integer array `nums`, find two elements `nums[i]` and `nums[j]` such that `nums[i]` is a mirror of `nums[j]` (i.e., reversing the digits of `nums[i]` equals `nums[j]`) and `|i - j|` is minimized. Return this minimum distance, or `-1` if no such mirror pair exists.

### Examples

```
Example 1:
Input: nums = [12, 21, 45, 33, 54]
Output: 1
Explanation: 12 and 21 are mirror images of each other, with an index difference of 1.

Example 2:
Input: nums = [120, 21]
Output: 1
Explanation: Reversing 120 gives 21, which pairs with 21 at index 1 for a distance of 1.

Example 3:
Input: nums = [12, 34, 56]
Output: -1
Explanation: No mirror pair exists.
```

## Approach

### Single-Pass Hash Table

1. Define `reverseNum(x)`: reverse digits mathematically, which naturally drops leading zeros.
2. Maintain a hash table `prev` mapping "reversed digit value → most recent index".
3. Iterate through the array; for the current element `x = nums[i]`:
   - If `x` already exists in `prev`, a previous element `prev_x` satisfied `reverseNum(prev_x) = x`, so they form a mirror pair; update `ans = min(ans, i - prev[x])`.
   - Store `reverseNum(x)` with its index `i` in `prev`.
4. After the loop, if `ans` is still its initial value `n + 1`, return `-1`; otherwise return `ans`.

**Key Insight**: Because the keys in `prev` are *reversed* values, finding `x` in `prev` means an earlier element's reverse equals `x`, i.e., that earlier element is a mirror of `x`.

### Complexity Analysis

- **Time Complexity**: O(n), single pass with O(1) hash table operations.
- **Space Complexity**: O(n), storing reversed values in the hash table.

## Implementation

```cpp
class Solution {
   public:
    int minMirrorPairDistance(vector<int>& nums) {
        // Helper to reverse the digits of an integer
        auto reverseNum = [](int x) {
            int y = 0;
            while (x > 0) {
                y = y * 10 + x % 10;
                x /= 10;
            }
            return y;
        };

        int n = nums.size();
        unordered_map<int, int> prev;
        int ans = n + 1;

        for (int i = 0; i < n; ++i) {
            int x = nums[i];
            // Check if the current number is in prev (i.e., a mirror number appeared earlier)
            if (prev.count(x)) {
                ans = min(ans, i - prev[x]);
            }
            // Store the reversed value of the current number with its index in prev
            prev[reverseNum(x)] = i;
        }

        return ans == n + 1 ? -1 : ans;
    }
};
```

### Code Walkthrough

- `reverseNum` reverses digits step by step using `y = y * 10 + x % 10`, naturally discarding leading zeros.
- `prev[reverseNum(x)] = i` always overwrites with the latest index, ensuring subsequent pairs achieve the minimum possible distance.
- `ans` is initialized to `n + 1` (an unreachable distance) to indicate whether any mirror pair was found.

## Test Cases

```cpp
TEST(Daily, 3761) {
    Solution s;

    // Basic case
    auto nums1 = vector<int>{12, 21, 45, 33, 54};
    EXPECT_EQ(s.minMirrorPairDistance(nums1), 1);

    // With leading zeros: reversing 120 gives 21
    auto nums2 = vector<int>{120, 21};
    EXPECT_EQ(s.minMirrorPairDistance(nums2), 1);

    // No mirror pair exists
    auto nums3 = vector<int>{12, 34, 56};
    EXPECT_EQ(s.minMirrorPairDistance(nums3), -1);

    // Multiple duplicate numbers, pick the closest
    auto nums4 = vector<int>{12, 45, 21, 54, 12};
    EXPECT_EQ(s.minMirrorPairDistance(nums4), 2);
}
```

## Summary

The core idea is **storing reversed values in a hash table** to find the minimum mirror pair distance in a single pass:

1. `reverseNum` reverses digits mathematically, naturally stripping leading zeros;
2. `prev` maps "reversed value → index", checking at each step whether the current value mirrors an earlier element;
3. Overwriting with the latest index guarantees the minimum distance.
