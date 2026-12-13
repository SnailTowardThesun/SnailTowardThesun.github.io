---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3754: Concatenate Non-Zero Digits and Multiply by Sum I"
categories: LeetCode
tags: [Easy, String, Math]
---

> Digit manipulation is a common foundational task in programming, where processing each digit requires careful attention to edge cases and type conversions.

## Problem

LeetCode 3754. Concatenate Non-Zero Digits and Multiply by Sum I

Difficulty: **Easy**

You are given an integer `n`.

Concatenate all the **non-zero digits** of `n` in their original order to form a new integer `x`. If there are no **non-zero digits**, then `x = 0`.

Let `sum` be the **sum of digits** of `x`.

Return an integer representing the value of `x * sum`.

### Examples

```
Example 1:
Input: n = 10203004
Output: 12340
Explanation:
- The non-zero digits are 1, 2, 3, and 4, so x = 1234.
- The digit sum is sum = 1 + 2 + 3 + 4 = 10.
- Thus, the answer is x * sum = 1234 * 10 = 12340.

Example 2:
Input: n = 1000
Output: 1
Explanation:
- The only non-zero digit is 1, so x = 1 and sum = 1.
- Thus, the answer is x * sum = 1 * 1 = 1.
```

## Approach

The core of this problem is iterating through every digit of `n`, filtering out zeros, and computing the concatenated value and digit sum.

### Core Idea

1. **String Conversion**: Convert the integer to a string and iterate over each character.
2. **Filter Non-Zero Digits**: Whenever a character is not `'0'`, append it to the result string and add its numeric value to the digit sum.
3. **Compute Result**: Convert the resulting string back to an integer and return its product with the digit sum.

### Step-by-Step Walkthrough

Take Example 1 with `n = 10203004`:

```
Step 1: Convert to string
num_str = "10203004"

Step 2: Iterate over each character
'1' -> non-zero, fin_str = "1", sum = 1
'0' -> skip
'2' -> non-zero, fin_str = "12", sum = 3
'0' -> skip
'3' -> non-zero, fin_str = "123", sum = 6
'0' -> skip
'0' -> skip
'4' -> non-zero, fin_str = "1234", sum = 10

Step 3: Compute result
x = 1234, sum = 10
Answer = 1234 * 10 = 12340
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    long long sumAndMultiply(int n) {
        if (n == 0) {
            return 0;
        }
        string fin_str = "";
        long long step = 0;
        string num_str = to_string(n);
        for (auto& c : num_str) {
            if (c != '0') {
                fin_str += c;
                step += c - '0';
            }
        }
        return stoll(fin_str) * step;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Special Case**: If `n == 0`, return `0` immediately.
2. **String Conversion**: Convert `n` to a string for easy digit-by-digit traversal.
3. **Character Loop**:
   - If the character is not `'0'`, append it to `fin_str`.
   - Accumulate `c - '0'` into `step` (the digit sum).
4. **Final Calculation**: Parse `fin_str` as `long long` via `stoll` and multiply by `step`.

### Complexity Analysis

- **Time Complexity**: `O(log n)`, proportional to the number of decimal digits in `n`.
- **Space Complexity**: `O(log n)` to store the intermediate strings.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3754) {
    Solution s;

    // Test case 1
    int n = 10203004;
    long long ret = s.sumAndMultiply(n);
    EXPECT_EQ(12340, ret);

    // Test case 2
    n = 1000;
    ret = s.sumAndMultiply(n);
    EXPECT_EQ(1, ret);

    // Test case 3: Edge case
    n = 0;
    ret = s.sumAndMultiply(n);
    EXPECT_EQ(0, ret);
}
```
{% endraw %}

## Summary

This is a straightforward digit-manipulation problem centered on extracting non-zero digits and computing their sum. Key details to watch for:
- Handling the `n = 0` edge case.
- Using `long long` to prevent integer overflow.
- Converting characters to digits with `c - '0'`.

Using string processing keeps the implementation clean and easy to follow.
