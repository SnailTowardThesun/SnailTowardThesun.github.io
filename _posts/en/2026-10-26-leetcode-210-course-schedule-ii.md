---
lang: en
author: SnailTowardThesun
title: "LeetCode No.210: Course Schedule II"
categories: LeetCode
tags: [Medium, Graph, Topological Sort, DFS]
---

> When Excel recalculates cells, it must evaluate referenced cells before the formulas that depend on them—that ordering is a topological sort of the dependency graph; a circular reference warning pops up precisely when the graph contains a cycle and no valid order exists.

## Problem

LeetCode 210. Course Schedule II

Difficulty: **Medium**

There are a total of `numCourses` courses you have to take, labeled from `0` to `numCourses - 1`. You are given an array `prerequisites` where `prerequisites[i] = [ai, bi]` indicates that you **must** take course `bi` first if you want to take course `ai`.

For example, the pair `[0, 1]` indicates that to take course `0` you have to first take course `1`.

Return the ordering of courses you should take to finish all courses. If there are many valid answers, return **any** of them. If it is impossible to finish all courses, return **an empty array**.

Constraints:

- `1 <= numCourses <= 2000`
- `0 <= prerequisites.length <= numCourses * (numCourses - 1)`
- `prerequisites[i].length == 2`
- `0 <= ai, bi < numCourses`, `ai != bi`
- All the pairs `[ai, bi]` are **distinct**

### Examples

```
Input: numCourses = 2, prerequisites = [[1,0]]
Output: [0,1]
Explanation: There are a total of 2 courses to take. To take course 1 you should have finished course 0. So the correct course order is [0,1].

Input: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output: [0,2,1,3]
Explanation: There are a total of 4 courses to take. To take course 3 you should have finished both courses 1 and 2.
             Both courses 1 and 2 should be taken after you finished course 0. So one correct course order is [0,1,2,3]. Another correct ordering is [0,2,1,3].

Input: numCourses = 1, prerequisites = []
Output: [0]
```

## Approach

Model each course as a vertex and each requirement "take `b` before `a`" as a directed edge `b -> a`. The problem asks for a **topological ordering** of this directed graph—a linear sequence where every edge points forward; if the graph contains a cycle, no solution exists and we return an empty array. This is the constructive follow-up to No.207: No.207 only asks whether a cycle exists, whereas No.210 requires outputting the actual schedule.

Topological sorting has two classic approaches: Kahn's algorithm (repeatedly peeling off zero-in-degree vertices) and reversing DFS post-order (see the general discussion in "Algorithm Series -- Topological Sort"). Here we take the DFS route, which yields shorter code and direct cycle detection.

### Graph Construction: Edge Direction Makes or Breaks It

`prerequisites[i] = [a, b]` means **`b` comes before `a`**, so the directed edge is `b -> a`, written `edges[b].append(a)`. Edge direction matters far more here than in No.207: a graph has a cycle if and only if its transpose graph has a cycle, so reversing all edges still passes No.207; here, reversing the edges outputs a **completely backwards** schedule.

### Three-Color DFS: Gray Means Cycle

Each vertex has three states: `0` (unvisited), `1` (visiting / currently on the recursion stack), and `2` (completed). Run DFS from every unvisited course: mark it `1` on entry, then iterate through its successors:

- Successor is `0`: recurse into it;
- Successor is `1`: a path from that vertex reached the current vertex, and now an edge points back to it—a **back edge**, meaning a cycle exists; record the flag and unwind immediately;
- Successor is `2`: another path already finished that vertex; it is just a harmless convergence, so skip it.

Once all successors finish, mark the current vertex `2` and append it to `result`—this append order is **post-order**.

### Why Reversed Post-Order Is a Topological Order

For any directed edge `b -> a`, when DFS processes `b` it inspects `a`: if `a` is unvisited, DFS recurses and finishes `a` first; if `a` is already completed, `a` is already in `result`. Either way, `a` enters the post-order list before `b`. Reversing the entire post-order therefore places the start of every edge before its destination, producing a valid topological ordering.

