---
lang: en
author: SnailTowardThesun
title: "LeetCode No.45: Jump Game II"
categories: LeetCode
tags: [Medium, Array, Greedy]
---

> The current source uses DP to find the minimum jumps to each index—intuitive but O(n²); the optimal approach is an O(n) greedy boundary-expansion algorithm, also included below.

## Problem

LeetCode 45. Jump Game II

Difficulty: **Medium**

Given a 0-indexed integer array `nums` of length `n`, where `nums[i]` represents the maximum length of a forward jump from index `i`. Starting at `nums[0]`, return the minimum number of jumps to reach the last index. The test cases guarantee that you can reach the last index.

### Examples

```
Input: nums = [2,3,1,1,4]
Output: 2
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index (2 jumps total).
```

## Approach

### Dynamic Programming (Current Implementation)

Let `dp[i]` be the minimum number of jumps to reach index `i`:
1. Set `dp[0] = 0` and initialize all other entries to `INT_MAX`.
2. For each `i`, iterate over all `j < i`: if `j + nums[j] >= i` (`i` is reachable from `j`), update `dp[i] = min(dp[i], dp[j])`.
3. After the inner loop finishes, increment `dp[i] += 1` (for the final jump into `i`).

### Greedy Optimal Solution (O(n), Recommended)

Maintain two variables:
- `end`: the farthest boundary reachable with the current jump
- `max_pos`: the farthest index reachable from any position within the current boundary

When the scan reaches `end`, we must take another jump: update `end = max_pos` and increment `steps`. Each jump expands our coverage to `max_pos`, so the jump count when the boundary first reaches or passes the last index is minimal.

### Complexity Analysis

- DP (current): Time O(n²), Space O(n).
- Greedy (optimal): Time O(n), Space O(1).

## Implementation

```cpp
// Current implementation: DP
class Solution {
public:
    int jump(vector<int>& nums) {
        int n = nums.size();
        vector<int> dp(n, INT_MAX);
        dp[0] = 0;
        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[j] + j >= i) {
                    dp[i] = min(dp[i], dp[j]);
                }
            }
            dp[i] += 1;
        }
        return dp[n - 1];
    }
};
```

Greedy reference implementation:

```cpp
class SolutionGreedy {
public:
    int jump(vector<int>& nums) {
        int end = 0, max_pos = 0, steps = 0;
        for (int i = 0; i < (int)nums.size() - 1; i++) {
            max_pos = max(max_pos, i + nums[i]);
            if (i == end) {
                end = max_pos;
                steps++;
            }
        }
        return steps;
    }
};
```

### Code Walkthrough

- In DP, we take `dp[i] = min(dp[i], dp[j])` and add 1 afterward because `dp[j]` counts jumps to `j`, plus one final jump to reach `i`.
- The greedy loop excludes the last element because no jump is needed once we reach the destination.

## Test Cases

```cpp
TEST(TOP150, No45_JumpGameII) {
    Solution solution;
    vector<int> nums{2, 3, 1, 1, 4};
    EXPECT_EQ(solution.jump(nums), 2);
}
```

## Summary

1. The DP formulation is straightforward: take the minimum jump count among all reachable predecessors and add 1.
2. The optimal solution uses greedy boundary expansion in O(n) time and O(1) space.
3. The repository source file can be updated to the greedy version later.

## Supplement: Top 150 C++ Implementation

Below is the current Top 150 implementation, synced to `cplusplus/questions/45.cpp`.

{% raw %}
```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
   public:
    int jump(vector<int>& nums) {
        int n = nums.size();
        vector<int> dp(n, INT_MAX);
        dp[0] = 0;
        for (auto i = 1; i < n; i++) {
            for (auto j = 0; j < i; j++) {
                if (nums[j] + j >= i) {
                    dp[i] = std::min(dp[i], dp[j]);
                }
            }

            dp[i] += 1;
        }
        return dp[n - 1];
    }
};
```
{% endraw %}

### Additional Notes

- This matches the Top 150 source code; if it differs from an earlier snippet above, this section is the current canonical version.
- Key comments from the source (if any) are preserved to clarify variable meanings and boundary handling.
