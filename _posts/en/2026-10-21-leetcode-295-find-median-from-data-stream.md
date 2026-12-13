---
lang: en
author: SnailTowardThesun
title: "LeetCode No.295: Find Median from Data Stream"
categories: LeetCode
tags: [Hard, Heap, Design, Data Stream]
---

> The two-heap split is the classic solution for streaming medians: a max-heap holds the smaller half and a min-heap holds the larger half, pinning both tops right at the waist of the distribution. The same pattern powers sliding-window medians and real-time P50 monitoring metrics.

## Problem

LeetCode 295. Find Median from Data Stream

Difficulty: **Hard**

The **median** is the middle value in an ordered integer list. If the size of the list is even, there is no middle value, and the median is the mean of the two middle values.

Implement the `MedianFinder` class:

- `MedianFinder()` initializes the `MedianFinder` object.
- `void addNum(int num)` adds the integer `num` from the data stream to the data structure.
- `double findMedian()` returns the median of all elements so far.

### Examples

```
Input:
["MedianFinder", "addNum", "addNum", "findMedian", "addNum", "findMedian"]
[[], [1], [2], [], [3], []]
Output:
[null, null, null, 1.5, null, 2.0]
Explanation:
After inserting 1 and 2, the median is (1 + 2) / 2 = 1.5; after inserting 3, the median is 2.
```

## Approach

### Why Sorting Doesn't Scale

Sorting all elements before every query costs `O(n log n)` per call (`O(k * n log n)` over `k` queries), and maintaining a sorted array requires `O(n)` shifts per insertion—far too expensive for a data stream.

### Two-Heap Split

Split the stream into two balanced halves so the median always lives at the two heap tops:

1. `queue_min` stores the **smaller half** as negated values in a min-heap (simulating a max-heap), so its top gives the maximum of the lower half.
2. `queue_max` stores the **larger half** in a standard min-heap, so its top gives the minimum of the upper half.
3. On insertion, compare the new number against the lower heap's top to choose a side, then **rebalance immediately** to preserve the size invariant:

```
len(queue_min) == len(queue_max)      (even total count)
len(queue_min) == len(queue_max) + 1  (odd total count)
```

On query: return the negated top of `queue_min` when odd, or the average of both tops when even—both in `O(1)`.

### Walkthrough

Insert `1, 2, 3`: lower `{1}`, upper `{}` → `2` goes to upper `{2}` → `3 >= 1` goes to upper `{2, 3}`, making upper larger, so move upper's top `2` back to lower. Final state: lower `{1, 2}`, upper `{3}`. Total count is odd, so median = lower top = `2`.

### Complexity Analysis

| Approach | `addNum` | `findMedian` | Space |
|----------|----------|--------------|-------|
| Sorted Array | `O(log n)` search + `O(n)` shift | `O(1)` | `O(n)` |
| Two Heaps | `O(log n)` | `O(1)` | `O(n)` |

## Implementation

```python
import heapq


class MedianFinder:
    def __init__(self):
        self.queue_min = []
        self.queue_max = []

    def addNum(self, num: int) -> None:
        if len(self.queue_min) < 1 or num < 0 - self.queue_min[0]:
            heapq.heappush(self.queue_min, 0 - num)
            if len(self.queue_max) + 1 < len(self.queue_min):
                heapq.heappush(self.queue_max, 0 - heapq.heappop(self.queue_min))
        else:
            heapq.heappush(self.queue_max, num)
            if len(self.queue_max) > len(self.queue_min):
                heapq.heappush(self.queue_min, 0 - heapq.heappop(self.queue_max))

    def findMedian(self) -> float:
        if len(self.queue_min) > len(self.queue_max):
            return 0 - self.queue_min[0]

        return (0 - self.queue_min[0] + self.queue_max[0]) / 2.0
```

### Code Walkthrough

- **Negation for a max-heap**: Python's `heapq` only provides a min-heap, so storing `0 - num` in `queue_min` turns `0 - self.queue_min[0]` into the maximum of the lower half.
- **Bidirectional rebalancing**: If pushing to the lower half makes it exceed the upper half by more than 1, move its top to the upper half; if pushing to the upper half makes it larger than the lower half, move its top back to the lower half. Guarding both directions is essential (rebalancing in only one direction causes a strictly increasing stream to pile up in the upper half and corrupt the median).
- **Direct top lookup**: For an odd count, the lower half has one extra element whose top is the exact median; for an even count, both heaps have equal size and their tops average to the median.

## Test Cases

```python
def _naive_median(nums: list[int]) -> float:
    """Naive reference solution: sort and pick the median, used solely for stress testing."""
    s = sorted(nums)
    n = len(s)
    return s[n // 2] if n % 2 else (s[n // 2 - 1] + s[n // 2]) / 2


def test_median_finder() -> None:
    # Official Example 1: average of two middle elements for even count, middle element for odd count
    mf = MedianFinder()
    mf.addNum(1)
    mf.addNum(2)
    assert mf.findMedian() == 1.5
    mf.addNum(3)
    assert mf.findMedian() == 2

    # Official Example 2: negative number stream, querying after every insertion
    mf = MedianFinder()
    for x, expect in [(-1, -1.0), (-2, -1.5), (-3, -2.0), (-4, -2.5), (-5, -3.0)]:
        mf.addNum(x)
        assert mf.findMedian() == expect

    # Edge cases: single element / all identical / extreme values ±1e5
    ...

    # Randomized stress test: 5 rounds x 500 interleaved insertions and queries, verified step-by-step against the naive solution
    ...


test_median_finder()
```

Full tests are in `top150_295.py`, where the randomized stress test compares 500 interleaved operations step-by-step against sorting—during development, it caught a real bug where rebalancing was only handled in one direction.

## Summary

- Two opposing heaps turn dynamic median tracking into `O(log n)` insertions and `O(1)` reads.
- The size invariant must be **enforced in both directions**: the lower half may exceed the upper half by at most `1`, and the upper half must never outgrow the lower half—missing either check breaks monotonic streams.
- "Test-first + randomized stress testing" pays off heavily on stateful data-structure problems: official examples only test the first few steps, while long streams expose subtle rebalancing bugs.
