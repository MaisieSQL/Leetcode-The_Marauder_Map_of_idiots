# 205. Isomorphic Strings（同构字符串）

> 状态：2026-12-18 完成。290 的位置签名法原样迁移；第一版栽在赋值覆盖上，自己改对。

## 题目

判断 s、t 是否同构：字符一一映射（同字符同映射、不同字符不撞车），顺序不变。

例：`"egg"/"add"` → True；`"foo"/"bar"` → False；`"paper"/"title"` → True。

## 解法（290 迁移）

和 290 是同一道题：290 是"字母↔单词"，205 是"字符↔字符"。两边各建"元素 → 全部位置列表"，比 values 序列。

```python
from collections import defaultdict

class Solution:
    def isIsomorphic(self, s: str, t: str) -> bool:
        spattern = defaultdict(list)
        tpattern = defaultdict(list)
        for i in range(len(s)):
            spattern[s[i]].append(i)
        for j in range(len(t)):
            tpattern[t[j]].append(j)
        if len(s) != len(t):
            return False
        return list(spattern.values()) == list(tpattern.values())
```

验证：官方三例 + 反例 `"abcaab"/"xyzyxy"` → False + 500 组随机对暴力，全过。

## 本题的坑（重点）

第一版写的是 `spattern[s[i]] = i`——**赋值是覆盖**，每个字符只留下最后一次的位置，中间位置全被冲掉。官方三例碰巧全过，但 `"abcaab"/"xyzyxy"` 被误判 True：第 3 位属于哪一组，恰恰藏在被冲掉的中间位置里。

> 老规矩重申（1 号就学过）：`d[k] = v` 是覆盖；要收一串东西必须 `.append`。"最后位置签名"不等于"位置结构签名"。

## 复杂度

时间 O(n)，空间 O(n)。
