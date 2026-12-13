---
lang: en
author: SnailTowardThesun
title: "LeetCode No.1096: Brace Expansion II"
categories: LeetCode
tags: [Hard, String, Stack]
---

> The essence of brace expansion is "context stack + two operations": concatenation forms a Cartesian product, and commas form a union. This exact model underpins shell globs, JSON templates, and DSL parsers.

{% raw %}

## Problem

LeetCode 1096. Brace Expansion II

Difficulty: **Hard**

Given an expression `expression`:

- Adjacent letters or expressions outside braces are **concatenated in order**;
- Options separated by commas inside braces represent a **logical OR** (union, pick one);
- Braces may be **nested** arbitrarily.

Return a list of all possible strings represented by the expression, sorted in **lexicographical order** with **no duplicates**.

### Examples

```
Example 1:
Input: expression = "{a,b}{c,{d,e}}"
Output: ["ac","ad","ae","bc","bd","be"]

Example 2:
Input: expression = "{{a,z},a{b,c},{ab,z}}"
Output: ["a","ab","ac","z"]
Explanation: Deduplicated and sorted lexicographically.
```

## Approach

### Two Operations: Product and Union

Understanding the two operations is the key to solving this problem:

- **Concatenation** (adjacent elements outside or across braces, like `ab` or `{a,b}c`) = **Cartesian product**: append every string on the right to every string on the left.
- **Commas inside braces** (like `{a,b,c}`) = **Union**: choose any one of the branches.

These two operations alternate across nested scopes—an ideal fit for a stack.

### Saving Context with a Stack

Maintain two sets:

```
res = union accumulated so far for the current comma-separated level
cur = current concatenation product set being built
```

Use a stack to save `(res, cur)` before entering each `{`.

Process each character as follows:

1. **Letter `c`**: append `c` to every string in `cur` (concatenation updates the current product).
2. **`,`**: the current concatenation group finishes; merge `cur` into `res` and reset `cur` to `{""}` so the next option starts from the empty string.
3. **`{`**: push the current `(res, cur)` onto the stack, then reset both `res` and `cur` to start parsing the inner brace level.
4. **`}`**:
   - Compute `res ∪ cur` to obtain all candidates `sub_arr` inside the braces;
   - Pop the outer `(res, cur)` from the stack;
   - Set `cur = outer_cur × sub_arr` (Cartesian product, because the entire brace group acts as a single concatenated factor appended to the outer `cur`).

After scanning the whole expression, merge the remaining `cur` into `res` and sort the result.

Using `unordered_set<string>` automatically removes duplicates, and a final `sort` guarantees lexicographical order.

### Walkthrough of Example 1: `{a,b}{c,{d,e}}`

| Step | Char | Action | res | cur |
|------|------|--------|-----|-----|
| 1 | `{` | push({}, {""}), reset | {} | {""} |
| 2 | `a` | append `a` to `cur` | {} | {"a"} |
| 3 | `,` | merge `cur` into `res`, reset `cur` | {"a"} | {""} |
| 4 | `b` | append `b` to `cur` | {"a"} | {"b"} |
| 5 | `}` | `sub_arr={a,b}`, pop, `cur = outer_cur × sub` | {} | {"a","b"} |
| 6 | `{` | push({}, {a,b}), reset | {} | {""} |
| 7 | `c` | append `c` to `cur` | {} | {"c"} |
| 8 | `,` | merge `cur` into `res`, reset `cur` | {"c"} | {""} |
| 9 | `{` | push({c}, {""}), reset | {} | {""} |
| 10 | `d` | append `d` to `cur` | {} | {"d"} |
| 11 | `,` | merge `cur` into `res`, reset `cur` | {"d"} | {""} |
| 12 | `e` | append `e` to `cur` | {"d"} | {"e"} |
| 13 | `}` | `sub_arr={d,e}`, pop, `cur = outer_cur × sub` | {} | {"d","e"} |
| 14 | `}` | `sub_arr={c,d,e}`, pop, `cur = outer_cur × sub` | {} | {"ac","ad","ae","bc","bd","be"} |

