## 1.1. 向量与线性组合

### 三维空间中的向量

假设向量 $\mathbf{v}$ 和 $\mathbf{w}$ 各有三个分量，而不是两个。现在它们是三维空间中的向量（我们很快会将其称为 $\mathbb{R}^3$）。我们仍然将它们视为空间中的点，并从零向量出发画出箭头。我们仍然可以对 $\mathbf{v}$ 和 $\mathbf{w}$ 进行线性组合：

$$
\mathbf{v} = \begin{bmatrix} 2 \\ 3 \\ 1 \end{bmatrix} \quad \mathbf{w} = \begin{bmatrix} 1 \\ 1 \\ 0 \end{bmatrix} \quad \mathbf{v} + \mathbf{w} = \begin{bmatrix} 3 \\ 4 \\ 1 \end{bmatrix} \quad c\mathbf{v} + d\mathbf{w} = \begin{bmatrix} 2c + d \\ 3c + d \\ c + 0 \end{bmatrix}
$$

但这里有一个区别！$\mathbf{v}$ 和 $\mathbf{w}$ 的组合**并不能填满整个三维空间**。如果我们只有两个向量，它们的组合最多只能填满一个二维平面。这并非线性相关的例子，而是因为向量数量不足。

若想让它们的组合填满三维空间，我们需要**三个**独立向量。以下是这三个独立向量最简单的选择：$\mathbf{i}, \mathbf{j}, \mathbf{k}$：

$$
\mathbf{i} = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} \quad \mathbf{j} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} \quad \mathbf{k} = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} \quad c\mathbf{i} + d\mathbf{j} + e\mathbf{k} = \begin{bmatrix} c \\ d \\ e \end{bmatrix} \tag{1}
$$

现在，$\mathbf{i}, \mathbf{j}, \mathbf{k}$ 分别沿 $x, y, z$ 轴方向延伸，位于三维空间 $\mathbb{R}^3$ 中。我们可以很容易地用 $\mathbf{i}, \mathbf{j}, \mathbf{k}$ 表示任意一个 $\mathbb{R}^3$ 中的向量 $\mathbf{v}$：

- **向量形式**
  $$
  \mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix} = v_1 \mathbf{i} + v_2 \mathbf{j} + v_3 \mathbf{k}
  $$

- **矩阵形式**
  $$
  \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix} = \begin{bmatrix} v_1 \\ v_2 \\ v_3 \end{bmatrix}
  $$

这就是 3×3 的单位矩阵 $I$。乘以 $I$ 不会改变任何向量。$I$ 是数字 1 的矩阵类比，因为对任意 $\mathbf{v}$ 都有 $I\mathbf{v} = \mathbf{v}$。

请注意，我们不能取一个二维向量 $\mathbf{v}$ 和一个三维向量 $\mathbf{w}$ 的线性组合，因为它们不在同一个空间中。

---

### 我们如何知道它是一个平面？

假设 $\mathbf{v}$ 和 $\mathbf{w}$ 是各自具有三个分量的非零向量。假设它们是**独立**的，因此它们指向不同的方向：$\mathbf{w}$ 不是 $\mathbf{v}$ 的标量倍数。那么它们的线性组合将在三维空间内形成一个**平面**。该表面是平坦的。

以下是一种验证方法：

观察任意两个组合 $c\mathbf{v} + d\mathbf{w}$ 和 $C\mathbf{v} + D\mathbf{w}$。在这两点之间的中点是：
$$
\mathbf{h} = \frac{1}{2}(c + C)\mathbf{v} + \frac{1}{2}(d + D)\mathbf{w}
$$
这仍然是 $\mathbf{v}$ 和 $\mathbf{w}$ 的一个线性组合。因此，我们的曲面具有平面的基本性质：任意两点之间的中点仍在该曲面上。因此，该曲面必须是平的！

也许这个推理并不完整，即使加上感叹号。我们依赖于对平面性质的直觉。另一个证明将在第 1.2 节中给出。