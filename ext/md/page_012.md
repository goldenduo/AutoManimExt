2
第一章 向量与矩阵

1.1 向量与线性组合

1 2v - 3w 是向量 v 和 w 的线性组合 cv + dw。

2 对于 v = $\begin{bmatrix} 4 \\ 1 \end{bmatrix}$ 且 w = $\begin{bmatrix} 2 \\ -1 \end{bmatrix}$，该组合为 $2\begin{bmatrix} 4 \\ 1 \end{bmatrix} - 3\begin{bmatrix} 2 \\ -1 \end{bmatrix} = \begin{bmatrix} 2 \\ 5 \end{bmatrix}$。

3 所有组合 $c\begin{bmatrix} 4 \\ 1 \end{bmatrix} + d\begin{bmatrix} 2 \\ -1 \end{bmatrix}$ 填满 xy 平面。它们生成每个 $\begin{bmatrix} x \\ y \end{bmatrix}$。

4 向量 $c\begin{bmatrix} 1 \\ 1 \\ 2 \end{bmatrix} + d\begin{bmatrix} 0 \\ 0 \\ 4 \end{bmatrix}$ 在 xyz 空间中填满一个平面。$\begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix}$ 不在该平面上。

微积分从数字 x 和函数 f(x) 开始。线性代数从向量 v、w 及其线性组合 cv + dw 开始。立即这将你带入两个或更多（可能更多）维度。但向量 v 和 w 的线性组合仅由两个基本操作构建：

乘以一个标量：3v = $3\begin{bmatrix} 2 \\ 1 \end{bmatrix} = \begin{bmatrix} 6 \\ 3 \end{bmatrix}$

相加两个同维向量 v 和 w：v + w = $\begin{bmatrix} 2 \\ 1 \end{bmatrix} + \begin{bmatrix} 4 \\ 3 \end{bmatrix} = \begin{bmatrix} 6 \\ 4 \end{bmatrix}$

这些操作共同构成向量 v 和 w 的线性组合 cv + dw：

线性组合 c = 5 且 d = -2  
$5v - 2w = 5\begin{bmatrix} 2 \\ 1 \end{bmatrix} - 2\begin{bmatrix} 4 \\ 3 \end{bmatrix} = \begin{bmatrix} 10 \\ 5 \end{bmatrix} - \begin{bmatrix} 8 \\ 6 \end{bmatrix} = \begin{bmatrix} 2 \\ -1 \end{bmatrix}$

线性组合的概念引出两个关键问题：

1 描述所有组合 cv + dw。它们填满一个平面还是直线？

2 找出数字 c 和 d，使它们产生特定组合 cv + dw = $\begin{bmatrix} 2 \\ 0 \end{bmatrix}$

我们可以在 1.1 节回答这些问题。但线性代数不限于二维空间中的两个向量。只要保持线性，问题可以更大（更多维度）和更难（更多向量）。向量将具有 m 个分量，而不是 2 个分量。我们将拥有 n 个向量 v₁, v₂, ..., vₙ，而不是 2 个向量。这些 n 个向量在 m 维空间中将成为 m×n 矩阵 A 的列：

m 行  
n 列  
m×n 矩阵  
A = $\begin{bmatrix} v_1 & v_2 & \cdots & v_n \end{bmatrix}$

让我用 A 重述这两个关键问题，然后回到 m=2 且 n=2 的情况：

1 描述所有组合 Ax = x₁v₁ + x₂v₂ + ⋯ + xₙvₙ（即矩阵 A 的列的组合）

2 找出数字 x₁ 到 xₙ，使它们产生期望输出向量 Ax = b