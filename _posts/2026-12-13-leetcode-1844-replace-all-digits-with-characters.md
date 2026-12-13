---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.1844: 将所有数字用字符替换"
categories: LeetCode
tags: [简单, 字符串, 模拟]
---

> ASCII 编码将数字 `'0'`–`'9'` 与小写字母 `'a'`–`'z'` 分别排在连续码位上，字符偏移本质上就是一次简单的整数加减，与经典的凯撒密码异曲同工。

## 题目

给你一个下标从 0 开始的字符串 `s`，它的偶数下标处为小写英文字母，奇数下标处为数字。定义一个函数 `shift(c, x)`，其中 `c` 是一个字符、`x` 是一个数字，返回字母表中 `c` 后面第 `x` 个字符（例如 `shift('a', 5) = 'f'`、`shift('x', 0) = 'x'`）。对于每个奇数下标 `i`，将数字 `s[i]` 替换为 `shift(s[i - 1], s[i])`，并返回替换后的字符串。其中 `1 <= s.length <= 100`，题目保证 `shift(s[i - 1], s[i]) <= 'z'`。[LeetCode 1844. Replace All Digits with Characters（简单）](https://leetcode.cn/problems/replace-all-digits-with-characters/description/)

### 示例

```text
s = "a1c1e1"    → "abcdef"。   s[1]='b'，s[3]='d'，s[5]='f'。
s = "a1b2c3d4e" → "abbdcfdhe"。s[1]='b'，s[3]='d'，s[5]='f'，s[7]='h'，末尾 'e' 保持不变。
```

## 解题思路

题目结构非常规整：偶数下标固定是小写字母，奇数下标固定是数字，而且每个奇数位置的新字符只依赖它紧邻的前一位字母 `s[i - 1]`，彼此互不影响。

因此只需以步长 `2` 遍历所有奇数下标 `i = 1, 3, 5, ...`：

1. 将数字字符 `s[i]` 还原为对应的整数偏移量 `x`（范围 `0` 到 `9`）；
2. 计算前一个字母 `s[i - 1]` 向后偏移 `x` 位得到的新字符，并写回位置 `i`；
3. 若字符串长度为奇数，末尾的偶数下标字母不会进入循环，自然保留原样。

不同语言在字符算术和字符串可变性上有两个常见细节需要注意：

- **C++**：`std::string` 可原地修改，但直接写 `int(s[i])` 得到的是字符 `'0'`–`'9'` 的 ASCII 码（48–57）而非数值 `0`–`9`，必须写成 `s[i] - '0'`。
- **Python**：`str` 是不可变对象，不能直接对 `s[i]` 赋值，需要先转成 `list(s)` 修改后再 `"".join(...)`；同时 Python 中字符是长度为 1 的字符串，需要通过 `ord()` 和 `chr()` 完成码位加减。

### 复杂度分析

设字符串长度为 `n`，只需一次步长为 2 的线性扫描，时间复杂度为 `O(n)`。C++ 直接原地修改传入的字符串副本，额外空间复杂度为 `O(1)`；Python 需构造长度为 `n` 的字符列表，空间复杂度为 `O(n)`。

## 代码实现

C++ 在遍历奇数下标时直接原地替换，Python 先转为字符列表再利用 `ord` 与 `chr` 完成偏移。

<div class="lang-tabs">
  <input type="radio" id="lt1844-cpp" name="lt1844-lang" checked>
  <input type="radio" id="lt1844-py" name="lt1844-lang">
  <div class="lang-tab-nav">
    <label for="lt1844-cpp">C++</label>
    <label for="lt1844-py">Python</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <string>

using namespace std;

class Solution {
   public:
    string replaceDigits(string s) {
        for (size_t i = 1; i < s.size(); i += 2) {
            s[i] = s[i - 1] + (s[i] - '0');
        }
        return s;
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def replaceDigits(self, s: str) -> str:
        chars = list(s)
        for i in range(1, len(chars), 2):
            chars[i] = chr(ord(chars[i - 1]) + int(chars[i]))
        return "".join(chars)
{% endhighlight %}
    </div>
  </div>
</div>

### 代码解析

C++ 版本用 `size_t i = 1` 与 `s.size()` 保持同为无符号类型，避免 `-Wall` 下的有符号/无符号比较警告；`s[i] - '0'` 将数字字符转换为 `0`–`9` 的整数偏移，再加上 `s[i - 1]` 即可得到目标字母。由于题目保证结果不超过 `'z'`，不会发生 `char` 溢出。

Python 版本先用 `list(s)` 将不可变字符串拆分为可修改的字符列表，`int(chars[i])` 直接把数字字符解析为整数，配合 `ord(chars[i - 1])` 相加后再用 `chr(...)` 转回字符，最后通过 `"".join(chars)` 合并为结果字符串。

## 测试用例

覆盖官方示例、单字符输入、偏移量为 `0`、最大偏移至 `'z'` 以及奇数长度字符串：

```python
solution = Solution()

# 官方示例
assert solution.replaceDigits("a1c1e1") == "abcdef"
assert solution.replaceDigits("a1b2c3d4e") == "abbdcfdhe"

# 边界用例：单字符、偏移量为 0、最大偏移至 'z'、奇数长度
assert solution.replaceDigits("a") == "a"
assert solution.replaceDigits("a0z0") == "aazz"
assert solution.replaceDigits("q9") == "qz"
assert solution.replaceDigits("a0q9z") == "aaqzz"
```

## 总结

按步长 `2` 扫描所有奇数下标并做 ASCII 偏移即可在 `O(n)` 时间内完成替换。实现时注意 C++ 中用 `s[i] - '0'` 取数字值、Python 中先转为列表并用 `ord`/`chr` 进行字符运算，就能避免常见坑点。
