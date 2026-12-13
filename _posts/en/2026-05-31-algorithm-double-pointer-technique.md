---
lang: en
author: SnailTowardThesun
title: "LeetCode Top 150: Two Pointers Technique"
categories: LeetCode
tags: [Two Pointers, Array]
---

> Two pointers is a simple yet highly effective technique widely used in array and string processing. It can reduce O(n²) time complexity down to O(n) and is a frequent topic in coding interviews.

## What Is the Two Pointers Technique

Two pointers is a technique that uses two pointers to traverse and manipulate an array or linked list. Depending on how the pointers move, it can be categorized into the following patterns:

### 1. Colliding Pointers (Left & Right Pointers)

Two pointers start from both ends of an array and move toward the center. This is commonly used for search problems on sorted arrays.

**Common Use Cases**:
- Finding two numbers whose sum satisfies a condition
- Checking whether a string is a palindrome
- Finding the container with the most water

### 2. Fast & Slow Pointers

Two pointers start from the same end and move at different speeds. This is commonly used for linked list problems.

**Common Use Cases**:
- Detecting cycles in a linked list
- Finding the k-th node from the end of a linked list
- Finding the middle node of a linked list

### 3. Sliding Window

Two pointers maintain a variable-size window. This is commonly used for substring and subarray problems.

**Common Use Cases**:
- Minimum window substring
- Permutation in string
- Longest substring without repeating characters

---

## Classic Examples

### LeetCode 11. Container With Most Water

**Problem**: Given `n` non-negative integers `a1, a2, ..., an`, where each represents a point at coordinate `(i, ai)`. Draw `n` vertical lines such that two lines `i` and `j` form a container that holds the most water.

**Approach**: Use colliding pointers starting from both ends of the array. At each step, move the pointer at the shorter line inward, because the area is limited by the shorter line and moving the taller line cannot yield a larger area.

{% raw %}
```cpp
class Solution {
public:
    int maxArea(vector<int>& height) {
        int maxArea = 0;
        int i = 0, j = height.size() - 1;

        while (i < j) {
            int area = min(height[i], height[j]) * (j - i);
            maxArea = max(maxArea, area);
            if (height[i] < height[j]) {
                i++;
            } else {
                j--;
            }
        }

        return maxArea;
    }
};
```
{% endraw %}

**Complexity Analysis**:
- Time Complexity: O(n), each element is visited at most once
- Space Complexity: O(1)

---

### LeetCode 15. 3Sum

**Problem**: Given an integer array `nums`, determine if there exist triplets `(a, b, c)` such that `a + b + c = 0`. You cannot reuse the same element in the array, and the solution set must not contain duplicate triplets.

**Approach**: Sort the array first, then fix one number at index `k` and use two pointers to search for two numbers to the right of `k` whose sum equals `-nums[k]`. The key is skipping duplicate elements to avoid duplicate triplets.

{% raw %}
```cpp
class Solution {
public:
    vector<vector<int>> threeSum(vector<int>& nums) {
        vector<vector<int>> res;
        sort(nums.begin(), nums.end());
        for (size_t k = 0; k < nums.size(); ++k) {
            if (nums[k] > 0) break;
            if (k > 0 && nums[k] == nums[k - 1]) continue;
            int target = 0 - nums[k];
            int i = k + 1, j = nums.size() - 1;
            while (i < j) {
                if (nums[i] + nums[j] == target) {
                    res.push_back({nums[k], nums[i], nums[j]});
                    while (i < j && nums[i] == nums[i + 1]) ++i;
                    while (i < j && nums[j] == nums[j - 1]) --j;
                    ++i; --j;
                } else if (nums[i] + nums[j] < target) {
                    ++i;
                } else {
                    --j;
                }
            }
        }
        return res;
    }
};
```
{% endraw %}

**Complexity Analysis**:
- Time Complexity: O(n²)
- Space Complexity: O(1) (excluding extra space used by sorting)

---

### LeetCode 125. Valid Palindrome

**Problem**: Given a string, determine whether it is a palindrome, considering only alphanumeric characters and ignoring cases and all other characters.

