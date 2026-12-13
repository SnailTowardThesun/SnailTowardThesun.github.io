---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1844: Replace All Digits with Characters"
categories: LeetCode
tags: [Easy, String, Simulation]
---

> ASCII places digits `'0'`–`'9'` and lowercase letters `'a'`–`'z'` in contiguous code-point ranges, so character shifting reduces to simple integer arithmetic—the same mechanism behind a Caesar cipher.

## Problem

You are given a 0-indexed string `s` that has lowercase English letters in its even indices and digits in its odd indices. Define `shift(c, x)`, where `c` is a character and `x` is a digit, to return the `x`-th character after `c` in the alphabet (for example, `shift('a', 5) = 'f'` and `shift('x', 0) = 'x'`). For every odd index `i`, replace the digit `s[i]` with `shift(s[i - 1], s[i])`, and return the resulting string. Constraints: `1 <= s.length <= 100`, and it is guaranteed that `shift(s[i - 1], s[i]) <= 'z'` for all odd indices `i`. [LeetCode 1844. Replace All Digits with Characters (Easy)](https://leetcode.com/problems/replace-all-digits-with-characters/description/)

### Examples

```text
s = "a1c1e1"    → "abcdef".    s[1]='b', s[3]='d', s[5]='f'.
s = "a1b2c3d4e" → "abbdcfdhe". s[1]='b', s[3]='d', s[5]='f', s[7]='h', trailing 'e' unchanged.
```

## Approach

The input alternates cleanly between lowercase letters at even indices and digits at odd indices. Each odd position depends solely on its immediate left neighbor `s[i - 1]`, with no cross-dependencies.

We simply iterate over all odd indices `i = 1, 3, 5, ...` with a step of `2`:

1. Convert the digit character `s[i]` into its numeric offset `x` in `0..9`.
2. Shift the preceding letter `s[i - 1]` forward by `x` positions and write the new character back to index `i`.
3. If `s` has an odd length, the final even-indexed letter is never touched and stays intact automatically.

Two language-specific pitfalls are worth keeping in mind:

- **C++**: `std::string` is mutable in place, but casting `int(s[i])` produces the ASCII code (`48`–`57`) rather than the numeric value (`0`–`9`). Always subtract `'0'` (`s[i] - '0'`).
- **Python**: `str` objects are immutable, so `s[i] = ...` raises `TypeError`. Convert to `list(s)` first and join back with `"".join(...)`; use `ord()` and `chr()` to add an integer offset to a character.

### Complexity Analysis

Let `n` be the length of `s`. A single pass over the odd indices runs in `O(n)` time. C++ modifies the value-copied parameter string in place for `O(1)` extra space, while Python allocates a character list of size `n` for `O(n)` space.

## Implementation

C++ replaces odd indices directly in place, whereas Python converts the string into a list of characters and shifts via `ord` and `chr`.

<div class="lang-tabs">
  <input type="radio" id="lt1844-cpp" name="lt1844-lang" checked>
  <input type="radio" id="lt1844-py" name="lt1844-lang">
  <div class="lang-tab-nav">
    <label for="lt1844-cpp">C++</label>
    <label for="lt1844-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <string>

using namespace std;

class Solution {
   public:
    string replaceDigits(string s) {
        for (size_t i = 1; i < s.size(); i += 2) {
            s[i] = s[i - 1] + (s[i] - '0');
        }
        return s;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def replaceDigits(self, s: str) -> str:
        chars = list(s)
        for i in range(1, len(chars), 2):
            chars[i] = chr(ord(chars[i - 1]) + int(chars[i]))
        return "".join(chars)
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

The C++ solution uses `size_t i = 1` to match `s.size()` and avoid signed/unsigned comparison warnings under `-Wall`. Subtracting `'0'` converts the digit character into its integer offset `0`–`9`, and adding `s[i - 1]` yields the shifted letter without overflowing `char` since the problem guarantees the result never exceeds `'z'`.

The Python solution turns `s` into a mutable list with `list(s)`, parses the digit via `int(chars[i])`, adds it to `ord(chars[i - 1])`, converts the code point back using `chr(...)`, and finally rejoins the list with `"".join(chars)`.

## Test Cases

Cover the official examples along with single-character input, zero shifts, maximum shift to `'z'`, and odd-length strings:

```python
solution = Solution()

# Official examples
assert solution.replaceDigits("a1c1e1") == "abcdef"
assert solution.replaceDigits("a1b2c3d4e") == "abbdcfdhe"

# Edge cases: single char, zero shift, shift to 'z', odd length
assert solution.replaceDigits("a") == "a"
assert solution.replaceDigits("a0z0") == "aazz"
assert solution.replaceDigits("q9") == "qz"
assert solution.replaceDigits("a0q9z") == "aaqzz"
```

## Summary

Stepping through odd indices by `2` and applying an ASCII offset solves the problem cleanly in `O(n)` time. Remembering `s[i] - '0'` in C++ and mutable list + `ord`/`chr` in Python avoids the most common implementation mistakes.
