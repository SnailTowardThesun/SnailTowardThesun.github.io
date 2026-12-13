---
lang: en
author: SnailTowardThesun
title: "Algorithm Series--Dijkstra: Shortest Path Rippling Outward from the Source"
categories: Algorithms
tags: [Graph Theory, Shortest Path, Dijkstra, Greedy, Heap, Python]
permalink: /%E7%AE%97%E6%B3%95%E7%B3%BB%E5%88%97/2026/10/30/algorithm-dijkstra.html
---

> In 1956, at a café in Amsterdam, Dijkstra designed this algorithm in twenty minutes to answer "what is the fastest way from Rotterdam to Groningen?" Today, smartphone navigation and OSPF routers still run on it.

# Algorithm Series--Dijkstra: Shortest Path Rippling Outward from the Source

## Why Dijkstra?

Given a graph with non-negative edge weights and a source node `s`, find the minimum total edge weight from `s` to every other node — this is the **Single-Source Shortest Path (SSSP)** problem. It is one of the oldest problems in graph theory and one of the most heavily used algorithms in engineering:

- **Map Navigation**: Finding the fastest or shortest route from origin to destination, where edge weights are travel time or distance;
- **Network Routing**: In OSPF and IS-IS protocols, each router runs Dijkstra from itself to build a shortest-path tree and determine the next hop;
- **Transfers and Transit**: Subway apps computing minimum travel time or flight aggregators finding the cheapest fare both model the network as a weighted graph;
- **Logistics and Robotics**: Swap the cost to distance, energy, or risk, and the model stays identical;
- **Games and Chip Design**: The foundation for grid pathfinding and wire routing (production systems often add a heuristic on top, yielding A*).

Why don't simpler approaches work? Three intuitive ideas all fail:

1. **Enumerating all paths**: The number of paths explodes combinatorially — even a graph with `n` nodes can have an astronomical number of paths;
2. **Level-by-level BFS**: Only works for unweighted graphs (or when all edges have equal weight). BFS guarantees "fewest hops", not "smallest total weight" — a longer hop-count path of weight 1 edges can beat a direct edge of weight 100;
3. **Greedily picking the cheapest edge at each step**: Locally optimal is not globally optimal; a tempting cheap edge right now may force expensive detours later.

In 1956, Edsger W. Dijkstra needed a demonstration problem without sorting for the new ARMAC computer and designed the algorithm in a café (published in 1959, never patented). His key insight was placing greediness in the right spot: don't be greedy on **edges**, be greedy on **nodes** — always settle the unvisited node closest to the source next.

## Core Idea

The entire derivation rests on just two operations.

**Relaxation (`relax`)**: For an edge `u→v` with weight `w`, if `dist[u] + w < dist[v]`, update `dist[v]` to `dist[u] + w` — "going to `v` via `u` is shorter, so take `u` instead." `dist` is the "best known upper bound on shortest distance so far"; it only ever decreases.

**Settling (`settle`)**: Maintain two sets: settled nodes `S` and unsettled nodes `Q`. In each step, pick the node `u` in `Q` with the smallest `dist`, declare `dist[u]` final, move `u` into `S`, and relax all outgoing edges of `u`. Repeat until `Q` is empty.

**Why is it safe to settle `u`?** Non-negative weights + proof by contradiction. Suppose when settling `u`, there exists a shorter path `P: s→…→u` with total weight `< dist[u]`. `P` must cross the boundary between `S` and `Q` via some edge `x→y` (`x` settled, `y` unsettled). When `x` was settled, all its outgoing edges were relaxed, so `dist[y] ≤ dist[x] + w(x, y)`. Moreover, the prefix of `P` up to `x` is no shorter than `dist[x]`, and the remainder of `P` (from `x→y` onward) has non-negative total weight, giving `dist[y] ≤ w(P)`. Since `u` was chosen as the minimum in `Q`, `dist[u] ≤ dist[y] ≤ w(P) < dist[u]`, a contradiction. ∎

Notice the last step relies on "the remainder of `P` is non-negative" — that is precisely why Dijkstra cannot handle negative edge weights, as we will demonstrate with a counterexample below.

Mental picture: drop a pebble at the source and watch ripples spread outward ring by ring; each ring is the next batch of closest nodes being settled, reached strictly in order from nearest to farthest.

### Tracing an Example by Hand

Four-node directed graph with edges `0→1 (4)`, `0→2 (1)`, `2→1 (2)`, `1→3 (5)`, `2→3 (8)`:

```text
        4
    0 ───→ 1
    │    ↗  │
    1  2    5
    │ ↗     │
    ↓/      ↓
    2 ───→ 3
        8
```

