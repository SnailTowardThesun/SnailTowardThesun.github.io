---
lang: en
author: SnailTowardThesun
title: "LeetCode No.134: Gas Station"
categories: LeetCode
tags: [Medium, Array, Greedy]
---

> If starting from `i` runs out of gas at `j`, no station in `[i, j]` can serve as a valid starting point—this "skip the entire failed interval" property guarantees linear time.

## Problem

LeetCode 134. Gas Station

Difficulty: **Medium**

There are `n` gas stations along a circular route, where `gas[i]` is the amount of gas available at station `i` and `cost[i]` is the fuel needed to travel to the next station. You have a car with an unlimited gas tank and start with an empty tank. If a solution exists, it is guaranteed to be unique; return the starting station's index, or `-1` otherwise.

### Examples

```
Input: gas = [1,2,3,4,5], cost = [3,4,5,1,2]
Output: 3

Input: gas = [2,3,4], cost = [3,4,3]
Output: -1
```

## Approach

### Circular Simulation + Failed-Interval Skipping

1. Starting from candidate station `i`, accumulate `tmp_total` (total gas added) and `tmp_cost` (total gas consumed) station by station; fail immediately if accumulated gas ever drops below accumulated cost.
2. If all `n` stations are traversed and total gas is sufficient, return `i`.
3. When failing after `j` steps, advance directly via `i += j + 1`: no intermediate station `k` in this range can succeed (reaching `k` from `i` left a non-negative surplus and still failed, so starting at `k` with an empty tank would run out even sooner).
4. If no valid starting station is found after the loop finishes, return `-1`.

### Complexity Analysis

- **Time Complexity**: O(n), since failed intervals are skipped as a whole and every station is simulated at most a constant number of times.
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int n = gas.size();
        for (int i = 0; i < n; ) {
            int tmp_total = 0, tmp_cost = 0;
            int j = 0;
            for (; j < n; j++) {
                tmp_total += gas[(j + i) % n];
                tmp_cost += cost[(j + i) % n];
                if (tmp_total < tmp_cost) break;
            }

            if (j == n && tmp_total >= tmp_cost) return i;
            i += j + 1;
        }
        return -1;
    }
};
```

### Code Walkthrough

- Index `(j + i) % n` simulates the circular route starting at `i`.
- The cumulative check runs at every station, so running short mid-route (not just at the end) counts as failure.

## Test Cases

```cpp
TEST(TOP150, No134_CanCompleteCircuit) {
    Solution solution;

    vector<int> gas{1, 2, 3, 4, 5, 5, 70};
    vector<int> cost{2, 3, 4, 3, 9, 6, 2};
    EXPECT_EQ(6, solution.canCompleteCircuit(gas, cost));

    vector<int> gas1{1, 2, 3, 4, 5};
    vector<int> cost1{3, 4, 5, 1, 2};
    EXPECT_EQ(3, solution.canCompleteCircuit(gas1, cost1));

    vector<int> gas3{2, 2};
    vector<int> cost3{2, 2};
    EXPECT_EQ(0, solution.canCompleteCircuit(gas3, cost3));  // Reaching 0 gas mid-route is valid
}
```

## Summary

1. Accumulate gas and cost station by station; fail as soon as the tank goes negative;
2. No station inside a failed interval can be a valid start, so skipping the entire interval ensures O(n);
3. A classic alternative checks total gas versus total cost first, then locates the start in a single pass.

## Appendix: Top 150 C++ Implementation

Below is the current Top 150 source implementation, synced to `cplusplus/questions/134.cpp`.

{% raw %}
```cpp
#include <climits>
#include <vector>

using namespace std;

class Solution {
   public:
    int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
        int n = gas.size();
        for (auto i = 0; i < n;) {
            int tmp_total = 0;
            int tmp_cost = 0;
            int j = 0;
            for (; j < n; j++) {
                tmp_total += gas[(j + i) % n];
                tmp_cost += cost[(j + i) % n];

                if (tmp_total < tmp_cost) {
                    break;
                }
            }

            if (j == n && tmp_total >= tmp_cost) {
                return i;
            }

            i += j + 1;
        }
        return -1;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation stays aligned with the Top 150 source; if it differs from the earlier version above, treat this section as the current reference.
- Key comments from the source (if any) are preserved for checking variable meanings and edge-case handling.
