---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2751: Robot Collisions"
categories: LeetCode
tags: [Hard, Stack, Simulation]
---

> Only right-moving robots are pushed onto the stack, while left-moving robots trigger collisions. After sorting by position, simulating with a stack follows the exact same pattern as Asteroid Collision.

## Problem

LeetCode 2751. Robot Collisions

Difficulty: **Hard**

There are `n` robots on a line, each with a position `positions[i]`, health `healths[i]`, and direction `directions[i]` (`'L'` or `'R'`). All robots move simultaneously at the same speed, and collisions happen when two robots meet:
- The robot with lower health is removed, and the one with higher health has its health decreased by 1 and continues in its original direction.
- If both robots have the same health, both are removed.

Return an array containing the health of the remaining robots in the order they were given in the input.

### Examples

```
Example 1:
Input: positions = [3,5,2,6], healths = [10,10,15,12], directions = "RLRL"
Output: [14]
Explanation: The robot at position 2 ('R') collides with the robot at position 6 ('L'). Since 12 < 15, the robot at position 6 is removed and the health of the robot at position 2 becomes 14.
```

## Approach

### Stack-Based Collision Simulation

1. Create an index array `idx` and sort it by `positions` to obtain the left-to-right order of robots.
2. Maintain a stack storing **right-moving** robots.
3. Traverse the sorted robots:
   - Direction `'R'`: push directly onto the stack.
   - Direction `'L'`: collide with `'R'` robots at the top of the stack in a loop until the stack is empty or the current robot is destroyed:
     - Top robot health > current: current robot is destroyed (`health = 0`), top robot health decreases by 1.
     - Top robot health < current: pop and destroy the top robot, current robot health decreases by 1, and continue colliding.
     - Equal health: both robots are destroyed.
4. Collect all values with `health > 0` by iterating through `healths` in the original order.

### Complexity Analysis

- **Time Complexity**: O(n log n), dominated by sorting.
- **Space Complexity**: O(n) for the index array and stack.

## Implementation

```cpp
class Solution {
public:
    vector<int> survivedRobotsHealths(vector<int>& positions, vector<int>& healths, string directions) {
        int n = positions.size();
        vector<int> idx(n);
        iota(idx.begin(), idx.end(), 0);
        sort(idx.begin(), idx.end(), [&](int a, int b) {
            return positions[a] < positions[b];
        });

        vector<int> stk;
        for (int i : idx) {
            if (directions[i] == 'R') {
                stk.push_back(i);
                continue;
            }
            // Moving left: collide with right-moving robots on the stack
            while (!stk.empty() && healths[i] > 0) {
                int j = stk.back();
                if (healths[j] > healths[i]) {
                    healths[i] = 0;
                    healths[j]--;
                } else if (healths[j] < healths[i]) {
                    stk.pop_back();
                    healths[j] = 0;
                    healths[i]--;
                } else {
                    healths[i] = 0;
                    healths[j] = 0;
                    stk.pop_back();
                    break;
                }
            }
        }

        vector<int> ans;
        for (int h : healths) {
            if (h > 0) ans.push_back(h);
        }
        return ans;
    }
};
```

### Code Walkthrough

- `iota` generates `[0, 1, ..., n - 1]`, sorting indices rather than the input arrays so the original order is preserved.
- Only `'R'` robots are pushed onto the stack and `'L'` robots trigger collisions, matching the Asteroid Collision pattern.
- Iterating over the original `healths` array to collect survivors naturally preserves the input order.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2751) {
    Solution s;
    vector<int> positions{3, 5, 2, 6};
    vector<int> healths{10, 10, 15, 12};
    string directions{"RLRL"};
    auto ret = s.survivedRobotsHealths(positions, healths, directions);
    EXPECT_EQ(vector<int>{14}, ret);
}
```
{% endraw %}

## Summary

This problem is a variant of Asteroid Collision with three key techniques:

1. Sort by position using an index array to preserve the original input order;
2. Store only right-moving robots on the stack, letting left-moving robots trigger collisions;
3. Handle the three collision outcomes (greater / less / equal) in a loop until one or both sides are eliminated.
