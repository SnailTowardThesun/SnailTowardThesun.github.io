---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2265: Count Nodes Equal to Average of Subtree"
categories: LeetCode
tags: [Medium, Binary Tree, DFS]
---

> Summing and counting over subtrees is a classic tree aggregation pattern—much like rolling up headcount and total payroll across an org chart—where post-order traversal excels at bottom-up statistics.

## Problem

LeetCode 2265. Count Nodes Equal to Average of Subtree

Difficulty: **Medium**

Given the `root` of a binary tree, return the number of nodes where the value of the node is equal to the **average** of the values in its **subtree**.

- The **average** of `n` elements is the **sum** of the `n` elements divided by `n` and **rounded down** to the nearest integer.
- A **subtree** of `root` is a tree consisting of `root` and all of its descendants.

### Examples

```
Example 1:
Input: root = [4,8,5,0,1,null,6]
Output: 5
Explanation:
- Node with value 4: subtree average is (4+8+5+0+1+6)/6 = 24/6 = 4 (equal)
- Node with value 8: subtree average is (8+0+1)/3 = 9/3 = 3 (not equal)
- Node with value 5: subtree average is (5+6)/2 = 11/2 = 5 (equal)
- Nodes with values 0, 1, 6: subtree average equals the node's own value (all equal)
A total of 5 nodes satisfy the condition.

Example 2:
Input: root = [1]
Output: 1
Explanation: A leaf's subtree contains only itself, so its average always equals its own value.
```

## Approach

### Core Idea: Compute Subtree Sum and Count Per Node

For each node, we need to answer two questions:

1. What is the sum `sum` of all node values in the subtree rooted at it?
2. How many nodes `count` are in that subtree?

If `sum / count == node->val` (C++ integer division truncates toward zero, which equals flooring for non-negative values), we increment the answer.

We split the implementation into two recursive helpers:

- `dfs(node, sum, count)`: traverses a subtree with DFS and accumulates the value sum and node count via **reference parameters**. Null nodes return immediately without contributing.
- `helper(root, ans)`: traverses every node in the tree in pre-order—calling `dfs` to check `sum / count == root->val`, then recursing into the left and right children.

### Hand-Tracing Example 1

Checking every node in `[4,8,5,0,1,null,6]`:

| Node | Subtree Sum | Node Count | Average (Floored) | Equals Node Value? |
|------|-------------|------------|-------------------|--------------------|
| 0 | 0 | 1 | 0 | ✓ |
| 1 | 1 | 1 | 1 | ✓ |
| 8 | 9 | 3 | 3 | ✗ |
| 6 | 6 | 1 | 6 | ✓ |
| 5 | 11 | 2 | 5 | ✓ |
| 4 | 24 | 6 | 4 | ✓ |

Only the node with value 8 fails (`9 / 3 = 3`), giving an answer of 5.

> Common pitfall: the subtree aggregation recursion must descend into both left and right children. If you only accumulate the current node and return, every node will appear to have `sum = node->val` and `count = 1`, falsely passing the check and outputting 6 on Example 1.

### Complexity Analysis

- **Time Complexity**: O(n²). There are `n` nodes, and each node traverses its entire subtree from scratch; on a skewed chain, total work is `n + (n-1) + ... + 1`.
- **Space Complexity**: O(n), due to the recursion stack depth in the worst case (a single chain).
- **Further Optimization**: Switching to a single post-order traversal where each node returns `{subtree sum, node count}` to its parent solves the problem in O(n) time.

## Implementation

{% raw %}
```cpp
class Solution {
   public:
    // Traverse a subtree and accumulate the total node sum and node count
    void dfs(TreeNode* node, int& sum, int& count) {
        if (node == nullptr) {
            return;
        }
        sum += node->val;
        count++;
        dfs(node->left, sum, count);
        dfs(node->right, sum, count);
    }

    // Visit each node, check if its value equals its subtree average, and increment ans if so
    void helper(TreeNode* root, int& ans) {
        if (root == nullptr) {
            return;
        }

        // Compute the sum and node count of the subtree rooted at root
        int sum = 0;
        int count = 0;
        dfs(root, sum, count);
        // Integer division rounds down automatically for non-negative values, matching the problem
        if (count > 0 && sum / count == root->val) {
            ans++;
        }
        helper(root->left, ans);
        helper(root->right, ans);
    }

    int averageOfSubtree(TreeNode* root) {
        int ans = 0;
        helper(root, ans);
        return ans;
    }
};
```
{% endraw %}

### Code Walkthrough

- `dfs` passes `int&` references to return both the subtree sum and node count to the caller without defining a custom struct.
- `count > 0` acts as a defensive guard against dividing by zero on an empty tree.
- Comparing the average relies directly on C++ integer division truncating toward zero instead of calling `floor`; since node values here are non-negative, truncation toward zero is identical to flooring.

## Test Cases

{% raw %}
```cpp
TEST(Daily, 2265) {
    Solution s;
    // create [4,8,5,0,1,null,6]
    TreeNode* root = new TreeNode(4);
    root->left = new TreeNode(8);
    root->right = new TreeNode(5);
    root->left->left = new TreeNode(0);
    root->left->right = new TreeNode(1);
    root->right->right = new TreeNode(6);
    EXPECT_EQ(s.averageOfSubtree(root), 5);
}
```
{% endraw %}

## Summary

The core idea of this Medium problem is straightforward: compute `sum / count` for each node's subtree and compare it against the node's value. The main bug to watch for is forgetting to recurse into both children during subtree aggregation—otherwise every node appears to equal its own subtree average, turning Example 1's output from 5 into 6. The straightforward solution recomputes each subtree in O(n²) time; once you recognize that subtree data can be aggregated bottom-up in one pass, a single post-order traversal returning `{sum, count}` optimizes it to O(n)—the quintessential starter pattern for tree DP.
