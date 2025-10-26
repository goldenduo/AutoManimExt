## 1.2. 从点积中得到的长度和角度

无论角度如何，向量 $ \mathbf{v}/\|\mathbf{v}\| $ 与 $ \mathbf{w}/\|\mathbf{w}\| $ 的点积永远不会超过 1。这就是“施瓦茨不等式” $ |\mathbf{v} \cdot \mathbf{w}| \leq \|\mathbf{v}\| \, \|\mathbf{w}\| $（针对点积）——更准确地说，是柯西-施瓦茨-布尼亚科夫斯基不等式。它在法国、德国和俄罗斯（也许还有其他地方）被发现——它是数学中最重要的不等式。

由于 $ |\cos \theta| $ 永远不会超过 1，公式 (5) 中的余弦公式给出两个重要的不等式：

```
SCHWARZ INEQUALITY       |v · w| ≤ ||v|| ||w||
TRIANGLE INEQUALITY       ||v + w|| ≤ ||v|| + ||w||
```

三角不等式直接由施瓦茨不等式得出！

$$
\|\mathbf{v} + \mathbf{w}\|^2 = \mathbf{v} \cdot \mathbf{v} + \mathbf{v} \cdot \mathbf{w} + \mathbf{w} \cdot \mathbf{v} + \mathbf{w} \cdot \mathbf{w} \leq \|\mathbf{v}\|^2 + 2 \|\mathbf{v}\| \|\mathbf{w}\| + \|\mathbf{w}\|^2.
\quad \text{(6)}
$$

开平方根得 $ \|\mathbf{v} + \mathbf{w}\| \leq \|\mathbf{v}\| + \|\mathbf{w}\| $。左边第 3 项不能超过右边第 1 项 + 第 2 项。

**例 7** 求 $ \cos \theta $，其中 $ \mathbf{v} = \begin{bmatrix} 2 \\ 1 \end{bmatrix} $，$ \mathbf{w} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} $，并验证两个不等式。

点积为 $ \mathbf{v} \cdot \mathbf{w} = 4 $。向量 $ \mathbf{v} $ 和 $ \mathbf{w} $ 的模均为 $ \sqrt{5} $，因此 $ \|\mathbf{v}\| \|\mathbf{w}\| = 5 $。

$$
\cos \theta = \frac{\mathbf{v} \cdot \mathbf{w}}{\|\mathbf{v}\| \|\mathbf{w}\|} = \frac{4}{\sqrt{5} \sqrt{5}} = \frac{4}{5}.
$$

施瓦茨不等式为 $ 4 < 5 $。根据三角不等式，边 3 $ = \|\mathbf{v} + \mathbf{w}\| $ 小于边 1 + 边 2。当 $ \mathbf{v} + \mathbf{w} = (3,3) $ 时，三条边长分别为 $ \sqrt{18} < \sqrt{5} + \sqrt{5} $。两边平方得 $ 18 < 20 $，这证实了三角不等式。

**例 8** 向量 $ \mathbf{v} = (a, b) $ 与 $ \mathbf{w} = (b, a) $ 的点积为 $ 2ab $。它们的模为 $ \|\mathbf{v}\| = \|\mathbf{w}\| = \sqrt{a^2 + b^2} $。施瓦茨不等式 $ \mathbf{v} \cdot \mathbf{w} \leq \|\mathbf{v}\| \|\mathbf{w}\| $ 即 $ 2ab \leq a^2 + b^2 $。

任何两个数 $ a^2 $ 和 $ b^2 $ 的几何平均值满足 $ |ab| \leq $ 算术平均值 $ \frac{1}{2}(a^2 + b^2) $。

证明是：$ \frac{1}{2}(a^2 + b^2) - ab = \frac{1}{2}(a - b)^2 $ 是一个完全平方数，永远非负！

---

## 三维空间中的平面

假设 $ \mathbf{n} $ 是一个具有三个分量 $ n_1, n_2, n_3 $ 的单位向量。考虑所有与 $ \mathbf{n} $ 垂直的向量 $ \mathbf{w} $（即 $ \mathbf{w} \cdot \mathbf{n} = 0 $）：

```
与 n 垂直的向量 w 构成 R³ 中的一个二维平面。
```

整个平面垂直于其“法向量 $ \mathbf{n} $”。三维空间中二维平面的方程是 $ n_1 w_1 + n_2 w_2 + n_3 w_3 = 0 $。对于 “xy 平面”，法向量 $ \mathbf{n} $ 垂直向上，其分量为 $ 0, 0, 1 $。因此 xy 平面的方程就是 $ w_3 = 0 $ 或 $ z = 0 $，我们早已知道这一点。