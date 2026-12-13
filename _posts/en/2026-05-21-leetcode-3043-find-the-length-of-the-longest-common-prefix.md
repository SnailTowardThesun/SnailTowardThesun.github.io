---
lang: en
author: SnailTowardThesun
title: "LeetCode No.3043: Find the Length of the Longest Common Prefix"
categories: LeetCode
tags: [Medium, String, Hash Table]
---

> A Trie (prefix tree) is widely used in string processing and search. Understanding prefix matching helps solve real-world problems such as phonebook lookup and URL routing.

## Problem

LeetCode 3043. Find the Length of the Longest Common Prefix

Difficulty: **Medium**

You are given two arrays with positive integers `arr1` and `arr2`.

A prefix of a positive integer is an integer formed by one or more of its digits, starting from its leftmost digit. For example, `123` is a prefix of `12345`, while `234` is not.

A common prefix of two integers `a` and `b` is an integer `c`, such that `c` is a prefix of both `a` and `b`. For example, `5655359` and `56554` have common prefixes `565` and `5655` while `1223` and `43456` have no common prefix.

You need to find the length of the longest common prefix between all pairs of integers `(x, y)` such that `x` belongs to `arr1` and `y` belongs to `arr2`.

Return the length of the longest common prefix among all pairs. If no common prefix exists among them, return `0`.

### Examples

```
Example 1:
Input: arr1 = [1,10,100], arr2 = [1000]
Output: 3
Explanation: There are 3 pairs (arr1[i], arr2[j]):
- The longest common prefix of (1, 1000) is 1.
- The longest common prefix of (10, 1000) is 10.
- The longest common prefix of (100, 1000) is 100.
The longest common prefix is 100 with a length of 3.

Example 2:
Input: arr1 = [1,2,3], arr2 = [4,4,4]
Output: 0
Explanation: There exists no common prefix for any pair (arr1[i], arr2[j]), hence we return 0.
```

## Approach

### Method 1: Prefix Hash Set

Use a hash set to store all possible prefixes from `arr1`, then search for the longest match from `arr2`.

1. **Build Prefix Set**: Iterate through `arr1` and insert every prefix of each number into an `unordered_set`
2. **Search for Longest Prefix**: Iterate through each number in `arr2`, checking its prefixes from longest to shortest
3. **Track Maximum**: Record the longest common prefix length found

### Step-by-Step Walkthrough

Take `arr1 = [1,10,100], arr2 = [1000]` as an example:

```
Step 1: Build the prefix set
- Prefixes of 1: 1
- Prefixes of 10: 1, 10
- Prefixes of 100: 1, 10, 100
Set contents: {1, 10, 100}

Step 2: Search for the longest prefix
- Prefixes of 1000: 1, 10, 100, 1000
  - 1000 is not in the set
  - 100 is in the set! Found a common prefix of length 3

Final answer: 3
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int longestCommonPrefix(vector<int>& arr1, vector<int>& arr2) {
        unordered_set<string> prefixes;
        for (int num : arr1) {
            string s = to_string(num);
            for (int i = 1; i <= static_cast<int>(s.size()); ++i) {
                prefixes.insert(s.substr(0, i));
            }
        }

        int result = 0;
        for (int num : arr2) {
            string s = to_string(num);
            for (int i = static_cast<int>(s.size()); i >= 1; --i) {
                if (prefixes.find(s.substr(0, i)) != prefixes.end()) {
                    result = max(result, i);
                    break;
                }
            }
        }

        return result;
    }
};
```
{% endraw %}

### Complexity Analysis

- **Time Complexity**: O(N * M), where N is the array length and M is the average number of digits per integer
- **Space Complexity**: O(N * M)

### Trie Optimization (Recommended)

A Trie is the classic data structure for prefix problems and handles this even more cleanly.

{% raw %}
```cpp
struct TrieNode {
    vector<shared_ptr<TrieNode>> children;
    TrieNode() : children(10) {}
};

class Trie {
public:
    void insert(const string& word) {
        auto node = root;
        for (const char c : word) {
            const int i = c - '0';
            if (node->children[i] == nullptr)
                node->children[i] = make_shared<TrieNode>();
            node = node->children[i];
        }
    }

    int search(const string& word) {
        int prefixLength = 0;
        auto node = root;
        for (const char c : word) {
            const int i = c - '0';
            if (node->children[i] == nullptr)
                break;
            node = node->children[i];
            ++prefixLength;
        }
        return prefixLength;
    }

private:
    shared_ptr<TrieNode> root = make_shared<TrieNode>();
};

class Solution {
public:
    int longestCommonPrefix(vector<int>& arr1, vector<int>& arr2) {
        int ans = 0;
        Trie trie;

        for (const int num : arr1)
            trie.insert(to_string(num));

        for (const int num : arr2)
            ans = max(ans, trie.search(to_string(num)));

        return ans;
    }
};
```
{% endraw %}

## Test Cases

{% raw %}
```cpp
TEST(Daily, 3043) {
    Solution s;

    auto arr1_1 = vector<int>{1, 10, 100};
    auto arr2_1 = vector<int>{1000};
    EXPECT_EQ(s.longestCommonPrefix(arr1_1, arr2_1), 3);

    auto arr1_2 = vector<int>{1, 2, 3};
    auto arr2_2 = vector<int>{4, 4, 4};
    EXPECT_EQ(s.longestCommonPrefix(arr1_2, arr2_2), 0);

    auto arr1_3 = vector<int>{123, 12345, 1234};
    auto arr2_3 = vector<int>{123456};
    EXPECT_EQ(s.longestCommonPrefix(arr1_3, arr2_3), 5);

    auto arr1_4 = vector<int>{100};
    auto arr2_4 = vector<int>{1};
    EXPECT_EQ(s.longestCommonPrefix(arr1_4, arr2_4), 1);
}
```
{% endraw %}

## Summary

This problem centers on understanding the definition of a common prefix and finding the longest match efficiently:

1. **Prefix Generation**: Converting numbers to strings makes generating all prefixes straightforward
2. **Hash Set Lookup**: Takes advantage of O(1) average lookup in `unordered_set`
3. **Reverse Search**: Checking prefixes from longest to shortest finds the longest match immediately
4. **Trie Optimization**: For larger datasets, a Trie is an even better choice

This problem demonstrates two classic approaches to prefix matching and serves as great practice for string processing and search algorithms.
