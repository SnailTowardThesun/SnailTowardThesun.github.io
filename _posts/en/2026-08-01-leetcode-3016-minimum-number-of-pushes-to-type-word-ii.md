---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3016: Minimum Number of Pushes to Type Word II"
categories: LeetCode
tags: [Medium, Greedy, Sorting]
---

> Greedy algorithms are widely used in resource allocation problems—assigning the most frequently accessed items to the lowest-cost slots is a classic strategy.

## Problem

LeetCode 3016. Minimum Number of Pushes to Type Word II

Difficulty: **Medium**

You are given a string `word` containing lowercase English letters.

Telephone keypads have keys mapped with distinct collections of lowercase English letters, which you can use to form words by pushing them. Specifically, the keys `2` through `9` (8 keys total) can each be mapped to any number of letters. The letters on each key are ordered: the 1st letter requires 1 push, the 2nd requires 2 pushes, and so on.

You may customize the mapping of letters to keys. Return the minimum number of pushes needed to type `word`.

### Examples

```
Example 1:
Input: word = "abcde"
Output: 5
Explanation: Map a, b, c, d, e to the 1st position of 5 different keys. Each takes 1 push, totaling 5.

Example 2:
Input: word = "xyzxyzxyzxyz"
Output: 12
Explanation: x, y, z each appear 4 times. Map them to the 1st position of 3 keys (1 push each), totaling 4 × 3 = 12.

Example 3:
Input: word = "aabbccddeeffff"
Output: 14
Explanation: f appears 4 times -> 1st position (4 × 1 = 4); a-e each appear 2 times -> 1st position (5 × 2 × 1 = 10). Total = 14.
```

## Approach

### Core Idea

Greedy strategy: assign letters with higher frequencies to the 1st position of a key (1 push), the next highest frequencies to the 2nd position (2 pushes), and so on.

### Step-by-Step Walkthrough

1. **Count Frequencies**: Count the occurrences of each letter.
2. **Sort Descending**: Sort the frequencies from highest to lowest.
3. **Group & Cost Calculation**:
   - The top 8 letters go into the 1st position of the 8 keys (1 push each).
   - Letters 9–16 go into the 2nd position (2 pushes each).
   - Letters 17–24 go into the 3rd position (3 pushes each).
   - And so on.
4. **Accumulate**: Sum `frequency × pushes` over all letters.

Taking Example 2 (`word = "xyzxyzxyzxyz"`):

```
Step 1: Count frequencies
x: 4, y: 4, z: 4

Step 2: Sort descending
[4, 4, 4, 0, 0, ..., 0]

Step 3: Group calculation
Index 0: freq 4, pushes = 0/8 + 1 = 1 -> 4 × 1 = 4
Index 1: freq 4, pushes = 1/8 + 1 = 1 -> 4 × 1 = 4
Index 2: freq 4, pushes = 2/8 + 1 = 1 -> 4 × 1 = 4
Index 3+: freq 0, stop

Result: 4 + 4 + 4 = 12
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int minimumPushes(string word) {
        array<int, 26> freq{};
        for (char c : word) {
            freq[c - 'a']++;
        }

        sort(freq.begin(), freq.end(), greater<int>());

        int ret = 0;
        for (int i = 0; i < 26 && freq[i] > 0; i++) {
            ret += (i / 8 + 1) * freq[i];
        }
        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Frequency Counting**: Uses `array<int, 26>` for direct indexing, which is faster than `unordered_map`.
2. **Sorting**: Sorts the frequency array in descending order so the most frequent letters come first.
3. **Grouping**: Integer division `i / 8` neatly groups every 8 letters into the same push-count tier.
4. **Early Exit**: Checking `freq[i] > 0` stops the loop once all appearing letters are processed.

### Complexity Analysis

- **Time Complexity**: `O(n + 26 log 26)` ≈ `O(n)`, where `n` is the length of `word`.
- **Space Complexity**: `O(1)`, using a fixed 26-element array.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3016) {
    Solution s;

    EXPECT_EQ(s.minimumPushes("abcde"), 5);
    EXPECT_EQ(s.minimumPushes("xyzxyzxyzxyz"), 12);
    EXPECT_EQ(s.minimumPushes("aabbccddeeffff"), 14);
}
```
{% endraw %}

## Summary

This is a classic greedy problem. The key insight is that across 8 keys, there are 8 "1-push" slots at position 1, 8 "2-push" slots at position 2, and so forth. Placing the highest-frequency letters into the lowest-cost slots minimizes the total number of pushes.

Two clean implementation details:
- Using `array<int, 26>` instead of `unordered_map` avoids hashing overhead.
- Using integer division `i / 8` instead of `floor(i / 8.0)` avoids floating-point arithmetic.
