---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1524: Number of Sub-arrays With Odd Sum"
categories: LeetCode
tags: [Medium, Array, Math, Prefix Sum]
---

> "Subarray sum is odd" translates in prefix-sum terms to "two prefix sums have opposite parity"—no need to store the prefix sums themselves, just keep two parity counters and pair them in O(n) time, the exact same pattern as Problem 560.

## Problem

LeetCode 1524. Number of Sub-arrays With Odd Sum

Difficulty: **Medium**

Given an array of integers `arr`, return the number of subarrays with an **odd** sum. Since the answer can be very large, return it modulo `10^9 + 7`.

Constraints:

- `1 <= arr.length <= 10^5`
- `1 <= arr[i] <= 100`

### Examples

```text
Input: arr = [1,3,5]
Output: 4
Explanation: Subarrays with odd sum are [1], [3], [5], and [1,3,5].

Input: arr = [2,4,6]
Output: 0

Input: arr = [1,2,3,4,5,6,7]
Output: 16
```

## Approach

### Prefix-Sum Parity Pairing

The sum of subarray `arr[i..j]` equals the difference of prefix sums `s[j+1] - s[i]` (`s[0] = 0`). The difference is odd if and only if the two prefix sums have **opposite parity**. As we scan each prefix sum, we only need two counters:

- Current prefix sum is **even**: it pairs with every earlier **odd** prefix sum to form an odd-sum subarray → `ret += odd`, `even++`;
- Current prefix sum is **odd**: symmetrically, `ret += even`, `odd++`.

Two details to watch:

1. **Initialize `even` to 1**: the empty prefix `s[0] = 0` is even. Missing it means odd-sum subarrays starting at index `0` can never find a partner—the exact same pitfall as forgetting to insert `s[0]` into the hash table in Problem 560;
2. **Overflow**: the answer can reach roughly `n²/2 ≈ 5×10^9`, exceeding `INT_MAX`, so C++ must accumulate in `int64_t` and apply modulo once at the end; Python has arbitrary-precision integers, and also applies modulo at the end.

### Hand-Trace of Example 1 (arr = [1,3,5])

Prefix sums `s = [0, 1, 4, 9]`; processing each non-empty prefix in turn:

| Prefix Sum | Parity | Paired With (Earlier Opposite Parity) | ret | odd | even |
|------------|--------|---------------------------------------|-----|-----|------|
| s1=1 | Odd | s0=0 → [1] | 1 | 1 | 1 |
| s2=4 | Even | s1=1 → [3] | 2 | 1 | 2 |
| s3=9 | Odd | s0=0 → [1,3,5]; s2=4 → [5] | 4 | 2 | 2 |

Answer is `4` ✓: `[1]`, `[3]`, `[5]`, `[1,3,5]` (note `[3,5]` has sum `8`, which is even and excluded).

### Complexity Analysis

- Time Complexity: `O(n)`, single pass;
- Space Complexity: `O(1)`, three counters.

## Implementation

The C++ and Python implementations match line by line (the only difference being `int64_t` overflow protection in C++). Click the tabs to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt1524-cpp" name="lt1524" checked>
  <input type="radio" id="lt1524-py" name="lt1524">
  <div class="lang-tab-nav">
    <label for="lt1524-cpp">C++</label>
    <label for="lt1524-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    int numOfSubarrays(vector<int>& arr) {
        const int64_t MODULO = 1000000007;

        int64_t result = 0;
        int64_t prefix = 0;
        int64_t odd = 0, even = 1;  // Initialize even to 1: empty prefix s[0]=0 is even

        for (auto i : arr) {
            prefix += i;
            if (prefix % 2 == 0) {
                result += odd;  // even prefix - odd prefix = odd-sum subarray
                even += 1;
            } else {
                result += even;  // odd prefix - even prefix = odd-sum subarray
                odd += 1;
            }
        }

        return static_cast<int>(result % MODULO);
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def numOfSubarrays(self, arr: list[int]) -> int:
        prefix = 0
        odd, even = 0, 1  # Initialize even to 1: empty prefix s[0]=0 is even
        ret = 0
        for x in arr:
            prefix += x
            if prefix % 2 == 0:
                ret += odd  # even prefix - odd prefix = odd-sum subarray
                even += 1
            else:
                ret += even  # odd prefix - even prefix = odd-sum subarray
                odd += 1

        return ret % (10**9 + 7)
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Track only the **parity** of the prefix sum rather than storing prefix sums themselves—since pairing only checks for opposite parity, two counters capture the entire state;
- Initializing `even` to `1` represents the empty prefix `s[0] = 0`, which is the easiest detail to miss;
- `ret` is **not** reduced modulo inside the loop (safe in Python; `int64_t` in C++ easily holds up to `5×10^9`) and takes modulo once at the end—taking modulo every iteration only slows it down;
- `prefix` only exists for parity checking; with `arr[i] <= 100` and `n <= 10^5`, the prefix sum is at most `10^7`, safe in `int64_t` and even `int`.

## Test Cases

Covers the three official examples, single odd/even element, mixed parity, and large-input modulo `1e5` (the expected value `500049986` was double-checked by brute force and the odd-length subarray count formula—manual calculation erred twice, so all values were machine-verified):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.numOfSubarrays([1, 3, 5]) == 4
    assert solution.numOfSubarrays([2, 4, 6]) == 0
    assert solution.numOfSubarrays([1, 2, 3, 4, 5, 6, 7]) == 16

    # ---- Minimum size: single odd / single even ----
    assert solution.numOfSubarrays([1]) == 1
    assert solution.numOfSubarrays([2]) == 0

    # ---- Mixed parity: [1] and [1,2] (sum 3) ----
    assert solution.numOfSubarrays([1, 2]) == 2
    assert solution.numOfSubarrays([2, 1]) == 2

    # ---- Large-input modulo: 1e5 ones, total number of odd-length subarrays ----
    assert solution.numOfSubarrays([1] * 100000) == 500049986
```

On the C++ side, `TEST(Daily, 1524)` asserts the same 8 test cases and passes `./tests --gtest_filter='Daily.1524*'`. Before submission, 2,000 random cases were cross-checked against an `O(n²)` brute-force implementation with 100% agreement.

## Summary

- "Odd sum" ⟺ "opposite prefix-sum parity"; parity pairing reduces the problem to two counters in `O(n)` time and `O(1)` space;
- Initializing `even = 1` (for the empty prefix) is the most common pitfall, stemming from the same root as inserting `s[0]` in Problem 560;
- The maximum count `n²/2` exceeds `INT_MAX`, so use `int64_t` throughout in C++ and apply modulo once at the end.
