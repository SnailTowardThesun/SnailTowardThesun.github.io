---
lang: en
author: SnailTowardThesun
title: "LeetCode No.224: Basic Calculator"
categories: LeetCode
tags: [Hard, Stack, Math]
---

> Recursive descent and stack-based evaluation are two classic approaches to expression parsing, widely used in compilers, spreadsheets, and SQL parsers.

## Problem

LeetCode 224. Basic Calculator

Difficulty: **Hard**

Given a string `s` representing a valid expression, implement a basic calculator to evaluate it, and return the result of the evaluation.

- `s` consists of digits, `'+'`, `'-'`, `'('`, `')'`, and `' '`;
- The input expression is always valid, contains only addition and subtraction, and allows nested parentheses;
- All integers are non-negative, and the final result is guaranteed to fit in a 32-bit signed integer.

### Examples

```
Input: s = "1 + 1"
Output: 2

Input: s = " 2-1 + 2 "
Output: 3

Input: s = "(1+(4+5+2)-3)+(6+8)"
Output: 23
```

## Approach

### Single Pass + Stack for Outer Context

Since the expression only involves addition and subtraction, the only challenge is **nested parentheses**. Parentheses treat the sub-expression inside as a single unit and merge it into the outer layer with the sign preceding the opening parenthesis. We can push the outer state onto a stack upon entering parentheses, and pop to merge upon exiting.

Maintain three variables:

- `ret`: the accumulated result for the current level;
- `num`: the multi-digit number currently being parsed;
- `pre`: the sign preceding the current number (`+1` for addition, `-1` for subtraction).

Process each character one by one:

1. **Digit**: `num = num * 10 + digit`, building up the multi-digit integer;
2. **`'+'` / `'-'`**: accumulate `pre * num` into `ret`, reset `num`, and update `pre`;
3. **`'('`**: push the current level's `ret` and `pre` onto the stack in order, then reset for the inner level (`ret = 0, pre = 1`);
4. **`')'`**: first settle the last number inside the parentheses, then multiply the inner result by the saved outer sign and add the saved outer result from the stack;
5. **Space**: ignore it.

After the loop ends, the expression may not terminate with a closing parenthesis, leaving the final number unsettled, so return `ret + pre * num`.

Take `"2-(5-6)"` as an example: when encountering `(`, push `2` and `-1`; inside the parentheses, `5 - 6 = -1`; upon encountering `)`, compute `-1 × (-1) + 2 = 3`.

### Complexity Analysis

- **Time Complexity**: O(n), each character is processed once.
- **Space Complexity**: O(n), where the stack depth equals the nesting depth of parentheses.

## Implementation

```cpp
class Solution {
   public:
    int calculate(string s) {
        long ret = 0;
        long num = 0;
        long pre = 1;  // 1 for plus, -1 for minus
        stack<long> stk;

        for (auto c : s) {
            if (c >= '0' && c <= '9') {
                num = num * 10 + c - '0';
            } else if (c == '+') {
                ret += pre * num;
                num = 0;
                pre = 1;
            } else if (c == '-') {
                ret += pre * num;
                num = 0;
                pre = -1;
            } else if (c == '(') {
                stk.push(ret);
                stk.push(pre);
                ret = 0;
                pre = 1;
            } else if (c == ')') {
                ret += num * pre;
                num = 0;
                ret *= stk.top();
                stk.pop();
                ret += stk.top();
                stk.pop();
            }
        }

        return static_cast<int>(ret + pre * num);
    }
};
```

### Code Walkthrough

- **Push pairs of `(outer result, outer sign)` onto the stack**: when exiting parentheses, pop the sign first, then pop the result—do not reverse this order.
- **Unify subtraction as addition using `pre`**: each number only cares about its preceding sign, and an entire parenthesized result is merged by multiplying by its saved sign, keeping the logic clean and uniform.
- Intermediate values use `long` to avoid overflowing `int` during negation or accumulation; the problem guarantees the final result fits in 32 bits.

## Test Cases

```cpp
TEST(top150, 224) {
    Solution s;
    // Basic addition and subtraction
    EXPECT_EQ(s.calculate("1 + 1"), 2);
    // With spaces
    EXPECT_EQ(s.calculate(" 2-1 + 2 "), 3);
    // Nested parentheses
    EXPECT_EQ(s.calculate("(1+(4+5+2)-3)+(6+8)"), 23);
    // Edge case: single number
    EXPECT_EQ(s.calculate("2147483647"), 2147483647);
    // Edge case: minus sign before parentheses, negating the inner result
    EXPECT_EQ(s.calculate("2-(5-6)"), 3);
}
```

## Summary

1. For expressions with only `+` and `-`, the core challenge is parentheses: push outer result and sign on `(`, and merge back on `)`;
2. `pre` tracks the sign before the current number, unifying subtraction as signed addition;
3. Finish with `ret + pre * num`, achieving O(n) time and O(n) space.
