---
lang: en
author: SnailTowardThesun
title: "LeetCode No.55: Jump Game"
categories: LeetCode
tags: [Medium, Array, Greedy]
---

> Don't worry about how to jump—only track how far you can reach. Maintain `right_most`, the farthest reachable index; any unreachable index immediately exposes a dead end.

## Problem

LeetCode 55. Jump Game

Difficulty: **Medium**

Given an integer array of non-negative integers where you start at the first index and `nums[i]` represents the maximum jump length from that position, determine whether you can reach the last index.

### Examples

```
Input: nums = [2,3,1,1,4]   Output: true
Input: nums = [3,2,1,0,4]   Output: false
Explanation: You will always get stuck at index 3 (value 0) and cannot move past it.
```

## Approach

### Greedy Tracking of the Farthest Reachable Position

1. Initialize `right_most` to `nums[0]`, representing the farthest index currently reachable.
2. Iterate starting from `i = 1`:
   - `i > right_most`: the current index itself is unreachable, so none of the subsequent indices can be reached either; return `false`.
   - Try extending `right_most` with `i + nums[i]`.
3. If the loop completes, every index is reachable, so the end is reachable; return `true`.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    bool canJump(vector<int>& nums) {
        int right_most = nums[0];
        for (int i = 1; i < (int)nums.size(); i++) {
            if (i > right_most) return false;
            right_most = max(right_most, i + nums[i]);
        }
        return true;
    }
};
```

### Code Walkthrough

- The key isn't "whether to jump" at a given step, but "how far the reachable boundary expands"; every reachable position can extend the boundary.
- Once `right_most >= n - 1`, you can even return `true` early.

## Test Cases

```cpp
TEST(TOP150, No55_CanJump) {
    Solution solution;
    vector<int> nums{2, 3, 1, 1, 4};
    EXPECT_TRUE(solution.canJump(nums));
    vector<int> nums2{3, 2, 1, 0, 4};
    EXPECT_FALSE(solution.canJump(nums2));
}
```

## Summary

1. Maintain the reachable right boundary and try extending it at every reachable index.
2. When the current index exceeds the boundary, it's a dead end.
3. Shares the exact same boundary-expansion model as Jump Game II.

## Addendum: Top 150 C++ Implementation

Below is the current implementation from the Top 150 source, synced to `cplusplus/questions/55.cpp`.

{% raw %}
```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
   public:
    bool canJump(vector<int>& nums) {
        int right_most = nums[0];
        for (int i = 1; i < nums.size(); i++) {
            if (i > right_most) {
                return false;
            }

            right_most = std::max(right_most, i + nums[i]);
        }

        return true;
    }
};
```
{% endraw %}

### Notes

- This implementation matches the Top 150 source; if it differs from the earlier version above, treat this section as canonical.
- Any key comments from the source (if present) are preserved for easy reference on variable meanings and edge-case handling.
