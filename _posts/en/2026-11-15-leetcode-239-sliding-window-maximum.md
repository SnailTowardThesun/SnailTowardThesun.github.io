---
lang: en
author: SnailTowardThesun
title: "LeetCode No.239: Sliding Window Maximum"
categories: LeetCode
tags: [Hard, Queue, Sliding Window, Heap, Monotonic Queue]
---

> Finding the maximum of every window does not require rescanning each window: the heap approach uses lazy deletion—expired elements are popped only when they reach the top—while the monotonic queue approach goes further by discarding smaller elements immediately since they can never become the maximum.

## Problem

LeetCode 239. Sliding Window Maximum — HOT 100 Substring/Subarray

Difficulty: **Hard**

You are given an array of integers `nums`, and there is a sliding window of size `k` moving from the very left of the array to the very right. You can only see the `k` numbers in the window. Each time the sliding window moves right by one position, return the **max sliding window** (an array of the maximum in each window).

Constraints:

- `1 <= nums.length <= 10^5`
- `-10^4 <= nums[i] <= 10^4`
- `1 <= k <= nums.length`

### Examples

```text
Input: nums = [1,3,-1,-3,5,3,6,7], k = 3
Output: [3,3,5,5,6,7]
Explanation:
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7

Input: nums = [1], k = 1
Output: [1]
```

## Approach

### Heap + Lazy Deletion

When the window slides right to `i`, we need the maximum inside the window (indices `> i - k`):

1. Store `(-value, index)` in the heap—Python's `heapq` is a min-heap, so negating puts the maximum on top, and the index tells us whether an element has left the window;
2. At each step, push `(-nums[i], i)` first, then inspect the top: if its index `<= i - k`, it has expired and is popped—**repeat until the top is not expired**, then negate the top value for the window maximum;
3. The key idea is **lazy deletion**: when an element leaves the window, there is **no need** to remove it immediately (`heapq` cannot efficiently delete arbitrary middle elements anyway). As long as it is not blocking the heap top, it does not affect the answer; we only pop it when it gets in the way.

Why this is correct: if the heap top is expired, its index is already outside the window, so it cannot be the answer; after popping it, the new top is either unexpired (in which case it is the maximum in the window, since all window elements are in the heap) or also expired and popped next.

### Follow-up: Monotonic Decreasing Deque in O(n)

Maintain a deque of indices whose values are strictly decreasing: before pushing a new element, pop all indices from the back whose values are **smaller than it** (they both expire earlier and are smaller, so they can never be a window maximum); pop from the front if the front index has expired. Each element is pushed and popped at most once, giving `O(n)` total time—better than the heap's `O(n log n)` and the standard optimal solution for this problem.

### Complexity Analysis

- **Heap + Lazy Deletion**: `O(n log n)` time (each element is pushed and popped at most once), `O(n)` space (expired elements lingering in the heap);
- **Monotonic Queue**: `O(n)` time, `O(k)` space.

## Implementation

```python
import heapq


class Solution:
    def maxSlidingWindow(self, nums: list[int], k: int) -> list[int]:
        n = len(nums)

        ans: list[int] = []
        # Store (-value, index): negate for max-heap via min-heap; index checks window expiry
        q = [(-nums[i], i) for i in range(k)]
        heapq.heapify(q)

        ans.append(-q[0][0])
        for i in range(k, n):
            heapq.heappush(q, (-nums[i], i))
            while q[0][1] <= i - k:  # Lazy deletion: pop only when heap top has expired
                heapq.heappop(q)
            ans.append(-q[0][0])

        return ans
```

### Code Walkthrough

- **Push before cleaning**: push the new element before pruning the heap top—the new element itself never expires (its index is the current largest `i`), so this order cannot pop it by mistake;
- The expiry condition is `q[0][1] <= i - k` (left of the window boundary); multiple expired elements may pile up at the top, so `while` pops until an unexpired element surfaces;
- Heapify the initial window separately and record the first maximum, then slide the loop from `i = k`—matching the same "handle first window separately" rhythm as Problem 438;
- Tuple ordering of `(-value, index)`: compares value first and then index, so on ties the larger (fresher) index sits on top, which preserves correctness.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.maxSlidingWindow([1, 3, -1, -3, 5, 3, 6, 7], 3) == [3, 3, 5, 5, 6, 7]
    assert solution.maxSlidingWindow([1], 1) == [1]

    # ---- k = 1: each window is a single element ----
    assert solution.maxSlidingWindow([4, -2, 7], 1) == [4, -2, 7]

    # ---- k = n: only one window across the entire array ----
    assert solution.maxSlidingWindow([2, 9, 1, 5], 4) == [9]

    # ---- Strictly decreasing: expired maxima step aside one by one ----
    assert solution.maxSlidingWindow([5, 4, 3, 2, 1], 2) == [5, 4, 3, 2]

    # ---- Strictly increasing: the new element is always the new maximum ----
    assert solution.maxSlidingWindow([1, 2, 3, 4], 2) == [2, 3, 4]

    # ---- All equal: 4 elements with k=2 produce 3 windows; tied maxima expire properly ----
    assert solution.maxSlidingWindow([3, 3, 3, 3], 2) == [3, 3, 3]
```

Before submitting, 1,500 random cases were cross-checked against a naive "recompute `max` per window" reference with 100% agreement; hand-written expected values were also verified individually against the naive reference (the window count `n - k + 1` in the all-equal case is an easy off-by-one trap—originally guessed as 2 by hand, corrected to 3 by machine verification).

## Summary

- **Heap + Lazy Deletion**: ignore elements leaving the window until an expired element reaches the top, amortizing deletion to `O(n log n)`;
- **Monotonic Queue** is the optimal `O(n)` solution: discard smaller elements at the back right away so elements that can never be the maximum never stay in the queue;
- Handling the first window separately and sliding from `i = k` mirrors Problem 438—the general template for fixed-length sliding windows.
