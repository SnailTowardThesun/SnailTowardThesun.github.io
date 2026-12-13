---
lang: en
author: SnailTowardThesun
title: "LeetCode No.19: Remove Nth Node From End of List"
categories: LeetCode
tags: [Medium, Linked List, Two Pointers]
---

> Advance the fast pointer n+1 steps first, then move both pointers in lockstep—when fast reaches null, slow sits right before the target node. Done in one pass.

## Problem

LeetCode 19. Remove Nth Node From End of List

Difficulty: **Medium**

Given a linked list, remove the `n`-th node from the end of the list and return its head, in a single pass.

### Examples

```
Input: head = [1,2,3,4,5], n = 2
Output: [1,2,3,5]

Input: head = [1], n = 1
Output: []
```

## Approach

### Fast & Slow Pointers + Fixed Gap

1. Initialize both fast pointer `pe` and slow pointer `pr` at `head`.
2. Advance `pe` by `n + 1` steps to keep a gap of `n + 1` between the two pointers.
3. Move both pointers together until `pe` reaches `null`; `pr` now points to the predecessor of the node to remove.
4. Remove the node via `pr->next = pr->next->next`.
5. **Removing the head node**: if `pe` becomes `null` during the initial advance, the head itself is the target, so return `head->next`.

### Complexity Analysis

- **Time Complexity**: O(n), single pass.
- **Space Complexity**: O(1).

## Implementation

```cpp
class Solution {
public:
    ListNode* removeNthFromEnd(ListNode* head, int n) {
        if (head == NULL) return head;
        ListNode* pr = head;
        ListNode* pe = head;
        for (int i = 0; i <= n; i++) {
            if (!pe) return head->next;  // The head node is the one to be removed
            pe = pe->next;
        }
        while (pe != NULL) {
            pe = pe->next;
            pr = pr->next;
        }
        pr->next = pr->next->next;
        return head;
    }
};
```

### Code Walkthrough

- Advancing `n + 1` steps instead of `n` stops `pr` at the predecessor rather than the target node itself, enabling removal.
- A common alternative is adding a dummy sentinel node to unify head-removal handling.

## Test Cases

```cpp
TEST(Daily, 19) {
    Solution s;
    // 1->2->3->4->5, remove the 2nd node from the end
    ListNode* head1 = buildList({1, 2, 3, 4, 5});
    ListNode* result1 = s.removeNthFromEnd(head1, 2);
    EXPECT_EQ(result1->next->next->next->val, 5);

    ListNode* head2 = new ListNode{1, nullptr};
    EXPECT_EQ(s.removeNthFromEnd(head2, 1), nullptr);
}
```

## Summary

1. Maintain an `n + 1` gap between fast and slow pointers to locate the predecessor in one pass;
2. Fast hitting `null` during the initial advance means the head node is to be removed;
3. A dummy sentinel node eliminates the head-node special case.
