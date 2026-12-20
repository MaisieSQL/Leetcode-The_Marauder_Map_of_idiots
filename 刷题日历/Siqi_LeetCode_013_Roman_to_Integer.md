# 13. Roman to Integer（罗马数字转整数）

> 状态：2026-12-19 完成，一把过。减法情形的 −2×前值修正是自己想的。

## 题目

罗马数字转整数。符号表 I=1, V=5, X=10, L=50, C=100, D=500, M=1000；小数字在大数字左边表示减法（IV=4、IX=9、XL=40、XC=90、CD=400、CM=900）。

## 解法（自己的）

从左到右累加，每个符号先按面值加上；若当前符号比前一个大，说明前一个其实是减法——但它已经被加过一次，所以补上 `当前值 − 2×前值`：净效果等于把前值翻成负的、再加当前值。

```python
class Solution:
    def romanToInt(self, s: str) -> int:
        SymbolDict = {"I": 1, "V": 5, "X": 10, "L": 50, "C": 100, "D": 500, "M": 1000}
        res = SymbolDict[s[0]]
        for i in range(1, len(s)):
            if SymbolDict[s[i]] > SymbolDict[s[i - 1]]:
                num = SymbolDict[s[i]] - 2 * SymbolDict[s[i - 1]]
                res += num
            else:
                res += SymbolDict[s[i]]
        return res
```

验证：官方三例 + 六种减法组合（IV/IX/XL/XC/CD/CM）+ MMXXIV=2024 + 单字符，全过。

> 另一种等价写法：加之前先判断，当前比前一个大就减前值、否则加——本质一样，本题的「先加上、再用 −2 倍修正」同样干净。

## 复杂度

时间 O(n)，空间 O(1)（符号表固定 7 项）。
