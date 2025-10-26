16
第一章 向量与矩阵

12 给定向量 $ \mathbf{v} = (1, 1) $ 和 $ \mathbf{w} = (1, 5) $，求一个数 $ c $，使得 $ \mathbf{w} - c\mathbf{v} $ 与 $ \mathbf{v} $ 垂直。然后从任意非零向量 $ \mathbf{v} $ 和 $ \mathbf{w} $ 出发，推导出 $ c $ 的公式。

13 找到三个非零向量 $ \mathbf{u}, \mathbf{v}, \mathbf{w} $，它们均与 $ (1, 1, 1, 1) $ 垂直，且彼此相互垂直。

14 $ x=2 $ 和 $ y=8 $ 的几何平均数是 $ \sqrt{xy} = 4 $。算术平均数更大：$ \frac{1}{2}(x + y) = \underline{\hspace{1cm}} $。这将由施瓦茨不等式得出，其中 $ \mathbf{v} = (\sqrt{2}, \sqrt{8}) $，$ \mathbf{w} = (\sqrt{8}, \sqrt{2}) $。求此 $ \mathbf{v} $ 与 $ \mathbf{w} $ 的夹角余弦 $ \cos\theta $。

15 向量 $ \mathbf{v} = (1, 1, \dots, 1) $ 在 9 维空间中有多长？求一个与 $ \mathbf{v} $ 方向相同的单位向量 $ \mathbf{u} $，以及一个与 $ \mathbf{v} $ 垂直的单位向量 $ \mathbf{w} $。

16 向量 $ (1, 0, -1) $ 与沿坐标轴的单位向量 $ \mathbf{i}, \mathbf{j}, \mathbf{k} $ 之间的夹角余弦分别是多少？记作 $ \alpha, \beta, \theta $。验证恒等式 $ \cos^2\alpha + \cos^2\beta + \cos^2\theta = 1 $。

问题 17–20 引导我们得出关于三角形边长和角度的主要结论。

17 向量 $ \mathbf{v} = (4, 2) $ 和 $ \mathbf{w} = (-1, 2) $ 是一个直角三角形的两条边。检验勾股定理 $ a^2 + b^2 = c^2 $（仅适用于直角三角形）：
$$
(\text{向量 } \mathbf{v} \text{ 的长度})^2 + (\text{向量 } \mathbf{w} \text{ 的长度})^2 = (\text{向量 } \mathbf{v} + \mathbf{w} \text{ 的长度})^2。
$$

18 （点积规则）这些方程简单但很有用：
(1) $ \mathbf{v} \cdot \mathbf{w} = \mathbf{w} \cdot \mathbf{v} $
(2) $ \mathbf{u} \cdot (\mathbf{v} + \mathbf{w}) = \mathbf{u} \cdot \mathbf{v} + \mathbf{u} \cdot \mathbf{w} $
(3) $ (c\mathbf{v}) \cdot \mathbf{w} = c(\mathbf{v} \cdot \mathbf{w}) $

使用 (1) 和 (2)，令 $ \mathbf{u} = \mathbf{v} + \mathbf{w} $，证明：
$$
\|\mathbf{v} + \mathbf{w}\|^2 = \mathbf{v} \cdot \mathbf{v} + 2\mathbf{v} \cdot \mathbf{w} + \mathbf{w} \cdot \mathbf{w}.
$$

19 “余弦定律”来自下式：
$$
(\mathbf{v} - \mathbf{w}) \cdot (\mathbf{v} - \mathbf{w}) = \mathbf{v} \cdot \mathbf{v} - 2\mathbf{v} \cdot \mathbf{w} + \mathbf{w} \cdot \mathbf{w}
$$
**余弦定律**
$$
\|\mathbf{v} - \mathbf{w}\|^2 = \|\mathbf{v}\|^2 - 2\|\mathbf{v}\|\|\mathbf{w}\|\cos\theta + \|\mathbf{w}\|^2.
$$
画一个三角形，其边为向量 $ \mathbf{v} $、$ \mathbf{w} $ 和 $ \mathbf{v} - \mathbf{w} $。哪个角是 $ \theta $？

20 三角不等式指出：（$ \mathbf{v} + \mathbf{w} $ 的长度）≤（$ \mathbf{v} $ 的长度）+（$ \mathbf{w} $ 的长度）。

问题 18 得出 $ \|\mathbf{v} + \mathbf{w}\|^2 = \|\mathbf{v}\|^2 + 2\mathbf{v} \cdot \mathbf{w} + \|\mathbf{w}\|^2 $。将 $ \mathbf{v} \cdot \mathbf{w} $ 替换为 $ \|\mathbf{v}\|\|\mathbf{w}\| $，以说明“第三边”不能超过“第一边 + 第二边”：

**三角不等式**
$$
\|\mathbf{v} + \mathbf{w}\|^2 \leq (\|\mathbf{v}\| + \|\mathbf{w}\|)^2 \quad \text{或} \quad \boxed{\|\mathbf{v} + \mathbf{w}\| \leq \|\mathbf{v}\| + \|\mathbf{w}\|}
$$

21 施瓦茨不等式 $ |\mathbf{v} \cdot \mathbf{w}| \leq \|\mathbf{v}\|\|\mathbf{w}\| $ 可由代数而非三角学推导：

(a) 展开两边：$ (v_1 w_1 + v_2 w_2)^2 \leq (v_1^2 + v_2^2)(w_1^2 + w_2^2) $。

(b) 证明这两边之差等于 $ (v_1 w_2 - v_2 w_1)^2 $。由于这是一个平方项，它不可能为负——因此不等式成立。