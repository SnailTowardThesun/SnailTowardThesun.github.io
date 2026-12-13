---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2515: Shortest Distance to Target String in a Circular Array"
categories: LeetCode
tags: [Easy, String, Simulation]
---

> The shortest distance between two indices in a circular array is `min(clockwise distance, counterclockwise distance)`, i.e., `min(|i - j|, n - |i - j|)`.

## Problem

LeetCode 2515. Shortest Distance to Target String in a Circular Array

Difficulty: **Easy**

You are given a **0-indexed** circular string array `words`, a string `target`, and an integer `startIndex`. A circular array means the end of the array connects back to the beginning. Find the shortest distance from `startIndex` to reach the string `target`. If `target` does not exist in `words`, return `-1`.

Distance is defined as the minimum number of steps needed to move from `startIndex` to an index holding `target`, moving either clockwise or counterclockwise.

### Examples

```
Example 1:
Input: words = ["hsdqinnoha","mqhskgeqzr","zemkwvqrww","zemkwvqrww","daljcrktje",
                "fghofclnwp","djwdworyka","cxfpybanhd","fghofclnwp","fghofclnwp"],
       target = "zemkwvqrww", startIndex = 8
Output: 4
Explanation: target appears at indices 2 and 3. Starting from index 8:
- To index 2: 4 steps clockwise (8→9→0→1→2), 6 steps counterclockwise → 4.
- To index 3: 5 steps clockwise, 5 steps counterclockwise → 5.
The minimum distance is 4.
```

## Approach

### Collect Target Indices + Minimize Circular Distance

1. Scan `words` and collect all indices equal to `target` into `poss`.
2. If `poss` is empty, return `-1`.
3. For each target index `pos`, compute the circular distance `min(|pos - startIndex|, n - |pos - startIndex|)`.
4. Return the minimum among all distances.

### Complexity Analysis

- **Time Complexity**: O(n) — one pass to collect target positions, then one pass over those positions.
- **Space Complexity**: O(k), where `k` is the number of occurrences of `target`.

## Implementation

```cpp
class Solution {
   public:
    int closestTarget(vector<string>& words, string target, int startIndex) {
        vector<int> poss;
        for (int i = 0; i < words.size(); ++i) {
            if (words[i] == target) {
                poss.push_back(i);
            }
        }

        if (poss.empty()) {
            return -1;
        }

        int ret = INT_MAX;
        int n = words.size();
        for (auto pos : poss) {
            int direct_dist = abs(pos - startIndex);
            int circular_dist = n - direct_dist;
            int tmp = min(direct_dist, circular_dist);
            ret = min(ret, tmp);
        }

        return ret;
    }
};
```

### Code Walkthrough

- `direct_dist = abs(pos - startIndex)`: the direct distance along one direction.
- `circular_dist = n - direct_dist`: the wrap-around distance in the opposite direction.
- Taking `min` of the two gives the shortest circular distance.

## Test Cases

```cpp
TEST(Daily, 2515) {
    Solution s;
    auto words = vector<string>{"hsdqinnoha", "mqhskgeqzr", "zemkwvqrww", "zemkwvqrww", "daljcrktje",
                                "fghofclnwp", "djwdworyka", "cxfpybanhd", "fghofclnwp", "fghofclnwp"};
    auto target = "zemkwvqrww";
    auto startIndex = 8;

    auto ret = s.closestTarget(words, target, startIndex);
    EXPECT_EQ(ret, 4);
}
```

## Summary

This is a foundational circular-array distance problem centered around a single formula:

`shortest circular distance = min(|i - j|, n - |i - j|)`

Keep this formula in mind and any shortest-distance problem on a circular array becomes straightforward.
