---
lang: en
author: SnailTowardThesun
title: "LeetCode No.56: Merge Intervals"
categories: LeetCode
tags: [Medium, Array, Sorting]
---

> Interval merging is widely used in calendar scheduling, genome sequence alignment, and database query optimization, serving as the entry-level building block of sweep-line algorithms.

## Problem

LeetCode 56. Merge Intervals

Difficulty: **Medium**

Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

### Examples

{% raw %}
```
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
Explanation: Intervals [1,3] and [2,6] overlap, so merge them into [1,6].

Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
Explanation: Intervals [1,4] and [4,5] are considered overlapping.
```
{% endraw %}

## Approach

### Sort + Single Linear Merge

Key insight: **once sorted by start endpoint, any intervals that can be merged form a contiguous segment in the array**, so a single linear pass suffices.

1. **Sort**: Sort `intervals` in ascending order of start endpoint (the default lexicographical `sort` on `vector` does this directly).
2. **Sweep and merge**: Maintain a result list `ret`:
   - If `ret` is empty, or the current interval's start is **strictly greater than** the end of the last interval in `ret` -> no overlap, append the current interval.
   - Otherwise -> overlap exists; update the end of the last interval in `ret` to the maximum of both ends.

Why is comparing the current start against the previous end enough? Because sorting guarantees `current.start >= prev.start`, so overlap reduces strictly to whether `current.start <= prev.end`.

Tracing Example 1: after sorting, we have `[1,3],[2,6],[8,10],[15,18]`; `[2,6]` has start 2 <= 3, merging into `[1,6]`; `[8,10]` has start 8 > 6, starting a new interval; `[15,18]` behaves likewise.

### Complexity Analysis

- **Time Complexity**: O(n log n), dominated by sorting; the merge pass itself is O(n).
- **Space Complexity**: O(n), for storing the output (excluding O(log n) stack space used by sorting).

## Implementation

C++ and Python line-by-line equivalents (in-place sort vs. new sorted list)—click a tab to switch:

<div class="lang-tabs">
  <input type="radio" id="lt56-cpp" name="lt56" checked>
  <input type="radio" id="lt56-py" name="lt56">
  <div class="lang-tab-nav">
    <label for="lt56-cpp">C++</label>
    <label for="lt56-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    vector<vector<int> > merge(vector<vector<int> > &intervals) {
        vector<vector<int> > ret;

        if (intervals.empty()) {
            return ret;
        }

        sort(intervals.begin(), intervals.end());
        for (int i = 0; i < intervals.size(); ++i) {
            int left = intervals[i][0];
            int right = intervals[i][1];
            if (ret.empty() || ret.back()[1] < left) {
                ret.push_back({left, right});
            } else {
                ret.back()[1] = max(ret.back()[1], right);
            }
        }

        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def merge(self, intervals: list[list[int]]) -> list[list[int]]:
        intervals = sorted(intervals)  # New list sorted by start endpoint; mergeable intervals are adjacent

        ret: list[list[int]] = []
        for left, right in intervals:
            if not ret or left > ret[-1][1]:  # Strictly greater starts a new interval; touching (==) counts as overlap
                ret.append([left, right])
            else:
                ret[-1][1] = max(right, ret[-1][1])  # max prevents shrinking when an interval is nested inside

        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **Reusing `ret.back()`**: Append a new interval when non-overlapping, or mutate `ret.back()[1]` in place when overlapping, avoiding extra temporary interval objects.
- **Why `max` is essential**: Sorting only orders start endpoints; end endpoints may decrease (e.g., `[1,10]` followed by `[2,3]`), so we must take the larger end.
- **Touching endpoints overlap**: For `[1,4]` and `[4,5]`, `4 < 4` is false, so it enters the merge branch, matching the problem definition.
- **Python version**: `sorted()` returns a new list without mutating the caller's input; the condition mirrors C++ (`left > ret[-1][1]` starts a new segment, equality falls into the merge branch), and an empty input naturally produces an empty list without a special guard.

## Test Cases

C++ side:

{% raw %}
```cpp
TEST(top150, 56) {
    Solution s;
    // Classic merge
    vector<vector<int> > intervals{{1, 3}, {2, 6}, {8, 10}, {15, 18}};
    auto ret = s.merge(intervals);
    EXPECT_EQ(ret.size(), 3);
    EXPECT_EQ(ret[0][0], 1);
    EXPECT_EQ(ret[0][1], 6);
    // Touching endpoints
    vector<vector<int> > touching{{1, 4}, {4, 5}};
    auto ret2 = s.merge(touching);
    EXPECT_EQ(ret2.size(), 1);
    EXPECT_EQ(ret2[0][1], 5);
}
```
{% endraw %}

Python side (HOT 100 version):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.merge([[1, 3], [2, 6], [8, 10], [15, 18]]) == [[1, 6], [8, 10], [15, 18]]
    assert solution.merge([[1, 4], [4, 5]]) == [[1, 5]]  # Touching endpoints count as overlapping

    # ---- Unsorted input: merges normally after sorting (expected values verified by brute force) ----
    assert solution.merge([[1, 3], [2, 6], [15, 18], [8, 10]]) == [[1, 6], [8, 10], [15, 18]]
    assert solution.merge([[5, 6], [1, 2]]) == [[1, 2], [5, 6]]

    # ---- Nested intervals: taking max prevents shrinking the right endpoint ----
    assert solution.merge([[1, 4], [2, 3]]) == [[1, 4]]

    # ---- Single / duplicate intervals ----
    assert solution.merge([[1, 1]]) == [[1, 1]]
    assert solution.merge([[2, 2], [2, 2]]) == [[2, 2]]
```

## Summary

1. After sorting, intervals that can be merged are always contiguous, enabling a single linear pass.
2. Branch condition: `current_start > prev_end` -> new interval; otherwise merge endpoints.
3. Always take `max` when updating the right endpoint so a shorter nested interval does not overwrite a longer one.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source, synced to `cplusplus/questions/56.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    vector<vector<int> > merge(vector<vector<int> >& intervals) {
        vector<vector<int> > ret;

        if (intervals.empty()) {
            return ret;
        }

        sort(intervals.begin(), intervals.end());
        for (int i = 0; i < intervals.size(); ++i) {
            int left = intervals[i][0];
            int right = intervals[i][1];
            if (ret.empty() || ret.back()[1] < left) {
                ret.push_back({left, right});
            } else {
                ret.back()[1] = max(ret.back()[1], right);
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from earlier snippets above, treat this section as the canonical version.
- Key comments from the source (if any) are preserved to help cross-reference variable meanings and edge-case handling.
