# 54 Spiral Matrix

2026-12-31 完成。定级：**半引导**——结构（四边顺序、边界收缩、停的条件）与整圈代码是她自己搭的；取列机制、range 终点 ±1 规则、残圈守卫配对、更新语句的缩进层级经点名后由她逐处改对，最终组装是她的版本（下方代码为她的原版，未改一字）。

## 她的最终代码

```python
class Solution:
    def spiralOrder(self, matrix: list[list[int]]) -> list[int]:
        top = 0
        bottom = len(matrix)-1
        left = 0
        right = len(matrix[0])-1
        res = []

        while left <= right and top <= bottom:
            for i in range(left,right+1):
                res.append(matrix[top][i])
            top += 1

            for i in range(top,bottom+1):
                res.append(matrix[i][right])
            right -= 1

            if top <= bottom:
                for i in range(right,left-1,-1):
                    res.append(matrix[bottom][i])
                bottom -=1

            if left <= right:
                for i in range(bottom,top-1,-1):
                    res.append(matrix[i][left])
                left += 1
        return res
```

验证：Muse 实测官方两例 + 单行 + 单列 + 1×1 + 2×2 + 3×2 共 8 个定向用例全过，另 500 随机矩阵对暴力模拟 0 失败。

## 复杂度

- 时间 O(m×n)：每个格子恰好访问一次。（若把 n 定义成格子总数，就是 O(n)，同一个意思；面试报 O(m×n)。）
- 空间：额外空间 O(1)（只有四个边界变量）；返回的数组本身占 O(m×n)，那是输出，不计入额外空间。

## 思路一句话

四个边界变量框住没走完的区域：沿上边从左到右、沿右边从上到下、沿下边从右到左、沿左边从下到上，每走完一条边就把那条边界向内缩一格；边界交叉时停。走行时行号钉死、列号动；走列时列号钉死、行号动。第三、四条边开走前要先确认残圈里还有行/列（top <= bottom、left <= right），否则单行、单列残圈会被重走一遍。

## 本题病因清单（按出现顺序）

1. `matrix[top, i]` 逗号下标——36 题的老错复发；取格子永远写两个方括号 `matrix[top][i]`。
2. bottom/right 出生值写成 len——下标世界的最大值是 len - 1。
3. range 右端不含：四条边一度每条都丢最后一格；±1 永远补在**终点**那头（正着走补右端 +1，反着走补下限 -1），不补起点。
4. 第三、四条边行列角色写反——走行行钉死、走列列钉死。
5. 边界更新缩进进 for 循环——更新语句住在哪一层，就执行几次；append 是每格一次住循环里，边界收缩是一边一次住循环外。（与 209「记账位置」同病。）
6. 残圈守卫配对记反过一次：问行查 top/bottom，问列查 left/right。
7. 变量名拼写 metrix 反复出现——提交前默念一遍变量名。
