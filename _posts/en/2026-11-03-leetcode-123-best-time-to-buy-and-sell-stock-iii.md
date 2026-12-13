---
lang: en
author: SnailTowardThesun
title: "LeetCode No.123: Best Time to Buy and Sell Stock III"
categories: LeetCode
tags: [Hard, Array, Dynamic Programming, State Machine]
---

> The stock series is a textbook showcase of state-machine DP: 121 uses a single-variable greedy pass for one transaction, 122 sums every uphill slope for unlimited transactions, and 123 rolls four states (`buy`/`sell` × 2) for at most two transactions—which generalizes directly to `2k` states for "at most `k` transactions."

## Problem

LeetCode 123. Best Time to Buy and Sell Stock III

Difficulty: **Hard**

You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`-th day.

Find the **maximum profit** you can achieve. You may complete **at most two** transactions (a buy followed by a sell counts as one transaction), and you may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

Constraints: `1 <= prices.length <= 10^5`, `0 <= prices[i] <= 10^5`.

### Examples

```text
Input: prices = [3,3,5,0,0,3,1,4]
Output: 6
Explanation: Buy on day 4 (price = 0) and sell on day 6 (price = 3), profit = 3;
             then buy on day 7 (price = 1) and sell on day 8 (price = 4), profit = 3, for a total of 6.

Input: prices = [1,2,3,4,5]
Output: 4
Explanation: Buy on day 1 and sell on day 5, profit = 4; a single transaction is already optimal.

