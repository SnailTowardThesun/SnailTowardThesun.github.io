---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2657: Find the Prefix Common Array of Two Arrays"
categories: LeetCode
tags: [Medium, Array, Hash Table]
---

> Prefix common array problems are widely used in data stream analysis and collaborative filtering algorithms. Understanding the prefix concept helps solve a broad range of array traversal problems.

## Problem

LeetCode 2657. Find the Prefix Common Array of Two Arrays

Difficulty: **Medium**

You are given two 0-indexed integer permutations `A` and `B` of length `n`.

A prefix common array of `A` and `B` is an array `C` such that `C[i]` is equal to the count of numbers that are present at or before the index `i` in both `A` and `B`.

Return the prefix common array of `A` and `B`.

A sequence of `n` integers is called a permutation if it contains all integers from `1` to `n` exactly once.

### Examples

```
Example 1:
Input: A = [1,3,2,4], B = [3,1,2,4]
Output: [0,2,3,4]
Explanation:
At i = 0: no number is common, so C[0] = 0.
At i = 1: 1 and 3 are common in A and B, so C[1] = 2.
At i = 2: 1, 2, and 3 are common in A and B, so C[2] = 3.
At i = 3: 1, 2, 3, and 4 are common in A and B, so C[3] = 4.

Example 2:
Input: A = [2,3,1], B = [3,1,2]
Output: [0,1,3]
Explanation:
At i = 0: no number is common, so C[0] = 0.
At i = 1: only 3 is common in A and B, so C[1] = 1.
At i = 2: 1, 2, and 3 are common in A and B, so C[2] = 3.
```

## Approach

This problem can be solved using a dual frequency-counting array approach.

### Core Idea

1. **Counting Arrays**: Use two counting arrays `cnt1` and `cnt2` to record the number of occurrences of each element in `A` and `B`, respectively.
2. **Prefix Traversal**: Iterate through arrays `A` and `B`, incrementing the count for each encountered element.
3. **Enumeration**: Iterate over all possible element values from `1` to `n`, summing `min(cnt1[j], cnt2[j])` into the answer for index `i`.

### Walkthrough

Taking `A = [1,3,2,4]`, `B = [3,1,2,4]` as an example:

```
Initialize: cnt1 = [0,0,0,0,0], cnt2 = [0,0,0,0,0]

i=0: A[0]=1, B[0]=3
  cnt1[1]++, cnt2[3]++
  Enumerate 1..4: min(cnt1[1],cnt2[1])+min(cnt1[2],cnt2[2])+min(cnt1[3],cnt2[3])+min(cnt1[4],cnt2[4])
                = min(1,0)+min(0,0)+min(0,1)+min(0,0) = 0
  C[0] = 0

i=1: A[1]=3, B[1]=1
  cnt1[3]++, cnt2[1]++
  Sum over 1..4: min(1,1)+min(0,0)+min(1,1)+min(0,0) = 2
  C[1] = 2

i=2: A[2]=2, B[2]=2
  cnt1[2]++, cnt2[2]++
  Sum over 1..4: min(1,1)+min(1,1)+min(1,1)+min(0,0) = 3
  C[2] = 3

i=3: A[3]=4, B[3]=4
  cnt1[4]++, cnt2[4]++
  Sum over 1..4: min(1,1)+min(1,1)+min(1,1)+min(1,1) = 4
  C[3] = 4

Final result: [0,2,3,4]
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    vector<int> findThePrefixCommonArray(vector<int>& A, vector<int>& B) {
        int n = static_cast<int>(A.size());
        vector<int> ans(n);
        vector<int> cnt1(n + 1, 0), cnt2(n + 1, 0);

        for (int i = 0; i < n; ++i) {
            ++cnt1[A[i]];
            ++cnt2[B[i]];

            for (int j = 1; j <= n; ++j) {
                ans[i] += min(cnt1[j], cnt2[j]);
            }
        }

        return ans;
    }
};
```
{% endraw %}

