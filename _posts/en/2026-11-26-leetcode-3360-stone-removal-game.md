---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3360: Stone Removal Game"
categories: LeetCode
tags: [Easy, Simulation, Math]
---

> Each move's stone count is fixed by the previous move. The initial pile size only determines which turn runs out of stones, so the winner is decided purely by the number of completed turns.

## Problem

Alice and Bob take turns removing stones from a single pile, with Alice going first. Alice must remove 10 stones on her first turn, and each subsequent turn must remove 1 fewer stone than the previous turn. The first player who cannot make a valid move loses. Given an initial pile size `n` between 1 and 50, determine whether Alice wins. [LeetCode 3360. Stone Removal Game (Easy)](https://leetcode.com/problems/stone-removal-game/description/)

### Examples

```text
n = 12 → True.  Alice removes 10 stones leaving 2; Bob cannot remove 9 stones.
n = 1  → False. Alice cannot even remove 10 stones on the first turn.
```

## Approach

First check whether Alice can complete her opening move of 10 stones. Then store the required removal counts `10, 9, ..., 1` in `helpers`. At index `i`, `i` moves have already succeeded. If the remaining stones `n < helpers[i]`, the current player loses: even indices belong to Alice and odd indices belong to Bob, so Alice wins if and only if the shortage occurs on an odd index.

For instance, 18 and 19 stones differ by just one yet flip the outcome: with 18 stones, Alice takes 10 and leaves Bob with 8 (< 9), so Alice wins; with 19 stones, Bob takes all 9 remaining stones, leaving Alice with 0 on the next turn. Only strictly fewer stones (`n < helpers[i]`) counts as a failure — taking the exact remaining count succeeds.

### Complexity Analysis

The first 7 turns consume `10 + 9 + 8 + 7 + 6 + 5 + 4 = 49` stones, and completing the 8th turn requires 52. With `n <= 50`, at most 7 turns can succeed, and `helpers` has a fixed length of 10. Both time and extra space are `O(1)`.

## Implementation

C++ builds the turn sequence in a `vector`, while Python uses `list(range(10, 0, -1))`.

<div class="lang-tabs">
  <input type="radio" id="lt3360-cpp" name="lt3360-lang" checked>
  <input type="radio" id="lt3360-py" name="lt3360-lang">
  <div class="lang-tab-nav">
    <label for="lt3360-cpp">C++</label>
    <label for="lt3360-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <vector>

using namespace std;

class Solution {
   public:
    bool canAliceWin(int n) {
        if (n < 10) {
            return false;
        }

        vector<int> helpers;
        for (int i = 10; i > 0; i--) {
            helpers.emplace_back(i);
        }

        for (int i = 0; i < helpers.size(); i++) {
            if (n < helpers[i]) {
                return i % 2 == 1 ? true : false;
            }

            n = n - helpers[i];
        }
        return false;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def canAliceWin(self, n: int) -> bool:
        if n < 10:
            return False

        helpers =list(range(10, 0, -1))
        for i in range(len(helpers)):
            if n < helpers[i]:
                return True if i % 2 == 1 else False
            n = n - helpers[i]

        return False
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

If `n < 10`, Alice loses immediately and we return `false`. For `n = 12`: index `0` deducts Alice's 10 stones (leaving 2); index `1` checks Bob's required 9 stones, finds `2 < 9`, and since `1 % 2 == 1`, returns `true`.

## Test Cases

We can independently verify the simulation against cumulative stone thresholds. The cumulative totals for the first 8 turns are `10, 19, 27, 34, 40, 45, 49, 52`. Alice wins whenever she completes an odd-numbered move and Bob cannot make the next one, matching the four intervals below:

```python
solution = Solution()
for n in range(1, 51):
    alice_wins = 10 <= n < 19 or 27 <= n < 34 or 40 <= n < 45 or 49 <= n <= 50
    assert solution.canAliceWin(n) == alice_wins, n
```

## Summary

Each successful turn decreases the next required removal by 1 and swaps the active player. Finding the first turn where the remaining stones fall short immediately determines the winner.
