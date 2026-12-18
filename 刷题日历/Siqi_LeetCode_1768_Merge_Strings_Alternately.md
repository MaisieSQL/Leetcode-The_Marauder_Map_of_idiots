# 1768. Merge Strings Alternately（交替合并字符串）

> 状态：2026-12-18 完成。双指针/交替骨架自己定的，第一版三个机械 bug 自己改对。

## 题目

从 word1 开始轮流取字符拼接；一边用完，另一边剩下的整段接末尾。

例：`"abc"/"pqr"` → `"apbqcr"`；`"ab"/"pqrs"` → `"apbqrs"`；`"abcd"/"pq"` → `"apbqcd"`。

## 最终代码（最优版，自己改的）

```python
class Solution:
    def mergeAlternately(self, word1: str, word2: str) -> str:
        final = []
        for i in range(min(len(word1), len(word2))):
            final.append(word1[i])
            final.append(word2[i])
        final.append(word1[min(len(word1), len(word2)):len(word1) + 1])
        final.append(word2[min(len(word1), len(word2)):len(word2) + 1])
        return ''.join(final)
```

第一版用字符串 `+` 拼接（逻辑同上，把 final 换成 `""` 起步、逐个 `final = final + ...`）：能过，但每拼一次复制整串，总账 O((n+m)²)；换成 list 攒 + join 只复制一遍，才是最优 O(n+m)。

验证：官方三例 + `"a"/""` + `""/"xyz"`，全过。

## 第一版的三个 bug

1. `final + word1[i]` 算完不接住——字符串不可变，`+` 的结果必须赋值装回（`final = final + ...` 或 `+=`）。
2. 忘了 return。
3. 尾巴切片从 `min+1` 起，错位一格丢字符；且 word2 的尾巴结尾误抄成 `len(word1)`。切片结尾可以省略（`word[m:]` 到末尾），写了 `len+1` 也无害（切片自动截断）。

## 备注

- 字符串不可变家族再添一员：str 和 tuple 一样不能原地加元素。攒字符串的正道是 **list append + `''.join()`**（本题的 `+` 拼法能过，但每拼一次新建一个字符串，总账偏贵；面试版用 list+join）。
- 骨架是双指针的单指针写法：i 同步走两边到短边长度，再各接尾巴。

## 复杂度

时间 O(n+m)，空间 O(n+m)（输出本身的长度）。
