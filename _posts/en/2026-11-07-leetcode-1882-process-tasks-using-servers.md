---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1882: Process Tasks Using Servers"
categories: LeetCode
tags: [Medium, Array, Heap, Priority Queue, Simulation]
---

> Discrete-event simulation (DES) never ticks second by second — it jumps straight to the next event timestamp. OS schedulers, elevator controllers, and network simulators all rely on this trick to reduce simulation cost from total elapsed time to event count.

## Problem

LeetCode 1882. Process Tasks Using Servers

Difficulty: **Medium**

You are given two **0-indexed** integer arrays `servers` and `tasks` of lengths `n` and `m` respectively. `servers[i]` is the **weight** of the `i`-th server, and `tasks[j]` is the **time** needed to process the `j`-th task in seconds. Task `j` can be processed starting at the `j`-th second at the earliest.

Tasks are assigned to servers using a task queue. For the `j`-th task, assign it to an available server:

- If there are multiple free servers, choose the one with the **smallest weight**; if there is a tie, choose the one with the **smallest index**;
- If there are no free servers, wait until a server becomes free and assign the task **as early as possible**, processing queued tasks in **increasing order of index**;
- If multiple servers become free at the same second, **multiple** tasks can be assigned to them simultaneously.

A server that is assigned task `j` at second `t` will be free again at second `t + tasks[j]` (and can immediately take a new task at that second).

Return an array `ans` of length `m`, where `ans[j]` is the index of the server assigned to the `j`-th task.

Constraints:

- `1 <= n, m <= 2 * 10^5`
- `1 <= servers[i], tasks[j] <= 2 * 10^5`

### Examples

```text
Input: servers = [3,3,2], tasks = [1,2,3,2,1,2]
Output: [2,2,0,2,1,2]
Explanation:
- At second 0, task 0 is assigned to server 2 (smallest weight 2) until second 1;
- At second 1, server 2 becomes free and takes task 1 until second 3;
- At second 2, servers 0 and 1 tie at weight 3, so task 2 goes to smaller index 0 until second 5;
- At second 5, all three servers are free, so task 5 goes to server 2 until second 7.
```

```text
Input: servers = [5,1,4,3,2], tasks = [2,1,2,4,5,2,1]
Output: [1,4,1,4,1,3,2]
Explanation:
- At second 0, task 0 is assigned to server 1 (smallest weight 1) until second 2;
- At second 2, servers 1 and 4 are free; task 2 goes to smallest-weight server 1 until second 4;
- At second 4, server 1 becomes free and takes task 4 until second 9.
```

## Approach

### Watch Out for Three Subtle Rules

Before designing the simulation, note three details that are easy to miss:

1. **Task `j` starts at second `j` at the earliest** — not necessarily at second `j`; queued tasks start later;
2. **Immediate reuse upon release** — a task started at second `t` frees its server at `t + tasks[j]`, and that server can pick up a new task at that exact second (as server 2 does at second 1 in Example 1);
3. **Batch assignment at the same timestamp** — when multiple servers finish simultaneously, multiple queued tasks can be assigned in that same second, not just one per second.

### Why Second-by-Second Simulation Fails

Both `n` and `m` reach `2 * 10^5`, and each task can take up to `2 * 10^5` seconds, stretching the timeline up to `4 * 10^10` seconds — stepping one second at a time is out of the question. Likewise, linearly scanning all servers on each task arrival takes `O(m * n)`. Both finding the best free server and waiting for the next free one must be logarithmic.

### Dual Min-Heaps + Time Jumping

Assign each heap a clear responsibility and replace waiting with jumping:

1. **Idle heap `idle`**: stores `(weight, index)`. The top is always the server with the smallest weight and, on ties, the smallest index — Python tuple ordering handles this out of the box with no custom comparator;
2. **Busy heap `busy`**: stores `(free_time, (weight, index))`. The top is always the server that finishes earliest;
3. Process tasks in index order while tracking current time `now` (first `now = max(now, j)`, since backlog can push `now` past arrival time `j`);
4. When `idle` is empty, set `now = max(now, busy[0][0])` to **jump** directly to the earliest release timestamp — skipping all empty seconds in between;
5. Pop **all** servers from `busy` with `free_time <= now` back into `idle` in a loop — batch-reclaiming every server released by `now` so queued tasks can be assigned simultaneously;
6. Pop the top of `idle` for the current task and push `(now + tasks[j], server)` onto `busy`.

