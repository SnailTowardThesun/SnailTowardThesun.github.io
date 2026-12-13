---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1391: Check if There is a Valid Path in a Grid"
categories: LeetCode
tags: [Medium, Graph, Union Find]
---

> Grid pathfinding is a classic graph problem; checking connectivity typically relies on BFS or Union Find.

## Problem

LeetCode 1391. Check if There is a Valid Path in a Grid

Difficulty: **Medium**

You are given an `m x n` grid `grid`, where each cell represents a street type (an integer from 1 to 6):

| Street Type | Connected Directions |
|-------------|----------------------|
| 1 | Connects left and right (`← →`) |
| 2 | Connects upper and lower (`↑ ↓`) |
| 3 | Connects left and lower (`← ↓`) |
| 4 | Connects right and lower (`→ ↓`) |
| 5 | Connects left and upper (`← ↑`) |
| 6 | Connects right and upper (`→ ↑`) |

Return `true` if there is a valid path from the top-left cell `(0, 0)` to the bottom-right cell `(m - 1, n - 1)`, or `false` otherwise.

**Valid path**: Adjacent street cells along the path must connect mutually—if you can step from the current cell into the next cell, the next cell must also connect back to the current cell.

### Examples

```
Example 1:
Input: grid = [[2,4,3],[2,1,3]]
Output: true
Explanation: There is a valid path from (0,0) to (1,2).
```

```
Example 2:
Input: grid = [[1,2,1],[1,2,1]]
Output: false
Explanation: There is no valid path from (0,0) to (1,2).
```

```
Example 3:
Input: grid = [[1,1,2]]
Output: false
Explanation: Cannot reach the bottom-right cell.
```

## Approach

This is a classic **grid graph traversal** problem that can be solved with DFS (Depth-First Search).

### Core Idea

1. **Direction Table Preprocessing**: Predefine the two connected `(dx, dy)` directions allowed by each street type (1–6).
2. **Bidirectional Compatibility Check**: When moving from the current cell along `(dx, dy)` to a neighbor, verify that the neighbor's street type has an opening in the opposite direction `(-dx, -dy)`—meaning the two streets actually connect.
3. **DFS Search**: Start from `(0, 0)` and traverse compatible neighbors via DFS to check if `(m - 1, n - 1)` is reachable.

### Direction Table Design

Each direction is represented as `{dx, dy}`:
- `dx = 1, dy = 0` → Down
- `dx = -1, dy = 0` → Up
- `dx = 0, dy = 1` → Right
- `dx = 0, dy = -1` → Left

**Key Note**: `dirs[0]` is left empty as a placeholder since street types are 1-indexed.

{% raw %}
```
dirs[1] = {{0, 1}, {0, -1}}   // Left <-> Right
dirs[2] = {{-1, 0}, {1, 0}}   // Up <-> Down
dirs[3] = {{0, -1}, {1, 0}}   // Left <-> Down
dirs[4] = {{0, 1}, {1, 0}}    // Right <-> Down
dirs[5] = {{-1, 0}, {0, -1}}  // Up <-> Left
dirs[6] = {{0, 1}, {-1, 0}}   // Right <-> Up
```
{% endraw %}

### Bidirectional Compatibility Check (Core Logic of `contains`)

```cpp
bool contains(int street, int dx, int dy) {
    auto dir = dirs[street];
    return (dir[0][0] == -dx && dir[0][1] == -dy) 
         || (dir[1][0] == -dx && dir[1][1] == -dy);
}
```

The **key subtlety** is understanding what `(-dx, -dy)` means in `contains`:
- When stepping from the current cell to a neighbor along `(dx, dy)`, `contains` checks whether the neighbor's street has an opening in the reverse direction `(-dx, -dy)`.
- For instance, if `it = {0, 1}` (moving right to the neighbor), `contains` checks whether the neighbor has `{0, -1}` (a left opening).
- Only when the neighbor connects back in reverse are the two cells mutually compatible.

**Walkthrough** (Example 1: `grid = [[2,4,3],[2,1,3]]`):

```
(0,0)=2  (0,1)=4  (0,2)=3
(1,0)=2  (1,1)=1  (1,2)=3

Starting from (0,0)=2 (Up<->Down):
  -> Down: (1,0)=2 (Up<->Down), 2 has an Up opening, bidirectional match ✓
    -> Continuing from (1,0)=2:
      -> Up: (0,0) already visited, skip
      -> Down: out of bounds, skip
      -> Right: need to check whether (1,1)=1 has a Left opening
      -> Left: out of bounds, skip
```

