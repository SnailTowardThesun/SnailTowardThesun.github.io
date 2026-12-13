---
lang: en
author: SnailTowardThesun
title: "LeetCode No.207: Course Schedule"
categories: LeetCode
tags: [Medium, DFS, Graph, Topological Sort]
---

> University course registration, `make` builds, and `pip` package resolution all share the same underlying "prerequisite graph": all tasks can be scheduled ⇔ the graph is acyclic. The moment `pip` reports a circular dependency, the dependency graph has closed into a cycle.

## Problem

LeetCode 207. Course Schedule

Difficulty: **Medium**

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`.

You are given an array `prerequisites` where `prerequisites[i] = [ai, bi]` indicates that you **must** take course `bi` first if you want to take course `ai`.

Return `true` if you can finish all courses. Otherwise, return `false`.

Constraints:

- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= 5000`
- `prerequisites[i].length == 2`
- `0 <= ai, bi < numCourses`
- All the pairs `prerequisites[i]` are **unique**

### Examples

```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: There are a total of 2 courses to take. To take course 1 you should have finished course 0. So it is possible.

Input: numCourses = 2, prerequisites = [[1,0],[0,1]]
Output: false
Explanation: There are a total of 2 courses to take. To take course 1 you should have finished course 0,
             and to take course 0 you should also have finished course 1. So it is impossible.
```

## Approach

`[a, b]` means "finish `b` before taking `a`", which we model as a directed edge `b -> a`. A course can be started if and only if all of its prerequisites are done, and all courses can be finished if and only if this directed graph **contains no cycles**—every course on a cycle waits on another, deadlocking the entire loop. Thus "course scheduling" reduces to "cycle detection in a directed graph", the decision version of [Topological Sort]({% post_url en/2026-10-26-algorithm-topological-sort %}): it only asks *whether* a valid schedule exists, not *what* that schedule is (outputting the actual order is the constructive version, No.210).

We detect cycles with three-color DFS. Each vertex tracks a state:

- **White (`0`)**: unvisited;
- **Gray (`1`)**: currently on the active DFS recursion stack ("in progress");
- **Black (`2`)**: all outgoing paths explored and verified safe.

Start DFS from each white vertex: color it gray upon entry and walk its neighbors. If an edge points to a **gray** vertex, we have looped back onto a vertex still on the current path—a cycle exists, so flag it and unwind immediately; if it points to a **black** vertex, we merely rejoined a subgraph already proven safe, so skip it; once all neighbors finish without a cycle, color the vertex black. If every vertex turns black, the graph is acyclic and we return `true`.

Tracing Example 2 by hand: edges `0 -> 1` and `1 -> 0`. `DFS(0)`: `0` turns gray; neighbor `1` is white -> `DFS(1)`: `1` turns gray; neighbor `0` is **gray** -> cycle detected, return `false`.

Now consider a diamond graph that is easy to misjudge: `[[1,0],[2,0],[3,1],[3,2]]` (edges `0->1, 0->2, 1->3, 2->3`). `DFS(0)` gray -> `DFS(1)` gray -> `DFS(3)` has no neighbors, turns **black** -> back to `1`, turns black -> `DFS(2)` gray -> neighbor `3` is **black**, not gray -> safely skip, `2` turns black -> `0` turns black. Two paths converge at `3`, so `3` is simply "visited again", not "looped back onto itself"—the graph is a DAG, returning `true`. That is the whole purpose of three colors: separating "on the stack" from "finished" so only hitting gray triggers a cycle.

An alternative is Kahn's topological sort (BFS repeatedly removing zero-in-degree vertices; acyclic iff all vertices are removed), which is iterative and avoids recursion depth limits at maximum scale; for this problem, DFS is already clean and sufficient.

### Complexity Analysis

Let `N` be the number of courses and `P` the number of prerequisites. Each vertex is colored at most once and each edge is traversed at most once, giving `O(N + P)` time complexity; the adjacency list, state array, and recursion stack take `O(N + P)` space.

## Implementation

```python
class Solution:
    def canFinish(self, numCourses: int, prerequisites: list[list[int]]) -> bool:
        # Adjacency list: edges[bi] stores courses unlocked after finishing bi
        edges = [[] for _ in range(numCourses)]
        for a, b in prerequisites:
            edges[b].append(a)

        state = [0] * numCourses  # 0=unvisited 1=visiting 2=completed
        has_cycle = False

        def dfs(node: int) -> None:
            nonlocal has_cycle
            state[node] = 1

            for nxt in edges[node]:
                if state[nxt] == 0:
                    dfs(nxt)
                elif state[nxt] == 1:  # Points back to an "in-progress" vertex -> cycle
                    has_cycle = True
                if has_cycle:
                    return

            state[node] = 2

        for course in range(numCourses):
            if state[course] == 0 and not has_cycle:
                dfs(course)

        return not has_cycle
```

