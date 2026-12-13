---
lang: en
author: SnailTowardThesun
title: "LeetCode No.121: Best Time to Buy and Sell Stock"
categories: LeetCode
tags: [Easy, Array, Dynamic Programming]
---

> Every day only needs two questions answered: what is the lowest historical price, and how much profit would selling today yield? A single linear scan naturally solves both.

## Problem

LeetCode 121. Best Time to Buy and Sell Stock

Difficulty: **Easy**

Given an array of prices, you can buy on one day and sell on a future day. Return the maximum profit you can achieve, or 0 if no profit is possible.

### Examples

```
Input: [7,1,5,3,6,4]   Output: 5 (buy at 1, sell at 6)
Input: [7,6,4,3,1]     Output: 0
```

## Approach

### Single Pass Maintaining the Minimum Price

- `preMin`: the minimum price seen before the current day.
- If today's price is higher than `preMin`: compute the profit from selling today and update the maximum profit.
- Otherwise: today's price is the new minimum, so update `preMin`.

Since selling must happen after buying, the minimum price is only taken from past prices.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int ret = 0;
        int preMin = prices[0];
        for (int i = 1; i < (int)prices.size(); i++) {
            if (prices[i] > preMin) {
                ret = max(ret, prices[i] - preMin);
            } else {
                preMin = prices[i];
            }
        }
        return ret;
    }
};
```

### Code Walkthrough

- Profit starts at 0, so a monotonically non-increasing price array naturally returns 0.

## Test Cases

```cpp
TEST(TOP150, No121_MaxProfit) {
    Solution solution;
    vector<int> prices{7, 1, 5, 3, 6, 4};
    EXPECT_EQ(5, solution.maxProfit(prices));
}
```

## Summary

1. Profit from selling today = today's price - historical minimum price;
2. Maintain both the minimum price and the maximum profit during the scan;
3. O(n) time and O(1) space.

## Addendum: Top 150 C++ Implementation

Below is the implementation from the current Top 150 source code, synced to `cplusplus/questions/121.cpp`.

{% raw %}
```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    int maxProfit(vector<int> &prices) {
        int ret = 0;
        int preMin = prices[0];
        for (auto i = 1;i < prices.size(); i++) {
            if (prices[i] > preMin) {
                ret = std::max(ret, prices[i] - preMin);
            } else {
                preMin = prices[i];
            }
        }

        return ret;
    }
};

TEST(TOP150, No121_MaxProfit) {
    Solution solution;
    std::vector<int> prices{7, 1, 5, 3, 6, 4};
    auto ret = solution.maxProfit(prices);

    EXPECT_EQ(ret, 5);
}
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from the earlier implementation above, treat this version as the current reference.
- Key comments from the source (if any) are preserved to clarify variable meanings and edge-case handling.
