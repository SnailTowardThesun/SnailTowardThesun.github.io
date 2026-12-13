---
lang: en
author: SnailTowardThesun
title: "LeetCode No.290: Word Pattern"
categories: LeetCode
tags: [Easy, Hash Table, String]
---

> Bidirectional mapping is the key to verifying a one-to-one correspondence—a pattern seen everywhere from compiler symbol tables to database column mappings.

## Problem

LeetCode 290. Word Pattern

Difficulty: **Easy**

Given a `pattern` and a string `s`, find if `s` follows the same pattern.

Here **follow** means a full match, such that there is a **bijection** between a letter in `pattern` and a non-empty word in `s`.

### Examples

```
Input: pattern = "abba", s = "dog cat cat dog"
Output: true
Explanation: a ↔ dog, b ↔ cat.

Input: pattern = "abba", s = "dog dog dog dog"
Output: false
Explanation: Both a and b would map to dog, violating the one-to-one bijection.

Input: pattern = "aaaa", s = "dog cat cat dog"
Output: false
```

## Approach

### Tokenization + Bidirectional Hash Mapping

At its core, this problem asks whether **a bijection exists between two sequences**: the `i`-th character of `pattern` must correspond uniquely to the `i`-th word of `s`.

A common pitfall is checking only a one-way mapping: in `"abba"` and `"dog dog dog dog"`, `a → dog` and `b → dog` each look consistent on their own, yet `a` and `b` cannot both map to `dog`. Therefore, we need **two hash maps** to enforce consistency in both directions:

1. **Tokenize**: Split `s` by spaces into a word array `words`; if `pattern` length differs from the word count, return `false` immediately;
2. **Bidirectional check**: Iterate over each pair `(c, w)` of character `c` and word `w`:
   - Both are unseen → record the bidirectional mapping `m1[c] = w` and `m2[w] = c`;
   - Only one has been seen → many-to-one conflict, return `false`;
   - Both have been seen → verify that their existing mappings point to each other; return `false` on mismatch.

### Complexity Analysis

- **Time Complexity**: O(n + m), where n is the length of `pattern` and m is the total length of `s`.
- **Space Complexity**: O(n + m), for storing the word list and both hash maps.

## Implementation

```cpp
class Solution {
   public:
    bool wordPattern(string pattern, string s) {
        vector<string> words;
        string tmp = "";
        for (auto ch : s) {
            if (ch == ' ' && !tmp.empty()) {
                words.emplace_back(tmp);
                tmp = "";
                continue;
            }

            tmp += ch;
        }
        if (!tmp.empty()) {
            words.emplace_back(tmp);
        }

        if (pattern.size() != words.size()) {
            return false;
        }

        unordered_map<char, string> m1;
        unordered_map<string, char> m2;
        for (auto i = 0; i < pattern.size(); ++i) {
            auto c = pattern.at(i);
            auto w = words.at(i);
            if (m1.find(c) == m1.end() && m2.find(w) == m2.end()) {
                m1[c] = w;
                m2[w] = c;
            } else {
                if (m1.find(c) == m1.end() || m2.find(w) == m2.end()) {
                    return false;
                }

                if (m1[c] != w || m2[w] != c) {
                    return false;
                }
            }
        }

        return true;
    }
};
```

### Code Walkthrough

- **Manual tokenization**: Scan character by character, flushing `tmp` into `words` upon hitting a space when the buffer is non-empty; append the trailing word after the loop (checking `!tmp.empty()` guards against empty tokens from consecutive spaces).
- **Length guard**: Different counts of letters and words can never form a bijection, so we return early.
- **Three-branch check**: `both new → insert mapping`, `one new → conflict`, `both seen → verify agreement` covers all possible states.

## Test Cases

```cpp
TEST(top150, 290) {
    Solution solution;
    // Valid bijection
    string pattern = "abba";
    string sentence = "dog cat cat dog";
    auto ret = solution.wordPattern(pattern, sentence);
    EXPECT_TRUE(ret);

    // Many-to-one conflict
    string duplicate_pattern = "abba";
    string duplicate_sentence = "dog dog dog dog";
    EXPECT_FALSE(solution.wordPattern(duplicate_pattern, duplicate_sentence));
}
```

## Summary

1. Checking a bijection requires bidirectional mapping—tracking only letter → word misses many-to-one conflicts;
2. Tokenize first, check lengths early, then validate position by position;
3. Runs in O(n + m) time with one hash map per direction.
