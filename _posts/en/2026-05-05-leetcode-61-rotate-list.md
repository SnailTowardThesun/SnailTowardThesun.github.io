---
lang: en
author: SnailTowardThesun
title: "LeetCode No.61: Rotate List"
categories: LeetCode
tags: [Medium, Linked List, Two Pointers]
---

> List rotation is commonly used in round-robin scheduling and circular queues to allocate resources cyclically.

## Problem

LeetCode 61. Rotate List

Difficulty: **Medium**

Given the `head` of a linked list, rotate the list to the right by `k` places, where `k` is non-negative.

### Examples

```text
Example 1:
Input: head = [1,2,3,4,5], k = 2
Output: [4,5,1,2,3]
Explanation:
rotate 1 steps to the right: [5,1,2,3,4]
rotate 2 steps to the right: [4,5,1,2,3]

Example 2:
Input: head = [0,1,2], k = 4
Output: [2,0,1]
Explanation:
rotate 1 steps to the right: [2,0,1]
rotate 2 steps to the right: [1,2,0]
rotate 3 steps to the right: [0,1,2]
rotate 4 steps to the right: [2,0,1]
```

Linked list rotation is frequently used in round-robin scheduling, circular queues, and similar scenarios to enable cyclic resource allocation.

## Approach

This problem can be solved cleanly and intuitively using an auxiliary array.

### Core Idea

1. Store the values of the linked list nodes into an array.
2. Calculate the effective number of rotations: `k % length` (to avoid redundant full cycles).
3. Split the array at index `length - effective_steps` and concatenate the two halves in reverse order.
4. Construct a new linked list from the rearranged array.

### Algorithm Walkthrough

Taking `head = [1,2,3,4,5]`, `k = 2` from Example 1:

```text
Step 1: Store list values into an array
container = [1,2,3,4,5]

Step 2: Calculate effective rotation steps
Array length = 5
Effective steps = 2 % 5 = 2
Split index = 5 - 2 = 3

Step 3: Reassemble the array
First half = [1,2,3]
Second half = [4,5]
New array = Second half + First half = [4,5,1,2,3]

Step 4: Build a new linked list from the new array
Result = 4 -> 5 -> 1 -> 2 -> 3
```

This yields the rotated linked list!

### Why Does This Work?

- When `k` is greater than the list length, rotating `k` times is equivalent to rotating `k % length` times.
- Rotating right by `k` places is equivalent to moving the last `k` nodes to the front of the list.
- Using an auxiliary array makes splitting and reassembling straightforward.

## Implementation

{% raw %}
```cpp
struct ListNode {
    int val;
    ListNode *next;

    ListNode() : val(0), next(nullptr) {
    }

    ListNode(int x) : val(x), next(nullptr) {
    }

    ListNode(int x, ListNode *next) : val(x), next(next) {
    }
};

class Solution {
public:
    ListNode *rotateRight(ListNode *head, int k) {
        if (head == nullptr) {
            return head;
        }
        vector<int> container;
        for (auto it = head; it != nullptr; it = it->next) {
            container.push_back(it->val);
        }

        auto steps = container.size() - k % container.size();

        vector<int> ret_container;
        ret_container.reserve(container.size());
        ret_container.insert(ret_container.begin(), container.begin() + steps, container.end());
        ret_container.insert(ret_container.end(), container.begin(), container.begin() + steps);

        ListNode *ret = new ListNode();
        ListNode *pos = ret;
        for (auto i: ret_container) {
            pos->next = new ListNode(i);
            pos = pos->next;
        }

        return ret->next;
    }
};
```
{% endraw %}

### Code Walkthrough

1. **Handle edge case**: If the linked list is empty, return immediately.
2. **Collect node values**: Traverse the list and push every node's value into a `vector`.
3. **Compute split position**: `steps = container.size() - k % container.size()`.
4. **Reassemble array**: Split the array at `steps`, placing the second half before the first half.
5. **Build new list**: Create a new linked list from the reordered array and return it.

### Complexity Analysis

- **Time Complexity**: O(n), traversing the list twice (once to collect values and once to build the new list).
- **Space Complexity**: O(n), requiring an auxiliary array to store node values.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 61) {
    // head = [1,2,3,4,5], k = 2
    ListNode head = ListNode(1);
    head.next = new ListNode(2);
    head.next->next = new ListNode(3);
    head.next->next->next = new ListNode(4);
    head.next->next->next->next = new ListNode(5);

    Solution s;
    auto ret = s.rotateRight(&head, 2);
    EXPECT_EQ(4, ret->val);
}
```
{% endraw %}

## Summary

The auxiliary array approach is simple, intuitive, and easy to read and implement. Although it uses O(n) extra space, the logic is very clear. For linked list rotation, there is also a more space-efficient in-place method using O(1) extra space, which readers can explore further.
