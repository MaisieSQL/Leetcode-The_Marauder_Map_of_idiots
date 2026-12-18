# 242. Valid Anagram（有效的字母异位词）

> 状态：2026-12-18 完成。49 的计数指纹直接迁移，只错了一个括号符号，自己改对。

## 题目

判断 `t` 是否是 `s` 的异位词（字母成分相同、顺序不同）。

例：`"anagram"/"nagaram"` → True；`"rat"/"car"` → False。

## 最终代码（自己写的）

```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        mychecklist1 = [0] * 26
        mychecklist2 = [0] * 26
        for i in s:
            mychecklist1[ord(i) - ord('a')] += 1
        for j in t:
            mychecklist2[ord(j) - ord('a')] += 1
        return mychecklist1 == mychecklist2
```

验证：官方两例 + `aab/abb` → False + `""/""` → True + `ab/a` → False，全过。

## 本题的点

- **指纹迁移**：49 的 26 格计数原样搬过来，两个字符串各造一个，比一致即可。
- **不用转 tuple**：49 转 tuple 是因为指纹要当 dict 的 key（key 必须不可变）；这里只是 `==` 比较，list 本来就能比。不可变的要求来自"当钥匙"，不来自"计数"。
- **括号教训**：`ord[i]` 写错过一次——`()` 是调用函数，`[]` 是从容器取东西。`ord` 是函数，必须 `ord(i)`。
- 长度不同不用单独处理：计数表自然对不上。（先判 `len(s) != len(t)` 提前返回也可以，是常数优化，不改复杂度。）

## 复杂度

时间 O(n)，空间 O(1)（26 格是常数，不随输入长）。

> 通用版备注：字符集无界（Unicode）时 26 格不够用，改用 Counter 比对：`Counter(s) == Counter(t)`，时间 O(n)、空间 O(n)。
