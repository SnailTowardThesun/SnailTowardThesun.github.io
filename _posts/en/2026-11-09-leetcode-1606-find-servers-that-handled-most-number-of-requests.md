---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1606: Find Servers That Handled Most Number of Requests"
categories: LeetCode
tags: [Hard, Array, Heap, Simulation]
---

> Round-robin with circular search is one of the simplest load-balancing strategies, closely related to Nginx's round-robin. The clever trick here is **ID relocation**: adjusting the key when returning a server to the idle min-heap lets the heap remember where the circular scan starts, resolving the wrap-around lookup in a single pop.

## Problem

LeetCode 1606. Find Servers That Handled Most Number of Requests

Difficulty: **Hard**

You have `k` servers numbered from `0` to `k - 1` that are being used to handle multiple requests simultaneously. Each server has infinite computational capacity, but **cannot handle more than one request at a time**. The requests are assigned to servers according to a specific algorithm:

- The `i`-th (0-indexed) request arrives;
- If all servers are busy, the request is dropped (not handled at all);
- If the `(i % k)`-th server is available, assign the request to that server;
- Otherwise, assign the request to the next available server (wrapping around the list of servers and starting from `0` if necessary).

You are given a **strictly increasing** array `arrival` of positive integers, where `arrival[i]` is the arrival time of the `i`-th request, and another array `load`, where `load[i]` is the load of the `i`-th request (the time it takes to complete). Return a list containing the IDs (0-indexed) of the **busiest server(s)** (in ascending order of ID), where the busiest server handled the most requests.

Constraints:

- `1 <= k <= 10^5`
- `1 <= arrival.length == load.length <= 10^5`
- `1 <= arrival[i], load[i] <= 10^9`
- `arrival` is strictly increasing

### Examples

```text
Input: k = 3, arrival = [1,2,3,4,5], load = [5,2,3,3,3]
Output: [1]
Explanation: Requests 0, 1, and 2 are handled by servers 0, 1, and 2 respectively. When request 3 arrives, server 1 is free and handles it (2 total). When request 4 arrives, all servers are busy so it is dropped. Server 1 is the busiest.
```

```text
Input: k = 3, arrival = [1,2,3,4,8,9,10], load = [5,2,10,3,1,2,2]
Output: [1]
```

## Approach

### Why Naive Simulation Fails

Testing servers sequentially starting from `i % k` can scan the entire ring in the worst case: `O(k)` per request, or `O(n·k)` total—unacceptable for `n = k = 10^5`. There are two bottlenecks: **finding the first free server in circular order** and **finding the earliest server to finish**—both point to heaps.

### Dual Min-Heaps + ID Relocation

1. **Busy heap `busy`**: a min-heap ordered by `(finish_time, server_id)`. When request `i` arrives at `arrival[i]`, pop all servers with finish time `<= arrival[i]` and return them to the idle heap;
2. **Key trick — ID relocation**: when returning server `j`, do not push `j` directly; instead push `i + (j - i) % k`—the smallest integer `>= i` that is congruent to `j (mod k)`. The ordering of keys in `idle` then matches the exact circular search order starting from `i % k`, and popping the top and taking `% k` recovers the real server ID;
3. If `idle` is empty, drop the request; otherwise pop the top, push `(arrival[i] + load[i], j)` onto `busy`, and increment the server's request count;
4. Finally, find the maximum request count and return all server IDs achieving it. When `k > n`, each request gets its own idle server, so `0..n-1` all tie and can be returned immediately.

Why not just use a min-heap of raw IDs? Because the **starting point of the circular search shifts with `i`**: for example, if `{0, 2}` are idle and `i % k = 2`, the right answer is server 2 (the starting point itself), whereas a min-heap of raw IDs would pick 0. After relocation, server 2 gets key `i + 0` and server 0 gets key `i + (0 - i) % k > i`, so server 2 naturally sits at the heap top.

Existing keys in `idle` never need recomputing each round: before handling request `i`, every key lies in `[i, i + k - 1]`. Since server IDs are distinct, at most one key equals `i`; after popping the minimum key (or if `idle` was empty when dropping), every remaining key is at least `i + 1`, preserving the invariant for the next round.

### Walkthrough of Example 1 (k = 3)

- Request 0 (`t=1`, load 5): `idle = {0,1,2}` pops 0; server 0 busy until `t=6`;
- Request 1 (`t=2`): pops 1; busy until `t=4`;
- Request 2 (`t=3`): pops 2; busy until `t=6`;
- Request 3 (`t=4`): server 1 finishes at `t=4` and returns with relocated key `3 + (1-3) % 3 = 4`; pop key 4 -> ID 1, busy until `t=7`;
- Request 4 (`t=5`): none finished (0 and 2 both finish at 6), `idle` is empty, dropped;
- Counts `[1, 2, 1]`, answer `[1]`.

### Complexity Analysis

- Time Complexity: `O((n + k) log k)` — each server enters and leaves each heap at most once per request;
- Space Complexity: `O(k)` for the two heaps and the count array (`busy` holds at most `k` items simultaneously).

## Implementation

