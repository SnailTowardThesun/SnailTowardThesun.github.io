---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3558: Number of Ways to Assign Edge Weights I"
categories: LeetCode
tags: [Graph, Math]
---

> Edge weight assignment problems on trees have important applications in network routing and load balancing across distributed systems.

## Problem

**LeetCode 3558. Number of Ways to Assign Edge Weights I**

Difficulty: Hard

You are given an undirected tree with `n` nodes and `n - 1` edges.

You need to assign a weight to each edge such that the XOR sum of edge weights along every path from the root node to any leaf node is equal.

Return the number of valid weight assignment schemes modulo `10^9 + 7`.

### Examples

**Input**:
```
edges = [[1,2],[1,3],[1,4]]
```

**Output**:
```
4
```

**Explanation**: The maximum depth of the tree is 2, so the number of ways is $2^{2-1} = 4$.

## Approach

The key to this problem lies in understanding the structural properties of the tree and XOR operations:

1. **Build an adjacency list**: Convert `edges` into an adjacency-list representation of the tree
2. **Find the maximum depth**: Traverse the tree using Depth-First Search (DFS) to find the longest path from the root to a leaf
3. **Compute the number of ways**: The answer is $2^{\text{max\_depth} - 1} \bmod (10^9 + 7)$

**Core Principle**:
- The maximum depth of the tree determines the number of free variables
- Subtrees of non-leaf nodes can choose edge weights independently
- Properties of the XOR operation guarantee path-sum consistency

## Implementation

{% raw %}
```cpp
#include <vector>

using namespace std;

class Solution {
    static constexpr int mod = 1e9 + 7;
    
    int quick_pow(int x, int y) {
        int res = 1;
        for (; y; y >>= 1) {
            if (y & 1) {
                res = 1ll * res * x % mod;
            }
            x = 1ll * x * x % mod;
        }
        return res;
    }
    
    int dfs(const vector<vector<int>>& g, int x, int parent) {
        int max_dep = 0;
        for (int y : g[x]) {
            if (y == parent) {
                continue;
            }
            max_dep = max(max_dep, dfs(g, y, x) + 1);
        }
        return max_dep;
    }
    
public:
    int assign_edge_weights(vector<vector<int>>& edges) {
        int n = edges.size() + 1;
        vector<vector<int>> g(n + 1);
        for (const auto& e : edges) {
            int u = e[0];
            int v = e[1];
            g[u].push_back(v);
            g[v].push_back(u);
        }
        int max_dep = dfs(g, 1, 0);
        return quick_pow(2, max_dep - 1);
    }
};
```
{% endraw %}

## Complexity Analysis

- **Time Complexity**: $O(n)$, where $n$ is the number of nodes, as DFS visits every node once.
- **Space Complexity**: $O(n)$, used to store the adjacency list.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3558) {
    Solution s;
    vector<vector<int>> edges1{{1,2}, {1,3}, {1,4}};
    EXPECT_EQ(s.assign_edge_weights(edges1), 4);
    
    vector<vector<int>> edges2{{1,2}, {2,3}, {3,4}};
    EXPECT_EQ(s.assign_edge_weights(edges2), 4);
}
```
{% endraw %}

## Summary

This problem tests tree traversal and mathematical modeling. By analyzing the algebraic properties of the problem, the computation simplifies to finding the maximum depth of the tree and applying binary exponentiation to count the valid assignments. Reducing a seemingly complex combinatorics problem to a simple tree traversal is a pattern worth keeping in mind.