Time jumping guarantees at most `O(n + m)` timestamps are ever visited (at most one jump per task), and batch reclamation ensures no simultaneously freed server is missed.

### Complexity Analysis

- Time Complexity: `O(n + m log(n + 1))` — `heapify` initializes `idle` in `O(n)`, and each task triggers one push to `busy` and at most one pop/reclaim.
- Space Complexity: `O(n)` auxiliary space for the two heaps, plus `O(m)` for the output array.

## Implementation

```python
from heapq import heapify, heappop, heappush


class Solution:
    def assignTasks(self, servers: list[int], tasks: list[int]) -> list[int]:
        ret = []
        idle = [(w, i) for i, w in enumerate(servers)]
        heapify(idle)

        busy = []
        now = 0

        for j, t in enumerate(tasks):
            now = max(now, j)
            if not idle:
                now = max(now, busy[0][0])
            # Reclaim all servers that have finished their tasks by the current time
            while busy and busy[0][0] <= now:
                bt = heappop(busy)
                heappush(idle, bt[1])

            s = heappop(idle)
            ret.append(s[1])
            heappush(busy, (now + t, s))

        return ret
```

### Code Walkthrough

- `idle` stores `(weight, index)` and `busy` stores `(free_time, (weight, index))`: delegating all ordering to nested tuples means zero custom comparison code;
- `now = max(now, j)`: no task starts before its arrival second `j`; `now` is monotonically non-decreasing and moves further ahead as queues build up;
- `if not idle: now = max(now, busy[0][0])`: fast-forwards time in `O(1)` by peeking at `busy[0]`, visiting at most `O(n + m)` timestamps in total;
- Using `while busy and busy[0][0] <= now` instead of `if` reclaims every server freed at or before `now` — essential for simultaneous multi-task assignment, otherwise the next queued task would miss an already-free server;
- Order matters: jump first, then reclaim, then assign. Assigning before reclaiming would miss servers freed at the current second.

## Test Cases

Covers both official examples plus single-server queueing, index tie-breaking, simultaneous batch release, and two large LeetCode replay cases (including the notorious "56/36 simultaneous server release" test case):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1 / Example 2 ----
    assert solution.assignTasks([3, 3, 2], [1, 2, 3, 2, 1, 2]) == [2, 2, 0, 2, 1, 2]
    assert solution.assignTasks([5, 1, 4, 3, 2], [2, 1, 2, 4, 5, 2, 1]) == [1, 4, 1, 4, 1, 3, 2]

    # ---- Single server: subsequent tasks queue up (time jumping) ----
    assert solution.assignTasks([2], [1, 2, 3]) == [0, 0, 0]

    # ---- Freed server is reusable in the exact same second ----
    assert solution.assignTasks([10, 5, 5], [1, 1]) == [1, 1]

    # ---- Two servers free simultaneously: still pick smallest index ----
    assert solution.assignTasks([4, 4], [2, 2, 2]) == [0, 1, 0]

    # ---- Wait when none free, multiple servers released together ----
    assert solution.assignTasks([1, 1], [3, 2, 1]) == [0, 1, 0]

    # ---- Prefer reusing smaller-weight server ----
    assert solution.assignTasks([3, 5], [2, 1, 1, 1, 1]) == [0, 1, 0, 0, 0]
```

The full test suite also includes two large LeetCode submission replay cases (with 60 servers and long task queues) in `LeetCode_MyAns/python/questions/1882.py`, passing via `uv run pytest questions/1882.py`.

## Summary

- The core of event-driven simulation is **time jumping**: instead of ticking every second, jump straight to the next timestamp where a server frees up, shrinking the simulated timeline from `4 * 10^10` to `O(n + m)`;
- Dual heaps separate concerns cleanly: `idle` decides *who* (weight, index) and `busy` decides *when* (release time), with nested tuples giving zero-boilerplate ordering;
- Encoding the three spec pitfalls — earliest start time, immediate reuse on release, and batch assignment at a single timestamp — directly as assertions is far cheaper than debugging a Wrong Answer after submission.
