---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3970: Shortest Path With At Most K Consecutive Identical Characters"
categories: LeetCode
tags: [Medium, Graph, Shortest Path, Dijkstra, Layered Graph]
---

> There is a universal pattern for shortest paths with extra constraints—layered graphs: fold the constraint dimension into the state and run Dijkstra as usual. Flight stopover limits, free transfers, and here the trailing run length of identical characters are all instances of the same trick: expanding the state space to preserve correctness.

## Problem

LeetCode 3970. Shortest Path With At Most K Consecutive Identical Characters

Difficulty: **Medium**

You are given a **directed weighted** graph with `n` nodes (numbered `0` to `n - 1`), where `edges[i] = [ui, vi, wi]` represents a directed edge from `ui` to `vi` with weight `wi`. You are also given a string `labels` of length `n` (`labels[i]` is the character label of node `i`) and an integer `k`.

Walking from node `0` to node `n - 1`, concatenate the labels of all nodes along the path in order; the resulting string must have **no more than `k` consecutive identical characters** anywhere. Return the minimum total edge weight of such a valid path, or `-1` if no valid path exists.

Constraints:

- `1 <= n == labels.length <= 5 * 10^4`
- `0 <= edges.length <= 5 * 10^4`
- `0 <= ui, vi <= n - 1` and `ui != vi`
- `1 <= wi <= 10^4`
- `labels` consists of lowercase English letters
- `1 <= k <= 50`

### Examples

```text
Input: n = 3, edges = [[0,1,1],[1,2,1],[0,2,3]], labels = "aab", k = 1
Output: 3
Explanation: 0→1→2 has total weight only 2, but concatenating labels gives "aab" with 2 consecutive 'a's, exceeding k=1;
             we can only take 0→2 directly (weight 3), whose label "ab" has at most 1 consecutive character.
```

```text
Input: n = 3, edges = [[0,1,1],[1,2,1],[0,2,3]], labels = "aab", k = 2
Output: 2
Explanation: 0→1→2 has label "aab" with 2 consecutive 'a's, which does not exceed k=2; total weight is 1+1=2.
```

```text
Input: n = 3, edges = [[0,1,1],[1,2,1]], labels = "aaa", k = 2
Output: -1
Explanation: The only path 0→1→2 has label "aaa" with 3 consecutive 'a's, so no valid path exists.
```

## Approach

### Step 1: Why Plain Dijkstra Fails

If we run Dijkstra using only the node as state, we keep only the shortest path reaching each node. However, in this problem, **different paths arriving at the same node can end with different trailing run lengths of identical characters, which determines which outgoing edges remain usable**. A "cheap arrival whose run length is maxed out" may hit a dead end, while an "expensive arrival whose run length resets to 1" can make it through.

Consider a concrete example (`labels = "aaba"`, `k = 2`):

```text
0 --1--> 1 --1--> 3        node 0: 'a', node 1: 'a', node 2: 'b', node 3: 'a'
|         ^
5         1
+--2------+
```

- Direct `0→1` (weight 1): label `"aa"`, trailing run length 2 (already at limit); taking `1→3` produces 3 consecutive `'a'`s, invalid;
- Detour `0→2→1` (weight 5+1=6): arriving at 1 gives label `"ab"`, trailing run length 1; taking `1→3` gives `"aba"` + `'a'` → trailing run 2, valid, total weight 7.

A node-only Dijkstra treats `0→1` (weight 1) as optimal for node 1, then finds `1→3` unusable, wrongly declaring the valid overall solution impossible. **Conclusion: the trailing consecutive run length must be part of the state.**

### Step 2: Layered Graph — Folding the Constraint into the State

Define the state as `(node v, r)`, where `r` is the length of the trailing run ending with `labels[v]` when reaching `v`, ranging from `1..k`. This is equivalent to duplicating the original graph into `k` layers, where `v` in layer `r` means "standing at `v` with a trailing run length of `r`".

Transitions along an edge `u→v` (weight `w`) from state `(u, r)`:

- `labels[v] == labels[u]`: the run extends, so the new run length is `r + 1`; if `r + 1 > k`, this edge cannot be traversed from the current state;
- `labels[v] != labels[u]`: the character change breaks the run, so the new run length resets to `1`.

