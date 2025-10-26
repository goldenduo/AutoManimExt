10

第一章 向量与矩阵

四维向量的长度为 $\sqrt{v_1^2 + v_2^2 + v_3^2 + v_4^2}$。因此，向量 $(1, 1, 1, 1)$ 的长度为 $\sqrt{1^2 + 1^2 + 1^2 + 1^2} = 2$。这是四维空间中单位立方体的一条对角线。在 $n$ 维空间中，这条对角线的长度为 $\sqrt{n}$。

我们称长度为 1 的向量为“单位向量”。将向量 $\boldsymbol{v}$ 除以其模长 $\|\boldsymbol{v}\|$：

> 一个单位向量 $\boldsymbol{u}$ 满足 $\|\boldsymbol{u}\| = 1$。若 $\boldsymbol{v} \ne \boldsymbol{0}$，则 $\boldsymbol{u} = \dfrac{\boldsymbol{v}}{\|\boldsymbol{v}\|}$ 是一个单位向量。

**例 1**  
沿 $x$ 轴的单位标准向量记作 $\boldsymbol{i}$。在 $xy$ 平面中，与 $x$ 轴夹角为 “$\theta$” 的单位向量为 $\boldsymbol{u} = (\cos\theta, \sin\theta)$：

单位向量 $\boldsymbol{i} = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$ 和 $\boldsymbol{u} = \begin{bmatrix} \cos\theta \\ \sin\theta \end{bmatrix}$。注意 $\boldsymbol{i} \cdot \boldsymbol{u} = \cos\theta$。

$\boldsymbol{u} = (\cos\theta, \sin\theta)$ 是单位向量，因为 $\boldsymbol{u} \cdot \boldsymbol{u} = \cos^2\theta + \sin^2\theta = 1$。

在四维空间中，一个单位向量的例子是 $\boldsymbol{u} = \left(\frac{1}{2}, \frac{1}{2}, \frac{1}{2}, \frac{1}{2}\right)$。或者，从向量 $\boldsymbol{v} = (1, 5, 5, 7)$ 开始。则 $\|\boldsymbol{v}\|^2 = 1 + 25 + 25 + 49 = 100$，所以 $\boldsymbol{v}$ 的长度为 10，而 $\boldsymbol{u} = \boldsymbol{v}/10$ 是一个单位向量。

“单位”一词总是表示某种度量等于“一”。单位价格是指单个商品的价格。单位立方体的边长为 1。单位圆是一个半径为 1 的圆。现在我们看到，“单位向量”的长度为 1。

## 垂直向量

假设向量 $\boldsymbol{v}$ 与 $\boldsymbol{w}$ 之间的夹角为 $90^\circ$。其余弦值为零。这产生了一个非常有用的垂直向量判据：$\boldsymbol{v} \cdot \boldsymbol{w} = 0$。

> 垂直向量满足 $\boldsymbol{v} \cdot \boldsymbol{w} = 0$。那么 $\|\boldsymbol{v} + \boldsymbol{w}\|^2 = \|\boldsymbol{v}\|^2 + \|\boldsymbol{w}\|^2$。（3）

这是最重要的特殊情况。它让我们回到 $90^\circ$ 角和勾股定理 $a^2 + b^2 = c^2$。对于垂直向量（$\boldsymbol{v} \cdot \boldsymbol{w} = 0 = \boldsymbol{w} \cdot \boldsymbol{v}$）的代数运算很简单：

$$
\|\boldsymbol{v} + \boldsymbol{w}\|^2 = (\boldsymbol{v} + \boldsymbol{w}) \cdot (\boldsymbol{v} + \boldsymbol{w}) = \boldsymbol{v} \cdot \boldsymbol{v} + \boldsymbol{v} \cdot \boldsymbol{w} + \boldsymbol{w} \cdot \boldsymbol{v} + \boldsymbol{w} \cdot \boldsymbol{w} = \|\boldsymbol{v}\|^2 + \|\boldsymbol{w}\|^2. \quad \text{(4)}
$$

其中两项为零。请注意 $\|\boldsymbol{v} - \boldsymbol{w}\|^2$ 也等于 $\|\boldsymbol{v}\|^2 + \|\boldsymbol{w}\|^2$。

**例 2**  
向量 $\boldsymbol{v} = (1, 1)$ 与 $x$ 轴成 $45^\circ$ 角。  
向量 $\boldsymbol{w} = (1, -1)$ 与 $x$ 轴成 $-45^\circ$ 角。  
它们的和 $\boldsymbol{v} + \boldsymbol{w}$ 是 $(2, 0)$。差 $\boldsymbol{v} - \boldsymbol{w}$ 是 $(0, 2)$。  

因此，向量 $(1, 1)$ 与 $(1, -1)$ 之间的夹角为 $90^\circ$。它们的点积为 $\boldsymbol{v} \cdot \boldsymbol{w} = 1 - 1 = 0$。这个直角三角形满足 $\|\boldsymbol{v}\|^2 = 2$，$\|\boldsymbol{w}\|^2 = 2$，且 $\|\boldsymbol{v} - \boldsymbol{w}\|^2 = \|\boldsymbol{v} + \boldsymbol{w}\|^2 = 4$。