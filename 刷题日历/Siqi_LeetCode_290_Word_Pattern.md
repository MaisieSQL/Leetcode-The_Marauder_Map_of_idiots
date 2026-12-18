# 290. Word Pattern（单词规律）

> 状态：2026-12-18 完成。解法是自己的：先想到数次数，被反例否掉后自己改出"存位置结构"的签名法。

## 题目

pattern 的字母与 s 的单词一一对应（同字母同词、不同字母不同词）时返回 True。

例：`"abba"/"dog cat cat dog"` → True；`"abba"/"dog dog dog dog"` → False。

## 思路演进

1. **数次数（被否）**：字母出现次数 vs 单词出现次数比对。反例 `"aabb"/"dog cat cat dog"`：次数全对得上，答案却是 False——**次数丢了位置结构**（哪几个位置同组）。同理 Counter 也不能用，它存的正是次数。
2. **位置签名（最终解，自己想的）**：每个字母挂它出现的位置列表，每个单词也挂位置列表；两套分组（按首次出现顺序排列的位置列表序列）完全一致，就是一一对应。

## 最终代码（自己写的）

```python
from collections import defaultdict

class Solution:
    def wordPattern(self, pattern: str, s: str) -> bool:
        patternmap = defaultdict(list)
        for i in range(len(pattern)):
            patternmap[pattern[i]].append(i)
        slist = list(s.split())
        smap = defaultdict(list)
        for j in range(len(slist)):
            smap[slist[j]].append(j)
        if len(pattern) != len(slist):
            return False
        return list(patternmap.values()) == list(smap.values())
```

验证：官方四例 + 反例 `aabb` → False + 长度不符 → False + `"aba"/"dog cat dog"` → True，全过。（长度检查放前面更利落，放后面不影响对错，分组比对本身也能判出来。）

## 踩过的机械坑

- `for i in pattern` 时 i 是字母不是下标，`pattern[i]` 报 TypeError——要下标就用 `range(len(...))` 或 `enumerate`（下标+元素一起）。
- `defaultdict` 要导入：`from collections import defaultdict`（不是注释掉的 Counter 那行）。

## 复杂度

时间 O(n)，空间 O(n)（n 为 pattern 长度/单词数）。

> 另一条标准解法：双向 dict 逐位查映射（字母→单词、单词→字母各一张），和 205 Isomorphic Strings 是同一道题的两种皮肤。
