---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2095: Delete the Middle Node of a Linked List"
categories: LeetCode
tags: [Linked List, Two Pointers]
---

> The fast-and-slow pointer technique is a classic pattern for linked lists, commonly used to find the middle node or detect cycles in a single pass.

## Problem

**LeetCode 2095. Delete the Middle Node of a Linked List**

You are given the `head` of a linked list. Delete the **middle node**, and return the `head` of the modified linked list.

The middle node of a linked list of size `n` is defined as the middle node if `n` is odd, or the second of the two middle nodes if `n` is even.

### Examples

**Example 1:**
```
Input: head = [1,3,4,7,1,2,6]
Output: [1,3,4,1,2,6]
Explanation: The list has 7 nodes, and the middle node is the 4th node with value 7. After deleting it, the list becomes [1,3,4,1,2,6].
```

**Example 2:**
```
Input: head = [1,2,3,4]
Output: [1,2,4]
Explanation: The list has 4 nodes, and the middle node is the 3rd node with value 3. After deleting it, the list becomes [1,2,4].
```

**Example 3:**
```
Input: head = [1]
Output: []
Explanation: The list has only 1 node, so deleting the middle node leaves an empty list.
```

## Approach

This problem asks us to delete the middle node of a linked list. The key is locating the middle node efficiently.

**Algorithm Steps:**
1. Use fast and slow pointers to find the middle node
2. Move the fast pointer two steps at a time and the slow pointer one step at a time
3. When the fast pointer reaches the end, the slow pointer points to the middle node
4. Maintain a `pre` pointer to track the node right before `slow`
5. Remove the middle node by updating `pre->next`

**Core Principle:**
- Because the fast pointer moves twice as fast as the slow pointer, `slow` lands right at the middle when `fast` reaches the end
- Tracking the predecessor node allows us to unlink the middle node in $O(1)$ time

## Implementation

{% raw %}
```cpp
#include <vector>
using namespace std;

struct ListNode {
    int val;
    ListNode *next;
    ListNode() : val(0), next(nullptr) {}
    ListNode(int x) : val(x), next(nullptr) {}
    ListNode(int x, ListNode *next) : val(x), next(next) {}
};

class Solution {
public:
    ListNode *deleteMiddle(ListNode *head) {
        if (head->next == nullptr) {
            return nullptr;
        }
        ListNode *pre = head;
        ListNode *slow = head;
        ListNode *fast = head;
        while (fast != nullptr && fast->next != nullptr) {
            pre = slow;
            slow = slow->next;
            fast = fast->next->next;
        }

        pre->next = slow->next;

        return head;
    }
};
```
{% endraw %}

## Complexity Analysis

- **Time Complexity**: $O(n)$, where $n$ is the number of nodes in the linked list. The fast and slow pointers traverse the list in a single pass.
- **Space Complexity**: $O(1)$, using only a fixed number of pointer variables.

## Test Cases

```cpp
TEST(Daily, 2095) {
    Solution s;

    ListNode *head1 = new ListNode(1);
    head1->next = new ListNode(3);
    head1->next->next = new ListNode(4);
    head1->next->next->next = new ListNode(7);
    head1->next->next->next->next = new ListNode(1);
    head1->next->next->next->next->next = new ListNode(2);
    head1->next->next->next->next->next->next = new ListNode(6);
    auto result1 = s.deleteMiddle(head1);
    EXPECT_EQ(result1->next->next->val, 4);

    ListNode *head2 = new ListNode(1);
    head2->next = new ListNode(2);
    head2->next->next = new ListNode(3);
    head2->next->next->next = new ListNode(4);
    auto result2 = s.deleteMiddle(head2);
    EXPECT_EQ(result2->next->next->val, 4);

    ListNode *head3 = new ListNode(1);
    auto result3 = s.deleteMiddle(head3);
    EXPECT_EQ(result3, nullptr);
}
```

## Summary

This is a textbook application of the fast-and-slow pointer pattern. The key points are:
1. Advance `fast` at twice the speed of `slow` starting from the head
2. Keep an extra `pre` pointer to record the predecessor of the node to delete
3. Handle the single-node edge case by returning `nullptr`

The fast-and-slow pointer technique is broadly useful across linked list problems, including cycle detection, finding the midpoint, and locating the $k$-th node from the end.
