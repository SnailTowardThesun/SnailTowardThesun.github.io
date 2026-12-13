---
lang: en
author: SnailTowardThesun
title: "LeetCode No.2196: Create Binary Tree From Descriptions"
categories: LeetCode
tags: [Binary Tree, Hash Table, DFS]
---

> Binary trees are a fundamental data structure widely used in search, sorting, and expression parsing. Reconstructing a binary tree from parent-child descriptions is a classic interview problem.

## Problem

**LeetCode 2196. Create Binary Tree From Descriptions**

You are given a 2D integer array `descriptions` where `descriptions[i] = [parenti, childi, isLefti]` indicates that `parenti` is the parent of `childi` in a binary tree of unique values.

Construct the binary tree described by `descriptions` and return its root.

### Examples

**Example 1:**
```
Input: descriptions = [[20,15,1],[20,17,0],[50,20,1],[50,80,0],[80,19,1]]
Output: [50,20,80,15,17,19]
Explanation:
The root node is the node with value 50 since it has no parent.
```

**Example 2:**
```
Input: descriptions = [[1,2,1],[2,3,0],[3,4,1]]
Output: [1,2,null,null,3,4]
```

## Approach

This problem asks us to reconstruct a binary tree from parent-child relationship descriptions. The key requirements are:
1. Looking up and creating tree nodes efficiently
2. Identifying which node is the root (the node with no parent)

**Algorithm Steps:**
1. Use a hash table to map node values to node objects for fast lookup
2. Iterate through `descriptions`, create all nodes, and establish parent-child links
3. Attach each child as the left or right subtree based on the `isLeft` flag
4. Find the node without a parent and return it as the root

**Core Principle:**
- Look up nodes in $O(1)$ time via a hash table
- Track parent information for each node so the root can be identified at the end

## Implementation

{% raw %}
```cpp
#include <vector>
#include <unordered_map>
using namespace std;

struct TreeNode {
    int val;
    TreeNode *left;
    TreeNode *right;
    TreeNode() : val(0), left(nullptr), right(nullptr) {}
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
    TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
};

class Solution {
public:
    TreeNode *createBinaryTree(vector<vector<int> > &descriptions) {
        unordered_map<int, vector<int>> container;
        unordered_map<int, TreeNode*> nodes;
        
        for (auto i : descriptions) {
            int p = i[0];
            int c = i[1];
            int isLeft = i[2];

            if (container.find(p) == container.end()) {
                container[p] = vector<int>{0, 0, 0};
                nodes[p] = new TreeNode(p);
            }

            if (container.find(c) == container.end()) {
                container[c] = vector<int>{0, 0, 0};
                nodes[c] = new TreeNode(c);
            }

            if (isLeft) {
                container[p][1] = c;
                nodes[p]->left = nodes[c];
            } else {
                container[p][2] = c;
                nodes[p]->right = nodes[c];
            }

            container[c] = vector<int>{p, 0, 0};
        }

        int root = 0;
        for (auto i : container) {
            if (i.second[0] == 0) {
                root = i.first;
                break;
            }
        }

        return nodes[root];
    }
};
```
{% endraw %}

## Complexity Analysis

- **Time Complexity**: $O(n)$, where $n$ is the length of `descriptions`. We traverse `descriptions` to build the tree and then scan the map once to find the root.
- **Space Complexity**: $O(n)$, as the hash tables store entries proportional to the number of nodes.

## Test Cases

```cpp
{% raw %}
TEST(Daily, 2196) {
    Solution s;
    vector<vector<int> > descriptions = {{20, 15, 1}, {20, 17, 0}, {50, 20, 1}, {50, 80, 0}, {80, 19, 1}};
    auto ret = s.createBinaryTree(descriptions);
    EXPECT_EQ(ret->val, 50);
}
{% endraw %}
```

## Summary

This solution reconstructs the binary tree efficiently using hash tables. The key techniques are:
1. Using a hash table to locate already created nodes in constant time
2. Recording parent information to pinpoint the root node
3. Linking left and right children accurately based on `isLeft`

With both time and space complexity at $O(n)$, this is an optimal approach, and the same hash-table pattern generalizes well to other tree-reconstruction problems.
