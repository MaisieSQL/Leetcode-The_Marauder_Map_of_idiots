# 392. Is Subsequence（判断子序列）— Easy

- 日期：2026-12-22（第 6 批第 4 题）
- 档位：**引导档**——"盯着 s、从左往右扫 t、挨个扫到就是 true"的口头思路是她自己的；内外层之问答完后她说不理解、直接要了代码，定稿由 Muse 给出并跑测。
- GitHub 推送：她自己推（文件夹 `刷题日历/`）。

## 题目

判断 `s` 是否为 `t` 的子序列（删 t 中若干字符、不改变相对顺序能得到 s）。

例：`s="abc", t="ahbgdc"` → true；`s="axc", t="ahbgdc"` → false。

## 定稿代码（Muse 给出，2026-12-22 跑测全过）

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = 0                      # i = 已经在 t 里按顺序找到的 s 字符个数
        for ch in t:               # t 从左往右只扫一趟，游标不回头
            if i < len(s) and ch == s[i]:
                i += 1
        return i == len(s)
```

手推 `"abc"` / `"ahbgdc"`：扫到 a → i=1；h 跳过；b → i=2；g 跳过；d 跳过；c → i=3；i 等于 len(s)=3 → true。

## 关键点：t 的游标不能重置

她问"外层 s、内层扫 t 有什么不同"——差别在 t 的游标能不能往回走。若每找 s 的一个字符就把 t 从头搜，会造假：`s="ab", t="ba"`，'a' 在下标 1、'b' 在下标 0 都"找得到"，会误判 true；但 b 在 a 前面，正确是 false。内层搜若接着上次位置往后，就等于单趟扫。

## 复杂度

- 时间 O(|t|)，空间 O(1)。
