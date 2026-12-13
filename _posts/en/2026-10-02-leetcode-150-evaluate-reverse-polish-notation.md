---
lang: en
author: SnailTowardThesun
title: "LeetCode No.150: Evaluate Reverse Polish Notation"
categories: LeetCode
tags: [Medium, Stack, Array]
---

> Postfix expressions need no parentheses because each operator acts directly on the two operands before it—evaluating them linearly with a stack is also the fundamental execution model of stack-based virtual machines.

## Problem

LeetCode 150. Evaluate Reverse Polish Notation

Difficulty: **Medium**

Given an array of strings `tokens` representing an arithmetic expression in Reverse Polish Notation, where operands are integers and valid operators are `+`, `-`, `*`, `/`. Division truncates toward zero, and there is no division by zero. Return an integer representing the value of the expression.

### Examples

```
Input: tokens = ["2","1","+","3","*"]
Output: 9, i.e. (2+1)*3

Input: tokens = ["4","13","5","/","+"]
Output: 6, i.e. 4 + (13/5)
```

## Approach

### Stack Simulation

1. Convert numeric tokens to integers and push them onto the stack.
2. For an operator token, pop `last` and `pre`, compute `pre op last`, and push the result back onto the stack.
3. The sole remaining element on the stack is the final answer.

Operand order matters for subtraction and division: the first element popped is the right operand.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(n).

## Implementation

```cpp
class Solution {
public:
    int evalRPN(vector<string>& tokens) {
        stack<int> container;
        container.emplace(stoi(tokens[0]));
        int ret = stoi(tokens[0]);

        for (int i = 1; i < (int)tokens.size(); i++) {
            if (tokens[i] == "+" || tokens[i] == "-" ||
                tokens[i] == "*" || tokens[i] == "/") {
                int last = container.top(); container.pop();
                int pre = container.top(); container.pop();
                if (tokens[i] == "+") ret = pre + last;
                else if (tokens[i] == "-") ret = pre - last;
                else if (tokens[i] == "*") ret = pre * last;
                else ret = pre / last;
                container.emplace(ret);
            } else {
                container.emplace(stoi(tokens[i]));
            }
        }
        return ret;
    }
};
```

### Code Walkthrough

- The source file splits the four operations into separate branches; merging the operator check makes the structure much more compact.
- C++ integer division naturally truncates toward zero, matching the problem specification.

## Test Cases

```cpp
TEST(top150, 150) {
    Solution s;
    vector<string> tokens{"2", "1", "+", "3", "*"};
    EXPECT_EQ(9, s.evalRPN(tokens));
}
```

## Summary

1. Postfix expressions can be evaluated in linear time using a stack.
2. Pop order determines the correctness of subtraction and division.
3. The same model underpins expression compilers and stack-based virtual machines.

## Supplement: Top 150 C++ Implementation

Below is the current implementation in the Top 150 source code, synced to `cplusplus/questions/150.cpp`.

{% raw %}
```cpp
#include <stack>

using namespace std;

class Solution {
   public:
    int evalRPN(vector<string>& tokens) {
        stack<int> container;
        container.emplace(stoi(tokens[0]));

        int ret = stoi(tokens[0]);
        for (auto i = 1; i < tokens.size(); i++) {
            if (tokens[i] == "+") {
                // pop two to add
                int last = container.top();
                container.pop();
                int pre = container.top();
                container.pop();

                ret = pre + last;
                container.emplace(ret);

            } else if (tokens[i] == "-") {
                int last = container.top();
                container.pop();
                int pre = container.top();
                container.pop();

                ret = pre - last;
                container.emplace(ret);

            } else if (tokens[i] == "*") {
                int last = container.top();
                container.pop();
                int pre = container.top();
                container.pop();

                ret = pre * last;
                container.emplace(ret);

            } else if (tokens[i] == "/") {
                int last = container.top();
                container.pop();
                int pre = container.top();
                container.pop();

                ret = pre / last;
                container.emplace(ret);

            } else {
                container.emplace(stoi(tokens[i]));
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source file; if it differs from the earlier snippet above, treat this section as the canonical version.
- Key comments from the source code (if any) are preserved to clarify variable meanings and boundary handling.
