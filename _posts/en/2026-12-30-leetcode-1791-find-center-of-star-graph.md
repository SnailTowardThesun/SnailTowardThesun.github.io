---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1791: Find Center of Star Graph"
categories: LeetCode
tags: [Easy, Graph]
---

> Star topology underpins everyday LAN switches and hub-and-spoke RPC routers: every edge node connects straight to the center so any two nodes communicate in two hops, keeping wiring minimal while making the center a natural single point of failure.

## Problem

There is an undirected **star** graph consisting of `n` nodes labeled from `1` to `n`. A star graph has one **center** node and **exactly** `n - 1` edges connecting the center node with every other node. You are given a 2D integer array `edges` where `edges[i] = [u_i, v_i]` represents an edge between `u_i` and `v_i`. Return the center of the given star graph. Constraints: `3 <= n <= 10^5`, `edges.length == n - 1`, `1 <= u_i, v_i <= n`, `u_i != v_i`, and `edges` is guaranteed to represent a valid star graph. [LeetCode 1791. Find Center of Star Graph (Easy)](https://leetcode.com/problems/find-center-of-star-graph/description/)

### Examples

```text
edges = [[1,2],[2,3],[4,2]]       → 2. Node 2 is connected to every other node, so 2 is the center.
edges = [[1,2],[5,1],[1,3],[1,4]] → 1. Node 1 appears in every edge, so 1 is the center.
```

## Approach

Seeing a graph problem naturally tempts us to count node degrees and find the node with degree `n - 1`. Looking closely at the definition of a star graph reveals we do not even need to scan the whole input:

1. In an `n`-node (`n >= 3`) star graph, the center connects to all `n - 1` other nodes, so it **appears in every single edge** (degree `n - 1`).
2. Every other leaf node connects only to the center and **appears exactly once** across `edges` (degree `1`).
3. Because `n >= 3`, there are at least two edges. Checking just `edges[0]` and `edges[1]` uniquely identifies their common vertex—the center:
   - If `edges[0][0]` equals `edges[1][0]` or `edges[1][1]`, the center is `edges[0][0]`.
   - Otherwise, the center must be `edges[0][1]`.

Equivalently, if we scan endpoints and record seen nodes in a hash map, the **first node seen twice** is guaranteed to be the center. Since the center appears in both of the first two edges, that scan still terminates after checking at most 4 endpoints.

### Complexity Analysis

- **Direct comparison of the first two edges (C++ / Python)**: inspects only fixed indices in `edges[0]` and `edges[1]`, giving `O(1)` time and `O(1)` extra space.
- **Hash map duplicate detection (Rust)**: returns as soon as the second occurrence of the center is encountered within the first two edges (at most 4 endpoints inspected and 3 keys inserted), so both time and space are also `O(1)` with a slightly larger constant factor.

## Implementation

C++ and Python directly compare the endpoints of the first two edges, while Rust uses a `HashMap` to return the first repeated node during iteration. Click the tabs to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt1791-cpp" name="lt1791-lang" checked>
  <input type="radio" id="lt1791-py" name="lt1791-lang">
  <input type="radio" id="lt1791-rust" name="lt1791-lang">
  <div class="lang-tab-nav">
    <label for="lt1791-cpp">C++</label>
    <label for="lt1791-py">Python</label>
    <label for="lt1791-rust">Rust</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <vector>

using namespace std;

class Solution {
   public:
    int findCenter(vector<vector<int>>& edges) {
        if (edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }

        return edges[0][1];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        if edges[0][0] == edges[1][0] or edges[0][0] == edges[1][1]:
            return edges[0][0]
        else:
            return edges[0][1]
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight rust %}
use std::collections::HashMap;

fn find_center(edges: Vec<Vec<i32>>) -> i32 {
    let mut container = HashMap::new();

    for i in edges {
        for j in i {
            if container.contains_key(&j) {
                return j;
            }

            container.insert(j, true);
        }
    }

    return 0;
}
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **C++ / Python**: check only whether `edges[0][0]` appears in `edges[1]`. Because the input is guaranteed to be a valid star graph without self-loops (`u_i != v_i`), the first two edges share exactly one node; if it is not `edges[0][0]`, it must be `edges[0][1]`.
- **Rust**: tracks visited node IDs in a `HashMap` and returns immediately on the first duplicate. Although written as a loop over `edges`, it always exits before finishing the second edge and never scans the full input.

## Test Cases

Cover the official examples, all four index combinations `(0,0)` / `(0,1)` / `(1,0)` / `(1,1)` at the minimum size `n = 3`, and a large star graph with `n = 100000`:

```python
solution = Solution()

# Official examples
assert solution.findCenter([[1, 2], [2, 3], [4, 2]]) == 2
assert solution.findCenter([[1, 2], [5, 1], [1, 3], [1, 4]]) == 1

# Minimum size n = 3 (2 edges), covering all 4 index pairs for the shared vertex
assert solution.findCenter([[1, 2], [1, 3]]) == 1  # (0, 0)
assert solution.findCenter([[2, 1], [3, 2]]) == 2  # (0, 1)
assert solution.findCenter([[1, 3], [3, 2]]) == 3  # (1, 0)
assert solution.findCenter([[1, 2], [3, 2]]) == 2  # (1, 1)

# Large star graph (n = 100000)
n = 100000
center = 100000
large_edges = [[center, node] if node % 2 == 0 else [node, center] for node in range(1, n)]
assert solution.findCenter(large_edges) == center
```

## Summary

- In a star graph, the center has degree `n - 1` while every leaf has degree `1`, making the center the unique shared vertex of any two edges.
- Comparing only `edges[0]` and `edges[1]` solves the problem in strict `O(1)` time and `O(1)` space without building an adjacency list or counting degrees.
- Testing all four index combinations of the shared vertex across the first two edges thoroughly exercises both return branches.
