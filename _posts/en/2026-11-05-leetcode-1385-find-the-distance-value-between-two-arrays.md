---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1385: Find the Distance Value Between Two Arrays"
categories: LeetCode
tags: [Easy, Array, Enumeration, Binary Search]
---

> The "distance value" is fundamentally a neighborhood query: checking whether any element in `arr2` falls within `[i-d, i+d]`. Sorting plus binary search mirrors how a database B+ tree handles range lookups, cutting `O(n·m)` pairwise comparisons down to `O((n+m)·log m)`.

## Problem

LeetCode 1385. Find the Distance Value Between Two Arrays

Difficulty: **Easy**

Given two integer arrays `arr1` and `arr2`, and an integer `d`, return the distance value between the two arrays.

The distance value is defined as the number of elements `arr1[i]` such that there is not any element `arr2[j]` where `|arr1[i] - arr2[j]| <= d`.

Constraints:

- `1 <= arr1.length, arr2.length <= 500`
- `-1000 <= arr1[i], arr2[j] <= 1000`
- `0 <= d <= 100`

### Examples

```text
Input: arr1 = [4,5,8], arr2 = [10,9,1,8], d = 2
Output: 2
Explanation: Both 4 and 5 are farther than distance 2 from every element in arr2, so they qualify;
8 is within distance 2 of 10 (distance 2 <= d) and 8 (distance 0 <= d), so it does not qualify.
```

```text
Input: arr1 = [1,4,2,3], arr2 = [-4,-3,6,10,20,30], d = 3
Output: 2
```

## Approach

### Reading the Definition Backward

Restating the condition: "there is no `arr2[j]` satisfying `|arr1[i] - arr2[j]| <= d`" is equivalent to "`arr2` has an empty intersection with the interval `[arr1[i]-d, arr1[i]+d]`." In other words, for each `i`, we check its neighborhood in `arr2`—as soon as a single element falls inside, `i` is disqualified; if none does, `i` counts toward the answer.

### Brute Force + Early Pruning

Since the input size is at most `500 × 500` (at most 250,000 comparisons), a straightforward `O(n·m)` nested loop is more than fast enough:

1. Outer loop iterates over each element `i` in `arr1`, optimistically assuming it qualifies (`is_match = True`).
2. Inner loop scans `arr2`; once `|i - k| <= d` is found, immediately set `is_match = False` and `break`—a single neighbor refutes the assumption, so there's no need to inspect the rest.
3. Increment the counter after the inner loop only if `is_match` remains `True`.

The key to pruning here is that "refutation takes only one counterexample": on average, the inner scan stops at the very first neighbor.

### Follow-up: Sorting + Binary Search

For larger inputs, sort `arr2` first and use binary search for each `i` to test whether any element falls in `[i-d, i+d]`—`bisect_left` locates the first element `>= i-d`; if that index is out of bounds or its value is `> i+d`, the interval is empty and `i` qualifies:

```python
import bisect

class Solution:
    def findTheDistanceValue(self, arr1: list[int], arr2: list[int], d: int) -> int:
        arr2.sort()
        ret = 0
        for i in arr1:
            lo = bisect.bisect_left(arr2, i - d)  # first position >= i-d
            if lo == len(arr2) or arr2[lo] > i + d:  # no element of arr2 in [i-d, i+d]
                ret += 1
        return ret
```

### Complexity Analysis

- Time Complexity: `O(n·m)` (brute force, where `n` and `m` are the array lengths; at most ~250k comparisons for `500 × 500`).
- Space Complexity: `O(1)` (only a counter and a boolean flag; the binary search variant above sorts `arr2` in-place or with `O(m)` auxiliary space in Python's Timsort, taking `O((n+m)·log m)` time).

## Implementation

```python
class Solution:
    def findTheDistanceValue(self, arr1: list[int], arr2: list[int], d: int) -> int:
        ret = 0
        for i in arr1:
            is_match = True  # assume i qualifies: no arr2 element lies in [i-d, i+d]
            for k in arr2:
                if abs(i - k) <= d:  # one neighbor refutes the assumption; exit early
                    is_match = False
                    break
            if is_match:
                ret += 1
        return ret
```

### Code Walkthrough

- The `is_match` flag paired with `break` is the standard idiom for existential checks: one counterexample is enough to reject, so the inner loop exits as soon as it sees a hit.
- `abs(i - k) <= d` covers both sides of the neighborhood at once, equivalent to `i - d <= k <= i + d`, without needing two separate comparisons.
- Checking `if is_match` after the loop rather than using Python's `for...else` keeps the control flow explicit and easier to read across languages.
- When `d = 0`, the condition degenerates into checking for an exact match—a great edge case to test.

## Test Cases

Covers the official examples, `d = 0` exact-match edge cases, the boundary between distance `d` and `d + 1`, single-element/all-match/no-match arrays, negative neighborhoods, and late-appearing neighbors (verifying counting after `break`):

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.findTheDistanceValue([4, 5, 8], [10, 9, 1, 8], 2) == 2  # Example 1: 4 and 5 qualify
    assert solution.findTheDistanceValue([1, 4, 2, 3], [-4, -3, 6, 10, 20, 30], 3) == 2  # Example 2: 1 and 2 qualify
    # Edge case: d = 0 degenerates to exact-match check
    assert solution.findTheDistanceValue([1, 2, 3], [3], 0) == 2  # 3 hits an exact match
    assert solution.findTheDistanceValue([1, 2, 3], [4], 0) == 3  # no exact match; all qualify
    # Boundary between distance d (fails) and d + 1 (passes)
    assert solution.findTheDistanceValue([5], [3], 2) == 0  # |5-3| = 2 <= d
    assert solution.findTheDistanceValue([5], [2], 2) == 1  # |5-2| = 3 > d
    assert solution.findTheDistanceValue([5], [8], 2) == 1  # |5-8| = 3 > d
    # Single-element / all-match / no-match arrays
    assert solution.findTheDistanceValue([7], [7], 100) == 0
    assert solution.findTheDistanceValue([1, 2, 3], [100, 200], 1) == 3
    # Negative neighborhood: |-5-0| = 5 > 4 qualifies, |-4-0| = 4 <= 4 fails
    assert solution.findTheDistanceValue([-5, -4], [0], 4) == 1
    # Neighbor appears late in arr2; verify counting remains accurate after break
    assert solution.findTheDistanceValue([10, 20], [100, 15, 25], 5) == 0
```

## Summary

- Rewriting "no `|arr1[i] - arr2[j]| <= d`" as "`arr2` does not intersect `[i-d, i+d]`" clarifies the problem immediately—it is a per-element existence check.
- Optimistic assumption + early `break` on the first counterexample is a clean pruning pattern to keep in your brute-force toolkit.
- When scaling up, the upgrade path is ready: sorting plus `bisect` range checks, sharing the same root idea as B+ tree range queries.
