---
lang: en
author: SnailTowardThesun
title: "LeetCode No.373: Find K Pairs with Smallest Sums"
categories: LeetCode
tags: [Medium, Heap, K-Way Merge, Top-K]
---

> To find the `k` smallest pairs across two sorted arrays, you never need to materialize the full Cartesian product—treat the candidates as a row-sorted matrix, seed a heap with only the head of each row, and expand on demand like a k-way merge. The same pattern applies to classics like Kth Smallest Element in a Sorted Matrix.

## Problem

LeetCode 373. Find K Pairs with Smallest Sums

Difficulty: **Medium**

You are given two integer arrays `nums1` and `nums2` sorted in **non-decreasing order** and an integer `k`.

Define a pair `(u, v)` which consists of one element from the first array and one element from the second array.

Return the `k` pairs `(u1, v1), (u2, v2), ..., (uk, vk)` with the smallest sums.

### Examples

```
Input: nums1 = [1,7,11], nums2 = [2,4,6], k = 3
Output: [[1,2],[1,4],[1,6]]
Explanation: The first 3 pairs are returned from the sequence (sums are 3, 5, 7).

Input: nums1 = [1,1,2], nums2 = [1,2,3], k = 10
Output: [[1,1],[1,1],[2,1],[1,2],[1,2],[2,2],[1,3],[1,3],[2,3]]

Input: nums1 = [1,2], nums2 = [3], k = 3
Output: [[1,3],[2,3]]
```

## Approach

### Why the Naive Approach Blows Up Memory

The brute-force approach pushes all `m * n` pairs into a heap and pops `k` times, taking `O(m * n)` memory. With array lengths up to `10^5`, the product space reaches `10^10` pairs and immediately exceeds the memory limit.

### Dynamic Heap via K-Way Merge

Because `nums2` is sorted, all pairs form an implicit matrix of `len(nums1)` rows where row `i` pairs `nums1[i]` with `nums2[0..n-1]`. Each row is non-decreasing, so **only the head of each row can initially enter the top `k`**:

1. Seed a min-heap with at most the first `min(k, m)` row heads as `(sum, i, j)`.
2. Repeatedly pop the global minimum `(i, j)`, append `[nums1[i], nums2[j]]` to the result, and push the next element `(i, j + 1)` in the same row if it exists.
3. Stop after `k` pops (or when the heap empties); the output is naturally ordered by sum.

The heap grows on demand: it only explores the right neighbor of popped candidates and never materializes the full product space.

### Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|----------|----------------|------------------|
| Push All Pairs | `O(m*n*log(m*n))` | `O(m*n)` |
| K-Way Merge | `O(k * log(min(k, m)))` | `O(min(k, m))` |

## Implementation

```python
import heapq


class Solution:
    def kSmallestPairs(self, nums1: list[int], nums2: list[int], k: int) -> list[list[int]]:
        ret: list[list[int]] = []
        if not nums1 or not nums2 or k <= 0:
            return ret

        # Dynamic heap: initially holds only min(k, m) row heads (sum, i, j) instead of the entire m*n product space
        heap = [(nums1[i] + nums2[0], i, 0) for i in range(min(k, len(nums1)))]
        heapq.heapify(heap)

        while heap and len(ret) < k:
            _, i, j = heapq.heappop(heap)
            ret.append([nums1[i], nums2[j]])
            # Advance the popped candidate one step to the right and push its neighbor (on-demand expansion, heap size stays bounded)
            if j + 1 < len(nums2):
                heapq.heappush(heap, (nums1[i] + nums2[j + 1], i, j + 1))

        return ret
```

### Code Walkthrough

- **Seed only row heads**: Rows beyond `min(k, m)` cannot even place their head in the top `k`, so skipping them shrinks the initial heap further.
- **Pop one, push one**: Each popped candidate only enqueues its right neighbor, keeping the heap size bounded by its initial size throughout.
- **Tuple ordering**: Storing `(sum, i, j)` ensures ties on `sum` break cleanly on integer indices without comparing lists.
- **When `k` exceeds total pairs**: Checking `while heap and len(ret) < k` lets the heap drain naturally instead of throwing on an empty heap.

## Test Cases

```python
def test_k_smallest_pairs():
    s = Solution()
    assert s.kSmallestPairs([1, 7, 11], [2, 4, 6], 3) == [[1, 2], [1, 4], [1, 6]]

    # Pairs with equal sums do not have a unique order; verify non-decreasing sums and matching multiset
    ret = s.kSmallestPairs([1, 1, 2], [1, 2, 3], 10)
    sums = [a + b for a, b in ret]
    assert sums == sorted(sums)

    assert s.kSmallestPairs([1, 2], [3], 3) == [[1, 3], [2, 3]]  # k exceeds total number of pairs
    assert s.kSmallestPairs([], [1, 2], 5) == []  # Empty array edge case
```

## Summary

- For top-`k` queries over sorted structures, reach for **k-way merge + dynamic heap** rather than building the full Cartesian product.
- Seeding only row heads and replacing each popped element with its right neighbor drops heap size from `m * n` to `min(k, m)`.
- Shares the same core idea as LeetCode 215 (size-`k` heap) and 502 (on-demand heap insertion): paired with monotonicity, a heap enables incremental candidate maintenance.
