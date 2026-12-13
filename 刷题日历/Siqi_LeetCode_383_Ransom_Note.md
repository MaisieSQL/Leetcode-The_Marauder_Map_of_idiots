# LeetCode 383. Ransom Note

## 题目

Given two strings `ransomNote` and `magazine`, return `true` if `ransomNote` can be constructed by using the letters from `magazine` and `false` otherwise. Each letter in `magazine` can only be used once in `ransomNote`.

中文：用 magazine 里的字母能不能拼出 ransomNote？magazine 每个字母只能用一次。能拼返回 true，不能返回 false。

例："a"/"b" → false；"aa"/"ab" → false；"aa"/"aab" → true。

## 题意理解

- 输入：目标字符串 ransomNote、字母来源 magazine
- 输出：布尔值
- 限制：每个字母用一次，数量必须够

## 思路：两个计数 map 比数量

两个 Counter 分别数清两边每种字母的个数，逐个字母比：ransomNote 需要的数量必须小于等于 magazine 有的数量，任何一个不够就 false，全部够才 true。

触发句：**“能不能拼，两个 Counter 逐个字母比数量。”**

## 答案代码

```python
from collections import Counter

class Solution:
    def canConstruct(self, ransomNote: str, magazine: str) -> bool:
        count_r = Counter(ransomNote)
        count_m = Counter(magazine)

        for i in count_r:
            if i not in count_m or count_r[i] > count_m[i]:
                return False

        return True
```

注：`i not in count_m` 可以省，Counter 查不到返回 0，`count_r[i] > 0` 必然成立。

## 调试记录：return 的位置

第一版在循环里查到第一个通过的字母就 return True。反例 ransomNote = "ab"、magazine = "a"：'a' 通过立刻返回 True，但 'b' 还没查，magazine 里根本没有。

规则：**循环里只能提前 return False**（一个不够，全盘失败）；**True 等所有字母查完、循环结束后**再返回。

## 复杂度

- **时间 O(n + m)**：两个 Counter 各扫一遍，再逐个字母比（最多 26 种）。
- **空间 O(1)**：字母种数有上限。

## 一句话总结

两个 Counter 比数量，一个字母不够就 False，全部查完才 True。
