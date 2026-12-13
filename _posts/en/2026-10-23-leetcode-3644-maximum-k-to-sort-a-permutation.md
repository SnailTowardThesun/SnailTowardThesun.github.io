---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3644: Maximum K to Sort a Permutation"
categories: LeetCode
tags: [Medium, Bit Manipulation, Array, Permutation]
---

> "Bitwise AND equals `k`" acts like a one-way gate: no swap can ever conjure up a `1` bit that a misplaced value lacks, so the bitwise AND of all misplaced values is the largest `k` that lets every misplaced element move.

## Problem

LeetCode 3644. Maximum K to Sort a Permutation

Difficulty: **Medium**

You are given an integer array `nums` of length `n`, where `nums` is a **permutation** of the numbers in the range `[0..n - 1]`.

You may swap elements at indices `i` and `j` only if `nums[i] AND nums[j] == k`, where `AND` denotes the bitwise AND operation and `k` is a **non-negative** integer.

Return the **maximum** value of `k` such that the array can be sorted in **non-decreasing** order using any number of such swaps. If `nums` is already sorted, return `0`.

### Examples

```text
Input: nums = [0,3,2,1]
Output: 1
Explanation: Choose k = 1. Swapping nums[1] = 3 and nums[3] = 1 (3 AND 1 == 1) yields [0,1,2,3].

Input: nums = [0,1,3,2]
Output: 2
Explanation: Choose k = 2. Swapping nums[2] = 3 and nums[3] = 2 (3 AND 2 == 2).

Input: nums = [3,2,1,0]
Output: 0
```

## Approach

### Ruling Out a Common Misconception

"Answer = max over each misplaced cycle's maximum feasible `k`" is wrong. Counterexample: `[0,1,3,2,6,5,4,7]` has two misplaced cycles—`{3,2}` can be sorted with `k = 2`, and `{6,4}` with `k = 4`—yet the true answer is `0`: no **single** `k` can sort both cycles at once, even when using intermediate elements as relays. The answer is determined **jointly** by all misplaced elements.

### Why It Is the Bitwise AND of Misplaced Values

A valid swap requires the two values' bitwise `AND` to **equal** `k`, meaning both values must contain every `1` bit of `k` and share no extra `1` bits elsewhere. The key one-way constraint is:

- To move any misplaced value, its swap partner must share enough `1` bits with it;
- No valid swap under `AND == k` can ever "supply" a `1` bit that a misplaced value is missing.

Hence the largest feasible `k` is the **bitwise AND of all misplaced values (`nums[i] != i`)**:

1. Initialize `ret = -1` (all `1` bits in two's complement, the identity element for bitwise AND), and AND it with every misplaced value.
2. If all elements are already in place, `ret` stays `-1`, so return `0` as required.

If even one misplaced value is `0` (e.g. `[1,0]`), the AND immediately drops to `0`—and `k = 0` is always a safe fallback (pairs with `AND == 0` always exist, e.g., involving `0` itself).

### Complexity Analysis

A single linear pass: `O(n)` time and `O(1)` space.

## Implementation

```python
class Solution:
    def sortPermutation(self, nums: list[int]) -> int:
        ret = -1
        for i in range(len(nums)):
            if nums[i] == i:
                continue
            ret &= nums[i]
        return 0 if ret == -1 else ret
```

### Code Walkthrough

- **`-1` as the all-ones identity**: `-1 & x == x`, so it does not alter the first misplaced value encountered.
- **Skip elements already in place**: Any element with `nums[i] == i` never needs to be swapped, so it is excluded from the bitwise AND.
- **Sorted case handled cleanly in the return**: If all elements are in place, `ret` remains `-1`, which the ternary expression maps directly to `0`.

## Test Cases

```python
s = Solution()
assert s.sortPermutation([0, 3, 2, 1]) == 1   # Official example 1
assert s.sortPermutation([0, 1, 3, 2]) == 2   # Official example 2
assert s.sortPermutation([3, 2, 1, 0]) == 0   # Official example 3
assert s.sortPermutation([0, 1, 2, 3]) == 0   # Already sorted
assert s.sortPermutation([1, 0]) == 0         # Misplaced values include 0
assert s.sortPermutation([0, 1, 2, 3, 4, 5, 7, 6]) == 6  # Misplaced {7,6}
```

I also ran a differential test over 200 random permutations (`n <= 6`) against a full state-space BFS: for each `k` from high to low, BFS searches the actual reachable states under valid swaps to see if the sorted state is reachable, taking the highest feasible `k` as ground truth. The formula matched every case. Using full state-space BFS instead of hand-tracing is important here because swaps can route through intermediate elements, making reachability easy to misjudge by intuition.

## Summary

- `AND == k` swaps are one-way: missing bits can never enter, so the maximum `k` equals the bitwise AND of all misplaced values.
- All misplaced elements constrain `k` together; taking the max per cycle fails on multi-cycle inputs like the two-cycle `0` counterexample.
- For reachability problems, verifying against a state-space BFS oracle is far more reliable than manual casework.
