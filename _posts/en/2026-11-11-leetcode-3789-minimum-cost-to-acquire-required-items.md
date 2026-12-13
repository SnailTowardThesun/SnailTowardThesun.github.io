---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3789: Minimum Cost to Acquire Required Items"
categories: LeetCode
tags: [Medium, Greedy, Math]
---

> "Half off the second item" is classic bundle pricing: pairing becomes worthwhile whenever `costBoth` is less than the sum of the two unit prices. This problem turns everyday retail promotions into an integer program whose total cost is piecewise linear in the bundle count, yielding an O(1) solution by checking the breakpoints.

## Problem

LeetCode 3789. Minimum Cost to Acquire Required Items — Weekly Contest 482

Difficulty: **Medium**

You are given five integers `cost1`, `cost2`, `costBoth`, `need1`, and `need2`. There are three types of items available for purchase:

- **Type 1** items cost `cost1` and satisfy 1 unit of type 1 demand only;
- **Type 2** items cost `cost2` and satisfy 1 unit of type 2 demand only;
- **Type 3** items cost `costBoth` and satisfy 1 unit of type 1 demand and 1 unit of type 2 demand simultaneously.

You need to purchase enough items such that:

- Total units satisfying type 1 demand is **at least** `need1`;
- Total units satisfying type 2 demand is **at least** `need2`.

Return the **minimum** possible total cost to satisfy these requirements.

Constraints:

- `1 <= cost1, cost2, costBoth <= 10^6`
- `0 <= need1, need2 <= 10^9`

### Examples

```text
Input: cost1 = 3, cost2 = 2, costBoth = 1, need1 = 3, need2 = 2
Output: 3
Explanation: Buy 3 type-3 items (3 * 1 = 3): type 1 gets 3 >= 3, type 2 gets 3 >= 2.
Notice the bundle price 1 is cheaper than either individual price—overbuying bundles and "wasting" extra type-2 coverage is still cheaper.
```

```text
Input: cost1 = 5, cost2 = 4, costBoth = 15, need1 = 2, need2 = 3
Output: 22
Explanation: The bundle is too expensive; buy separately for 2*5 + 3*4 = 22.
```

```text
Input: cost1 = 5, cost2 = 4, costBoth = 15, need1 = 0, need2 = 0
Output: 0
Explanation: Nothing needs to be purchased.
```

## Approach

### Total Cost Is Piecewise Linear in Bundle Count

Suppose we buy `x` bundles, `y` type-1 items, and `z` type-2 items. The constraints are `x + y >= need1` and `x + z >= need2`, and we want to minimize `x*costBoth + y*cost1 + z*cost2`. Once `x` is fixed, since individual unit prices are positive, buying extra yields no benefit, so the optimal `y` and `z` simply fill the exact remaining gaps: `y = max(need1 - x, 0)` and `z = max(need2 - x, 0)`.

Substituting these in, `f(x) = x*costBoth + max(need1-x, 0)*cost1 + max(need2-x, 0)*cost2` is a **piecewise linear** function. Let `small_n` be the smaller demand, `large_n` be the larger demand, and `large_c` be the unit price of the larger-demand side:

- `0 <= x <= small_n`: slope is `costBoth - cost1 - cost2`;
- `small_n <= x <= large_n`: slope is `costBoth - large_c`;
- `x >= large_n`: slope is positive `costBoth`, so buying more only increases the cost.

Within each linear segment, the minimum can always be attained at an endpoint, so we only need to check `0`, `small_n`, and `large_n`. (If a slope is zero, interior points are also optimal, but checking the endpoints still suffices.)

### Three Branches

1. **Zero demand**: if `need1 == need2 == 0`, return 0;
2. **Bundle is not cheaper** (`cost1 + cost2 <= costBoth`): buying each pair separately is no worse than bundling, so return `need1*cost1 + need2*cost2`;
3. **Bundle is worthwhile** (`costBoth < cost1 + cost2`): let the side with greater demand be `large` (demand `large_n`, unit price `large_c`), and the smaller side have demand `small_n`:
   - Pair all `small_n` units of the smaller side using bundles at `costBoth` each, costing `small_n * costBoth`;
   - For the remaining `large_n - small_n` units on the larger side, pay `min(large_c, costBoth)` per unit—if the bundle price is even lower than `large_c`, continuing to buy bundles (wasting the smaller-side coverage) is cheaper. **Example 1 illustrates this exact trap**: 1 remaining unit of type 1 costs 3 individually, whereas an extra bundle only costs 1.

### Walkthrough of Example 1 (cost1=3, cost2=2, costBoth=1, need1=3, need2=2)

- `3 + 2 = 5 > 1`, so we enter the bundle branch;
- `need1(3) >= need2(2)`: `large` = type 1 (unit price 3), `small_n = 2`;
- Paired part: `2 * 1 = 2`;
- Remaining 1 unit of type 1: `min(1*3, 1*1) = 1`;
- Total cost: `2 + 1 = 3`.

### Complexity Analysis

- Time Complexity: `O(1)`;
- Space Complexity: `O(1)`;
- Integer Overflow Safety: `need` is up to `10^9` and unit cost is up to `10^6`, so the optimal total cost is at most `10^15` (buying all bundles suffices), far exceeding `INT_MAX`. C++ must use `long long` (Python handles arbitrary-precision integers natively).

## Implementation

