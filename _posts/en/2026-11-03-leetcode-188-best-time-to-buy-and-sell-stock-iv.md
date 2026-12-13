---
lang: en
author: SnailTowardThesun
title: "LeetCode No.188: Best Time to Buy and Sell Stock IV"
categories: LeetCode
tags: [Hard, Array, Dynamic Programming, State Machine]
---

> 188 is the ultimate form of the stock series: two tables `buy[i][j]` and `sell[i][j]` for at most `k` transactions unify 121, 123, and 122; once `k >= n/2`, the transaction limit no longer binds and greedily capturing every upward slope is optimal.

## Problem

LeetCode 188. Best Time to Buy and Sell Stock IV

Difficulty: **Hard**

You are given an integer `k` and an array `prices` where `prices[i]` is the price of a given stock on the `i`-th day.

Design an algorithm to find the **maximum profit**. You may complete at most **k** transactions (buying and selling one share counts as one transaction), and you may not engage in multiple transactions simultaneously (you must sell the stock before you buy again).

Constraints: `1 <= k <= 100`, `1 <= prices.length <= 1000`, `0 <= prices[i] <= 1000`.

### Examples

```text
Input: k = 2, prices = [2,4,1]
Output: 2
Explanation: Buy on day 1 (price = 2) and sell on day 2 (price = 4), profit = 2.
             You don't have to use all k transactions; one transaction is optimal.

Input: k = 2, prices = [3,2,6,5,0,3]
Output: 7
Explanation: Buy on day 2 (price = 2) and sell on day 3 (price = 6), profit = 4;
             then buy on day 5 (price = 0) and sell on day 6 (price = 3), profit = 3. Total = 7.
```

## Approach

**2D State-Machine DP** (`O(n·k)` time, `O(n·k)` space)—a direct generalization of the four-variable rolling DP in Problem 123 ("At Most Two Transactions").

### Clamp `k` First: Transactions Have a Natural Ceiling

One transaction spans at least two days (a buy day and a sell day), so `n` days can fit at most `n // 2` non-overlapping transactions. Clamping `k = min(k, n // 2)` first gives three wins:

- Correctness is untouched—extra transactions beyond `n // 2` could never be used anyway.
- Even when `k <= 100` and `n` reaches 1000, clamping keeps `n·k <= n²/4`, keeping the DP table compact.
- When `k >= n // 2`, the problem reduces to Problem 122 (unlimited transactions), and this DP covers it seamlessly.

### State: Holding / Cash × Transaction Layer

- `buy[i][j]`: maximum profit at the end of day `i` while **holding** a stock, having completed the `(j+1)`-th buy.
- `sell[i][j]`: maximum profit at the end of day `i` with **no stock** (cash), having completed the `(j+1)`-th sell (`j` transactions).
- `sell[i][0]` stays `0`—never having bought ("no trades") is always a valid state.

On day `i`, take `max(hold steady, act today)` for each state:

1. `buy[i][j] = max(buy[i-1][j], sell[i-1][j] - prices[i])`—completing the `(j+1)`-th buy today transitions from the **same layer's** cash state on the previous day.
2. `sell[i][j] = max(sell[i-1][j], buy[i-1][j-1] + prices[i])`—completing the `(j+1)`-th sell today transitions from the **previous layer's** holding state on the previous day.

Notice both transitions read only from **day `i - 1`**, so every transaction naturally spans at least two days (buy yesterday or earlier, sell today), which is why clamping `k <= n // 2` is exact.

Initialization: on day 0, only the first buy is possible, so `buy[0][0] = -prices[0]` and `sell[0][0] = 0`. States with `j >= 1` are unreachable and initialized to `-inf` as sentinels so `max` never picks an invalid state without needing extra `if` guards.

Answer: `max(sell[n-1])`—since "at most `k`" allows fewer than `k` (or zero) transactions, take the maximum across all `sell` layers.

### Tracing the Table for `k = 2, prices = [3,2,6,5,0,3]`

(`sell[i][0] ≡ 0` omitted)

| i | price | buy[i][0] | buy[i][1] | buy[i][2] | sell[i][1] | sell[i][2] |
|---|-------|-----------|-----------|-----------|------------|------------|
| 0 | 3 | -3 | -∞ | -∞ | -∞ | -∞ |
| 1 | 2 | -2 | -∞ | -∞ | -1 | -∞ |
| 2 | 6 | -2 | -7 | -∞ | **4** | -∞ |
| 3 | 5 | -2 | -1 | -∞ | 4 | -2 |
| 4 | 0 | **0** | **4** | -2 | 4 | -1 |
| 5 | 3 | 0 | 4 | -2 | 4 | **7** |

The final result `sell[5][2] = 7` corresponds to the two trades `(buy at 2, sell at 6) + (buy at 0, sell at 3)`. Notice how `buy[4][1] = 4` builds on `sell[3][1] = 4` (second buy on day 5 at price 0) and sells the next day at 3 for 7—the handoff between layers is crystal clear.

