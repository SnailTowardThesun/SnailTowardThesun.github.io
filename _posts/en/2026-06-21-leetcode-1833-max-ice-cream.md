---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1833: Maximum Ice Cream Bars"
categories: LeetCode
tags: [Array, Sorting, Greedy]
---

> A greedy algorithm makes the locally optimal choice at each step with the goal of achieving a globally optimal solution.

## Problem

**Difficulty: Medium**

It is a sweltering summer day, and a boy wants to buy some ice cream bars. At the store, there are `n` ice cream bars. You are given an array `costs` of length `n`, where `costs[i]` is the price of the `i`-th ice cream bar in coins. The boy initially has `coins` coins to spend, and he wants to buy as many ice cream bars as possible.

Given the integer array `costs` and an integer `coins`, return the maximum number of ice cream bars the boy can buy with `coins` coins. Note: The boy can buy the ice cream bars in any order.

### Examples

**Example 1:**
```
Input: costs = [1,3,2,4,1], coins = 7
Output: 4
Explanation: The boy can buy ice cream bars at indices 0, 1, 2, and 4 for a total price of 1 + 3 + 2 + 1 = 7.
```

**Example 2:**
```
Input: costs = [10,6,8,7,7,8], coins = 5
Output: 0
Explanation: The boy cannot afford any of the ice cream bars.
```

**Example 3:**
```
Input: costs = [1,6,3,1,2,5], coins = 20
Output: 6
Explanation: The boy can buy all the ice cream bars for a total price of 1 + 6 + 3 + 1 + 2 + 5 = 18.
```

## Approach

This is a classic greedy problem. To buy as many ice cream bars as possible, the most straightforward strategy is to always buy the cheapest ones first.

### Algorithm Steps

1. **Sort**: Sort the `costs` array in ascending order
2. **Accumulate & Count**: Add up the prices sequentially until the running total exceeds `coins`
3. **Return Result**: Return the count of ice cream bars accumulated so far

### Complexity Analysis

- **Time Complexity**: O(n log n), dominated by sorting
- **Space Complexity**: O(log n), stack space used by sorting

## Implementation

```cpp
#include <vector>
#include <algorithm>

using namespace std;

class Solution {
public:
    int maxIceCream(vector<int>& costs, int coins) {
        sort(costs.begin(), costs.end());
        int count = 0;
        int total = 0;
        for (int cost : costs) {
            total += cost;
            if (total > coins) {
                return count;
            }
            count++;
        }
        return costs.size();
    }
};
```

## Further Thoughts

While greedy algorithms are simple and intuitive, it is important to verify that the problem exhibits both the greedy choice property and optimal substructure:

- **Greedy Choice Property**: Choosing the locally optimal option (the cheapest ice cream bar) at each step leads to the globally optimal result
- **Optimal Substructure**: An optimal solution to the problem contains optimal solutions to its subproblems

Here, buying the cheapest bar never restricts future choices adversely—regardless of order among cheaper bars, maximizing count always favors lower costs. That makes it a textbook scenario for a greedy approach.