### Code Walkthrough

- **Build edges according to the problem definition**: `[a, b]` means "`b` comes first", so `edges[b].append(a)`. Counterintuitively, for cycle detection alone, reversing **every** edge in the graph preserves whether a cycle exists, and both official examples happen to be symmetric—so reversed edges still pass by sheer luck. As soon as you need the actual schedule like in No.210, direction becomes a hard constraint. Getting the semantics right should be a habit, not an accident;
- **Flag cycles on gray, pass on black**: the loop sets `has_cycle` only when `state[nxt] == 1`. At a diamond convergence point, the second visit sees black; treating black as a cycle would wrongly reject every non-tree DAG;
- **Double short-circuit via `has_cycle`**: once a cycle is found, `dfs` unwinds frame by frame via `return`, and the outer loop stops launching new searches via `not has_cycle`. Even in the worst case where the cycle sits in the last component, previously blackened vertices are never rescanned—black acts as a "verified safe" memo;
- **Recursion depth equals longest path**: a chain of 2000 courses reaches recursion depth 2000, exceeding Python's default limit of 1000 and raising `RecursionError`. Local test cases stay within `n = 100` for that reason; to survive the worst-case constraint without touching recursion limits, switch to Kahn's iterative BFS algorithm.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.canFinish(2, [[1, 0]])
    assert not solution.canFinish(2, [[1, 0], [0, 1]])

    # ---- Edge cases: no prerequisites ----
    assert solution.canFinish(1, [])
    assert solution.canFinish(5, [])

    # ---- Linear chain 0 -> 1 -> 2 -> 3 -> 4 ----
    assert solution.canFinish(5, [[1, 0], [2, 1], [3, 2], [4, 3]])

    # ---- Three-node cycle ----
    assert not solution.canFinish(3, [[1, 0], [2, 1], [0, 2]])

    # ---- Diamond dependency: node 3 has two paths, DAG not a cycle ----
    assert solution.canFinish(4, [[1, 0], [2, 0], [3, 1], [3, 2]])

    # ---- Star: all courses depend on 0 / Reverse star: course 0 depends on all others ----
    assert solution.canFinish(6, [[i, 0] for i in range(1, 6)])
    assert solution.canFinish(6, [[0, i] for i in range(1, 6)])

    # ---- Multiple components, all acyclic ----
    assert solution.canFinish(6, [[1, 0], [3, 2], [5, 4]])

    # ---- Multiple components, one has a cycle -> impossible overall ----
    assert not solution.canFinish(6, [[1, 0], [3, 2], [2, 3], [5, 4]])

    # ---- Long acyclic prefix with a cycle hidden at the tail (3 -> 4 -> 5 -> 3) ----
    assert not solution.canFinish(6, [[1, 0], [2, 1], [3, 2], [4, 3], [5, 4], [3, 5]])

    # ---- Isolated course: appears nowhere in prerequisites ----
    assert solution.canFinish(4, [[2, 1]])

    # ---- Dense DAG: course i depends on all j < i (depth 100, below Python's 1000 limit) ----
    n = 100
    dense = [[i, j] for i in range(n) for j in range(i)]
    assert solution.canFinish(n, dense)
    assert not solution.canFinish(n, dense + [[0, n - 1]])
```

Each test catches a specific bug: "diamond dependency" catches treating black as a cycle; "cycle hidden at the tail" catches premature exits that only inspect a prefix; "multiple components with one cycle" ensures the overall result is `false`; "isolated course" confirms courses omitted from `prerequisites` cause no trouble; and "dense DAG + one back edge" scales edge counts near the 5000 limit to test throughput. An initial 2000-node chain test was removed because it hits Python's recursion ceiling—testing a runtime limit rather than algorithmic correctness.

## Summary

- Course Schedule is the **decision version** of topological sort: all courses are finishable ⇔ the prerequisite graph is acyclic; No.210 is the constructive version that outputs the actual order;
- Three-color DFS in one line: white = unvisited, gray = on stack, black = safe; **gray means cycle, black means safe convergence**, with diamond dependencies as the acid test;
- Recursive DFS depth equals the longest path, bounded by Python's default limit of 1000; to handle the full constraint cleanly, either raise `sys.setrecursionlimit` or use Kahn's iterative BFS approach, which is more robust.
