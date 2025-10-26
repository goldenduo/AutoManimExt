## 1.2 从点积中求长度和角度

1. 向量 $ \mathbf{v} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} $ 和 $ \mathbf{w} = \begin{bmatrix} 4 \\ 6 \end{bmatrix} $ 的“点积”为 $ \mathbf{v} \cdot \mathbf{w} = (1)(4) + (2)(6) = 4 + 12 = 16 $。

2. 向量 $ \mathbf{v} = (1, 3, 2) $ 的长度平方是 $ \mathbf{v} \cdot \mathbf{v} = 1 + 9 + 4 = 14 $。其长度为 $ \| \mathbf{v} \| = \sqrt{14} $。

3. $ \mathbf{v} = (1, 3, 2) $ 与 $ \mathbf{w} = (4, -4, 4) $ 垂直，因为 $ \mathbf{v} \cdot \mathbf{w} = 0 $。

4. 向量 $ \mathbf{v} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} $ 与 $ \mathbf{w} = \begin{bmatrix} 1 \\ 1 \end{bmatrix} $ 之间的夹角 $ \theta = 45^\circ $，满足 $ \cos \theta = \dfrac{ \mathbf{v} \cdot \mathbf{w} }{ \| \mathbf{v} \| \, \| \mathbf{w} \| } = \dfrac{1}{(1)(\sqrt{2})} $。

**施瓦茨不等式** | **三角不等式**
---|---
$ | \mathbf{v} \cdot \mathbf{w} | \leq \| \mathbf{v} \| \, \| \mathbf{w} \| $ | $ \| \mathbf{v} + \mathbf{w} \| \leq \| \mathbf{v} \| + \| \mathbf{w} \| $

5. 所有夹角均满足 $ |\cos \theta| \leq 1 $。所有向量都满足：
$$
| \mathbf{v} \cdot \mathbf{w} | \leq \| \mathbf{v} \| \, \| \mathbf{w} \| \quad \text{且} \quad \| \mathbf{v} + \mathbf{w} \| \leq \| \mathbf{v} \| + \| \mathbf{w} \|
$$

向量 $ \mathbf{v} $ 和 $ \mathbf{w} $ 最有用的乘法是它们的点积 $ \mathbf{v} \cdot \mathbf{w} $。我们依次将第一分量相乘 $ v_1 w_1 $，第二分量相乘 $ v_2 w_2 $，依此类推，然后将这些结果相加，得到一个标量值 $ \mathbf{v} \cdot \mathbf{w} $：

> 点积公式：  
> $$ \text{向量 } \mathbf{v} = \begin{bmatrix} v_1 \\ v_2 \end{bmatrix} \text{ 和 } \mathbf{w} = \begin{bmatrix} w_1 \\ w_2 \end{bmatrix} \text{ 的点积为 } \mathbf{v} \cdot \mathbf{w} = v_1 w_1 + v_2 w_2. \tag{1} $$

如果向量位于 $ n $ 维空间，每个向量有 $ n $ 个分量，则：

> **点积公式（一般形式）**  
> $$ \mathbf{v} \cdot \mathbf{w} = v_1 w_1 + v_2 w_2 + \cdots + v_n w_n = \mathbf{w} \cdot \mathbf{v} \tag{2} $$

点积 $ \mathbf{v} \cdot \mathbf{v} $ 表示向量 $ \mathbf{v} $ 的长度平方：$ \| \mathbf{v} \|^2 = v_1^2 + \cdots + v_n^2 $。

在二维情况下，这便是勾股定理公式 $ a^2 + b^2 = c^2 $，其中边长 $ a^2 = v_1^2 $、$ b^2 = v_2^2 $，斜边满足 $ \| \mathbf{v} \|^2 = v_1^2 + v_2^2 = a^2 + b^2 $。

为了扩展到 $ n $ 维，我们可以逐维添加。图 1.2 展示了二维向量 $ \mathbf{v} = (1, 2) $ 和三维向量 $ \mathbf{w} = (1, 2, 3) $。此时，直角三角形的两条直角边分别为 $ (1, 2, 0) $ 和 $ (0, 0, 3) $。这两个向量之和即为 $ \mathbf{w} $。第一条边位于 $ xy $ 平面，第二条边沿垂直于该平面的 $ z $ 轴延伸。对于这个三维空间中的三角形，若斜边为 $ \mathbf{w} = (1, 2, 3) $，则勾股定理 $ a^2 + b^2 = c^2 $ 变为 $ (1^2 + 2^2) + (3^2) = 14 = \| \mathbf{w} \|^2 $。

左侧图示：
- 向量 $ \mathbf{v} = (1, 2) $ 从原点指向点 $ (1, 2) $。
- 水平距离为 1，垂直距离为 2，因此长度为 $ \sqrt{1^2 + 2^2} = \sqrt{5} $。
- 点积计算：$ \mathbf{v} \cdot \mathbf{v} = v_1^2 + v_2^2 = 1^2 + 2^2 = 5 $。

右侧图示：
- 向量 $ \mathbf{w} = (1, 2, 3) $ 在三维空间中。
- 其在 $ xy $ 平面上的投影长度为 $ \sqrt{1^2 + 2^2} = \sqrt{5} $。
- 沿 $ z $ 轴方向长度为 3。
- 整体长度为 $ \sqrt{ (\sqrt{5})^2 + 3^2 } = \sqrt{14} $。
- 点积计算：$ \mathbf{w} \cdot \mathbf{w} = w_1^2 + w_2^2 + w_3^2 = 1^2 + 2^2 + 3^2 = 14 $。

图 1.3：平面内向量 $ \mathbf{v} $ 的长度 $ \sqrt{ \mathbf{v} \cdot \mathbf{v} } = \sqrt{5} $，三维空间中向量 $ \mathbf{w} $ 的长度 $ \sqrt{ \mathbf{w} \cdot \mathbf{w} } = \sqrt{14} $。