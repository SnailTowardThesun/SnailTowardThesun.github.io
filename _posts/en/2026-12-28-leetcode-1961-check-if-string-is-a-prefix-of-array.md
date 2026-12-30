---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1961: Check If String Is a Prefix of Array"
categories: LeetCode
tags: [Easy, Array, String, Simulation]
---

> Shell completion and URL path routing often check whether a target string matches an exact sequence of whole segments rather than stopping mid-token—the exact intuition behind a "prefix string" of an array.

## Problem

Given a string `s` and an array of strings `words`, determine whether `s` is a **prefix string** of `words`. A string `s` is a prefix string of `words` if `s` can be made by concatenating the first `k` strings in `words` for some **positive** `k` no larger than `words.length`. Return `true` if `s` is a prefix string of `words`, or `false` otherwise. Constraints: `1 <= words.length <= 100`, `1 <= words[i].length <= 20`, `1 <= s.length <= 1000`, and both `words[i]` and `s` consist of lowercase English letters only. [LeetCode 1961. Check If String Is a Prefix of Array (Easy)](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/description/)

### Examples

```text
s = "iloveleetcode", words = ["i","love","leetcode","apples"] → true.  Concatenating the first 3 words forms s.
s = "iloveleetcode", words = ["apples","i","love","leetcode"] → false. No prefix concatenation of words equals s.
```

## Approach

The key requirement is that `s` must equal the concatenation of the first `k` **whole** strings (`1 <= k <= len(words)`), not stop halfway through a word. For instance, with `s = "iloveleet"` and `words = ["i", "love", "leetcode"]`, `s` is an ordinary string prefix of `"iloveleetcode"`, yet it cuts through `"leetcode"`, so the answer is `false`.

We can simulate the definition directly by accumulating words one by one:

1. Start with an empty string `container = ""` and iterate through `words`, appending each word via `container = container + i`.
2. Right after each full word is appended:
   - If `container == s`, the first `k` whole words match `s` exactly, so return `True` immediately.
   - If `len(container) > len(s)`, appending more non-empty words can only make `container` longer (this also catches any case where `s` ends in the middle of the current word), so exit early and return `False`.
3. If the loop finishes without returning, either all words concatenated together are still shorter than `s`, or they have the same length with different characters; return `False`.

Tracing Example 1: `container` grows as `"i"`, `"ilove"`, `"iloveleetcode"`, hitting `container == s` on the 3rd word without ever inspecting `"apples"`. On the mid-word truncation case `s = "iloveleet"`, the 3rd word produces `"iloveleetcode"` (length 13 > 9) and immediately returns `False`.

### Complexity Analysis

Let `n = len(words)` and `m = len(s)`. The loop runs at most `min(n, m)` iterations before either matching or exceeding `m`. Because string concatenation in Python copies the accumulated characters on each step, the worst-case time complexity is `O(min(n, m) * m)` and the auxiliary space complexity is `O(m)` to hold `container`—well within the `n <= 100`, `m <= 1000` limits.

## Implementation

```python
class Solution:
    def isPrefixString(self, s: str, words: list[str]) -> bool:
        container = ""
        for i in words:
            container = container + i
            if container == s:
                return True
            if len(container) > len(s):
                return False

        return False
```

### Code Walkthrough

Two short guards handle every possible outcome:

- `if container == s: return True` runs strictly at **word boundaries**, guaranteeing `s` matches an exact prefix of complete words rather than a partial word.
- `if len(container) > len(s): return False` stops early as soon as the accumulated string grows longer than `s`, avoiding unnecessary work on trailing words.
- The final `return False` handles inputs where `s` is longer than all words combined, same-length mismatches at the end of `words`, and even an empty `words` list.

## Test Cases

Cover the official examples along with mid-word truncation, `s` longer than all words combined, single-word match, full-array match, same-length mismatch, and empty-array edge cases:

```python
solution = Solution()

# Official examples
assert solution.isPrefixString("iloveleetcode", ["i", "love", "leetcode", "apples"]) is True
assert solution.isPrefixString("iloveleetcode", ["apples", "i", "love", "leetcode"]) is False

# Mid-word truncation (not a whole-word prefix)
assert solution.isPrefixString("iloveleet", ["i", "love", "leetcode"]) is False
assert solution.isPrefixString("a", ["aa", "aaaa"]) is False

# s longer than the concatenation of all words
assert solution.isPrefixString("iloveleetcode", ["i", "love"]) is False

# First-word match (k = 1) and full-array match (k = len(words))
assert solution.isPrefixString("i", ["i", "love"]) is True
assert solution.isPrefixString("ab", ["a", "b"]) is True

# Same-length mismatch and empty array edge cases
assert solution.isPrefixString("ab", ["ac", "d"]) is False
assert solution.isPrefixString("a", []) is False
assert solution.isPrefixString("", []) is False
```

## Summary

Concatenating `words` sequentially and checking equality only at full-word boundaries directly enforces the problem's "prefix string" definition. Stopping early once `len(container) > len(s)` keeps the simulation concise and handles mid-word cutoffs automatically.
