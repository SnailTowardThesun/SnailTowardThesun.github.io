---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2747: Count Zero Request Servers"
categories: LeetCode
tags: [Medium, Array, Sorting, Two Pointers, Sliding Window, Hash Table]
---

> Offline processing is a classic space-time trick in algorithms: sorting queries in a convenient order and answering them together often reduces an online O(n·q) solution down to O((n+q)·log n). Database materialized views and CDN edge precomputation rely on the exact same idea.

## Problem

LeetCode 2747. Count Zero Request Servers

Difficulty: **Medium**

You are given an integer `n` denoting the total number of servers (numbered from `1` to `n`) and a 2D integer array `logs`, where `logs[i] = [server_id, time]` denotes that the server with id `server_id` received a request at time `time`.

You are also given an integer `x` and an integer array `queries`. A server experiences extra load if it receives a request during the closed time interval `[queries[j] - x, queries[j]]`.

Return an array `answer` of length `queries.length`, where `answer[j]` is the number of servers that **did not receive any requests** during the time interval of the `j`-th query.

Constraints:

- `1 <= n <= 10^5`
- `1 <= logs.length, queries.length <= 10^5`
- `1 <= logs[i][0] <= n`, `1 <= logs[i][1] <= 10^6`
- `1 <= x <= 10^5`
- `x < queries[j] <= 10^6`

### Examples

```text
Input: n = 3, logs = [[1,3],[2,6],[1,5]], x = 5, queries = [10,11]
Output: [1,2]
Explanation:
- For query 10, the interval is [5, 10]: server 1 (t=5) and server 2 (t=6) received requests, only server 3 did not, so the answer is 1.
- For query 11, the interval is [6, 11]: only server 2 (t=6) received a request, while servers 1 and 3 did not, so the answer is 2.
```

```text
Input: n = 3, logs = [[2,4],[2,1],[1,2],[3,1]], x = 2, queries = [3,4]
Output: [0,1]
Explanation:
- For query 3, the interval is [1, 3]: all three servers received requests, so the answer is 0.
- For query 4, the interval is [2, 4]: server 1 (t=2) and server 2 (t=4) received requests, only server 3 did not, so the answer is 1.
```

## Approach

### First Transformation: Counting "Active" Is Easier Than Counting "Zero"

Directly counting "servers with zero requests in the interval" is awkward; instead, count its complement:

```text
answer[j] = n - number of distinct servers that received a request in [q-x, q]
```

The catch lies in the word "distinct": both `logs` and `queries` can be up to `10^5`, so scanning `logs` independently for each query takes `O(M·Q) = 10^10` and will TLE.

### Why Prefix Sums Don't Work Here

The first instinct for range queries is often prefix sums, but here we need a **distinct count**: if the same server has 3 log entries in the window, it still counts as 1 server. Distinct counting is not additive—splitting a window into two segments, counting each, and adding them up would double-count servers that appear in both segments. Difference arrays and prefix sums fail here, so we need another tool.

### Offline Processing + Sorting + Two-Pointer Sliding Window

The queries are not independent: if we sort `queries` along with their original indices in **non-decreasing order** (offline processing), both the left and right boundaries of `[q-x, q]` become monotonically non-decreasing—matching the exact "advance-only" shape of a sliding window:

1. Sort `logs` by timestamp; sort `queries` along with their original indices so results can be written back to their original positions.
2. The right pointer adds logs with `time <= q` into a hash table: when `cnt[server]` goes from 0 to 1, increment the active server count `busy`.
3. The left pointer removes logs with `time < q-x` from the hash table: when `cnt[server]` drops to 0, delete the key and decrement `busy`.
4. After both pointers settle, `answer = n - busy`.

Counting per server in a hash table handles deduplication naturally—multiple logs from the same server only increment `busy` once without extra checks. Monotonic sliding guarantees each log enters and leaves the window at most once, giving amortized linear work.

### Two Boundary Details

- **Closed interval endpoints**: the right pointer uses `time <= q` (including the right endpoint), and the left pointer uses `time < q-x` (keeping entries equal to the left endpoint). Together they frame the exact closed interval `[q-x, q]`.
- **Unsorted queries**: the input `queries` array is not necessarily sorted, so track original indices before sorting and write answers back to those original positions.

### Complexity Analysis

- Time Complexity: `O(M log M + Q log Q)` (dominated by the two sorts, where M and Q are the lengths of `logs` and `queries`; each pointer moves at most M steps, amortized linear).
- Space Complexity: `O(M + Q)` (hash table + sorted query indices + output array).