Let's trace the full step-by-step path carefully:

{% raw %}
```
Starting from (0,0)=2 (Up<->Down), 2 allows: Up (-1,0), Down (1,0)

Try Down (1,0) to reach (1,0)=2:
  2 allows Up (-1,0) and Down (1,0); Up points back to (0,0) <- reverse match ✓
  Continue exploring from (1,0)=2:
    - Up (0,0): already visited, skip
    - Down (2,0): out of bounds, skip
    - Left (1,-1): out of bounds, skip
    - Right (0,1): check if (1,1)=1 has Left (0,-1)
      -> 1 = {{0,1},{0,-1}} = {Right, Left} ✓ Left exists! Match!
      -> Continue from (1,1)=1:
        -> Left (0,-1): back to (1,0), already visited, skip
        -> Right (0,1): reach (1,2)=3, check if 3 has Left (0,-1)
          -> 3 = {{0,-1},{1,0}} = {Left, Down} ✓ Left exists!
          -> Continue from (1,2)=3:
            -> Reached destination (1,2)! Since grid is 2x3, (m-1, n-1) = (1,2)!
```
{% endraw %}

Indeed, Example 1 returns `true`:

```
(0,0)=2 -> Down -> (1,0)=2 ✓
(1,0)=2 -> Right -> (1,1)=1, check if 1 has Left ✓
(1,1)=1 -> Right -> (1,2)=3, check if 3 has Left ✓
(1,2)=3 -> Reached destination (1,2)!

Path: (0,0) -> (1,0) -> (1,1) -> (1,2) ✓
```

### Complexity Analysis

- **Time Complexity**: O(m × n), as each cell is visited at most once.
- **Space Complexity**: O(m × n), for the `vis` array and DFS recursion stack.

## Implementation

{% raw %}
```cpp
class Solution {
public:
     // Direction pairs for each street type; dirs[0] is an empty placeholder
    vector<vector<vector<int> > > dirs = {
         {},
         {{0, 1}, {0, -1}},       // 1: Left-Right
         {{-1, 0}, {1, 0}},       // 2: Up-Down
         {{0, -1}, {1, 0}},       // 3: Left-Down
         {{0, 1}, {1, 0}},        // 4: Right-Down
         {{-1, 0}, {0, -1}},      // 5: Up-Left
         {{0, 1}, {-1, 0}}        // 6: Right-Up
     };

     // Check if the next street accepts entry from the opposite direction (bidirectional compatibility)
    bool contains(int street, int dx, int dy) {
        auto dir = dirs[street];
        return (dir[0][0] == -dx && dir[0][1] == -dy)
             || (dir[1][0] == -dx && dir[1][1] == -dy);
     }

     // DFS from (x, y) to determine if the bottom-right cell is reachable
    bool dfs(vector<vector<int> > &grid, vector<vector<int> > &vis, int x, int y) {
        int m = grid.size();
        int n = grid[0].size();

         // Reached destination
        if (x == m - 1 && y == n - 1) {
            return true;
         }

        vis[x][y] = 1;
        for (auto it : dirs[grid[x][y]]) {
            int nx = x + it[0];
            int ny = y + it[1];

             // Bounds check
            if (nx >= 0 && nx < m && ny >= 0 && ny < n) {
                 // Unvisited and bidirectionally compatible
                if (!vis[nx][ny] && contains(grid[nx][ny], it[0], it[1])) {
                    if (dfs(grid, vis, nx, ny)) {
                        return true;
                     }
                 }
             }
         }

        return false;
     }

     // Check whether a valid path exists from top-left to bottom-right
    bool hasValidPath(vector<vector<int> > &grid) {
        int m = grid.size();
        int n = grid[0].size();
        vector<vector<int> > vis(m, vector<int>(n, 0));
        return dfs(grid, vis, 0, 0);
     }
};
```
{% endraw %}

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1391) {
    Solution s;
     // Test Example 3: [[1,1,2]]
    auto grid = vector<vector<int> >{{1, 1, 2}};
    auto ret = s.hasValidPath(grid);
    EXPECT_EQ(false, ret);  // Cannot reach the bottom-right cell
}
```
{% endraw %}

## Summary

The crux of this problem lies in **predefining the direction mappings** and **checking bidirectional compatibility**:
1. Encode the two open directions for every street type in advance.
2. When stepping into a neighbor, verify that both streets mutually connect.
3. Track visited cells with a `vis` array during DFS to prevent infinite loops.

Traversing cell by cell with DFS solves the problem cleanly in O(m × n) time.
