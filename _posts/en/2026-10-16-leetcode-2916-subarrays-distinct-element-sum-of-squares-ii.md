---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2916: Subarrays Distinct Element Sum of Squares II"
categories: LeetCode
tags: [Hard, Array, Hash Table, Sliding Window]
---

> Rewriting `f²` as `2×T(f) − f` (where `T` is a triangular number) allows the sum of squares to be incrementally maintained under range `+1` updates—the key step that brings Contribution + Segment Tree into play when the `O(n²)` brute force from 2913 is too slow.

## Problem

LeetCode 2916. Subarrays Distinct Element Sum of Squares II

Difficulty: **Hard** (Biweekly Contest 116 Q4)

You are given a **0-indexed** integer array `nums`.

The **distinct count** of a subarray of `nums` is defined as the **number of distinct values** in that subarray.

Return the **sum of the squares** of distinct counts of **all** subarrays of `nums`.

Since the answer may be very large, return it modulo `10^9 + 7`.

Constraints: `1 <= nums.length <= 10^5`, `1 <= nums[i] <= 10^5`.

### Examples

```
Input: nums = [1,2,1]
Output: 15
Explanation: The six subarrays have distinct counts 1, 1, 1, 2, 2, and 2.
             Sum of squares = 1 + 1 + 1 + 4 + 4 + 4 = 15

Input: nums = [2,2]
Output: 3
Explanation: The three subarrays [2], [2], and [2,2] all have distinct count 1, so sum of squares = 3.
```

## Approach

This is the Hard follow-up to 2913 (the Easy version with `n <= 100`): `n` is increased to `10^5`, making the `O(n²)` brute force TLE. We need an `O(n log n)` solution using the **contribution method + lazy segment tree**.

1. **Enumerate the right endpoint**: let `f(j)` be the distinct count of subarray `nums[j..i]`. The answer is the sum of `s = Σ f(j)²` across every right endpoint `i`, taken modulo `10^9 + 7`.
2. **Simplify via algebraic identity**: a sum of squares cannot be updated directly over a range, so we use `f² = 2*T(f) - f` (where `T(f) = 1+2+…+f` is the `f`-th triangular number) to maintain `ΣT` and `Σf` incrementally. When every `f` in a range increases by 1, `ΔΣT = Σf(old) + range_length` and `ΔΣf = range_length`, so the increment of `s` is simply `2*Σf(old) + range_length`.
3. **Locate the affected range by contribution**: let `j` be the last index (1-based, or `0` if unseen) where `x = nums[i]` appeared. Then every subarray starting in `[j+1, i]` gains a new distinct element `x`, meaning `f` increases by 1 on `[j+1, i]`. We combine querying the old range sum and adding 1 to the range into a single segment tree traversal (`query_and_add1`).
4. **Lazy segment tree**: each node stores its range sum `sum` and a lazy propagation tag `todo`. Push `todo` down before visiting children, and pull `sum` up from children on the way back.

Tracing `nums = [1,2,1]` by hand (`f` lists distinct counts for left endpoints `1..i`):

```
i=1, x=1: last seen j=0, add 1 to [1,1]  old sum=0  Δs = 2*0+1 = 1
          f = [1]                        Σf² = 1    ans = 1
i=2, x=2: last seen j=0, add 1 to [1,2]  old sum=1  Δs = 2*1+2 = 4
          f = [2,1]                      Σf² = 5    ans = 6
i=3, x=1: last seen j=1, add 1 to [2,3]  old sum=1  Δs = 2*1+2 = 4
          f = [2,2,1]                    Σf² = 9    ans = 15
```

### Complexity Analysis

- **Time Complexity**: `O(n log n)`, one segment tree range query + update per element.
- **Space Complexity**: `O(n)`, using `4n` nodes for the segment tree.

## Implementation

