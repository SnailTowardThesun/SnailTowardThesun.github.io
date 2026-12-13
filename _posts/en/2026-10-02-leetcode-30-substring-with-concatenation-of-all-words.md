---
lang: en
author: SnailTowardThesun
title: "LeetCode No.30: Substring with Concatenation of All Words"
categories: LeetCode
tags: [Hard, String, Hash Table, Sliding Window]
---

> Because both the window length and each word's length are fixed, splitting the window into `n` equal chunks and verifying word frequencies with a hash map solves the problem—the challenge lies in boundary details rather than algorithmic complexity.

## Problem

LeetCode 30. Substring with Concatenation of All Words

Difficulty: **Hard**

Given a string `s` and an array of strings `words` where all words have the same length, find all starting indices of substrings in `s` that are a concatenation of each word in `words` **exactly once**, in any order, without any intervening characters.

### Examples

```
Input: s = "wordgoodgoodgoodbestword", words = ["word","good","best","good"]
Output: [8]
Explanation: The substring starting at index 8 is "goodgoodbestword", which splits into good/good/best/word and matches the required word frequencies.
```

## Approach

### Window Enumeration + Word Frequency Counting

1. Let each word have length `ws`, so the total window length is `window_length = n × ws`; if `s` is shorter than `window_length`, return an empty vector immediately.
2. Record the target frequency of every word in `words` inside `lookup`.
3. Enumerate each starting index `i`: slice the window into `n` chunks of length `ws` and track actual counts in `tmp`.
   - If a chunk is not in `lookup` or `tmp[word]` exceeds its target count, abort early.
   - If all `n` chunks match, record `i`.

### Complexity Analysis

- **Time Complexity**: Approximately O((L - n·ws) × n × ws), where L is the length of `s`.
- **Space Complexity**: O(n).

## Implementation

{% raw %}
```cpp
class Solution {
public:
    vector<int> findSubstring(string s, vector<string>& words) {
        vector<int> ret;
        int n = words.size();
        int ws = words[0].size();
        int window_length = n * ws;

        if (s.size() < window_length) return ret;

        unordered_map<string, int> lookup;
        for (int i = 0; i < n; i++) lookup[words[i]]++;

        for (int i = 0; i <= (int)s.size() - window_length; i++) {
            unordered_map<string, int> tmp;
            bool is_same = true;
            for (int j = 0; j < n; j++) {
                string word = s.substr(i + j * ws, ws);
                auto it = lookup.find(word);
                if (it == lookup.end() || ++tmp[word] > it->second) {
                    is_same = false;
                    break;
                }
            }
            if (is_same) ret.push_back(i);
        }
        return ret;
    }
};
```
{% endraw %}

### Code Walkthrough

- `++tmp[word] > it->second` uses pre-increment to combine counting and overflow checking in a single step.
- The upper loop bound `<= s.size() - window_length` ensures the last valid starting index is included.

## Test Cases

{% raw %}
```cpp
TEST(top150, 30) {
    Solution s;
    auto st = "wordgoodgoodgoodbestword";
    vector<string> words{"word", "good", "best", "good"};
    EXPECT_EQ(s.findSubstring(st, words), (vector<int>{8}));
}
```
{% endraw %}

## Summary

1. Slicing a fixed-size window by a fixed word length reduces the problem to frequency matching.
2. Fail fast as soon as a word is missing or its count exceeds the target.
3. As an optimization, running a sliding window for each of the `ws` starting offsets reduces time complexity to O(L × ws).

## Addendum: Top 150 C++ Implementation

Below is the current implementation from the Top 150 source, synced to `cplusplus/questions/30.cpp`.

{% raw %}
```cpp
#include <unordered_map>

using namespace std;

class Solution {
   public:
    vector<int> findSubstring(string s, vector<string>& words) {
        vector<int> ret;

        int n = words.size();
        int ws = words[0].size();
        int window_length = n * ws;

        if (s.size() < window_length) {
            return ret;
        }

        /// sort(words.begin(), words.end());
        unordered_map<string, int> lookup;
        for (int i = 0; i < n; i++) {
            lookup[words[i]]++;
        }

        for (auto i = 0; i <= s.size() - window_length; i++) {
            auto ss = s.substr(i, window_length);
            unordered_map<string, int> tmp;
            bool is_same = true;
            for (auto j = 0; j < n; j++) {
                string word = s.substr(i + j * ws, ws);
                auto it = lookup.find(word);  // Word does not exist, or appears more times than required
                if (it == lookup.end() || ++tmp[word] > it->second) {
                    is_same = false;
                    break;
                }
            }

            if (is_same) {
                ret.push_back(i);
            }
        }

        return ret;
    }
};
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if anything differs from the earlier version above, treat this section as canonical.
- Key comments from the source are preserved to clarify variable roles and boundary handling.
