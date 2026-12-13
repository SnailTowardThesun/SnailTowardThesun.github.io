---
lang: en
author: SnailTowardThesun
title: "LeetCode No.453: Minimum Moves to Equal Array Elements"
categories: LeetCode
tags: [Medium, Array, Math, Brainteaser]
---

> "Incrementing `n - 1` elements by `1`" and "decrementing `1` element by `1`" have the exact same effect on pairwise differences—change your frame of reference, and an apparent simulation problem collapses into a one-line formula. Complement transformation is the skeleton key for this class of problems.

## Problem

LeetCode 453. Minimum Moves to Equal Array Elements

Difficulty: **Medium**

Given an integer array `nums` of size `n`, return the minimum number of moves required to make all array elements equal. In one move, you can increment `n - 1` elements of the array by `1`.

Constraints:

- `n == nums.length`
- `1 <= n <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- The answer is guaranteed to fit in a 32-bit integer

### Examples

```text
Input: nums = [1,2,3]
Output: 3
Explanation: Only three moves are needed (remember each move increments two elements):
[1,2,3] => [2,3,3] => [3,4,3] => [4,4,4]
```

```text
Input: nums = [1,1,1]
Output: 0
```

## Approach

### Step 1: Why Direct Simulation Fails

The most intuitive approach is to increment all `n - 1` elements except the maximum on each step until everything is equal. However, the answer is on the order of `sum - n * min`—even constrained to 32-bit integers, that can be roughly 2 billion moves. Simulation will inevitably TLE, so there must be a mathematical shortcut.

### Step 2: Complement Transformation — "Add 1 to `n - 1`" = "Subtract 1 from `1`"

Key observation: incrementing `n - 1` elements by `1` has the exact same effect on all **pairwise differences** as decrementing the **single excluded** element by `1`—every other element moves up by 1 relative to it. Conversely, subtracting a common constant from all elements never changes their differences, so the two operation models convert 1-to-1: a move sequence equalizes the array in the "+1 to `n - 1`" world if and only if the corresponding sequence equalizes it in the "-1 to `1`" world in the same number of moves.

Thus the problem transforms into: **each move decrements one chosen element by 1; find the minimum moves to make all elements equal**.

### Step 3: Reading Off the Formula Immediately

Since each move reduces one element by `1`, total moves equal the total amount decremented across all elements. What common target value minimizes this total? It can only be `min(nums)`—aiming any lower forces the minimum element itself to drop further, wasting moves. Therefore, every `nums[i]` drops to `min`, giving total cost:

```text
answer = sum(nums) - n * min(nums)
```

This matches the official examples right away: `[1,2,3]` → `6 - 3*1 = 3`; `[1,1,1]` → `3 - 3*1 = 0`.

### Step 4: Overflow — The Real Trap in This Problem

Two lines in the constraints are easy to overlook: `nums[i]` can reach `±10^9`, while "the **answer** is guaranteed to fit in a 32-bit integer." Notice the guarantee applies to the **final answer**, not **intermediate values**:

- `sum(nums)` can reach `10^5 × 10^9 = 10^14`;
- `n * min(nums)` can likewise reach `-10^14`.

Both far exceed 32-bit signed integers (about `±2.1×10^9`). In C++, an `int sum` overflows mid-loop (undefined behavior), even when the final difference fits in `int32`. Both the sum and the product must use `long long` throughout. A subtle secondary trap: `mn * nums.size()` mixes signed `int` and unsigned `size_t`—while 64-bit modular arithmetic happens to work here, explicitly casting to `long long` before multiplying is the safe choice. Python handles arbitrary-precision integers natively, making it a one-liner.

### Complexity Analysis

- Time Complexity: `O(n)` — single pass computing `sum` and `min` together
- Space Complexity: `O(1)`

## Implementation

The C++ solution accumulates `sum` and `mn` in a single pass; the Python version is the formula itself. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt453-cpp" name="lt453" checked>
  <input type="radio" id="lt453-py" name="lt453">
  <div class="lang-tab-nav">
    <label for="lt453-cpp">C++</label>
    <label for="lt453-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int minMoves(vector<int>& nums) {
        long long sum = 0;
        int mn = nums[0];
        for (auto i : nums) {
            mn = min(mn, i);
            sum += i;
        }

        // Cast to long long for mn * size(): avoid mixed signed int * unsigned size_t arithmetic
        return sum - mn * (long long)nums.size();
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def minMoves(self, nums: list[int]) -> int:
        return sum(nums) - min(nums) * len(nums)
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Accumulating `sum` and `mn` in a single pass avoids two separate traversals via `accumulate` + `min_element`;
- Declaring `sum` as `long long` is essential: the running sum itself overflows `int32`, not just the final multiplication;
- Explicitly casting `(long long)nums.size()` keeps the entire expression in signed 64-bit arithmetic, eliminating mixed-signedness hazards;
- Returning `int` at the end is safe because the problem guarantees the final answer fits in 32-bit signed integers (for instance, `[-10^9, -10^9, 10^9]` gives `2×10^9`, right under `INT_MAX`).

## Test Cases

Covers official examples, single element, all-equal elements, negative numbers, and cases specifically targeting `int32` intermediate overflow (expected values verified via brute-force BFS over all states, trying every choice of which element not to increment):

```cpp
TEST(Daily, 453) {
    Solution s;
    auto check = [&s](vector<int> nums, int expect) { EXPECT_EQ(s.minMoves(nums), expect); };
    // Official examples
    check({1, 2, 3}, 3);  // Example 1: equal after three moves
    check({1, 1, 1}, 0);  // Example 2: already equal
    // Edge cases: single element / all equal
    check({5}, 0);  // For n=1, each move increments 0 elements, trivially equal
    check({7, 7, 7, 7}, 0);
    // Negative numbers (constraints allow -1e9)
    check({-1, -5}, 4);
    check({-5, -3, -1}, 6);
    // Small mixed cases (expected values verified by brute-force BFS state search)
    check({1, 2}, 1);
    check({1, 0, 2}, 3);
    check({5, 1, 3, 2}, 7);
    // Large values & overflow: sum of three -1e9s is -3e9, overflowing int32—intermediates need long long,
    // while the final answer 2000000000 still fits in int32 (guaranteed by problem)
    check({1, 1000000000}, 999999999);
    check({-1000000000, 1000000000}, 2000000000);
    check({-1000000000, -1000000000, 1000000000}, 2000000000);
}
```

## Summary

- "Increment `n - 1` elements by `1`" and "decrement `1` element by `1`" are equivalent in terms of pairwise differences—after this complement transformation, the optimal strategy (reducing everything to the minimum) and formula `sum - n*min` are immediate;
- The problem only guarantees the **final answer** fits in 32-bit integers, whereas `sum` and `n * min` can reach `10^14`: C++ must use `long long` throughout and avoid implicit `int * size_t` mixed arithmetic;
- When unsure about expected values on small cases, a brute-force BFS enumerating which element is left un-incremented at each step provides an independent oracle to cross-check the formula.
