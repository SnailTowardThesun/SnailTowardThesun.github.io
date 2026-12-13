---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3751: Total Waviness of Numbers in Range I"
categories: LeetCode
tags: [Medium, Array, Enumeration]
---

> Peak and valley detection algorithms in numeric sequences are commonly used in signal processing and trend analysis to identify local extrema in data.

## Problem

LeetCode 3751. Total Waviness of Numbers in Range I

Difficulty: **Medium**

You are given two integers `num1` and `num2`, representing a closed range `[num1, num2]`.

The **waviness** of a number is defined as the total count of its **peaks** and **valleys**:

- A digit is a **peak** if it is **strictly greater** than both of its immediate neighbors.
- A digit is a **valley** if it is **strictly less** than both of its immediate neighbors.
- The first and last digits of a number **cannot** be a peak or a valley.
- Any number with fewer than 3 digits has a waviness of 0.

Return the total sum of waviness for all numbers in the range `[num1, num2]`.

### Examples

```
Example 1:
Input: num1 = 120, num2 = 130
Output: 3
Explanation:
In the range [120, 130]:
- 120: middle digit 2 is a peak, waviness = 1.
- 121: middle digit 2 is a peak, waviness = 1.
- 130: middle digit 3 is a peak, waviness = 1.
All other numbers in the range have a waviness of 0.
Thus, the total waviness is 1 + 1 + 1 = 3.

Example 2:
Input: num1 = 198, num2 = 202
Output: 3
Explanation:
In the range [198, 202]:
- 198: middle digit 9 is a peak, waviness = 1.
- 201: middle digit 0 is a valley, waviness = 1.
- 202: middle digit 0 is a valley, waviness = 1.
All other numbers in the range have a waviness of 0.
Thus, the total waviness is 1 + 1 + 1 = 3.

Example 3:
Input: num1 = 4848, num2 = 4848
Output: 2
Explanation:
Number 4848: the second digit 8 is a peak, and the third digit 4 is a valley, giving a waviness of 2.
```

## Approach

This problem asks for the sum of waviness across all integers in a given range, which can be solved by enumerating each number and checking its peaks and valleys digit by digit.

### Core Idea

1. **Peak and Valley Check**:
   - Peak: a digit strictly greater than both its left and right neighbors.
   - Valley: a digit strictly smaller than both its left and right neighbors.
   - The first and last digits cannot be peaks or valleys.

2. **Algorithm Steps**:
   - Iterate through every number in `[num1, num2]`.
   - Convert each number to a string and check every interior digit for peaks or valleys.
   - Sum the waviness values across all numbers.

### Step-by-Step Walkthrough

Taking `4848` from Example 3:

```
Step 1: Convert the number to a string
num = "4848"

Step 2: Check interior digits (indices 1 and 2)

Check digit '8' at index 1:
- Left neighbor: '4' (index 0)
- Right neighbor: '4' (index 2)
- '8' > '4' and '8' > '4', satisfies the peak condition
- waviness += 1

Check digit '4' at index 2:
- Left neighbor: '8' (index 1)
- Right neighbor: '8' (index 3)
- '4' < '8' and '4' < '8', satisfies the valley condition
- waviness += 1

Final result: waviness = 2
```

Taking `120` as another example:

```
Step 1: Convert the number to a string
num = "120"

Step 2: Check interior digits (only index 1)

Check digit '2' at index 1:
- Left neighbor: '1' (index 0)
- Right neighbor: '0' (index 2)
- '2' > '1' and '2' > '0', satisfies the peak condition
- waviness = 1

Final result: waviness = 1
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int helper(int n) {
        string num = to_string(n);
        int ret = 0;

        for (int i = 1; i < num.size() - 1; i++) {
            bool p = false;
            bool v = false;
            if (num.at(i) > num.at(i-1) && num.at(i) > num.at(i+1)) {
                p = true;
            }

            if (num.at(i) < num.at(i-1) && num.at(i) < num.at(i + 1)) {
                v = true;
            }

            if (p || v) {
                ret++;
            }
        }

        return ret;
    }

    int totalWaviness(int num1, int num2) {
        int ret = 0;
        for (int i = num1; i <= num2; i++) {
            ret += helper(i);
        }

        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **`helper` function**: Computes the waviness of a single integer.
   - Converts the integer to a string for easy digit-by-digit access.
   - Loops through interior digits (from index `1` to `size - 2`).
   - Checks whether each digit is a peak or a valley and increments the count accordingly.

2. **`totalWaviness` function**: Computes the total waviness over the range.
   - Iterates over every integer in `[num1, num2]`.
   - Accumulates each integer's waviness.

### Complexity Analysis

- **Time Complexity**: O((num2 - num1) × log(num2)), where log(num2) is the number of digits.
- **Space Complexity**: O(log(num2)), for storing the string representation of each number.

Since the constraint guarantees `num2 <= 10^5` (at most 6 digits), direct enumeration easily passes within the time limit.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3751) {
    Solution s;

    // Example 1: num1 = 120, num2 = 130
    auto ret1 = s.totalWaviness(120, 130);
    EXPECT_EQ(3, ret1);

    // Example 2: num1 = 198, num2 = 202
    auto ret2 = s.totalWaviness(198, 202);
    EXPECT_EQ(3, ret2);

    // Example 3: num1 = 4848, num2 = 4848
    auto ret3 = s.totalWaviness(4848, 4848);
    EXPECT_EQ(2, ret3);

    // Edge case: numbers with fewer than 3 digits have waviness 0
    auto ret4 = s.totalWaviness(1, 99);
    EXPECT_EQ(0, ret4);

    // Edge case: single number 100
    auto ret5 = s.totalWaviness(100, 100);
    EXPECT_EQ(0, ret5);
}
```
{% endraw %}

## Summary

This is a straightforward enumeration and simulation problem. The key is understanding the definitions of peaks and valleys and handling numbers with fewer than 3 digits properly. Converting each integer to a string and checking adjacent digits yields a clean and intuitive solution that runs comfortably within the `10^5` constraint.
