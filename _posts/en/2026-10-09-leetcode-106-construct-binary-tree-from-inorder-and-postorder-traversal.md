---
lang: en
author: SnailTowardThesun
title: "LeetCode No.106: Construct Binary Tree from Inorder and Postorder Traversal"
categories: LeetCode
tags: [Medium, Binary Tree, Divide and Conquer]
---

> Reconstructing a tree from traversal sequences is the theoretical foundation of serialization and deserialization—database index recovery relies on this exact kind of reconstruction.

## Problem

LeetCode 106. Construct Binary Tree from Inorder and Postorder Traversal

Difficulty: **Medium**

Given two integer arrays `inorder` and `postorder` where `inorder` is the inorder traversal of a binary tree and `postorder` is the **postorder** traversal of the same tree, construct and return the binary tree.

### Examples

{% raw %}
```
Input: inorder = [9,3,15,20,7], postorder = [9,15,7,20,3]
Output: [3,9,20,null,null,15,7]

Input: inorder = [-1], postorder = [-1]
Output: [-1]
```
{% endraw %}

## Approach

### Recursive Divide and Conquer

Each traversal supplies half of the structural information:

- **Postorder traversal**: `[left subtree postorder, right subtree postorder, root]` — the last element is the root;
- **Inorder traversal**: `[left subtree inorder, root, right subtree inorder]` — the root splits the left and right subtrees.

Recursive steps:

1. The last element of `postorder` is the root value.
2. Find that root value in `inorder`: everything to its left forms the left subtree, and everything to its right forms the right subtree.
3. **Key alignment**: the left-subtree slice in `postorder` has the exact same length and index range as the left-subtree slice in `inorder`—`postorder[i]` corresponds to `inorder[i]` for `i < left_size`; the right-subtree slice sits right after the left slice and before the root.
4. Slice out the inorder and postorder arrays for both subtrees, recursively build them, and attach them to the root.
5. Return `nullptr` for an empty array, and return a leaf node directly when size is 1.

Take `inorder = [9,3,15,20,7]` and `postorder = [9,15,7,20,3]` as an example: the root is 3; in `inorder`, `[9]` to the left of 3 is the left subtree and `[15,20,7]` to the right is the right subtree; in `postorder`, `[9]` is the left slice and `[15,7,20]` is the right slice. Recursively building both sides yields the target tree.

### Complexity Analysis

- **Time Complexity**: O(n²), due to linear search for the root and array copying at each recursion level.
- **Space Complexity**: O(n²), from the O(h) recursion stack plus the sliced arrays allocated at each level.

> Follow-up: Precomputing a hash map from value to inorder index and passing index ranges instead of copying arrays optimizes both time and space to O(n).

## Implementation

```cpp
class Solution {
   public:
    TreeNode *buildTree(vector<int> &inorder, vector<int> &postorder) {
        if (postorder.size() == 0) {
            return nullptr;
        }

        int root_val = postorder.back();
        TreeNode *root = new TreeNode(root_val);
        if (postorder.size() == 1) {
            return root;
        }

        vector<int> inorder_left_nodes;
        vector<int> postorder_left_nodes;
        for (auto i = 0; i < inorder.size(); i++) {
            if (inorder[i] == root_val) {
                break;
            }
            inorder_left_nodes.emplace_back(inorder[i]);
            postorder_left_nodes.emplace_back(postorder[i]);
        }

        vector<int> inorder_right_nodes;
        vector<int> postorder_right_nodes;
        for (auto i = inorder_left_nodes.size() + 1; i < inorder.size(); i++) {
            inorder_right_nodes.emplace_back(inorder[i]);
            postorder_right_nodes.emplace_back(postorder[i - 1]);
        }

        root->left = buildTree(inorder_left_nodes, postorder_left_nodes);
        root->right = buildTree(inorder_right_nodes, postorder_right_nodes);

        return root;
    }
};
```

### Code Walkthrough

- **Root from `postorder.back()`**: In postorder, the root sits at the end—the mirror image of Problem 105 (where the root is at the start of preorder).
- **Natural alignment for the left slice**: The first loop collects `inorder[i]` and `postorder[i]` together because the left-subtree segments share identical indices in both traversals, a convenient property of postorder.
- **Index shift for the right slice**: Since the root is omitted from the end of `postorder` rather than sitting in the middle, the right segment in `postorder` is shifted left by one relative to `inorder`, so `postorder[i - 1]` aligns with `inorder[i]`.

## Test Cases

```cpp
TEST(top150, 106) {
    vector<int> inorder{9, 3, 15, 20, 7};
    vector<int> postorder{9, 15, 7, 20, 3};
    Solution s;
    auto ret = s.buildTree(inorder, postorder);
    EXPECT_EQ(ret->val, 3);
    EXPECT_EQ(ret->left->val, 9);
    EXPECT_EQ(ret->right->val, 20);
    EXPECT_EQ(ret->right->left->val, 15);
    EXPECT_EQ(ret->right->right->val, 7);
}
```

## Summary

1. The last element of postorder gives the root; locate it in inorder to split left and right subtrees.
2. The left segments align at the same indices, while the postorder right segment shifts back by one index.
3. The naive O(n²) slice version is clean and straightforward; hash map + index ranges optimizes it to O(n).
