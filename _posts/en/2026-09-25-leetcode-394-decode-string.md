---
lang: en
author: SnailTowardThesun
title: "LeetCode No.394: Decode String"
categories: LeetCode
tags: [Medium, Stack, String]
---

> "When you see nesting, think of a stack" is the first instinct in string parsing: HTML/XML tags, bracket matching, expression evaluation, and compressed string decoding all rely on a stack to save the context prior to entering an inner layer.

## Problem

LeetCode 394. Decode String

Difficulty: **Medium**

Given an encoded string, return its decoded string.

The encoding rule is: `k[encoded_string]`, where the `encoded_string` inside the square brackets is repeated `k` times. Note that `k` is guaranteed to be a positive integer.

You may assume that the input string is always valid: there are no extra white spaces, and square brackets are well-formed. Furthermore, the original data does not contain any digits, and digits are only for repeat counts `k`.

### Examples

```
Example 1:
Input: s = "3[a]2[bc]"
Output: "aaabcbc"

Example 2:
Input: s = "3[a2[c]]"
Output: "accaccacc"
Explanation: Decode the inner 2[c] = "cc" first to get 3[acc], then expand to "accaccacc".

Example 3:
Input: s = "2[abc]3[cd]ef"
Output: "abcabccdcdcdef"

Example 4:
Input: s = "abc3[cd]xyz"
Output: "abccdcdcdxyz"
```

## Approach

### Core Idea: Use a Stack to Save Context Before Entering Brackets

Nested structures naturally follow Last-In, First-Out (LIFO). Encountering `[` enters a new inner scope, while encountering `]` returns to the outer scope and appends the repeated inner result.

Maintain a stack storing the state right before each `[`:

```
stack entry = (string accumulated before the current '[', repeat count k for the current brackets)
```

Scan the string character by character and handle four cases:

1. **Digit**: accumulate multi-digit counts via `times = times * 10 + (c - '0')`. Since `k` can exceed 9 (e.g., `"12[a]"`), we must multiply by 10 rather than reading a single digit.
2. **Lowercase letter**: append directly to the current working string `ret`.
3. **`[`**: push the current `ret` and `times` onto the stack, then reset `ret` to empty and `times` to 0 to prepare for parsing the inner layer.
4. **`]`**: pop `(prev_str, repeat_times)` from the stack, append `ret` repeated `repeat_times` times onto `prev_str`, and make that the new `ret`.

Once the traversal finishes, `ret` holds the fully decoded string.

### Why a `pair` Instead of Two Separate Stacks?

Each `[` corresponds simultaneously to both the "outer string built so far" and the "repeat count for this layer"—the two must always be pushed and popped in lockstep. Bundling them into a `pair<string, int>` prevents the two stacks from ever drifting out of sync and keeps the code cleaner and safer.

### Complexity Analysis

- **Time Complexity**: O(length of decoded string). Each output character is appended a constant number of times with no redundant work.
- **Space Complexity**: O(n), where `n` is the input length; stack depth is bounded by the bracket nesting depth, plus the working string.

## Implementation

{% raw %}
```cpp
class Solution {
public:
    string decodeString(string s) {
        // Stack entry: (string built before current '[', repeat count for current brackets)
        stack<pair<string, int>> container;
        string ret;      // String currently being constructed
        int times = 0;   // Repeat count currently being parsed
        for (auto c : s) {
            if (c >= '0' && c <= '9') {
                // Accumulate digit by digit to support multi-digit counts (e.g. "12[a]")
                times = times * 10 + c - '0';
            } else if (c >= 'a' && c <= 'z') {
                ret += c;
            } else if (c == '[') {
                // Save current context and enter the inner bracket scope
                container.emplace(std::move(ret), times);
                times = 0;
                ret = "";
            } else if (c == ']') {
                // Pop outer context and append the inner string repeated tmp_times times
                auto tmp_ret = container.top().first;
                auto tmp_times = container.top().second;
                container.pop();

                for (auto i = 0; i < tmp_times; i++) {
                    tmp_ret += ret;
                }

                ret = tmp_ret;
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- `times * 10 + c - '0'`: standard digit-by-digit parsing that handles arbitrarily large repeat counts.
- `emplace(std::move(ret), times)`: constructs the pair in place while `std::move` transfers `ret`'s buffer into the stack without copying long strings.
- The `]` branch is the core step: the inner string `ret` is duplicated `tmp_times` times onto the outer prefix `tmp_ret`, matching the "expand k times" semantics directly.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 394) {
    Solution s;

    // Example 1: adjacent bracket pairs
    EXPECT_EQ(s.decodeString("3[a]2[bc]"), "aaabcbc");

    // Nested brackets: 3[a2[c]] -> 3[acc] -> accaccacc
    EXPECT_EQ(s.decodeString("3[a2[c]]"), "accaccacc");

    // Multiple adjacent brackets + plain characters
    EXPECT_EQ(s.decodeString("2[abc]3[cd]ef"), "abcabccdcdcdef");

    // Plain characters interleaved with brackets
    EXPECT_EQ(s.decodeString("abc3[cd]xyz"), "abccdcdcdxyz");

    // Multi-digit repeat count: 10[z]
    EXPECT_EQ(s.decodeString("10[z]"), "zzzzzzzzzz");
}
```
{% endraw %}

## Summary

LeetCode 394 is the quintessential introductory stack template: **one bracket layer corresponds to one stack frame—push context on `[`, restore and merge on `]`**. Keep three common pitfalls in mind: (1) accumulate digits with `times * 10`; (2) bind the outer string and repeat count in a `pair` so two stacks never desynchronize; (3) use `std::move` when pushing to avoid unnecessary string copies. This "push context, merge result on return" pattern reappears constantly in bracket matching, expression evaluation, and path simplification problems.