### Complexity Analysis

- **Time Complexity**: `O(n·k)`, nested loops updating each state in `O(1)`.
- **Space Complexity**: `O(n·k)` for the `buy` and `sell` tables; since each row depends only on the previous day, this can be space-optimized to `O(k)` with rolling arrays.

## Implementation

```python
class Solution:
    def maxProfit(self, k: int, prices: list[int]) -> int:
        n = len(prices)
        # One transaction takes at least two days (buy + sell), so effective trades <= n // 2
        k = min(k, n // 2)
        # buy[i][j]: max profit at end of day i while holding, after (j+1)-th buy
        # sell[i][j]: max profit at end of day i with cash, after (j+1)-th sell
        buy = [[0] * (k + 1) for _ in range(n)]
        sell = [[0] * (k + 1) for _ in range(n)]

        # Initialization: on day 0 only the first buy is possible; j >= 1 is unreachable
        buy[0][0] = -prices[0]
        sell[0][0] = 0
        for j in range(1, k + 1):
            buy[0][j] = sell[0][j] = float("-inf")

        for i in range(1, n):
            # Layer 0: never sold yet; either keep holding or make the first buy today
            buy[i][0] = max(buy[i - 1][0], sell[i - 1][0] - prices[i])
            for j in range(1, k + 1):
                # (j+1)-th buy today: transition from same-layer cash state of previous day
                buy[i][j] = max(buy[i - 1][j], sell[i - 1][j] - prices[i])
                # (j+1)-th sell today: transition from lower-layer holding state of previous day
                sell[i][j] = max(sell[i - 1][j], buy[i - 1][j - 1] + prices[i])

        # "At most k" allows fewer or zero trades; take the maximum over all sell layers
        return max(sell[n - 1])
```

### Code Walkthrough

- **`-inf` sentinels**: initializing unreachable states (`j >= 1` on day 0) to negative infinity ensures `max` automatically rejects them, avoiding special cases like "not enough days yet for `j` trades."
- **Why `buy[i][0]` is handled separately**: layer-0 holding only comes from continuing an earlier hold or buying for the very first time (`sell[i-1][0] - prices[i]`, which is `-prices[i]`). It follows the exact same formula as higher layers and is separated only to prevent `j - 1` from going out of bounds in `sell[i][j]`.
- **Why return `max(sell[n-1])`**: the optimal plan for "at most `k` transactions" may use fewer than `k` layers—or none at all (`0` on a strictly decreasing sequence)—so we take the maximum across the whole row instead of just `sell[n-1][k]`.
- **Special cases**: setting `k = 1` reduces to Problem 121; `k = 2` matches Problem 123 (which can roll into four `O(1)` variables); `k >= n // 2` matches Problem 122's greedy solution.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()
    # Official example 1: best single trade 4 - 2 = 2
    assert solution.maxProfit(2, [2, 4, 1]) == 2
    # Official example 2: two trades (6-2) + (3-0) = 7
    assert solution.maxProfit(2, [3, 2, 6, 5, 0, 3]) == 7
    # Edge case: single day cannot trade (k is clamped to 0)
    assert solution.maxProfit(100, [5]) == 0
    # Two ascending days: at most one trade 3 - 1 = 2
    assert solution.maxProfit(2, [1, 3]) == 2
    # Strictly decreasing: no trades is optimal
    assert solution.maxProfit(2, [7, 6, 4, 3, 1]) == 0
    # k >= n//2 equals unlimited trades (Problem 122): capture full rise 5 - 1 = 4
    assert solution.maxProfit(10, [1, 2, 3, 4, 5]) == 4
    # Two trades beat one: (4-1) + (8-2) = 9 > single best 8 - 1 = 7
    assert solution.maxProfit(2, [1, 4, 2, 8]) == 9
    # Three trades beat one or two: (4-1)+(8-2)+(9-3) = 15; capped at 2 -> (8-1)+(9-3) = 13
    assert solution.maxProfit(3, [1, 4, 2, 8, 3, 9]) == 15
    assert solution.maxProfit(2, [1, 4, 2, 8, 3, 9]) == 13
```

## Summary

1. The general solution for "at most `k` transactions" adds a **transaction-layer** dimension to the stock state machine: `buy[i][j]` and `sell[i][j]`, where buying stays in the same layer and selling steps up a layer—unifying 121, 122, and 123 as special cases.
2. Two key tricks keep the code clean: `k = min(k, n//2)` prunes unusable trades and bounds DP size, while `-inf` sentinels keep unreachable states out of `max` with zero `if` branches.
3. Transitions depend only on the previous day, so space can be rolled down to `O(k)`; adding a cooldown or transaction fee (309 / 714) simply adjusts the sell transition while reusing the exact same framework.
