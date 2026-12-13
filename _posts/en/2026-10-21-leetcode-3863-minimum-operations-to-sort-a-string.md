---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3863: Minimum Operations to Sort a String"
categories: LeetCode
tags: [Medium, String, Case Analysis, Sorting]
---

> The answer is upper-bounded by 3: as long as the length exceeds 2, any string can be sorted within three proper-substring sort operations. Case analysis is the standard way to prove such constant upper bounds—first filter out `0` and `-1`, then narrow down by where the minimum and maximum characters sit.

## Problem

LeetCode 3863. Minimum Operations to Sort a String

Difficulty: **Medium**

You are given a string `s` consisting of lowercase English letters.

In one operation, you can choose any **substring** of `s` (except the entire string) and sort its characters in **non-decreasing** alphabetical order.

Return the **minimum** number of operations required to make `s` sorted in non-decreasing order; if it is impossible, return `-1`.

### Examples

```
Input: s = "dog"
Output: 1
Explanation: Sort the substring "og" to get "go", turning s into "dgo", which is sorted.

Input: s = "card"
Output: 2
Explanation: First sort "car" to get "acrd", then sort "rd" to get "acdr".

Input: s = "gf"
Output: -1
Explanation: When length is 2, only single-character substrings can be chosen, so sorting changes nothing and it can never become sorted.
```

## Approach

### Case Analysis

Once the string is not already sorted, the answer can only be `1`, `2`, `3`, or `-1`, determined step by step from the positions of the minimum character `mn` and maximum character `mx`:

1. **0**: `s` is already sorted in non-decreasing order; no operations needed.
2. **-1**: `len(s) == 2` and unsorted—the only proper substrings are single characters, so sorting is a no-op and it can never be sorted.
3. **1**: `s[0] == mn` or `s[n - 1] == mx`. In the first case, sort the suffix `s[1..n-1]`: with the global minimum already anchored at index `0`, sorting the rest makes the entire string sorted. Symmetrically, in the second case, sort the prefix `s[0..n-2]`.
4. **2**: `mn` or `mx` appears in the interior `s[1..n-2]`. The first operation moves one of them to its target endpoint, and the second operation sorts the remaining part.
5. **3**: All remaining cases, i.e., `s[0] == mx` and `s[n - 1] == mn` (such as `"cba"`). A single operation cannot move two opposite extrema out of both endpoints at once, so three steps are needed: tidy an overlapping middle segment first, then move each extremum into place.

### Walkthrough: `"card"`

- The target is `"acdr"`. One operation only rearranges a contiguous substring and leaves everything outside untouched. Since `"card"` and `"acdr"` share neither a common prefix nor a common suffix, 1 operation is not enough.
- Sort `"car"` → `"acrd"`, then sort `"rd"` → `"acdr"`. Two operations suffice, so the answer is `2`.

### Complexity Analysis

- Time Complexity: `O(n)` for the C++ version (one pass each for the sorted check, min/max scan, and interior scan; the Python version uses `sorted(s)` for the sorted check, which takes `O(n log n)`—see the Code Walkthrough below for the trade-off).
- Space Complexity: `O(1)` in C++ (`O(n)` auxiliary space in Python due to `"".join(sorted(s))`).

## Implementation

The C++ and Python implementations follow the exact same case analysis (`max(s)` and `min(s)` also compare characters lexicographically in Python). Switch tabs to view each:

<div class="lang-tabs">
  <input type="radio" id="lt3863-cpp" name="lt3863" checked>
  <input type="radio" id="lt3863-py" name="lt3863">
  <div class="lang-tab-nav">
    <label for="lt3863-cpp">C++</label>
    <label for="lt3863-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
public:
    int minOperations(string s) {
        int n = s.size();

        if (ranges::is_sorted(s.begin(), s.end())) {
            return 0;
        }

        if (n == 2) {
            return -1;
        }

        auto [mn, mx] = ranges::minmax(s);
        if (s.at(0) == mn || s.at(n - 1) == mx) {
            return 1;
        }

        for (int i = 1; i < n - 1; i++) {
            if (s.at(i) == mn || s.at(i) == mx) {
                return 2;
            }
        }

        return 3;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def minOperations(self, s: str) -> int:
        n = len(s)
        if s == "".join(sorted(s)):  # sorted(s) returns a list, so join it back into a str before comparing
            return 0
        if n == 2:
            return -1

        mx = max(s)
        mn = min(s)
        if s[0] == mn or s[n - 1] == mx:
            return 1
        for i in range(1, n - 1):
            if s[i] == mx or s[i] == mn:
                return 2
        return 3
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **C++20 ranges**: `ranges::is_sorted` checks sortedness directly, and `ranges::minmax` finds both the minimum and maximum characters in a single pass with a clean structured binding `auto [mn, mx]`.
- **Bounds safety**: Using `s.at()` instead of `s[]` throws an exception on out-of-bounds access rather than triggering undefined behavior, making bugs easier to spot during practice.
- **Check ordering**: Putting `n == 2` after computing `mn` and `mx` would still be correct, but placing it before the loop avoids unnecessary work.
- **Python type pitfall**: Writing `s == sorted(s)` intuitively for the sorted check is always `False`—`sorted(s)` returns a **list**, whereas `s` is a string. Python raises no error and performs no implicit conversion; it simply evaluates to `False`. As a result, the "already sorted returns `0`" branch becomes unreachable dead code, causing even sorted strings like `"klo"` to fall through into the rest of the case analysis with no exception or warning until tests fail. The fix is to match types on both sides: either `"".join(sorted(s))` (used here) or `list(s) == sorted(s)`. Trade-off note: joining after `sorted(s)` costs `O(n log n)`, whereas C++'s `ranges::is_sorted` is strictly linear; for strict `O(n)` in Python, use `all(s[i] <= s[i + 1] for i in range(n - 1))`, which also short-circuits at the first inversion.

## Test Cases

```cpp
TEST(Daily, 3863) {
    Solution s;
    auto ss = "dog";
    auto ret = s.minOperations(ss);
    EXPECT_EQ(ret, 1);   // Official Example 1: sorting "og" solves it in one operation
    EXPECT_EQ(s.minOperations("card"), 2);  // Official Example 2
    EXPECT_EQ(s.minOperations("gf"), -1);   // Official Example 3
    EXPECT_EQ(s.minOperations("abc"), 0);   // Already sorted
    EXPECT_EQ(s.minOperations("bdac"), 2);  // Extrema appear in the middle
    EXPECT_EQ(s.minOperations("cba"), 3);   // Maximum at the start, minimum at the end
}
```

## Summary

- "Cannot choose the entire string" is the crux of the problem: length `2` becomes impossible, while all other unsorted strings collapse to a constant range of `1` to `3` operations.
- One operation rearranges a contiguous segment and leaves everything outside untouched, so shared prefixes/suffixes with the sorted target determine whether `1` operation suffices.
- The key anchor in the case analysis is **where the extrema sit**: `mn` at the front or `mx` at the back finishes in `1` step; otherwise the cost escalates to `2` or `3`.
