---
lang: en
author: SnailTowardThesun
title: "LeetCode No.438: Find All Anagrams in a String"
categories: LeetCode
tags: [Medium, String, Sliding Window, Hash Table]
---

> Anagrams depend only on character frequencies, not order: a fixed-length sliding window paired with a 26-slot frequency array maintains counts incrementally with one character entering and one leaving per step, running in O(n·26) overall compared to O(n·k log k) for sorting each window.

## Problem

LeetCode 438. Find All Anagrams in a String — HOT 100 Sliding Window

Difficulty: **Medium**

Given two strings `s` and `p`, return an array of all the start indices of `p`'s **anagrams** in `s`. You may return the answer in any order.

An anagram is a word or phrase formed by rearranging the letters of a different word or phrase (including the identical string itself).

Constraints:

- `1 <= s.length, p.length <= 3 * 10^4`
- `s` and `p` consist of lowercase English letters.

### Examples

```text
Input: s = "cbaebabacd", p = "abc"
Output: [0,6]
Explanation:
The substring with start index = 0 is "cba", which is an anagram of "abc".
The substring with start index = 6 is "bac", which is an anagram of "abc".

Input: s = "abab", p = "ab"
Output: [0,1,2]
Explanation:
"ab", "ba", and "ab" are all anagrams of "ab".
```

## Approach

### Fixed-Length Sliding Window + 26-Slot Frequency Array

Any anagram of `p` has fixed length `len(p)`, so the sliding window has a **fixed size**:

1. Count the character frequencies `p_count` of `p` and `s_count` of the first window in `s` (each taking one pass of `len(p)`);
2. If they match, append start index `0` to the answer;
3. Sliding the window one step to the right = **one out, one in**: decrement the departing `s[i]` and increment the entering `s[i + len(p)]` in `s_count`—this incremental update avoids recounting `O(k)` characters per window;
4. After each slide, compare the two 26-element arrays (`O(26)`), and if equal, record the new left index `i + 1`.

Two subtleties:

- **Frequencies require counts, not sets**—`"aab"` and `"abb"` share the same character set but are not anagrams;
- It is also easy to slip up when computing expected outputs by hand: `"aba"` sorts to `"aab"`, so it **is** an anagram (I missed it when manually checking test expectations and only caught it via brute-force differential testing).

### Dry Run 2 (`s = "abab", p = "ab"`)

| Window | Frequencies | Matches `p_count` | Start Index |
|--------|-------------|-------------------|-------------|
| `"ab"` | `a:1, b:1` | ✓ | 0 |
| `"ba"` | `a:1, b:1` | ✓ | 1 |
| `"ab"` | `a:1, b:1` | ✓ | 2 |

### Complexity Analysis

- Time complexity: `O(n·26)`—where `n` is the length of `s`; each slide performs one incremental update and one 26-slot comparison (whereas sorting each window takes `O(n·k log k)`).
- Auxiliary space complexity: `O(26)` excluding output; the result list stores at most `max(0, n - len(p) + 1)` indices (`O(n)`).
- Follow-up: maintain a `differ` counter tracking how many letters have mismatched counts and update it incrementally as characters enter/leave, dropping each step's comparison to `O(1)`—that is the exact technique used in LeetCode 567 (Permutation in String).

## Implementation

```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        if len(s) < len(p):
            return []

        s_count = [0] * 26
        p_count = [0] * 26
        for i in range(len(p)):
            p_count[ord(p[i]) - ord("a")] += 1
            s_count[ord(s[i]) - ord("a")] += 1

        ret = []
        if s_count == p_count:  # Check the initial window (start index 0) separately
            ret.append(0)

        # Slide window right: s[i] leaves on the left, s[i+len(p)] enters on the right; new start is i+1
        for i in range(len(s) - len(p)):
            s_count[ord(s[i]) - ord("a")] -= 1
            s_count[ord(s[i + len(p)]) - ord("a")] += 1
            if s_count == p_count:
                ret.append(i + 1)

        return ret
```

### Code Walkthrough

- Checking the initial window before the loop lets the loop align cleanly with sliding to left index `1` (`ret.append(i + 1)`), preventing off-by-one index bugs;
- Incremental updating is the core of fixed-window sliding: moving right changes only two character counts, saving a factor of `k` over recounting;
- `s_count == p_count` compares the two 26-element lists element-by-element in Python, directly expressing "identical letter counts";
- Returning early when `len(s) < len(p)` and looping over `range(len(s) - len(p))` ensures `i + len(p)` never goes out of bounds.

## Test Cases

```python
def test_solution() -> None:
    solution = Solution()

    # ---- Official example 1 ----
    assert solution.findAnagrams("cbaebabacd", "abc") == [0, 6]

    # ---- Official example 2: overlapping anagrams ----
    assert solution.findAnagrams("abab", "ab") == [0, 1, 2]

    # ---- s shorter than p: no solution ----
    assert solution.findAnagrams("a", "ab") == []

    # ---- Window equals entire string ----
    assert solution.findAnagrams("abc", "cba") == [0]

    # ---- No anagrams (disjoint character sets) ----
    assert solution.findAnagrams("abcd", "efg") == []

    # ---- Duplicate letters: "aba" sorts to "aab", which is also an anagram ----
    assert solution.findAnagrams("aabaa", "aab") == [0, 1, 2]
    assert solution.findAnagrams("aababaa", "aab") == [0, 1, 3, 4]

    # ---- Same character set but different counts; don't miss trailing window ----
    assert solution.findAnagrams("abb", "aab") == []
    assert solution.findAnagrams("zzab", "ba") == [2]
```

Before submission, I cross-checked 2,000 random test cases against a naive baseline that sorts each substring of length `len(p)`, and every result matched.

## Summary

- Anagrams mean identical character frequencies: use a count array (not a set) to distinguish duplicate letters;
- A fixed-length sliding window with one-out, one-in incremental updates runs in `O(n·26)`, compared to `O(n·k log k)` for sorting;
- Checking the initial window separately and recording `i + 1` on each slide keeps indexing clean, while brute-force differential testing catches manual calculation traps like `"aba"`.