The start state `(0, 1)` has cost 0 (when `n == 1`, the start is also the destination, answer 0). Since all edge weights satisfy `wi >= 1` (strictly positive), Dijkstra's greedy property holds: **the cost when any state at destination `n - 1` is popped from the heap for the first time is the answer**; if the heap empties without reaching `n - 1`, return `-1`.

### Step 3: An Easily Overlooked Property — Paths Need Not Be Simple

Walks in the layered graph **are allowed to revisit nodes**. This is not a relaxation—it is essential: sometimes taking a cycle through a different character to break a run is the only valid way forward.

```text
labels = "aaba", k = 2
0 --1--> 1 --1--> 3
          ^     |
          |     | (1→3 weight 1)
          1     |
          2 <---+  ... actual edges: 0→1(1), 1→2(1), 2→1(1), 1→3(1)
```

The only **simple** path is `0→1→3`, whose label `"aaa"` has run length 3 and violates `k = 2`—enumerating only simple paths would wrongly return `-1`. Yet the walk `0→1→2→1→3` revisits node 1, giving label `"aabaa"` with max run length 2, which is valid with total weight 4. State-based Dijkstra on a layered graph naturally supports revisiting nodes without any special cases.

### Walkthrough: Tracing Official Example 1 by Hand

`edges = [[0,1,1],[1,2,1],[0,2,3]]`, `labels = "aab"`, `k = 1`:

1. Start at `(0, 1)` with cost 0 (label `"a"`, run length 1);
2. Relax `0→1` (`labels[1] == labels[0] == 'a'`): new run length 2 > `k=1`, **edge forbidden**; relax `0→2` (switches to `'b'`): new run length 1, cost 3, push `(2, 1)` to heap;
3. Only `(2,1)@3` is in the heap; when popped, `2 == n - 1`, return 3.

If `k = 2`: in step 2, `0→1` becomes valid, pushing `(1, 2)@1`; then relaxing `1→2` (switches to `'b'`) yields `(2, 1)@2`, which pops before `(2,1)@3` and returns 2—matching Example 2.

### Complexity Analysis

- Time Complexity: `O(E·k·log(n·k))` — there are `n·k` states (`5e4 × 50 = 2.5e6`), and each edge is relaxed at most once per trailing run length;
- Space Complexity: `O(n·k + E)`.

## Implementation

```python
import heapq
from math import inf


class Solution:
    def shortestPath(self, n: int, edges: list[list[int]], labels: str, k: int) -> int:
        graph = [[] for _ in range(n)]
        for x, y, w in edges:
            graph[x].append((y, w))

        dis = [[inf] * (k + 1) for _ in range(n)]
        dis[0][1] = 0  # Record start state before pushing so cycles returning to 0 won't re-relax it
        h = [(0, 0, 1)]
        while h:
            d, x, cnt = heapq.heappop(h)
            if x == n - 1:
                return d
            if d > dis[x][cnt]:
                continue
            for y, w in graph[x]:
                new_cnt = 1 if labels[y] != labels[x] else cnt + 1
                new_dis = d + w
                if new_cnt <= k and new_dis < dis[y][new_cnt]:
                    dis[y][new_cnt] = new_dis
                    heapq.heappush(h, (new_dis, y, new_cnt))

        return -1
```

### Code Walkthrough

- `dis[v]` is a 1D array of length `k + 1` (index 0 unused), where `dis[v][r]` stores the minimum cost to reach `v` with trailing run length `r` — the `k` parallel states of a node never overwrite one another;
- Placing `if x == n - 1: return d` **before** the stale-entry check is safe: the heap is ordered by cost, so the freshest entry for a state is always popped before any stale entry, meaning we return long before a stale entry for `n - 1` could appear;
- `new_cnt = 1 if labels[y] != labels[x] else cnt + 1` handles both transitions ("extend same character, reset on different character") in one line, and `new_cnt <= k` filters out invalid transitions before pushing;
- Setting `dis[0][1] = 0` before pushing prevents any cycle back to node 0 from re-relaxing the start state (since any cycle cost is strictly positive), removing the need for special-case start handling;
- Lazy deletion (`d > dis[x][cnt]`) allows stale entries to remain in the heap without needing a decrease-key or delete operation.

## Test Cases

