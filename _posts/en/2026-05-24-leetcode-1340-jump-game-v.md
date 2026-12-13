---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1340: Jump Game V"
categories: LeetCode
tags: [Hard, Array, Dynamic Programming]
---

> The Jump Game series consists of classic dynamic programming problems. This problem introduces height constraints that increase its complexity, making a clear understanding of the jump rules essential.

## Problem

LeetCode 1340. Jump Game V

Difficulty: **Hard**

Given an array of integers `arr` and an integer `d`. In one step you can jump from index `i` to index:
- `i + x` where `i + x < arr.length` and `0 < x <= d`
- `i - x` where `i - x >= 0` and `0 < x <= d`

In addition, you can only jump from index `i` to index `j` if `arr[i] > arr[j]` and `arr[i] > arr[k]` for all indices `k` between `i` and `j` (more formally `min(i, j) < k < max(i, j)`).

You can choose any index of the array and start jumping. Return the maximum number of indices you can visit.

### Examples

```
Example 1:
Input: arr = [6,4,14,6,8,13,9,7,10,6,12], d = 2
Output: 4
Explanation: You can start at index 10. You can jump 10 -> 8 -> 6 -> 7.

Example 2:
Input: arr = [3,3,3,3,3], d = 3
Output: 1
Explanation: You can start at any index. You always cannot jump to any index.

Example 3:
Input: arr = [7,6,5,4,3,2,1], d = 1
Output: 7
Explanation: Start at index 0. You can visit all the indices.
```

## Approach

### Memoized Search + Dynamic Programming

The key to this problem is understanding the jump rules:
1. You can only jump to positions strictly shorter than the current position
2. There cannot be any obstacle at least as tall as the current position in between

### Core Idea

1. **State Definition**: `dfs(i)` represents the maximum number of indices reachable when starting from index `i`
2. **State Transition**: Enumerate all valid jump targets `j` and update the maximum
3. **Jump Conditions**:
   - Distance constraint: `|i - j| <= d`
   - Height constraint: `arr[i] > arr[j]`
   - Obstacle constraint: No index between `i` and `j` has a value greater than or equal to `arr[i]`
4. **Memoization**: Use a `memo` array to avoid redundant computations

### Step-by-Step Walkthrough

Take `arr = [6,4,14,6,8,13,9,7,10,6,12], d = 2` as an example:

```
Starting at index 10 (value=6):
- Left: index 9 (value=10) >= 6, cannot jump
- Right: out of bounds / blocked, cannot jump
- dfs(10) = 1

Starting at index 8 (value=13):
- Left: index 7 (value=7) < 13, can jump
- Right: index 9 (value=10) < 13, can jump
- dfs(8) = max(dfs(7), dfs(9)) + 1

Eventually the longest path is found: 10 -> 8 -> 6 -> 7
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int maxJumps(vector<int>& arr, int d) {
        int n = static_cast<int>(arr.size());
        vector<int> memo(n, -1);
        int result = 0;
        
        for (int i = 0; i < n; ++i) {
            result = max(result, dfs(arr, memo, d, i, n));
        }
        
        return result;
    }
    
private:
    int dfs(vector<int>& arr, vector<int>& memo, int d, int pos, int n) {
        if (memo[pos] != -1) {
            return memo[pos];
        }
        
        int maxLen = 1;
        
        // Jump left
        for (int i = pos - 1; i >= max(0, pos - d); --i) {
            if (arr[i] >= arr[pos]) {
                break;  // Hit an obstacle, stop
            }
            maxLen = max(maxLen, dfs(arr, memo, d, i, n) + 1);
        }
        
        // Jump right
        for (int i = pos + 1; i <= min(n - 1, pos + d); ++i) {
            if (arr[i] >= arr[pos]) {
                break;  // Hit an obstacle, stop
            }
            maxLen = max(maxLen, dfs(arr, memo, d, i, n) + 1);
        }
        
        memo[pos] = maxLen;
        return maxLen;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Initialization**: Create a `memo` array initialized to `-1`
2. **Try All Starting Indices**: Attempt jumping from every index `i`
3. **Memoized Search**:
   - Return immediately if the result for `pos` has already been computed
   - Otherwise, search outward in both left and right directions up to distance `d`
   - Stop immediately (`break`) upon encountering an obstacle (`arr[i] >= arr[pos]`)
4. **Update Answer**: Track the maximum number of visited indices across all starting positions

### Complexity Analysis

- **Time Complexity**: O(n * d), since each position is computed at most once and each computation takes O(d) time
- **Space Complexity**: O(n), for the memoization array and recursion stack

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1340) {
    Solution s;

    vector<int> arr1{6, 4, 14, 6, 8, 13, 9, 7, 10, 6, 12};
    EXPECT_EQ(s.maxJumps(arr1, 2), 4);

    vector<int> arr2{3, 3, 3, 3, 3};
    EXPECT_EQ(s.maxJumps(arr2, 3), 1);

    vector<int> arr3{7, 6, 5, 4, 3, 2, 1};
    EXPECT_EQ(s.maxJumps(arr3, 1), 7);

    vector<int> arr4{1};
    EXPECT_EQ(s.maxJumps(arr4, 1), 1);
}
```
{% endraw %}

## Summary

The key to this problem is understanding the jump rules and implementing memoized search cleanly:

1. **Jump Rules**: You can only jump to shorter positions with no taller or equal obstacles in between
2. **Memoized Search**: Avoids redundant subproblem calculations and keeps runtime efficient
3. **Obstacle Handling**: Break out of the loop as soon as an obstacle is reached instead of continuing further

This problem is a variant in the Jump Game series that adds height restrictions. Using memoized DFS, we can solve it cleanly and efficiently once the obstacle stopping condition is handled properly.
