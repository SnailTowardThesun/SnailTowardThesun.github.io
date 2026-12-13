---
lang: en
author: SnailTowardThesun
title: "Algorithms Series: Topological Sort — Flattening Dependencies into a Linear Order"
categories: Algorithms
permalink: /%E7%AE%97%E6%B3%95%E7%B3%BB%E5%88%97/2026/10/26/algorithm-topological-sort.html
tags: [Graph Theory, Topological Sort, BFS, DFS, Python]
---

> When `pip`, `npm`, or `cargo` installs a chain of interdependent packages, deciding what to install first is topological sort; failing with a circular dependency error is what happens when the graph contains a cycle.

# Algorithms Series: Topological Sort — Flattening Dependencies into a Linear Order

## Why Topological Sort Is Needed

Course registration often involves constraints like: you must take "Programming" before "Data Structures", and both "Data Structures" and "Discrete Mathematics" before "Algorithms". Modeling each course as a vertex and each "take A before B" rule as a directed edge from A to B produces a directed graph. What we want is a linear ordering of all courses such that **every edge points from an earlier course to a later one**—this is Topological Sort.

The exact same model appears repeatedly across software engineering:

- **Build systems**: `make`, Gradle, and Bazel determine compilation order from target dependencies.
- **Package managers**: `pip`, `npm`, and `cargo` install dependencies before the packages that depend on them.
- **Task scheduling**: Workflow engines (Airflow's DAG literally stands for Directed Acyclic Graph) decide task execution order.
- **Spreadsheets**: When cell formulas reference one another, recalculation must evaluate referenced cells first.
- **Compilers**: Module initialization order, symbol resolution, and instruction scheduling.

Two fundamental facts govern this class of problems:

1. **A solution exists if and only if the graph has no cycles.** If A depends on B and B depends on A, neither can come first. Thus, a graph that admits a topological ordering is called a DAG (Directed Acyclic Graph).
2. **The solution is generally not unique.** Two independent courses can be ordered either way. The algorithm only guarantees **one** valid order; if a specific order (such as lexicographically smallest) is required, extra rules are needed.

Topological sort therefore answers two questions simultaneously: does this graph have a cycle? And if not, what is a valid linear order? LeetCode 207 asks the first question; LeetCode 210 asks the second.

## Core Idea

Let's define a few terms first:

- **In-degree**: The number of incoming edges pointing to a node—how many prerequisites it still has left.
- **Out-degree**: The number of outgoing edges leaving a node.
- **Source**: A node with in-degree 0; it has no prerequisites and can be executed immediately.

The entire derivation rests on one property: **every non-empty DAG has at least one node with in-degree 0**. Proof by contradiction: if every node had in-degree at least 1, you could start at any node and keep walking backward along incoming edges forever. Since the number of nodes is finite, you would eventually revisit a node already seen, forming a cycle—contradicting "acyclic".

This property leads to two classic approaches.

### Approach 1: Kahn's Algorithm — Repeatedly Peeling Sources

The intuition is straightforward: a source has no prerequisites, so place it first; removing it deletes its outgoing edges, which may turn other nodes into new sources; repeat until the graph is empty.

Take Example 2 from LeetCode 210 with 4 courses and prerequisites `[[1,0],[2,0],[3,1],[3,2]]`, corresponding to edges `0→1`, `0→2`, `1→3`, `2→3`:

```text
    0
   / \
  v   v
  1   2
   \ /
    v
    3

In-degrees: indegree = [0, 1, 1, 2]
```

Peeling step by step:

| Step | Queue (in-degree 0) | Dequeued | In-degree update | Result |
|---|---|---|---|---|
| Init | `[0]` | — | `[0, 1, 1, 2]` | `[]` |
| 1 | `[1, 2]` | 0 | 1 and 2 drop to 0 | `[0]` |
| 2 | `[2]` | 1 | 3 drops to 1 | `[0, 1]` |
| 3 | `[3]` | 2 | 3 drops to 0 | `[0, 1, 2]` |
| 4 | `[]` | 3 | — | `[0, 1, 2, 3]` |

All four nodes are dequeued, yielding `[0, 1, 2, 3]` as a valid topological order.

**Why it is correct**: The moment a node's in-degree drops to 0, every node pointing to it has already been dequeued and placed in the result, so placing it afterward is safe. Every edge decrements its target's in-degree exactly once—never overcounted or missed.

**How it detects cycles**: If the graph contains a cycle, every node on the cycle has at least one incoming edge from within the cycle that can never be removed—their in-degrees never reach 0, so they never enter the queue. When the algorithm finishes, the result length is strictly less than `n`, and the remaining nodes are precisely the cycle and its downstream nodes. **Cycle detection is just comparing the result length against `n`.**

### Approach 2: Reversed DFS Post-Order — Finish All Successors First

Another perspective: run DFS from a node, finish processing every successor reachable from it, and only then record the node itself. That recording sequence is the **post-order**; reversing the entire post-order gives a topological order.

Why this holds: consider any directed edge `u → v`. While DFS is processing `u`, it inspects `v`:

- `v` has not been visited: DFS recurses into `v`, so `v` finishes before `u`.
- `v` has already finished: `v` is already in the post-order, naturally preceding `u`.
- `v` is currently being visited (still on the recursion stack): there is a path from `v` to `u`, and `u` has an edge back to `v`—this is a **back edge**, meaning the graph has a cycle.

Thus, as long as there is no cycle, every edge's destination finishes before its source, placing the source ahead of the destination in the reversed post-order.

Coloring nodes with three states is the standard DFS cycle-detection pattern:

```text
WHITE: unvisited
GRAY:  visiting — currently on the recursion stack; not all successors are finished
BLACK: visited — all successors have finished

Seeing a GRAY successor during DFS  =>  current path looped back to itself  =>  cycle exists
```

Using the same example starting from 0 (adjacency list `0: [1, 2]`, `1: [3]`, `2: [3]`):

```text
dfs(0) GRAY
  dfs(1) GRAY
    dfs(3) GRAY -> no successors -> BLACK, postorder [3]
  1 BLACK, postorder [3, 1]
  dfs(2) GRAY
    3 is already BLACK, skip
  2 BLACK, postorder [3, 1, 2]
0 BLACK, postorder [3, 1, 2, 0]

Reverse => [0, 2, 1, 3]
```

This matches the exact answer `[0,2,1,3]` given in LeetCode 210's example—different from Kahn's `[0,1,2,3]`, yet equally valid.

## Python Implementation

Both functions share the same convention: nodes are numbered `0 .. n-1`, each `(u, v)` in `edges` means `u` must come before `v` (directed edge `u -> v`), and `None` is returned if a cycle exists.

### Kahn's Algorithm

```python
from collections import deque


def topological_sort(n: int, edges: list[tuple[int, int]]) -> list[int] | None:
    """Kahn's algorithm: return a topological order of 0..n-1, or None if a cycle exists.

    Each (u, v) in edges means u must appear before v, i.e., directed edge u -> v.
    """
    adj: list[list[int]] = [[] for _ in range(n)]
    indegree = [0] * n
    for u, v in edges:
        adj[u].append(v)
        indegree[v] += 1

    queue = deque(i for i in range(n) if indegree[i] == 0)
    order: list[int] = []
    while queue:
        u = queue.popleft()
        order.append(u)
        for v in adj[u]:
            indegree[v] -= 1
            if indegree[v] == 0:
                queue.append(v)

    return order if len(order) == n else None
```

### Three-Color DFS

```python
def topological_sort_dfs(n: int, edges: list[tuple[int, int]]) -> list[int] | None:
    """Three-color DFS + reversed post-order: return a topological order, or None if a cycle exists."""
    adj: list[list[int]] = [[] for _ in range(n)]
    for u, v in edges:
        adj[u].append(v)

    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n
    postorder: list[int] = []

    def dfs(u: int) -> bool:
        color[u] = GRAY  # Enter recursion stack
        for v in adj[u]:
            if color[v] == GRAY:  # Points back to a node on the stack: back edge, cycle found
                return False
            if color[v] == WHITE and not dfs(v):
                return False
        color[u] = BLACK  # u is only complete once all its successors are complete
        postorder.append(u)
        return True

    for u in range(n):
        if color[u] == WHITE and not dfs(u):
            return None
    postorder.reverse()
    return postorder
```

## Key Implementation Details

### Edge Direction Is Pitfall #1

In LeetCode 207 / 210, `prerequisites[i] = [a, b]` means "you must take `b` before `a`", corresponding to edge `b -> a` and incrementing `a`'s in-degree. Reversing it to `a -> b` causes a deceptive bug:

- Problem 207 only asks whether a cycle exists, and **a graph has a cycle if and only if its transpose graph has a cycle**, so reversed edges still pass!
- Problem 210 outputs the actual order, so reversed edges produce a completely backward sequence and fail immediately.

**Passing 207 does not prove your graph direction is right for 210.** After writing those two graph-building lines, hand-trace the in-degree array on a small example before moving on.

### Isolated Nodes Must Appear in the Result

A node with no incident edges has in-degree 0, enters the queue in the initial round, and gets output naturally—provided the adjacency list and in-degree array are sized by `n` rather than built only from nodes seen in `edges`. Building a `dict` by scanning only `edges` drops isolated nodes and breaks the `len(order) == n` cycle check.

### Different Semantics of Cycle Detection

- Kahn detects cycles **afterward**: it finishes and checks whether `len(order) == n`. If not, a cycle exists, and `order` still holds the acyclic prefix upstream of the cycle.
- DFS detects cycles **mid-flight**: it immediately returns `False` upon hitting a `GRAY` successor. Be careful that **only `GRAY`** indicates a cycle—a `BLACK` successor simply means another already-finished path merges into that node (like `2 -> 3` in the example after `3` turned `BLACK`). Treating `color[v] != WHITE` as a cycle causes false positives.

### Always Use `deque` for the Queue

If Kahn's queue uses a Python `list` with `pop(0)`, each dequeue shifts the remaining elements in `O(n)` time, degrading the entire algorithm to `O(n²)` for large `n`. `collections.deque.popleft()` is `O(1)`.

### Recursion Depth in the DFS Version

A 2,000-node linear chain pushes `dfs` 2,000 frames deep, exceeding Python's default recursion limit of 1,000 and raising `RecursionError`. LeetCode's judge sets a higher limit so it passes online, while local tests blow up. You have two options: bump the limit temporarily with `sys.setrecursionlimit`, or simply use the naturally iterative Kahn's algorithm—one major reason Kahn is preferred in practice.

### Parallel Edges and Self-Loops

Kahn handles parallel edges naturally: if the same edge appears twice, the in-degree increments twice and decrements twice upon dequeue, as long as `adj` and `indegree` are built from the same `edges` list. A self-loop `u -> u` prevents `u`'s in-degree from ever reaching 0, so it is caught as a cycle; in DFS, `u` itself is `GRAY`, so seeing successor `u` immediately reports a cycle as well.

## Usage Examples

```python
edges = [(0, 1), (0, 2), (1, 3), (2, 3)]

print(topological_sort(4, edges))  # [0, 1, 2, 3]
print(topological_sort_dfs(4, edges))  # [0, 2, 1, 3]

# Add 3 -> 0 to form a cycle; both implementations return None
print(topological_sort(4, edges + [(3, 0)]))  # None
print(topological_sort_dfs(4, edges + [(3, 0)]))  # None
```

Both implementations return different yet equally valid orders on the same graph, illustrating non-uniqueness.

LeetCode 207 and 210 correspond directly to two thin wrappers over this function—the first checks whether a solution exists, while the second returns the order or an empty list on a cycle. Note the direction flip from `[a, b]` to `(b, a)`:

```python
def can_finish(num_courses: int, prerequisites: list[list[int]]) -> bool:
    # prerequisites[i] = [a, b] means take b before a: edge b -> a
    return topological_sort(num_courses, [(b, a) for a, b in prerequisites]) is not None


def find_order(num_courses: int, prerequisites: list[list[int]]) -> list[int]:
    order = topological_sort(num_courses, [(b, a) for a, b in prerequisites])
    return order if order is not None else []
```

## Test Design

Because a topological order is not unique, **you cannot compare against a fixed list**; instead, verify the invariant: the output is a permutation of `0..n-1` and every edge points forward. Direct `==` comparison only works when the order is unique (such as a linear chain).

```python
def is_topological_order(order: list[int], n: int, edges: list[tuple[int, int]]) -> bool:
    """When the answer is not unique, verify the invariant: a permutation of 0..n-1 where every edge goes forward."""
    if sorted(order) != list(range(n)):
        return False
    pos = {node: i for i, node in enumerate(order)}
    return all(pos[u] < pos[v] for u, v in edges)


def test_topological_sort() -> None:
    for topo in (topological_sort, topological_sort_dfs):
        # Official example: answer is not unique, verify validity only
        edges = [(0, 1), (0, 2), (1, 3), (2, 3)]
        assert is_topological_order(topo(4, edges), 4, edges)

        # Linear chain: unique order, can compare directly
        assert topo(4, [(0, 1), (1, 2), (2, 3)]) == [0, 1, 2, 3]

        # No edges: any permutation is valid, but must include all nodes
        assert sorted(topo(5, [])) == [0, 1, 2, 3, 4]

        # Isolated nodes + one edge: isolated 0 and 3 must still appear in the result
        edges = [(1, 2)]
        assert is_topological_order(topo(4, edges), 4, edges)

        # Cycle: no valid ordering
        assert topo(3, [(0, 1), (1, 2), (2, 0)]) is None

        # Cycle hidden in one component while another is acyclic: still no valid ordering overall
        assert topo(5, [(0, 1), (2, 3), (3, 2)]) is None

        # Self-loop
        assert topo(2, [(0, 1), (1, 1)]) is None
```

This test suite specifically locks down: preserving isolated nodes (building arrays of size `n`), ensuring acyclic components do not mask a cycle elsewhere, detecting self-loops, and confirming both implementations agree across every scenario.

## Variants and Extensions

Topological sort itself is short; the interesting variations happen around it:

- **Lexicographically smallest topological order**: Replace Kahn's `deque` with a min-heap (`heapq`) so the smallest-numbered available source is always popped next. The DFS approach cannot do this easily, giving Kahn a clear advantage.
- **Uniqueness check**: If at any step in Kahn's algorithm there are two or more nodes in the queue simultaneously, they can be swapped and the order is not unique; if the queue always has length 1, the order is unique.
- **DP over topological order**: Topological order guarantees all predecessors of a node are processed before the node itself, allowing "longest path in a DAG", "number of paths to each node", and "reachable sets" to be computed in a single pass—LeetCode 2050 (Parallel Courses III) computes the weighted longest path, and 1462 (Course Schedule IV) computes transitive reachability.
- **Partial results when cycles exist**: When Kahn stops on a cyclic graph, `order` contains all nodes upstream of the cycle—exactly what LeetCode 2115 (Find All Possible Recipes from Given Supplies) asks for.
- **Topological sort on the transpose graph**: LeetCode 802 (Find Eventual Safe States) reverses all edges and peels nodes starting from out-degree 0; whatever gets peeled is safe.
- **Peeling leaves on an undirected graph**: LeetCode 310 (Minimum Height Trees) peels degree-1 leaves layer by layer until one or two center nodes remain—not strictly topological sort, yet identical in skeleton to Kahn's algorithm.

Common related problems:

| # | Problem | Key Idea |
|---|---|---|
| 207 | Course Schedule | Cycle detection: whether `order` is `None` |
| 210 | Course Schedule II | Return topological order, or empty list on cycle |
| 269 | Alien Dictionary | Infer character edges from adjacent words, then sort |
| 310 | Minimum Height Trees | Peel leaves on an undirected graph |
| 802 | Find Eventual Safe States | Transpose graph + topological sort |
| 1203 | Sort Items by Groups Respecting Dependencies | Two-level topological sort (inter-group and intra-group) |
| 1462 | Course Schedule IV | Propagate reachable sets in topological order |
| 1857 | Largest Color Value in a Directed Graph | Counting DP in topological order |
| 2050 | Parallel Courses III | Longest-path DP in topological order |
| 2115 | Find All Possible Recipes from Given Supplies | Partial result from Kahn's algorithm |
| 2192 | All Ancestors of a Node in a Directed Acyclic Graph | Merge ancestor sets in topological order |
| 2392 | Build a Matrix With Conditions | Separate topological sorts for rows and columns |

## Complexity and Scope

Given `V` vertices and `E` edges:

- Both implementations run in `O(V + E)` time: each vertex enters and leaves the queue (or recursion stack) once, and each edge is scanned once.
- Space complexity is `O(V + E)`: `O(V + E)` for the adjacency list, plus `O(V)` for the in-degree array, color array, and output list.

Trade-offs between the two approaches:

| | Kahn | Reversed DFS Post-Order |
|---|---|---|
| Implementation | Iterative | Recursive (stack overflow risk on deep graphs) |
| Cycle detection | Post-check via `len(order)` | Mid-traversal when hitting a `GRAY` node |
| Lexicographically smallest | Swap in a min-heap | Awkward |
| Uniqueness check | Check queue size | Awkward |
| When a cycle exists | Still yields upstream partial order | Fails outright |
| Byproduct | In-degree array | Finish times (connects to SCCs, etc.) |

Be clear on scope as well: topological sort only makes sense for **directed graphs**, since undirected graphs have no notion of precedence. If a cycle exists, no full ordering is possible; if you need "schedule as many as possible", Kahn's partial result gives the maximum schedulable prefix. When nodes are strings or objects, maintain an outer `label -> index` mapping before passing contiguous integers to either function—just like in Union Find.

## Summary

- Topological sort answers two questions: whether a directed graph is acyclic, and if so, a linear ordering where every edge points forward. A solution exists iff the graph is a DAG, and the ordering is usually not unique.
- Kahn's algorithm ("repeatedly peel sources") is iterative and easy to extend (lexicographical order, uniqueness, partial results), making it the default choice; reversed DFS post-order uses three-color marking and is equally concise, though it requires watching recursion depth.
- In practice, bugs cluster around graph construction: edge direction (passing 207 does not prove 210 is right), isolated nodes (size arrays by `n`), and using `deque` for the queue. The algorithm itself is a dozen lines—once the graph is built right, most of the battle is won.
