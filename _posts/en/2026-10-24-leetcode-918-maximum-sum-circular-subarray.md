---
lang: en
author: SnailTowardThesun
title: "LeetCode No.918: Maximum Sum Circular Subarray"
categories: LeetCode
tags: [Medium, Array, Dynamic Programming]
---

> Circular structures show up everywhere in engineering: audio/video pipelines rely on ring buffers, and timing wheels reuse time slots cyclically. A classic trick for intervals that wrap around array boundaries is taking the complement: a wrap-around segment equals the whole circle minus the non-wrapping segment in the middle.

## Problem

LeetCode 918. Maximum Sum Circular Subarray

Difficulty: **Medium**

Given a circular integer array `nums` of length `n`, return the maximum possible sum of a **non-empty** subarray of `nums`.

A circular array means the end of the array connects to the beginning of the array. Formally, the next element of `nums[i]` is `nums[(i + 1) % n]` and the previous element of `nums[i]` is `nums[(i - 1 + n) % n]`. A subarray may only include each element of the fixed buffer `nums` at most once.

### Examples

```
Input: nums = [1,-2,3,-2]
Output: 3
Explanation: Subarray [3] has maximum sum 3.

Input: nums = [5,-3,5]
Output: 10
Explanation: Subarray [5,5] has maximum sum 10.

Input: nums = [-3,-2,-3]
Output: -2
Explanation: Subarray [-2] has maximum sum -2.
```

## Approach

### Two Cases, Maximize Separately

Once you unroll the circle, any circular subarray falls into exactly one of two shapes:

1. **Non-wrapping**: a standard contiguous subarray. A single pass of Kadane's algorithm yields the maximum subarray sum `best_max`—this is literally LeetCode No.53.
2. **Wrapping**: the subarray consists of a suffix plus a prefix of the array. Its **complement** is a contiguous, non-wrapping subarray in the middle. Maximizing the wrap-around sum is equivalent to minimizing the carved-out middle segment, so the max wrap-around sum is `total - best_min`, where `best_min` is the minimum subarray sum obtained by swapping `max` for `min` in Kadane's algorithm.

The answer is simply `max(best_max, total - best_min)`. Since `best_max`, `best_min`, and `total` do not depend on one another, all three can be maintained in **a single pass**.

### One Edge Case That Must Be Handled Explicitly

When **all elements are negative**, the minimum subarray is the entire array, so `best_min == total` and `total - best_min == 0`. That `0` corresponds to carving out every element—leaving an **empty subarray**, which violates the non-empty requirement. In this case, the true answer is the largest single negative number, i.e., `best_max`.

The check is remarkably clean: whenever `best_max < 0`, every element must be negative (otherwise any non-negative element would make `best_max >= 0`), so we immediately return `best_max`.

Conversely, let's verify the formula never misfires in all other cases: if `best_max >= 0`, even if the minimum subarray happens to be the entire array, `total - best_min` is just `0`, which cannot exceed `best_max`, so an empty subarray will never be chosen by mistake.

### Step-by-Step Trace

Take `nums = [5, -3, 5]` (`cur` tracks the best sum ending at the current element):

| Element | cur_max | best_max | cur_min | best_min | total |
|---------|---------|----------|---------|----------|-------|
| 5       | 5       | 5        | 5       | 5        | 5     |
| -3      | 2       | 5        | -3      | -3       | 2     |
| 5       | 7       | 7        | 2       | -3       | 7     |

The non-wrapping optimum is `7` (the entire array), while the wrapping optimum is `total - best_min = 7 - (-3) = 10` (removing `-3` in the middle so the two `5`s wrap together). Answer: `10`.

For the all-negative case `[-3, -2, -3]`: `best_max = -2`, `best_min = total = -8`. Here `total - best_min = 0` represents the empty subarray, which is caught by `best_max < 0`, returning `-2`.

### Complexity Analysis

