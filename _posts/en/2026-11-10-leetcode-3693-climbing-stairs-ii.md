---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3693: Climbing Stairs II"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming]
---

> A shortest path with bounded step sizes can be written as a linear DP: the final step reaching stair `j` can only come from the previous three stairs. Keep stair indices separate from array indices—the fee for stair `j` is stored at `costs[j-1]`.

## Problem

LeetCode 3693. Climbing Stairs II — Biweekly Contest 166 Q2

Difficulty: **Medium**

You are climbing a staircase with `n + 1` steps, numbered from `0` to `n`. You are given an integer array `costs` of length `n`. While the problem statement describes fees in 1-based terms, this post uses 0-based array indexing consistently: the cost of step `j` is `costs[j-1]`.

From step `i`, you can **only** jump to step `i + 1`, `i + 2`, or `i + 3`. The cost of jumping from step `i` to step `j` is defined as:

```text
costs[j-1] + (j - i)^2
```

You start at step `0` with initial `cost = 0`. Return the **minimum** total cost required to reach step `n`.

Constraints:

- `1 <= n == costs.length <= 10^5`
- `1 <= costs[i] <= 10^4`

### Examples

```text
Input: n = 4, costs = [1,2,3,4]
Output: 13
Explanation: Optimal path 0 -> 1 -> 2 -> 4
  0 -> 1: costs[0] + 1² = 1 + 1 = 2
  1 -> 2: costs[1] + 1² = 2 + 1 = 3
  2 -> 4: costs[3] + 2² = 4 + 4 = 8
  Total cost: 2 + 3 + 8 = 13
```

```text
Input: n = 4, costs = [5,1,6,2]
Output: 11
Explanation: Optimal path 0 -> 2 -> 4: (1+4) + (2+4) = 11, skipping the expensive step 1.
```

```text
Input: n = 3, costs = [9,8,3]
Output: 12
Explanation: One single jump 0 -> 3: 3 + 3² = 12.
```

## Approach

### State and Transition

Classic linear DP: let `dp[j]` be the minimum total cost to reach step `j`. The last jump must come from `j-1`, `j-2`, or `j-3`, whose squared jump penalties are `1`, `4`, and `9` respectively. The landing fee `costs[j-1]` (0-based array!) is identical for all three jump lengths:

```text
dp[j] = min(dp[j-1] + costs[j-1] + 1,
            dp[j-2] + costs[j-1] + 4,
            dp[j-3] + costs[j-1] + 9)
```

Base cases: `dp[0] = 0` (starting point is free); `dp[1]` has only `0 -> 1`; `dp[2]` can jump directly from `0` or pass through `1`; from `j >= 3` onward, all three transitions are available. The answer is `dp[n]`.

### What the Squared Penalty Changes

Without the squared term, jumping farther is "free"; here `(j - i)^2` charges a superlinear penalty for long jumps—three 1-step jumps cost `1 + 1 + 1 = 3` in jump penalty, whereas one 3-step jump costs `9`. Thus, the optimal strategy is neither "always jump as far as possible" nor "always climb one step at a time," but rather a trade-off between saving step fees and saving jump penalties. That is why DP is required and greedy fails (for instance, in the `n = 5` test case below, the optimal jump sequence is `1, 2, 2` rather than all `1`s or all `3`s).

### Walkthrough of Example 1 (n = 4, costs = [1,2,3,4])

- `dp[1] = 1 + 1 = 2`
- `dp[2] = min(2+1+2, 2+4) = 5` (passing through step 1 is better)
- `dp[3] = min(3+1+5, 3+4+2, 3+9) = 9` (the first two tie)
- `dp[4] = min(4+1+9, 4+4+5, 4+9+2) = 13` (passing through step 2 is optimal)

### Complexity Analysis

- Time Complexity: `O(n)`, one linear pass;
- Space Complexity: `O(n)` for the `dp` array (since only the last three states are needed, this can be rolled down to `O(1)`, though unnecessary for `n <= 10^5`);
- Integer Overflow Safety: total cost is bounded by `n * (10^4 + 9) ≈ 1.0 * 10^9 < INT_MAX`, safely fitting in a 32-bit `int`.

## Implementation

