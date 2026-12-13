---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1190: Reverse Substrings Between Each Pair of Parentheses"
categories: LeetCode
tags: [Easy, Stack, String]
---

> Parentheses and nested structures should immediately make you think of a stack. Here, the popping order itself reverses characters, saving an extra reverse call.

## Problem

LeetCode 1190. Reverse Substrings Between Each Pair of Parentheses

Difficulty: **Easy**

You are given a string `s` that consists of lowercase English letters and brackets. Reverse the strings in each pair of matching parentheses, starting from the innermost one, and return the final string.

Note: Your result should not contain any brackets.

### Examples

```
Example 1:
Input: s = "(abcd)"
Output: "dcba"

Example 2:
Input: s = "(u(love)i)"
Output: "iloveu"
Explanation: The substring "love" is reversed first to "evol", giving "(uevoli)", then the whole string is reversed to "iloveu".

Example 3:
Input: s = "a(bcdefghijkl(mno)p)q"
Output: "apmnolkjihgfedcbq"
```

## Approach

### Stack Simulation

Whenever a problem involves parentheses and nesting, a stack is almost always the go-to data structure.

Maintain a character stack and scan `s` from left to right:

1. **Regular letter or `'('`**: push directly onto the stack;
2. **When encountering `')'`**: pop characters until `'('` is reached, collecting the popped characters into `tmp` in order;
3. Pop `'('` itself, then push the characters in `tmp` back onto the stack in order.

The key insight is that **popping from top to bottom naturally produces the reversed order**. For instance, if the substring inside parentheses is `"love"`, the stack holds `l o v e` from bottom to top; popping yields `e v o l`, i.e., `"evol"`. Therefore, `tmp` does not need an extra `reverse` call before being pushed back.

Nested parentheses are handled automatically: inner pairs close first, get reversed, and are pushed back onto the stack; when an outer pair closes, the already-reversed inner result is treated as ordinary characters and reversed again, achieving innermost-to-outermost reversal.

Finally, the stack contains the final answer from bottom to top, but popping from the top produces it in reverse—so pop everything and run one final `reverse` to restore the correct order.

### Dry Run for Example 2

`s = "(u(love)i)"`:

| Step | Scanned | Stack (bottom to top) |
|------|---------|-----------------------|
| 1 | `(` | `(` |
| 2 | `u` | `( u` |
| 3 | `(` | `( u (` |
| 4 | `l o v e` | `( u ( l o v e` |
| 5 | `)` | Pop `evol`, drop `(`, push back → `( u e v o l` |
| 6 | `i` | `( u e v o l i` |
| 7 | `)` | Pop `iloveu`, drop `(`, push back → `i l o v e u` |

Pop all characters and reverse the result to get `"iloveu"`.

### Complexity Analysis

- **Time Complexity**: O(n²), in the worst case (fully nested parentheses) each character is pushed and popped O(n) times.
- **Space Complexity**: O(n), for the stack and temporary string.

> Follow-up: There is also an O(n) "precomputed bracket pairing + direction flipping (wormhole)" approach: pre-record the index of each matching parenthesis, then jump across pairs and flip the traversal direction whenever encountering a bracket—great for interview follow-ups.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    string reverseParentheses(string s) {
        stack<char> st;
        for (auto i : s) {
            if (i == ')') {
                // Collect all characters after '('; popping order is already reversed
                string tmp = "";
                while (st.top() != '(') {
                    tmp += st.top();
                    st.pop();
                }

                // pop '('
                st.pop();
                // tmp is already reversed, push back in order without calling reverse
                for (auto j : tmp) {
                    st.emplace(j);
                }
            } else {
                st.emplace(i);
            }
        }

        // Stack holds the forward string bottom-to-top; popping yields reverse order, so reverse at the end
        string ret = "";
        while (st.empty() == false) {
            ret += st.top();
            st.pop();
        }
        reverse(ret.begin(), ret.end());

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- `while (st.top() != '(')`: since the problem guarantees valid parentheses, `'('` is always in the stack, so an emptiness check isn't needed.
- Do **not** call `reverse` when collecting `tmp`: popping from the stack already reverses the order, and reversing again would undo it.
- Don't forget the final `reverse`: a stack can only pop in reverse order, so concatenating popped characters yields the backwards string.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 1190) {
    Solution s;
    // Example 2: nested parentheses
    string ss = "(u(love)i)";
    EXPECT_EQ(s.reverseParentheses(ss), "iloveu");

    // Example 1: single pair of parentheses
    EXPECT_EQ(s.reverseParentheses("(abcd)"), "dcba");

    // Example 3: letters outside parentheses, multi-level nesting
    EXPECT_EQ(s.reverseParentheses("a(bcdefghijkl(mno)p)q"), "apmnolkjihgfedcbq");

    // Edge case: no parentheses, return as-is
    EXPECT_EQ(s.reverseParentheses("abcd"), "abcd");

    // Edge case: multiple adjacent pairs "(ab)(cd)" -> "ba" + "dc"
    EXPECT_EQ(s.reverseParentheses("(ab)(cd)"), "badc");
}
```
{% endraw %}

## Summary

This problem is a classic exercise in using a stack for nested structures, with three key takeaways:

1. When encountering `)`, pop until `(`, where the popping order itself is the reversed order—no `reverse` needed on `tmp`;
2. Pushing the inner result back allows outer parentheses to reverse it again automatically, handling arbitrary nesting;
3. Popping the entire stack at the end produces the reversed answer, so don't forget the final `reverse`.