### Complexity Analysis

- **Time Complexity**: O(n²), where n is the length of the arrays.
- **Space Complexity**: O(n).

### Single-Pass Optimization

In addition to the approach above, we can optimize the time complexity to linear using a single frequency array:

{% raw %}
```cpp
class Solution {
public:
    vector<int> findThePrefixCommonArray(vector<int>& A, vector<int>& B) {
        int n = A.size();
        vector<int> ans(n);
        vector<int> visited(n + 1, 0);
        int common = 0;

        for (int i = 0; i < n; ++i) {
            if (++visited[A[i]] == 2) common++;
            if (++visited[B[i]] == 2) common++;
            ans[i] = common;
        }

        return ans;
    }
};
```
{% endraw %}

This approach leverages the fact that both arrays are permutations, so each element appears exactly once per array. By tracking occurrences in `visited`, whenever an element's count reaches `2`, it has appeared in both `A` and `B`.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2657) {
    Solution s;

    // Test case 1: Basic example
    auto A1 = vector<int>{1, 3, 2, 4};
    auto B1 = vector<int>{3, 1, 2, 4};
    auto ret1 = s.findThePrefixCommonArray(A1, B1);
    EXPECT_EQ(ret1.size(), 4);
    EXPECT_EQ(ret1[0], 0);
    EXPECT_EQ(ret1[1], 2);
    EXPECT_EQ(ret1[2], 3);
    EXPECT_EQ(ret1[3], 4);

    // Test case 2: Another basic example
    auto A2 = vector<int>{2, 3, 1};
    auto B2 = vector<int>{3, 1, 2};
    auto ret2 = s.findThePrefixCommonArray(A2, B2);
    EXPECT_EQ(ret2.size(), 3);
    EXPECT_EQ(ret2[0], 0);
    EXPECT_EQ(ret2[1], 1);
    EXPECT_EQ(ret2[2], 3);

    // Test case 3: Identical arrays
    auto A3 = vector<int>{1, 2, 3, 4, 5};
    auto B3 = vector<int>{1, 2, 3, 4, 5};
    auto ret3 = s.findThePrefixCommonArray(A3, B3);
    EXPECT_EQ(ret3.size(), 5);
    EXPECT_EQ(ret3[0], 1);
    EXPECT_EQ(ret3[1], 2);
    EXPECT_EQ(ret3[2], 3);
    EXPECT_EQ(ret3[3], 4);
    EXPECT_EQ(ret3[4], 5);

    // Test case 4: Completely reversed order
    auto A4 = vector<int>{1, 2, 3, 4};
    auto B4 = vector<int>{4, 3, 2, 1};
    auto ret4 = s.findThePrefixCommonArray(A4, B4);
    EXPECT_EQ(ret4.size(), 4);
    EXPECT_EQ(ret4[0], 0);
    EXPECT_EQ(ret4[1], 0);
    EXPECT_EQ(ret4[2], 2);
    EXPECT_EQ(ret4[3], 4);

    // Test case 5: Length 1
    auto A5 = vector<int>{1};
    auto B5 = vector<int>{1};
    auto ret5 = s.findThePrefixCommonArray(A5, B5);
    EXPECT_EQ(ret5.size(), 1);
    EXPECT_EQ(ret5[0], 1);
}
```
{% endraw %}

## Summary

The key to this problem is understanding the definition of a "prefix common array":

1. **Prefix Concept**: Common elements between `A[0..i]` and `B[0..i]`.
2. **Counting Approach**: Use two counting arrays to record the occurrences of each element in `A` and `B`.
3. **Common Check**: An element `j` has appeared in both prefixes at least once when `min(cnt1[j], cnt2[j]) >= 1`.

This problem also demonstrates how exploiting the permutation property—where each element appears only once per array—allows us to optimize the time complexity down to O(n).