The C++ and Python solutions align line-for-line. The only semantic difference is modulo on negative numbers: Python's `%` returns a non-negative remainder, whereas C++ truncates toward zero, requiring an explicit `+ k` adjustment. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt1606-cpp" name="lt1606" checked>
  <input type="radio" id="lt1606-py" name="lt1606">
  <div class="lang-tab-nav">
    <label for="lt1606-cpp">C++</label>
    <label for="lt1606-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    vector<int> busiestServers(int k, vector<int>& arrival, vector<int>& load) {
        int n = arrival.size();
        vector<int> ret;
        // Special case: more servers than requests; each request gets one server, 0..n-1 all tie
        if (k > n) {
            for (int i = 0; i < n; i++) {
                ret.emplace_back(i);
            }
            return ret;
        }

        // Idle heap: stores "relocated" IDs so top is the first idle server in circular search
        priority_queue<int, vector<int>, greater<int>> idle;
        for (int i = 0; i < k; i++) {
            idle.push(i);
        }

        // Busy heap: (finish time, server ID); top is the earliest to become free
        priority_queue<vector<int>, vector<vector<int>>, greater<vector<int>>> busy;
        vector<int> cnt(k, 0);

        for (int i = 0; i < n; i++) {
            int time = arrival[i];
            int duration = load[i];

            // Return all servers that finished before or at the arrival of this request
            while (!busy.empty() && busy.top()[0] <= time) {
                auto item = busy.top();
                busy.pop();
                // Relocate to the smallest value >= i and congruent to j (mod k)
                // C++ modulo on negative numbers needs +k then %k adjustment
                idle.push(i + ((item[1] - i) % k + k) % k);
            }

            if (idle.empty()) {
                continue;  // All busy; drop this request
            }

            int j = idle.top() % k;  // Recover actual server ID
            idle.pop();
            busy.push(vector<int>{time + duration, j});
            cnt[j] += 1;
        }

        int mm = *max_element(cnt.begin(), cnt.end());
        for (int i = 0; i < k; i++) {
            if (cnt[i] == mm) {
                ret.emplace_back(i);
            }
        }
        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
from heapq import heappop, heappush


class Solution:
    def busiestServers(self, k: int, arrival: list[int], load: list[int]) -> list[int]:
        # Special case: more servers than requests; 0..n-1 all tie
        if k > len(arrival):
            return list(range(len(arrival)))

        idle = list(range(k))  # Idle heap: stores "relocated" IDs
        busy = []              # Busy heap: (finish time, server ID)
        cnt = [0] * k

        for i, (t, d) in enumerate(zip(arrival, load)):
            while busy and busy[0][0] <= t:       # Return finished servers
                _, j = heappop(busy)
                heappush(idle, i + (j - i) % k)   # Relocated key (Python % is non-negative)

            if not idle:
                continue                          # All busy; drop this request

            j = heappop(idle) % k                 # Recover actual server ID
            heappush(busy, (t + d, j))
            cnt[j] += 1

        mm = max(cnt)
        return [i for i in range(k) if cnt[i] == mm]
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **ID relocation is the heart of the solution**: encoding "circular search starting from `i % k`" into the key—turning a returned server `j` into the smallest integer `>= i` congruent to `j`—aligns key order with circular scan order, reducing the `O(k)` scan to a single heap pop;
- **The C++ version** must write `((j - i) % k + k) % k`: C++/Java `%` truncates toward zero, so negative `j - i` yields values in `(-k, 0]`, producing stale keys `< i` that break circular order (the regression test catches this specifically: writing `i + j % k` wrongly returns `[2]`);
- Clear division of labor between the two heaps: `busy` orders by `(finish_time, id)` to pop the earliest available server, while `idle` orders by relocated key to pop the first circular match;
- The `k > n` check is a simple short-circuit optimization: each request occupies its own server, so the answer is necessarily `[0..n-1]`;
- Maximum finish time is `2 * 10^9 < INT_MAX`, safely fitting in `int`.

## Test Cases

Covers the four official examples, one regression case (catching wrong key relocation), and two boundary cases (more servers than requests, single server serially handling all requests):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: server 1 handles 2 requests ----
    assert solution.busiestServers(3, [1, 2, 3, 4, 5], [5, 2, 3, 3, 3]) == [1]

    # ---- Official Example 2: at request 3, server 0 just finished and wraps to handle it ----
    assert solution.busiestServers(3, [1, 2, 3, 4], [1, 2, 1, 2]) == [0]

    # ---- Official Example 3: all three handle 1 request each, all tie ----
    assert solution.busiestServers(3, [1, 2, 3], [10, 12, 11]) == [0, 1, 2]

    # ---- Official Example 4: server 1 handles 4 requests ----
    assert solution.busiestServers(3, [1, 2, 3, 4, 8, 9, 10], [5, 2, 10, 3, 1, 2, 2]) == [1]

    # ---- Regression: failing to relocate idle IDs via (j - i) % k wrongly returns [2] ----
    assert solution.busiestServers(3, [1, 2, 3, 4, 8], [1, 5, 5, 1, 1]) == [0, 1]

    # ---- Boundary: more servers than requests ----
    assert solution.busiestServers(5, [1, 2], [3, 4]) == [0, 1]

    # ---- Boundary: single server handles all requests serially ----
    assert solution.busiestServers(1, [1, 2], [1, 1]) == [0]
```

On the C++ side, `TEST(Daily, 1606)` asserts the same 7 test cases and passes `./tests --gtest_filter='Daily.1606*'`.

## Summary

- "Circular search for the first idle server" can be encoded into the idle heap key via ID relocation `i + (j - i) % k`, pairing with the busy heap to reduce per-request assignment to `O(log k)`;
- Watch modulo semantics across languages: Python's non-negative `%` works out of the box, while C++/Java's truncated `%` requires `+ k` adjustment;
- Weak assertions (such as checking `size == 1` only) let logic bugs slip through; exact-value regression tests are essential to lock down the correctness of ID relocation.
