---
lang: en
author: SnailTowardThesun
title: "LeetCode No.274: H-Index"
categories: LeetCode
tags: [Medium, Array, Sorting]
---

> After sorting in ascending order, there are `n - i` papers from index `i` onward. As soon as `citations[i] >= n - i`, the h-index is at least `n - i`—and the first such position gives the maximum `h`.

## Problem

LeetCode 274. H-Index

Difficulty: **Medium**

Given an array of integers `citations` where `citations[i]` is the number of citations a researcher received for their `i`-th paper, return the researcher's h-index—the maximum `h` such that at least `h` papers have each been cited at least `h` times.

### Examples

```
Input: citations = [3,0,6,1,5]
Output: 3 (3 papers have at least 3 citations each)

Input: citations = [1,3,1]
Output: 1
```

## Approach

### Sort and Scan

1. Sort `citations` in ascending order.
2. At index `i`, the number of papers in the suffix is `target = n - i`.
3. If `citations[i] >= target`, all `target` papers from `i` onward have at least `target` citations (since the array is sorted ascending), so return `target`.
4. Scanning `i` from left to right guarantees the first valid `target` is the maximum possible (since `target` decreases as `i` increases).

A counting-sort variant achieves O(n) time by tallying citation counts and accumulating paper counts from high to low.

### Complexity Analysis

- **Time Complexity**: O(n log n).
- **Space Complexity**: O(1) (excluding sorting recursion stack).

## Implementation

```cpp
class Solution {
public:
    int hIndex(vector<int>& citations) {
        int n = citations.size();
        sort(citations.begin(), citations.end());
        for (int i = 0; i < n; i++) {
            int target = n - i;
            if (citations[i] >= target) return target;
        }
        return 0;
    }
};
```

### Code Walkthrough

- In the counting-sort approach, any paper with more than `n` citations can be capped into bucket `n` (citations exceeding the total paper count do not increase `h`).

## Test Cases

```cpp
TEST(TOP150, No274_HIndex) {
    Solution solution;
    vector<int> citations{3, 0, 6, 1, 5};
    EXPECT_EQ(3, solution.hIndex(citations));
}
```

## Summary

1. Sorting aligns the citation threshold with the number of qualifying papers;
2. The first position encountered from left to right that satisfies the condition yields the maximum `h`;
3. Use counting/bucket sort when linear time is desired.

## Supplement: Top 150 C++ Implementation

Below is the implementation from the current Top 150 source code, synced to `cplusplus/questions/274.cpp`.

{% raw %}
```cpp
#include <algorithm>
#include <vector>

using namespace std;

class Solution {
   public:
    int hIndex(vector<int>& citations) {
        int n = int(citations.size());
        sort(citations.begin(), citations.end());
        for (int i = 0; i < n; i++) {
            int target = n - i;
            if (citations[i] >= target) {
                return target;
            }
        }
        return 0;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from the earlier version above, this section reflects the current version.
- Key comments from the source code (if any) are preserved to make it easy to cross-reference variable meanings and boundary handling.
