---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1621: Number of Sets of K Non-Overlapping Line Segments"
categories: LeetCode
tags: [Hard, Greedy, Math]
---

> Counting non-overlapping intervals shares the same roots as task scheduling and resource allocation; this problem also hides a "stars and bars" combinatorial model whose answer equals C(n+k-1, 2k).

## Problem

LeetCode 1621. Number of Sets of K Non-Overlapping Line Segments

Difficulty: **Hard**

Given `n` points on a 1-D plane, where the `i`-th point (from `0` to `n-1`) is at `x = i`, find the number of ways we can draw **exactly** `k` non-overlapping line segments such that each segment covers two or more points.

- The endpoints of each segment must have integral coordinates and cannot be the same point.
- The `k` line segments do not share any common points except that **endpoints can be shared** (two adjacent segments may touch end-to-end).
- Return the answer modulo `10^9 + 7`.

### Examples

```
Example 1:
Input: n = 4, k = 2
Output: 5

Example 2:
Input: n = 3, k = 1
Output: 3
Explanation: With 3 points, we can draw 3 segments: [0,1], [1,2], and [0,2].

Example 3:
Input: n = 3, k = 2
Output: 1
Explanation: The only valid way is [0,1] and [1,2], which share endpoint 1 (allowed).
```

## Approach

### State Definition

Define:

```
dp[i][j] = number of ways to draw j non-overlapping segments using only points 0..i
```

Note that point `i` does not have to be used by any segment. Splitting by whether the rightmost point `i` is used:

1. **Point `i` is not part of any segment**: all `j` segments lie within `0..i-1`, giving `dp[i-1][j]` ways.
2. **Point `i` is the right endpoint of the last segment**: let that segment be `[t, i]` (`t < i`). The remaining `j-1` segments to its left use only points `0..t`. Since sharing an endpoint is allowed, there are `dp[t][j-1]` ways for those segments. Summing over all valid `t` gives all such configurations.

This yields the base recurrence:

```
dp[i][j] = dp[i-1][j] + Σ dp[t][j-1]   (t = 0..i-1)
```

Evaluating this sum directly takes O(n²k) time.

### Eliminating the Sum via Adjacent Difference

Write the recurrences for `i` and `i-1` side by side:

```
dp[i][j]   = dp[i-1][j] + Σ dp[t][j-1]   (t = 0..i-1)
dp[i-1][j] = dp[i-2][j] + Σ dp[t][j-1]   (t = 0..i-2)
```

Subtracting the second equation from the first cancels the entire summation except for `dp[i-1][j-1]`:

```
dp[i][j] = 2 * dp[i-1][j] + dp[i-1][j-1] - dp[i-2][j]
```

This reduces each transition to O(1), bringing the overall time complexity down to O(nk).

### Base Cases & Modulo Arithmetic

- `dp[i][0] = 1`: there is 1 way to draw 0 segments (the empty set).
- When `i < j`, there are not enough points to form `j` segments, so the count is 0. Since the DP table is initialized to 0, the inner loop can start directly at `i = j`.
- When `i < 2`, `dp[i-2][j]` is out of bounds and is treated as 0.
- Because the transition includes subtraction, `% mod` may produce a negative value, so we add `mod` back when needed.

### Hand-Tracing n = 4, k = 2

| dp[i][j] | j=0 | j=1 | j=2 |
|----------|-----|-----|-----|
| i=0 | 1 | 0 | 0 |
| i=1 | 1 | 1 | 0 |
| i=2 | 1 | 3 | 1 |
| i=3 | 1 | 6 | **5** |

The result `dp[3][2] = 5` matches Example 1.

### Extension: Combinatorial Perspective

With a classic transformation that inserts `k-1` virtual separator points to model shared endpoints, the problem becomes choosing `2k` endpoints out of `n+k-1` positions:

```
answer = C(n+k-1, 2k)
```

Checking the examples: C(5,4) = 5, C(3,2) = 3, C(4,4) = 1—all match. Precomputing factorials and modular inverses solves this in O(n+k), offering a neat alternative to DP.

### Complexity Analysis

- **Time Complexity**: O(nk), with an O(1) transition for each state.
- **Space Complexity**: O(nk); since each transition only depends on the previous row and the previous state in the current row, this can be further optimized to O(n) with a rolling array.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    int numberOfSets(int n, int k) {
        const int mod = 1000000007;
        // dp[i][j]: number of ways to draw j non-overlapping segments using points 0..i
        vector<vector<long long>> dp(n, vector<long long>(k + 1, 0));

        // Base case: 1 way to draw 0 segments
        for (auto i = 0; i < n; i++) {
            dp[i][0] = 1;
        }

        for (int j = 1; j <= k; j++) {
            // When i < j there are too few points (count is 0), so start at i = j
            for (int i = j; i < n; i++) {
                long long option1 = dp[i - 1][j];
                long long option2 = dp[i - 1][j - 1];
                long long option3 = (i >= 2) ? dp[i - 2][j] : 0;

                // Transition: dp[i][j] = 2*dp[i-1][j] + dp[i-1][j-1] - dp[i-2][j]
                long long res = (2 * option1 + option2 - option3) % mod;
                // Adjust if subtraction yields a negative remainder
                res = res < 0 ? res + mod : res;
                dp[i][j] = res;
            }
        }

        return dp[n - 1][k];
    }
};
```
{% endraw %}

### Code Walkthrough

- Use `long long` for DP states: before taking modulo, `2 * option1` can reach nearly 2×10⁹, which approaches the `int` limit, so 64-bit integers prevent overflow.
- Starting the inner loop at `i = j` skips all unreachable states where `i < j`.
- Adding `mod` once suffices to fix negative remainders: since all three terms lie in `[0, mod)`, the expression before `% mod` is strictly greater than `-mod`, so at most one `+ mod` brings it back into `[0, mod)`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1621) {
    Solution s;
    auto n = 4;
    auto k = 2;
    auto ret = s.numberOfSets(n, k);
    EXPECT_EQ(ret, 5);

    // Basic case: 1 segment among 3 points -> C(3,2) = 3 ways
    EXPECT_EQ(s.numberOfSets(3, 1), 3);

    // Edge case: 2 segments among 3 points must share an endpoint -> 1 way
    EXPECT_EQ(s.numberOfSets(3, 2), 1);
}
```
{% endraw %}

## Summary

The DP state for this Hard problem is fairly intuitive (splitting on the rightmost endpoint), while the real trick lies in compressing the O(n²k) prefix-sum transition into O(nk) by subtracting adjacent recurrences—a standard technique for prefix-sum counting DPs. In implementation, watch out for two details: using `long long` for `2 * dp` to avoid overflow, and adjusting negative remainders caused by subtraction. Once you understand the DP, revisiting `C(n+k-1, 2k)` reveals that DP and stars-and-bars are just two lenses on the exact same combinatorial object.
