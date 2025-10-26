# 1 向量与矩阵

## 1.1 向量与线性组合

## 1.2 从点积求长度与夹角

## 1.3 矩阵及其列空间

## 1.4 矩阵乘法 AB 和 CR

线性代数研究的是向量 $v$ 和矩阵 $A$。它们是我们可以进行加减和乘法运算的基本对象（前提是它们的维度匹配）。第一个向量 $v$ 有两个分量：$v_1 = 2$，$v_2 = 4$。向量 $w$ 也是二维的。

$$
v = \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} = \begin{bmatrix} 2 \\ 4 \end{bmatrix} \quad w = \begin{bmatrix} w_1 \\ w_2 \end{bmatrix} = \begin{bmatrix} 1 \\ 3 \end{bmatrix} \quad v + w = \begin{bmatrix} 3 \\ 7 \end{bmatrix}
$$

$v$ 和 $w$ 的线性组合是形如 $cv + dw$ 的向量，其中 $c$ 和 $d$ 是任意实数：

线性组合：
$$
c \begin{bmatrix} 2 \\ 4 \end{bmatrix} + d \begin{bmatrix} 1 \\ 3 \end{bmatrix} = \begin{bmatrix} 2c + 1d \\ 4c + 3d \end{bmatrix}
$$
填满 $xy$ 平面

向量 $w$ 的长度为 $\|w\| = \sqrt{10}$，即 $w_1^2 + w_2^2 = 1 + 9$ 的平方根。$v$ 与 $w$ 的点积为 $v \cdot w = v_1 w_1 + v_2 w_2 = (2)(1) + (4)(3) = 14$。在第 1.2 节中，$v \cdot w$ 将揭示这两个向量之间的夹角。

第 1.3 节中的关键步骤是引入一个矩阵。该矩阵 $A$ 包含我们两个列向量。这些向量有两个分量，因此该矩阵是 2×2 的：

$$
A = \begin{bmatrix} v & w \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix}
$$

当一个矩阵乘以一个向量时，我们得到其列的组合 $cv + dw$：

$$
A \text{ 乘 } \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix} \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} 2c + 1d \\ 4c + 3d \end{bmatrix} = cv + dw.
$$

当我们考察所有组合 $Ax$（对所有 $c$ 和 $d$），这些向量构成了矩阵 $A$ 的列空间。在此例中，列空间是一个平面。

有三个向量时，新矩阵 $B$ 的列是 $v, w, z$。在此例中，$z$ 是 $v$ 和 $w$ 的组合。因此，$B$ 的列空间仍然是 $xy$ 平面。向量 $v$ 和 $w$ 是独立的，但 $v, w, z$ 是相关的。存在一种组合使其结果为零：

$$
B = \begin{bmatrix} v & w & z \end{bmatrix} = \begin{bmatrix} 2 & 1 & 3 \\ 4 & 3 & 7 \end{bmatrix} \text{ 满足 } B \begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix} = v + w - z = \begin{bmatrix} 2 \\ 4 \end{bmatrix} + \begin{bmatrix} 1 \\ 3 \end{bmatrix} - \begin{bmatrix} 3 \\ 7 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}
$$

最终目标是理解矩阵乘法 $AB = A$ 乘以 $B$ 的每一列。