---
lang: en
author: SnailTowardThesun
title: "LeetCode No.122: Best Time to Buy and Sell Stock II"
categories: LeetCode
tags: [Medium, Array, Greedy]
---

> The current implementation uses a two-state DP ("holding / not holding"); an even simpler greedy perspective sums the profit of every upward price step.

## Problem

LeetCode 122. Best Time to Buy and Sell Stock II

Difficulty: **Medium**

You may buy and/or sell a stock each day, holding at most one share at any time, and you can buy and sell on the same day. Return the maximum profit.

### Examples

```
Input: [7,1,5,3,6,4]   Output: 7
Explanation: Buy at 1 and sell at 5 for 4, buy at 3 and sell at 6 for 3, total 7.

Input: [1,2,3,4,5]     Output: 4 (monotonically increasing: buy at 1, sell at 5)
Input: [7,6,4,3,1]     Output: 0
```

## Approach

### Two-State DP (Current Implementation)

- `dp[i][0]`: maximum profit at the end of day `i` without holding stock
- `dp[i][1]`: maximum profit at the end of day `i` while holding stock

Transitions:
- `dp[i][0] = max(dp[i-1][0], dp[i-1][1] + prices[i])`: stay in cash or sell today
- `dp[i][1] = max(dp[i-1][1], dp[i-1][0] - prices[i])`: keep holding or buy today

Return the non-holding state at the end (holding stock on the last day brings no benefit).

### Greedy Perspective

The total profit equals the sum of all positive day-to-day differences: `sum(max(0, prices[i] - prices[i-1]))`. Any multi-day upward trend yields the exact same profit as the sum of its daily increases, so collecting every "buy yesterday, sell today" gain achieves O(1) space.

### Complexity Analysis

- DP (current): Time O(n), Space O(n) (optimizable to O(1) with rolling variables).
- Greedy: Time O(n), Space O(1).

## Implementation

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        vector<vector<int>> dp(prices.size(), vector<int>(2, 0));
        dp[0][0] = 0;
        dp[0][1] = -prices[0];
        for (int i = 1; i < (int)prices.size(); i++) {
            dp[i][0] = max(dp[i - 1][0], dp[i - 1][1] + prices[i]);
            dp[i][1] = max(dp[i - 1][1], dp[i - 1][0] - prices[i]);
        }
        return dp[prices.size() - 1][0];
    }
};
```

Greedy reference implementation:

```cpp
class SolutionGreedy {
public:
    int maxProfit(vector<int>& prices) {
        int profit = 0;
        for (int i = 1; i < (int)prices.size(); i++) {
            profit += max(0, prices[i] - prices[i - 1]);
        }
        return profit;
    }
};
```

## Test Cases

```cpp
TEST(TOP150, No122_MaxProfitII) {
    Solution solution;
    vector<int> prices{7, 1, 5, 3, 6, 4};
    EXPECT_EQ(7, solution.maxProfit(prices));
}
```

## Summary

1. Two-state DP covers all daily choices of buying, selling, or staying in cash;
2. Because there is no limit on the number of transactions, greedily summing adjacent positive differences suffices;
3. This serves as the foundational model for stock-trading DP problems, where later problems add extra constraints on top of these states.

## Appendix: Top 150 C++ Implementation

Below is the current Top 150 source implementation, synced to `cplusplus/questions/122.cpp`.

{% raw %}
```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    int maxProfit(vector<int> &prices) {
        vector dp(prices.size(), vector<int>(2, 0));
        dp[0][0] = 0;
        dp[0][1] = -prices[0];
        for (auto i = 1; i < prices.size(); i++) {
            dp[i][0] = std::max(dp[i - 1][0], dp[i - 1][1] + prices[i]);
            dp[i][1] = std::max(dp[i - 1][1], dp[i - 1][0] - prices[i]);
        }
        return dp[prices.size() - 1][0];
    }
};

TEST(TOP150, No122_MaxProfitII) {
    Solution solution;
    std::vector<int> prices1{7, 1, 5, 3, 6, 4};
    std::vector<int> prices2{1, 2, 3, 4, 5};
    std::vector<int> prices3{7, 6, 4, 3, 1};

    EXPECT_EQ(solution.maxProfit(prices1), 7);
    EXPECT_EQ(solution.maxProfit(prices2), 4);
    EXPECT_EQ(solution.maxProfit(prices3), 0);
}
```
{% endraw %}

### Additional Notes

- This implementation stays aligned with the Top 150 source; if it differs from the earlier version above, treat this section as the current reference.
- Key comments from the source (if any) are preserved for checking variable meanings and edge-case handling.