Covers official examples, single-node graphs, unreachable targets, reversed edges, parallel edges, upper-bound weights, `k`-flipping optimal paths, and non-simple paths (taking a cycle). Expected values on random small graphs were cross-checked with both an independent reference implementation and bounded full-walk enumeration:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.shortestPath(3, [[0, 1, 1], [1, 2, 1], [0, 2, 3]], "aab", 1) == 3  # Cheaper path blocked by constraint
    assert solution.shortestPath(3, [[0, 1, 1], [1, 2, 1], [0, 2, 3]], "aab", 2) == 2  # Cheaper path becomes valid once k increases
    assert solution.shortestPath(3, [[0, 1, 1], [1, 2, 1]], "aaa", 2) == -1  # Only path "aaa" has run 3 > 2
    # Edge cases: start == destination / completely unreachable
    assert solution.shortestPath(1, [], "a", 1) == 0
    assert solution.shortestPath(2, [], "ab", 5) == -1
    # Core case: why run length must be in the state — cheap arrival at node 1 is maxed out, expensive detour succeeds
    # 0→1 is cheap (cost 1) with "aa" run 2, so 1→3 would make 3 'a's; 0→2→1 resets run to 1 to allow final 'a'
    assert solution.shortestPath(4, [[0, 1, 1], [0, 2, 5], [2, 1, 1], [1, 3, 1]], "aaba", 2) == 7
    assert solution.shortestPath(4, [[0, 1, 1], [0, 2, 5], [2, 1, 1], [1, 3, 1]], "aaba", 3) == 2  # "aaa" allowed
    # Break run via a different character when run is full
    assert solution.shortestPath(4, [[0, 1, 1], [1, 2, 1], [0, 2, 3], [2, 3, 1]], "aaab", 2) == 4  # "aa" full, detour via b
    assert solution.shortestPath(4, [[0, 1, 1], [1, 2, 1], [0, 2, 3], [2, 3, 1]], "aaab", 3) == 3  # Direct 0→1→2→3
    # Parallel edges pick the cheaper one (parallel edges allowed, Dijkstra handles naturally)
    assert solution.shortestPath(2, [[0, 1, 7], [0, 1, 3]], "ab", 1) == 3
    # Maximum edge weight does not affect correctness
    assert solution.shortestPath(3, [[0, 1, 10000], [1, 2, 10000]], "abc", 50) == 20000
    # Directed edge trap: only 1→0 exists, cannot reach 1 from 0 (adjacency list built u→v)
    assert solution.shortestPath(2, [[1, 0, 1]], "ab", 5) == -1
    # Non-simple path: optimal 0→1→2→1→3 (weight 4) revisits node 1, using 'b' in cycle to break a,a,a;
    # Simple-path-only solutions wrongly return -1 — layered Dijkstra supports revisits naturally
    assert solution.shortestPath(4, [[0, 1, 1], [1, 2, 1], [2, 1, 1], [1, 3, 1]], "aaba", 2) == 4
    # Random small graphs (cross-checked against independent reference + bounded full-walk enumeration)
    assert (
        solution.shortestPath(
            6, [[1, 0, 2], [1, 5, 9], [3, 4, 9], [0, 5, 4], [5, 2, 2], [0, 4, 8], [0, 4, 2]], "bbccab", 3
        )
        == 4
    )
    assert (
        solution.shortestPath(
            4, [[1, 3, 7], [1, 3, 1], [0, 3, 1], [2, 3, 2], [2, 3, 1], [3, 0, 3], [2, 0, 1]], "bbbc", 1
        )
        == 1
    )
    assert (
        solution.shortestPath(
            4, [[1, 0, 1], [1, 0, 8], [0, 3, 8], [0, 1, 4], [2, 1, 2], [1, 0, 1], [1, 3, 7]], "bcbc", 1
        )
        == 8
    )
```

## Summary

- Node-only shortest paths fail under path-carried constraints: different trailing run lengths arriving at the same node lead to different feasible continuations, so the constraint dimension must be folded into the state — a layered graph with `(node, run_length)` is the standard solution;
- Returning on the first pop of the destination is optimal: positive weights guarantee heap order yields the minimum, and putting the early exit before the stale check is also safe because stale entries always pop after fresh ones;
- Never assume paths must be simple: taking a cycle through a different character to break a run can be the only valid path (as in the `aaba` cycle case above), which state-based Dijkstra handles naturally while simple-path enumeration misses.
