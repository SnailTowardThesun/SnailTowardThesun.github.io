---
lang: en
author: SnailTowardThesun
title: "LeetCode No.25: Reverse Nodes in k-Group"
categories: LeetCode
tags: [Hard, Linked List, Simulation]
---

> Reversing linked list nodes in groups of k is a classic interview staple at top tech companies, testing both pointer manipulation and edge-case discipline.

## Problem

LeetCode 25. Reverse Nodes in k-Group

Difficulty: **Hard**

Given the `head` of a linked list, reverse the nodes of the list `k` at a time, and return the modified list.

- `k` is a positive integer and is less than or equal to the length of the linked list;
- If the number of nodes is not a multiple of `k`, then left-out nodes, in the end, should remain as it is;
- Follow-up: Can you solve the problem in O(1) extra memory space?

### Examples

```
Input: head = [1,2,3,4,5], k = 2
Output: [2,1,4,3,5]

Input: head = [1,2,3,4,5], k = 3
Output: [3,2,1,4,5]
```

## Approach

### Array Flattening + Group Reversal

Instead of juggling intricate pointer rewiring directly on the linked list, shift perspective: **collect all node pointers into an array first**. Group reversal on an array simply becomes calling `reverse` on index ranges.

1. **Collect nodes**: Traverse the list once and store every node pointer in `nodes`;
2. **Reverse in groups**: Starting from index 0, reverse every chunk of `k` elements. Only reverse complete groups using the guard `i + k <= n`, so any trailing remainder shorter than `k` naturally stays in its original order;
3. **Relink**: Set `nodes[i]->next = nodes[i+1]` sequentially, and set the last node's `next` to `nullptr`;
4. **Return new head**: `nodes[0]` is the head of the modified list.

For `[1,2,3,4,5], k = 3`: collecting yields `[1,2,3,4,5]`; indices 0–2 form a complete group and reverse to `[3,2,1,4,5]`; indices 3–4 have fewer than 3 elements and stay untouched; relinking produces `3->2->1->4->5`.

### Complexity Analysis

- **Time Complexity**: O(n), one pass each for collecting, reversing, and relinking.
- **Space Complexity**: O(n), for storing the array of node pointers (an in-place follow-up achieves O(1)).

## Implementation

```cpp
class Solution {
   public:
    ListNode* reverseKGroup(ListNode* head, int k) {
        vector<ListNode*> nodes;
        ListNode* cur = head;
        while (cur) {
            nodes.emplace_back(cur);
            cur = cur->next;
        }

        int n = nodes.size();
        if (n == 0) {
            return nullptr;
        }
        // Only reverse complete groups; leave trailing nodes (< k) in original order
        for (int i = 0; i + k <= n; i += k) {
            reverse(nodes.begin() + i, nodes.begin() + i + k);
        }

        for (int i = 0; i + 1 < n; i++) {
            nodes[i]->next = nodes[i + 1];
        }
        nodes[n - 1]->next = nullptr;

        return nodes[0];
    }
};
```

### Code Walkthrough

- **`i + k <= n` is the key guard**: It ensures every reversed range stays in bounds and automatically skips any incomplete trailing group without risking out-of-bounds access.
- **Empty list guard**: Returning `nullptr` when `n == 0` prevents out-of-bounds indexing at `nodes[n - 1]`.
- **Clean relinking**: Once the array reflects the target order, chaining `next` pointers sequentially is far less error-prone than in-place pointer stitching.

## Test Cases

```cpp
TEST(Daily, 25) {
    Solution s;

    // k=3, length 5: reverse first 3, keep last 2 untouched -> 3->2->1->4->5
    auto ret = s.reverseKGroup(make_list({1, 2, 3, 4, 5}), 3);
    for (int v : {3, 2, 1, 4, 5}) {
        ASSERT_NE(ret, nullptr);
        EXPECT_EQ(ret->val, v);
        ret = ret->next;
    }
    EXPECT_EQ(ret, nullptr);

    // k=1: equivalent to no reversal
    ret = s.reverseKGroup(make_list({1, 2, 3}), 1);
    for (int v : {1, 2, 3}) {
        ASSERT_NE(ret, nullptr);
        EXPECT_EQ(ret->val, v);
        ret = ret->next;
    }
    EXPECT_EQ(ret, nullptr);

    // Length is an exact multiple of k: reverse all groups
    ret = s.reverseKGroup(make_list({1, 2, 3, 4}), 2);
    for (int v : {2, 1, 4, 3}) {
        ASSERT_NE(ret, nullptr);
        EXPECT_EQ(ret->val, v);
        ret = ret->next;
    }
    EXPECT_EQ(ret, nullptr);

    // Edge case: empty list
    EXPECT_EQ(s.reverseKGroup(nullptr, 3), nullptr);
}
```

## Summary

1. Flattening a linked list into an array is a handy dimension-reduction technique that turns group reversal into a one-line `reverse` call;
2. `i + k <= n` guarantees only full groups are reversed while leaving trailing remainders intact;
3. O(n) time and O(n) space; for the follow-up, an in-place pointer-stitching version achieves O(1) space.
