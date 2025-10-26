18
第一章 向量与矩阵

1.3 矩阵及其列空间

1 A = $\begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix}$ 是一个 3×2 矩阵：m = 3 行，n = 2 列。秩为 2。

2 A x 的三个分量是 A 的三行与向量 x 的点积：

行逐个计算  
A 乘以 x  
$\begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix} \begin{bmatrix} 7 \\ 8 \end{bmatrix} = \begin{bmatrix} 1 \cdot 7 + 2 \cdot 8 \\ 3 \cdot 7 + 4 \cdot 8 \\ 5 \cdot 7 + 6 \cdot 8 \end{bmatrix} = \begin{bmatrix} 23 \\ 53 \\ 83 \end{bmatrix}$。

3 A x 也是 A 的列的线性组合：
$\begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix} \begin{bmatrix} 7 \\ 8 \end{bmatrix} = 7 \begin{bmatrix} 1 \\ 3 \\ 5 \end{bmatrix} + 8 \begin{bmatrix} 2 \\ 4 \\ 6 \end{bmatrix}$。

4 A 的列空间包含所有 A x = x₁ a₁ + x₂ a₂ 的列的线性组合。

5 秩为一的矩阵：A 的所有列（以及所有 A x 的组合）都位于同一条直线上。

第 1.1 节和第 1.2 节解释了向量的机制——线性组合、点积、长度和角度。我们有 R² 和 R³ 中的向量，以及任意 Rⁿ 中的向量。

第 1.3 节开始介绍 m × n 矩阵的代数：我们的真正目标。典型的矩阵 A 是一个 m 行 n 列的数字矩形。若 m 等于 n，则 A 是“方阵”。下面的例子是 3×3 矩阵。

$\begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$  $\begin{bmatrix} 2 & 0 & 0 \\ 0 & 4 & 0 \\ 0 & 0 & 5 \end{bmatrix}$  $\begin{bmatrix} 2 & 1 & -3 \\ 0 & 4 & 7 \\ 0 & 0 & 5 \end{bmatrix}$  $\begin{bmatrix} 2 & 1 & -3 \\ 1 & 4 & 7 \\ -3 & 7 & 5 \end{bmatrix}$

单位矩阵  对角矩阵  三角矩阵  对称矩阵

我们通常将 A 的列视为向量 a₁, a₂, ..., aₙ。每个这样的 n 个向量都在 m 维空间中。在此例中，a 的每个向量都有 m = 3 个分量：

m = 3 行  
n = 4 列  
3×4 矩阵 A  
A = [a₁ a₂ a₃ a₄] = $\begin{bmatrix} -1 & 1 & 0 & 0 \\ 0 & -1 & 1 & 0 \\ 0 & 0 & -1 & 1 \end{bmatrix}$

这是一个“差分矩阵”，因为 A 乘以 x 会产生像 x₂ − x₁ 这样的差值向量。一个 m×n 矩阵 A 如何乘以一个 n×1 向量 x？有两种方法得到相同答案——我们用 A 的行运算，或用 A 的列运算。

A x 的行图像将来自 x 与 A 的行的点积。  
A x 的列图像将来自 A 的列的线性组合。