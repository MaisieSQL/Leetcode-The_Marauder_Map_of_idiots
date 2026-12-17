# 36. Valid Sudoku（有效的数独）

> 状态：2026-12-16 第二遍写完，仍有 2 处错（见文末），**已列入复考清单，下次健忘时重考**。
> 验证：修正版已通过官方两例（合法棋盘 → True；左上角改成 8 的非法棋盘 → False）。

## 题目

判断一个 9×9 数独棋盘是否合法：只需验证**已填**的格子，不要求可解。规则三组：

1. 每行数字 1–9 不重复
2. 每列数字 1–9 不重复
3. 每个 3×3 宫格内数字 1–9 不重复

`'.'` 表示空格，忽略。

## 我的思路（三遍检查 + 217 的验重招）

三组规则用同一招：把一组格子收集起来，过滤掉 `'.'`，比较 `len(nums)` 与 `len(set(nums))`，不等即有重复。

- **行**：`board[i]` 本身就是一行，直接过滤验重。
- **列**：固定 j、走 i 提取一整列：`[board[i][j] for i in range(9)]`，再过滤验重。
- **宫格**：先分篮子再验重。任意格子 `(i, j)` 的宫格编号 = `(i // 3) * 3 + j // 3`（`//` 定位在哪个宫格，`%` 是宫格内部位置，本题用不上）。把非 `'.'` 格子按编号 append 进 9 个篮子，逐篮验重。篮子里是拍扁的一串数字——验重只关心有哪些数字，不关心块内位置。

## 代码（修正版）

```python
class Solution:
    def isValidSudoku(self, board: list[list[str]]) -> bool:
        for i in range(len(board)):
            nums = [x for x in board[i] if x != '.']
            if len(nums) != len(set(nums)):
                return False
        for j in range(len(board[0])):
            col = [board[i][j] for i in range(len(board))]
            nums = [x for x in col if x != '.']
            if len(nums) != len(set(nums)):
                return False
        boxes = [[] for _ in range(9)]
        for i in range(9):
            for j in range(9):
                k = (i // 3) * 3 + j // 3
                if board[i][j] != '.':
                    boxes[k].append(board[i][j])
        for b in boxes:
            if len(b) != len(set(b)):
                return False
        return True
```

## 复杂度

- 时间 O(1)：棋盘固定 81 个格子，与输入规模无关（三遍各扫一遍 81 格，常数）。
- 空间 O(1)：篮子最多装 81 个字符，常数。

## 本次的两个错（复考重点）

1. **`board[i,j]` 写错**：逗号下标是 numpy 的语法，普通二维 list 只能 `board[i][j]` 一层一层进；`board[i,j]` 会把 `(i, j)` 当 tuple 下标，报 TypeError。有意思的是同一份代码里宫格块写的是对的 `board[i][j]`——老地方滑手，新学的反而没错。
2. **结尾漏 `return True`**：三组检查全过后函数默认返回 None，被判错。规矩同 383：False 可以在循环里提前 return，True 必须等全部检查完、站在最后。

## 顺带记牢

- `boxes = [[] for _ in range(9)]` 是 9 个独立篮子；`[[]] * 9` 是同一个篮子的 9 个名字，不能用。
