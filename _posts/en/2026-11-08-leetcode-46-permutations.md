---
lang: en
author: SnailTowardThesun
title: "LeetCode No.46: Permutations"
categories: LeetCode
tags: [Medium, Backtracking, Array]
---

> There are n! permutations of n distinct elements; Cantor expansion maps any permutation to an integer in `0..n! - 1` (its lexicographic rank), forming the basis of permutation hashing and inverse Cantor unranking.

## Problem

LeetCode 46. Permutations

Difficulty: **Medium**

Given an array `nums` of **distinct** integers, return **all the possible permutations**. You can return the answer in **any order**.

Constraints:

- `1 <= nums.length <= 6`
- `-10 <= nums[i] <= 10`
- All the integers of `nums` are **unique**.

### Examples

```text
Input: nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]
Explanation: 3 distinct elements have 3! = 6 permutations.
```

```text
Input: nums = [0,1]
Output: [[0,1],[1,0]]
```

```text
Input: nums = [1]
Output: [[1]]
```

## Approach

This is the opening problem of the **Backtracking** section in the Top Interview 150: view permutations as a decision tree where each level picks a number for the next position, traverse down via DFS, and collect a complete permutation at each leaf.

### Permutations vs. Combinations: Order Matters

In combinations (such as No.77 in the same section), `[1, 2]` and `[2, 1]` are the same answer, so a `start` pointer that only scans forward prevents duplicates naturally. In permutations, **order itself is significant**: `[1, 2, 3]` and `[2, 1, 3]` are distinct answers, so a `start` pointer cannot be used. The enumeration strategy changes in two ways:

- **Scan from start to end at every level** — any element may appear at any position.
- **Prevent reuse** — skip elements already chosen on the current path using a boolean `used` array for `O(1)` index lookup (whereas checking `nums[i] not in path` would take `O(n)`).

### Three Steps of Backtracking: Choose -> Recurse -> Undo

At each level of the decision tree:

1. **Choose**: `used[i] = True`, `path.append(nums[i])`.
2. **Recurse**: fill the next position.
3. **Undo**: `path.pop()`, `used[i] = False` — return to this level and try the next candidate.

When `len(path) == n`, append a **copy** of `path` to the result (appending the reference directly would cause later backtracking to mutate it). The branching factor decreases from `n`, `n - 1`, ..., down to `1`, producing exactly `n!` leaves.

Here we implement those three steps directly with `path` and `used`, without slicing arrays or caching sub-permutations. Copying at the leaves also ensures single-element inputs do not share a reference with the input list.

### Complexity Analysis

- Time Complexity: `O(n · n!)` — there are `n!` permutations, and copying each takes `O(n)`.
- Space Complexity: `O(n)` for the recursion stack, shared `path`, and `used` array (excluding the `O(n · n!)` output).

## Implementation

```python
class Solution:
    def permute(self, nums: list[int]) -> list[list[int]]:
        ret: list[list[int]] = []
        path: list[int] = []
        used = [False] * len(nums)

        def backtrack() -> None:
            if len(path) == len(nums):
                ret.append(path.copy())
                return
            for i, value in enumerate(nums):
                if used[i]:
                    continue
                used[i] = True
                path.append(value)
                backtrack()
                path.pop()
                used[i] = False

        backtrack()
        return ret
```

### Code Walkthrough

- Every level iterates over all indices, with `used[i]` blocking reuse of an already selected element.
- Mark and append before recursing, then pop and unmark upon return so sibling branches never interfere with one another.
- `ret.append(path.copy())` creates an independent list at each leaf, preventing shared mutable state across results or with the input.
- `nums` is never modified, so the same input can be passed repeatedly.

## Test Cases

Covers the official examples, negative numbers, `n = 4`, full verification of all 720 permutations at the upper bound `n = 6` against the standard library, and mutability isolation for single-element inputs:

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: all 6 permutations of [1, 2, 3] ----
    assert sorted(solution.permute([1, 2, 3])) == [[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]

    # ---- Official Example 2: two permutations of [0, 1] ----
    assert sorted(solution.permute([0, 1])) == [[0, 1], [1, 0]]

    # ---- Official Example 3: single element has only itself ----
    assert sorted(solution.permute([1])) == [[1]]

    # ---- Multiple elements: 4 distinct ints -> 4! = 24 permutations, including full reverse ----
    result_4 = sorted(solution.permute([1, 2, 3, 4]))
    assert len(result_4) == 24
    assert [4, 3, 2, 1] in result_4

    # ---- Output must be independent of input, even for single-element lists ----
    nums = [1]
    result = solution.permute(nums)
    result[0][0] = 9
    assert nums == [1]

    # ---- Constraint upper bound: verify all 720 permutations against stdlib for duplicates/omissions ----
    from itertools import permutations

    nums = list(range(6))
    result = solution.permute(nums)
    assert sorted(map(tuple, result)) == list(permutations(nums))
    assert nums == list(range(6))

    # ---- With negative numbers: distinctness is unaffected, still 3! = 6 ----
    assert sorted(solution.permute([0, -1, 1])) == [
        [-1, 0, 1],
        [-1, 1, 0],
        [0, -1, 1],
        [0, 1, -1],
        [1, -1, 0],
        [1, 0, -1],
    ]
```

All tests pass with `uv run pytest top150/backtracking/top150_46.py`.

## Summary

- The dividing line between permutations and combinations is whether order matters: combinations (No.77) use a `start` pointer to scan forward only, while permutations scan from the beginning at each level and use `used` to prevent reuse.
- A shared `path` and `used` array carry out "choose -> recurse -> undo," copying at leaves for `O(n)` auxiliary space.
- `used`-array backtracking is the canonical approach (alternatives include in-place swapping or `itertools.permutations`): with `n <= 6`, `n!` is at most 720, so keeping the decision tree clear matters far more than micro-optimizations.
