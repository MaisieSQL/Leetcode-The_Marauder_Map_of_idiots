# 48 Rotate Image

2026-12-31 完成。定级：**半引导**——两步翻折合成旋转的整体结构是她自己提出的，纸上还独立推出了反对角线翻法且结果正确；交换机制因她忘了 344 由 Muse 当场复教，n-1-j、赋值≠交换、合成方向的两个开关经点名，最终由她把两个代码块对调收官（下方代码为她的原版，未改一字）。

## 她的最终代码

```python
class Solution:
    def rotate(self, matrix: list[list[int]]) -> None:
        """
        Do not return anything, modify matrix in-place instead.
        """
        for i in range(len(matrix)):
            for j in range(len(matrix[0])):
                if i > j:
                    matrix[i][j],matrix[j][i] = matrix[j][i],matrix[i][j]

        for i in range(len(matrix)):

            for j in range(len(matrix[0])//2):

                matrix[i][j],matrix[i][len(matrix[0])-1-j] = matrix[i][len(matrix[0])-1-j],matrix[i][j]
```

验证：Muse 实测官方 3×3、官方 4×4、1×1、2×2 全过，另 500 随机方阵对参考实现 0 失败。

## 复杂度

- 时间 O(n²)：每个格子被交换常数次。
- 空间 O(1)：原地交换，无额外数组。

## 思路一句话

顺时针 90 度 = 先沿主对角线转置，再逐行左右翻。两步的顺序和翻的方向共同决定合成方向：左右翻 + 主对角线转置（她最初的顺序）叠出来的是逆时针。她在纸上独立验证了另一条等价路：左右翻 + 反对角线翻 = 顺时针。

## 本题病因清单

1. 开题时忘了 344 的交换机制（344 原定级独立）——已记入复考队列尾。
2. `len(matrix[0]//2)`：//2 落在了行（list）身上，应落在长度上。
3. 镜面伙伴下标写成 len-j，越界——len 与 len-1 的老毛病（54 同日两次）；且第一次只改了等号右边（读地址），左边（写地址）没改，交换语句里同一公式出现两次要两边一起改。
4. 转置第一稿写成单向赋值 `matrix[i][j] = matrix[j][i]`——赋值不是交换，被盖掉的值直接丢失（结果矩阵变对称、元素蒸发）。
5. 脑中想的是反对角线、代码写的是主对角线——想与写没对上号（与 56「知道 >= 却写 <」同属落笔对齐问题）。
6. 曾加 `return matrix`：题面模板原话 "Do not return anything, modify matrix in-place instead"，函数签名 -> None；实测 return 不影响判题（判题只看原地结果），删它是守题面规矩。
