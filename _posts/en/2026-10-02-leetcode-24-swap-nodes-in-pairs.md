---
lang: en
author: SnailTowardThesun
title: "LeetCode No.24: Swap Nodes in Pairs"
categories: LeetCode
tags: [Medium, Linked List, Recursion]
---

> Swapping a pair of nodes requires updating three pointers at once, with `pre` linking the previous pair to the current one. Sketching a three-node diagram makes it crystal clear.

## Problem

LeetCode 24. Swap Nodes in Pairs

Difficulty: **Medium**

Given a linked list, swap every two adjacent nodes and return its head. You must swap the actual nodes rather than just modifying their values.

### Examples

```
Input: head = [1,2,3,4]
Output: [2,1,4,3]

Input: head = []     Output: []
Input: head = [1]    Output: [1]
```

## Approach

### Iterative Pointer Manipulation

For the current pair `cur` and `next`:
1. `pre->next = next`: point the predecessor to the new head of the swapped pair.
2. `tmp = next->next`: save the start of the next pair.
3. `next->next = cur`: reverse `next` to point back to `cur`.
4. `cur->next = tmp`: connect `cur` to the next pair.
5. Advance `pre = cur` and `cur = tmp` for the next iteration.

Since the first pair has no predecessor, the new head becomes the second node and must be set before the loop.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(1).

## Implementation

```cpp
struct ListNode {
    int val;
    ListNode* next;
};

ListNode* swapPairs(ListNode* head) {
    ListNode *cur = head, *next = NULL, *tmp = NULL, *pre = NULL;
    if (cur != NULL && cur->next != NULL) head = cur->next;

    while (cur != NULL) {
        if (cur->next == NULL) return head;
        next = cur->next;
        if (pre != NULL) pre->next = next;
        tmp = next->next;
        next->next = cur;
        cur->next = tmp;
        pre = cur;
        cur = cur->next;
    }
    return head;
}
```

### Code Walkthrough

- `cur->next == NULL` means a single trailing node remains (odd length), which cannot be swapped, so return `head` immediately.

## Test Cases

```cpp
TEST(Daily, 24) {
    ListNode* result1 = swapPairs(buildList({1, 2, 3, 4}));
    EXPECT_EQ(result1->val, 2);
    EXPECT_EQ(result1->next->next->val, 4);
    EXPECT_EQ(swapPairs(NULL), nullptr);
}
```

## Summary

1. Each swap updates three pointers, while `pre` stitches consecutive pairs together.
2. The new list head is the original second node and needs special handling upfront.
3. A single leftover node stays untouched.
