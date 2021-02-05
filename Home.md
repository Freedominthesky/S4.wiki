这是S4的维基主页，主要分享我对于S4源码的一些理解。如有问题，请多指教。
## rwca.h/rwca.cpp
- SolveLayerEigensystem
    - 功能<br>
      &emsp;&emsp;计算某层的波导模式（假设在z方向上均匀分布）。这层中的介电常数在傅里叶空间表示。本征模有一个z相关项exp(iqz),其中q是z方向上的传播常数。假设电场和磁场有傅里叶展开系数ex, ey, hx, hy, 本征模幅度与它们的关系如下所示：<br>
      \left[ \begin{matrix} -ex \\ ey \\ hx \\ hy \end{matrix} \right] = \left[ \begin{matrix} A & -A \\ B & B \end{matrix} \right] * \left[ \begin{matrix} a \\ b \end{matrix} \right]
      &emsp;&emsp;其中a和b是特定z位置的模幅度。
    - 输入参数
        - omega：工作的角频率
        - n：介电常数展开的傅里叶级数
        - kx：长度为n的数组。介电常数在傅里叶空间展开得到的k矢量的x分量
        - ky：长度为n的数组。介电常数在傅里叶空间展开得到的k矢量的y分量
        - Epsilon_inv
        - Epsilon2
        - epstype
        - q
        - kp
        - phi
        - work
        - rwork
        - lwork
    - 返回参数
    - 实现思路


