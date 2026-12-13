---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1614: Maximum Nesting Depth of the Parentheses"
categories: LeetCode
tags: [Easy, Stack, String]
---

> Parentheses nesting depth is simply the number of currently unclosed left parentheses—a single counter is enough, and a stack isn't strictly necessary.

## Problem

LeetCode 1614. Maximum Nesting Depth of the Parentheses

Difficulty: **Easy**

Given a **valid** parentheses string `s`, return the **nesting depth** of `s`. The nesting depth is the maximum number of nested parentheses in the string.

### Examples

```
Example 1:
Input: s = "(1+(2*3)+((8)/4))+1"
Output: 3
Explanation: Digit 8 is inside of 3 nested parentheses in the string.

Example 2:
Input: s = "(1)+((2))+(((3)))"
Output: 3
```

## Approach

### Counter Method

The nesting depth of parentheses equals the number of currently unclosed `'('` characters, so a single counter suffices:

1. Traverse the string. When encountering `'('`, increment `count++` and update the maximum depth `ret = max(ret, count)`.
2. When encountering `')'`, decrement `count--`.
3. Other characters (digits, operators) do not affect the depth and can be ignored.

This implementation also uses a stack to assist with matching parentheses (popping until `'('` is reached), though the core depth tracking is handled entirely by `count` and the stack is optional.

### Complexity Analysis

- **Time Complexity**: O(n), single pass.
- **Space Complexity**: O(n) for this stack-based implementation; O(1) for the pure counter version.

## Implementation

```cpp
class Solution {
public:
    int maxDepth(string s) {
        stack<char> st;
        int ret = 0;

        int count = 0;
        for (auto i: s) {
            if (i == '(') {
                st.emplace(i);
                count++;
                ret = max(ret, count);
            } else if (i == ')') {
                count--;

                // pop
                while (st.top() != '(') {
                    st.pop();
                }

                // pop '('
                st.pop();
            } else {
                st.emplace(i);
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- `count` maintains the number of currently unclosed left parentheses, i.e., the current depth.
- `ret = max(ret, count)` updates the maximum depth whenever a left parenthesis is pushed.
- The stack popping logic ensures parenthesis matching, while `count` is the sole source of the depth value.

## Test Cases

```cpp
TEST(Daily, 1614) {
    Solution s;
    string ss = "(1+(2*3)+((8)/4))+1";
    auto ret = s.maxDepth(ss);
    EXPECT_EQ(ret, 3);
}
```

## Summary

The simplest way to find the maximum nesting depth of parentheses:

1. Use a counter `count` to track the current depth.
2. Increment on `'('` and update the maximum; decrement on `')'`.
3. The stack can be omitted—a pure counter solves it in O(1) space.
