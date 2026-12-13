---
lang: en
author: SnailTowardThesun
title: "LeetCode No.133: Clone Graph"
categories: LeetCode
tags: [Medium, Graph, DFS, Hash Table]
---

> When Python's standard library `copy.deepcopy` clones an object graph, it internally maintains a `memo` dictionary mapping "original object → copy". That is the exact mechanism tested here: use a hash table to break cycles and produce a structurally isomorphic graph with brand-new node objects in a single traversal.

## Problem

LeetCode 133. Clone Graph

Difficulty: **Medium**

Given a reference of a node in a **connected** undirected graph, return a **deep copy (clone)** of the graph. Each node in the graph contains a value (`int`) and a list (`list[Node]`) of its neighbors.

Node definition:

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []
```

Test cases are represented using an adjacency list: each node's value is the same as its 1-indexed position (the first node has `val = 1`), and the given node is always the node with `val = 1`. You must return the **copy of the given node** as a reference to the cloned graph.

Constraints:

- The number of nodes in the graph is in the range `[0, 100]`
- `1 <= Node.val <= 100`, and `Node.val` is unique for each node
- There are no repeated edges and no self-loops in the graph
- The graph is connected and all nodes can be visited starting from the given node

### Examples

```text
Input: adjList = [[2,4],[1,3],[2,4],[1,3]]
Output: [[2,4],[1,3],[2,4],[1,3]]
Explanation: There are 4 nodes in the graph.
Node 1's neighbors are 2 and 4; Node 2's neighbors are 1 and 3;
Node 3's neighbors are 2 and 4; Node 4's neighbors are 1 and 3.

Input: adjList = [[]]
Output: [[]]
Explanation: The graph consists of only one node with val = 1 and it does not have any neighbors.

Input: adjList = []
Output: []
Explanation: This is an empty graph; it does not have any nodes.
```

## Approach

### The Challenge Is Cycles

In an undirected graph, every edge is bidirectional. Starting a traversal from node 1, you will eventually follow an edge back to an already-visited node. Naive recursion ("clone self → clone neighbors") recurses infinitely when it encounters a cycle. Even without cycles, a diamond structure (two paths reaching the same node) would clone that node twice, violating the requirement to produce a deep copy that preserves graph isomorphism.

### Breaking Cycles with a Hash Table

The core tool is a hash table `lookup`: **original node → cloned node**.

1. If the node is `None`, return `None` directly.
2. If the current node is already in `lookup`, its copy has already been created—return the corresponding reference immediately. This breaks cycles and ensures shared neighbors (diamonds) reuse the same copy.
3. Otherwise, create the copy, **immediately** register it in `lookup`, and then run DFS on each neighbor to populate `clone.neighbors`.

### Registering Must Precede Recursion

Ordering is the easiest place to get this problem wrong: the copy must be registered **before** recursing into its neighbors. If you recurse first and register afterward, a recursive path circling back to the same node will miss in `lookup`, create yet another copy, and recurse infinitely until a stack overflow occurs. "Register first, recurse second" guarantees that back edges along a cycle hit `lookup` right away.

### Why Not Union Find

Seeing the graph tag might bring Union Find to mind, but it has no place here: Union Find answers "are two nodes connected / how many connected components exist?", whereas this problem **guarantees the graph is connected**—running Union Find would only yield "1 component" and add zero useful information. Here, we need construction: a graph with brand-new node objects and an isomorphic adjacency structure. That requires a one-to-one mapping from original nodes to copies, which is the job of traversal + a hash table. Union Find fits connected-component counting problems like No. 200 (Number of Islands).

### Complexity Analysis

Each node is cloned once and each edge is traversed once in each direction (since the graph is undirected), giving a time complexity of `O(N + E)`. Both `lookup` and the recursion stack use `O(N)` space, so the space complexity is `O(N)`. The recursion depth is at most `N`; since `N <= 100` here, it is well below Python's recursion limit. For much larger graphs, you can switch to an iterative BFS implementation.

## Implementation

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []


class Solution:
    def cloneGraph(self, node: Node | None) -> Node | None:
        # Original node -> cloned node. Must be registered before recursing into neighbors so cycles stop here.
        lookup: dict[Node, Node] = {}

        def dfs(n: Node | None) -> Node | None:
            if not n:
                return None
            if n in lookup:
                return lookup[n]

            clone = Node(n.val, [])
            lookup[n] = clone
            for ne in n.neighbors:
                clone.neighbors.append(dfs(ne))

            return clone

        return dfs(node)
```

### Code Walkthrough

