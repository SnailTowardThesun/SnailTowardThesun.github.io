---
lang: en
author: SnailTowardThesun
title: "LeetCode No.71: Simplify Path"
categories: LeetCode
tags: [Medium, Stack, String]
---

> `".."` essentially undoes the previous push, while `"."` is a no-op—once you split the path by slashes, this reduces to a straightforward stack problem.

## Problem

LeetCode 71. Simplify Path

Difficulty: **Medium**

Given a Unix-style absolute path, convert it to its canonical path: collapse consecutive `'/'` into one, ignore `"."`, move up one level on `".."`, and omit any trailing `'/'` (except for the root directory).

### Examples

```
Input: "/home/user/Documents/../Pictures"
Output: "/home/user/Pictures"

Input: "/home//foo/"
Output: "/home/foo"
```

## Approach

### Tokenize + Stack

1. Traverse the path, splitting on `'/'` to collect every non-empty token.
2. Process each token by rule:
   - `".."`: pop from the stack if non-empty (cannot go above the root directory)
   - `"."`: skip
   - normal directory name: push onto the stack
3. Join tokens from bottom to top, prefixing each with `'/'`, and remove any extra trailing slash.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(n).

## Implementation

```cpp
class Solution {
public:
    string simplifyPath(string path) {
        vector<string> container;
        string tmp = "";
        for (char i : path) {
            if (i == '/') {
                if (tmp != "") container.emplace_back(tmp);
                tmp = "";
                continue;
            }
            tmp += i;
        }
        if (tmp != "") container.emplace_back(tmp);

        vector<string> simple_container;
        for (const string& i : container) {
            if (i == "..") {
                if (!simple_container.empty()) simple_container.pop_back();
            } else if (i == ".") {
                continue;
            } else {
                simple_container.emplace_back(i);
            }
        }

        string ret = "/";
        for (const string& i : simple_container) {
            ret += i;
            ret += '/';
        }
        if (ret.size() > 1 && ret.back() == '/') ret.pop_back();
        return ret;
    }
};
```

### Code Walkthrough

- The tokenizing loop pushes `tmp` on `'/'` only when `tmp` is non-empty, which naturally collapses consecutive slashes.
- `".."` at the root directory is handled by skipping `pop_back` when the stack is empty, so the result always starts with `'/'`.

## Test Cases

```cpp
TEST(top150, 71) {
    Solution s;
    EXPECT_EQ(s.simplifyPath("/home/user/Documents/../Pictures"), "/home/user/Pictures");
    EXPECT_EQ(s.simplifyPath("/../"), "/");
}
```

## Summary

1. Split tokens on `'/'` so consecutive slashes merge automatically;
2. Pop on `".."`, skip `"."`, and push everything else;
3. An empty stack yields `"/"`, preventing out-of-bounds traversal above root.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source, synced to `cplusplus/questions/71.cpp`.

{% raw %}
```cpp
using namespace std;

class Solution {
   public:
    string simplifyPath(string path) {
        string ret = "";

        vector<string> container;
        string tmp = "";
        for (auto i : path) {
            if (i == '/') {
                if (tmp != "") {
                    container.emplace_back(tmp);
                }
                tmp = "";
                continue;
            }
            tmp += i;
        }

        if (tmp != "") {
            container.emplace_back(tmp);
        }

        vector<string> simple_container;
        for (auto i : container) {
            if (i == "..") {
                if (!simple_container.empty()) {
                    simple_container.pop_back();
                }
            } else if (i == ".") {
                continue;
            } else {
                simple_container.emplace_back(i);
            }
        }

        ret = "/";
        for (auto i : simple_container) {
            ret += i;
            ret += '/';
        }

        if (ret.size() > 1 && ret.at(ret.size() - 1) == '/') {
            ret.pop_back();
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs from earlier snippets above, treat this section as the canonical version.
- Key comments from the source (if any) are preserved to help cross-reference variable meanings and edge-case handling.