Input: prices = [7,6,4,3,1]
Output: 0
Explanation: Prices are monotonically decreasing, so making no transactions is optimal.
```

## Approach

**State-Machine DP** (`O(n)` time, `O(1)` space), rolling four states across days:

- `buy1`: maximum profit after completing the 1st buy (currently holding)
- `sell1`: maximum profit after completing the 1st sell
- `buy2`: maximum profit after completing the 2nd buy (currently holding)
- `sell2`: maximum profit after completing the 2nd sell

On day `i`, transition in dependency order (`max(keep previous state, act today)`):

1. `buy1 = max(buy1, -prices[i])` — make the 1st buy today;
2. `sell1 = max(sell1, buy1 + prices[i])` — make the 1st sell today;
3. `buy2 = max(buy2, sell1 - prices[i])` — make the 2nd buy today;
4. `sell2 = max(sell2, buy2 + prices[i])` — make the 2nd sell today.

Initialize `buy1 = buy2 = -prices[0]` and `sell1 = sell2 = 0`. The answer is `sell2`.

**Two correctness notes**:
- "At most two transactions" implies `sell2 >= sell1 >= 0`—completing fewer transactions is naturally included in the state definitions, and doing nothing yields `0`;
- Buying and selling on the same day yields `0` profit, which is equivalent to doing one fewer transaction, so updating directly with **today's newly updated values** preserves correctness and avoids splitting into separate-day cases.

Tracing `prices = [3,3,5,0,0,3,1,4]` by hand:

| i | price | buy1 | sell1 | buy2 | sell2 |
|---|-------|------|-------|------|-------|
| 0 | 3 | -3 | 0 | -3 | 0 |
| 1 | 3 | -3 | 0 | -3 | 0 |
| 2 | 5 | -3 | 2 | -3 | 2 |
| 3 | 0 | **0** | 2 | **2** | 2 |
| 4 | 0 | 0 | 2 | 2 | 2 |
| 5 | 3 | 0 | **3** | 2 | **5** |
| 6 | 1 | 0 | 3 | 2 | 5 |
| 7 | 4 | 0 | **4** | 2 | **6** |

The final `sell2 = 6` corresponds cleanly to the two transactions: buy at `0` / sell at `3`, plus buy at `1` / sell at `4`.

### Complexity Analysis

- **Time Complexity**: `O(n)`, a single linear pass;
- **Space Complexity**: `O(1)`, four rolling variables.

## Implementation

The C++ and Python state-machine transitions align line-by-line. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt123-cpp" name="lt123" checked>
  <input type="radio" id="lt123-py" name="lt123">
  <div class="lang-tab-nav">
    <label for="lt123-cpp">C++</label>
    <label for="lt123-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int n = prices.size();
        // Init: treat day 0 as already bought (both 1st and 2nd; same-day buy/sell yields 0)
        int buy1 = -prices[0], buy2 = -prices[0];
        int sell1 = 0, sell2 = 0;

        for (int i = 1; i < n; i++) {
            buy1 = max(buy1, -prices[i]);          // 1st buy today
            sell1 = max(sell1, buy1 + prices[i]);  // 1st sell today
            buy2 = max(buy2, sell1 - prices[i]);   // 2nd buy today
            sell2 = max(sell2, buy2 + prices[i]);  // 2nd sell today
        }

        return sell2;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        n = len(prices)
        # Init: treat day 0 as already bought (both 1st and 2nd; same-day buy/sell yields 0)
        buy1 = buy2 = -prices[0]
        sell1 = sell2 = 0

        for i in range(1, n):
            buy1 = max(buy1, -prices[i])  # 1st buy today
            sell1 = max(sell1, buy1 + prices[i])  # 1st sell today
            buy2 = max(buy2, sell1 - prices[i])  # 2nd buy today
            sell2 = max(sell2, buy2 + prices[i])  # 2nd sell today

        return sell2
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **Transition order matches dependency order**: `buy1 -> sell1 -> buy2 -> sell2` updates sequentially using today's new values, so the 2nd buy can immediately build upon "just sold the 1st transaction today" (same-day buy and sell adds `0`, which is valid and lossless);
- **Initial state**: `buy1 = buy2 = -prices[0]` assumes buying on day 0 as the baseline, and subsequent `max` operations naturally pick cheaper entry prices;
- **Why return `sell2`**: staying out of the market (`0` profit) is always valid when at most two transactions are allowed, and the state definitions guarantee `sell2` is non-decreasing and subsumes both the 0-transaction and 1-transaction cases;
- **Generalization**: expanding the buy/sell variables into arrays of size `2k` gives the general solution for LeetCode 188 (Best Time to Buy and Sell Stock IV, at most `k` transactions), which specializes to these four variables when `k = 2`.

## Test Cases

```cpp
TEST(top150, 123) {
    Solution s;

    // Official example 1: two transactions 3 + 3 = 6
    vector<int> prices1{3, 3, 5, 0, 0, 3, 1, 4};
    EXPECT_EQ(s.maxProfit(prices1), 6);

    // Official example 2: single transaction is optimal 5 - 1 = 4
    vector<int> prices2{1, 2, 3, 4, 5};
    EXPECT_EQ(s.maxProfit(prices2), 4);

    // Official example 3: monotonically decreasing, no transaction
    vector<int> prices3{7, 6, 4, 3, 1};
    EXPECT_EQ(s.maxProfit(prices3), 0);

    // Boundary: single day, cannot trade
    vector<int> prices4{2};
    EXPECT_EQ(s.maxProfit(prices4), 0);

    // Two transactions beat one: (4-1) + (8-2) = 9 > best single 8 - 1 = 7
    vector<int> prices5{1, 4, 2, 8};
    EXPECT_EQ(s.maxProfit(prices5), 9);
}
```

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.maxProfit([3, 3, 5, 0, 0, 3, 1, 4]) == 6
    assert solution.maxProfit([1, 2, 3, 4, 5]) == 4
    assert solution.maxProfit([7, 6, 4, 3, 1]) == 0
    # Boundary: single day, cannot trade
    assert solution.maxProfit([2]) == 0
    # Two transactions beat one: (4-1) + (8-2) = 9 > best single 8 - 1 = 7
    assert solution.maxProfit([1, 4, 2, 8]) == 9
    # Two monotonic days: only one transaction 3 - 1 = 2
    assert solution.maxProfit([1, 3]) == 2
```

## Summary

1. "At most `k` transactions" stock problems fit state-machine DP: each day updates every state via `max(hold steady, act today)`, which reduces to four rolling variables when `k = 2`;
2. Updating in the order `buy1 -> sell1 -> buy2 -> sell2` with today's values keeps same-day buy-and-sell profit at `0`, naturally covering fewer than two transactions;
3. The same pattern generalizes to LeetCode 188 (at most `k` transactions with `2k` states); cooldown variants add an extra cooldown state, while transaction-fee variants deduct the fee on buy or sell transitions.
