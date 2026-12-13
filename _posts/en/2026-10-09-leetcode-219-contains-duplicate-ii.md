---
lang: en
author: SnailTowardThesun
title: "LeetCode No.219: Contains Duplicate II"
categories: LeetCode
tags: [Easy, Array, Hash Table, Sliding Window]
---

> Detecting "nearby duplicates" serves as a simplified model for fraud-control systems spotting repeated actions within a short window, where flattening via a hash table is a standard technique.

## Problem

LeetCode 219. Contains Duplicate II

Difficulty: **Easy**

Given an integer array `nums` and an integer `k`, return `true` if there are two **distinct indices** `i` and `j` in the array such that `nums[i] == nums[j]` and `abs(i - j) <= k`. Otherwise, return `false`.

### Examples

```
Input: nums = [1,2,3,1], k = 3
Output: true

Input: nums = [1,0,1,1], k = 1
Output: true

Input: nums = [1,2,3,1,2,3], k = 2
Output: false
```

## Approach

### Hash Table Tracking the Most Recent Index

The naive approach uses nested loops to enumerate all index pairs, taking O(n²) time, which is unacceptable for large inputs. A hash table turns the inner lookup into O(1):

1. Use a hash map `container` to store **the most recent index where each value appeared**.
2. Traverse the array; if the current value is already in the map:
   - Compute the difference between the current index and the recorded index.
   - If the difference <= k -> found a valid duplicate pair, return `true`.
   - If the difference > k -> update the value's recorded index in the map to the current index.

**Why is keeping only the most recent index enough?** If the distance between an older index and the current index already exceeds k, its distance to any later element will only be larger—it can never participate in a valid pair and can be safely discarded.

Tracing `[1,2,3,1,2,3], k = 2`: the second `1` (index 3) is 3 > 2 away from the first `1` (index 0), so update the record; the second `2` (index 4) is 3 > 2 away from index 1, so update... After finishing the scan without a hit, return `false`.

### Complexity Analysis

- **Time Complexity**: O(n), processing each element once with amortized O(1) hash operations.
- **Space Complexity**: O(n), as the hash table stores at most n distinct values.

## Implementation

```cpp
class Solution {
   public:
    bool containsNearbyDuplicate(vector<int> &nums, int k) {
        unordered_map<int, int> container;
        for (auto i = 0; i < nums.size(); i++) {
            if (container.find(nums[i]) != container.end()) {
                auto diff = abs(i - container[nums[i]]);
                if (diff <= k) {
                    return true;
                }
            }
            container[nums[i]] = i;
        }

        return false;
    }
};
```

### Code Walkthrough

- **Return immediately on hit**: Short-circuit and return as soon as the first pair satisfying `diff <= k` is found, skipping the rest.
- **Unconditional overwrite**: Regardless of whether the difference meets the threshold, the current index is written back to the hash map—guaranteeing the map always holds the "most recent" index with uniform, branch-free logic.
- **Using `abs` for distance**: Since we scan strictly from left to right, `i - container[nums[i]]` is always positive; `abs` is defensive programming.

## Test Cases

```cpp
TEST(top150, 219) {
    Solution s;
    // Classic case: distance 3 <= k = 3
    vector<int> nums{1, 2, 3, 1};
    auto k = 3;
    auto ret = s.containsNearbyDuplicate(nums, k);
    EXPECT_TRUE(ret);
}
```

## Summary

1. Store "value -> most recent index" in a hash map, reducing the inner check to O(1) lookup.
2. Overwrite the old index when the distance exceeds k, since the older index can never form a valid pair later.
3. Single-pass O(n) time and O(n) space.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source, synced to `cplusplus/questions/219.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    bool containsNearbyDuplicate(vector<int>& nums, int k) {
        unordered_map<int, int> container;
        for (auto i = 0; i < nums.size(); i++) {
            if (container.find(nums[i]) != container.end()) {
                auto diff = abs(i - container[nums[i]]);
                if (diff <= k) {
                    return true;
                }
            }
            container[nums[i]] = i;
        }

        return false;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from earlier snippets above, treat this section as the canonical version.
- Key comments from the source (if any) are preserved to help cross-reference variable meanings and edge-case handling.