```cpp
class Solution {
    vector<long long> sum;
    vector<int> todo;

    void do_(int o, int l, int r, int add) {
        sum[o] += (long long)add * (r - l + 1);
        todo[o] += add;
    }

    // o=1  [l,r] 1<=l<=r<=n
    // Add 1 to [L,R] and return the range sum before adding 1
    long long query_and_add1(int o, int l, int r, int L, int R) {
        if (L <= l && r <= R) {
            long long res = sum[o];
            do_(o, l, r, 1);
            return res;
        }

        int m = (l + r) / 2;
        int add = todo[o];
        if (add != 0) {
            do_(o * 2, l, m, add);
            do_(o * 2 + 1, m + 1, r, add);
            todo[o] = 0;
        }

        long long res = 0;
        if (L <= m) res += query_and_add1(o * 2, l, m, L, R);
        if (m < R) res += query_and_add1(o * 2 + 1, m + 1, r, L, R);
        sum[o] = sum[o * 2] + sum[o * 2 + 1];
        return res;
    }

public:
    int sumCounts(vector<int>& nums) {
        int n = nums.size();
        sum.resize(n * 4);
        todo.resize(n * 4);

        long long ans = 0, s = 0;
        unordered_map<int, int> last;
        for (int i = 1; i <= n; i++) {
            int x = nums[i - 1];
            int j = last.count(x) ? last[x] : 0;
            s += query_and_add1(1, 1, n, j + 1, i) * 2 + i - j;
            ans = (ans + s) % 1'000'000'007;
            last[x] = i;
        }
        return ans;
    }
};
```

### Code Walkthrough

- **The identity is the crux**: `f² = 2*T(f) − f` breaks the sum of squares into two quantities that can be updated incrementally—when a range increases by 1, both deltas follow directly from the old range sum and the range length.
- **Merging query and update**: `query_and_add1` returns the old range sum and applies the `+1` update in a single recursion, avoiding two separate tree traversals and halving the constant factor.
- **Contribution range tracking**: `last` tracks each value's previous occurrence index, so `x` contributes a new distinct value to subarrays whose left endpoints fall in `[j+1, i]`—a standard pattern for "distinct values in subarrays" problems.
- **Overflow check**: `s <= n³ = 10^15` and segment tree sums `<= n² = 10^10`, both well within `long long`, so we only need to take modulo when accumulating `ans`.
- **Pitfall**: internal arrays use `resize` without clearing old values, making `Solution` stateful; each test case must use a fresh instance (matching LeetCode's per-test-case fresh instance semantics).

## Test Cases

```cpp
TEST(Daily, 2916) {
    // Solution uses resize without zeroing previous state in its segment tree arrays,
    // so each test case needs a fresh instance (matching LeetCode's behavior).
    {
        // Official Example 1: distinct counts of the 6 subarrays are 1, 1, 1, 2, 2, 2
        Solution s;
        vector<int> nums = {1, 2, 1};
        EXPECT_EQ(s.sumCounts(nums), 15);
    }

    {
        // Official Example 2: all 3 subarrays have distinct count 1
        Solution s;
        vector<int> nums = {2, 2};
        EXPECT_EQ(s.sumCounts(nums), 3);
    }

    {
        // Hand-calculated case: all distinct elements -> 4*1 + 3*4 + 2*9 + 1*16 = 50
        Solution s;
        vector<int> nums = {1, 2, 3, 4};
        EXPECT_EQ(s.sumCounts(nums), 50);
    }

    // Stress test on random small arrays against O(n^2) brute force
    mt19937 rng(2916);
    for (int t = 0; t < 200; t++) {
        int n = uniform_int_distribution<int>(1, 50)(rng);
        vector<int> nums(n);
        for (auto& x : nums) {
            x = uniform_int_distribution<int>(1, 5)(rng);
        }

        // Brute force: enumerate all subarrays and deduplicate with unordered_set
        int brute = 0;
        for (int i = 0; i < n; i++) {
            unordered_set<int> st;
            for (int j = i; j < n; j++) {
                st.insert(nums[j]);
                brute += (int)st.size() * (int)st.size();
            }
        }

        Solution s;
        EXPECT_EQ(s.sumCounts(nums), brute);
    }

    {
        // Large-scale modulo test: all distinct elements -> sum (n-len+1)*len^2, n = 10^5
        const long long n = 100000, MOD = 1'000'000'007;
        vector<int> nums(n);
        iota(nums.begin(), nums.end(), 1);

        long long expect = 0;
        for (long long len = 1; len <= n; len++) {
            expect = (expect + (n - len + 1) * len % MOD * len) % MOD;
        }

        Solution s;
        EXPECT_EQ(s.sumCounts(nums), (int)expect);
    }
}
```

## Summary

1. When a sum of squares cannot be directly maintained over a range, rewrite `f² = 2*T(f) − f` to reduce it to incrementally maintainable `ΣT` and `Σf`.
2. Using the previous occurrence index to determine the contribution range `[last+1, i]` is a general pattern for subarray distinct-element problems.
3. Merging query and update into a single segment tree recursion with lazy propagation achieves `O(n log n)` overall complexity.
