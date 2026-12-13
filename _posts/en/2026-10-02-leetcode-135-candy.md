---
lang: en
author: SnailTowardThesun
title: "LeetCode No.135: Candy"
categories: LeetCode
tags: [Hard, Array, Greedy]
---

> A left-to-right pass ensures "more candies than a lower-rated left neighbor," and a right-to-left pass ensures "more candies than a lower-rated right neighbor"; taking the maximum of both satisfies both constraints simultaneously.

## Problem

LeetCode 135. Candy

Difficulty: **Hard**

There are `n` children standing in a line, each assigned a rating value in `ratings`. Every child must receive at least 1 candy, and children with a higher rating than an adjacent neighbor must get more candies than that neighbor. Find the minimum total number of candies you need to distribute.

### Examples

```
Input: ratings = [1,0,2]
Output: 5 (candies: 2, 1, 2)

Input: ratings = [1,2,2]
Output: 4 (candies: 1, 2, 1; equal ratings do not require extra candies)
```

## Approach

### Two-Pass Traversal

1. Initialize all `candies` to `1`.
2. Left to right: if `ratings[i] > ratings[i-1]`, set `candies[i] = candies[i-1] + 1`.
3. Right to left: if `ratings[i] > ratings[i+1]`, set `candies[i] = max(candies[i], candies[i+1] + 1)`, while accumulating the total sum.

Taking `max` during the right-to-left pass instead of overwriting directly preserves any larger values already established by the left-to-right pass.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(n); can be optimized to O(1) by counting ascending and descending slope lengths.

## Implementation

```cpp
class Solution {
public:
    int candy(vector<int>& ratings) {
        int n = ratings.size();
        vector<int> candies(n, 1);

        for (int i = 1; i < n; i++) {
            if (ratings[i] > ratings[i - 1]) {
                candies[i] = candies[i - 1] + 1;
            }
        }

        int ret = candies[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            if (ratings[i] > ratings[i + 1]) {
                candies[i] = max(candies[i], candies[i + 1] + 1);
            }
            ret += candies[i];
        }
        return ret;
    }
};
```

### Code Walkthrough

- During the right-to-left pass, a strictly decreasing sequence forms a `k, k-1, ..., 1` candy distribution, guaranteeing the minimum count.

## Test Cases

```cpp
TEST(TOP150, No135_Candy) {
    Solution solution;
    vector<int> ratings1{1, 0, 2};
    EXPECT_EQ(5, solution.candy(ratings1));
    vector<int> ratings4{4, 3, 2, 1};
    EXPECT_EQ(10, solution.candy(ratings4));
}
```

## Summary

1. Handle left and right neighbor constraints separately in two linear passes;
2. Merge both constraints by taking the maximum on the right-to-left pass;
3. Equal adjacent ratings do not trigger an increment—an easy detail to overlook.
