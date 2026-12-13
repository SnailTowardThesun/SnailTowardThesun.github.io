---
lang: en
author: SnailTowardThesun
title: "LeetCode No.76: Minimum Window Substring"
categories: LeetCode
tags: [Hard, String, Sliding Window, Hash Table]
---

> By pairing `need` (the number of distinct characters required) with `matched` (the number already satisfied), it becomes crystal clear when the window should expand and when it should shrink.

## Problem

LeetCode 76. Minimum Window Substring

Difficulty: **Hard**

Given two strings `s` and `t`, return the minimum window substring of `s` such that every character in `t` (including duplicates) is included in the window. If there is no such substring, return the empty string `""`.

### Examples

```
Input: s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"

Input: s = "a", t = "aa"
Output: ""
```

## Approach

### Sliding Window

1. `lookup` records the required count of each character in `t`, and `need` is the number of distinct characters.
2. The right pointer expands the window one character at a time: when a character's count in the window reaches its exact requirement, increment `matched`.
3. When `matched == need`, the window covers `t` and enters the shrinking phase: record the current shortest window, then move the left pointer to remove characters; when a character's count drops below its requirement, decrement `matched` and stop shrinking.
4. After the traversal finishes, if `best_left` was never updated, no valid window exists.

### Complexity Analysis

- **Time Complexity**: O(m + n), as each character is processed at most once by the left pointer and once by the right pointer.
- **Space Complexity**: O(k), where k is the number of distinct characters.

### Python Variant: `Counter` Superset Comparison

In Python 3.10+, `Counter` supports multiset comparison: `cnt_s >= cnt_t` checks in one step whether "the count of every character in the window is at least its required count"—eliminating the `need`/`matched` counters and cutting the code in half. The trade-off is O(|Σ|) per comparison (|Σ| ≤ 52 English letters), giving O(m·|Σ|) overall, which is plenty fast for n ≤ 1e5. Offloading the coverage check to the standard library leaves only the clean sliding-window skeleton: "expand right → record and shrink left while covered".

## Implementation

C++ uses `need`/`matched` counters (O(1) coverage check), while Python uses `Counter` superset comparison (more concise). Click the tabs to switch:

<div class="lang-tabs">
  <input type="radio" id="lt76-cpp" name="lt76" checked>
  <input type="radio" id="lt76-py" name="lt76">
  <div class="lang-tab-nav">
    <label for="lt76-cpp">C++</label>
    <label for="lt76-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
