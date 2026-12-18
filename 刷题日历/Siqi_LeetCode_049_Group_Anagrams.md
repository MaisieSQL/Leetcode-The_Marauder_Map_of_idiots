# 49. Group Anagrams（字母异位词分组）

> 状态：2026-12-17 完成，最优解自己写出。概念部分与 Gemini 讨论过（指纹 + 可哈希性），代码在本聊天独立完成。概念测验旧分 6.5/10，这次完整写全，翻案。

## 题目

把字母异位词（字母成分相同、顺序不同）分进同一组。

例：`["eat","tea","tan","ate","nat","bat"]` → `[["eat","tea","ate"],["tan","nat"],["bat"]]`。

## 思路演进（全是自己走的）

1. **set 判断**：字母集合相同就同组。被反例 `aab` vs `abb` 否掉——set 丢了**字母个数**。
2. **map/Counter 存计数**：方向对，但 Counter 本身**不可哈希，不能当 dict 的 key**（可变对象不能当钥匙）。
3. **排序钥匙** `''.join(sorted(w))`：正确可 AC，但每个词排序 O(k log k)，总账 O(n·k log k)——自己指出"排序时间复杂度就高了"。
4. **计数 tuple 钥匙（最终最优解）**：只有 26 个小写字母，用固定 26 格计数表，数完冻成 tuple 当 key。总账 O(n·k)，已达下限（每个字符至少读一次）。

> 关键概念：tuple 不能加元素、不能改；正因不可变才可哈希。流程是 **list 负责数数（可变），tuple 负责当钥匙（冻结快照）**。
> 排序 vs 计数：省的不是遍历，是遍历时每步的单价——计数每字母只做一次 O(1)，排序每字母平均被比较约 log k 次。

## 最终代码（自己写的，计数版）

```python
class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        mymap = dict()
        for i in strs:
            count = [0] * 26
            for j in i:
                count[ord(j) - ord('a')] += 1
            key = tuple(count)
            if key not in mymap:
                mymap[key] = []
            mymap[key].append(i)
        return list(mymap.values())
```

验证：官方例 + `[""]` + `["a"]` + `["aab","abb","aba"]` → `[["aab","aba"],["abb"]]`（开局的反例现在分得开）。

## 排序版（先写对的那版，留作对照）

钥匙换成 `''.join(sorted(i))`，其余结构相同。第一稿的四个 bug 已在修改中全部自己修掉：`map()` 不是 dict、`sort` 应为 `sorted` 且结果要 join、append 必须无条件执行（否则每组第一个词被扔掉）、`values()` 要加括号。

## 复杂度

计数版：时间 O(n·k)（n 个词、最长词长 k），空间 O(n·k)。前提：字符集限定 26 个小写字母；字符集无界时计数表要换装法。
