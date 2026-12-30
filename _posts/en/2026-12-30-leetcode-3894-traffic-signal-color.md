---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3894: Traffic Signal Color"
categories: LeetCode
tags: [Easy, Simulation]
---

> Real-world traffic signal controllers operate as countdown finite state machines where mutually exclusive time windows map to each light—making boundary inclusivity and value equality (`==` vs `is` in Python) key details in code.

## Problem

You are given an integer `timer` representing the remaining time (in seconds) on a traffic signal. The signal follows these rules:

- If `timer == 0`, the signal is `"Green"`
- If `timer == 30`, the signal is `"Orange"`
- If `30 < timer <= 90`, the signal is `"Red"`

Return the current state of the signal. If none of the above conditions hold, return `"Invalid"`. Constraints: `0 <= timer <= 1000`. [LeetCode 3894. Traffic Signal Color (Easy)](https://leetcode.com/problems/traffic-signal-color/description/)

### Examples

```text
timer = 60 → "Red".     Since 30 < 60 <= 90, the signal is "Red".
timer = 5  → "Invalid". None of the given conditions are satisfied.
```

## Approach

The four outcome conditions are completely disjoint, so we can check them sequentially:

1. Return `"Green"` when `timer == 0`.
2. Return `"Orange"` when `timer == 30`.
3. Return `"Red"` when `30 < timer <= 90` (exclusive at `30`, inclusive at `90`).
4. Return `"Invalid"` for every other value (including `(0, 30)`, `> 90`, or any out-of-range input).

Two subtle implementation details are worth calling out:

- **Interval boundaries**: `30` maps to `"Orange"` rather than `"Red"`, while `90` maps to `"Red"` and `91` maps to `"Invalid"`. Python's chained comparison `30 < timer <= 90` mirrors the mathematical notation directly and prevents off-by-one mistakes.
- **Value equality (`==`) vs object identity (`is`)**: In Python, integer comparisons must use `==`, never `is`. Writing `timer is 0` checks object identity rather than numeric equality, triggers a `SyntaxWarning` in Python 3.12+ (and Ruff `F632`), and relies on CPython's small-integer caching implementation detail.

### Complexity Analysis

The function performs a constant number of integer comparisons with no auxiliary allocations, giving `O(1)` time complexity and `O(1)` space complexity.

## Implementation

```python
class Solution:
    def trafficSignal(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        if timer == 30:
            return "Orange"
        if 30 < timer <= 90:
            return "Red"
        return "Invalid"
```

### Code Walkthrough

- The first two guards match the discrete points `0` and `30` using value equality (`==`), avoiding identity-comparison warnings.
- The third guard uses the chained comparison `30 < timer <= 90`, cleanly encoding the half-open interval `(30, 90]`.
- The final `return "Invalid"` acts as a flat fallback for all remaining values without redundant `else` nesting.

## Test Cases

Cover the official examples, all critical boundary values (`0`, `1`, `29`, `30`, `31`, `90`, `91`, `1000`), negative and dynamically computed integers, and a full sweep across `[0, 1000]`:

```python
solution = Solution()

# Official examples
assert solution.trafficSignal(60) == "Red"
assert solution.trafficSignal(5) == "Invalid"

# Critical boundaries
assert solution.trafficSignal(-1) == "Invalid"
assert solution.trafficSignal(0) == "Green"
assert solution.trafficSignal(1) == "Invalid"
assert solution.trafficSignal(29) == "Invalid"
assert solution.trafficSignal(30) == "Orange"
assert solution.trafficSignal(31) == "Red"
assert solution.trafficSignal(90) == "Red"
assert solution.trafficSignal(91) == "Invalid"
assert solution.trafficSignal(1000) == "Invalid"

# Dynamically constructed and large integers: verify value equality
assert solution.trafficSignal(10**6 - 10**6) == "Green"
assert solution.trafficSignal(10**6 - (10**6 - 30)) == "Orange"
assert solution.trafficSignal(10**18) == "Invalid"
```

## Summary

This is a straightforward conditional simulation problem solvable in `O(1)` time and space. Paying attention to the half-open interval `(30, 90]` and using `==` instead of `is` for integer comparison keeps the Python solution both concise and bug-free.
