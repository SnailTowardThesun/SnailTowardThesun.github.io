---
lang: en
author: SnailTowardThesun
title: "LeetCode No.877: Stone Game"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming]
---

> Stone Game is a classic game theory problem where the first player always wins: with an even number of piles and an odd total sum, an odd-even index grouping strategy guarantees victory without simulating the game.

## Problem

LeetCode 877. Stone Game

Difficulty: **Medium**

Alex and Lee play a game with piles of stones. There are an even number of piles arranged in a row, and each pile has a positive integer number of stones. They take turns, with Alex starting first. On each turn, a player takes the entire pile of stones from either the beginning or the end of the row. The game ends when no piles remain, and the player with the most stones wins. Return `true` if Alex wins the game.

It is guaranteed that `piles.length` is even and `sum(piles)` is odd.

### Examples

```
Input: piles = [5, 3, 4, 5]
Output: true
Explanation: Alex goes first.
  - Alex takes 5 from the left, leaving [3, 4, 5]; Lee takes 5, leaving [3, 4];
    Alex takes 4, leaving [3]; Lee takes 3. Alex has 9 stones, Lee has 8, so Alex wins.
  - No matter how Alex plays, Alex can always guarantee a win.
```

## Approach

Although this problem looks like it calls for game-theory DP, two special constraints let us determine the answer immediately: **the number of piles is even** and **the total sum is odd**. Together, they prove that the first player (Alex) can always win, so returning `true` directly solves the problem in `O(1)` time.

### Core Idea: Odd-Even Grouping Strategy

Let `n` (even) be the number of piles. Partition the piles by index parity into two groups:

- **Group A**: Even indices `piles[0], piles[2], ..., piles[n-2]`
- **Group B**: Odd indices `piles[1], piles[3], ..., piles[n-1]`

**Key Observation**: The first player can **force** taking every pile in whichever group they choose.

1. **If Alex wants Group A**: Alex first takes `piles[0]` (even index). Both remaining ends, `piles[1]` and `piles[n-1]`, have odd indices (belonging to Group B), so Lee is forced to take from Group B. Lee's move then exposes an even index again, allowing Alex to keep taking from Group A. Alternating like this, Alex collects all of Group A.
2. **If Alex wants Group B**: Alex first takes `piles[n-1]` (since `n` is even, `n-1` is odd, belonging to Group B). Both remaining ends, `piles[0]` and `piles[n-2]`, have even indices (Group A), forcing Lee to pick from Group A while Alex continues taking Group B. Alex collects all of Group B.

### Why the Two Groups Cannot Be Equal

Since `sum(piles)` is odd, `sum(A) + sum(B)` is odd, which means `sum(A) ≠ sum(B)` (if they were equal, their sum would be even—a contradiction). Alex simply compares the two group sums and takes the larger one to guarantee a win.

For `piles = [5, 3, 4, 5]`:

```
Group A (even indices): piles[0] + piles[2] = 5 + 4 = 9
Group B (odd indices):  piles[1] + piles[3] = 3 + 5 = 8
sum = 17 (odd), 9 != 8
Alex chooses Group A (larger), starts by taking piles[0] = 5, ends up with 9 stones, and wins.
```

### Complexity Analysis

- **Time Complexity**: `O(1)`, returning directly.
- **Space Complexity**: `O(1)`.

### Relationship to LeetCode 486 (Predict the Winner)

LeetCode 486 is the generalized version of this problem: the number of piles can be odd or even, and there is no constraint on the total sum, requiring `O(n²)` minimax memoization. In 877, the special constraints collapse the solution via math to `O(1)`. If either constraint is removed, this shortcut no longer holds.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    bool stoneGame(vector<int>& piles) { return true; }
};
```
{% endraw %}

### Code Walkthrough

- Using the constraints "even number of piles + odd total sum", we can prove the first player always wins without simulating the game and simply return `true`.
- Core proof: The first player can capture every pile in either the even-index or odd-index group, and the odd total guarantees the two group sums differ, so picking the larger group ensures victory.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 877) {
    Solution s;

    // Basic case
    auto piles1 = vector<int>{5, 3, 4, 5};
    EXPECT_TRUE(s.stoneGame(piles1));

    // Edge cases
    auto piles2 = vector<int>{3, 7};  // Two piles, Alex takes the larger value 7
    EXPECT_TRUE(s.stoneGame(piles2));
    auto piles3 = vector<int>{7, 3};  // Two piles, Alex takes the larger value 7
    EXPECT_TRUE(s.stoneGame(piles3));
    auto piles4 = vector<int>{1, 2, 3, 4};  // Four piles, first player always wins
    EXPECT_TRUE(s.stoneGame(piles4));
    auto piles5 = vector<int>{4, 3, 2, 1};  // Four piles, first player always wins
    EXPECT_TRUE(s.stoneGame(piles5));
}
```
{% endraw %}

## Summary

The elegance of this problem lies in how its constraints hide a mathematical "first player always wins" conclusion behind what initially looks like a game-theory DP problem. The key leap is shifting from simulating every turn to analyzing a winning strategy: grouping piles by index parity lets the first player claim an entire group, while the odd total guarantees the two groups cannot tie. This "read constraints → construct strategy → prove victory" mindset yields the optimal solution for many game problems—though once constraints are relaxed (as in Problem 486), general minimax DP becomes necessary.
