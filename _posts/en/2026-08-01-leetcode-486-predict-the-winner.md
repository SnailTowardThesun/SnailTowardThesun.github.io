---
lang: en
author: SnailTowardThesun
title: "LeetCode No.486: Predict the Winner"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming]
---

> Zero-sum games and the minimax principle from game theory are widely used in board-game AI and adversarial decision-making—assuming the opponent always plays optimally to maximize your own guaranteed return.

## Problem

LeetCode 486. Predict the Winner

Difficulty: **Medium**

You are given an integer array `nums`. Player 1 and Player 2 take turns playing a game based on the numbers in the array, where on each turn a player can only take one number from either end (left or right) of the array.

Player 1 goes first, and both players play optimally. Once all numbers are taken, the player with the higher score wins; if the scores are equal, Player 1 is declared the winner. Return `true` if Player 1 can win, or `false` otherwise.

### Examples

```
Example 1:
Input: nums = [1, 5, 2]
Output: false
Explanation: Player 1 goes first.
  - If Player 1 takes 1, [5, 2] remains; Player 2 takes 5, Player 1 takes 2, score 3 < 7.
  - If Player 1 takes 2, [1, 5] remains; Player 2 takes 5, Player 1 takes 1, score 3 < 7.
Player 1 loses in all cases.

Example 2:
Input: nums = [1, 5, 233, 7]
Output: true
Explanation: Player 1 first takes 1, leaving [5, 233, 7]. Whether Player 2 takes 5 or 7,
             Player 1 can always take 233, ending with score 234 vs. Player 2's 12. Player 1 wins.
```

## Approach

This is a classic game-theory DP problem that can be solved with memoized recursion (following the Minimax principle).

### Core Idea

Define `dfs(l, r)` as the maximum **score difference** (`current player's score − opponent's score`) that the **current player** can achieve on the subarray `nums[l..r]`.

1. **Base Case**: When `l == r`, only one number remains. The current player takes it, giving a score difference of `nums[l]`.
2. **Transition**: The current player has two choices:
   - Take the left end `nums[l]`: The opponent then becomes the first player on `[l+1, r]` and achieves a score difference of `dfs(l+1, r)`, so the current player's net difference is `nums[l] - dfs(l+1, r)`.
   - Take the right end `nums[r]`: Similarly, the net difference is `nums[r] - dfs(l, r-1)`.
   - Take the maximum of the two:
     `dfs(l, r) = max(nums[l] - dfs(l+1, r), nums[r] - dfs(l, r-1))`.
3. Player 1, moving first overall, wins if and only if `dfs(0, n-1) >= 0`.

### Key Point: Minus Sign, Not Plus

> The recurrence must use a **minus sign** because the opponent acts as the "first player" in the subproblem, meaning their relative advantage must be subtracted from the current player's gain. Mistakenly using a plus sign would add the opponent's advantage to your own score.

Let's verify with `nums = [1, 5, 2]`:

```
dfs(1, 2) = max(5 - dfs(2,2), 2 - dfs(1,1)) = max(5-2, 2-5) = max(3, -3) = 3
dfs(0, 1) = max(1 - dfs(1,1), 5 - dfs(0,0)) = max(1-5, 5-1) = max(-4, 4) = 4
dfs(0, 2) = max(1 - dfs(1,2), 2 - dfs(0,1)) = max(1-3, 2-4) = max(-2, -2) = -2
-2 >= 0 is false, so Player 1 loses ✓
```

### Complexity Analysis

- **Time Complexity**: `O(n²)`, with `n(n+1)/2` subproblems and `O(1)` transition per subproblem.
- **Space Complexity**: `O(n²)` for the `n × n` memoization table.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    int dfs(vector<int>& nums, int l, int r, vector<vector<int>>& memory) {
        auto& ret = memory[l][r];

        if (ret != -1) {
            return ret;
        }

        if (l == r) {
            ret = nums[l];
            return ret;
        }
        ret = max(nums[l] - dfs(nums, l + 1, r, memory), nums[r] - dfs(nums, l, r - 1, memory));
        return ret;
    }

    bool predictTheWinner(vector<int>& nums) {
        int n = nums.size();
        vector<vector<int>> memory(n, vector<int>(n, -1));

        return dfs(nums, 0, n - 1, memory) >= 0;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **`dfs` function**: Returns the maximum score difference the current player can achieve over `[l, r]`.
   - Returns immediately if already memoized.
   - Base case for a single element returns `nums[l]`.
   - Otherwise takes the max of picking left or right, subtracting the opponent's optimal score difference.
2. **`predictTheWinner` function**: Initializes an `n × n` memoization table with `-1` and returns `dfs(0, n-1) >= 0`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 486) {
    Solution s;

    // Basic cases
    auto nums1 = vector<int>{1, 5, 2};
    EXPECT_FALSE(s.predictTheWinner(nums1));
    auto nums2 = vector<int>{1, 5, 233, 7};
    EXPECT_TRUE(s.predictTheWinner(nums2));

    // Edge cases
    auto nums3 = vector<int>{0};
    EXPECT_TRUE(s.predictTheWinner(nums3));  // Single element
    auto nums4 = vector<int>{1, 1};
    EXPECT_TRUE(s.predictTheWinner(nums4));  // Tie, Player 1 wins
    auto nums5 = vector<int>{1, 2};
    EXPECT_TRUE(s.predictTheWinner(nums5));  // Two elements, Player 1 takes the larger value 2
    auto nums6 = vector<int>{2, 1};
    EXPECT_TRUE(s.predictTheWinner(nums6));  // Player 1 takes the larger value 2
}
```
{% endraw %}

## Summary

This problem is a quintessential introduction to game-theory DP. The challenge lies not in the code itself, but in formulating the state—converting "both players' scores" into "score difference from the current player's perspective" so a two-player game compresses into a single recurrence. A common pitfall is writing `nums[l] + dfs(...)` instead of `nums[l] - dfs(...)`, forgetting that in a zero-sum game the opponent's gain is your loss. Once you master this relative-score formulation, similar Stone Game problems become much easier to tackle.
