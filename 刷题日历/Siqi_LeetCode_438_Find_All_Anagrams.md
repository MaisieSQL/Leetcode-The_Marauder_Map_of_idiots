# 438. Find All Anagrams in a String（找到字符串中所有字母异位词）

**日期**：2026-12-29
**档位**：半引导档（结构全是她自己的——定长毛毛虫、命中不重置；两处 bug 点名后她一轮改对）
**状态**：本地全套验证通过（7 定向 + 500 随机对暴力，0 失败）；LeetCode 提交未确认
**累计**：39；第 8 批 4/5（余 56）
**链条**：定长毛毛虫·双账本链 242 → 49 → 567 → 438（本链收官环）

## 题目（她本人复述）

给 s 和 p，找 s 里所有能凑成 p 的排列的窗口，返回这些窗口**起始下标**组成的列表。
（anagram = 字母异位词 = 同些字母、同个数、顺序随便，就是 567 的 permutation 换了个名字。）

## 与 567 的关系（她自己提出：438 是 567 的 follow-up）

- 同一只**定长**毛毛虫、同样双账本（need = Counter(p)，blank = 窗口账本）。
- 区别只在收尾：567 命中第一个就 return True 收工；438 **不收工**，扫到底，命中一个收一个下标。
- **438 命中后不许重置、不许跳步**：命中会重叠（s="abab"，p="ab" → [0,1,2]，三个窗口叠着）。重置或跳步会把中间的命中吃掉。她在写代码前自己先提出了这一点。

## 最终代码（她的版本）

```python
from collections import Counter
class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        pmap = Counter(p)
        newmap = Counter()
        left = 0
        res = []
        for right in range(len(s)):
            newmap[s[right]] += 1
            while right-left+1 > len(p):
                newmap[s[left]] -= 1
                left += 1
            if right-left+1 == len(p) and newmap == pmap:
                res.append(left)
        return res
```

## 本题病因（两处，各一轮改对）

1. **给函数调用赋值**：v1 写 `newmap.get(s[right],0) += 1`，Python 语法不认。Counter 缺键自动当 0，直接 `newmap[s[right]] += 1` 即可。（424 教训的另一半：普通 dict 这样写会 KeyError，Counter 不会。）
2. **踢人顺序反了**：v1 先 `left += 1` 再减 `s[left]`，减掉的是留下来的人，出门的人还留在账上——1004「退款盯出门的人」复发。证据：只修语法时官方例返回 [0,3,4,5]（应 [0,6]），"abab" 返回 [0,2]，重叠命中正中被吃。改成先减 s[left]、再 left += 1，全通。

## 复杂度

- 时间 O(len(s))：right 走一遍，每步比账是常数（字母表 ≤26 有界；严格说是 O(26) 每步，面试口径 O(n)）。
- 空间 O(1)：两个 Counter 最多 26 个键 + 结果列表（结果不算额外空间的惯例口径下）。

## 一句话记忆

567 的 follow-up：同一只定长毛毛虫，命中不收工、不重置、不跳步——记下 left，滑一格，继续比账。
