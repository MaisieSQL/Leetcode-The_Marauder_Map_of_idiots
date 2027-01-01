# 682 Baseball Game

- 日期：2027-01-01（13:25 开题，13:41 验证通过，用时 16 分钟）
- 定级：**半引导**
- 链条：栈 chain 第 1 题（682 → 20 → 155）

## 她的复述（原文要点）

operations 是一个 list，里面有数字有符号。加号代表前面两个数字求和，D 代表前面一个数字乘以二，C 代表前面一个数字 delete，最后把所有数字求和给出答案。

## 结构三问（她的答案）

1. 驱动循环：for loop 遍历整个 list。
2. 容器：一个新 stack（temp），只在尾巴进出。最后统一 sum。
3. 答案更新：全部处理完后对 stack 求和。

结构阶段她先把 D 和 C 记串（说"遇到 D 就 pop"），随即自纠：**C 才是 pop，D 是看栈顶、翻倍、再 push**。

## 她的最终代码（原文）

```python
class Solution:
    def calPoints(self, operations: list[str]) -> int:
        temp = []
        for i in range(len(operations)):
            if operations[i] == "D":
                temp.append(int(temp[-1]*2))
            elif operations[i] == "C":
                temp.pop()
            elif operations[i] == "+":
                temp.append(int(temp[-1])+int(temp[-2]))
            else:
                temp.append(int(operations[i]))
        return sum(temp)
```

## 错误链（5 版）

1. **v1**：else 把字符串原样推进栈（没转 int），sum 报 TypeError；"+" 加的是 operations[i-1]+operations[i-2]——**加错账本**（操作单 ≠ 成绩单）。
2. **v2**：else 的 int 修对；"+" 仍读 operations，int("D") 报 ValueError。
3. **v3**：账本换成 temp，但用 temp[i-1]、temp[i-2] 够栈顶——C pop 后 temp 比 i 短，IndexError。
4. **v4**：temp[i]+temp[i-1]，仍用 i，IndexError。
5. **v5**：temp[-1]+temp[-2]，通过。

## 验证

官方 3 例（30 / 27 / 0）全过；随机生成合法操作序列 500 例与参考实现对照，0 失败。

## 这道题钉住的规矩

- **账本分清**：operations 是题目给的操作单，temp 才是自己的成绩单；"+"、"D" 读的永远是成绩单。
- **栈顶从尾巴数**：-1 是最后一个，-2 是倒数第二个；栈分支里不许出现循环下标 i——i 数的是操作单的步数，pop 之后两边长度就脱钩了。
- 数字进栈先转 int：operations 里的数字是字符串，"5"*2 = "55" 这种错不会报错、只会算错。
- isdigit 的坑："-2".isdigit() 是 False，负数会漏；三个符号逐个比对、其余走 else 最稳。
