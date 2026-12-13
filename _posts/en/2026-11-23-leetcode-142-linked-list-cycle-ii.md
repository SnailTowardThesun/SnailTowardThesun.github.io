---
lang: en
author: SnailTowardThesun
title: "LeetCode No.142: Linked List Cycle II"
categories: LeetCode
tags: [Medium, Linked List, Two Pointers, HOT 100]
---

> Floyd's Tortoise and Hare algorithm doesn't just detect a cycle — it also locates its entry node. At the first meeting point, the fast pointer has traveled exactly the same extra distance as the slow pointer's total steps, which must be an integer multiple of the cycle length.

## Problem

Given the head of a singly linked list `head`, return the node where the cycle begins. If following `next` reaches the end of the list, return `None`. Do not modify the linked list. Constraints: `0 <= length <= 10^4`, `-10^5 <= Node.val <= 10^5`. [LeetCode 142. Linked List Cycle II (Medium)](https://leetcode.com/problems/linked-list-cycle-ii/description/)

### Examples

`pos` is used internally by the judge to denote the index that the tail's `next` pointer connects to (`-1` means no cycle). Only `head` is passed to your function.

| Node Values | `pos` | Result |
| --- | --- | --- |
| `[3, 2, 0, -4]` | `1` | Node at index 1 (value `2`) |
| `[1, 2]` | `0` | Head node |
| `[1]` | `-1` | `None` |

## Approach

First locate a meeting point inside the cycle using [Problem 141's fast-and-slow pointers approach]({% post_url en/2026-11-22-leetcode-141-linked-list-cycle %}). Both pointers start at `head`; `slow` advances one step per iteration while `fast` advances two. If a cycle exists, once both enter it their relative gap shrinks by 1 step per iteration, so they meet within at most one full lap. Otherwise, `fast` reaches the end of the list.

Next, reset one pointer to `head` while keeping the other at the meeting point, and advance **both** one step at a time. **The first node where they meet is the cycle entry.**

In the first example, the tail links back to index `1`, forming the cycle `1 → 2 → 3 → 1`. After 3 rounds of phase 1, `slow` has moved 3 steps and `fast` 6 steps, meeting at index `3`. In phase 2, advancing 1 step from index `0` and index `3` brings both pointers to index `1`, which we return.

### Why the Second Meeting Happens at the Entry

Let `a` be the distance from `head` to the cycle entry, `L` be the cycle length, and `b` be the distance along the cycle from the entry to the first meeting point. When `slow` has taken `s` steps, `fast` has taken `2s` steps. Since they started together and met at the same node inside the cycle, the extra `s` steps traveled by `fast` must be a multiple of `L`.

Because `slow` walked the prefix and then `b` steps into the cycle, `s ≡ a + b (mod L)`. Therefore, advancing `a` more steps from the meeting point reaches offset `b + a ≡ 0 (mod L)` — the exact cycle entry. Meanwhile, the pointer starting at `head` finishes its `a`-step prefix at the exact same moment, and could not have met earlier because it was still outside the cycle. If `head` itself is the entry (`a = 0`), they already coincide at the start of phase 2.

### Complexity Analysis

Let `n` be the number of reachable distinct nodes. Finding the meeting point takes `O(n)` time, and finding the entry walks at most the prefix again. Total time is `O(n)` with `O(1)` extra space.

## Implementation

```python
from leetcode_common import ListNode


class Solution:
    def detectCycle(self, head: ListNode | None) -> ListNode | None:
        slow = fast = head
        while fast is not None and fast.next is not None:
            # While fast can advance two steps, slow must still be on the list.
            assert slow is not None
            slow = slow.next
            fast = fast.next.next
            if slow is fast:
                while head is not slow:
                    # A cycle is confirmed, so neither pointer can reach None.
                    assert head is not None and slow is not None
                    head = head.next
                    slow = slow.next
                return head
        return None
```

### Code Walkthrough

The loop guard `fast is not None and fast.next is not None` guarantees `fast.next.next` is safe. For a single node without a cycle, `fast.next` is `None` immediately and the function returns `None`. For a single-node self-loop, both pointers return to `head` after one iteration and return it directly.

The two `assert` statements document pointer invariants and allow static type checkers to narrow optional `ListNode | None` types safely: while `fast` can take two steps, `slow` cannot be `None`; once a cycle is detected, neither `head` nor `slow` can ever hit `None`.

Both phases compare node identity with `is`, so duplicate node values are handled accurately. Reassigning the local parameter `head` only moves the local pointer without altering any node's `next` link.

## Test Cases

Constructing a prefixed cycle where all three nodes share the same value verifies both object identity and exact entry detection.

```python
first, entry, tail = ListNode(7), ListNode(7), ListNode(7)
first.next = entry
entry.next = tail
tail.next = entry

solution = Solution()
assert solution.detectCycle(first) is entry
assert tail.next is entry
assert solution.detectCycle(ListNode(7)) is None
```

## Summary

Use fast and slow pointers to find a meeting node inside the cycle, then walk from `head` and the meeting node at the same pace to pinpoint the cycle entry in `O(n)` time and `O(1)` space.
