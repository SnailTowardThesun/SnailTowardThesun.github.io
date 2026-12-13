---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1306: Jump Game III"
categories: LeetCode
tags: [Medium, BFS, Array]
---

> Jump game problems are widely applicable in path planning and graph search algorithms. Understanding this pattern helps tackle more complex network traversal challenges.

## Problem

LeetCode 1306. Jump Game III

Difficulty: **Medium**

Given an array of non-negative integers `arr`, you are initially positioned at `start` index of the array. When you are at index `i`, you can jump to `i + arr[i]` or `i - arr[i]`, check if you can reach any index with value `0`.

Notice that you can not jump outside of the array at any time.

### Examples

```
Example 1:
Input: arr = [4,2,3,0,3,1,2], start = 5
Output: true
Explanation:
All possible ways to reach at index 3 with value 0 are:
index 5 -> index 4 -> index 1 -> index 3
index 5 -> index 6 -> index 4 -> index 1 -> index 3

Example 2:
Input: arr = [4,2,3,0,3,1,2], start = 0
Output: true
Explanation:
One possible way to reach at index 3 with value 0 is:
index 0 -> index 4 -> index 1 -> index 3

Example 3:
Input: arr = [3,0,2,1,2], start = 2
Output: false
```

## Approach

This problem can be solved using Depth-First Search (DFS) with visited-state tracking (memoization).

### Core Idea

1. **DFS Recursive Search**:
   - Start from index `start`.
   - Try jumping to `start + arr[start]` and `start - arr[start]`.
   - If an index with value `0` is reached, return `true`.
   - If an already visited index is reached, return `false`.

2. **Visited Tracking**:
   - Use a `visited` array to record indices that have already been explored.
   - This prevents revisiting nodes and avoids infinite loops.

### Walkthrough

Taking Example 1 (`arr = [4,2,3,0,3,1,2]`, `start = 5`) as an example:

```
Step 1: Initialize
visited = [false, false, false, false, false, false, false]

Step 2: Start at index 5
arr[5] = 1, can jump to 6 (5+1) or 4 (5-1)
Visit index 5, visited[5] = true
Check arr[5] = 1 != 0

Step 3: Try jumping to index 6
6 >= 7, invalid

Step 4: Try jumping to index 4
arr[4] = 3, can jump to 7 (4+3) or 1 (4-3)
Visit index 4, visited[4] = true
Check arr[4] = 3 != 0

Step 5: Jump from index 4 to index 1
arr[1] = 2, can jump to 3 (1+2) or -1 (1-2)
Visit index 1, visited[1] = true
Check arr[1] = 2 != 0

Step 6: Jump from index 1 to index 3
arr[3] = 0, target found!

Final result: true
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    bool dfs(vector<int> &arr, int start, vector<bool> &visited) {
        if (start < 0 || start >= arr.size() || visited[start]) {
            return false;
        }

        if (arr[start] == 0) {
            return true;
        }
        visited[start] = true;
        if (start + arr[start] < arr.size()) {
            if (dfs(arr, start + arr[start], visited)) {
                return true;
            }
        }

        if (start - arr[start] < arr.size() && start - arr[start] >= 0) {
            if (dfs(arr, start - arr[start], visited)) {
                return true;
            }
        }

        return false;
    }

    bool canReach(vector<int> &arr, int start) {
        vector<bool> visited(arr.size(), false);
        return dfs(arr, start, visited);
    }
};
```
{% endraw %}

### Code Walkthrough

1. **`dfs` function**:
   - Parameters: the array `arr`, current index `start`, and `visited` marker array.
   - Base case: return `false` if `start` is out of bounds or already visited.
   - Target check: return `true` if `arr[start] == 0`.
   - Mark visited: mark the current index as visited.
   - Recursive search: try jumping both right (`start + arr[start]`) and left (`start - arr[start]`).

2. **`canReach` function**:
   - Initialize the `visited` array.
   - Invoke `dfs` to start the search.

### Complexity Analysis

- **Time Complexity**: O(n), since each index is visited at most once.
- **Space Complexity**: O(n), for the `visited` array and the recursion stack.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1306) {
    Solution s;

    // Test case 1
    auto arr1 = vector<int>{4, 2, 3, 0, 3, 1, 2};
    EXPECT_TRUE(s.canReach(arr1, 5));

    // Test case 2
    auto arr2 = vector<int>{4, 2, 3, 0, 3, 1, 2};
    EXPECT_TRUE(s.canReach(arr2, 0));

    // Test case 3
    auto arr3 = vector<int>{3, 0, 2, 1, 2};
    EXPECT_FALSE(s.canReach(arr3, 2));
}
```
{% endraw %}

## Summary

This is the third problem in the Jump Game series. Unlike the previous two, it allows jumping in both left and right directions. The key is using a `visited` array to prevent revisiting indices and getting stuck in infinite cycles. DFS with visited tracking is a classic approach for solving reachability problems of this kind.