| Round | Popped (d, u) | Action | dist |
|---|---|---|---|
| Init | — | Push source 0 | `[0, ∞, ∞, ∞]` |
| 1 | (0, 0) | Relax 0→1 to 4; 0→2 to 1 | `[0, 4, 1, ∞]` |
| 2 | (1, 2) | Relax 2→1 to 1+2=3, beating 4; 2→3 to 9 | `[0, 3, 1, 9]` |
| 3 | (3, 1) | Relax 1→3 to 3+5=8, beating 9 | `[0, 3, 1, 8]` |
| 4 | (4, 1) | 4 > dist[1]=3, stale entry, skip | unchanged |
| 5 | (8, 3) | Settle target 3, done | `[0, 3, 1, 8]` |

Three moments worth pausing on:

- **Round 2**: Node 2 settles before node 1. Node 1 is fewer hops from the source, yet farther in weighted distance — this is the fundamental difference between Dijkstra and BFS: the queue orders by distance, not hop count;
- **Round 3**: `dist[3]` drops from 9 to 8. The shortest path `0→2→1→3` is not the "cheapest edge at every step" path (taking `0→1` directly costs 4, which then forces `4+5=9`) — illustrating why edge-greedy fails while settle-greedy works;
- **Round 4**: Both `(4, 1)` and `(3, 1)` sit in the heap, so the smaller one always pops first; when the older entry pops later with `4 > dist[1]`, we discard it — this is "lazy deletion" below.

## Python Implementation

Convention: `n` nodes numbered `0..n-1`, each `(u, v, w)` in `edges` is a directed edge with weight `w ≥ 0`, returning shortest distances from `src` to every node (`inf` if unreachable):

```python
import heapq


def dijkstra(n: int, edges: list[tuple[int, int, int]], src: int) -> list[float]:
    """Heap-optimized Dijkstra: non-negative weights, returns shortest distances from src (inf if unreachable)."""
    adj: list[list[tuple[int, int]]] = [[] for _ in range(n)]
    for u, v, w in edges:
        adj[u].append((v, w))

    INF = float("inf")
    dist = [INF] * n
    dist[src] = 0
    heap = [(0, src)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:  # Lazy deletion: stale entry already superseded by a smaller value
            continue
        for v, w in adj[u]:
            if d + w < dist[v]:  # Relaxation: shorter path to v via u
                dist[v] = d + w
                heapq.heappush(heap, (d + w, v))
    return dist
```

For an undirected graph, add both `adj[u].append((v, w))` and `adj[v].append((u, w))`. For multiple sources (multi-source shortest path), push all sources into the heap with cost 0 — equivalent to connecting a zero-weight "super source".

### Layered Graph: Encoding Constraints into State — LeetCode 3970

Today's daily problem, [3970. Shortest Path With At Most K Consecutive Identical Characters](https://leetcode.com/problems/shortest-path-with-at-most-k-consecutive-identical-characters/description/): walk from `0` to `n - 1` in a directed weighted graph such that concatenating node labels along the path never yields **more than `k` consecutive identical characters**, minimizing total edge weight.

Tracking `dist` by node alone is wrong: **two paths reaching the same node can have different trailing run lengths, which changes which outgoing edges remain legal**. Expanding the state from `node` to `(node, trailing_run_length)` duplicates the graph into `k` layers while leaving the core algorithm untouched:

```python
class Solution:
    def shortestPath(self, n: int, edges: list[list[int]], labels: str, k: int) -> int:
        adj = [[] for _ in range(n)]
        for u, v, w in edges:
            adj[u].append((v, w))

        INF = float("inf")
        # dist[v][r]: minimum total edge weight to reach v with trailing run length exactly r
        dist = [[INF] * (k + 1) for _ in range(n)]
        dist[0][1] = 0
        heap = [(0, 0, 1)]
        while heap:
            d, u, r = heapq.heappop(heap)
            if d > dist[u][r]:
                continue
            if u == n - 1:
                return d  # First pop of destination is guaranteed minimum
            for v, w in adj[u]:
                nr = r + 1 if labels[v] == labels[u] else 1  # Extend if same char, reset if different
                if nr > k:
                    continue  # Would form k+1 consecutive identical chars, forbidden
                if d + w < dist[v][nr]:
                    dist[v][nr] = d + w
                    heapq.heappush(heap, (d + w, v, nr))
        return -1
```

A tiny graph shows why layering is mandatory. Let `labels = "aaba"`, `k = 2`, with edges `0→1 (1)`, `0→2 (5)`, `2→1 (1)`, `1→3 (1)`:

```text
0 ──1──→ 1 ──1──→ 3
│        ↑
5        1
│        │
└──→ 2 ──┘

Plain shortest path: 0→1→3, weight 2, label "aaa" — 3 consecutive 'a's > k=2, invalid
Layered answer:      0→2→1→3, weight 7, label "abaa" — max run "aa" is 2, valid
```