**Approach**: Preprocess the string to keep only alphanumeric characters and convert uppercase letters to lowercase. Then use two pointers from both ends to compare characters toward the center.

{% raw %}
```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        string helper;
        for (auto c : s) {
            if (c >= 'a' && c <= 'z') {
                helper += c;
            } else if (c >= 'A' && c <= 'Z') {
                helper += tolower(c);
            } else if (c >= '0' && c <= '9') {
                helper += c;
            }
        }

        for (size_t i = 0, j = helper.size() - 1; i < j; i++, j--) {
            if (helper[i] != helper[j]) {
                return false;
            }
        }

        return true;
    }
};
```
{% endraw %}

**Complexity Analysis**:
- Time Complexity: O(n)
- Space Complexity: O(n)

---

### LeetCode 167. Two Sum II - Input Array Is Sorted

**Problem**: Given an integer array `numbers` sorted in ascending order and an integer `target`, find two numbers such that they add up to `target` and return their 1-indexed positions.

**Approach**: Take advantage of the sorted array by using two pointers moving from both ends toward the center. If the sum is less than `target`, move the left pointer right; if greater than `target`, move the right pointer left.

{% raw %}
```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        vector<int> result;
        int pre = 0, last = numbers.size() - 1;
        while (pre < last) {
            if (numbers[pre] + numbers[last] == target) {
                return vector<int>{pre, last};
            }
            if (numbers[pre] + numbers[last] < target) {
                pre++;
            } else {
                last--;
            }
        }
        return result;
    }
};
```
{% endraw %}

**Complexity Analysis**:
- Time Complexity: O(n)
- Space Complexity: O(1)

---

### LeetCode 392. Is Subsequence

**Problem**: Given strings `s` and `t`, determine whether `s` is a subsequence of `t`. A subsequence is formed from the original string by deleting some (or no) characters without disturbing the relative positions of the remaining characters.

**Approach**: Traverse `s` and `t` simultaneously with two pointers. If the characters at both pointers match, advance the pointer on `s`; regardless of whether they match, advance the pointer on `t`.

{% raw %}
```cpp
class Solution {
public:
    bool isSubsequence(string s, string t) {
        size_t s_p = 0, t_p = 0;
        while (s_p < s.size() && t_p < t.size()) {
            if (s[s_p] == t[t_p]) {
                s_p++;
            }
            t_p++;
        }
        return s_p == s.size();
    }
};
```
{% endraw %}

**Complexity Analysis**:
- Time Complexity: O(n)
- Space Complexity: O(1)

---

## Summary of the Two Pointers Technique

### When to Use Two Pointers

1. **Sorted Arrays**: When an array is sorted, consider using colliding pointers from both ends toward the center
2. **Palindrome Checks**: Use left and right pointers to compare from both ends inward
3. **Subsequence Problems**: Use two pointers to traverse two sequences separately
4. **Deduplication**: Combined with sorting, skip duplicate elements cleanly

### General Patterns for Two Pointers

```cpp
// Colliding pointers pattern
int left = 0, right = n - 1;
while (left < right) {
    // Move pointers based on the condition
    if (condition) {
        left++;
    } else {
        right--;
    }
}

// Fast & slow pointers pattern
int slow = 0;
for (int fast = 0; fast < n; fast++) {
    // Handle the relationship between slow and fast
    if (needMoveSlow) {
        slow++;
    }
}
```

### Key Pitfalls to Watch Out For

1. **Boundary Conditions**: Ensure pointer movement never goes out of bounds
2. **Loop Termination**: Be clear on when the loop should terminate
3. **Duplicate Handling**: Remember to skip duplicates when uniqueness is required
4. **Return Value**: Be explicit about what the function needs to return

---

## Practice Tips

1. Start with Easy problems, such as Valid Palindrome and Two Sum II
2. Gradually move on to Medium problems, such as 3Sum and Container With Most Water
3. Summarize the reusable template behind each problem
4. Practice optimizing brute-force solutions with two pointers

Two pointers is an extraordinarily practical technique. Mastering it will help you handle a wide range of array and string problems in interviews with ease.
