---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3105: Longest Strictly Increasing or Strictly Decreasing Subarray"
categories: LeetCode
tags: [Easy, Array]
---

> A monotonic run is a contiguous segment moving strictly up or down. Adjacent equal elements break both runs simultaneously; maintaining the current increasing and decreasing lengths effectively compresses a linear DP into two rolling counters.

## Problem

LeetCode 3105. Longest Strictly Increasing or Strictly Decreasing Subarray

Difficulty: **Easy**

You are given an array of integers `nums`. Return the length of the longest **subarray** of `nums` which is either **strictly increasing** or **strictly decreasing**.

A subarray is a **contiguous** non-empty sequence of elements within an array. Note that "strict" monotonicity does not allow adjacent equal elements.

Constraints:

- `1 <= nums.length <= 50`
- `1 <= nums[i] <= 50`

### Examples

```text
Input: nums = [1,4,3,3,2]
Output: 2
Explanation: The strictly increasing subarray [1,4] and the strictly decreasing subarrays [4,3] and [3,2] all have length 2.
[3,3] is not monotonic because adjacent elements are equal, so the answer is 2.
```

```text
Input: nums = [3,3,3,3]
Output: 1
Explanation: Every pair of adjacent elements is equal, so a single element is the longest monotonic subarray.
```

```text
Input: nums = [3,2,1]
Output: 3
Explanation: The entire array is strictly decreasing.
```

## Approach

### Run Counting: Tracking Both Chains in a Single Pass

We can maintain both the longest strictly increasing run ending at the current element (`large`) and the longest strictly decreasing run ending at the current element (`small`) in a single pass:

- `nums[i] > nums[i-1]`: the increasing chain continues, so `large++`; otherwise (**including equality**), reset `large` to 1;
- `nums[i] < nums[i-1]`: the decreasing chain continues, so `small++`; otherwise (including equality), reset `small` to 1;
- At each step, update the global answer `ret` with the current lengths of both chains.

Both counters are initialized to 1—a single element forms a monotonic subarray of length 1, and when `n == 1`, the loop is skipped and 1 is returned directly.

### Why Equality Is the Only Pitfall

`>` and `<` are mutually exclusive, while `==` falls into the "else" branch of both checks: a single pair of equal adjacent elements breaks both the increasing and decreasing chains at once. If someone mistakenly uses `>=` / `<=` (non-strict monotonicity), `[3,3,3]` would wrongly return 3 instead of 1—Example 2 specifically guards against this.

Run counting can also be viewed as rolling DP: the increasing/decreasing lengths ending at the current index depend only on the previous index and a single adjacent comparison, so no full DP array is needed. Two pointers can also represent the same contiguous ranges.

### Walkthrough of Example 1 (nums = [1,4,3,3,2])

| i | Comparison | large | small | ret |
|---|------------|-------|-------|-----|
| 1 | 4 > 1 | 2 | 1 | 2 |
| 2 | 3 < 4 | 1 | 2 | 2 |
| 3 | 3 == 3 | 1 | 1 | 2 |
| 4 | 2 < 3 | 1 | 2 | 2 |

Answer: 2.

### Complexity Analysis

- Time Complexity: `O(n)`, single pass;
- Space Complexity: `O(1)`, three counters.

## Implementation

The C++ and Python implementations correspond line-by-line, differing only in language idioms. Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt3105-cpp" name="lt3105" checked>
  <input type="radio" id="lt3105-py" name="lt3105">
  <div class="lang-tab-nav">
    <label for="lt3105-cpp">C++</label>
    <label for="lt3105-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int longestMonotonicSubarray(vector<int>& nums) {
        int ret = 1, large = 1, small = 1;
        for (size_t i = 1; i < nums.size(); i++) {
            // Strictly increasing run: equal elements also break the run
            if (nums[i] > nums[i - 1]) {
                large++;
                ret = max(ret, large);
            } else {
                large = 1;
            }

            // Strictly decreasing run: handled symmetrically
            if (nums[i] < nums[i - 1]) {
                small++;
                ret = max(ret, small);
            } else {
                small = 1;
            }
        }

        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def longestMonotonicSubarray(self, nums: list[int]) -> int:
        ret = 1
        large, small = 1, 1
        for i in range(1, len(nums)):
            # Strictly increasing run: equal elements also break the run
            if nums[i] > nums[i - 1]:
                large += 1
                ret = max(ret, large)
            else:
                large = 1

            # Strictly decreasing run: handled symmetrically
            if nums[i] < nums[i - 1]:
                small += 1
                ret = max(ret, small)
            else:
                small = 1

        return ret
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Two independent `if` statements instead of `else if`: `>` and `<` are already mutually exclusive within the same iteration, and writing separate blocks keeps each chain's reset logic self-contained and closer to the semantics of "two independently evolving chains";
- Resets happen in the `else` branches—equal elements break both chains simultaneously, which is the exact boundary of strict monotonicity;
- `ret` is updated inside the continuation branch rather than at the end of the loop, since resetting to 1 can never beat the existing maximum;
- Initializing counters to 1 naturally handles single-element and all-equal arrays.

## Test Cases

Covers the three official examples, a single element, strictly increasing, mountain shape, and mixed patterns:

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official Example 1: equal pair breaks both runs; max length is 2 ----
    assert solution.longestMonotonicSubarray([1, 4, 3, 3, 2]) == 2

    # ---- Official Example 2: all equal; a single element is the longest ----
    assert solution.longestMonotonicSubarray([3, 3, 3, 3]) == 1

    # ---- Official Example 3: entire array is strictly decreasing ----
    assert solution.longestMonotonicSubarray([3, 2, 1]) == 3

    # ---- Minimum size: single element ----
    assert solution.longestMonotonicSubarray([5]) == 1

    # ---- Entire array strictly increasing ----
    assert solution.longestMonotonicSubarray([1, 2, 3, 4, 5]) == 5

    # ---- Mountain shape: increasing then decreasing, take max of both sides ----
    assert solution.longestMonotonicSubarray([1, 3, 5, 4, 2]) == 3

    # ---- Mixed pattern: increasing [1,2,3] (len 3) and decreasing [2,1] (len 2), answer 3 ----
    assert solution.longestMonotonicSubarray([1, 2, 3, 2, 2, 1]) == 3
```

On the C++ side, `TEST(Daily, 3105)` asserts the same 7 test cases and passes `./tests --gtest_filter='Daily.3105*'`. Before submission, an O(n³) brute-force check enumerating all subarrays and verifying pairwise strict monotonicity was also cross-checked against 1,000 random test cases, matching the run-counting results on every case.

## Summary

- Run counting uses a single pass and three counters to track the maximum lengths of both increasing and decreasing chains simultaneously;
- The boundary of "strict" monotonicity lies in equality: `==` breaks both chains at once, and mistakenly using `>=`/`<=` fails on all-equal arrays;
- Adjacent-comparison subarray problems do not need a DP array—when `f(i)` only depends on `f(i-1)`, a single rolling variable holds the entire state.