- **Register before recursing**: Immediately after creating `clone`, we execute `lookup[n] = clone` before iterating over neighbors. Reversing this order causes cycle back edges to miss in `lookup` and create copies infinitely—the most classic mistake on this problem.
- **`dict` keyed by object identity**: `Node` does not define `__eq__` or `__hash__`, so it hashes by `id` by default, which matches the exact semantics of "one copy per original node". Keying by `val` would also work (since the problem guarantees unique `val`), but keying by identity is more general.
- **Mutable default argument pitfall**: `Node.__init__` uses a `None` sentinel instead of `neighbors=[]`. Using `[]` would cause all neighborless nodes to share the same list object—after cloning Example 2 (`[[]]`), modifying one node's neighbors would mutate all of them.
- **Explicitly passing a new list in `Node(n.val, [])`**: Each cloned node gets its own independent neighbor list. The independence assertion at the end of the test suite nails down this deep-copy guarantee.

## Test Cases

```python
def build_graph(adj_list: list[list[int]]) -> Node | None:
    """LeetCode adjacency list -> graph, returning the node with val = 1; returns None for an empty list."""
    if not adj_list:
        return None
    nodes = {v: Node(v) for v in range(1, len(adj_list) + 1)}
    for v, neighbors in enumerate(adj_list, start=1):
        nodes[v].neighbors = [nodes[w] for w in neighbors]
    return nodes[1]


def graph_to_adj(node: Node | None) -> list[list[int]]:
    """Graph -> LeetCode adjacency list (sorted by val in ascending order for easy assertions)."""
    if node is None:
        return []
    seen, order = set(), []
    queue = deque([node])
    while queue:
        cur = queue.popleft()
        if id(cur) in seen:
            continue
        seen.add(id(cur))
        order.append(cur)
        queue.extend(cur.neighbors)
    order.sort(key=lambda cur: cur.val)
    return [sorted(nb.val for nb in cur.neighbors) for cur in order]


def assert_deep_clone(adj_list: list[list[int]]) -> None:
    """Build and clone a graph from an adjacency list, verifying: matching structure + all new objects + each node cloned once."""
    original = build_graph(adj_list)
    clone = Solution().cloneGraph(original)

    expected = [sorted(nb) for nb in adj_list]
    assert graph_to_adj(original) == expected
    assert graph_to_adj(clone) == expected  # Structural isomorphism

    original_ids = {id(n) for n in bfs_nodes(original)}  # bfs_nodes follows the same collection logic as graph_to_adj
    clone_nodes = bfs_nodes(clone)
    assert all(id(n) not in original_ids for n in clone_nodes)  # Deep copy: no original node objects mixed in
    assert sorted(n.val for n in clone_nodes) == list(range(1, len(adj_list) + 1))  # Cloned exactly once


def test_solution() -> None:
    # ---- Official examples ----
    assert_deep_clone([[2, 4], [1, 3], [2, 4], [1, 3]])  # Example 1: 4-node cycle
    assert_deep_clone([[]])  # Example 2: single node with no neighbors
    assert Solution().cloneGraph(None) is None  # Example 3: empty graph

    # ---- Edge cases: 2 nodes 1 edge / chain / star ----
    assert_deep_clone([[2], [1]])
    assert_deep_clone([[2], [1, 3], [2, 4], [3, 5], [4]])
    assert_deep_clone([[2, 3, 4, 5], [1], [1], [1], [1]])

    # ---- Triangle + tail: contains a cycle and a shared neighbor ----
    assert_deep_clone([[2, 3], [1, 3], [1, 2, 4], [3]])

    # ---- Diamond: node 4 is reachable via both 2 and 3, must be cloned only once ----
    assert_deep_clone([[2, 3], [1, 4], [1, 4], [2, 3]])

    # ---- Complete graph K5 ----
    n = 5
    assert_deep_clone([[w for w in range(1, n + 1) if w != v] for v in range(1, n + 1)])

    # ---- Problem upper bound: 100-node cycle + chord 1-51 ----
    n = 100
    ring = [[(v - 2) % n + 1, v % n + 1] for v in range(1, n + 1)]
    ring[0].append(51)
    ring[50].append(1)
    assert_deep_clone(ring)

    # ---- Independence: mutating the clone's neighbor list must not affect the original (guards against shallow copy) ----
    original = build_graph([[2, 3], [1, 3], [1, 2]])
    clone = Solution().cloneGraph(original)
    clone.neighbors.clear()
    assert graph_to_adj(original) == [[2, 3], [1, 3], [1, 2]]
```

The diamond and complete-graph cases specifically verify that shared neighbors have only a single copy; the 100-node cycle + chord tests recursion depth and cycle breaking; and the final independence assertion rules out shallow copies. Together, these three layers of checks verify all three requirements of a deep copy.

## Summary

- The master key to cloning a graph is a hash table mapping "original node → copy": it breaks cycles, prevents duplicates, and reuses shared neighbors in a single DFS pass, provided registration happens before recursing into neighbors.
- Union Find has no role here: it answers "who is connected to whom", whereas the graph here is guaranteed to be connected and the goal is to construct an isomorphic graph of brand-new objects—mapping, not merging.
- Python's `copy.deepcopy` memo dictionary is the industrial-strength version of this exact idea; explaining the registration timing of `lookup` in an interview covers the entire core insight.