If we only keep the minimum cost per node, node 1 is monopolized by `(cost 1, run 2)`, causing edge `1→3` to look impassable and yielding the wrong result (or missing the solution). Once run length is in the state, `(1, run 2)` hits a wall while `(1, run 1)` arrives via the detour `(2, run 1)` and finishes the trip. **For extra constraints like fuel, steps, time, or consecutive runs, the playbook is identical: put the constraint into the state, replicate the graph into `k` layers, and run Dijkstra verbatim.**

## Key Implementation Details

### Push `(d, u)`, Not `(u, d)`

`heapq` compares tuples by their first element, so putting distance first ensures the closest node pops next. Ties break on node ID — pure integer comparison never raises type errors. Reversing the tuple pops by node ID and turns the algorithm into an unordered traversal.

### Lazy Deletion

Python's `heapq` lacks a `decrease-key` operation. Instead of removing old entries when relaxing, we simply push the new pair, leaving multiple versions of the same node in the heap; when popping, `d > dist[u]` spots stale ghosts and skips them. Heap size is at most `O(E)`, total cost is `O(E log E)`, and since `E < V²`, `log E` is `O(log V)`.

### Settle on Pop, Not on Push

The `d` pushed onto the heap is only an upper bound at that moment and may still be beaten later; `dist[u]` becomes final only when `(d, u)` is popped without being stale. Therefore, destination checks and answer collection must happen **after popping** — doing so on push (during relaxation) is a common bug that returns a suboptimal distance. Moreover, `dist` doubles as a visited structure: `d > dist[u]` already handles first vs. repeat pops, so no separate `visited` set is needed.

### Negative Edge Weights Are Off-Limits

Counterexample: edges `0→1 (1)`, `0→2 (5)`, `2→1 (-10)`. The true shortest path to 1 is `5 + (-10) = -5`, yet Dijkstra pops in order `0, 1, 2` — node 1 settles at `1`, and standard Dijkstra never revisits settled nodes, locking in the wrong answer `1`. Even if you allow re-pushing settled nodes, worst-case complexity degrades beyond `O((V + E) log V)`. For negative weights, use Bellman-Ford (which also detects negative cycles) or SPFA; for sparse all-pairs with negative weights, use Johnson's reweighting to make edges non-negative before running Dijkstra.

### Use Naive `O(V²)` for Dense Graphs

Using an adjacency matrix and linearly scanning for the unsettled minimum takes `O(V²)` time with shorter code. When `E` approaches `V²` (dense) or `V` is small, it beats the heap version's `O(E log V)` — at `E = V²`, the heap version pays `V² log V` while the naive one pays `V²`. Rule of thumb: heap for sparse graphs, naive scan for dense or tiny graphs.

### Implicit Graphs Need No Pre-Built Adjacency List

In grid search or state-space problems, `edges` often aren't explicit; generate neighbors on the fly when popping a node (as in LC 2577 grids or LC 3970 `(node, run_length)` states) — the graph exists solely in the transition function.

## Usage Examples

```python
edges = [(0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 5), (2, 3, 8)]

print(dijkstra(4, edges, 0))  # [0, 3, 1, 8], matching the hand-traced table

# LeetCode 3970: layered version with constraint in state
s = Solution()
print(s.shortestPath(3, [[0, 1, 1], [1, 2, 1], [0, 2, 3]], "aab", 1))  # 3: cheaper "aab" blocked, take direct edge
print(s.shortestPath(3, [[0, 1, 1], [1, 2, 1], [0, 2, 3]], "aab", 2))  # 2: relaxing k makes cheaper path valid
print(s.shortestPath(4, [[0, 1, 1], [0, 2, 5], [2, 1, 1], [1, 3, 1]], "aaba", 2))  # 7: more expensive state succeeds
```

## Test Design

Tests for 3970 (full suite in `python/questions/3970.py`) pin down four essentials: official examples, boundary cases (`start == end` and unreachable), **choosing between two states arriving at the same node**, and answer flipping when `k` is relaxed.

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples: cheap path blocked / relaxed / impossible
    assert solution.shortestPath(3, [[0, 1, 1], [1, 2, 1], [0, 2, 3]], "aab", 1) == 3
    assert solution.shortestPath(3, [[0, 1, 1], [1, 2, 1], [0, 2, 3]], "aab", 2) == 2
    assert solution.shortestPath(3, [[0, 1, 1], [1, 2, 1]], "aaa", 2) == -1
    # Edge cases: start == destination; no edges (unreachable)
    assert solution.shortestPath(1, [], "a", 1) == 0
    assert solution.shortestPath(2, [], "ab", 5) == -1
    # Core: cheap arrival (1, run 2) hits wall, detour (1, run 1) carries on; flips back to 2 when k increases
    assert solution.shortestPath(4, [[0, 1, 1], [0, 2, 5], [2, 1, 1], [1, 3, 1]], "aaba", 2) == 7
    assert solution.shortestPath(4, [[0, 1, 1], [0, 2, 5], [2, 1, 1], [1, 3, 1]], "aaba", 3) == 2
    # Parallel edges pick the better weight
    assert solution.shortestPath(2, [[0, 1, 7], [0, 1, 3]], "ab", 1) == 3
