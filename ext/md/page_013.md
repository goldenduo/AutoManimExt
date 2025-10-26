## 1.1. 向量与线性组合

### 线性组合 $cv + dw$

从基础开始。在二维空间中，一个向量 $\mathbf{v}$ 有两个分量。要画出 $\mathbf{v}$ 和 $-\mathbf{v}$，请使用从零向量开始的箭头：

$$
\mathbf{v} = \begin{bmatrix} 2 \\ 1 \end{bmatrix}, \quad -\mathbf{v} = \begin{bmatrix} -2 \\ -1 \end{bmatrix}, \quad \mathbf{w} = \begin{bmatrix} 2 \\ -1 \end{bmatrix}, \quad \mathbf{v} + \mathbf{w} = \begin{bmatrix} 4 \\ 0 \end{bmatrix} = \mathbf{w} + \mathbf{v}
$$

向量 $c\mathbf{v}$（对所有数 $c$）在 $xy$ 平面上填满一条无限长的直线。如果 $\mathbf{w}$ 不在这条直线上，则向量 $d\mathbf{w}$ 会填满第二条直线。我们的目标是观察线性组合 $c\mathbf{v} + d\mathbf{w}$ 如何填满整个平面。将 $\mathbf{v}$ 直线和 $\mathbf{w}$ 直线上的点结合起来，可以得到平面上的所有点。

这里有四种不同的线性组合——我们可以选择任意数 $c$ 和 $d$：

- $1\mathbf{v} + 1\mathbf{w} =$ 向量之和
- $1\mathbf{v} - 1\mathbf{w} =$ 向量之差
- $0\mathbf{v} + 0\mathbf{w} =$ 零向量
- $c\mathbf{v} + 0\mathbf{w} =$ 沿着 $\mathbf{v}$ 方向的向量 $c\mathbf{v}$

---

### 解两个方程

线性代数经常提供“图像”或“计算”的选择。图像可以从 $\mathbf{v} + \mathbf{w}$ 和 $\mathbf{w} + \mathbf{v}$（它们相等）开始。另一个重要的向量是 $\mathbf{w} - \mathbf{v}$，它沿着 $\mathbf{v}$ 的反方向。前言中有一张包含更多组合的图片——从填满一个平面开始。但如果我们希望找到特定的向量，如 $c\mathbf{v} + d\mathbf{w} = \begin{bmatrix} 8 \\ 2 \end{bmatrix}$，最好计算出确切的 $c$ 和 $d$ 数值。以下是两种写这个问题的方法：

```text
Solve   c [2] + d [2] = [8].    This means   2c + 2d = 8
        [1]   [-1]   [2]              c - d = 2
```

解题规则简单但严格。我们可以用非零数乘方程，也可以用一个方程减去另一个方程。经验告诉我们，关键是让等式左边出现零。一个零就足够了！

$\frac{1}{2}(\text{方程 1})$ 是 $c + d = 4$

减去这个式子从方程 2：

$$
\begin{aligned}
&2c + 2d = 8 \\
-&c - d = 2 \\
\hline
&0c - 2d = -2
\end{aligned}
$$

然后 $c$ 被消去。

第二个方程给出 $d = 1$。向上推，第一个方程变为 $2c + 2 = 8$。其解为 $c = 3$。这个组合是正确的：

$$
3 \begin{bmatrix} 2 \\ 1 \end{bmatrix} + 1 \begin{bmatrix} 2 \\ -1 \end{bmatrix} = \begin{bmatrix} 8 \\ 2 \end{bmatrix}
$$

矩阵形式为：

$$
\begin{bmatrix} 2 & 2 \\ 1 & -1 \end{bmatrix}
\begin{bmatrix} 3 \\ 1 \end{bmatrix}
=
\begin{bmatrix} 8 \\ 2 \end{bmatrix}
$$