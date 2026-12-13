---
lang: en
author: SnailTowardThesun
title: "LeetCode No.105: Construct Binary Tree from Preorder and Inorder Traversal"
categories: LeetCode
tags: [Medium, Binary Tree, Divide and Conquer]
---

> Reconstructing a binary tree from preorder and inorder traversals is a classic serialization problem and a staple of technical interviews—well worth mastering by hand.

## Problem

LeetCode 105. Construct Binary Tree from Preorder and Inorder Traversal

Difficulty: **Medium**

Given two integer arrays `preorder` and `inorder` where `preorder` is the **preorder** traversal of a binary tree and `inorder` is the **inorder** traversal of the same tree, construct and return the binary tree.

### Examples

{% raw %}
```
Input: preorder = [3,9,20,15,7], inorder = [9,3,15,20,7]
Output: [3,9,20,null,null,15,7]

Input: preorder = [-1], inorder = [-1]
Output: [-1]
```
{% endraw %}

## Approach

### Recursive Divide and Conquer

Each traversal provides half of the structural information:

- **Preorder traversal**: `[root, left subtree preorder, right subtree preorder]` — the first element is the root;
- **Inorder traversal**: `[left subtree inorder, root, right subtree inorder]` — the root's position gives the size of the left subtree.

Recursive steps:

1. The first element of `preorder` is the root value.
2. Locate the root value in `inorder`: everything to its left forms the left subtree (say `left_size` nodes), and everything to its right forms the right subtree.
3. Right after the root in `preorder`, the next `left_size` elements are the left subtree's preorder, and the rest belong to the right subtree's preorder.
4. Split `inorder` around the root into left and right slices.
5. Recursively build the left and right subtrees and attach them to the root.

Take `preorder = [3,9,20,15,7]` and `inorder = [9,3,15,20,7]` as an example: the root is 3; in `inorder`, the left slice is `[9]` (`left_size = 1`) and the right slice is `[15,20,7]`; dropping the root from `preorder` leaves `[9,20,15,7]`, where the first element `[9]` goes to the left subtree and `[20,15,7]` goes to the right subtree. Recursion finishes the construction.

### Complexity Analysis

- **Time Complexity**: O(n²), due to linearly searching for the root and copying arrays at each recursion level.
- **Space Complexity**: O(n²), from the O(h) recursion stack plus the sliced arrays created at each level.

> Follow-up: Precomputing a hash map of "value -> inorder index" and passing index ranges instead of copying slices reduces complexity to O(n).

## Implementation

```cpp
class Solution {
   public:
    TreeNode *buildTree(vector<int> &preorder, vector<int> &inorder) {
        if (preorder.empty()) {
            return nullptr;
        }

        TreeNode *root = new TreeNode(preorder[0]);
        if (preorder.size() == 1) {
            return root;
        }

        // Locate the root in inorder to find the left subtree boundary
        int inorder_left_end = 0;
        for (int i = 0; i < inorder.size(); i++) {
            if (inorder[i] == preorder[0]) {
                inorder_left_end = i - 1;
                break;
            }
        }
        vector<int> inorder_left_nodes;
        for (int i = 0; i <= inorder_left_end; i++) {
            inorder_left_nodes.emplace_back(inorder[i]);
        }

        vector<int> preorder_left_nodes;
        for (auto i = 1; i < 1 + inorder_left_nodes.size(); i++) {
            preorder_left_nodes.emplace_back(preorder[i]);
        }

        // Elements right of the root in inorder and after the left slice in preorder form the right subtree
        int inorder_right_start = inorder_left_end + 2;
        vector<int> inorder_right_nodes;
        for (int i = inorder_right_start; i < inorder.size(); i++) {
            inorder_right_nodes.emplace_back(inorder[i]);
        }

        vector<int> preorder_right_nodes;
        for (int i = 1 + preorder_left_nodes.size(); i < preorder.size(); i++) {
            preorder_right_nodes.emplace_back(preorder[i]);
        }

        root->left = buildTree(preorder_left_nodes, inorder_left_nodes);
        root->right = buildTree(preorder_right_nodes, inorder_right_nodes);

        return root;
    }
};
```

### Code Walkthrough

