---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3838: Weighted Word Mapping"
categories: LeetCode
tags: [Hash Table, String]
---

> Character weight mapping is widely used in cryptography and data encoding, where frequency analysis can be used to break simple substitution ciphers.

## Problem

**LeetCode 3838. Weighted Word Mapping**

Difficulty: Medium

You are given an array of strings `words` and an integer array `weights` of length 26, where `weights[i]` represents the weight of the letter `'a' + i`.

For each word, calculate the sum of the weights of all its characters, take the result modulo 26 to get `k`, and map it to the letter `'z' - k`.

Return a string where each character corresponds to the mapped result of each word in `words`.

### Examples

**Input**:
```
words = ["abcd", "def", "xyz"]
weights = [5, 3, 12, 14, 1, 2, 3, 2, 10, 6, 6, 9, 7, 8, 7, 10, 8, 9, 6, 9, 9, 8, 3, 7, 7, 2]
```

**Output**:
```
"rij"
```

**Explanation**:
- `"abcd"`: `a(5) + b(3) + c(12) + d(14) = 34`, `34 % 26 = 8`, `'z' - 8 = 'r'`
- `"def"`: `d(14) + e(1) + f(2) = 17`, `17 % 26 = 17`, `'z' - 17 = 'i'`
- `"xyz"`: `x(8) + y(7) + z(2) = 17`, `17 % 26 = 17`, `'z' - 17 = 'j'`

## Approach

This problem comes down to summing character weights and mapping each word to a character:

1. **Iterate over `words`**: Process each word one by one
2. **Compute the weight sum**: Accumulate the weight of every character in the word
3. **Apply modulo 26**: Take the sum modulo 26 to obtain the offset `k`
4. **Map to a character**: Convert `k` into the letter `'z' - k`
5. **Build the result**: Append each mapped character to form the final string

The key is understanding the direct index mapping from `'a'..'z'` to `weights` and the reverse alphabetical mapping via `'z' - k`.

## Implementation

{% raw %}
```cpp
#include <vector>
#include <string>

using namespace std;

class Solution {
public:
    string map_word_weights(vector<string>& words, vector<int>& weights) {
        string ret;
        for (const auto& word : words) {
            int weight_sum = 0;
            for (char c : word) {
                weight_sum += weights[c - 'a'];
            }
            weight_sum %= 26;
            ret += 'z' - weight_sum;
        }
        return ret;
    }
};
```
{% endraw %}

## Complexity Analysis

- **Time Complexity**: $O(N \cdot L)$, where $N$ is the number of words and $L$ is the average word length, since we inspect every character of every word once.
- **Space Complexity**: $O(N)$ to store the output string, whose length equals the number of words.

## Test Cases

```cpp
TEST(Daily, 3838) {
    Solution s;
    vector<string> words{"abcd", "def", "xyz"};
    vector<int> weights{5, 3, 12, 14, 1, 2, 3, 2, 10, 6, 6, 9, 7, 8, 7, 10, 8, 9, 6, 9, 9, 8, 3, 7, 7, 2};
    EXPECT_EQ(s.map_word_weights(words, weights), "rij");
}
```

## Summary

This is a straightforward string-processing problem focusing on character indexing and modular arithmetic. By summing each character's weight and wrapping the total modulo 26 back into the lowercase alphabet, we produce the encoded string cleanly. Similar character-mapping patterns frequently appear in cryptography and data transformation tasks.
