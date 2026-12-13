---
lang: en
author: SnailTowardThesun
title: "LeetCode No.12: Integer to Roman"
categories: LeetCode
tags: [Medium, String, Hash Table]
---

> Process the number digit by digit from thousands to ones—each digit only has 10 forms (0–9), which can be assembled using a single symbol array and uniform rules.

## Problem

LeetCode 12. Integer to Roman

Difficulty: **Medium**

Roman numerals are represented by seven symbols: I, V, X, L, C, D, and M. Given an integer in the range 1 to 3999, convert it to a Roman numeral.

### Examples

```
Input: 3       Output: "III"
Input: 4       Output: "IV"
Input: 58      Output: "LVIII"
Input: 1994    Output: "MCMXCIV"
```

## Approach

### Digit-by-Digit Processing

Each place value in a Roman numeral is represented independently, with symbols grouped in threes: `I V X`, `X L C`, and `C D M`. For a digit `d` at the current place:
- `d < 4`: repeat the base symbol `d` times (`III`)
- `d = 4`: base symbol + 5x symbol (`IV`)
- `d < 9`: 5x symbol + `(d - 5)` repetitions of the base symbol (`VII`)
- `d = 9`: base symbol + 10x symbol (`IX`)

Extract digits from thousands to ones, shifting the symbol pointer back by 2 positions at each step.

### Complexity Analysis

- **Time Complexity**: O(1), at most 4 digits are processed.
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    void romanstr(string& roman, int num, char* symbol) {
        if (num == 0) return;
        else if (num < 4) {
            for (int i = 0; i < num; i++) roman += *symbol;
        } else if (num == 4) {
            roman += *symbol;
            roman += *(symbol + 1);
        } else if (num < 9) {
            roman += *(symbol + 1);
            for (int i = 0; i < num - 5; i++) roman += *symbol;
        } else if (num == 9) {
            roman += *symbol;
            roman += *(symbol + 2);
        }
    }

    string intToRoman(int num) {
        char symbol[7] = {'I', 'V', 'X', 'L', 'C', 'D', 'M'};
        string roman = "";
        int scale = 1000;
        int p = 6;
        while (num > 0) {
            int bit = num / scale;
            romanstr(roman, bit, symbol + p);
            num %= scale;
            scale /= 10;
            p -= 2;
        }
        return roman;
    }
};
```

### Code Walkthrough

- `symbol + p` points to the start of the symbol group for the current place value, where the three symbols represent 1x, 5x, and 10x.
- 4 and 9 use subtractive notation and are handled as special cases.

## Test Cases

```cpp
TEST(Daily, 12) {
    Solution s;
    EXPECT_EQ(s.intToRoman(3), "III");
    EXPECT_EQ(s.intToRoman(58), "LVIII");
    EXPECT_EQ(s.intToRoman(1994), "MCMXCIV");
    EXPECT_EQ(s.intToRoman(3999), "MMMCMXCIX");
}
```

## Summary

1. Each digit has only 10 possible forms, with 4 and 9 using subtractive rules;
2. Shifting the symbol array pointer by 2 per place value keeps the logic uniform;
3. With a fixed input range, both time and space complexities are O(1).
