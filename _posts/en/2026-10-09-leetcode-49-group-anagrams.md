---
lang: en
author: SnailTowardThesun
title: "LeetCode No.49: Group Anagrams"
categories: LeetCode
tags: [Medium, String, Hash Table]
---

> Anagrams share identical character counts. Either a sorted string or a fixed-length frequency tuple can serve as the grouping key; using a frequency key also avoids sorting.

## Problem

LeetCode 49. Group Anagrams

Difficulty: **Medium**

Given an array of strings `strs`, group the **anagrams** together. An anagram is a word or phrase formed by rearranging the letters of a different word or phrase, using all the original letters exactly once—for example, `"ate"` and `"tea"` are anagrams of `"eat"`. You can return the answer in any order.

### Examples

{% raw %}
```
Input: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [["bat"], ["nat", "tan"], ["ate", "eat", "tea"]]

Input: strs = [""]
Output: [[""]]

Input: strs = ["a"]
Output: [["a"]]
```
{% endraw %}

## Approach

### Sorted String as Hash Key

The defining property of anagrams is that **they become identical once sorted**. `"eat"`, `"tea"`, and `"ate"` all sort to `"aet"`.

This property makes the sorted string a natural hash table key:

1. Iterate through each string, make a copy, and sort it;
2. Use the sorted string as the key and append the original string to that key's group;
3. After scanning all strings, each value in the hash table is a group of anagrams—collect all values as the final result.

Taking Example 1:

```
"eat" → "aet" → Group 1
"tea" → "aet" → Group 1
"tan" → "ant" → Group 2
"ate" → "aet" → Group 1
"nat" → "ant" → Group 2
"bat" → "abt" → Group 3
```

> Follow-up: Using a 26-letter character count as the key optimizes the time complexity to O(n·(k+26)). Avoid multiplying prime numbers into a fixed-width integer directly, as the product can overflow and cause hash collisions between different words.

### Complexity Analysis

- **Time Complexity**: O(n · k log k), where n is the number of strings and k is the maximum string length (sorting each string takes O(k log k)).
- **Space Complexity**: O(n · k), for storing all strings in the hash table.

## Implementation

Both C++ and Python share the same logic (sorted string as key + automatic hash grouping). Click the tabs to switch languages:

<div class="lang-tabs">
  <input type="radio" id="lt49-cpp" name="lt49" checked>
  <input type="radio" id="lt49-py" name="lt49">
  <div class="lang-tab-nav">
    <label for="lt49-cpp">C++</label>
    <label for="lt49-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
class Solution {
   public:
    vector<vector<string> > groupAnagrams(vector<string> &strs) {
        unordered_map<string, vector<string> > container;
        for (auto str : strs) {
            auto sorted = str;
            sort(sorted.begin(), sorted.end());
            container[sorted].emplace_back(str);
        }

        vector<vector<string> > ret;
        for (auto it : container) {
            ret.emplace_back(it.second);
        }

        return ret;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
from collections import defaultdict


class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        container: defaultdict[str, list[str]] = defaultdict(list)
        for s in strs:
            key = "".join(sorted(s))  # Anagrams match after sorting; use as grouping key
            container[key].append(s)  # Auto-creates empty group if key is missing (lookup + insert in one line)
        return list(container.values())
{% endhighlight %}
    </div>
  </div>
</div>

### Code Walkthrough

- **How `container[sorted]` works**: `operator[]` automatically inserts an empty `vector<string>` when the key is missing, performing both lookup and insertion in a single line.
- **Copy before sorting**: `auto sorted = str` creates a copy so sorting only mutates the copy while the original string enters the group intact.
- **Collecting results**: Iterating over the hash table pushes each `it.second` (anagram group) into the result; the relative order within each group matches the input order.
- **Python version**: `defaultdict(list)` mirrors C++ `operator[]`'s auto-initialization semantics; `"".join(sorted(s))` builds the sorted key in one step, and `list(container.values())` collects all groups.

## Test Cases

C++ tests:

```cpp
TEST(top150, 49) {
    Solution s;
    // Classic grouping
    vector<string> strs{"eat", "tea", "tan", "ate", "nat", "bat"};
    auto ret = s.groupAnagrams(strs);
    EXPECT_EQ(ret.size(), 3);

    // Single empty string
    vector<string> empty{""};
    EXPECT_EQ(s.groupAnagrams(empty).size(), 1);

    // Single character
    vector<string> single{"a"};
    EXPECT_EQ(s.groupAnagrams(single).size(), 1);
}
```

Python tests (HOT 100 version) — since the problem allows any return order, canonicalize by sorting both within each group and across groups before comparing:

```python
def test_solution() -> None:
    solution = Solution()

    def canonical(result: list[list[str]]) -> list[list[str]]:
        """Sort both within and across groups into canonical form to handle arbitrary return order"""
        return sorted(sorted(g) for g in result)

    # ---- Official Example 1: Three anagram groups ----
    assert canonical(solution.groupAnagrams(["eat", "tea", "tan", "ate", "nat", "bat"])) == [
        ["ate", "eat", "tea"],
        ["bat"],
        ["nat", "tan"],
    ]

    # ---- Official Example 2: Single empty string forms its own group ----
    assert solution.groupAnagrams([""]) == [[""]]

    # ---- Official Example 3: Single character ----
    assert solution.groupAnagrams(["a"]) == [["a"]]

    # ---- All mutually anagrams: single group ----
    assert canonical(solution.groupAnagrams(["abc", "cba", "bca"])) == [["abc", "bca", "cba"]]

    # ---- No anagrams: each in its own group ----
    assert canonical(solution.groupAnagrams(["ab", "cd"])) == [["ab"], ["cd"]]
```

## Summary

1. Anagrams become identical after sorting, making the sorted string a natural hash key;
2. `map[key].push_back(str)` handles grouping in a single line;
3. Runs in O(n·k·log k) time, which can be optimized to O(n·k) using a character-count key.
