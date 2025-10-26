24
第一章 向量与矩阵

习题集 1.3

本节介绍了列空间。但目前我们还没有一个计算系统来判断列向量的独立性或相关性。因此，这些问题仍使用整数和小矩阵处理。

1 描述以下矩阵的列空间：一个点、一条直线、一个平面、三维空间中的全部。

$ A_1 = \begin{bmatrix} 2 & 2 \\ 1 & 1 \\ 5 & 6 \end{bmatrix} \quad A_2 = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix} \quad A_3 = \begin{bmatrix} 1 & 5 \\ 2 & 10 \\ 1 & 5 \end{bmatrix} \quad A_4 = \begin{bmatrix} 0 & 0 \\ 0 & 0 \\ 0 & 0 \end{bmatrix} $

2 找出列向量的一个线性组合，使其结果为 (0,0,0)：列空间 = 平面。不允许平凡组合（即每列乘以零）。

哪些列向量依赖于前面的列？
$ A_1 = \begin{bmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \\ 7 & 8 & 9 \end{bmatrix} \quad A_2 = \begin{bmatrix} 1 & 4 & 7 \\ 2 & 5 & 8 \\ 3 & 6 & 9 \end{bmatrix} $

3 描述 $ \mathbb{R}^3 $ 中 B 和 C 的列空间：

$ B = \begin{bmatrix} 1 & 2 \\ 2 & 1 \\ 3 & 3 \end{bmatrix} \quad C = \begin{bmatrix} B & -B \end{bmatrix} \quad \text{(3行，4列)} $

4 使用点积方法（如 (A 的行) · x）计算 Ax 和 By 以及 Iz：

$ Ax = \begin{bmatrix} 2 & 1 & 2 \\ 4 & 2 & 4 \\ 0 & 1 & 0 \end{bmatrix} \begin{bmatrix} 1 \\ 2 \\ 5 \end{bmatrix} \quad By = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 1 & 1 & 1 \end{bmatrix} \begin{bmatrix} 4 \\ 4 \\ 10 \end{bmatrix} \quad Iz = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} z_1 \\ z_2 \\ z_3 \end{bmatrix} $

5 使用 A、B 和 I 的列的组合方式，重复计算相同的 Ax、By 和 Iz，如 $ Ax = 1(\text{第1列}) + 2(\text{第2列}) + 5(\text{第3列}) $。

6 在问题 5 中，A 有多少个线性无关列？B 有多少个线性无关列？A + B 有多少个线性无关列？

7 你能找到两个都具有两个线性无关列的矩阵 A 和 B，使得 A + B 满足：
(a) 1 个线性无关列  
(b) 没有线性无关列  
(c) 4 个线性无关列

8 矩阵的“列空间”包含所有列向量的线性组合。描述 $ \mathbb{R}^3 $ 中 A、B 和 C 的列空间：

$ A = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \quad B = \begin{bmatrix} 2 & 4 \\ 1 & 2 \\ 2 & 4 \end{bmatrix} \quad C = \begin{bmatrix} 1 & 0 & 1 & 2 \\ 0 & 2 & 2 & 4 \\ 0 & 2 & 2 & 4 \end{bmatrix} $

9 找一个 3×3 矩阵 A，其三列线性无关，且所有九个元素均为 1 或 2。在列向量线性无关的前提下，1 的最大可能数量是多少？