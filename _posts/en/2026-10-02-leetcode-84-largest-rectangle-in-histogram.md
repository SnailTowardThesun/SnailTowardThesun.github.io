---
lang: en
author: SnailTowardThesun
title: "LeetCode No.84: Largest Rectangle in Histogram"
categories: LeetCode
tags: [Hard, Stack, Monotonic Stack]
---

> Store indices in a monotonically increasing stack and pop to compute areas whenever a shorter bar appears—the first shorter bars to the left and right of the popped bar define its maximum expansion width.

## Problem

LeetCode 84. Largest Rectangle in Histogram

Difficulty: **Hard**

Given an array of integers `heights` representing the histogram's bar height where the width of each bar is `1`, return the area of the largest rectangle in the histogram.

### Examples

```
Input: heights = [2,1,5,6,2,3]
Output: 10
Explanation: The largest rectangle has height 2 and width 5, giving area 10.

Input: heights = [2,4]
Output: 4
```

## Approach

### Monotonically Increasing Stack

The stack stores indices whose corresponding heights stay monotonically increasing. For each position `i` (with an extra sentinel of height `0` appended at the end):

1. When the current height is less than the height at the stack top, pop the top bar and compute the rectangle area using its height `h`.
2. After popping, the new stack top is the first position to the left shorter than `h`, and `i` is the first position to the right shorter than `h`.
3. Width = `i - st.top() - 1` (if the stack becomes empty, the width is `i`, meaning no shorter bar exists on the left).
4. Area = `h × width`, updating the maximum area.

The trailing sentinel `0` ensures every remaining bar in the stack is popped and evaluated by the end of the loop without extra cleanup code.

### Complexity Analysis

- **Time Complexity**: O(n), as each bar is pushed and popped at most once.
- **Space Complexity**: O(n).

## Implementation

```cpp
class Solution {
public:
    int largestRectangleArea(vector<int>& heights) {
        stack<int> st;
        int maxArea = 0;
        int n = heights.size();

        for (int i = 0; i <= n; i++) {
            int curHeight = (i == n) ? 0 : heights[i];
            while (!st.empty() && heights[st.top()] > curHeight) {
                int h = heights[st.top()];
                st.pop();
                int width = st.empty() ? i : i - st.top() - 1;
                maxArea = max(maxArea, h * width);
            }
            st.push(i);
        }
        return maxArea;
    }
};
```

### Code Walkthrough

- Equal heights are not popped (`>` condition): equal-height bars are evaluated together at the rightmost boundary so the width spans properly.
- When the stack is empty, `width = i` corresponds to a rectangle extending all the way from the leftmost edge.

## Test Cases

```cpp
TEST(Daily, 84) {
    Solution s;
    vector<int> heights1 = {2, 1, 5, 6, 2, 3};
    EXPECT_EQ(s.largestRectangleArea(heights1), 10);
    vector<int> heights4 = {5, 4, 3, 2, 1};
    EXPECT_EQ(s.largestRectangleArea(heights4), 9);
}
```

## Summary

1. A monotonically increasing stack locates the first shorter bar on both the left and right of each bar;
2. Popping triggers area calculation with `width = rightBound - leftBound - 1`;
3. A trailing `0` sentinel flushes the stack in O(n) time and O(n) space.
