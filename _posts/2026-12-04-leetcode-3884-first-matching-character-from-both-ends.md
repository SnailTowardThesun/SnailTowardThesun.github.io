---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.3884: 双端字符匹配"
categories: LeetCode
tags: [简单, 字符串, 双指针]
---

> 对称位置的两个下标之和恒为 n - 1，所以与 s[i] 对称的是 s[n - i - 1]。回文判断比较的也是这些位置对，只是要求每一对都相等；本题找到第一对相等的就可以停下。

## 题目

给定一个长度为 `n` 的字符串 `s`，只包含小写英文字母。返回最小的下标 `i`，使得 `s[i] == s[n - i - 1]`。如果不存在这样的下标，返回 `-1`。其中 `1 <= n <= 100`。[LeetCode 3884. First Matching Character From Both Ends（简单）](https://leetcode.cn/problems/first-matching-character-from-both-ends/description/)

### 示例

```text
s = "abcacbd" → 1。  下标 1 和下标 5 的字符都是 'b'。
s = "abc"     → 1。  下标 1 是正中间的位置，左右两边重合，都是 'b'。
s = "abcdab"  → -1。 每一对对称位置的字符都不相同。
```

## 解题思路

`i` 和 `n - i - 1` 到两端的距离相同，是一对关于中心对称的位置。让 `i` 从 0 开始增大，每次比较左起第 `i` 个字符和右起第 `i` 个字符，右端的下标 `n - i - 1` 相当于一个同步向左移动的指针。循环按照下标从小到大进行，第一次比较相等时返回的 `i` 就是最小的答案。

只需要检查到 `i = n // 2`。下标更大的 `i` 对应的位置对，在更小的下标 `n - i - 1` 处已经比较过。如果那一对相等，程序当时就已经返回了。

奇数长度时，`i = n // 2` 正好是中间的字符，它和自己比较，一定相等，所以奇数长度必然有解。偶数长度没有正中间的字符，可能所有对称位置都不相等，这时循环结束，返回 `-1`。

以 `"abcdab"` 为例，长度是 6，`n // 2 = 3`。`i = 0` 比较 `'a'` 和 `'b'`，`i = 1` 比较 `'b'` 和 `'a'`，`i = 2` 比较 `'c'` 和 `'d'`，都不相等。四轮循环结束后返回 `-1`。

### 复杂度分析

循环最多执行 `n // 2 + 1` 次，每次只做一次字符比较，时间为 `O(n)`。只使用了 `n`、`half`、`i` 三个变量，额外空间为 `O(1)`。

## 代码实现

```python
class Solution:
    def firstMatchingIndex(self, s: str) -> int:
        n = len(s)
        half = n // 2
        for i in range(half + 1):
            if s[i] == s[n-i-1]:
                return i
        return -1
```

### 代码解析

`half` 是中间位置的下标，`range(half + 1)` 让 `i` 取遍 0 到 `half`，与它对称的下标由 `n-i-1` 算出。遇到相等的字符立即返回 `i`。循环自然结束，说明检查过的位置对都不相等，返回 `-1`。

偶数长度时，`i == half` 和 `i == half - 1` 比较的是同一对字符，只是方向相反。这一对如果相等，会在 `half - 1` 处就返回，所以最后一轮不会命中。它是一次多余的检查，不影响结果。

以 `"abcacbd"` 为例，`i = 0` 比较 `'a'` 和 `'d'`，不相等。`i = 1` 比较 `'b'` 和 `'b'`，相等，返回 1。

## 测试用例

除了官方的三个示例，再补充几个边界情况，并把长度 1 到 8、只含 `a`、`b`、`c` 的所有字符串，与按定义逐个下标查找的结果对比。

```python
solution = Solution()

# 官方示例
assert solution.firstMatchingIndex("abcacbd") == 1
assert solution.firstMatchingIndex("abc") == 1
assert solution.firstMatchingIndex("abcdab") == -1

# 边界
assert solution.firstMatchingIndex("a") == 0
assert solution.firstMatchingIndex("ab") == -1
assert solution.firstMatchingIndex("abba") == 0
assert solution.firstMatchingIndex("abcde") == 2  # 奇数长度停在正中间
assert solution.firstMatchingIndex("xyzzab") == 2  # 偶数长度，最靠内的一对命中

# 穷举对照
words = [""]
for _ in range(8):
    words = [word + ch for word in words for ch in "abc"]
    for word in words:
        expected = next((i for i in range(len(word)) if word[i] == word[len(word) - i - 1]), -1)
        assert solution.firstMatchingIndex(word) == expected, word
```

## 总结

`s[i]` 的对称位置是 `s[n - i - 1]`。从小到大检查前一半，第一对相等的位置就是答案。奇数长度必然停在正中间，只有偶数长度才可能返回 `-1`。
