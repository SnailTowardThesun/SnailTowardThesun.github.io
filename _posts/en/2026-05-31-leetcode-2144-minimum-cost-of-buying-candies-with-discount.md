---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2144: Minimum Cost of Buying Candies With Discount"
categories: LeetCode
tags: [Easy, Array, Sorting, Greedy]
---

> Candy store promotional strategies are very common in retail, and understanding how this "buy two, get one free" deal works helps optimize shopping choices.

## Problem

LeetCode 2144. Minimum Cost of Buying Candies With Discount

Difficulty: **Easy**

Given an integer array `cost`, where `cost[i]` is the cost of the `i`-th candy.

For every two candies bought, the shop gives a third candy for free, provided that the free candy's cost is less than or equal to the minimum cost of the two candies bought.

Return the minimum cost of buying all the candies.

### Examples

```
Example 1:
Input: cost = [6,5,7,9,2,2]
Output: 23
Explanation:
Buy the candies with cost 9 and 7, and get the candy with cost 6 for free;
Buy the candies with cost 5 and 2, and get the candy with cost 2 for free;
Total cost is 9 + 7 + 5 + 2 = 23.

Example 2:
Input: cost = [1,2,3]
Output: 5
Explanation:
Buy the candies with cost 3 and 2, and get the candy with cost 1 for free.
Total cost is 3 + 2 = 5.

Example 3:
Input: cost = [1]
Output: 1
```

## Approach

The key to this problem is maximizing the total value of the candies we get for free.

### Core Idea

1. **Greedy Strategy**: To minimize the total cost, we want the free candies to be as expensive as possible.

2. **Sorting and Grouping**:
   - Sort the candy prices in ascending order.
   - Starting from the most expensive candies, group every three candies together.
   - Pay for the two most expensive ones in each group and take the third (cheapest) one for free.

3. **Mathematical Formulation**:
   - After sorting, let the candy costs be `a1 ≤ a2 ≤ a3 ≤ ... ≤ an`.
   - Group from the right in threes; in each group, we only pay for the largest two elements.

### Step-by-Step Walkthrough

Taking Example 1 with `cost = [6,5,7,9,2,2]`:

```
Step 1: Sort
cost = [2, 2, 5, 6, 7, 9]

Step 2: Subtract every third element from the back
Start at index n - 3 = 3:
  - ret = 2 + 2 + 5 + 6 + 7 + 9 = 31
  - i = 3: ret -= cost[3] = 31 - 6 = 25
  - i = 0: ret -= cost[0] = 25 - 2 = 23

Final result: 23
```

Verification by grouping every three elements from the back:
- Indices 5, 4, 3 → pay `9 + 7`, free `6`
- Indices 2, 1, 0 → pay `5 + 2`, free `2`
- Total cost = `9 + 7 + 5 + 2 = 23` ✓

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int minimumCost(vector<int>& cost) {
        int ret = 0;
        for (auto i : cost) {
            ret += i;
        }

        if (cost.size() <= 2) {
            return ret;
        }

        std::sort(cost.begin(), cost.end());
        for (int i = cost.size() - 3; i >= 0; i-=3) {
            ret -= cost[i];
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Compute total sum**: First sum up the costs of all candies.
2. **Edge case check**: If there are at most 2 candies, no discount applies, so return the total sum directly.
3. **Sort**: Sort the candy costs in ascending order.
4. **Subtract free candies**: Walk backward from `cost.size() - 3` in steps of 3, subtracting each free candy's cost.

### Complexity Analysis

- **Time Complexity**: O(n log n), due to sorting.
- **Space Complexity**: O(1), ignoring the auxiliary stack space used by `std::sort`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2144) {
    Solution s;

    // Test case 1: basic example
    auto cost1 = vector<int>{6, 5, 7, 9, 2, 2};
    EXPECT_EQ(23, s.minimumCost(cost1));

    // Test case 2: three candies
    auto cost2 = vector<int>{1, 2, 3};
    EXPECT_EQ(5, s.minimumCost(cost2));

    // Test case 3: one candy
    auto cost3 = vector<int>{1};
    EXPECT_EQ(1, s.minimumCost(cost3));

    // Test case 4: two candies
    auto cost4 = vector<int>{5, 10};
    EXPECT_EQ(15, s.minimumCost(cost4));
}
```
{% endraw %}

## Summary

The crux of this problem is understanding the "buy two, get one free" promotion: sorting the candy prices in ascending order and grouping them in threes from the most expensive end lets us pay for the two costlier candies in each group and claim the third for free. This ensures we maximize the savings from the free candies.
