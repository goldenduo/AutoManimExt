1.3. 矩阵及其列空间

10  完成矩阵 A 和 B，使其均为秩一矩阵。A 和 B 的列空间是什么？A 和 B 的行空间又是什么？
\[
A = \begin{bmatrix} 3 & \\ 5 & 15 \end{bmatrix} \quad B = \begin{bmatrix} 1 & 2 & -5 \\ 4 & & \end{bmatrix}
\]

11  假设 A 是一个 5×2 矩阵，其列为 \( \mathbf{a}_1 \) 和 \( \mathbf{a}_2 \)。我们增加一列以形成 B（5×3 矩阵）。在以下情况下，A 和 B 是否具有相同的列空间？
(a) 新增列是零向量？
(b) 新增列是 (1,1,1,1,1)？
(c) 新增列是差 \( \mathbf{a}_2 - \mathbf{a}_1 \)？

12  解释这句话的重要性。它将列空间与线性方程联系起来。
\[
\boxed{\text{Ax = b 有解向量 x 当且仅当向量 b 在 A 的列空间中。}}
\]
方程 Ax = b 寻找 A 的列的组合，使得结果为 b。对于这些右侧项 b，哪个向量能解 Ax = b？
\[
\begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix} \begin{bmatrix} x_1 \\ x_2 \end{bmatrix} = \begin{bmatrix} 4 \\ 6 \end{bmatrix} \quad \text{或} \quad \begin{bmatrix} -2 \\ -2 \end{bmatrix} \quad \text{或} \quad \begin{bmatrix} 1 \\ 1 \end{bmatrix}
\]

13  找出两个 3×3 矩阵 A 和 B，它们拥有相同的列空间——即所有与 (1,1,1) 垂直的向量所构成的平面。通常 A + B 的列空间是什么？

14  哪些数值 q 会使 A 保持两列线性无关？
\[
A = \begin{bmatrix} 1 & 0 & 2 \\ 3 & 1 & 9 \\ 5 & 0 & q \end{bmatrix} \quad
A = \begin{bmatrix} 1 & 4 & 7 \\ 2 & 5 & 8 \\ 3 & 6 & q \end{bmatrix} \quad
A = \begin{bmatrix} 1 & 1 & 2 \\ 2 & 2 & 4 \\ 0 & 0 & q \end{bmatrix}
\]

15  假设 A 乘以 x 等于 b。若将 b 作为 A 的额外一列加入，则解释为何秩 r（独立列的数量）保持不变。

16  判断真伪：

(a) 若 5×2 矩阵 A 和 B 各自有独立列，则 A + B 也一定有独立列。

(b) 若 m×n 矩阵 A 有 n 个独立列，则必有 m ≥ n。

(c) 随机生成的一个 3×3 矩阵几乎必然有 3 个独立列。

17  若 A 和 B 的秩均为 1，那么 A + B 的可能秩是多少？请给出每种可能性的例子。为什么秩为 4 不可能？

18  找出线性组合 \( 3\mathbf{s}_1 + 4\mathbf{s}_2 + 5\mathbf{s}_3 = \mathbf{b} \)。然后将 b 写成矩阵-向量乘法 Sx 的形式，其中 x 中包含 3、4、5。计算三个点积（S 的行）· x：
\[
\mathbf{s}_1 = \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix} \quad
\mathbf{s}_2 = \begin{bmatrix} 0 \\ 1 \\ 1 \end{bmatrix} \quad
\mathbf{s}_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}
\]
这些向量进入 S 的列中。