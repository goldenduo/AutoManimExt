26

第 1 章：向量与矩阵

19 如果 (a, b) 是 (c, d) 的倍数，且 abcd ≠ 0，证明 (a, c) 是 (b, d) 的倍数。这非常重要；两列会落在同一条直线上。你可以先用数字来观察 a, b, c, d 之间的关系。这个问题将引出：

如果 $\begin{bmatrix} a & b \\ c & d \end{bmatrix}$ 的行是线性相关的，则其列也是线性相关的。

20 解以下方程 $S\mathbf{y} = \mathbf{b}$，其中 $s_1, s_2, s_3$ 是和矩阵 $S$ 的列：

$$
\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix}
\begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}
=
\begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}
\quad \text{和} \quad
\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix}
\begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}
=
\begin{bmatrix} 1 \\ 4 \\ 9 \end{bmatrix}.
$$

前三个奇数的和是 ______。前十个数的和是 ______。

21 解以下三个方程，求 $y_1, y_2, y_3$ 关于 $c_1, c_2, c_3$ 的表达式：

$$
S\mathbf{y} = \mathbf{c} \quad \Rightarrow \quad
\begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix}
\begin{bmatrix} y_1 \\ y_2 \\ y_3 \end{bmatrix}
=
\begin{bmatrix} c_1 \\ c_2 \\ c_3 \end{bmatrix}.
$$

将解 $\mathbf{y}$ 写成矩阵 $A$ 乘以向量 $\mathbf{c}$ 的形式。$A$ 是“逆矩阵”$S^{-1}$。$S$ 的列是线性无关还是线性相关？

22 这个方阵 $A$ 的三行是线性相关的。那么线性代数告诉我们，三列也必然是线性相关的。求一个非零向量 $\mathbf{x} \neq \mathbf{0}$，使得 $A\mathbf{x} = \mathbf{0}$：

$$
A = \begin{bmatrix} 1 & 2 & 3 \\ 3 & 5 & 6 \\ 4 & 7 & 9 \end{bmatrix}
\quad \text{行1 + 行2 = 行3} \\
\text{A 只有两个独立行} \\
\text{因此只有两个独立列}
$$

23 哪些数值 $c$ 会导致列线性相关？此时，列的一个线性组合为零。

$$
\begin{bmatrix} 1 & 1 & 0 \\ 3 & 2 & 1 \\ 7 & 4 & c \end{bmatrix}, \quad
\begin{bmatrix} 1 & 0 & c \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{bmatrix}, \quad
\begin{bmatrix} c & c & c \\ 2 & 1 & 5 \\ 3 & 3 & 6 \end{bmatrix}, \quad
\begin{bmatrix} c & 1 \\ 4 & c \end{bmatrix}
$$

24 如果列向量组合成 $A\mathbf{x} = \mathbf{0}$，那么 $A$ 的每一行都满足 $\text{row} \cdot \mathbf{x} = 0$：

$$
\text{若} \quad
\begin{bmatrix} \mathbf{a}_1 & \mathbf{a}_2 & \mathbf{a}_3 \end{bmatrix}
\begin{bmatrix} x_1 \\ x_2 \\ x_3 \end{bmatrix}
=
\begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}
\quad \text{则按行有} \quad
\begin{bmatrix} \mathbf{r}_1 \cdot \mathbf{x} \\ \mathbf{r}_2 \cdot \mathbf{x} \\ \mathbf{r}_3 \cdot \mathbf{x} \end{bmatrix}
=
\begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}.
$$

这三个行向量也位于一个平面上。为什么这个平面垂直于 $\mathbf{x}$？