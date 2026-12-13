---
lang: en
author: SnailTowardThesun
title: "LeetCode No.657: Robot Return to Origin"
categories: LeetCode
tags: [Easy, String, Simulation]
---

> Vertical moves cancel out and horizontal moves cancel out—as long as `U` equals `D` and `L` equals `R`, the robot returns to the origin.

## Problem

LeetCode 657. Robot Return to Origin

Difficulty: **Easy**

There is a robot starting at the position `(0, 0)`, the origin, on a 2D plane. Given a sequence of its moves `moves`, where `U`, `D`, `L`, and `R` represent moving up, down, left, and right respectively, determine whether the robot returns to the origin after completing all its moves.

### Examples

```
Example 1:
Input: "UD"
Output: true
Explanation: Move up once and then down once, returning to the origin.

Example 2:
Input: "LL"
Output: false
Explanation: Move left twice, ending at (-2, 0).
```

## Approach

### Counting

Simply count the occurrences of the four move directions:
- `up == down`: vertical moves cancel out
- `left == right`: horizontal moves cancel out

If both hold, the robot returns to the origin.

### Complexity Analysis

- **Time Complexity**: O(n), single pass.
- **Space Complexity**: O(1), using only 4 counters.

## Implementation

```cpp
class Solution {
   public:
    bool judgeCircle(string moves) {
        int up = 0, down = 0, left = 0, right = 0;

        for (char move : moves) {
            if (move == 'U') up++;
            else if (move == 'D') down++;
            else if (move == 'L') left++;
            else if (move == 'R') right++;
        }

        return up == down && left == right;
    }
};
```

## Test Cases

```cpp
TEST(Daily, 657) {
    Solution s;
    EXPECT_TRUE(s.judgeCircle("UD"));
    EXPECT_TRUE(s.judgeCircle("LR"));
    EXPECT_FALSE(s.judgeCircle("LL"));
    EXPECT_TRUE(s.judgeCircle("UDLR"));
    EXPECT_TRUE(s.judgeCircle(""));
}
```

## Summary

This problem only requires checking whether opposite directions occur the same number of times, making it a straightforward counting check.
