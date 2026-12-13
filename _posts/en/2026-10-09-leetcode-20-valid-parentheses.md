---
lang: en
author: SnailTowardThesun
title: "LeetCode No.20: Valid Parentheses"
categories: LeetCode
tags: [Easy, Stack, String]
---

> Bracket matching is Lesson 1 of compiler lexical analysis—JSON and XML validators do the exact same thing under the hood.

## Problem

LeetCode 20. Valid Parentheses

Difficulty: **Easy**

Given a string `s` containing just the characters `'('`, `')'`, `'{'`, `'}'`, `'['` and `']'`, determine if the input string is valid.

An input string is valid if:

- Open brackets must be closed by the same type of brackets.
- Open brackets must be closed in the correct order.
- Every close bracket has a corresponding open bracket of the same type.

### Examples

```
Input: s = "()"
Output: true

Input: s = "()[]{}"
Output: true

Input: s = "(]"
Output: false

Input: s = "([)]"
Output: false

Input: s = "{[]}"
Output: true
```

## Approach

### Stack Matching

Nested brackets naturally follow **LIFO (Last-In, First-Out)**: the innermost opening bracket is always closed first. This is a textbook use case for a stack.

1. When encountering an opening bracket `'('`, `'{'`, or `'['`, push it onto the stack.
2. When encountering a closing bracket:
   - **Stack is empty** -> no matching opening bracket exists (e.g. `"()]"`), return `false`.
   - **Top of stack does not match the closing bracket's type** -> interleaved nesting (e.g. `"([)]"`) or type mismatch (e.g. `"(]"`), return `false`.
   - Match succeeds -> pop the stack.
3. After scanning the entire string, **the stack must be empty**: leftover elements mean there are unclosed opening brackets (e.g. `"(("`).

Tracing `"{[]}"`: push `{`, push `[`, `]` matches top `[` and pops it, `}` matches top `{` and pops it; stack is empty -> `true`.

### Complexity Analysis

- **Time Complexity**: O(n), processing each character once.
- **Space Complexity**: O(n), in the worst case when all characters are opening brackets (e.g. `"((((("`).

## Implementation

```cpp
class Solution {
   public:
    bool isValid(string s) {
        stack<char> container;
        for (auto ch : s) {
            if (ch == '(' || ch == '{' || ch == '[') {
                container.emplace(ch);
            } else {
                if (container.size() == 0) {
                    return false;
                }

                auto top = container.top();
                if (top == '(' && ch != ')') {
                    return false;
                }
                if (top == '[' && ch != ']') {
                    return false;
                }
                if (top == '{' && ch != '}') {
                    return false;
                }

                container.pop();
            }
        }

        return container.empty();
    }
};
```

### Code Walkthrough

- **All three failure modes covered**: Empty stack (extra closing bracket), mismatch (interleaved or wrong type), and non-empty at the end (extra opening bracket) are all explicitly checked.
- **`emplace` directly onto the stack**: Unambiguous character construction; `push` works identically.
- **Alternative variation**: You can map closing brackets to opening brackets with a hash map, or push the *expected* closing bracket when seeing an opening bracket to eliminate the `if` chain.

## Test Cases

```cpp
TEST(Daily, 20) {
    Solution s;
    auto ss = "()[]{}";
    auto ret = s.isValid(ss);
    EXPECT_TRUE(ret);
}
```

## Summary

1. Push opening brackets and check the stack top on closing brackets, matching nested structures via LIFO.
2. Guard against three invalid cases: empty stack, type mismatch, and non-empty stack at the end.
3. O(n) time and O(n) space—a stack is the standard tool for bracket problems.
