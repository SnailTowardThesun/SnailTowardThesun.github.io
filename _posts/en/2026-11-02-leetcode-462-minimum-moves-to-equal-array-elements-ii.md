---
lang: en
author: SnailTowardThesun
title: "LeetCode No.462: Minimum Moves to Equal Array Elements II"
categories: LeetCode
tags: [Medium, Array, Sorting, Median, Brainteaser]
---

> The median minimizes absolute deviations, whereas the mean minimizes squared deviations—that statistical fact is the exact dividing line between this problem and Problem 453. The mean gets pulled by outliers, while the median stands rock solid, which is also the starting point of robust statistics.

## Problem

LeetCode 462. Minimum Moves to Equal Array Elements II

Difficulty: **Medium**

Given an integer array `nums` of size `n`, return the minimum number of moves required to make all array elements equal. In one move, you can **increment or decrement** an element of the array by `1`. Test cases are designed so that the answer will fit in a 32-bit integer.

Constraints:

- `1 <= n <= 10^5`
- `-10^9 <= nums[i] <= 10^9`

### Examples

```text
Input: nums = [1,2,3]
Output: 2
Explanation: [1,2,3] => [2,2,3] => [2,2,2], incrementing 1 by 1 and decrementing 3 by 1.
```

```text
Input: nums = [1,10,2,9]
Output: 16
```

## Approach

### One Word Apart from Problem 453, Completely Different Answer

In its sister problem 453, each move increments **`n - 1` elements** by `1`. Taking the complement, that is equivalent to decrementing one element by `1`, which forces the optimal target down to the minimum value and gives `sum - n * min`. Here, each move increments **or** decrements **any single** element by `1`—the target value can be chosen freely, turning the question into: **which target minimizes the sum of absolute deviations from all elements?**

### Why the Median Instead of the Mean

Let the target be `t`, with total cost `f(t) = Σ|x_i - t|`. Shifting `t` one step to the right saves `1` for every element on the right and costs `1` more for every element on the left. Suppose there are `r` elements to the right of `t`:

- `r > n - r` (`t` is to the left of the median): net savings, keep moving right;
- `r < n - r`: net loss, do not move right;
- The equilibrium lies right at the median—**when `n` is even, every point between the two middle elements yields the exact same minimum cost**.

Thus, sort the array, pick `nums[n/2]`, and return `Σ|x_i - median|`.

**Why the mean fails**: the mean minimizes squared deviations `Σ(x_i - t)^2` (setting the derivative with respect to `t` to zero yields the mean), so outliers pull it disproportionately by their squared weights. Counterexample `[2,2,2,2,100]`: targeting the median takes `98` moves; rounding the mean `21.6` to `22` takes `4 * 20 + 78 = 158` moves. That counterexample is worth memorizing.

### Notes on Porting to Rust

The Python and C++ versions translate the formula directly, while the first Rust draft hit several classic pitfalls (recorded here for future reference):

- `nums.size()` / `nums.length()` — in Rust, it is `nums.len()`;
- `nums[mid]` — `mid` is already the **median value**, so indexing with it confuses value and index (it may accidentally avoid crashing on small arrays, yet panics on negative numbers or large medians);
- `abs(x)` — in Rust, absolute value is a method `(x - mid).abs()`, not a free function;
- `Solution()` — Rust solutions in this repo use free functions (`pub fn min_moves2(...)`) without a `Solution` struct, and new files must be registered in `questions/mod.rs` with `#[path = "462.rs"] pub mod q462;`.

### Complexity Analysis

- Time Complexity: `O(n log n)` (dominated by sorting; Quickselect can achieve `O(n)` average time)
- Space Complexity: C++ `std::sort` typically uses `O(log n)` stack space; Python's `list.sort` and Rust's stable `sort` take `O(n)` auxiliary space in the worst case. Modifying the input in place does not mean zero extra memory.

## Implementation

