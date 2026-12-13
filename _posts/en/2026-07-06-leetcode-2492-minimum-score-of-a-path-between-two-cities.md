---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2492: Minimum Score of a Path Between Two Cities"
categories: LeetCode
tags: [Medium, Graph, Union Find]
---

> Graph connectivity problems are widely used in network planning and path optimization, and DFS is a classic approach for traversing connected components.

## Problem

LeetCode 2492. Minimum Score of a Path Between Two Cities

Difficulty: **Medium**

You are given a positive integer `n` representing `n` cities numbered from `1` to `n`. You are also given a 2D array `roads` where `roads[i] = [ai, bi, distancei]` indicates that there is a **bidirectional** road between cities `ai` and `bi` with a distance equal to `distancei`. The cities graph is not necessarily connected.

The **score** of a path between two cities is defined as the **minimum** distance of a road in this path.

Return the **minimum** possible score of a path between cities `1` and `n`.

### Note

- A path is a sequence of roads between two cities.
- It is allowed for a path to contain the same road **multiple** times, and you can visit cities `1` and `n` multiple times along the path.
- The test cases are generated such that there is **at least** one path between `1` and `n`.

### Examples

```
Example 1:
Input: n = 4, roads = [[1,2,9],[2,3,6],[2,4,5],[1,4,7]]
Output: 5
Explanation: The path from city 1 to 4 with the minimum score is: 1 -> 2 -> 4. The score of this path is min(9,5) = 5.

Example 2:
Input: n = 4, roads = [[1,2,2],[1,3,4],[3,4,7]]
Output: 2
Explanation: The path from city 1 to 4 with the minimum score is: 1 -> 2 -> 1 -> 3 -> 4. The score of this path is min(2,2,4,7) = 2.
```

## Approach

The key to this problem lies in understanding how a path is defined. Since a path may traverse the same road multiple times and visit cities `1` and `n` repeatedly, any road within the connected component containing city `1` can be included in a valid path.

### Core Idea

The problem reduces to: finding the minimum edge weight in the connected component containing city `1`.

Using Depth-First Search (DFS):
1. Build an adjacency list to represent the graph
2. Start DFS from city `1` to traverse all reachable cities
3. Track the minimum edge weight encountered during the traversal
4. Return the minimum edge weight as the answer

### Algorithm Walkthrough

Taking Example 1 with `n = 4, roads = [[1,2,9],[2,3,6],[2,4,5],[1,4,7]]`:

```
Build adjacency list:
1: [(2,9), (4,7)]
2: [(1,9), (3,6), (4,5)]
3: [(2,6)]
4: [(2,5), (1,7)]

Step 1: Start from city 1
visited = [false, false, false, false, false]
Current city 1, mark visited[1] = true
Edge (1,2,9): min = 9
Edge (1,4,7): min = 7

Step 2: Visit city 2
visited[2] = true
Edge (2,1,9): city 1 already visited, skip
Edge (2,3,6): min = 6
Edge (2,4,5): min = 5

Step 3: Visit city 3
visited[3] = true
Edge (3,2,6): city 2 already visited, skip

Step 4: Visit city 4
visited[4] = true
Edge (4,2,5): city 2 already visited, skip
Edge (4,1,7): city 1 already visited, skip

Final result: min = 5
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    void dfs(vector<vector<pair<int, int>>>& container, vector<int>& vis, int pos, int& ans) {
        vis[pos] = true;
        for (auto i : container[pos]) {
            ans = min(i.second, ans);
            if (!vis[i.first]) {
                dfs(container, vis, i.first, ans);
            }
        }
    }

    int minScore(int n, vector<vector<int>>& roads) {
        vector<vector<pair<int, int>>> container(n + 1);
        vector<int> visual(n + 1, 0);
        int res = INT_MAX;

        for (auto i : roads) {
            container[i[0]].emplace_back(pair<int, int>{i[1], i[2]});
            container[i[1]].emplace_back(pair<int, int>{i[0], i[2]});
        }

        dfs(container, visual, 1, res);

        return res;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **`dfs` function**:
   - Parameters: adjacency list `container`, visited array `vis`, current node `pos`, minimum edge weight `ans`
   - Mark the current city as visited
   - Iterate over all adjacent cities and update the minimum edge weight
   - Recursively call `dfs` on unvisited adjacent cities

2. **`minScore` function**:
   - Initialize the adjacency list and visited array
   - Build the adjacency list for the undirected graph
   - Call `dfs` starting from city `1`
   - Return the minimum edge weight

### Complexity Analysis

- **Time Complexity**: O(n + m), where `n` is the number of cities and `m` is the number of roads
- **Space Complexity**: O(n + m), for the adjacency list and visited array

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2492) {
    Solution s;

    // Test case 1
    int n = 4;
    vector<vector<int>> roads{{1, 2, 9}, {2, 3, 6}, {2, 4, 5}, {1, 4, 7}};
    int ret = s.minScore(n, roads);
    EXPECT_EQ(5, ret);

    // Test case 2
    n = 4;
    roads = {{1, 2, 2}, {1, 3, 4}, {3, 4, 7}};
    ret = s.minScore(n, roads);
    EXPECT_EQ(2, ret);
}
```
{% endraw %}

## Summary

The crux of this problem is understanding the path definition. Because a path can revisit the same road multiple times, the task boils down to finding the minimum edge weight in city `1`'s connected component. Using DFS to traverse the connected component and record the minimum edge weight is the most direct solution.

Similar problems can also be solved with BFS or Union Find:
- **BFS**: Similar to DFS, using a queue for level-order traversal
- **Union Find**: Identify the connected component first, then find the minimum edge weight within it

The DFS implementation is concise and intuitive, making it a great fit for connectivity problems like this.
