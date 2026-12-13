---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3736: Minimum Moves to Equal Array Elements III"
categories: LeetCode
tags: [Easy, Array, Math, Brainteaser]
---

> 453 pulls everything down to the minimum, 462 meets in the middle at the median, and 3736 pushes everything up to the maximum—this problem completes the "Minimum Moves" trilogy: a one-word tweak in the rules picks a different summary statistic as the optimal target, making a textbook controlled experiment.

## Problem

LeetCode 3736. Minimum Moves to Equal Array Elements III

Difficulty: **Easy**

You are given an integer array `nums`. In one move, you may increase **any single element** `nums[i]` by 1. Return the minimum total number of moves required to make all elements in the array equal.

Constraints:

- `1 <= nums.length <= 100`
- `1 <= nums[i] <= 100`

### Examples

```text
Input: nums = [2,1,3]
Output: 3
Explanation: Increment nums[0] from 2 to 3 (1 move), and nums[1] from 1 to 3 (2 moves). All elements become 3.
```

```text
Input: nums = [4,4,5]
Output: 2
Explanation: Increment both 4s by 1 to reach 5, taking 2 moves in total.
```

## Approach

### Only Increments Allowed: Target Is Locked at the Maximum

Suppose every element eventually equals a common value `V`:

1. Since each move only adds 1 and nothing can decrease an element, `V` must be `>=` every element—that is, `V >= max(nums)`, otherwise larger elements can never reach `V`.
2. Each move increases the array sum by **exactly** 1, so raising the total from `sum` to `n * V` always takes `n * V - sum` moves, regardless of how moves are distributed across elements.
3. `n * V - sum` strictly increases with `V`, so the minimum feasible target `V = max` is optimal, giving `n * max - sum = Σ(max - nums[i])`.

Intuitively, each element simply needs `max - nums[i]` increments to catch up to the maximum; summing those gaps yields the answer. For `[2,1,3]`, the gaps are `1 + 2 + 0 = 3`.

### The Trilogy Compared

| Problem | Single Move | Equivalent View | Optimal Target | Answer |
|---------|-------------|-----------------|----------------|--------|
| 453 | `n−1` elements `+1` | Complement ≈ 1 element `−1` | Minimum | `sum - n*min` |
| 462 | Any 1 element `±1` | Target chosen freely | Median | `Σ\|xᵢ - mid\|` |
| 3736 | Any 1 element `+1` | Increase-only | Maximum | `n*max - sum` |

In 453, the complementary view (incrementing `n−1` elements by 1 equals incrementing all by 1 and decrementing 1 element by 1, since uniform shifts preserve equality) drives the target to the minimum; in 462, two-way adjustments let the target settle freely at the median; here, one-way increments force the target up to the maximum. Same problem family, slight rule variation, and each lands on a different classic statistic.

Note: never write 453's answer as `n*max - sum`—that is the formula for "increment one element by 1 per move," which is this problem. Remembering the two formulas as mirror images prevents mixing them up.

### Complexity Analysis

- Time Complexity: `O(n)` (finding the maximum and computing the sum; C++ gathers both in a single pass).
- Space Complexity: `O(1)`

## Implementation

Python uses `max` plus a generator sum, C++ tracks both the maximum and sum in one pass, and Rust finishes concisely with `iter().max()` and `map(...).sum()`. Click the tabs to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt3736-cpp" name="lt3736" checked>
  <input type="radio" id="lt3736-py" name="lt3736">
  <input type="radio" id="lt3736-rust" name="lt3736">
  <div class="lang-tab-nav">
    <label for="lt3736-cpp">C++</label>
    <label for="lt3736-py">Python</label>
    <label for="lt3736-rust">Rust</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
int minMoves(vector<int>& nums) {
    long long total = 0;  // sum of all elements
    int mm = 0;           // maximum value (constraints guarantee nums[i] >= 1, so starting at 0 is safe)
    for (auto i : nums) {
        mm = max(mm, i);
        total += i;
    }

    // Answer = n*max - sum: sum of gaps for raising each element to max
    return mm * nums.size() - total;
}
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def minMoves(self, nums: list[int]) -> int:
        mm = max(nums)
        return sum((mm - i) for i in nums)
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight rust %}
pub fn min_moves(nums: Vec<i32>) -> i32 {
    let mm = *nums.iter().max().unwrap();  // constraints guarantee n >= 1, so unwrap is safe
    nums.iter().map(|&x| mm - x).sum()
}
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Python does two passes via `max(nums)` and a generator expression, while C++ accumulates `mm` and `total` in a single pass. Both are `O(n)`—pick whichever feels cleaner.
- Initializing `mm = 0` in C++ works only because `nums[i] >= 1` is guaranteed here; if all elements could be negative, initialize from `nums[0]` or `INT_MIN` instead (starting at `0` still works for non-negative arrays containing `0`, so be careful when adapting this across problems).
- In `mm * nums.size()`, multiplying `int` by `size_t` promotes `mm` to unsigned 64-bit: here the product is at most 10,000 and the answer is at most 9,801, so `long long` for `total` is extra headroom rather than strictly required—still a good detail to keep in mind.
- In Rust, every term `(mm - x)` is non-negative and the sum fits well within `i32`.

## Test Cases

Covers the official examples, single-element and all-equal zero-cost cases, maximum at the front/back, multiple minimums/maximums, unsorted arrays, and upper-bound sizes:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.minMoves([2, 1, 3]) == 3  # Example 1: 2->3 once, 1->3 twice
    assert solution.minMoves([4, 4, 5]) == 2  # Example 2: two 4s each +1
    # Edge cases: single element / all equal (zero cost)
    assert solution.minMoves([1]) == 0
    assert solution.minMoves([7, 7, 7]) == 0
    # Maximum at start or end does not change the result
    assert solution.minMoves([100, 1]) == 99
    assert solution.minMoves([1, 100]) == 99
    # Multiple minimums raised together: three 1s each need 99
    assert solution.minMoves([1, 1, 1, 100]) == 297
    # Multiple maximums: gaps only on smaller elements
    assert solution.minMoves([5, 5, 3]) == 2
    # Small unsorted array
    assert solution.minMoves([3, 1, 2]) == 3
    # Upper-bound scale: 99 ones + one 100 -> 99*(100-1) = 9801
    assert solution.minMoves([1] * 99 + [100]) == 9801
    # Full value range small array
    assert solution.minMoves(list(range(1, 101))) == sum(range(100))  # gaps 99+98+...+0
```

## Summary

- Increment-only moves lock the target at `max`; since each move increases the total sum by 1, the move count `n*V - sum` grows with `V`, making the smallest feasible `V` optimal.
- Keep the trilogy together: the move rule determines the equivalent view, which determines the optimal target statistic (min / median / max), and 453 and 3736 have mirror-image formulas.
- Small constraints (`n <= 100`, values `<= 100`) signal a reasoning problem rather than a performance test—write the direct `O(n)` pass without sorting.
