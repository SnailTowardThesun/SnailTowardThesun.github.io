---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1569: Number of Ways to Reorder Array to Get Same BST"
categories: LeetCode
tags: [Hard, Binary Search Tree, Dynamic Programming]
---

> The shape of a BST depends solely on who the root is and which elements belong to the left and right subtrees, regardless of how elements from the two subtrees interleave in the insertion sequence—this observation reduces counting permutations into a recursion of combinations × subproblems.

## Problem

LeetCode 1569. Number of Ways to Reorder Array to Get Same BST

Difficulty: **Hard**

Given an array `nums` that represents a **permutation** of integers from `1` to `n`. We are going to construct a binary search tree (BST) by inserting the elements of `nums` **in order** into an initially empty BST.

Find the number of different ways to **reorder** `nums` so that the constructed BST is **identical** to that formed from the original array `nums`. Since the answer may be very large, return it **modulo** `10^9 + 7`.

Constraints: `1 <= nums.length <= 1000`.

### Examples

```
Input: nums = [2,1,3]
Output: 1
Explanation: We can reorder nums to be [2,3,1] which will yield the same BST. There are no other ways to reorder nums which will yield the same BST.

Input: nums = [3,4,5,1,2]
Output: 5
Explanation: The following 5 arrays will yield the same BST:
             [3,1,2,4,5], [3,1,4,2,5], [3,1,4,5,2], [3,4,1,2,5], [3,4,1,5,2]

Input: nums = [1,2,3]
Output: 0
Explanation: There are no other orderings of nums that will yield the same BST.
```

Note that the returned count must **exclude the original ordering of the array** (i.e., subtract 1 from the final total).

## Approach