```

The `7` vs. `2` pair is the litmus test for layered-graph correctness: any buggy node-only `dist` implementation computes `2` and gets caught immediately.

## Variants and Extensions

- **Layered Graph / Extended State**: remaining fuel, steps used, remaining time, trailing run length — fold the constraint into state, replicate the graph into layers, transition across layers. LC 787 (Cheapest Flights Within K Stops), 1928 (Minimum Cost to Reach Destination in Time), and 3970 all share this pattern;
- **Minimize the Maximum Edge on a Path**: LC 1631, 778. Change relaxation to `max(dist[u], w)`, whose correctness also relies on non-negative weights;
- **Second Shortest Path**: LC 2045. Track both shortest and second-shortest distances per node and update both during relaxation;
- **Path Counting & Reconstruction**: LC 1976 accumulates path counts during relaxation; LC 3123 uses predecessor links to reconstruct the shortest-path DAG and find critical edges;
- **A\***: Given an admissible heuristic (e.g., Manhattan distance), order the heap by `f = g + h` to steer expansion toward the target — real navigation apps typically combine A* with bidirectional Dijkstra.

Related problems:

| No. | Problem | Key Idea |
|---|---|---|
| 743 | Network Delay Time | Template: run Dijkstra, take max of `dist` |
| 787 | Cheapest Flights Within K Stops | Layered graph: steps used in state |
| 882 | Reachable Nodes In Subdivided Graph | Expand subdivided edges into implicit graph |
| 1631 | Path With Minimum Effort | Replace relaxation `+` with `max` |
| 1928 | Minimum Cost to Reach Destination in Time | Layered graph: remaining time in state |
| 1976 | Number of Ways to Arrive at Destination | Dijkstra + path counting |
| 2045 | Second Minimum Time to Reach Destination | Shortest + second shortest |
| 2577 | Minimum Time to Visit a Cell In a Grid | Implicit graph + parity-adjusted pop time |
| 3123 | Find Edges in Shortest Paths | Predecessor reconstruction + critical edges |
| 3970 | Shortest Path With At Most K Consecutive Identical Characters | Layered graph: trailing run length in state (this post) |

## Complexity and Scope

Given `V` vertices and `E` edges:

- Heap-optimized: `O((V + E) log V)` time (`O(E log E)` with lazy deletion, same order on sparse graphs), `O(V + E)` space;
- Naive `O(V²)`: `O(V²)` time, `O(V²)` space (adjacency matrix), faster for dense graphs.

Division of labor across shortest-path algorithms:

| | BFS | 0-1 BFS | Dijkstra | Bellman-Ford | Floyd |
|---|---|---|---|---|---|
| Edge weights | Unweighted / equal | Only 0 and 1 | Non-negative | Arbitrary; detects negative cycles | Arbitrary |
| Problem type | Single-source | Single-source | Single-source | Single-source | All-pairs |
| Complexity | `O(V+E)` | `O(V+E)` | `O((V+E)logV)` | `O(VE)` | `O(V³)` |

Rule of thumb for choosing: BFS for unweighted graphs (simpler and faster), deque-based 0-1 BFS for 0/1 weights, Dijkstra for non-negative weights, Bellman-Ford/SPFA when negative weights exist, Floyd for all-pairs on small `V`. Dijkstra's niche is unmistakable: **single-source + non-negative weights, it is the default choice**; whenever a problem specifies `1 ≤ wi`, it is practically signaling Dijkstra.

For layered graphs, multiply by the state dimension: 3970 has `n × k` states (`5×10⁴ × 50 = 2.5×10⁶`), giving `O(E·k·log(n·k))`. Estimating total state count against the time limit before coding is always step one.

## Summary

- Dijkstra = relaxation + greedy settling: each round pops the unsettled node with smallest `dist` as final and uses its outgoing edges to tighten neighbors' upper bounds. Non-negative weights guarantee "first pop is shortest", which is the entire foundation of its greediness;
- Three frequent pitfalls: check the destination after popping (pushed values are only upper bounds), skip stale entries from lazy deletion, and switch algorithms on negative edges;
- For constrained shortest paths (fuel/steps/time/run length), the universal recipe is a layered graph: fold the constraint into the state, replicate the graph across layers, and keep the core algorithm unchanged — today's LC 3970 is its latest appearance.
