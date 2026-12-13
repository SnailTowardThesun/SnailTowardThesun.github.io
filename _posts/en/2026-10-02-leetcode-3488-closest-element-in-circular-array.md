---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3488: Closest Equal Element Queries"
categories: LeetCode
tags: [Medium, Hash Table, Binary Search]
---

> On a circular array, the shortest distance is `min(direct distance, array length - direct distance)`. Combining a value-to-indices map with binary search solves this efficiently.

## Problem

LeetCode 3488. Closest Equal Element Queries

Difficulty: **Medium**

You are given an integer array `nums` (treated as a **circular array** where the end wraps around to the beginning) and an array `queries`. For each query `queries[i]`, which represents an index in `nums`, find the minimum distance (clockwise or counterclockwise along the circle) to another index with the **same** element value. If the value appears only once in the array, return `-1`.

### Examples

```
Input: nums = [1, 3, 1, 4, 1, 3, 2], queries = [0, 3, 5]
Output: [2, -1, 3]
Explanation:
- queries[0] = 0, nums[0] = 1: the closest 1 is at index 2, circular distance min(2, 7 - 2) = 2.
- queries[1] = 3, nums[3] = 4: appears only once, so return -1.
- queries[2] = 5, nums[5] = 3: the closest 3 is at index 1, circular distance min(4, 7 - 4) = 3.
```

## Approach

### Hash Table Grouping + Binary Search

1. **Preprocessing**: Use a hash table `container` to record all occurrence indices (in strictly increasing order) for each value.
2. **For each query index `query_pos`**:
   - Retrieve the index list `positions` for `nums[query_pos]`; if its size is `< 2`, leave the answer as `-1`.
   - Use `lower_bound` to locate `query_pos` at `current_pos` inside `positions`.
   - The candidate closest indices are the **previous** and **next** elements around `current_pos`, wrapping around to the opposite end of `positions` at the boundaries.
3. For each candidate index `pos`, compute the circular distance `min(|pos - query_pos|, n - |pos - query_pos|)` and take the minimum.

### Complexity Analysis

- **Time Complexity**: O(n) for preprocessing and O(log k) per query (where k is the frequency of that value), for a total of O(n + q log k).
- **Space Complexity**: O(n) to store all indices in the hash table.

## Implementation

```cpp
class Solution {
   public:
    vector<int> solveQueries(vector<int>& nums, vector<int>& queries) {
        vector<int> ret(queries.size(), -1);
        unordered_map<int, std::vector<int>> container;

        for (int i = 0; i < nums.size(); i++) {
            container[nums[i]].push_back(i);
        }

        int n = nums.size();
        for (auto i = 0; i < queries.size(); i++) {
            int query_pos = queries[i];
            int t = nums[query_pos];
            auto it = container.find(t);
            if (it->second.size() < 2) {
                continue;
            }

            int tmp_ret = INT_MAX;
            const auto& positions = it->second;
            auto current_pos = lower_bound(positions.begin(), positions.end(), query_pos);

            // Helper to compute the minimum circular distance
            auto calculate_min_distance = [&](int pos) {
                int dir = abs(pos - query_pos);
                int cir = n - dir;
                return min(cir, dir);
            };

            // Check the previous element
            if (current_pos != positions.begin()) {
                tmp_ret = min(tmp_ret, calculate_min_distance(*(current_pos - 1)));
            } else if (positions.size() > 1) {
                // Circular wrap-around: check the last element
                tmp_ret = min(tmp_ret, calculate_min_distance(positions.back()));
            }

            // Check the next element
            if (current_pos != positions.end() - 1) {
                tmp_ret = min(tmp_ret, calculate_min_distance(*(current_pos + 1)));
            } else if (positions.size() > 1) {
                // Circular wrap-around: check the first element
                tmp_ret = min(tmp_ret, calculate_min_distance(positions.front()));
            }

            ret[i] = tmp_ret;
        }

        return ret;
    }
};
```

### Code Walkthrough

- `container[nums[i]].push_back(i)`: Indices for the same value are appended in naturally increasing order, enabling binary search.
- `lower_bound` locates the queried index within the sorted list; checking only its immediate neighbors suffices because the closest equal element must be adjacent in index order.
- `calculate_min_distance` considers both directions along the circle: direct distance and wrap-around distance (`n - direct distance`).

## Test Cases

```cpp
TEST(Daily, 3488) {
    Solution s;
    auto nums = vector<int>{1, 3, 1, 4, 1, 3, 2};
    auto queries = vector<int>{0, 3, 5};

    auto ret = s.solveQueries(nums, queries);
    EXPECT_EQ(ret.size(), 3);
}
```

## Summary

Key techniques for this problem:

1. **Group by value**: Store each value's indices in a sorted list, turning "find the closest equal element" into "find adjacent elements in a sorted list".
2. **Binary search lookup**: `lower_bound` quickly locates the neighbor candidates around the queried index.
3. **Circular distance**: `min(|i - j|, n - |i - j|)` uniformly handles wrap-around distance.
