## 1.3. 矩阵及其列空间

### A x 的行视角  
矩阵 A 的每一行与列向量 x 相乘。这些乘法运算“行 × 列”本质上是点积！第一个点积来自 A 的第 1 行：

(row 1) · x = (−1, 1, 0, 0) · (x₁, x₂, x₃, x₄) = x₂ − x₁.

计算 m 个点积（每个对应 A 的一行）需要 m × n 次小乘法，此处 m = 3。

**三行**  
**三个点积**

A x = 
\[
\begin{bmatrix}
-1 & 1 & 0 & 0 \\
0 & -1 & 1 & 0 \\
0 & 0 & -1 & 1
\end{bmatrix}
\begin{bmatrix}
x_1 \\
x_2 \\
x_3 \\
x_4
\end{bmatrix}
=
\begin{bmatrix}
\text{row 1} \cdot \mathbf{x} \\
\text{row 2} \cdot \mathbf{x} \\
\text{row 3} \cdot \mathbf{x}
\end{bmatrix}
=
\begin{bmatrix}
x_2 - x_1 \\
x_3 - x_2 \\
x_4 - x_3
\end{bmatrix}
\tag{1}
\]

注意，A 的每一行的分量数与向量 x 相同。A 的四列分别乘以 x₁ 至 x₄。否则，乘法 A x 将不可能进行。

### A x 的列视角  
矩阵 A 乘以向量 x 是 A 的列向量的线性组合。n 个列向量分别乘以 x 中的 n 个标量，然后将它们相加，得到与公式 (1) 相同的向量 A x：

\[
A \mathbf{x} = x_1 (\text{列 } \mathbf{a}_1) + x_2 (\text{列 } \mathbf{a}_2) + x_3 (\text{列 } \mathbf{a}_3) + x_4 (\text{列 } \mathbf{a}_4)
\tag{2}
\]

这种 n 列的组合所涉及的乘法运算，与 x 与 A 的 m 行的点积完全相同。但这是更高层次的视角！我们得到的是一个向量方程，而非三个点积。您可在公式 (1) 和公式 (3) 中看到相同的 A x 结果：

**列的组合**

\[
A \mathbf{x} = x_1 \begin{bmatrix} -1 \\ 0 \\ 0 \end{bmatrix} + x_2 \begin{bmatrix} 1 \\ -1 \\ 0 \end{bmatrix} + x_3 \begin{bmatrix} 0 \\ 1 \\ -1 \end{bmatrix} + x_4 \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix}
=
\begin{bmatrix}
x_2 - x_1 \\
x_3 - x_2 \\
x_4 - x_3
\end{bmatrix}
\tag{3}
\]

坦白说，如果我有 A 和 x 中的数字并想计算 A x，我会倾向于使用点积——即行视角。但如果我想理解 A x，列视角更好。“向量 A x 是 A 的列的线性组合。”

我们追求的不只是一个特定 x 的组合 A x 的图示。我们真正想要的是所有组合（通过用 A 乘以所有向量 x）的图示。此图展示了组合 2a₁ + a₂，然后试图展示所有组合 x₁a₁ + x₂a₂（对所有 x₁ 和 x₂）构成的平面。

<!-- 图1.7 -->
![Figure 1.7: A linear combination of a₁ and a₂. All linear combinations fill a plane.](image-placeholder)

图 1.7：a₁ 和 a₂ 的线性组合。所有线性组合填满一个平面。

接下来的重要术语是：**独立性、相关性、列空间**。