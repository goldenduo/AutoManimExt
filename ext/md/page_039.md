## 1.4. 矩阵乘法 $AB$ 和 $CR$

### $AB$ 乘以 $C = A$ 乘以 $BC$

对于矩阵乘法，这个结合律是成立的。我们不愿意放弃这个极其有用的定律。我们可以先计算 $AB$，也可以先计算 $BC$。

这些矩阵保持顺序 $A, B, C$，它们的尺寸必须满足乘法要求：  
$A$ 是 $m \times n$，$B$ 是 $n \times p$，$C$ 是 $p \times q$。那么 $AB$ 是 $m \times p$，而 $(AB)C$ 是 $m \times q$。

我们可以通过在 $A$ 的行和列上对交换矩阵 $B$ 进行操作来验证该定律：

$$
(BA)B = 
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
=
\begin{bmatrix}
3 & 4 \\
1 & 2
\end{bmatrix}
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
=
\begin{bmatrix}
4 & 3 \\
2 & 1
\end{bmatrix}
$$

$$
B(AB) =
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
\begin{bmatrix}
1 & 2 \\
3 & 4
\end{bmatrix}
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
=
\begin{bmatrix}
0 & 1 \\
1 & 0
\end{bmatrix}
\begin{bmatrix}
2 & 1 \\
4 & 3
\end{bmatrix}
=
\begin{bmatrix}
4 & 3 \\
2 & 1
\end{bmatrix}
$$

因此，对 $A$ 的行操作可以在列操作之前或之后进行。

注意，当 $C$ 是一个列向量 $\boldsymbol{x}$ 时，$(AB)C = A(BC)$ 的含义是 $(AB)\boldsymbol{x} = A(B\boldsymbol{x})$。如果该向量 $\boldsymbol{x}$ 在第 $j$ 个分量处为 1，其余为 0，则结合律即为 $(AB)\boldsymbol{x} = A(B\boldsymbol{x})$。这告诉我们如何进行矩阵乘法！左边是 $AB$ 的第 $j$ 列，右边是 $A$ 乘以 $B$ 的第 $j$ 列。它们的相等性正是我们在公式 (1) 中看到的矩阵乘法法则。它只是正确的规则。

让我总结一下关于 $ABC$ 以及 $A$ 乘以 $B+C$ 的重要事实：

**结合律** $(AB)C = A(BC)$ 和 **分配律** $A(B + C) = AB + AC$ （7）

---

## $AB$ 的回顾

**点积**  
（$A$ 的第 $i$ 行）·（$B$ 的第 $j$ 列）= $(AB)_{ij}$ = $AB$ 中第 $i$ 行、第 $j$ 列的元素

**合并列**  
（矩阵 $A$）·（$B$ 的第 $j$ 列 $\boldsymbol{b}_j$）= $AB$ 的第 $j$ 列向量

用数字（通常方式），$mp$ 个点积产生一个 $m \times p$ 的矩阵 $AB$。  
用向量（整体视角），$p$ 个组合 $Ab_j$ 生成 $AB$ 的 $p$ 列。

手工计算时，我会使用“行方式”来求出 $AB$ 中的每一个数。我通过列来可视化乘法：$AB$ 的列 $Ab_j$ 是 $A$ 的列的线性组合。

---

## 秩一矩阵与 $A = CR$

所有秩一矩阵的所有列都位于同一条直线上。这条直线就是 $A$ 的列空间。  
1.3 节中的例子指出一个显著的事实：“行也位于一条直线上”。  
当 $A$ 的所有列方向相同时，其所有行方向也相同。这是一个极端情况的新例子：秩 $r = 1$。

**例 1**

$$
A = 
\begin{bmatrix}
1 & 2 & 10 & 100 \\
3 & 6 & 30 & 300 \\
2 & 4 & 20 & 200
\end{bmatrix}
=
\begin{array}{c}
\text{秩一矩阵} \\
\text{一个独立列} \\
\text{一个独立行！}
\end{array}
$$