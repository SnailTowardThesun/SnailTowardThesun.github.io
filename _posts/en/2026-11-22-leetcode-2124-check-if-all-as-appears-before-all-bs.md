---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2124: Check if All A's Appears Before All B's"
categories: LeetCode
tags: [Easy, String, Single Pass]
---

> "All `'a'`s appear before all `'b'`s" has a neat equivalent: the string never contains the adjacent substring `"ba"`. With only two characters, any order violation must leave a `'b'` immediately followed by an `'a'` somewhere.

## Problem

[LeetCode 2124. Check if All A's Appears Before All B's](https://leetcode.com/problems/check-if-all-as-appears-before-all-bs/description/)

Difficulty: **Easy**

Given a string `s` consisting only of `'a'` and `'b'`, return `true` if **every `'a'` appears before every `'b'`** in `s` (i.e., no `'b'` precedes any `'a'`), and `false` otherwise.

Constraints:

- `1 <= s.length <= 100`
- `s[i]` is either `'a'` or `'b'`

### Examples

```text
Input:  s = "aaabbb"
Output: true
Explanation: Every 'a' appears before every 'b'.

Input:  s = "abab"
Output: false

Input:  s = "bbb"
Output: true
Explanation: There are no 'a's, so the condition holds vacuously.
```

## Approach

### Locate the Last `'a'`

1. Scan from right to left to find `last_a`, the index of the **last `'a'`** in `s`;
2. Verify that no `'b'` appears in `s[0..last_a]` — any `'b'` before the last `'a'` violates the ordering;
3. If there is no `'a'` (`last_a == -1`), the condition holds vacuously and we return `true`; likewise when there is no `'b'`.

### Equivalent View: No Adjacent `"ba"`

Because the alphabet only has `'a'` and `'b'`, having some `'b'` before some `'a'` (even non-adjacently) forces at least one transition from `'b'` back to `'a'`, which must occur as an adjacent `"ba"` substring. That collapses the check into a one-liner:

```python
return "ba" not in s
```

The explicit scan below keeps the two-step invariant crystal clear.

### Complexity Analysis

- **Time Complexity**: `O(n)` — at most two linear scans (or a single substring check in the equivalent one-liner);
- **Space Complexity**: `O(1)`.

## Implementation

C++ and Python mirror each other line for line (scan right-to-left for `last_a`, then verify no `'b'` precedes it):

<div class="lang-tabs">
  <input type="radio" id="lt2124-cpp" name="lt2124" checked>
  <input type="radio" id="lt2124-py" name="lt2124">
  <div class="lang-tab-nav">
    <label for="lt2124-cpp">C++</label>
    <label for="lt2124-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    bool checkString(string s) {
        int last_a = -1;
        for (int i = s.size() - 1; i >= 0; i--) {  // Scan right-to-left for the last 'a'
            if (s.at(i) == 'a') {
                last_a = i;
                break;
            }
        }

        for (int i = last_a; i >= 0; i--) {  // No 'b' may appear before the last 'a'
            if (s.at(i) == 'b') {
                return false;
            }
        }

        return true;  // When last_a == -1 (no 'a'), the second loop is skipped naturally
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def checkString(self, s: str) -> bool:
        last_a = -1
        for i in range(len(s) - 1, -1, -1):  # Scan right-to-left for the last 'a'
            if s[i] == "a":
                last_a = i
                break

        if last_a == -1:  # No 'a' exists, condition holds vacuously
            return True

        return "b" not in s[: last_a + 1]  # No 'b' may appear before the last 'a'
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- Both versions handle the "no `'a'`" case cleanly: Python returns early, while C++ starts the second loop at `i = -1` so the loop body never executes.
- Only `s[0..last_a]` needs checking, since any `'b'` after `last_a` is already after every `'a'`.
- While `"ba" not in s` is the shortest solution for a 2-letter alphabet, the `last_a` scan generalizes immediately when extra characters are introduced (e.g., "all `'a'`s before all `'c'`s").

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official examples ----
    assert solution.checkString("aaabbb") is True
    assert solution.checkString("abab") is False
    assert solution.checkString("bbb") is True

    # ---- Minimal inputs ----
    assert solution.checkString("a") is True
    assert solution.checkString("b") is True
    assert solution.checkString("ab") is True
    assert solution.checkString("ba") is False

    # ---- Trailing violation: 'a' appears after 'b' ----
    assert solution.checkString("bbba") is False
    assert solution.checkString("aabbb") is True
```

The same 9 cases pass on the C++ side under `TEST(Daily, 2124)` via `./tests --gtest_filter='Daily.2124*'`, and were further cross-checked against `"ba" not in s` across 2,000 random `a`/`b` strings of length 1–12.

## Summary

- "All `'a'`s before all `'b'`s" ⟺ no `'b'` before `last_a` ⟺ `"ba"` does not occur in `s`.
- Trivial inputs with no `'a'` or no `'b'` fall out naturally from the scan structure.
- Over a two-symbol alphabet, any ordering violation must produce an adjacent boundary pair — an insight that often collapses an entire class of checks into one line.
