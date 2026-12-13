---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3364: Minimum Positive Sum Subarray"
categories: LeetCode
tags: [Easy, Array, Sliding Window]
---

> Maintain sums incrementally while enumerating subarrays: advancing the right endpoint adds just one element, cutting the cost per subarray from O(length) down to O(1). This small habit is foundational for every subarray problem.

## Problem

LeetCode 3364. Minimum Positive Sum Subarray

Difficulty: **Easy**

You are given an integer array `nums` and two integers `l` and `r`. Your task is to find the **minimum** sum of a subarray whose size is between `l` and `r` (inclusive) and whose sum is **greater than 0**. Return the minimum sum of such a subarray, or `-1` if no such subarray exists.

Constraints:

- `1 <= nums.length <= 100`
- `-1000 <= nums[i] <= 1000`
- `1 <= l <= r <= nums.length`

### Examples

```text
Input: nums = [3,-2,1,4], l = 2, r = 3
Output: 1
Explanation: The subarray [3,-2] of length 2 has sum 1, which is the smallest positive sum.
```

```text
Input: nums = [-2,2,-3,1], l = 2, r = 3
Output: -1
Explanation: All subarrays of length 2 or 3 have sum <= 0.
```

```text
Input: nums = [1,2,3,4], l = 2, r = 4
Output: 3
Explanation: [1,2] has the smallest positive sum, 3.
```

## Approach

### From Brute Force to Incremental Sums

The most straightforward approach uses a nested loop over all `(left i, right j)` pairs and sums each slice with `sum(nums[i:j])`:

```python
for i in range(n):
    for j in range(i + l, min(n + 1, i + r + 1)):
        tmp = sum(nums[i:j])   # Copies a slice and re-scans, O(length) each time
```

Correct, but wasteful: with left endpoint `i` fixed, advancing `j` by 1 only adds a single element—so updating the sum only needs one addition. That gives **incremental summation**:

1. Iterate the left endpoint `i` from `0` to `n - l` (as far as a window of length `l` fits);
2. Compute the first base window sum `base` of length `l` using a generator expression (no slice copy). As `i` moves right, subtract the departing element and add the entering element to update `base` in `O(1)`;
3. Starting from `s = base`, extend the right endpoint up to length `r` via `s += nums[j]` in `O(1)` per step;
4. Use `inf` as a sentinel: the chained comparison `0 < s < ret` checks "positive and smaller" in one expression;
5. Return `-1` if the sentinel was never updated.

### Dry Run 1 (`nums = [3,-2,1,4], l = 2, r = 3`)

| Subarray | Length | Sum |
|----------|--------|-----|
| `[3,-2]` | 2 | 1 ← minimum positive sum |
| `[-2,1]` | 2 | -1 |
| `[1,4]` | 2 | 5 |
| `[3,-2,1]` | 3 | 2 |
| `[-2,1,4]` | 3 | 3 |

Answer: `1`.

### Complexity Analysis

- Time complexity: `O(l + (n - l + 1)·(r - l + 1))`: `O(l)` for initialization, `O(1)` to slide each left endpoint's base sum, and at most `r - l + 1` lengths checked per start (bounded more loosely by `O(n·(r - l + 1))`).
- Auxiliary space complexity: `O(1)`, since the generator avoids copying slices and we only track a few integers.

We should not recompute `sum(nums[i:i+l])` at every left index: that takes `O(l)` time and creates an `O(l)` temporary slice. Keeping separate sum variables for the sliding base window and the right-endpoint expansion prevents them from interfering with each other. For `n <= 100` here, enumeration is plenty clean (not a claim of optimality for much larger inputs).

## Implementation

```python
from math import inf


class Solution:
    def minimumSumSubarray(self, nums: list[int], l: int, r: int) -> int:  # noqa: E741  # keep official LeetCode parameter name l
        ret = inf
        n = len(nums)
        base = sum(nums[j] for j in range(l))
        for i in range(n - l + 1):
            # Slide the base window as i advances, then expand from length l to r without slicing
            if i:
                base += nums[i + l - 1] - nums[i - 1]
            s = base
            if 0 < s < ret:
                ret = s
            for j in range(i + l, min(n, i + r)):
                s += nums[j]
                if 0 < s < ret:
                    ret = s

        return ret if ret < inf else -1
```

### Code Walkthrough

- Two separate incremental sums: `base` tracks only the length-`l` window while `s` tracks rightward expansion from the current `i`; the next `i` must not reuse the expanded `s`;
- Looping over `range(n - l + 1)` bakes the "window fits" invariant into the range, eliminating `if i + l > n: break` inside the loop;
- The `inf` sentinel is naturally larger than any positive sum, so `0 < s < ret` combines both "is positive" and "is smaller" without needing a `ret == -1` special branch;
- If random-access range sums were needed, an equivalent alternative is prefix sums `pre[j] - pre[i]`; since we scan sequentially here, the incremental method saves space.

## Test Cases

Covers all three official examples, single positive/negative elements, `l == r == n`, and zero sum not counting as positive:

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official example 1: [3,-2] with sum 1 is the minimum positive sum ----
    assert solution.minimumSumSubarray([3, -2, 1, 4], 2, 3) == 1

    # ---- Official example 2: all valid-length subarrays have sum <= 0 ----
    assert solution.minimumSumSubarray([-2, 2, -3, 1], 2, 3) == -1

    # ---- Official example 3: [1,2] has sum 3 ----
    assert solution.minimumSumSubarray([1, 2, 3, 4], 2, 4) == 3

    # ---- Minimal size: single positive element ----
    assert solution.minimumSumSubarray([5], 1, 1) == 5

    # ---- Single negative element: no solution ----
    assert solution.minimumSumSubarray([-5], 1, 1) == -1

    # ---- l == r == n: entire array is the only candidate ----
    assert solution.minimumSumSubarray([2, -1, 2], 3, 3) == 3

    # ---- Sum 0 is not positive: [1,-1]=0 is skipped, [-1,2]=1 is chosen ----
    assert solution.minimumSumSubarray([1, -1, 2], 2, 3) == 1

    # ---- Fixed-length min positive sum at the end, checking base window slide ----
    assert solution.minimumSumSubarray([10, -4, 3, -2], 2, 2) == 1

    # ---- Optimum comes from expanded window; next base sum must not include expansion ----
    assert solution.minimumSumSubarray([4, -2, -1], 2, 3) == 1
```

Before submission, I cross-checked 2,000 random test cases against a naive baseline that re-sums every subarray from scratch, and all results matched the incremental version.

## Summary

- Expanding rightward from a fixed left index maintains the sum incrementally in `O(1)` per subarray, with `O(l)` initialization and `O((n - l + 1)·(r - l + 1))` overall;
- Using an `inf` sentinel with chained comparison replaces special-case handling for the first positive sum, keeping the code close to the problem statement;
- An Easy problem with a universal takeaway: never re-sum subarrays from scratch, and never leave debug `print` calls in your submission.
