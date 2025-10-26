## 1.2. 从点积中得到的长度和角度

**例3** 向量 $\mathbf{v} = (4, 2)$ 和 $\mathbf{w} = (-1, 2)$ 的点积为零：

**点积为零**

**向量互相垂直**

$$
\begin{bmatrix} 4 \\ 2 \end{bmatrix} \cdot \begin{bmatrix} -1 \\ 2 \end{bmatrix} = -4 + 4 = 0.
$$

在 $x = -1$（零点左侧）放置一个重量为 4，在 $x = 2$（零点右侧）放置一个重量为 2。$x$ 轴将像跷跷板一样平衡于中心点。重量平衡的原因是点积 $(4)(-1) + (2)(2) = 0$。

这个例子是工程学和科学中的典型情况。权重向量为 $(w_1, w_2) = (4, 2)$。从中心出发的距离向量为 $(v_1, v_2) = (-1, 2)$。权重乘以距离，即 $w_1 v_1$ 和 $w_2 v_2$，给出“力矩”。使跷跷板平衡的方程是 $\mathbf{w} \cdot \mathbf{v} = w_1 v_1 + w_2 v_2 = 0$，即零点积。

**例4** 单位向量 $\mathbf{v} = (1, 0)$ 和 $\mathbf{u} = (\cos \theta, \sin \theta)$ 满足 $\mathbf{v} \cdot \mathbf{u} = \cos \theta$。现在我们将点积与向量之间的夹角联系起来。

**角 $\theta$ 的余弦值**  
对于单位向量，余弦公式易于记忆：

> 如果 $\|\mathbf{v}\| = 1$ 且 $\|\mathbf{u}\| = 1$，则向量 $\mathbf{v}$ 和 $\mathbf{u}$ 之间的夹角 $\theta$ 满足 $\cos \theta = \mathbf{v} \cdot \mathbf{u}$。

在数学中，零始终是一个特殊数值。对于点积而言，这意味着**这两个向量互相垂直**。它们之间的夹角为 90°。最明显的垂直向量例子是沿 $x$ 轴的 $\mathbf{i} = (1, 0)$ 和沿 $y$ 轴的 $\mathbf{j} = (0, 1)$。再次，点积为 $\mathbf{i} \cdot \mathbf{j} = 0 + 0 = 0$。90° 的余弦值为零。

<div style="display: flex; justify-content: space-between; margin-bottom: 20px;">
  <div style="width: 48%;">
    <img src="https://via.placeholder.com/300x200?text=Left+Figure" alt="左图：坐标向量 i 和 j" />
    <p><strong>图 1.4 左：</strong> 坐标向量 $\mathbf{i}$ 和 $\mathbf{j}$。单位向量 $\mathbf{u}$ 将 $\mathbf{v} = (1, 1)$ 按其长度 $\|\mathbf{v}\| = \sqrt{2}$ 分割。</p>
  </div>
  <div style="width: 48%;">
    <img src="https://via.placeholder.com/300x200?text=Right+Figure" alt="右图：单位向量 u 在角度 θ 处" />
    <p><strong>图 1.4 右：</strong> 单位向量 $\mathbf{u} = (\cos \theta, \sin \theta)$ 与 $\mathbf{i}$ 成夹角 $\theta$。</p>
  </div>
</div>

**例5** 点积进入经济学和商业领域。我们有三种商品要购买。每单位的价格为 $(p_1, p_2, p_3)$ —— 这就是价格向量 $\mathbf{p}$。我们购买的数量为 $(q_1, q_2, q_3)$。购买 $q_1$ 个单位、单价为 $p_1$ 的商品，带来的收入为 $q_1 p_1$。总成本由数量乘以价格累加而成。这就是三维空间中的点积 $\mathbf{q} \cdot \mathbf{p}$：

$$
\text{Cost} = (q_1, q_2, q_3) \cdot (p_1, p_2, p_3) = q_1 p_1 + q_2 p_2 + q_3 p_3 = \text{点积}.
$$

零点积意味着“书籍平衡”——如果 $\mathbf{q} \cdot \mathbf{p} = 0$，则总销售额等于总采购额。此时，$\mathbf{p}$ 与 $\mathbf{q}$ 在三维空间中垂直。一家拥有数千种商品的超市迅速进入高维空间。

电子表格已成为管理中的必备工具。它们计算线性组合和点积。屏幕上显示的内容就是一个矩阵。