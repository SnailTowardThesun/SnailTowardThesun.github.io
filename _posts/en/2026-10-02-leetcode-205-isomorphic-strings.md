---
lang: en
author: SnailTowardThesun
title: "LeetCode No.205: Isomorphic Strings"
categories: LeetCode
tags: [Easy, String, Hash Table]
---

> Isomorphism requires a bijection: one map for s→t and another for t→s. A single one-way map misses collisions where multiple characters map to the same target.

## Problem

LeetCode 205. Isomorphic Strings

Difficulty: **Easy**

Given two strings `s` and `t` of the same length, determine if `s` can be transformed into `t` by a one-to-one character replacement. No two distinct characters may map to the same character.

### Examples

```
Input: s = "egg", t = "add"      Output: true
Input: s = "foo", t = "bar"      Output: false
Input: s = "paper", t = "title"  Output: true
```

## Approach

### Bidirectional Mapping Tables

1. Maintain `container_s` and `container_t` to record `s→t` and `t→s` mappings respectively.
2. Record a mapping the first time a character is seen.
3. For every pair of characters, verify that both tables agree with the current pairing; return `false` on any conflict in either direction.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(k), where k is the number of distinct characters.

## Implementation

```cpp
class Solution {
public:
    bool isIsomorphic(string s, string t) {
        unordered_map<char, char> container_s;
        unordered_map<char, char> container_t;
        for (int i = 0; i < (int)s.size(); i++) {
            if (container_s.count(s[i]) < 1) container_s[s[i]] = t[i];
            if (container_t.count(t[i]) < 1) container_t[t[i]] = s[i];
            if (container_s[s[i]] != t[i]) return false;
            if (container_t[t[i]] != s[i]) return false;
        }
        return true;
    }
};
```

### Code Walkthrough

- For cases like `"badc"→"baba"`, both `b` and `d` in `s` attempt to map to `b`; the second table catches the conflict at `d` and returns `false`.

## Test Cases

```cpp
TEST(top150, 205) {
    Solution s;
    EXPECT_TRUE(s.isIsomorphic("egg", "add"));
    EXPECT_FALSE(s.isIsomorphic("badc", "baba"));
    EXPECT_FALSE(s.isIsomorphic("foo", "bar"));
    EXPECT_TRUE(s.isIsomorphic("paper", "title"));
}
```

## Summary

1. Character replacement must be strictly bijective;
2. Both mapping tables are essential—neither can be omitted;
3. The same pattern applies directly to "Word Pattern".

## Addendum: Top 150 C++ Implementation

Below is the current implementation from the Top 150 source, synced to `cplusplus/questions/205.cpp`.

{% raw %}
```cpp
#include <unordered_map>

using namespace std;

class Solution {
   public:
    bool isIsomorphic(string s, string t) {
        unordered_map<char, char> container_s;
        unordered_map<char, char> container_t;
        for (auto i = 0; i < s.size(); i++) {
            if (container_s.count(s.at(i)) < 1) {
                container_s[s.at(i)] = t.at(i);
            }
            if (container_t.count(t.at(i)) < 1) {
                container_t[t.at(i)] = s.at(i);
            }
            if (container_s[s.at(i)] != t.at(i)) {
                return false;
            }
            if (container_t[t.at(i)] != s.at(i)) {
                return false;
            }
        }

        return true;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation stays in sync with the Top 150 source; if it differs from the earlier snippet above, treat this current version as canonical.
- Key source comments (where present) are preserved to clarify variable semantics and boundary handling.
