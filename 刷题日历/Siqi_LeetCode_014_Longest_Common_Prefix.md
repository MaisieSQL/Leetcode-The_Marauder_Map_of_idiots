# 14. Longest Common Prefix

## 题目要点

给一组字符串，找所有字符串共同的最长前缀；没有就返回空字符串。例：["flower","flow","flight"] → "fl"；["dog","racecar","car"] → ""。

## 思路（逐列竖着看——她的方向）

以 strs[0] 为标尺：外层按列 j 推进，内层检查每个字符串的第 j 个字符是否都与 strs[0][j] 相同；任何一个对不上、或某个字符串短到没有第 j 列，公共前缀就到此为止，返回 strs[0][:j]；全部走完则返回 strs[0] 本人。

## 代码（她的最终版）

```python
class Solution:
    def longestCommonPrefix(self, strs: list[str]) -> str:
        for i in range(len(strs[0])):
            for j in range(len(strs)):
                if i >= len(strs[j]) or strs[0][i] != strs[j][i]:
                    return strs[0][:i]
        return strs[0]
```

验证：官方两例 + ["flower","flow"]、["ab","a"]、空串、单元素、全相同等 9 组 + 300 组随机与暴力对拍，全过。

## 卡点

第一版把防护条件写反了两处：① 顺序——`or` 从左往右求值，取字符写在长度检查前面，短字符串会先越界崩（IndexError），长度检查必须写在前面靠短路护住取字符；② 差一位——长度为 L 的字符串最大合法下标是 L−1，i == L 已越界，条件须是 `i >= len(strs[j])` 而非 `>`。经指出后一轮改对。

## 复杂度（她自己报的）

时间 O(m × n)：n 是字符串个数，m 是列数上限（最短字符串的长度，走到它就停）；空间 O(1)（额外只用两个下标变量）。
