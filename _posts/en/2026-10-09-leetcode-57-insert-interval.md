---
lang: en
author: SnailTowardThesun
title: "LeetCode No.57: Insert Interval"
categories: LeetCode
tags: [Medium, Array, Sorting]
---

> Interval insertion is a core operation in calendar applications—schedule merging and flight-slot conflict detection both rely on efficient interval handling.

## Problem

LeetCode 57. Insert Interval

Difficulty: **Medium**

You are given an array of **non-overlapping** intervals `intervals` where `intervals[i] = [start_i, end_i]` represent the start and the end of the `i`-th interval and `intervals` is sorted in ascending order by `start_i`. You are also given an interval `newInterval = [start, end]` that represents the start and end of another interval.

Insert `newInterval` into `intervals` such that `intervals` is still sorted in ascending order by `start_i` and `intervals` still does not have any overlapping intervals (merge overlapping intervals if necessary). Return `intervals` after the insertion.

### Examples

{% raw %}
```
Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
Explanation: New interval [2,5] overlaps with [1,3], so they merge into [1,5].

Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
Explanation: New interval [4,8] overlaps with [3,5],[6,7],[8,10], so they merge into [3,10].
```
{% endraw %}

## Approach

### Locate Overlapping Range + Three-Part Assembly

After insertion, the result splits into three parts: **intervals before the overlap, the merged interval, and intervals after the overlap**. The only tricky part is locating the exact index range of intervals that overlap with `newInterval`.

Two intervals `[a, b]` and `[s, e]` overlap if and only if `a <= e && s <= b`.

1. **Defensive sort**: Sort by start endpoint first to guarantee order (even though the problem already guarantees sorted input).
2. **Locate `begin`**: Scan from left to right for the first interval whose `end > newInterval_start`, and record its index as `begin`.
3. **Locate `end`**: Record the last interval whose `start < newInterval_end` as `end`.
4. **Assemble three parts**: Copy intervals before `begin` verbatim; merge the overlapping range with `newInterval` by taking the minimum start among overlapping intervals and the maximum of the overlapping end and `newInterval_end`; copy intervals after `end` verbatim.

Tracing Example 2: `[4,8]` overlaps with `[3,5]`, `[6,7]`, and `[8,10]`, so `begin` points to `[3,5]` and `end` points to `[8,10]`; they merge into `[min(3,4), max(10,8)] = [3,10]`.

### Complexity Analysis

- **Time Complexity**: O(n log n), dominated by sorting (drops to O(n) if relying on the already-sorted input).
- **Space Complexity**: O(n), for storing the result.

## Implementation

```cpp
class Solution {
   public:
    vector<vector<int> > insert(vector<vector<int> > &intervals,
                                vector<int> &newInterval) {
        sort(intervals.begin(), intervals.end(),
             [](const vector<int> &a, const vector<int> &b) {
                 return a[0] < b[0];
             });

        vector<vector<int> > ret;
        int left = newInterval[0];
        int right = newInterval[1];
        int begin = -1;
        int end = -1;
        for (auto i = 0; i < intervals.size(); i++) {
            auto v = intervals[i];
            if (begin == -1 && v[1] > left) {
                begin = i;
            }

            if (v[0] < right) {
                end = i;
            }
        }

        for (auto i = 0; i < begin; i++) {
            ret.push_back(intervals[i]);
        }

        auto ev = intervals[end][1] > right ? intervals[end][1] : right;
        ret.push_back(vector<int>{intervals[begin][0], ev});

        for (auto i = end + 1; i < intervals.size(); i++) {
            ret.push_back(intervals[i]);
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Finding `begin`**: `v[1] > left` means the interval ends after the new interval starts; paired with `begin == -1`, this captures the first candidate in the overlapping window.
- **Finding `end`**: `v[0] < right` means the interval starts before the new interval ends; the last index satisfying this marks the end of the overlapping window.
- **Merged endpoints**: The merged start uses `intervals[begin][0]` (the smallest start after sorting), and the merged end uses `max(intervals[end][1], right)`.

## Test Cases

{% raw %}
```cpp
TEST(top150, 57) {
    Solution s;
    // Insert in the middle and merge
    vector<vector<int> > intervals = {{1, 3}, {6, 9}};
    vector<int> newInterval = {2, 5};
    auto ret = s.insert(intervals, newInterval);
    EXPECT_EQ(ret.size(), 2);
    EXPECT_EQ(ret[0][0], 1);
    EXPECT_EQ(ret[0][1], 5);
    EXPECT_EQ(ret[1][0], 6);
    EXPECT_EQ(ret[1][1], 9);
}
```
{% endraw %}

## Summary

1. Overlap condition: `start < new_end` and `end > new_start`.
2. Three-part output: keep intervals before the overlap as-is, merge the overlapping range into one interval, and keep intervals after the overlap as-is.
3. The merged endpoints take `min(starts)` and `max(ends)`, where the minimum start comes directly from `begin` after sorting.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source, synced to `cplusplus/questions/57.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    vector<vector<int> > insert(vector<vector<int> >& intervals, vector<int>& newInterval) {
        sort(intervals.begin(), intervals.end(),
             [](const vector<int>& a, const vector<int>& b) { return a[0] < b[0]; });

        vector<vector<int> > ret;
        int left = newInterval[0];
        int right = newInterval[1];
        int begin = -1;
        int end = -1;
        for (auto i = 0; i < intervals.size(); i++) {
            auto v = intervals[i];
            if (begin == -1 && v[1] > left) {
                begin = i;
            }

            if (v[0] < right) {
                end = i;
            }
        }

        for (auto i = 0; i < begin; i++) {
            ret.push_back(intervals[i]);
        }

        auto ev = intervals[end][1] > right ? intervals[end][1] : right;
        ret.push_back(vector<int>{intervals[begin][0], ev});

        for (auto i = end + 1; i < intervals.size(); i++) {
            ret.push_back(intervals[i]);
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from earlier snippets above, treat this section as the canonical version.
- Key comments from the source (if any) are preserved to help cross-reference variable meanings and edge-case handling.
