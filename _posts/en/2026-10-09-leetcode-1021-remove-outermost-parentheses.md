---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1021: Remove Outermost Parentheses"
categories: LeetCode
tags: [Easy, Stack, String]
---

> Parenthesis nesting depth is a core concept in parsers—auto-indentation in code editors relies on tracking that very depth.

## Problem

LeetCode 1021. Remove Outermost Parentheses

Difficulty: **Easy**

A valid parentheses string is either empty `""`, `"(" + A + ")"`, or `A + B`, where `A` and `B` are valid parentheses strings.

A primitive valid parentheses string is a non-empty valid parentheses string that cannot be split into two non-empty valid parentheses strings.

Given a valid parentheses string `s`, consider its primitive decomposition: `s = P_1 + P_2 + ... + P_k`, where `P_i` are primitive valid parentheses strings. Return `s` after removing the **outermost parentheses** of every primitive string in the primitive decomposition of `s`.

### Examples

```
Input: s = "(()())(())"
Output: "()()()"
Explanation: The primitive decomposition is "(()())" + "(())".
After removing outer parentheses of each part, this is "()()" + "()" = "()()()".

Input: s = "(()())(())(()(()))"
Output: "()()()()(())"

Input: s = ""
Output: ""
```

## Approach

### Tracking Nesting Depth with a Stack

The criterion for identifying outermost parentheses is simple: **an `'('` encountered when the stack is empty (depth 0), and the `')'` that empties the stack** form the outer shell of a primitive string.

Use a `stack<char>` (a simple depth counter works just as well) to track the current nesting state:

1. **`'('`**: check first—if the stack is non-empty, it is not outermost, so append it to the result; then push it onto the stack.
2. **`')'`**: pop the matching `'('` from the stack first; if the stack is still non-empty afterward, it is not outermost, so append it to the result.

This naturally skips the outer shell at two moments—"before pushing" and "after emptying"—while keeping all inner characters.

Take `"(()())(())"` as an example: the first `(` sees an empty stack and is skipped; the inner characters all see a non-empty stack and are kept; the 6th character `)` empties the stack and is skipped. The same applies to the second primitive string, yielding `"()()()"`.

### Complexity Analysis

- **Time Complexity**: O(n), processing each character once.
- **Space Complexity**: O(n), for the stack and result string.

## Implementation

```cpp
class Solution {
   public:
    string removeOuterParentheses(string s) {
        string ret;
        stack<char> container;
        for (auto ch : s) {
            if (ch == '(') {
                if (!container.empty()) {
                    ret += ch;
                }
                container.emplace(ch);
            } else {
                if (container.top() == '(') {
                    container.pop();
                }
                if (!container.empty()) {
                    ret += ch;
                }
            }
        }

        return ret;
    }
};
```

### Code Walkthrough

- **Two check timings**: `'('` is checked **before** pushing (keep if non-empty), and `')'` is checked **after** popping (keep if non-empty), filtering out both the opening and closing outer parentheses.
- **Role of the stack**: Because the input is guaranteed to be valid, the stack only ever holds `'('`, so an `int depth` counter can replace it completely for O(1) auxiliary space (excluding the output string).
- **Keeping the original logic**: Retaining the explicit stack clearly illustrates the idea of nesting depth.

## Test Cases

```cpp
TEST(Daily, 1021) {
    Solution s;
    // Two primitive strings
    EXPECT_EQ(s.removeOuterParentheses("(()())(())"), "()()()");
    // Primitive strings with nesting
    EXPECT_EQ(s.removeOuterParentheses("(()())(())(()(()))"), "()()()()(())");
    // Empty string
    EXPECT_EQ(s.removeOuterParentheses(""), "");
    // Single primitive string
    EXPECT_EQ(s.removeOuterParentheses("()()"), "()()");
}
```

## Summary

1. Outermost parentheses = an `'('` when the stack is empty and the `')'` that empties it.
2. Check `'('` before pushing and `')'` after popping to strip the outer shell.
3. With valid input guaranteed, the stack can be simplified to a depth counter in O(n) time.
