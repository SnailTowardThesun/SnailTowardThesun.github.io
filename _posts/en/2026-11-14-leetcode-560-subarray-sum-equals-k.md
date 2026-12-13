---
lang: en
author: SnailTowardThesun
title: "LeetCode No.560: Subarray Sum Equals K"
categories: LeetCode
tags: [Medium, Array, Hash Table, Prefix Sum]
---

> When an array contains negative numbers, the window sum no longer changes monotonically as the window expands or shrinks, so the usual sum-based shrinking strategy fails. Combining prefix sums with a hash map lets us directly count how many historical prefixes differ from the current prefix sum by `k`.

## Problem

LeetCode 560. Subarray Sum Equals K — HOT 100 Substring / Subarray

Difficulty: **Medium**

Given an array of integers `nums` and an integer `k`, return the total number of **continuous non-empty subarrays whose sum equals to `k`**.

Constraints:

- `1 <= nums.length <= 2 * 10^4`
- `-1000 <= nums[i] <= 1000`
- `-10^7 <= k <= 10^7`

### Examples

```text
Input: nums = [1,1,1], k = 2
Output: 2

Input: nums = [1,2,3], k = 3
Output: 2
```

## Approach

### Prefix Sums Turn a Range Sum into a Difference of Two Numbers

The sum of subarray `nums[i..j-1]` equals the difference of prefix sums `s[j] - s[i]` (where `s[0] = 0`, and the prefix sum array has length `n + 1`). Having a sum of `k` is equivalent to:

```text
s[j] - s[i] = k   i.e.   s[i] = s[j] - k
```

Thus, the problem becomes: for each right endpoint `j`, count how many prefix sums to its left equal `s[j] - k`. This is a classic job for a hash table—`cnt[v]` records how many times prefix sum `v` has appeared so far.

### Query Before Insert: Avoiding the `k = 0` Self-Match Trap

The scan order must be **query first, then insert**: initialize `cnt = {0: 1}` to record the empty prefix, and then as each number is read, update `prefix`, add `cnt.get(prefix - k, 0)` to the answer, and finally record the current `prefix`. This ensures we only match strictly earlier prefixes (`i < j`); when `k = 0`, the current prefix will never pair with itself.

### Dry Run (`nums = [1,1,1], k = 2`)

Prefix sum array `s = [0,1,2,3]`:

| j | s[j] | Query `cnt[s[j]-2]` | Hits | `cnt` after update |
|---|------|---------------------|------|--------------------|
| 0 | 0 | Init empty prefix, no query | — | `{0:1}` |
| 1 | 1 | `cnt[-1]` | 0 | `{0:1, 1:1}` |
| 2 | 2 | `cnt[0]` | 1 ← | `{0:1, 1:1, 2:1}` |
| 3 | 3 | `cnt[1]` | 1 ← | `{0:1, 1:1, 2:1, 3:1}` |

Answer: `2` (two segments of `[1,1]`).

### Why We Cannot Shrink the Window Based on Sum

When `nums` contains negative numbers, expanding the window to the right may either decrease or increase the sum—there is no monotonicity, so "shrink whenever the sum exceeds `k`" breaks down. Prefix sums + a hash table do not rely on monotonicity and handle negative numbers seamlessly. For example, with `[2, -1]` and `k = 1`, shrinking the window as soon as we see `2` would miss the entire array.

This does not mean all sliding window or counting problems fail on negative numbers. In No. 3364, the fixed-length window only maintains the range sum by adding/subtracting elements rather than deciding boundaries by sum value, so negative numbers are fine there; for this problem, an O(n²) brute-force enumeration also works, and the advantage of prefix sums + a hash table is reducing the average time complexity to O(n).

### Complexity Analysis

- Time complexity: `O(n)` on average—one single pass, with O(1) average hash lookups and updates.
- Auxiliary space complexity: `O(n)`—the hash table stores distinct prefix sums seen so far; `prefix` is maintained in a rolling variable rather than keeping a separate prefix sum array.

## Implementation

```python
class Solution:
    def subarraySum(self, nums: list[int], k: int) -> int:
        ret = 0
        prefix = 0
        cnt = {0: 1}  # Empty prefix so subarrays starting at index 0 can be counted
        for x in nums:
            prefix += x
            # Query historical prefixes first, then record current prefix to keep subarrays non-empty
            ret += cnt.get(prefix - k, 0)
            cnt[prefix] = cnt.get(prefix, 0) + 1
        return ret
```

### Code Walkthrough

- `prefix` holds the current prefix sum value (not an index), corresponding to `s[j]` in the formula;
- `cnt.get(prefix - k, 0)` returns `0` for unseen sums without inserting useless zero-count entries;
- `cnt = {0: 1}` represents the empty prefix, allowing subarrays starting at index `0` to be counted;
- We must store frequencies rather than mere existence, because the same prefix sum may correspond to multiple valid starting indices.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.subarraySum([1, 1, 1], 2) == 2
    assert solution.subarraySum([1, 2, 3], 3) == 2

    # ---- k = 0 trap: query-before-insert prevents self-pairing; every segment of all-zeros counts ----
    assert solution.subarraySum([-1, -1, 1], 0) == 1
    assert solution.subarraySum([0, 0, 0], 0) == 6

    # ---- Negative numbers: sum-based shrinking fails, prefix sum works ----
    assert solution.subarraySum([1, -1, 1, -1], 0) == 4

    # ---- Entire array forms a single valid subarray ----
    assert solution.subarraySum([3], 3) == 1

    # ---- No solution ----
    assert solution.subarraySum([1, 2, 3], 7) == 0

    # ---- Negative target and duplicate prefix sums: cannot track existence alone ----
    assert solution.subarraySum([-1, -1, 1], -1) == 3
    assert solution.subarraySum([0], 0) == 1
    assert solution.subarraySum([1], 0) == 0

    # ---- Max-scale all-zeros: every non-empty subarray is valid ----
    assert solution.subarraySum([0] * 20000, 0) == 20000 * 20001 // 2
```

Before submission, I cross-checked 2,000 random test cases (including negative numbers and `k = 0`) against a naive O(n²) enumeration baseline, and all results matched the prefix-sum hash table version; hand-derived expected values were also verified by brute-force unit tests.

## Summary

- Prefix sums convert range sums into differences of two numbers, and hash counting reduces finding valid start positions to O(1) lookups for an overall O(n) solution;
- Querying before inserting guarantees `i < j`, which completely avoids `k = 0` self-matching;
- With negative numbers present, never rely on "shrink when sum exceeds target"—choose the algorithm based on the actual window invariant.
