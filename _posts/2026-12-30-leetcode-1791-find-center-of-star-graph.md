---
author: SnailTowardThesun
title: "LeetCode刷题的日子--No.1791: 找出星型图的中心节点"
categories: LeetCode
tags: [简单, 图]
---

> 星型拓扑是局域网交换机与中心化 RPC 路由最常见的网络结构：所有边缘节点直连中心，任意两点通信只需两跳，布线简单，但中心节点也天然成为单点瓶颈。

## 题目

有一个无向的**星型**图，由 `n` 个编号从 `1` 到 `n` 的节点组成。星型图有一个**中心**节点，并且恰有 `n - 1` 条边将中心节点与其他每个节点连接起来。给你一个二维整数数组 `edges`，其中 `edges[i] = [u_i, v_i]` 表示在节点 `u_i` 和 `v_i` 之间存在一条边。请你找出并返回 `edges` 所表示星型图的中心节点。其中 `3 <= n <= 10^5`，`edges.length == n - 1`，`1 <= u_i, v_i <= n`，`u_i != v_i`，且题目数据保证 `edges` 表示一个有效的星型图。[LeetCode 1791. Find Center of Star Graph（简单）](https://leetcode.cn/problems/find-center-of-star-graph/description/)

### 示例

```text
edges = [[1,2],[2,3],[4,2]]       → 2。节点 2 与其他每个节点都相连，是中心节点。
edges = [[1,2],[5,1],[1,3],[1,4]] → 1。节点 1 出现在每一条边中，是中心节点。
```

## 解题思路

看到“图”和“中心节点”，最直观的想法是统计每个节点的度数，找出度数为 `n - 1` 的节点。但结合星型图的定义再进一步观察，其实根本不需要遍历整张图：

1. 在由 `n`（`n >= 3`）个节点组成的星型图中，中心节点与其余 `n - 1` 个节点各有一条边相连，因此中心节点**必然出现在每一条边中**（度数为 `n - 1`）；
2. 其余每个叶子节点只与中心节点相连，在整个 `edges` 数组中**只会各出现一次**（度数为 `1`）；
3. 由于 `n >= 3`，图里至少有 `2` 条边。任意取前两条边 `edges[0]` 和 `edges[1]`，它们的唯一公共顶点就一定是中心节点：
   - 若 `edges[0][0]` 等于 `edges[1][0]` 或 `edges[1][1]`，答案就是 `edges[0][0]`；
   - 否则答案必定是 `edges[0][1]`。

也可以换一个等价视角：顺着 `edges` 依次把遇到的顶点放进哈希表，**第一个重复出现的顶点**就是中心节点。因为前两条边已经包含中心节点的两次出现，这个扫描至多检查 4 个端点就会提前返回。

### 复杂度分析

- **前两条边直接比较（C++ / Python）**：只访问 `edges[0]` 和 `edges[1]` 的固定元素，时间复杂度 `O(1)`，空间复杂度 `O(1)`。
- **哈希表判重（Rust）**：由于前两条边必然触发重复提前返回，最多访问 4 个端点、插入至多 3 个键，时间复杂度和空间复杂度同样为 `O(1)`（常数略高于直接比较）。

## 代码实现

C++ 与 Python 直接比较前两条边的公共顶点，Rust 版用 `HashMap` 在扫描过程中捕获首个重复节点，点击标签切换查看：

<div class="lang-tabs">
  <input type="radio" id="lt1791-cpp" name="lt1791-lang" checked>
  <input type="radio" id="lt1791-py" name="lt1791-lang">
  <input type="radio" id="lt1791-rust" name="lt1791-lang">
  <div class="lang-tab-nav">
    <label for="lt1791-cpp">C++</label>
    <label for="lt1791-py">Python</label>
    <label for="lt1791-rust">Rust</label>
  </div>
  <div class="lang-tab-panels">
    <div class="lang-tab-panel">
{% highlight cpp %}
#include <vector>

using namespace std;

class Solution {
   public:
    int findCenter(vector<vector<int>>& edges) {
        if (edges[0][0] == edges[1][0] || edges[0][0] == edges[1][1]) {
            return edges[0][0];
        }

        return edges[0][1];
    }
};
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight python %}
class Solution:
    def findCenter(self, edges: list[list[int]]) -> int:
        if edges[0][0] == edges[1][0] or edges[0][0] == edges[1][1]:
            return edges[0][0]
        else:
            return edges[0][1]
{% endhighlight %}
    </div>
    <div class="lang-tab-panel">
{% highlight rust %}
use std::collections::HashMap;

fn find_center(edges: Vec<Vec<i32>>) -> i32 {
    let mut container = HashMap::new();

    for i in edges {
        for j in i {
            if container.contains_key(&j) {
                return j;
            }

            container.insert(j, true);
        }
    }

    return 0;
}
{% endhighlight %}
    </div>
  </div>
</div>

### 代码解析

- **C++ / Python 版**：只判断 `edges[0][0]` 是否在 `edges[1]` 中出现。因为题目保证输入是合法星型图且每条边不含自环（`u_i != v_i`），前两条边有且仅有一个公共顶点；若不是 `edges[0][0]`，就只能是 `edges[0][1]`，无需多余分支。
- **Rust 版**：使用 `HashMap` 记录已经见过的节点编号，遇到第一个已存在的键即立刻 `return`。虽然外层写成了遍历全部 `edges`，但实际上在读完第二条边之前就必然命中返回，不会扫描整个数组。

## 测试用例

覆盖官方示例、最小规模 `n = 3` 下中心节点在前两条边中的全部 4 种位置组合 `(0,0)` / `(0,1)` / `(1,0)` / `(1,1)`，以及最大规模 `n = 100000` 的星型图：

```python
solution = Solution()

# 官方示例
assert solution.findCenter([[1, 2], [2, 3], [4, 2]]) == 2
assert solution.findCenter([[1, 2], [5, 1], [1, 3], [1, 4]]) == 1

# 最小规模 n = 3（2 条边），覆盖前两条边公共点的全部 4 种位置组合
assert solution.findCenter([[1, 2], [1, 3]]) == 1  # (0, 0)
assert solution.findCenter([[2, 1], [3, 2]]) == 2  # (0, 1)
assert solution.findCenter([[1, 3], [3, 2]]) == 3  # (1, 0)
assert solution.findCenter([[1, 2], [3, 2]]) == 2  # (1, 1)

# 较大规模星型图（n = 100000）
n = 100000
center = 100000
large_edges = [[center, node] if node % 2 == 0 else [node, center] for node in range(1, n)]
assert solution.findCenter(large_edges) == center
```

## 总结

- 星型图中中心节点度数为 `n - 1`、其余叶子节点度数全为 `1`，因此中心节点是任意两条边的唯一公共顶点；
- 只需检查前两条边 `edges[0]` 与 `edges[1]` 即可在严格 `O(1)` 时间与 `O(1)` 空间内定位中心，不必构建邻接表或统计全图度数；
- 编写测试时覆盖中心点在两条边中的 4 种下标组合，就能完整验证分支逻辑。
