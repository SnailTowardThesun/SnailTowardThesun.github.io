---
lang: en
author: SnailTowardThesun
title: "LeetCode No.68: Text Justification"
categories: LeetCode
tags: [Hard, String, Simulation]
---

> Two special rules for spacing: regular lines distribute spaces as evenly as possible with remainders added one by one from left to right; the last line and single-word lines are left-justified, padding all remaining spaces at the end.

## Problem

LeetCode 68. Text Justification

Difficulty: **Hard**

Given an array of strings `words` and a width `maxWidth`, format the text such that each line has exactly `maxWidth` characters and is fully (left and right) justified:
- Regular lines: distribute spaces between words as evenly as possible; when spaces do not divide evenly, the left slots receive more spaces than the right slots.
- The last line is left-justified, with a single space between words and remaining spaces padded at the end.
- Any line containing only a single word is also left-justified.

### Examples

```
words = ["This","is","an","example","of","text","justification."], maxWidth = 16
Output:
[
  "This    is    an",
  "example  of text",
  "justification.  "
]
```

## Approach

### Greedy Line Packing + Space Distribution

1. Iterate over `words`, greedily packing as many words into the current line as fit within `maxWidth` (reserving at least one space before each additional word).
2. For a line's word range `[left, right)`:
   - If the word count is 1 or `right` reaches the end (`right == n`): left-justify with single spaces between words and pad spaces at the end.
   - Otherwise: total spaces = `maxWidth` minus total word letters; number of gaps = `wordCount - 1`;
     - each gap receives `spaces / gaps` base spaces;
     - the first `spaces % gaps` gaps receive one extra space.
3. Build the complete line and append it to the result.

### Complexity Analysis

- **Time Complexity**: O(n), with each word processed a constant number of times (the constructed characters per line are bounded by `maxWidth`).
- **Space Complexity**: O(maxWidth) for a single line buffer.

## Implementation

```cpp
class Solution {
public:
    vector<string> fullJustify(vector<string>& words, int maxWidth) {
        vector<string> result;
        int n = words.size();
        int left = 0;

        while (left < n) {
            // Determine the range of words that fit on the current line
            int len = words[left].size();
            int right = left + 1;
            while (right < n && len + 1 + words[right].size() <= maxWidth) {
                len += 1 + words[right].size();
                right++;
            }

            int wordCount = right - left;
            int gaps = wordCount - 1;
            string line;

            // Last line or single-word line: left-justify
            if (right == n || gaps == 0) {
                for (int i = left; i < right; i++) {
                    if (i > left) line += " ";
                    line += words[i];
                }
                line += string(maxWidth - line.size(), ' ');
            } else {
                // Regular line: distribute spaces evenly
                int letters = 0;
                for (int i = left; i < right; i++) letters += words[i].size();
                int spaces = maxWidth - letters;
                int base = spaces / gaps;
                int extra = spaces % gaps;

                for (int i = left; i < right; i++) {
                    line += words[i];
                    if (i < right - 1) {
                        line += string(base + (i - left < extra ? 1 : 0), ' ');
                    }
                }
            }

            result.push_back(line);
            left = right;
        }
        return result;
    }
};
```

### Code Walkthrough

- During line packing, `len + 1` accounts for the mandatory single space before each subsequent word.
- `i - left < extra` gives one extra space to the first `extra` gaps.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 68) {
    Solution s;

    // Case 1: Regular line even distribution + remainder spaces on the left
    vector<string> words1 = {"This", "is", "an", "example", "of", "text", "justification."};
    auto ret1 = s.fullJustify(words1, 16);
    EXPECT_EQ(ret1.size(), 3);
    EXPECT_EQ(ret1[0], "This    is    an");
    EXPECT_EQ(ret1[2], "justification.  ");

    // Case 2: Single-word line left-justified with trailing spaces
    vector<string> words2 = {"Listen", "to", "many,", "speak", "to", "a", "few."};
    auto ret2 = s.fullJustify(words2, 6);
    EXPECT_EQ(ret2.size(), 6);
    EXPECT_EQ(ret2[1], "to    ");
    EXPECT_EQ(ret2[4], "to   a");

    // Case 3: Last line left-justified
    vector<string> words3 = {"Science", "is", "what", "we", "understand", "well", "enough",
                             "to", "explain", "to", "a", "computer."};
    auto ret3 = s.fullJustify(words3, 20);
    EXPECT_EQ(ret3.back(), "a computer.         ");
}
```
{% endraw %}

## Summary

1. Greedily determine the word range for each line;
2. Distribute spaces on regular lines by quotient + remainder, placing extra spaces from left to right;
3. Left-justify the last line and single-word lines, padding trailing spaces at the end.
