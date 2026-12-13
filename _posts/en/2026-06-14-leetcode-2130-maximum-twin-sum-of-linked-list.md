---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2130: Maximum Twin Sum of a Linked List"
categories: LeetCode
tags: [Medium, Linked List, Two Pointers]
---

> Twin-sum linked lists mirror palindrome checking on strings—both exploit sequence symmetry, except the linked list version achieves its "mirror flip" through pointer reversal rather than array indexing.

## Problem

**LeetCode 2130. Maximum Twin Sum of a Linked List**

Difficulty: **Medium**

In a linked list of size `n`, where `n` is **even**, the `i`-th node (0-indexed) of the linked list is known as the **twin** of the `(n - 1 - i)`-th node, if `0 <= i <= (n / 2) - 1`.

For example, if a linked list has 4 nodes, node `0` and node `3` are twins, and node `1` and node `2` are twins.

Return the **maximum twin sum** of the linked list.

### Examples

**Example 1:**
```
Input: head = [5,4,2,1]
Output: 6
Explanation:
Nodes 0 and 3 are twins with sum 5 + 1 = 6; nodes 1 and 2 are twins with sum 4 + 2 = 6. The maximum twin sum is 6.
```

**Example 2:**
```
Input: head = [4,2,2,3]
Output: 7
Explanation: The maximum twin sum is 4 + 3 = 7.
```

**Example 3:**
```
Input: head = [1,100000]
Output: 100001
Explanation: There is only one pair of twins, with sum 1 + 100000 = 100001.
```

## Approach

The main challenge is that **linked lists do not support random access**, so we cannot directly pair twin nodes by index as we would in an array. The optimal solution combines **fast-and-slow pointers** with **in-place list reversal**:

### Core Idea

1. **Find the midpoint with fast and slow pointers**: Moving `fast` two steps and `slow` one step at a time puts `slow` at the start of the second half when `fast` reaches the end
2. **Reverse the second half**: Reverse the nodes from `slow` onward in place using $O(1)$ extra space
3. **Traverse both halves together**: Walk simultaneously from `head` and the reversed second half to compute each twin pair's sum
4. **Track the maximum**: Maintain and return the largest twin sum seen

### Step-by-Step Walkthrough

Using `head = [5,4,2,1]` (length 4) as an example:

```
Initial state: 5 → 4 → 2 → 1 → NULL
               ↑           ↑
             slow         fast (start)

Step 1:      slow=4,     fast=2 (fast moves two steps to node 2)
Step 2:      slow=2,     fast=NULL (fast reaches the end, stop)

Reverse the second half (starting from slow):
Original:    2 → 1 → NULL
Reversed:    1 → 2 → NULL
             ↑     ↑
           prev   null

Traverse both halves together to compute twin sums:
head(5) + prev(1) = 6
next(4) + next-of-prev(2) = 6
Maximum twin sum = max(6, 6) = 6
```

## Implementation

{% raw %}
```cpp
class Solution {
public:
    int pairSum(ListNode *head) {
        // Step 1: Find the middle using slow/fast pointers
        ListNode* slow = head;
        ListNode* fast = head;
        while (fast != NULL && fast->next != NULL) {
            slow = slow->next;
            fast = fast->next->next;
         }

         // Step 2: Reverse the second half in-place
        ListNode* prev = NULL;
        ListNode* curr = slow;
        while (curr != NULL) {
            ListNode* nextNode = curr->next;
            curr->next = prev;
            prev = curr;
            curr = nextNode;
         }

         // Step 3: Traverse both halves to find max twin sum
        int maxSum = 0;
        ListNode* left = head;
        ListNode* right = prev;
        while (right != NULL) {
            maxSum = max(maxSum, left->val + right->val);
            left = left->next;
            right = right->next;
         }

        return maxSum;
     }
};
```
{% endraw %}

## Complexity Analysis

- **Time Complexity**: $O(n)$, where $n$ is the number of nodes in the linked list. Finding the midpoint takes $O(n/2)$, reversing the second half takes $O(n/2)$, and comparing both halves takes $O(n/2)$, totaling $O(n)$.
- **Space Complexity**: $O(1)$, since the second half is reversed in place using only a constant number of pointers.

## Test Cases

```cpp
TEST(Daily, 2130) {
    Solution s;
    
    // Test case 1: [5,4,2,1] => twin sums: 5+1=6, 4+2=6 => max=6
    ListNode* head1 = new ListNode(5);
    head1->next = new ListNode(4);
    head1->next->next = new ListNode(2);
    head1->next->next->next = new ListNode(1);
    EXPECT_EQ(s.pairSum(head1), 6);
    
    // Test case 2: [4,2,2,3] => twin sums: 4+3=7, 2+2=4 => max=7
    ListNode* head2 = new ListNode(4);
    head2->next = new ListNode(2);
    head2->next->next = new ListNode(2);
    head2->next->next->next = new ListNode(3);
    EXPECT_EQ(s.pairSum(head2), 7);
    
    // Test case 3: [1,100000] => twin sum: 1+100000=100001
    ListNode* head3 = new ListNode(1);
    head3->next = new ListNode(100000);
    EXPECT_EQ(s.pairSum(head3), 100001);
}
```

## Summary

This is a classic linked list problem testing two core techniques: locating the midpoint with fast and slow pointers and reversing a linked list in place. By converting the problem into a synchronized traversal of the first half and the reversed second half, we reduce space complexity from $O(n)$ to $O(1)$. This exact pattern also appears in problems like Palindrome Linked List (LeetCode 234) and is well worth mastering.