- **Root from `preorder[0]`**: In preorder, the root comes first—the mirror image of Problem 106 (where the root is at the end of postorder).
- **`inorder_left_end = i - 1`**: Once the root is found at index `i`, the left segment spans `[0, i - 1]` and the right segment starts at `i + 1` (written as `inorder_left_end + 2` in the code).
- **Splitting `preorder` by length**: The left subtree's preorder consists of the `left_size` elements immediately following the root, and the right subtree's preorder starts at `1 + left_size`.

## Test Cases

```cpp
TEST(Top150, 105) {
    Solution s;

    TreeNode *root = new TreeNode(3);
    root->left = new TreeNode(9);
    root->right = new TreeNode(20);
    root->right->left = new TreeNode(15);
    root->right->right = new TreeNode(7);

    vector<int> preorder{3, 9, 20, 15, 7};
    vector<int> inorder{9, 3, 15, 20, 7};
    auto ret = s.buildTree(preorder, inorder);
    EXPECT_EQ(ret->val, 3);
    EXPECT_EQ(ret->left->val, 9);
    EXPECT_EQ(ret->right->val, 20);
    EXPECT_EQ(ret->right->left->val, 15);
    EXPECT_EQ(ret->right->right->val, 7);
}
```

## Summary

1. The first element of preorder identifies the root; find it in inorder to split left and right subtrees.
2. The preorder left segment takes the `left_size` elements after the root, and the right segment follows immediately.
3. This O(n²) slice implementation is simple; hash map + index ranges is the standard O(n) optimization.

## Supplement: Top 150 C++ Implementation

Below is the implementation from the Top 150 source code, synced with `cplusplus/questions/105.cpp`.

{% raw %}
```cpp
#include "leetcode_common.h"

using namespace std;

class Solution {
public:
    TreeNode *buildTree(vector<int> &preorder, vector<int> &inorder) {
        if (preorder.empty()) {
            return nullptr;
        }

        TreeNode *root = new TreeNode(preorder[0]);
        if (preorder.size() == 1) {
            return root;
        }

        // get left points
        int inorder_left_end = 0;
        for (int i = 0; i < inorder.size(); i++) {
            if (inorder[i] == preorder[0]) {
                inorder_left_end = i - 1;
                break;
            }
        }
        vector<int> inorder_left_nodes;
        for (int i = 0; i <= inorder_left_end; i++) {
            inorder_left_nodes.emplace_back(inorder[i]);
        }

        vector<int> preorder_left_nodes;
        for (auto i = 1; i < 1+inorder_left_nodes.size(); i++) {
            preorder_left_nodes.emplace_back(preorder[i]);
        }

        // get right points
        int inorder_right_start = inorder_left_end + 2;
        vector<int> inorder_right_nodes;
        for (int i = inorder_right_start; i < inorder.size(); i++) {
            inorder_right_nodes.emplace_back(inorder[i]);
        }

        vector<int> preorder_right_nodes;
        for (int i = 1 + preorder_left_nodes.size(); i < preorder.size(); i++) {
            preorder_right_nodes.emplace_back(preorder[i]);
        }

        root->left = buildTree(preorder_left_nodes, inorder_left_nodes);
        root->right = buildTree(preorder_right_nodes, inorder_right_nodes);

        return root;
    }
};

TEST(Top150, 105) {
    Solution s;

    TreeNode *root = new TreeNode(3);
    root->left = new TreeNode(9);
    root->right = new TreeNode(20);
    root->right->left = new TreeNode(15);
    root->right->right = new TreeNode(7);

    vector<int> preorder{3, 9, 20, 15, 7};
    vector<int> inorder{9, 3, 15, 20, 7};
    auto ret = s.buildTree(preorder, inorder);
    EXPECT_EQ(ret->val, 3);
    EXPECT_EQ(ret->left->val, 9);
    EXPECT_EQ(ret->right->val, 20);
    EXPECT_EQ(ret->right->left->val, 15);
    EXPECT_EQ(ret->right->right->val, 7);
}
```
{% endraw %}

### Additional Notes

- This implementation matches the Top 150 source code; if it differs slightly from the earlier snippet above, treat this version as canonical.
- Key inline comments from the source are preserved to clarify variable roles and boundary handling.
