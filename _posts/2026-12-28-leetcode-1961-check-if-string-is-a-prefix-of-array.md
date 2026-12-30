---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.1961: 检查字符串是否为数组前缀"
categories: LeetCode
tags: [简单, 数组, 字符串, 模拟]
---

> 命令行补全与路由路径匹配都会判断目标字符串是否恰好由若干完整片段拼接而成，一旦落到某个片段的半截上就不算完整前缀，这正是本题「完整词前缀」的直觉来源。

## 题目

给你一个字符串 `s` 和一个字符串数组 `words`，请你判断 `s` 是否为 `words` 的**前缀字符串**。字符串 `s` 要成为 `words` 的前缀字符串，需要满足：`s` 可以由 `words` 中的前 `k`（`k` 为正数）个字符串按顺序相连得到，且 `k` 不超过 `words.length`。如果 `s` 是 `words` 的前缀字符串，返回 `true`；否则，返回 `false`。其中 `1 <= words.length <= 100`、`1 <= words[i].length <= 20`、`1 <= s.length <= 1000`，`words[i]` 和 `s` 仅由小写英文字母组成。[LeetCode 1961. Check If String Is a Prefix of Array（简单）](https://leetcode.cn/problems/check-if-string-is-a-prefix-of-array/description/)

### 示例

```text
s = "iloveleetcode", words = ["i","love","leetcode","apples"] → true。 s 由前 3 个词依次拼接得到。
s = "iloveleetcode", words = ["apples","i","love","leetcode"] → false。数组任意前缀拼接都无法得到 s。
```

## 解题思路

题目最关键的约束是必须按顺序取**完整的前 `k` 个单词**（`1 <= k <= len(words)`），不能只取最后一个单词的一部分。比如 `s = "iloveleet"`、`words = ["i", "love", "leetcode"]`，虽然 `s` 是总拼接串的普通前缀，但停在了 `"leetcode"` 的半截上，因此答案是 `false`。

顺着定义直接模拟累加即可：

1. 初始化空字符串 `container = ""`，按顺序遍历 `words` 中的每个单词 `i`，执行 `container = container + i`。
2. 每拼完一个完整单词立即检查：
   - 如果 `container == s`，说明前 `k` 个完整单词正好拼出 `s`，立即返回 `True`；
   - 如果 `len(container) > len(s)`，由于每个单词长度都为正，继续往后拼只会越来越长，永远不可能再等于 `s`（包括 `s` 落在当前单词中间被截断的情况），直接提前返回 `False`。
3. 如果整个数组遍历结束仍未返回，说明所有单词拼完后依然比 `s` 短，或者长度相同但内容不匹配，返回 `False`。

以示例 1 为例：依次拼接得到 `"i"`、`"ilove"`、`"iloveleetcode"`，第 3 步命中 `container == s`，无需再看 `"apples"`，直接返回 `True`。再看词内截断 `s = "iloveleet"`：拼到第 3 个词变成 `"iloveleetcode"`，长度 13 超过 9，立刻返回 `False`。

### 复杂度分析

设 `n = len(words)`、`m = len(s)`。循环最多执行 `min(n, m)` 轮（一旦累加长度超过 `m` 就会提前终止），Python 中每次字符串拼接需拷贝当前已累加的字符，最坏时间复杂度为 `O(min(n, m) * m)`，存储累加字符串的空间复杂度为 `O(m)`。在 `n <= 100`、`m <= 1000` 的数据规模下完全足够。

## 代码实现

```python
class Solution:
    def isPrefixString(self, s: str, words: list[str]) -> bool:
        container = ""
        for i in words:
            container = container + i
            if container == s:
                return True
            if len(container) > len(s):
                return False

        return False
```

### 代码解析

核心逻辑只靠两个 `if` 就覆盖了所有分支：

- `if container == s: return True` 只在拼完一个**完整单词**后才触发，天然保证了 `k` 是完整词个数，不会把词内截断误判为匹配；
- `if len(container) > len(s): return False` 负责在长度超界时尽早止损，避免把后面多余的长数组全部拼完；
- 循环外兜底 `return False` 处理了两类情形：`s` 比整个 `words` 拼接起来还长，以及最后一个词拼完后长度刚好等于 `len(s)` 但字符不一致（若空数组传入也会直接落到这里返回 `False`）。

## 测试用例

覆盖官方示例、词内截断、`s` 超出总拼接长度、首词即命中、全数组恰好命中、同长失配与空数组边界：

```python
solution = Solution()

# 官方示例
assert solution.isPrefixString("iloveleetcode", ["i", "love", "leetcode", "apples"]) is True
assert solution.isPrefixString("iloveleetcode", ["apples", "i", "love", "leetcode"]) is False

# 词内截断（非完整词前缀）
assert solution.isPrefixString("iloveleet", ["i", "love", "leetcode"]) is False
assert solution.isPrefixString("a", ["aa", "aaaa"]) is False

# s 比全数组拼接更长
assert solution.isPrefixString("iloveleetcode", ["i", "love"]) is False

# 首词即命中（k = 1）与全数组恰好命中（k = len(words)）
assert solution.isPrefixString("i", ["i", "love"]) is True
assert solution.isPrefixString("ab", ["a", "b"]) is True

# 同长失配与空数组边界
assert solution.isPrefixString("ab", ["ac", "d"]) is False
assert solution.isPrefixString("a", []) is False
assert solution.isPrefixString("", []) is False
```

## 总结

本题按顺序逐词拼接模拟即可：每次拼完完整单词后判断是否等于 `s`，一旦长度超过 `len(s)` 立即提前终止，遍历结束仍未命中则返回 `False`，简洁清晰地保证了「完整词前缀」语义。
