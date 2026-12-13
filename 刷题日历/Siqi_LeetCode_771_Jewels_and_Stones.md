# LeetCode 771. Jewels and Stones

## 题目

You're given strings `jewels` representing the types of stones that are jewels, and `stones` representing the stones you have. Each character in `stones` is a type of stone you have. You want to know how many of the stones you have are also jewels. Letters are case sensitive, so `"a"` is considered a different type of stone from `"A"`.

中文：`jewels` 列出哪些字母是宝石，`stones` 是你拥有的石头。数一数 stones 里有多少个是宝石。大小写敏感，'a' 和 'A' 是两种石头。

例：jewels = "aA"，stones = "aAAbbbb" → 3。jewels = "z"，stones = "ZZ" → 0。

## 题意理解

- 输入：宝石类型字符串 jewels（字母不重复）、石头字符串 stones
- 输出：stones 中属于宝石的个数
- 限制：大小写敏感

## 思路：计数 map

先把 stones 按字母计数，再扫 jewels，把每种宝石的数量加起来。jewels 里字母不重复，不会重复加。

计数用 `collections.Counter` 一步完成：`Counter("aAAbbbb")` → `{'a':1, 'A':2, 'b':4}`。Counter 查不存在的字母返回 0 不报错。

触发句：**“数每种有几个，用 Counter；再按宝石清单加总。”**

## 答案代码

```python
from collections import Counter

class Solution:
    def numJewelsInStones(self, jewels: str, stones: str) -> int:
        count = Counter(stones)
        res = 0
        for i in jewels:
            if i in count:
                res += count[i]
        return res
```

注：`if i in count` 可以省（Counter 缺失返回 0），但留着对普通 dict 是好习惯。

## 复杂度

- **时间 O(n + m)**：数 stones 一遍，扫 jewels 一遍。
- **空间 O(k)**：k 是 stones 里不同字母的种数，最多 52。

## 易错点

1. **大小写敏感**：'z' 和 'Z' 不是同一种，jewels = "z"、stones = "ZZ" 答案是 0。
2. **enumerate 不是包**：它是内置函数，循环时同时给下标和值 `for i, ch in enumerate(s)`，不用 import；只需要值时 `for ch in s` 就够。一步成计数字典的是 `collections.Counter`。

## 一句话总结

Counter 数清每种石头有几个，再按宝石清单加总。
