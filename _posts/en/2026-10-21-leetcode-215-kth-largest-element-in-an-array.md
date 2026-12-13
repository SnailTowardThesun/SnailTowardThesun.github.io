---
lang: en
author: SnailTowardThesun
title: "LeetCode No.215: Kth Largest Element in an Array"
categories: LeetCode
tags: [Medium, Heap, Array, Top-K]
---

> A min-heap of size `k` is the Swiss Army knife for Top-K problems: finding the top `k` largest elements in a massive data stream requires neither full sorting nor memory proportional to the stream size—this is the standard backbone behind search hot lists and trending recommendation feeds.

## Problem

LeetCode 215. Kth Largest Element in an Array

Difficulty: **Medium**

Given an integer array `nums` and an integer `k`, return the `k`th largest element in the array.

Note that it is the `k`th largest element in the sorted order, not the `k`th distinct element.

Can you solve it without sorting?

### Examples

```
Input: nums = [3,2,1,5,6,4], k = 2
Output: 5

Input: nums = [3,2,3,1,2,4,5,5,6], k = 4
Output: 4
```

## Approach

### Min-Heap of Size `k`

Finding the `k`th largest element is equivalent to maintaining the "largest `k` elements seen so far":

1. Push each element into a min-heap one by one.
2. Whenever the heap size exceeds `k`, pop the top—the smallest element currently in the heap, which cannot belong to the top `k`.
3. After scanning the entire array, the heap holds the `k` largest elements, so its top (the minimum among them) is the `k`th largest element.

The heap size never exceeds `k + 1`, independent of the total length `n`.

### Why Not Just Sort?

Full sorting takes `O(n log n)`, whereas we only care about the top `k`: the heap solution runs in `O(n log k)`, which makes a huge difference when `k << n` (e.g., top 100 out of tens of millions). Moreover, when data arrives as a stream, full sorting is impossible, while a bounded heap works online out of the box. If strict `O(n)` expected time is required, use Quickselect instead.

### Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|----------|----------------|------------------|
| Sorting | `O(n log n)` | `O(log n)` |
| Size-`k` Min-Heap | `O(n log k)` | `O(k)` |
| Quickselect | `O(n)` expected | `O(1)` |

## Implementation

```python
import heapq


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        container = []
        for n in nums:
            heapq.heappush(container, n)

            if len(container) > k:
                heapq.heappop(container)

        return container[0]
```

### Code Walkthrough

- **Push then check size**: Pushing every element first and trimming whenever `len(container) > k` keeps the loop uniform without special-casing the first `k` elements.
- **`heapq` is a min-heap**: Use a min-heap to evict small elements when finding the `k`th largest, and symmetrically a max-heap (via negation in Python) when finding the `k`th smallest.
- **Heap top is the answer**: After the loop, `container` contains the `k` largest values, so `container[0]`—the smallest of those `k`—is the `k`th largest overall.

## Test Cases

```python
def test_find_kth_largest():
    s = Solution()
    assert s.findKthLargest([3, 2, 1, 5, 6, 4], 2) == 5
    assert s.findKthLargest([3, 2, 3, 1, 2, 4, 5, 5, 6], 4) == 4
    assert s.findKthLargest([1], 1) == 1  # Single-element edge case
```

## Summary

- "`k`th largest" = maintaining the `k` largest elements; a min-heap solves it online in `O(n log k)`.
- Heap memory depends only on `k`, not `n`, which is its fundamental advantage over sorting for massive datasets and streams.
- Shares the same bounded-heap mindset as LeetCode 373 (Find K Pairs with Smallest Sums) and 502 (IPO): never materialize the full space when incremental candidate maintenance suffices.
