12
第一章 向量与矩阵

两向量之间的夹角

我们知道，垂直的向量满足 $\mathbf{v} \cdot \mathbf{w} = 0$。当夹角为 90° 时，点积为零。下一步是将所有点积与角度联系起来。点积 $\mathbf{v} \cdot \mathbf{w}$ 可以求出任意两个非零向量 $\mathbf{v}$ 和 $\mathbf{w}$ 之间的夹角。

**例 6** 单位向量 $\mathbf{v} = (\cos \alpha, \sin \alpha)$ 和 $\mathbf{w} = (\cos \beta, \sin \beta)$ 满足 $\mathbf{v} \cdot \mathbf{w} = \cos \alpha \cos \beta + \sin \alpha \sin \beta$。在三角学中，这是余弦差公式 $\cos(\beta - \alpha)$。图 1.5 显示单位向量 $\mathbf{v}$ 和 $\mathbf{w}$ 之间的夹角为 $\beta - \alpha$。

**点积 $\mathbf{w} \cdot \mathbf{v}$ 等于 $\mathbf{v} \cdot \mathbf{w}$。$\mathbf{v}$ 和 $\mathbf{w}$ 的顺序无关紧要。**

<!-- 图 1.5 -->
图 1.5：单位向量：$\mathbf{u} \cdot \mathbf{i} = \cos \theta$。向量之间的夹角为 $\theta$。

假设 $\mathbf{v} \cdot \mathbf{w}$ 不为零。它可能是正数，也可能是负数。$\mathbf{v} \cdot \mathbf{w}$ 的符号立即告诉我们是在直角上方还是下方。当 $\mathbf{v} \cdot \mathbf{w}$ 为正时，夹角小于 90°；当 $\mathbf{v} \cdot \mathbf{w}$ 为负时，夹角大于 90°。

分界线是与 $\mathbf{v}$ 垂直的向量所在的位置。在这条划分正负的线上，$\mathbf{w}_2 = (1, -3)$ 与 $\mathbf{v} = (3, 1)$ 垂直。它们的点积为零。然后 $\mathbf{w}_3$ 超过了 90° 的夹角。测试变为 $\mathbf{v} \cdot \mathbf{w}_3 < 0$：负值。

<!-- 图 1.6 -->
图 1.6：小角度 $\mathbf{v} \cdot \mathbf{w}_1 > 0$。直角 $\mathbf{v} \cdot \mathbf{w}_2 = 0$。大角度 $\mathbf{v} \cdot \mathbf{w}_3 < 0$。

点积揭示了精确的角度 $\theta$。重复：对于单位向量 $\mathbf{u}$ 和 $\mathbf{U}$，点积 $\mathbf{u} \cdot \mathbf{U}$ 是 $\theta$ 的余弦值。这一点在 $n$ 维空间中依然成立。

请记住，$\cos \theta$ 永远不会大于 1，也不会小于 -1。单位向量的点积介于 -1 和 1 之间。$\theta$ 的余弦值由 $\mathbf{u} \cdot \mathbf{U}$ 给出。

如果 $\mathbf{v}$ 和 $\mathbf{w}$ 不是单位向量呢？将其除以各自的模长，得到 $\mathbf{u} = \mathbf{v} / \|\mathbf{v}\|$ 和 $\mathbf{U} = \mathbf{w} / \|\mathbf{w}\|$。那么这些单位向量 $\mathbf{u}$ 和 $\mathbf{U}$ 的点积给出 $\cos \theta$。

**余弦公式**  
若 $\mathbf{v}$ 和 $\mathbf{w}$ 是非零向量，则  
$$
\frac{\mathbf{v} \cdot \mathbf{w}}{\|\mathbf{v}\| \|\mathbf{w}\|} = \cos \theta \tag{5}
$$