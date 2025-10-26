4
第 1 章 向量与矩阵

**列方式、行方式、矩阵方式**

列方式  
线性组合  
$$ c \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} + d \begin{bmatrix} w_1 \\ w_2 \end{bmatrix} = \begin{bmatrix} b_1 \\ b_2 \end{bmatrix} $$

行方式  
两个关于 $c$ 和 $d$ 的方程  
$$ v_1 c + w_1 d = b_1 $$  
$$ v_2 c + w_2 d = b_2 $$

矩阵方式  
2×2 矩阵  
$$ \begin{bmatrix} v_1 & w_1 \\ v_2 & w_2 \end{bmatrix} \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} b_1 \\ b_2 \end{bmatrix} $$

如果向量 $\mathbf{v}$ 和 $\mathbf{w}$ 以及零向量 $\mathbf{0}$ 不在同一条直线上，则存在唯一解 $c, d$。此时，$\mathbf{v}$ 和 $\mathbf{w}$ 的线性组合恰好填满 $xy$ 平面。向量 $\mathbf{v}$ 和 $\mathbf{w}$ 是“线性无关”的。2×2 矩阵 $A = [\mathbf{v} \quad \mathbf{w}]$ 是“可逆的”。

**消元法会失败吗？**

消元法仅当方程本身无解时才会失败。这种情况发生在向量 $\mathbf{v}$ 和 $\mathbf{w}$ 位于通过原点 $(0,0)$ 的同一条直线上。此时这些向量不是独立的。

原因很明确：所有 $\mathbf{v}$ 和 $\mathbf{w}$ 的组合将落在那条直线上。如果目标向量 $\mathbf{b}$ 不在该直线上，则方程 $c\mathbf{v} + d\mathbf{w} = \mathbf{b}$ 无解：

**示例**  
$$ \mathbf{v} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} \quad \mathbf{w} = \begin{bmatrix} 3 \\ 6 \end{bmatrix} \quad \mathbf{b} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} \quad \begin{aligned} 1c + 3d &= 1 \\ 2c + 6d &= 0 \end{aligned} $$

这两个方程无法求解。为消去第二个方程中的 2，我们将第一个方程乘以 2。然后消元法从第二个方程减去 $2c + 6d = 2$，得到 $2c + 6d = 0$。结果是 $0 = -2$：不可能！我们不仅消去了 $c$，还消去了 $d$。

由于 $\mathbf{v}$ 和 $\mathbf{w}$ 在同一条直线上，它们的线性组合只能填满这条直线，而不能填满整个平面。当 $\mathbf{b}$ 不在这条直线上时，没有任何组合能等于 $\mathbf{b}$。原始向量 $\mathbf{v}$ 和 $\mathbf{w}$ 是“线性相关”的，因为 $\mathbf{w} = 3\mathbf{v}$。

在二维空间中，两个**独立**向量 $\mathbf{v}$ 和 $\mathbf{w}$ 的线性组合可以生成该平面内的任何向量 $\mathbf{b}$。此时这些方程有解：

2 个方程  
$$ c\mathbf{v} + d\mathbf{w} = \mathbf{b} \quad \Rightarrow \quad \begin{cases} c v_1 + d w_1 = b_1 \\ c v_2 + d w_2 = b_2 \end{cases} $$

2 个未知数

**总结**  
组合 $c\mathbf{v} + d\mathbf{w}$ 填满 $x$-$y$ 平面，除非 $\mathbf{v}$ 与 $\mathbf{w}$ 共线。

**重要提示**  
这里有一个不同的例子，其中消元法似乎陷入困境。但我们很容易修正这个问题并继续前进：

$$ c \begin{bmatrix} 0 \\ 1 \end{bmatrix} + d \begin{bmatrix} 2 \\ 3 \end{bmatrix} = \begin{bmatrix} 2 \\ 7 \end{bmatrix} \quad \text{或} \quad \begin{aligned} 0 + 2d &= 2 \\ c + 3d &= 7 \end{aligned} $$

这个零看起来很危险。但只需交换方程即可求出 $d$ 和 $c$：

$$ \begin{aligned} c + 3d &= 7 \\ 0 + 2d &= 2 \end{aligned} \quad \text{导致} \quad d = 1 \quad \text{且} \quad c = 4 $$