The C++ and Python implementations correspond line-by-line; the only difference is C++ requiring `1LL` to prevent 32-bit overflow. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt3789-cpp" name="lt3789" checked>
  <input type="radio" id="lt3789-py" name="lt3789">
  <div class="lang-tab-nav">
    <label for="lt3789-cpp">C++</label>
    <label for="lt3789-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    long long minimumCost(int cost1, int cost2, int costBoth, int need1, int need2) {
        if (need1 == 0 && need2 == 0) {
            return 0;
        }

        // Bundle is not cheaper than buying separately: buy all individually
        if ((cost1 + cost2) <= costBoth) {
            return 1LL * need1 * cost1 + 1LL * need2 * cost2;
        }

        // Bundle is worthwhile: distinguish the larger/smaller demand side (if equal, either can be large;
        // the smaller side's unit price is unused—its entire demand is covered by bundles)
        long long large_c = cost1;
        long long large_n = need1;
        long long small_n = need2;

        if (need1 < need2) {
            large_c = cost2;
            large_n = need2;
            small_n = need1;
        }

        // Cover the entire smaller side with bundles at costBoth per pair (cheaper than cost1 + cost2)
        long long scope_score = small_n * costBoth;

        // Remaining units on the larger side: pick cheaper between individual large_c and extra bundles (wasting smaller-side coverage)
        long long diff_score = min((large_n - small_n) * large_c, (large_n - small_n) * costBoth);

        return scope_score + diff_score;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def minimumCost(self, cost1: int, cost2: int, costBoth: int, need1: int, need2: int) -> int:
        if need1 == 0 and need2 == 0:
            return 0

        # Bundle is not cheaper than buying separately: buy all individually
        if cost1 + cost2 <= costBoth:
            return cost1 * need1 + cost2 * need2

        # Bundle is worthwhile: distinguish the larger/smaller demand side (if equal, either can be large;
        # the smaller side's unit price is unused—its entire demand is covered by bundles)
        if need1 > need2:
            large_c, large_n, small_n = cost1, need1, need2
        else:
            large_c, large_n, small_n = cost2, need2, need1

        # Cover the entire smaller side with bundles at costBoth per pair (cheaper than cost1 + cost2)
        scope_score = small_n * costBoth

        # Remaining units on the larger side: pick cheaper between individual large_c and extra bundles (wasting smaller-side coverage)
        diff_score = min((large_n - small_n) * large_c, (large_n - small_n) * costBoth)

        return scope_score + diff_score
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **Two pitfalls in Branch 3**: first, the remaining surplus belongs only to the larger side, yet its unit cost must be `min(large_c, costBoth)`—a bundle can be "overbought" as a substitute for a single item; second, the number of paired units is fixed at `small_n`, because whenever `costBoth < cost1 + cost2`, every matched pair should use a bundle;
- Larger vs. smaller side is determined by **demand**, not unit price: only the side with larger `need` has leftover units to cover, while unit price only affects the per-unit cost of that surplus;
- The smaller side's unit price is never needed in Branch 3 (its demand is completely covered by bundles), so we intentionally omit that variable to avoid unused assignments;
- In C++, `1LL *` and `long long` locals are mandatory: `10^9 * 10^6 = 10^15`, which causes signed 32-bit integer overflow (undefined behavior) if kept as `int`.

## Test Cases

Covers the three official examples, one-sided zero demand (both bundle-cheaper and single-cheaper directions), equal demands, symmetry (`need2 > need1`), and the `long long` overflow boundary:

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: bundle price 1 < either unit price, cover leftover large units with bundles too ----
    assert solution.minimumCost(3, 2, 1, 3, 2) == 3

    # ---- Official Example 2: bundle too expensive, buy everything separately ----
    assert solution.minimumCost(5, 4, 15, 2, 3) == 22

    # ---- Official Example 3: zero demand ----
    assert solution.minimumCost(5, 4, 15, 0, 0) == 0

    # ---- One-sided zero: only one side left, take min(large unit price, bundle price) per unit ----
    assert solution.minimumCost(100, 50, 1, 0, 3) == 3  # bundle price 1 < cost2, cover with bundles
    assert solution.minimumCost(100, 50, 60, 7, 0) == 420  # large unit price 100 > bundle price 60, use bundles
    assert solution.minimumCost(50, 100, 60, 7, 0) == 350  # large unit price 50 < bundle price 60, buy individually

    # ---- Equal demands: no surplus, pair everything with bundles ----
    assert solution.minimumCost(4, 4, 6, 5, 5) == 30

    # ---- Symmetry: when need2 > need1, larger side is type 2 ----
    assert solution.minimumCost(2, 10, 3, 1, 4) == 12  # 1 bundle (3) + 3 * min(10, 3) = 12

    # ---- Overflow boundary: 1e9 demand * 1e6 cost = 1e15 (requires long long in C++) ----
    assert solution.minimumCost(1000000, 1000000, 1000000, 1000000000, 1000000000) == 10**15
```

On the C++ side, `TEST(Daily, 3789)` asserts the same 9 categories of test cases and passes `./tests --gtest_filter='Daily.3789*'`. Before submission, a brute-force check enumerating bundle count `c` (with `y` and `z` set to the minimum needed to fill the remaining gaps) was cross-checked on 2,000 random inputs, matching the greedy solution on every case.

## Summary

- Parameterizing the purchase plan as a piecewise linear function of the bundle count `x` guarantees the optimum occurs at an endpoint: all individual, paired + surplus, or all bundles—three branches converge in `O(1)`;
- Two common traps: the surplus must allow "overbuying bundles as single items" (Example 1), and the larger vs. smaller side is determined by demand rather than price;
- With `need` up to `10^9` and unit cost up to `10^6`, totals reach `10^15`, exceeding 32-bit `int`—use `long long` throughout in C++ and do not omit `1LL *`.
