---
lang: en
author: SnailTowardThesun
title: "LeetCode No.874: Walking Robot Simulation"
categories: LeetCode
tags: [Medium, Simulation, Math]
---

> Direction vectors paired with an obstacle hash set let us simulate movement step by step and stop immediately at obstacles—much cleaner than verbose `if-else` turning branches.

## Problem

LeetCode 874. Walking Robot Simulation

Difficulty: **Medium**

A robot on an infinite XY-plane starts at point `(0, 0)` facing north. The robot can receive a sequence of these three possible types of `commands`:
- `-2`: Turn left `90` degrees.
- `-1`: Turn right `90` degrees.
- `1 <= x <= 9`: Move forward `x` units, one unit at a time.

Some of the grid squares are `obstacles`. If the robot runs into an obstacle, it stays in its current location instead and moves on to the next command.

Return the **maximum Euclidean distance** that the robot ever gets from the origin **squared** (i.e., if the distance is `5`, return `25`) across all points it visits.

### Examples

```
Example 1:
Input: commands = [4, -1, 3], obstacles = []
Output: 25
Explanation: The robot moves 4 units north to (0, 4), turns right, and moves 3 units east to (3, 4). Maximum squared distance = 3² + 4² = 25.
```

## Approach

### Direction Array + Hash Set Simulation

1. Represent north, east, south, and west in a clockwise direction array so turning right simply increments the index.
2. Track the current direction with `dir_idx`: turning right adds `1`, and turning left adds `3` (equivalent to `-1` modulo 4, avoiding negative indices).
3. Store obstacles in an `unordered_set` by encoding 2D coordinates into string keys for fast lookup.
4. Simulate each command in order: turns update `dir_idx`, while moves step forward one unit at a time, checking whether the next cell is an obstacle before advancing and updating the maximum squared distance.

### Complexity Analysis

- **Time Complexity**: O(n × m), where n is the number of commands and m is the maximum steps per move command.
- **Space Complexity**: O(k), where k is the number of obstacles.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    int robotSim(vector<int>& commands, vector<vector<int>>& obstacles) {
        int max_distance = 0;

        // Direction vectors: North, East, South, West (clockwise)
        vector<pair<int, int>> directions = {{0, 1}, {1, 0}, {0, -1}, {-1, 0}};
        int dir_idx = 0;  // Initial direction: North

        unordered_set<string> obstacle_set;
        for (auto& obs : obstacles) {
            obstacle_set.insert(to_string(obs[0]) + "," + to_string(obs[1]));
        }

        int x = 0, y = 0;
        for (int cmd : commands) {
            if (cmd == -1) {
                dir_idx = (dir_idx + 1) % 4;  // Turn right
            } else if (cmd == -2) {
                dir_idx = (dir_idx + 3) % 4;  // Turn left
            } else {
                auto& dir = directions[dir_idx];
                for (int i = 0; i < cmd; i++) {
                    int new_x = x + dir.first;
                    int new_y = y + dir.second;
                    string key = to_string(new_x) + "," + to_string(new_y);
                    if (obstacle_set.find(key) == obstacle_set.end()) {
                        x = new_x;
                        y = new_y;
                        max_distance = max(max_distance, x * x + y * y);
                    } else {
                        break;  // Hit an obstacle, stop
                    }
                }
            }
        }
        return max_distance;
    }
};
```
{% endraw %}

### Code Walkthrough

- Arranging the direction array clockwise makes turning right `+1` and turning left `+3` (equivalent to `-1`).
- Obstacles are encoded as string keys in `unordered_set` for O(1) lookup.
- Update `max_distance` after every step, because the problem asks for the maximum along the entire path rather than at the final position.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 874) {
    vector<int> commands1 = {4, -1, 3};
    vector<vector<int>> obstacles1 = {};
    Solution s1;
    EXPECT_EQ(s1.robotSim(commands1, obstacles1), 25);

    vector<int> commands2 = {6, -1, -1, 6};
    vector<vector<int>> obstacles2 = {{0, 0}};
    Solution s2;
    EXPECT_EQ(s2.robotSim(commands2, obstacles2), 36);
}
```
{% endraw %}

## Summary

This is a classic **direction simulation** problem. Key takeaways:

1. Order the direction array clockwise `{North, East, South, West}`, using `+1` for right turns and `+3` for left turns;
2. Store obstacles in a hash set for O(1) collision checks;
3. Move one step at a time, stop on obstacles, and continuously update the maximum squared distance.
