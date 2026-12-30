---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1791: Find Center of Star Graph"
categories: LeetCode
tags: [Easy, Graph]
---

> Star topology underpins everyday LAN switches and hub-and-spoke RPC routers: every edge node connects straight to the center so any two nodes communicate in two hops, keeping wiring minimal while making the center a natural single point of failure.

## Problem

There is an undirected **star** graph consisting of `n` nodes labeled from `1` to `n`. A star graph has one **center** node and **exactly** `n - 1` edges connecting the center node with every other node. You are given a 2D integer array `edges` where `edges[i] = [u_i, v_i]` indicates that there is an edge between the nodes `u_i` and `v_i`. Return the center of the given star graph.

Constraints:

- `3 <= n <= 10^5`
- `edges.length == n - 1`
- `edges[i].length == 2`
- `1 <= u_i, v_i <= n`
- `u_i != v_i`
- The given `edges` represent a valid star graph

Link: [LeetCode 1791. Find Center of Star Graph (Easy)](https://leetcode.com/problems/find-center-of-star-graph/description/)

### Examples

```text
Input: edges = [[1,2],[2,3],[4,2]]
Output: 2
Explanation: Node 2 is connected to every other node, so 2 is the center.
```

```text
Input: edges = [[1,2],[5,1],[1,3],[1,4]]
Output: 1
Explanation: Node 1 appears in every edge, so 1 is the center.
```

## Approach

### Method 1: Common Vertex of the First Two Edges in O(1) (C++ / Python)

Seeing a graph problem naturally tempts us to count node degrees and locate the vertex with degree `n - 1`. However, the definition of a star graph eliminates the need to traverse the entire input:

1. In an `n`-node (`n >= 3`) star graph, the center connects to all `n - 1` other nodes, so it **appears in every single edge** (degree `n - 1`).
2. Every other leaf node connects only to the center and **appears exactly once** across `edges` (degree `1`).
3. Because `n >= 3`, there are at least `n - 1 >= 2` edges. Simply inspect `edges[0]` and `edges[1]` to find their unique shared endpoint:
   - If `edges[0][0]` equals `edges[1][0]` or `edges[1][1]`, the center is `edges[0][0]`.
   - Otherwise, the center must be `edges[0][1]`.

### Method 2: Hash Map Duplicate Detection (Rust)

From a more general perspective, we can iterate over edge endpoints and track seen nodes in a `HashMap`; the **first vertex seen twice** must be the center.

On any valid star graph, because the center belongs to both of the first two edges, the loop always hits the duplicate and exits by the second edge (at most 4 endpoints inspected and 3 keys inserted) without scanning the rest of `edges`.

### Complexity Analysis and Trade-off

- **Method 1 (First two edges direct comparison, C++ / Python)**: inspects only fixed indices in `edges[0]` and `edges[1]`, yielding `O(1)` time and `O(1)` extra space.
- **Method 2 (Hash map duplicate detection, Rust)**: on a valid star graph, returns no later than the second edge, so its actual runtime and space are both constant `O(1)`; from a worst-case general-graph viewpoint (scanning all edges), both time and space are `O(n)`.
- **Trade-off**: Method 1 exploits the star-graph invariant for **zero hashing overhead** and minimal constant factors, whereas Method 2 favors **general-purpose duplicate-detection intuition** that reads straightforwardly and extends naturally to streaming edge inputs or broader duplicate-vertex queries.

## Implementation

C++ and Python use Method 1 to compare endpoints of the first two edges directly, while Rust uses Method 2 with a `HashMap` to return the first repeated node. Click the tabs to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt1791-cpp" name="lt1791" checked>
  <input type="radio" id="lt1791-py" name="lt1791">
  <input type="radio" id="lt1791-rust" name="lt1791">
  <div class="lang-tab-nav">
    <label for="lt1791-cpp">C++</label>
    <label for="lt1791-py">Python</label>
    <label for="lt1791-rust">Rust</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int findCenter(vector<vector<int>>& edges) {
        // If edges[0][0] also appears in the second edge edges[1], it is the center
        if (edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }

        // Otherwise, the unique shared vertex of the first two edges must be edges[0][1]
        return edges[0][1];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        # If the first endpoint of edge 0 appears in edge 1, it is the center node
        if edges[0][0] == edges[1][0] or edges[0][0] == edges[1][1]:
            return edges[0][0]
        else:
            # Otherwise, the other endpoint of edge 0 must be the center node
            return edges[0][1]
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight rust %}
use std::collections::HashMap;

fn find_center(edges: Vec<Vec<i32>>) -> i32 {
    // Track vertices seen so far during iteration
    let mut container = HashMap::new();

    for i in edges {
        for j in i {
            // The first repeated vertex is the center (guaranteed to hit by the 2nd edge)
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

- **C++ / Python (Method 1)**: check only whether `edges[0][0]` appears in `edges[1]`. Since the input is guaranteed to be a valid star graph without self-loops (`u_i != v_i`), the first two edges share exactly one vertex; if it is not `edges[0][0]`, it must be `edges[0][1]`, so a single `if` covers all four index pairings.
- **Rust (Method 2)**: records visited node IDs in a `HashMap` and returns immediately once `contains_key(&j)` is true. Even though the outer loop iterates over `edges`, on any valid star graph it exits by `edges[1][1]` at the latest and never scans the full input.

## Test Cases

Cover the official examples, all four index pairings `(0,0)` / `(0,1)` / `(1,0)` / `(1,1)` of the center across the first two edges at minimum size `n = 3`, and a large star graph with `n = 100000`.

C++ (Google Test):

{% raw %}
```cpp
TEST(Daily, 1791) {
    Solution solution;

    // Official examples
    vector<vector<int>> edges1 = {{1, 2}, {2, 3}, {4, 2}};
    EXPECT_EQ(solution.findCenter(edges1), 2);

    vector<vector<int>> edges2 = {{1, 2}, {5, 1}, {1, 3}, {1, 4}};
    EXPECT_EQ(solution.findCenter(edges2), 1);

    // Minimum size n = 3 (2 edges), covering all 4 index pairings in the first two edges
    vector<vector<int>> pos_00 = {{1, 2}, {1, 3}};  // (0, 0)
    EXPECT_EQ(solution.findCenter(pos_00), 1);

    vector<vector<int>> pos_01 = {{2, 1}, {3, 2}};  // (0, 1)
    EXPECT_EQ(solution.findCenter(pos_01), 2);

    vector<vector<int>> pos_10 = {{1, 3}, {3, 2}};  // (1, 0)
    EXPECT_EQ(solution.findCenter(pos_10), 3);

    vector<vector<int>> pos_11 = {{1, 2}, {3, 2}};  // (1, 1)
    EXPECT_EQ(solution.findCenter(pos_11), 2);

    // Large star graph (n = 100000, center = 100000)
    constexpr int kN = 100000;
    constexpr int kCenter = 100000;
    vector<vector<int>> large_edges;
    large_edges.reserve(kN - 1);
    for (int node = 1; node < kN; ++node) {
        if (node % 2 == 0) {
            large_edges.push_back({kCenter, node});
        } else {
            large_edges.push_back({node, kCenter});
        }
    }
    EXPECT_EQ(solution.findCenter(large_edges), kCenter);
}
```
{% endraw %}

Python:

```python
def test_solution() -> None:
    solution = Solution()

    # Official examples
    assert solution.findCenter([[1, 2], [2, 3], [4, 2]]) == 2
    assert solution.findCenter([[1, 2], [5, 1], [1, 3], [1, 4]]) == 1

    # Minimum size n = 3 (2 edges), covering all 4 index pairings for the shared vertex
    assert solution.findCenter([[1, 2], [1, 3]]) == 1  # (0, 0)
    assert solution.findCenter([[2, 1], [3, 2]]) == 2  # (0, 1)
    assert solution.findCenter([[1, 3], [3, 2]]) == 3  # (1, 0)
    assert solution.findCenter([[1, 2], [3, 2]]) == 2  # (1, 1)

    # Large star graph (n = 100000, center = 100000)
    n = 100000
    center = 100000
    large_edges = [[center, node] if node % 2 == 0 else [node, center] for node in range(1, n)]
    assert solution.findCenter(large_edges) == center
```

On the Rust side, `#[test] fn test_find_center()` exercises `find_center` as a unit test.

## Summary

- In a star graph, the center has degree `n - 1` while every leaf has degree `1`, making the center the unique shared vertex of any two edges.
- Comparing only `edges[0]` and `edges[1]` solves the problem in strict `O(1)` time and `O(1)` space with zero hashing overhead.
- Hash map duplicate detection still exits by the second edge on valid star graphs, trading a tiny constant hash overhead for straightforward general-purpose intuition.
- Covering all four index pairings of the shared vertex across the first two edges thoroughly tests both branches.
