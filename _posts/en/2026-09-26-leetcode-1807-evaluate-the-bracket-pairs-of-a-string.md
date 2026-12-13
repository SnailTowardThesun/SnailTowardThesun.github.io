---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1807: Evaluate the Bracket Pairs of a String"
categories: LeetCode
tags: [Easy, Hash Table, String]
---

> Hash table preprocessing paired with a single linear scan is the most direct combination for template string substitution. When brackets are non-nested, no stack is needed—just locate the matching closing parenthesis.

## Problem

LeetCode 1807. Evaluate the Bracket Pairs of a String

Difficulty: **Easy**

You are given a string `s` that contains some bracket pairs, with each pair containing a non-empty key.

You are also given a 2D string array `knowledge`, where `knowledge[i] = [key_i, value_i]`.

Replace all bracket pairs and the keys inside them with their corresponding `value_i`. If a key does not exist in `knowledge`, replace the bracket pair with `'?'`.

### Examples

```
Example 1:
Input: s = "(name)is(age)yearsold"
       knowledge = [["name","bob"],["age","two"]]
Output: "bobistwoyearsold"

Example 2:
Input: s = "hi(name)"
       knowledge = [["a","b"]]
Output: "hi?"

Example 3:
Input: s = "(a)(a)(a)aaa"
       knowledge = [["a","yes"]]
Output: "yesyesyesaaa"
```

## Approach

### Preprocess the Knowledge Base with a Hash Table

Convert `knowledge` into an `unordered_map<string, string>`, trading a bit of space for time so every replacement lookup drops from linear search to average O(1).

### Scan the String Sequentially

Maintain a scan pointer `i`:

- When encountering a regular character: append it directly to the result string and increment `i`;
- When encountering `'('`: search from `i + 1` to find the matching `')'`, extract the key inside the brackets, and move `i` just past `')'`;
- If the key exists in the hash table, append its value; otherwise append `'?'`.

Because the problem guarantees that brackets are **never nested**, neither a stack nor recursion is needed. Every time we hit `'('`, scanning forward to the next `')'` completes the substitution.

### Walkthrough of Example 2

Input string: `hi(name)`, and `"name"` is absent from `knowledge`.

Scan steps:

1. `h` and `i` are regular characters, so output them directly;
2. Encounter `'('` and extract the key `"name"`;
3. `"name"` is not found in the hash table, so output `'?'`;
4. Final result: `"hi?"`.

### Complexity Analysis

- **Time Complexity**: O(n + m), where `n` is the length of `s` and `m` is the total length of all keys and values in `knowledge`.
- **Space Complexity**: O(m + n), for the hash table and the output string.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    string evaluate(string s, vector<vector<string>> &knowledge) {
        // Build a key -> value hash map
        unordered_map<string, string> lookup;
        for (auto i : knowledge) {
            lookup[i[0]] = i[1];
        }

        string ret = "";
        for (auto i = 0; i < s.size();) {
            // Output regular characters directly
            if (s.at(i) != '(') {
                ret += s.at(i);
                i++;
                continue;
            }

            // On '(', extract the key inside the brackets
            string tmp = "";
            int j = i + 1;
            for (; j < s.size(); j++) {
                if (s.at(j) == ')') {
                    break;
                }
                tmp += s.at(j);
            }
            i = j + 1;  // Jump past ')'

            // Look up replacement value, or fall back to '?'
            if (lookup.count(tmp) > 0) {
                ret += lookup[tmp];
            } else {
                ret += '?';
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- `lookup[i[0]] = i[1]`: turns each knowledge entry into an O(1) lookup.
- `i` and `j` act as one-shot two pointers: `j` extracts the bracket contents, and `i` jumps straight over the entire bracketed span afterward.
- Checking `lookup.count(tmp)` before indexing avoids accidentally inserting an empty string via `lookup[tmp]`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1807) {
    Solution s;

    // Example 1: all keys exist
    auto ss = "(name)is(age)yearsold";
    vector<vector<string>> knowledge = {{"name", "bob"}, {"age", "two"}};
    EXPECT_EQ(s.evaluate(ss, knowledge), "bobistwoyearsold");

    // Example 2: key does not exist
    vector<vector<string>> knowledge2 = {{"a", "b"}};
    EXPECT_EQ(s.evaluate("hi(name)", knowledge2), "hi?");

    // Example 3: multiple consecutive bracket pairs
    vector<vector<string>> knowledge3 = {{"a", "yes"}};
    EXPECT_EQ(s.evaluate("(a)(a)(a)aaa", knowledge3), "yesyesyesaaa");

    // Edge case: no brackets, return the original string
    vector<vector<string>> empty_knowledge;
    EXPECT_EQ(s.evaluate("hello", empty_knowledge), "hello");

    // Edge case: entire string is a single bracket pair
    vector<vector<string>> knowledge4 = {{"key", "value"}};
    EXPECT_EQ(s.evaluate("(key)", knowledge4), "value");
}
```
{% endraw %}

## Summary

This problem is a textbook "preprocess map + single pass" pattern. The key is not algorithmic difficulty, but recognizing two constraints in the problem statement:

1. Brackets are never nested, so no stack is needed;
2. Lookups may happen many times, so converting `knowledge` into a hash table first pays off immediately.

Once those two observations are clear, the implementation boils down to just two branches: pass regular characters straight through, and replace bracketed keys via hash lookup.
