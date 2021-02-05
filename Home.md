这是S4的维基主页，主要分享我对于S4源码的一些理解。如有问题，请多指教。
## rwca.h/rwca.cpp
- SolveLayerEigensystem
    - 功能<br>
      &emsp;&emsp;计算某层的波导模式（假设在z方向上均匀分布）。这层中的介电常数在傅里叶空间表示。本征模
    - 输入参数
        - omega
        - n
        - kx
        - ky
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