- **Time Complexity**: `O(n)`, traversing the array once.
- **Auxiliary Space Complexity**: `O(1)`, iterating by index with only a constant number of rolling variables; avoid `nums[1:]`, which allocates an `O(n)` temporary list.

## Implementation

```python
class Solution:
    def maxSubarraySumCircular(self, nums: list[int]) -> int:
        # cur_max / cur_min: max / min subarray sum ending at the current element (Kadane rolling state)
        cur_max = best_max = cur_min = best_min = total = nums[0]
        for i in range(1, len(nums)):
            x = nums[i]  # Index-based iteration to avoid creating an O(n) slice with nums[1:]
            cur_max = max(x, cur_max + x)
            best_max = max(best_max, cur_max)
            cur_min = min(x, cur_min + x)
            best_min = min(best_min, cur_min)
            total += x

        # When all numbers are negative, total - best_min == 0 corresponds to an empty subarray; return best_max instead
        if best_max < 0:
            return best_max
        return max(best_max, total - best_min)
```

### Code Walkthrough

- **Initialize all five variables to `nums[0]`** and iterate from index `1`—standard Kadane practice so all-negative arrays aren't corrupted by a bogus `0` initial value;
- **Run both max and min Kadane in one loop**, updating the "ending here" `cur_*` values before refreshing global `best_*`—the order cannot be reversed;
- **`best_max < 0` is both necessary and sufficient** for an all-negative array; once it guards the empty-subarray trap, the final `max(...)` is completely safe.

## Test Cases

```python
import random


def _brute_answer(nums: list[int]) -> int:
    """O(n^2) brute force: enumerate every start and length 1..n on the ring as ground truth."""
    n = len(nums)
    best = nums[0]
    for start in range(n):
        acc = 0
        for length in range(1, n + 1):
            acc += nums[(start + length - 1) % n]
            best = max(best, acc)
    return best


s = Solution()

# Official examples: non-wrapping / wrapping / all-negative
assert s.maxSubarraySumCircular([1, -2, 3, -2]) == 3
assert s.maxSubarraySumCircular([5, -3, 5]) == 10
assert s.maxSubarraySumCircular([-3, -2, -3]) == -2

# All-negative trap: total - best_min = 0 is the empty subarray and must not be picked
assert s.maxSubarraySumCircular([-2, -3, -1]) == -1

# Answer must wrap around
assert s.maxSubarraySumCircular([8, -1, 3, 4]) == 15  # 3+4+8, bypassing -1 in the middle
assert s.maxSubarraySumCircular([-2, 4, -5, 4, -5, 9, 4]) == 15  # Carve out middle segment [-5,4,-5]

# Contains 0: answer should be 0 rather than a negative number
assert s.maxSubarraySumCircular([-1, 0, -1]) == 0

# Constraint upper bound, also serving as an O(n) smoke test
assert s.maxSubarraySumCircular([30000] * 30000) == 900_000_000

# Randomized differential testing: 300 arrays of length 1..8 against brute force
random.seed(42)
for _ in range(300):
    nums = [random.randint(-10, 10) for _ in range(random.randint(1, 8))]
    assert s.maxSubarraySumCircular(nums) == _brute_answer(nums)
```

These tests target the three most error-prone scenarios: whether **all-negative arrays** mistakenly return `0`, whether **wrapping answers** properly trigger the `total - best_min` branch, and whether **arrays containing `0`** return `0` instead of a negative sum. The brute-force reference enumerates every starting index and length directly from the problem definition, and randomized differential testing covers edge combinations that hand-crafted cases might miss.

## Summary

- A circular subarray is either non-wrapping (standard Kadane) or wrapping (complement trick: total minus minimum subarray sum), both computed in a single pass;
- The lone trap is an all-negative array where `total - best_min` yields `0` for an empty subarray—guard it with `best_max < 0` and return `best_max`;
- Turning a boundary-wrapping interval into "whole minus non-wrapping complement" is a versatile pattern worth keeping in mind for circular problems.
