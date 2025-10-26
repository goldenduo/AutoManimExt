28  
第一章 向量与矩阵

当 A 是 m 行 n 列，B 是 n 行 p 列时，则 AB 是 m 行 p 列。因此我们需要 mp 个点积。

行方式  
Rows of A  
$ AB = \begin{bmatrix} \text{row 1} \cdot \text{col 1} & \text{row 1} \cdot \text{col 2} \\ \text{row 2} \cdot \text{col 1} & \text{row 2} \cdot \text{col 2} \end{bmatrix} = \begin{bmatrix} 19 & 22 \\ 43 & 50 \end{bmatrix} $ （4）

现在按列方式计算 AB：即 A 的列的线性组合。这是一种向量运算，它生成 AB 的整列。公式 (3) 找到了第一列。现在我们从 A 乘以 b₂ 得到 AB 的第二列中的 22 和 50：

列方式 for Ab₂  
$ Ab_2 = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} \begin{bmatrix} 6 \\ 8 \end{bmatrix} = 6 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 8 \begin{bmatrix} 2 \\ 4 \end{bmatrix} = \begin{bmatrix} 6 \\ 18 \end{bmatrix} + \begin{bmatrix} 16 \\ 32 \end{bmatrix} = \begin{bmatrix} 22 \\ 50 \end{bmatrix} $ （5）

公式 (3) 和 (5) 给出了 AB 的相同两列，正如公式 (4) 所示。两种方法使用相同的 8 次乘法；仅顺序不同。要乘一个 m 行 n 列矩阵 A 与一个 n 行 p 列矩阵 B，我们可以统计小乘法次数：AB 是 m 行 p 列。

行方式：在 AB 中有 mp 个点积，每个点积包含 n 次乘法：总共 $mnp$ 个小乘法  
列方式：AB 有 p 列，每列需要 mn 次乘法：总共 $mnp$ 个小乘法

实际速度取决于矩阵如何存储。我认为列优先存储是通常的做法。请注意，从存储中移动大块矩阵比逐个数字更快。在大型乘法中，使用 BLAS 3（Level 3 基本线性代数子程序）的矩阵-矩阵运算效果最佳。与 Level 1（向量-向量）和 Level 2（矩阵-向量）的比较可在 netlib.org/blas/ 上找到。

到目前为止，我们已使用（行）·（列）点积和（矩阵）·（列）Abⱼ 来相乘 AB。另外两种方式是（行）·（矩阵）和（列）·（行），即将介绍。所有四种方式都使用相同的 $mnp$ 次乘法，但顺序不同以求得 AB。

若 A 和 B 都是 2×2 矩阵，这意味着 $n^3 = 8$ 次小乘法用于 AB。† 见下文。

**AB 通常不同于 BA**

设 $ B = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} $，则 AB 交换了 A 的列。但 BA 交换了 A 的行！

$ AB = \begin{bmatrix} 2 & 1 \\ 4 & 3 \end{bmatrix} \quad BA = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix} = \begin{bmatrix} 3 & 4 \\ 1 & 2 \end{bmatrix} $ （6）

矩阵乘法不是可交换的。一般情况下 $ BA \neq AB $。将 A 左乘 B 是对 A 进行行操作，而右乘 B 是对 A 进行列操作。

**问题** 为什么对换矩阵平方会得到 $ B^2 = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} = I $？

† Strassen 发现，对于 2×2 矩阵，7 次乘法就足够了，代价是额外的加法。对于 n×n 矩阵，这将乘法计数减少到 $n^c$，其中 $c = \log_2 7$，而不是通常的 $c = \log_2 8 = 3$。艰苦的工作已经进一步降低了 c 值。当然 c 不可能低于 2，因为 A 和 B 中所有的 $n^2$ 个元素都必须被使用。找到最小指数 c 是一个极其困难的未解问题。