public:
    string minWindow(string s, string t) {
        int m = s.size(), n = t.size();
        if (m < n) return "";

        unordered_map<char, int> lookup;
        for (char i : t) lookup[i]++;

        unordered_map<char, int> window;
        int need = lookup.size();
        int matched = 0;
        int best_len = INT_MAX;
        int best_left = -1;
        int left = 0;

        for (int right = 0; right < m; right++) {
            char c = s[right];
            if (lookup.count(c)) {
                window[c]++;
                if (window[c] == lookup[c]) matched++;
            }

            while (matched == need) {
                if (right - left + 1 < best_len) {
                    best_len = right - left + 1;
                    best_left = left;
                }
                char lc = s[left];
                if (lookup.count(lc)) {
                    window[lc]--;
                    if (window[lc] < lookup[lc]) matched--;
                }
                left++;
            }
        }
        return best_left == -1 ? "" : s.substr(best_left, best_len);
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
from collections import Counter


class Solution:
    def minWindow(self, s: str, t: str) -> str:
        cnt_s: Counter = Counter()
        cnt_t: Counter = Counter(t)
        ans_left, ans_right = -1, len(s)  # Best window (closed interval); -1 means no valid window yet

        left = 0
        for right in range(len(s)):
            cnt_s[s[right]] += 1
            while cnt_s >= cnt_t:  # Multiset superset: window covers t, shrink left to find a shorter one
                if right - left < ans_right - ans_left:
                    ans_left, ans_right = left, right
                cnt_s[s[left]] -= 1
                left += 1

        return "" if ans_left == -1 else s[ans_left : ans_right + 1]
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- `matched` is incremented only when a character's count hits the *exact* required amount, so extra occurrences of the same character do not cause duplicate `matched++` increments.
- During shrinking, `matched` is decremented only when a character's count drops *below* the requirement, keeping the boundary exact.
- In the Python version, over-shrinking `cnt_s` can leave zero or negative entries, but zeros do not affect superset comparison and negative counts only occur on characters not needed by `t`—so correctness is unaffected.
- Inside the Python loop, the order is "record the answer first, then pop `s[left]`": we record the window before shrinking, and after popping, the `while` condition re-evaluates whether the shortened window still covers `t`.

## Test Cases

C++ side:

```cpp
TEST(top150, 76) {
    Solution s;
    EXPECT_EQ(s.minWindow("ADOBECODEBANC", "ABC"), "BANC");
    EXPECT_EQ(s.minWindow("a", "aa"), "");
    EXPECT_EQ(s.minWindow("a", "a"), "a");
}
```

Python side (HOT 100 version):

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.minWindow("ADOBECODEBANC", "ABC") == "BANC"
    assert solution.minWindow("a", "a") == "a"
    assert solution.minWindow("a", "aa") == ""

    # ---- Characters in t are completely absent from s ----
    assert solution.minWindow("abc", "d") == ""

    # ---- Repeated character requirement: s has exactly two 'a's ----
    assert solution.minWindow("aa", "aa") == "aa"

    # ---- Covering window is in the middle: 'x' sits between 'b' and two 'a's, shortest cover is "bxaa" ----
    assert solution.minWindow("xxbxaax", "aab") == "bxaa"
    assert solution.minWindow("ab", "b") == "b"

    # ---- Case sensitivity: 'A' does not cover 'a' ----
    assert solution.minWindow("Ab", "a") == ""
```

Before submitting, the `Counter` sliding-window version was cross-checked against a brute-force baseline ("for each start index, expand right until the first valid cover") across 1,500 random test cases with 100% agreement (`Counter` superset comparison requires Python 3.10+).

## Summary

1. Use two counters (`need` and `matched`) to track the coverage condition;
2. Expand right and shrink left, emitting all candidate optimal windows during the shrinking phase;
3. Runs in O(m + n) time—a benchmark problem for sliding window.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source, synced to `cplusplus/questions/76.cpp`.

{% raw %}
```cpp
#include <climits>
#include <string>
#include <unordered_map>
#include <vector>

using namespace std;

class Solution {
   public:
    string minWindow(string s, string t) {
        int m = s.size();
        int n = t.size();

        if (m < n) {
            return "";
        }

        // Required count for each character in t
        unordered_map<char, int> lookup;
        for (auto i : t) {
            lookup[i]++;
        }

        unordered_map<char, int> window;
        int need = lookup.size();  // Number of distinct characters to satisfy
        int matched = 0;           // Number of distinct characters currently satisfied in the window
        int best_len = INT_MAX;
        int best_left = -1;
        int left = 0;

        for (int right = 0; right < m; right++) {
            char c = s[right];
            if (lookup.count(c)) {
                window[c]++;
                // Increment matched when this character reaches its exact required count
                if (window[c] == lookup[c]) {
                    matched++;
                }
            }

            // Window covers t; shrink from the left to find a shorter window
            while (matched == need) {
                if (right - left + 1 < best_len) {
                    best_len = right - left + 1;
                    best_left = left;
                }
                char lc = s[left];
                if (lookup.count(lc)) {
                    window[lc]--;
                    // Requirement no longer met after removal; decrement matched and stop shrinking
                    if (window[lc] < lookup[lc]) {
                        matched--;
                    }
                }
                left++;
            }
        }

        return best_left == -1 ? "" : s.substr(best_left, best_len);
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from earlier snippets above, treat this section as the canonical version.
- Key comments from the source (if any) are preserved to help cross-reference variable meanings and edge-case handling.
