---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3942: Minimum Operations to Sort a Permutation"
categories: LeetCode
tags: [Medium, Array, Case Analysis, Math]
---

> Rotations plus reversals don't generate all permutations—only the 2n states of the dihedral group D_n. That's why most permutations have no solution: sorting is possible if and only if starting from 0 and walking around the cycle goes in increasing order either clockwise or counterclockwise.

## Problem

LeetCode 3942. Minimum Operations to Sort a Permutation

Difficulty: **Medium**

You are given an integer array `nums` of length `n`, which is a **permutation** of all integers in `[0..n - 1]`.

You may **only** perform the following operations:

- **Reverse** the entire array.
- **Left-rotate by 1**: move the first element to the end of the array and shift all other elements one position to the left.

Return the **minimum** number of operations needed to sort the array in **increasing** order. If it cannot be sorted using only these operations, return `-1`.

### Examples

```text
Input: nums = [0,2,1]
Output: 2
Explanation: Left-rotate once to get [2,1,0], then reverse to get [0,1,2].

Input: nums = [1,0,2]
Output: 2
Explanation: Reverse first to get [2,0,1], then left-rotate once to get [0,1,2].

Input: nums = [2,0,1,3]
Output: -1
```

## Approach

### First Understand Which States Are Reachable

Composing rotations produces another rotation, and adding reversals yields only `2n` reachable states in total: `n` cyclic shifts × (unreversed or reversed). Most permutations are therefore **unsolvable**, making feasibility the first check.

View the array as a circle. A permutation can be sorted in increasing order if and only if **walking around the ring starting from `0` in one of the two directions produces an increasing sequence**:

- Walking right (step `+1`): `0, 1, 2, ...` appear in cyclic order going forward.
- Walking left (step `-1`): `0, 1, 2, ...` appear in cyclic order going backward.

### Locate `0` and Build Both Cyclic Orders

Let `zero = nums.index(0)` (since `0` is the minimum of the permutation). Both slices start at `0`:

```python
right = nums[zero:] + nums[:zero]          # Walk right from 0
left  = nums[zero::-1] + nums[:zero:-1]    # Walk left from 0
```

Whether a slice is increasing can be checked with a single linear scan.

### Four Strategies and Their Costs

| Cyclic Direction | Strategy | Cost |
|------------------|----------|------|
| Increasing right | Left-rotate `zero` times to bring `0` to the front | `zero` |
| Increasing right | Reverse -> left-rotate `n - zero` times -> reverse | `n - zero + 2` |
| Increasing left | Left-rotate `zero + 1` times to put `0` at the end -> reverse | `zero + 2` |
| Increasing left | Reverse -> left-rotate `n - zero - 1` times | `n - zero` |

Each valid direction contributes two candidates; take the minimum across all valid candidates, or return `-1` if neither direction is increasing.

### Hand Trace of Example 1

For `nums = [0,2,1]`, `zero = 0`: walking right gives `0,2,1` (not increasing); walking left gives `0,1,2` (increasing ✓). Candidates are `zero + 2 = 2` and `n - zero = 3`, so the answer is **2** (left-rotate once + reverse).

### Complexity Analysis

Building the slices and running two linear scans both take `O(n)` time; replacing slices with modular index iteration reduces space to `O(1)`.

## Implementation

```python
from itertools import pairwise


class Solution:
    def is_monotonic_one_pass(self, a: list[int]) -> bool:
        inc = dec = True
        for x, y in pairwise(a):
            inc &= x <= y
            dec &= x >= y
            if not inc and not dec:  # Both directions broken; exit early as unsorted
                return False
        return inc or dec

    def minOperations(self, nums: list[int]) -> int:
        n = len(nums)
        zero = nums.index(0)  # Min value of the permutation is 0; locate it in one scan

        # Cyclic orders starting at 0 in both directions (both slices start with 0, so dec never holds for n >= 2)
        right = nums[zero:] + nums[:zero]  # Walk right (step +1)
        left = nums[zero::-1] + nums[:zero:-1]  # Walk left (step -1)

        ans = n + 1  # Sentinel: any valid direction yields at least one candidate <= n
        if self.is_monotonic_one_pass(right):
            # Increasing right: left-rotate zero / reverse + left-rotate (n-zero) + reverse
            ans = min(ans, zero, n - zero + 2)
        if self.is_monotonic_one_pass(left):
            # Increasing left: left-rotate (zero+1) to move 0 to end then reverse / reverse + left-rotate (n-zero-1)
            ans = min(ans, zero + 2, n - zero)

        return -1 if ans == n + 1 else ans
```

### Code Walkthrough

- **Reusing `is_monotonic_one_pass`**: Even though it checks both increasing and decreasing monotonicity, both slices start with the global minimum `0`, so the non-increasing branch can never hold (for `n >= 2`), saving us from writing a separate helper.
- **Constructing the leftward slice**: `nums[zero::-1] + nums[:zero:-1]` walks from `zero` down to `0`, then from `n - 1` down to `zero + 1`. A common bug is writing `nums[:zero][::-1]` for the second half (which walks from `zero - 1` down to `0`, duplicating elements and misclassifying invalid inputs—caught immediately by differential testing).
- **Sentinel `n + 1`**: Any valid direction produces at least one candidate `<= n` (`zero` or `n - zero`), making `n + 1` a safe sentinel.

## Test Cases

```python
s = Solution()
assert s.minOperations([0, 2, 1]) == 2   # Official example 1: left-rotate + reverse
assert s.minOperations([1, 0, 2]) == 2   # Official example 2: reverse + left-rotate
assert s.minOperations([2, 0, 1, 3]) == -1  # Official example 3: impossible
assert s.minOperations([0]) == 0         # Single element already sorted
```

I also cross-checked 300 random permutations (`n <= 8`) against a brute-force BFS over the actual operation state space (all states reachable by reversing or left-rotating by 1). Every single case matched, verifying both the feasibility condition and all four cost formulas.

## Summary

- Rotations and reversals only reach `2n` states, reducing feasibility to checking whether walking around the ring from `0` is increasing in either direction.
- Each valid direction has a pure-rotation strategy and a reversal-assisted strategy, with costs computed directly from `zero` without simulation.
- Closed-form slice and boundary problems are prone to off-by-one typos; a small state-space BFS oracle is the cheapest insurance.