Isomorphic across all three languages: sort -> pick the median -> sum absolute deviations. Note that the problem only guarantees the **answer** fits in 32-bit `int`—here, each individual deviation and partial sum never exceeds the final answer, so `int` is safe. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt462-cpp" name="lt462" checked>
  <input type="radio" id="lt462-py" name="lt462">
  <input type="radio" id="lt462-rust" name="lt462">
  <div class="lang-tab-nav">
    <label for="lt462-cpp">C++</label>
    <label for="lt462-py">Python</label>
    <label for="lt462-rust">Rust</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
int minMoves2(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    int mid = nums[nums.size() / 2];  // Median (for even length, upper median is equivalent)
    int ret = 0;
    for (auto i : nums) {
        ret += abs(i - mid);
    }

    return ret;
}
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def minMoves2(self, nums: list[int]) -> int:
        nums.sort()
        mid = nums[len(nums) // 2]
        return sum(abs(i - mid) for i in nums)
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight rust %}
pub fn min_moves2(mut nums: Vec<i32>) -> i32 {
    nums.sort();
    let mid = nums[nums.len() / 2];
    nums.iter().map(|&x| (x - mid).abs()).sum()
}
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Identical across all three languages: sort -> pick the median at index `n/2` -> sum absolute deviations, with no branches or special cases;
- For even-length arrays, picking either the upper or lower median gives the same result (the cost function is flat between the two middle values), so there is no need to worry about `n/2` vs. `n/2 - 1`;
- `nums.sort()` mutates the input in place—harmless in LeetCode, though in production code you can use `sorted(nums)` to avoid side effects;
- Large-value cases produce answers around `2×10^9`, close to `INT_MAX` (`2147483647`): the problem guarantee that the final answer fits in 32 bits ensures the running sum never overflows either, though that reasoning does not carry over blindly to other problems (e.g., Problem 453's intermediate sum can overflow).

## Test Cases

Covers official examples, single-element / all-equal arrays, two elements meeting, even-length median equivalence, anti-mean trap, negative numbers, and large-value upper bounds; expected values were cross-checked against a brute-force reference enumerating every candidate target across 300 random cases with zero discrepancies:

```python
def test_solution() -> None:
    solution = Solution()
    # Official examples
    assert solution.minMoves2([1, 2, 3]) == 2  # Example 1: increment 1, decrement 3
    assert solution.minMoves2([1, 10, 2, 9]) == 16  # Example 2
    # Boundary: single element / all equal (zero cost)
    assert solution.minMoves2([5]) == 0
    assert solution.minMoves2([7, 7, 7]) == 0
    # Two elements: meet at any point in between
    assert solution.minMoves2([1, 9]) == 8
    # Even length: any target between the two medians is equivalent
    assert solution.minMoves2([1, 2, 4, 5]) == 6
    # Trap: outlier pulls the mean—rounding the mean to 22 takes 158 moves, median takes 98
    assert solution.minMoves2([2, 2, 2, 2, 100]) == 98
    # Negatives and small mixed cases (verified by brute-force target enumeration)
    assert solution.minMoves2([1, 0, 0, 8, 6]) == 14
    assert solution.minMoves2([-5, -1, -3]) == 4
    # Large values: answer near int32 upper bound (guaranteed to fit in 32 bits; watch intermediate width)
    assert solution.minMoves2([-1000000000, 1000000000]) == 2000000000
    assert solution.minMoves2([-1000000000, -1000000000, 1000000000]) == 2000000000
    assert solution.minMoves2([999999999, -999999999, 0]) == 1999999998
```

## Summary

- Under "any element `±1`," the optimal target is the median: the exact tipping point between cost saved and cost added when shifting by 1, neatly illustrated by the anti-mean trap `[2,2,2,2,100]` (`98` vs. `158`);
- Contrast it with Problem 453: there, the operation semantics lock the target to the minimum (`sum - n * min`); here, the target is free (the median)—both problems share the framework of choosing a target statistic;
- Isomorphic multi-language problems are great practice for porting: Rust's `len()`, method call `.abs()`, and keeping values separate from indices are the exact spots where cross-language muscle memory tends to trip you up.
