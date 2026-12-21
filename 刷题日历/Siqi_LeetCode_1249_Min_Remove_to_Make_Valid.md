# 1249. Minimum Remove to Make Valid Parentheses

## 题目要点

给由括号和字母组成的字符串 s，只能删括号、不能删字母，删最少数量使括号合法，返回任意一个合法结果。例："lee(t(c)o)de)" → "lee(t(c)o)de"；"a)b(c)d" → "ab(c)d"；"))((" → ""。

「最少」的定义：只有配不上对的括号必删——左边没有空闲 ( 的 )、扫完后仍没配上的 (；能配对的全留。

## 思路

她的起点：用 count 从左往右扫，( 加一、) 减一。升级点：count 只报数不报位置，删的时候找不到人——把计数器换成**存下标的栈**，栈的大小就是 count，还顺手记住每个 ( 在哪。另设一个 set 当删除名单，两个容器各干一件事：

1. 扫一遍：( → 下标压栈；) → 栈非空就 pop 配对，栈空则该下标进删除名单；
2. 扫完：栈里剩下的 ( 下标全部转入删除名单；
3. 第二遍：下标不在删除名单里的字符依次拼起来。

## 代码（她的最终版）

```python
class Solution:
    def minRemoveToMakeValid(self, s: str) -> str:
        stack = []
        remove = set()
        res = []
        for i in range(len(s)):
            if s[i] == "(":
                stack.append(i)
            elif s[i] == ")":
                if stack:
                    stack.pop()
                else:
                    remove.add(i)
        remove.update(stack)
        for j in range(len(s)):
            if j not in remove:
                res.append(s[j])
        return ''.join(res)
```

验证：官方三例 + 边界 7 组 + 500 组随机（校验合法性、删除数最少、字母序列不变），全过。

## 卡点（五版迭代）

1. v1：栈里压的是字符不是下标；空栈直接 pop 崩；最后拼的是下标数字；
2. v2：只改了存下标，其余未动，仍崩；
3. v3：把没配上的 ) 也 append 进栈——两个容器混成一个（栈只装等配对的 (，删除名单单独一个 set）；
4. v4：容器分开了，但两个独立 if 连写：) 先在第一支 pop 成功、把栈掏空，第二支紧接着又判「栈空」成立，同一个 ) 被处理两次（既配对又被删）——**分支互斥必须用 elif，独立 if 不是二选一**；
5. v5：改 elif 链，全过。

## 复杂度（最优）

时间 O(n)：两遍扫描，每字符 O(1)；读完每个字符是下限，不可能更快。空间 O(n)：栈与删除名单最坏各存 n 个下标。