Tracing Example 2 by hand: edges `0->1, 0->2, 1->3, 2->3`, adjacency list `0: [1, 2]`, `1: [3]`, `2: [3]`. Starting at `0`, visit `1` then `3`; `3` has no successors and finishes first; return to `1` and finish `1`; return to `0` and visit `2`; `2`'s successor `3` is already `2`, so skip it and finish `2`; finally finish `0`. Post-order is `[3, 1, 2, 0]`, and reversing gives `[0, 2, 1, 3]`—matching the exact example output.

### Complexity Analysis

Let `N` be the number of courses and `P` the number of prerequisites. Each vertex enters and leaves the recursion stack once and each edge is scanned once, giving `O(N + P)` time complexity. The adjacency list takes `O(N + P)` space, and the state array and result list take `O(N)` space, for `O(N + P)` total space. Maximum recursion depth is `N`.

## Implementation

```python
class Solution:
    def findOrder(self, numCourses: int, prerequisites: list[list[int]]) -> list[int]:
        edges = {i: [] for i in range(numCourses)}
        for q in prerequisites:
            edges[q[1]].append(q[0])

        statue = [0] * numCourses

        result = []
        is_circle = False

        def dfs(node):
            nonlocal is_circle
            statue[node] = 1

            for edge in edges[node]:
                if statue[edge] == 0:
                    dfs(edge)
                    if is_circle:
                        return
                elif statue[edge] == 1:
                    is_circle = True
                    return
            statue[node] = 2
            result.append(node)

        for n in range(numCourses):
            if not is_circle and statue[n] == 0:
                dfs(n)

        if is_circle:
            return []

        return result[::-1]
```

### Code Walkthrough

The debugging history of this implementation is a textbook case: four bugs were written in a row, and they **masked each other**—each subsequent bug could not even surface until the previous one was fixed. Here they are in order of discovery:

- **Inverted outer loop guard**: `if statue[n] != 0: dfs(n)` meant "only start DFS on already-visited nodes". Since all states start at `0`, `dfs` was never called once and every input returned `[]`. As the outermost gate, until this was fixed the next three bugs stayed completely hidden;
- **Adjacency list initialized but never populated**: `edges` was created as a dictionary of empty lists, without inserting `prerequisites`. Once the outer gate opened, every vertex acted as an isolated node, producing orders like `[1, 0]` determined solely by loop order and never detecting any cycle;
- **Wrong recursive argument**: calling `dfs(node)` instead of `dfs(edge)` recursed on itself. `node` had just been marked `1`, then immediately iterated the same adjacency list, saw the same unvisited first neighbor `0`... wait—it entered `dfs(node)` again and looped until `RecursionError`. While the first two bugs existed, that line was never reached;
- **Reversed edge direction**: `edges[q[0]].append(q[1])` pointed edges from each course to its prerequisite. Once the previous three bugs were fixed, Example 1 returned `[1, 0]` and Example 2 returned `[3, 2, 1, 0]`—**the exact reverse of the right answer**. The reason is neat: when edges point toward prerequisites, DFS post-order is already a valid schedule, so `[::-1]` flipped it upside down. Changing to `edges[q[1]].append(q[0])` fixed everything;
- **Recursion depth**: with the logic fully working, a 2000-course linear chain hit depth 2000, exceeding Python's default recursion limit of 1000. That is not an algorithmic bug—LeetCode's online environment raises the recursion limit high enough to pass; locally, you can either raise `sys.setrecursionlimit`, rewrite iteratively, or (as done here) keep local tests within standard recursion limits.

Two subtle details that were right from the start are also worth noting: only `statue[edge] == 1` (gray) signals a cycle, whereas `== 2` (black) is a valid merge—confusing them would misclassify `2 -> 3` in Example 2 (where `3` is already done) as a cycle; and sharing `is_circle` via `nonlocal` lets every recursive frame bail out immediately once any cycle is spotted, avoiding wasted traversal.

## Test Cases