Recursion + Combinatorics (precomputing binomial coefficients with Pascal's triangle).

Key observation: which permutations produce the exact same BST?

1. **The root must stay the same**: the first element of any permutation becomes the root, so any valid permutation must start with `nums[0]`.
2. **The element sets for the left and right subtrees are fixed**: by the BST property, all elements smaller than the root go into the left subtree, and all elements larger than the root go into the right subtree. Let the left subtree have `m` elements (denoted as sequence `L`, preserving their order in `nums`) and the right subtree have `k` elements (denoted as sequence `R`).
3. **Left and right elements can be arbitrarily interleaved**: everything after the root is some interleaving of `L` and `R`. Because elements in the left and right subtrees do not interfere with each other (smaller vs. larger than the root), as long as the internal relative ordering within each subtree produces the same subtree, the final BST remains identical. The number of ways to interleave them is choosing `m` positions out of `m+k` for the left subtree: `C(m+k, m)`.
4. **Recursive subproblems**: the number of permutations of `L` that yield the same left subtree is `f(L)`, and similarly `f(R)` for the right subtree. By the multiplication principle:

   `f(nums) = C(m+k, m) × f(L) × f(R)`

   Base case: when there are `<= 2` elements, only one ordering exists (since the root is fixed and at most one element remains), so return 1.
5. **Exclude the original permutation**: the problem asks us to subtract 1. Since `f(nums)` after modulo might be 0, add `MOD` before subtracting 1 to avoid a negative result.

Why is preserving the relative order of `L` and `R` during interleaving sufficient? Because any reordering within `L` itself is already counted recursively by `f(L)` (`f(L)` counts all valid permutations of elements in `L`). Multiplying them covers every valid permutation without overlap or omission.

Tracing `nums = [3,4,5,1,2]` by hand: root is 3, `L = [1,2]` (`m=2`), `R = [4,5]` (`k=2`). `f(L) = f(R) = 1` (two elements cannot be reordered under a fixed root), total `f = C(4,2) × 1 × 1 = 6`, and the answer is `6 - 1 = 5`, matching the example.

Another example `nums = [4,2,6,1,3,5,7]`: root 4, `L = [2,1,3]`, `R = [6,5,7]`; `f(L) = f(R) = C(2,1) = 2`, total `f = C(6,3) × 2 × 2 = 80`, answer `79`.

### Complexity Analysis

- **Time Complexity**: `O(n²)` — precomputing Pascal's triangle takes `O(n²)`; at each recursion level, partitioning the sequence takes `O(len)`, summing to `O(n²)` across all levels in the worst case (a skewed chain tree).
- **Space Complexity**: `O(n²)` — for Pascal's triangle table; recursion stack depth is `O(n)`.

## Implementation

```cpp
class Solution {
   public:
    static constexpr long long MOD = 1'000'000'007LL;

    int numOfWays(vector<int>& nums) {
        int n = nums.size();
        // Precompute binomial coefficients C[i][j] modulo MOD using Pascal's triangle
        c_.assign(n + 1, vector<long long>(n + 1, 0));
        for (int i = 0; i <= n; ++i) {
            c_[i][0] = 1;
            for (int j = 1; j <= i; ++j) {
                c_[i][j] = (c_[i - 1][j - 1] + c_[i - 1][j]) % MOD;
            }
        }

        // f(nums) includes the original permutation; subtract 1 as required by the problem
        long long total = dfs(nums);
        return static_cast<int>((total - 1 + MOD) % MOD);
    }

   private:
    // Returns the number of permutations of nums that build the same BST (including original order)
    long long dfs(vector<int>& nums) {
        // With <= 2 elements (and root fixed), there is only 1 valid insertion order
        if (nums.size() <= 2) {
            return 1;
        }

        int root = nums[0];
        vector<int> left, right;  // Elements < root go left; elements > root go right
        for (size_t i = 1; i < nums.size(); ++i) {
            (nums[i] < root ? left : right).push_back(nums[i]);
        }

        // Left and right subtree elements can interleave arbitrarily after root: C(m+k, m) ways
        long long ways = c_[left.size() + right.size()][left.size()];
        ways = ways * dfs(left) % MOD;   // Valid permutations within the left subtree
        ways = ways * dfs(right) % MOD;  // Valid permutations within the right subtree
        return ways;
    }

    vector<vector<long long>> c_;  // Binomial coefficient table
};
```

### Code Walkthrough

- **The key to the transition is the interleaving count**: `C(m+k, m)` only decides which positions belong to the left and right subtrees, not their internal order—internal ordering is delegated to recursive subproblems, cleanly separating responsibilities with zero duplicates or omissions.
- **Pascal's triangle instead of modular inverses**: `C[i][j] = C[i-1][j-1] + C[i-1][j]` uses only addition modulo `MOD`, avoiding Fermat's Little Theorem inverses. For `n <= 1000`, the table takes about 4 MB, which is well within limits (if `O(n)` precomputation is desired, factorials + modular inverses can be used instead).
- **The `- 1` underflow trap**: since `f(nums)` is already taken modulo `MOD`, it can equal `0`. Directly subtracting 1 would produce `-1`, so we must compute `(total - 1 + MOD) % MOD`.
- **Copying subarrays in each recursive call**: `dfs` builds new `left` and `right` vectors, costing `O(n²)` in total across all levels—around `10^6` element copies for `n <= 1000`, requiring no further optimization.

## Test Cases

```cpp
TEST(Daily, 1569) {
    Solution s;

    // Official examples
    auto nums1 = vector<int>{2, 1, 3};
    EXPECT_EQ(s.numOfWays(nums1), 1);

    auto nums2 = vector<int>{3, 4, 5, 1, 2};
    EXPECT_EQ(s.numOfWays(nums2), 5);

    auto nums3 = vector<int>{1, 2, 3};
    EXPECT_EQ(s.numOfWays(nums3), 0);

    // Edge cases: 1 or 2 elements, no other valid permutations exist
    auto nums4 = vector<int>{1};
    EXPECT_EQ(s.numOfWays(nums4), 0);

    auto nums5 = vector<int>{7, 3};
    EXPECT_EQ(s.numOfWays(nums5), 0);

    // Full binary tree [4,2,6,1,3,5,7]: root 4, left [2,1,3], right [6,5,7],
    // f(left)=C(2,1)=2, f(right)=C(2,1)=2, total C(6,3)*2*2=80, answer 80-1=79
    auto nums6 = vector<int>{4, 2, 6, 1, 3, 5, 7};
    EXPECT_EQ(s.numOfWays(nums6), 79);
}
```

## Summary

1. A BST's shape is uniquely determined by "root + left/right element sets", so valid reorderings equal: fixed root + recursive subtrees + arbitrary interleaving between left and right elements.
2. The number of interleavings is `C(m+k, m)`, combined with the subtree counts via the multiplication principle, then subtracting 1 to exclude the original permutation.
3. Computing binomial coefficients via Pascal's triangle avoids modular inverses and achieves `O(n²)` overall complexity.
