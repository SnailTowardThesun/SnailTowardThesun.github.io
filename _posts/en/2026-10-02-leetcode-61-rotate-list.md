---
lang: en
author: SnailTowardThesun
title: "LeetCode No.61: Rotate List"
categories: LeetCode
tags: [Medium, Linked List, Two Pointers]
---

> Rotating a linked list right by k places is equivalent to moving the last k nodes to the front. Take k modulo the length first to discard full-cycle rotations, then find the cut point and relink.

## Problem

LeetCode 61. Rotate List

Difficulty: **Medium**

Given the `head` of a linked list, rotate the list to the right by `k` places, where `k` is non-negative.

### Examples

```
Input: head = [1,2,3,4,5], k = 2
Output: [4,5,1,2,3]

Input: head = [0,1,2], k = 4
Output: [2,0,1]
```

## Approach

### Array Auxiliary / Circular Cut

Source implementation (array-assisted):
1. Traverse the linked list and store all node values in an array.
2. The effective split offset is `n - k % n`, which marks the cut point in the array.
3. Place the second half before the first half, then rebuild the linked list in the new order.

Classic pointer approach: first compute the length `n` and connect the tail node to `head` to form a cycle, then advance `n - k % n` steps to locate the new tail and break the cycle in O(1) space.

### Complexity Analysis

- **Time Complexity**: O(n).
- **Space Complexity**: O(n) (array-assisted version); O(1) for the circular pointer version.

## Implementation

```cpp
class Solution {
public:
    ListNode* rotateRight(ListNode* head, int k) {
        if (head == nullptr) return head;

        vector<int> container;
        for (auto it = head; it != nullptr; it = it->next) {
            container.push_back(it->val);
        }

        auto steps = container.size() - k % container.size();
        vector<int> ret_container;
        ret_container.insert(ret_container.begin(),
                             container.begin() + steps, container.end());
        ret_container.insert(ret_container.end(),
                             container.begin(), container.begin() + steps);

        ListNode dummy(0), *pos = &dummy;
        for (int v : ret_container) {
            pos->next = new ListNode(v);
            pos = pos->next;
        }
        return dummy.next;
    }
};
```

### Code Walkthrough

- `k % n` removes full-cycle rotations, leaving `n - k % n` as the length of the prefix moved to the back.
- Return early on an empty list to avoid division by zero when taking the modulo.

## Test Cases

```cpp
TEST(Daily, 61) {
    Solution s;
    ListNode head(1);
    head.next = new ListNode(2);
    head.next->next = new ListNode(3);
    head.next->next->next = new ListNode(4);
    head.next->next->next->next = new ListNode(5);
    auto ret = s.rotateRight(&head, 2);
    EXPECT_EQ(4, ret->val);
}
```

## Summary

1. Take `k` modulo the list length first, since full rotations leave the list unchanged.
2. Essentially, the last `k` nodes are moved to the front.
3. A circular pointer approach achieves O(1) space.