Merging the final `cur` into `res` and sorting yields `["ac","ad","ae","bc","bd","be"]`, matching Example 1.

### Complexity Analysis

- **Time Complexity**: proportional to the size of the output set (exponential in the worst case, well within limits for this problem's constraints).
- **Space Complexity**: proportional to the size of the output set.

## Implementation

```cpp
class Solution {
public:
    vector<string> braceExpansionII(string expression) {
        using SET = unordered_set<string>;
        // Stack entry: (union res before current '{', concatenation product cur)
        stack<pair<SET, SET>> container;
        SET res;
        SET cur{""};

        for (auto ch : expression) {
            if (ch >= 'a' && ch <= 'z') {
                // Concatenation: append this letter to every string in cur
                SET tmp;
                for (auto s : cur) tmp.insert(s + ch);
                cur = tmp;
            } else if (ch == ',') {
                // Comma: end current product group and merge cur into res
                res.insert(cur.begin(), cur.end());
                cur = {""};
            } else if (ch == '{') {
                // Save context and enter the inner brace level
                container.emplace(std::move(res), std::move(cur));
                res = {};
                cur = {""};
            } else if (ch == '}') {
                // All candidates inside braces = res ∪ cur
                res.insert(cur.begin(), cur.end());
                auto sub_arr = std::move(res);

                // Restore outer context
                res = container.top().first;
                cur = container.top().second;
                container.pop();

                // Whole brace group acts as a concatenated factor: cur = outer cur × sub_arr
                SET tmp;
                for (auto i : cur)
                    for (auto j : sub_arr)
                        tmp.insert(i + j);
                cur = tmp;
            }
        }

        // Merge the final cur group into res
        res.insert(cur.begin(), cur.end());

        vector<string> ret(res.begin(), res.end());
        sort(ret.begin(), ret.end());
        return ret;
    }
};
```

### Code Walkthrough

- Initializing `cur` to `{""}` rather than the empty set is crucial—concatenation needs an empty string seed to grow from, otherwise the first letter has nothing to append to.
- The `}` branch is the centerpiece: all candidates inside the braces are unioned (`res ∪ cur`) first, then combined via Cartesian product with the outer `cur`, reflecting that a brace group behaves as one factor in a product.
- `unordered_set` handles deduplication automatically, and `sort` turns the unordered set into lexicographically sorted output.

## Test Cases

```cpp
TEST(Daily, 1096) {
    Solution s;

    // Example 1: nested braces
    auto ret = s.braceExpansionII("{a,b}{c,{d,e}}");
    EXPECT_EQ(ret, vector<string>({"ac", "ad", "ae", "bc", "bd", "be"}));

    // Example 2: deduplication and lexicographical order
    EXPECT_EQ(s.braceExpansionII("{{a,z},a{b,c},{ab,z}}"),
              vector<string>({"a", "ab", "ac", "z"}));

    // Simple concatenation
    EXPECT_EQ(s.braceExpansionII("a{b,c}"), vector<string>({"ab", "ac"}));

    // Nested braces
    EXPECT_EQ(s.braceExpansionII("{x{a,b}}"), vector<string>({"xa", "xb"}));
}
```

## Summary

LeetCode 1096 is a comprehensive problem in the brace-expansion family whose challenge lies not in the stack itself, but in **separating the semantics of the two operators**: adjacency is product, and commas inside braces are union. Remember three rules: (1) initialize `cur` to `{""}` so strings can grow; (2) `,` performs union (merge `cur` into `res`) while letters perform product (append to `cur`); (3) `}` treats the whole brace group as a single factor and takes its Cartesian product with the outer `cur`. This "`res` for union, `cur` for product, stack for context" trio transfers cleanly to expression evaluators and template engines.

{% endraw %}