## Implementation

```python
class Solution:
    def countServers(self, n: int, logs: list[list[int]], x: int, queries: list[int]) -> list[int]:
        logs = sorted(logs, key=lambda log: log[1])
        order = sorted(range(len(queries)), key=lambda i: queries[i])

        cnt: dict[int, int] = {}  # server_id -> request count within the window
        busy = 0  # number of distinct servers with at least one request in the window
        ret = [0] * len(queries)

        left = right = 0
        for i in order:
            start, end = max(0, queries[i] - x), queries[i]
            # Right pointer: include logs with time <= q (closed right endpoint)
            while right < len(logs) and logs[right][1] <= end:
                server = logs[right][0]
                cnt[server] = cnt.get(server, 0) + 1
                if cnt[server] == 1:
                    busy += 1
                right += 1
            # Left pointer: evict logs with time < q-x (closed left endpoint, keep equals)
            while left < right and logs[left][1] < start:
                server = logs[left][0]
                cnt[server] -= 1
                if cnt[server] == 0:
                    busy -= 1
                    del cnt[server]
                left += 1
            ret[i] = n - busy

        return ret
```

### Code Walkthrough

- `sorted(range(len(queries)), key=...)` sorts the **indices** rather than the query values themselves, so `ret[i]` writes directly back to the original index even for out-of-order inputs.
- Updating `busy` only when a server's count crosses the 0/1 boundary (`0 -> 1` increments, `1 -> 0` decrements and deletes the key) is the standard pattern for maintaining the number of distinct elements in a window, and deleting zero-count keys keeps the hash table bounded.
- `max(0, queries[i] - x)` guards against negative left bounds—though the constraint `x < queries[j]` already guarantees non-negativity, writing it is harmless.
- Expanding the right bound must happen before shrinking the left bound: when a query jumps past a batch of logs, we first admit them and then evict any that are already older than `q-x`. Swapping the two loops would leave newly admitted expired logs un-evicted; for example, with `logs=[[1,3],[2,8]]`, `x=2`, `queries=[4,10]`, the right answer is `[1,1]`, whereas swapping the loops produces `[1,0]`.

## Test Cases

Covers both official examples, requests landing right on the left/right endpoints (closed-interval check), deduplicating multiple logs from the same server, unsorted queries, empty logs, and windows completely before or after all logs:

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official example 1 ----
    assert solution.countServers(3, [[1, 3], [2, 6], [1, 5]], 5, [10, 11]) == [1, 2]

    # ---- Official example 2 ----
    assert solution.countServers(3, [[2, 4], [2, 1], [1, 2], [3, 1]], 2, [3, 4]) == [0, 1]

    # ---- Request right on the right endpoint t = q: closed interval must include it ----
    assert solution.countServers(2, [[1, 10]], 0, [10]) == [1]

    # ---- Request right on the left endpoint t = q - x: closed interval must include it ----
    assert solution.countServers(2, [[1, 5]], 5, [10]) == [1]

    # ---- Multiple logs for the same server: deduplicated to 1 server ----
    assert solution.countServers(3, [[1, 3], [1, 4], [1, 5]], 10, [5]) == [2]

    # ---- Out-of-order queries: offline sorting still returns answers in original order ----
    assert solution.countServers(3, [[1, 3], [2, 6], [1, 5]], 5, [11, 10]) == [2, 1]

    # ---- Jumping over logs: newly admitted expired logs must be evicted in the same step ----
    assert solution.countServers(2, [[1, 3], [2, 8]], 2, [4, 10]) == [1, 1]

    # ---- No logs at all: all servers have zero requests ----
    assert solution.countServers(3, [], 2, [10, 11]) == [3, 3]

    # ---- Window completely before all logs: all servers have zero requests ----
    assert solution.countServers(2, [[1, 100]], 5, [10]) == [2]

    # ---- Window completely after all logs ----
    assert solution.countServers(2, [[1, 1]], 5, [10]) == [2]
```

## Summary

- Complementary counting: turning "zero-request servers" into `n - busy servers` reframes an awkward condition into a familiar sliding-window pattern.
- Distinct counts aren't additive, so prefix sums fail; offline sorting makes the query windows monotonic, allowing a sliding window + hash map to answer all queries in amortized linear time after sorting.
- Adjusting `busy` only when counts cross the `0/1` boundary and deleting keys at `0` is a reusable template for tracking distinct elements in a sliding window.