The C++ and Python implementations match line-by-line, differing only in syntax (`std::min` nesting vs. Python `min`). Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt3693-cpp" name="lt3693" checked>
  <input type="radio" id="lt3693-py" name="lt3693">
  <div class="lang-tab-nav">
    <label for="lt3693-cpp">C++</label>
    <label for="lt3693-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int climbStairs(int n, vector<int>& costs) {
        vector<int> dp(n + 1, 0);

        // Step 1: can only jump 1 step directly from 0
        dp[1] = costs[0] + 1;
        if (n == 1) {
            return dp[1];
        }

        // Step 2: jump 2 steps directly from 0, or via step 1
        dp[2] = min(costs[1] + 1 + dp[1], costs[1] + 4);
        if (n == 2) {
            return dp[2];
        }

        // From step 3 onward, all three transitions are available
        for (int i = 3; i <= n; i++) {
            dp[i] = min(costs[i - 1] + 1 + dp[i - 1],
                        min(costs[i - 1] + 4 + dp[i - 2], costs[i - 1] + 9 + dp[i - 3]));
        }

        return dp[n];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def climbStairs(self, n: int, costs: list[int]) -> int:
        dp = [0] * (n + 1)

        # Step 1: can only jump 1 step directly from 0
        dp[1] = costs[0] + 1
        if n == 1:
            return dp[1]

        # Step 2: jump 2 steps directly from 0, or via step 1
        dp[2] = min(costs[1] + 1 + dp[1], costs[1] + 4)
        if n == 2:
            return dp[2]

        # From step 3 onward, all three transitions are available
        for i in range(3, n + 1):
            dp[i] = min(costs[i - 1] + 1 + dp[i - 1], min(costs[i - 1] + 4 + dp[i - 2], costs[i - 1] + 9 + dp[i - 3]))

        return dp[n]
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **Index conversion is the #1 pitfall**: the problem describes fees in 1-based terms, whereas both this post and code use 0-based arrays—the fee for step `i` is `costs[i-1]`, so keep `-1` consistently throughout;
- `dp[1]` and `dp[2]` are initialized separately because for `j < 3`, not all three transitions exist (`j - 3` would be out of bounds); the unified loop starts at `j = 3`;
- The landing fee `costs[i-1]` is the same for all three jump lengths and could be factored outside `min` (`dp[i] = costs[i-1] + min(dp[i-1]+1, dp[i-2]+4, dp[i-3]+9)`), but keeping it inside each branch preserves readability by showing the full cost of each origin;
- Constraints guarantee `n >= 1`, so there is no empty-staircase `n = 0` case to handle.

## Test Cases

Covers the three official examples, two minimum-size cases (`n = 1`, `n = 2`), and a greedy counterexample (`n = 5`, where optimal jumps are `1, 2, 2` rather than a uniform jump size):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: optimal path 0 -> 1 -> 2 -> 4 ----
    assert solution.climbStairs(4, [1, 2, 3, 4]) == 13

    # ---- Official Example 2: optimal path 0 -> 2 -> 4, skipping expensive step 1 ----
    assert solution.climbStairs(4, [5, 1, 6, 2]) == 11

    # ---- Official Example 3: single jump 0 -> 3 paying squared penalty 9 ----
    assert solution.climbStairs(3, [9, 8, 3]) == 12

    # ---- Minimum size: single step, must jump 1 step ----
    assert solution.climbStairs(1, [7]) == 8

    # ---- Two steps: direct jump (9+4) is cheaper than stepping via 1 (8 + 9+1) ----
    assert solution.climbStairs(2, [7, 9]) == 13

    # ---- Mixed greedy trap: n=5 optimal is 1,2,2 (via 1, 3, 5); step-by-step is more expensive ----
    assert solution.climbStairs(5, [2, 3, 1, 4, 2]) == 14
```

On the C++ side, `TEST(Daily, 3693)` asserts the same 6 test cases and passes `./tests --gtest_filter='Daily.3693*'`. Before submission, a brute-force search enumerating all 1..3-step combinations was cross-checked on 300 random cases, matching the DP results on every case.

## Summary

- A linear DP with three transitions where `dp[j]` depends only on the preceding three states: `O(n)` time and `O(n)` space (rollable to `O(1)`);
- The `(j - i)^2` penalty makes long jumps superlinearly expensive, turning the optimum into a balance between step fees and jump penalties where greedy fails—a mixed-jump test case is a critical regression test;
- Step `j` corresponds to `costs[j-1]`; keeping step numbers and array indices distinct avoids off-by-one and out-of-bounds bugs.
