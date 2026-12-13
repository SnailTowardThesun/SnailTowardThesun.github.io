---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3661: Maximum Walls Destroyed by Robots"
categories: LeetCode
tags: [Hard, Array, Sorting, Greedy]
---

> Each robot fires a bullet either left or right, and bullets are blocked by neighboring robots. After sorting by position, each direction's range is clamped by adjacent robots, and binary search counts the walls in range.

## Problem

LeetCode 3661. Maximum Walls Destroyed by Robots

Difficulty: **Hard**

Robots and walls are placed along an endless straight line. You are given arrays `robots`, `distance`, and `walls`:
- `robots[i]`: position of the i-th robot
- `distance[i]`: firing range of the i-th robot
- `walls[j]`: position of the j-th wall

Each robot has one bullet that can be fired either left or right up to distance `distance[i]`. The bullet destroys every wall along its path, but stops immediately if it hits another robot before reaching further walls. Return the maximum number of walls that can be destroyed.

### Examples

```
Input: robots = [10, 2], distance = [5, 1], walls = [5, 2, 7]
Output: 3
```

## Approach

### Sorting + Neighbor Clamping + Greedy Selection

1. Sort robots by position, and sort and deduplicate `walls`.
2. For each robot `i`:
   - Leftward range start: `max(robots[i] - distance[i], robots[i-1] + 1)` (blocked by the left neighbor)
   - Rightward range end: `min(robots[i] + distance[i], robots[i+1] - 1)` (blocked by the right neighbor)
3. Use binary search to collect the walls within both the left and right ranges.
4. Greedy choice: for each robot, pick the direction that destroys more **undestroyed** walls, mark those walls as destroyed, and accumulate the total.

### Complexity Analysis

- **Time Complexity**: O(n log n + n × k), for sorting plus binary search and traversal per robot.
- **Space Complexity**: O(n + w), to store robot info and wall destruction states.

## Implementation

```cpp
struct Item {
    int position;
    int distance;
};

class Solution {
   public:
    int maxWalls(vector<int>& robots, vector<int>& distance, vector<int>& walls) {
        int n = robots.size();
        vector<Item> container_robots;
        for (int i = 0; i < n; ++i) {
            container_robots.push_back({robots[i], distance[i]});
        }
        sort(container_robots.begin(), container_robots.end(),
             [](const Item& a, const Item& b) { return a.position < b.position; });

        sort(walls.begin(), walls.end());
        walls.erase(unique(walls.begin(), walls.end()), walls.end());

        unordered_map<int, bool> destroyed;
        for (int wall : walls) destroyed[wall] = false;

        vector<vector<int>> left_walls(n), right_walls(n);
        for (int i = 0; i < n; ++i) {
            int pos = container_robots[i].position;
            int dist = container_robots[i].distance;

            int left_start = pos - dist;
            if (i > 0) left_start = max(left_start, container_robots[i - 1].position + 1);

            int right_end = pos + dist;
            if (i < n - 1) right_end = min(right_end, container_robots[i + 1].position - 1);

            if (left_start <= pos) {
                auto l = lower_bound(walls.begin(), walls.end(), left_start);
                auto r = upper_bound(walls.begin(), walls.end(), pos);
                for (auto it = l; it != r; ++it) left_walls[i].push_back(*it);
            }
            if (pos <= right_end) {
                auto l = lower_bound(walls.begin(), walls.end(), pos);
                auto r = upper_bound(walls.begin(), walls.end(), right_end);
                for (auto it = l; it != r; ++it) right_walls[i].push_back(*it);
            }
        }

        int total = 0;
        for (int i = 0; i < n; ++i) {
            int left_count = 0, right_count = 0;
            for (int w : left_walls[i]) if (!destroyed[w]) left_count++;
            for (int w : right_walls[i]) if (!destroyed[w]) right_count++;

            auto& chosen = (left_count > right_count) ? left_walls[i] : right_walls[i];
            for (int w : chosen) {
                if (!destroyed[w]) { destroyed[w] = true; total++; }
            }
        }
        return total;
    }
};
```

### Code Walkthrough

- Adjacent robot positions determine the clamping bounds: `robots[i-1] + 1` and `robots[i+1] - 1`.
- `lower_bound`/`upper_bound` quickly locate the walls within range on the sorted `walls` array.
- Greedily picking the direction that destroys more remaining walls maximizes the cumulative count.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3661) {
    Solution s;
    vector<int> robots{10, 2};
    vector<int> distance{5, 1};
    vector<int> walls{5, 2, 7};
    EXPECT_EQ(3, s.maxWalls(robots, distance, walls));
}
```
{% endraw %}

## Summary

The key to this problem is **clamping firing ranges at neighboring robots**:

1. After sorting, each robot's left and right ranges are bounded by adjacent robots;
2. Binary search finds all walls within each range;
3. Greedily choose the direction destroying more walls and mark them destroyed to avoid double counting.
