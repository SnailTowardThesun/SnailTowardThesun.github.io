---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1855: Maximum Distance Between a Pair of Values"
categories: LeetCode
tags: [Medium, Array, Two Pointers]
---

> Finding the maximum `j - i` with `nums1[i] <= nums2[j]` across two non-increasing arrays naturally invites Two Pointers or Binary Search due to monotonicity.

## Problem

LeetCode 1855. Maximum Distance Between a Pair of Values

Difficulty: **Medium**

You are given two **0-indexed** non-increasing integer arrays `nums1` and `nums2`. A pair of indices `(i, j)` is valid if `i <= j` and `nums1[i] <= nums2[j]`. Return the maximum distance `j - i` among all valid pairs, or `0` if there are none.

### Examples

```
Example 1:
Input: nums1 = [55,30,5,4,2], nums2 = [100,20,10,10,5]
Output: 2
Explanation: The valid pair (2, 4) gives nums1[2]=5 <= nums2[4]=5 with distance 4 - 2 = 2.

Example 2:
Input: nums1 = [2,2,2], nums2 = [10,10,1]
Output: 1
```

## Approach

### Approach 1: Binary Search (O(n log m))

Since `nums2` is non-increasing, for each `nums1[i]` we want the rightmost position `j` in `nums2` such that `nums2[j] >= nums1[i]`.

- Use `upper_bound` with `greater<int>{}` to find the first position `pos` in `nums2` that is **strictly less** than `nums1[i]`.
- The largest valid index is `j = pos - 1`.
- If `pos > i`, update the maximum distance with `pos - 1 - i`.

### Approach 2: Two Pointers (O(n + m), Optimal)

Exploiting the non-increasing property of both arrays, scan with two pointers `i` and `j`:

1. `nums1[i] <= nums2[j]`: valid pair—update `ret = max(ret, j - i)`, then advance `j++` to try for a larger distance.
2. `nums1[i] > nums2[j]`: the current `i` cannot pair with `j`, so advance `i++` to move to a smaller `nums1[i]`.
3. Stop when either pointer goes out of bounds.

Correctness: when `nums1[i] > nums2[j]`, because `nums1` is non-increasing, no `j' <= j` could have paired better, and for all `i' > i` we have `nums1[i'] <= nums1[i]`. Advancing `i` never misses a better pair, while `j` only moves forward, ensuring linear time.

### Complexity Analysis

- **Binary Search**: Time O(n log m), Space O(1).
- **Two Pointers**: Time O(n + m), Space O(1).

## Implementation

```cpp
// Approach 1: Binary Search
class Solution {
   public:
    int maxDistance(vector<int>& nums1, vector<int>& nums2) {
        int ret = 0;
        for (int i = 0; i < nums1.size(); ++i) {
            auto t = nums1[i];
            auto pos = upper_bound(nums2.begin(), nums2.end(), t, greater<int>{}) - nums2.begin();
            if (pos > i) {
                ret = max(ret, static_cast<int>(pos - 1 - i));
            }
        }
        return ret;
    }
};

// Approach 2: Two Pointers
class Solution2 {
   public:
    int maxDistance(vector<int>& nums1, vector<int>& nums2) {
        int ret = 0;
        int i = 0, j = 0;
        while (i < nums1.size() && j < nums2.size()) {
            if (nums1[i] <= nums2[j]) {
                ret = max(ret, j - i);
                ++j;
            } else {
                ++i;
            }
        }
        return ret;
    }
};
```

### Code Walkthrough

- `upper_bound(begin, end, t, greater<int>{})`: locates the first element strictly less than `t` in a non-increasing range.
- In Two Pointers, `j` never moves backward, which guarantees O(n + m) time.

## Test Cases

```cpp
TEST(Daily, 1855) {
    Solution s;
    auto nums1 = vector<int>{55, 30, 5, 4, 2};
    auto nums2 = vector<int>{100, 20, 10, 10, 5};
    auto ret = s.maxDistance(nums1, nums2);
    EXPECT_EQ(ret, 2);
}
```

## Summary

The key to this problem is leveraging the **non-increasing** monotonicity of both arrays:

1. Binary Search uses `upper_bound` + `greater` to quickly find the rightmost valid `j`.
2. Two Pointers greedily advances `i` when `nums1[i]` is too large and advances `j` otherwise to expand the distance, achieving linear time.

Two Pointers is the go-to approach for finding optimal pairs across two sorted sequences.