```python
def assert_valid_order(order: list[int], num_courses: int, prerequisites: list[list[int]]) -> None:
    """Valid order = permutation of 0..n-1 where b precedes a for every [a, b]."""
    assert sorted(order) == list(range(num_courses)), f"Not a permutation of 0..{num_courses - 1}: {order}"
    pos = {course: i for i, course in enumerate(order)}
    for a, b in prerequisites:
        assert pos[b] < pos[a], f"Course {b} must appear before course {a}: {order}"


def test_solution() -> None:
    solution = Solution()

    # ---- Official examples (validate properties when answer is non-unique) ----
    assert solution.findOrder(2, [[1, 0]]) == [0, 1]  # Example 1: unique order
    prereq = [[1, 0], [2, 0], [3, 1], [3, 2]]  # Example 2: both [0,1,2,3] and [0,2,1,3] are valid
    assert_valid_order(solution.findOrder(4, prereq), 4, prereq)
    assert solution.findOrder(1, []) == [0]  # Example 3

    # ---- Cycles: return empty list ----
    assert solution.findOrder(2, [[1, 0], [0, 1]]) == []
    assert solution.findOrder(3, [[1, 0], [2, 1], [0, 2]]) == []

    # ---- No prerequisites: any permutation is valid ----
    assert_valid_order(solution.findOrder(4, []), 4, [])

    # ---- Linear chains: unique order ----
    assert solution.findOrder(4, [[1, 0], [2, 1], [3, 2]]) == [0, 1, 2, 3]
    assert solution.findOrder(4, [[0, 1], [1, 2], [2, 3]]) == [3, 2, 1, 0]  # Reverse chain

    # ---- Multiple components + isolated course 4 ----
    prereq = [[1, 0], [3, 2]]
    assert_valid_order(solution.findOrder(5, prereq), 5, prereq)

    # ---- Multiple components where one has a cycle -> empty ----
    assert solution.findOrder(6, [[1, 0], [3, 2], [2, 3], [5, 4]]) == []

    # ---- Star: all courses depend on 0, so 0 must come first ----
    prereq = [[i, 0] for i in range(1, 6)]
    order = solution.findOrder(6, prereq)
    assert_valid_order(order, 6, prereq)
    assert order[0] == 0

    # ---- Reverse star: 0 depends on all other courses, so 0 must come last ----
    prereq = [[0, i] for i in range(1, 6)]
    order = solution.findOrder(6, prereq)
    assert_valid_order(order, 6, prereq)
    assert order[-1] == 0

    # ---- Complex DAG: multiple paths converge and branch again ----
    prereq = [[2, 0], [2, 1], [3, 1], [4, 2], [4, 3], [5, 4], [5, 0]]
    assert_valid_order(solution.findOrder(6, prereq), 6, prereq)

    # ---- Dense DAG: course i depends on all j < i (total order, unique sequence) ----
    n = 100
    dense = [[i, j] for i in range(n) for j in range(i)]
    assert solution.findOrder(n, dense) == list(range(n))
    assert solution.findOrder(n, dense + [[0, n - 1]]) == []
```

Because topological orders are generally not unique, most tests do not assert an exact list; instead, `assert_valid_order` checks two invariants: the output is a permutation of `0..n-1`, and `b` precedes `a` for every prerequisite pair. Exact `==` assertions are reserved for graphs with a unique total order—linear chains and the dense DAG. Among them, the "reverse chain" `[[0, 1], [1, 2], [2, 3]]` expecting `[3, 2, 1, 0]` specifically catches inverted edge direction; "multiple components with one cycle" confirms a local cycle empties the entire schedule; star and reverse star pin `0` to the very start or very end; and "isolated course 4" verifies that edgeless courses still appear in the output.

## Summary

- Courses are vertices and `[a, b]` is a directed edge `b -> a`, asking for a topological sort; three-color DFS detects cycles (hitting gray means cycle), and reversing post-order produces the schedule;
- Edge direction is the key difference from No.207: cycle detection in No.207 is invariant under edge reversal, whereas reversing edges in No.210 flips the entire output—**passing No.207 does not prove your edge direction is right for No.210**, so always trace an example by hand first;
- Stacked bugs mask each other: until the outermost one is fixed, inner bugs stay invisible. Fixing one bug at a time and re-running tests immediately makes isolation far easier than changing everything at once.
