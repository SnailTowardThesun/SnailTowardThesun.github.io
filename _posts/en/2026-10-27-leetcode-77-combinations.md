---
lang: en
author: SnailTowardThesun
title: "LeetCode No.77: Combinations"
categories: LeetCode
tags: [Medium, Recursion, Combinatorics]
---

> `C(n, k)` is the binomial coefficient — the `k`-th entry in row `n` of Pascal's triangle, satisfying `C(n, k) = C(n-1, k-1) + C(n-1, k)`. That recurrence itself is the divide-and-conquer choice of "pick or skip an element", serving as the mathematical prototype of this solution.

## Problem

LeetCode 77. Combinations

Difficulty: **Medium**

Given two integers `n` and `k`, return all possible combinations of `k` numbers chosen from the range `[1, n]`.

You may return the answer in **any order**.

Constraints:

- `1 <= n <= 20`
- `1 <= k <= n`

### Examples

```text
Input: n = 4, k = 2
Output: [[1,2],[1,3],[1,4],[2,3],[2,4],[3,4]]
Explanation: All combinations of 2 numbers from [1, 4], C(4, 2) = 6 in total.
```

```text
Input: n = 1, k = 1
Output: [[1]]
```

## Approach

The classic approach uses backtracking: maintain a `path` and a starting index `start`, append a candidate, recurse, then pop. Here we use a more direct **divide-and-conquer recursion**:

1. `dfs(arr, k)` returns all combinations of `k` numbers chosen from `arr`;
2. Fix the **first element** `start = arr[i]`, so the remaining `k - 1` numbers can only come from the suffix `arr[i+1:]` — taking the suffix guarantees each number is used at most once and eliminates duplicates automatically (elements stay strictly increasing);
3. Prepend `start` to every sub-combination: `[start, *c]`;
4. Three base cases:
   - `k == 1`: each element forms a singleton list, `[[i] for i in arr]`;
   - `k > len(arr)`: not enough elements, return `[]`;
   - `k == len(arr)`: only one choice — take everything, `[arr]`.

Because `i` advances left-to-right and subproblems only look at the suffix, generated combinations appear in lexicographical order with no duplicates.

### Complexity Analysis

- Time Complexity: `O(C(n, k) * k)` — there are `C(n, k)` combinations, each assembled in `O(k)`
- Space Complexity: `O(k)` recursion stack (excluding output space `O(C(n, k) * k)`)

## Implementation

```python
from math import comb


class Solution:
    def combine(self, n: int, k: int) -> list[list[int]]:
        def dfs(arr: list[int], k: int) -> list[list[int]]:
            if k == 1:
                return [[i] for i in arr]
            if k > len(arr):
                return []
            if k == len(arr):
                return [arr]

            ret = []
            for i in range(len(arr)):
                start = arr[i]
                combines = dfs(arr[i + 1 :], k - 1)
                for c in combines:
                    ret.append([start, *c])

            return ret

        arr = list(range(n + 1))[1:]
        return dfs(arr, k)
```

### Code Walkthrough

- `arr[i + 1:]` is the key: after picking `arr[i]` as the leading element, recursing only on the suffix prevents reusing the same number and prevents reversed duplicates like `[2, 1]`;
- `[start, *c]` unpacks the sub-combination into a new list alongside `start`, equivalent to `[start] + c` with one fewer intermediate concatenation;
- Short-circuiting `k == len(arr)` avoids layer-by-layer recursion when all remaining elements must be selected;
- `list(range(n + 1))[1:]` builds `[1..n]`.

## Test Cases

Since any output order is accepted, assertions sort the result before comparing; combination counts are cross-checked with `math.comb`:

```python
def test_combine() -> None:
    solution = Solution()

    # Official example 1: n = 4, k = 2 (any order allowed, sort before comparing)
    assert sorted(solution.combine(4, 2)) == [
        [1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4],
    ]

    # Official example 2: n = 1, k = 1
    assert sorted(solution.combine(1, 1)) == [[1]]

    # Edge case: k = 1, each number is its own combination
    assert sorted(solution.combine(3, 1)) == [[1], [2], [3]]

    # Edge case: k = n, must pick all numbers
    assert sorted(solution.combine(3, 3)) == [[1, 2, 3]]

    # Larger case: C(5, 3) = 10 combinations
    assert sorted(solution.combine(5, 3)) == [
        [1, 2, 3], [1, 2, 4], [1, 2, 5], [1, 3, 4], [1, 3, 5],
        [1, 4, 5], [2, 3, 4], [2, 3, 5], [2, 4, 5], [3, 4, 5],
    ]

    # Combination count matches binomial coefficient
    assert len(solution.combine(6, 2)) == comb(6, 2)
    assert len(solution.combine(10, 5)) == comb(10, 5)
```

## Summary

- The divide-and-conquer view (enumerate first element + suffix subproblem) is equivalent to backtracking without needing to push and pop path state;
- Returning singleton lists `[[i] for i in arr]` at base case `k == 1` rather than an empty set is what makes the recursion converge cleanly;
- Sorting outputs in tests handles arbitrary order requirements, while `math.comb` verifies exact combination counts at low cost.
