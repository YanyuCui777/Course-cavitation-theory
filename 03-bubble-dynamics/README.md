# 03-bubble-dynamics · 气泡动力学与理论计算

## 核心工具：APECSS

[polycfd/apecss](https://github.com/polycfd/apecss)（C，MPL-2.0，28★）—— *Acoustic Pulse Emitted by Cavitation in Spherical Symmetry*

- 气泡动力学模型：Rayleigh–Plesset、Keller–Miksis、Gilmore；内置 5 阶自适应步长 Runge–Kutta
- 声发射：不可压 / 准声学 / 完全可压缩三种假设；多气泡声学相互作用与冲击波形成/衰减
- 介质：非牛顿（幂律）与粘弹性（Kelvin–Voigt、Zener、Oldroyd-B）；支持超声造影剂脂质单分子层涂层
- 教学友好：`examples/` 每个案例含 README、`.apecss` 配置、编译脚本、绘图脚本与 `reference-data/`；`./run_all.sh` 一键运行全部并对照文献
- 理论文档：`documentation/APECSS-Documentation.pdf`；[JOSS 论文](https://doi.org/10.21105/joss.05435)、[PoF 论文](https://doi.org/10.1063/5.0131930)

## 其他代码资源

| 仓库 | 语言 | 用途 |
|---|---|---|
| [comp-physics/PyCav](https://github.com/comp-physics/PyCav) | Jupyter | 多分散气泡群空化、统计矩积分与蒙特卡洛验证，含 Keller–Miksis |
| [stromatolith/RP_Bubble](https://github.com/stromatolith/RP_Bubble) | Python | 极简 Rayleigh–Plesset 求解脚本，课堂演示首选 |
| [fslab-heu/unified-bubble-theory](https://github.com/fslab-heu/unified-bubble-theory) | — | 统一气泡理论，覆盖多工况气泡动力学 |
| [X-X-Liang/LIBDAR](https://github.com/X-X-Liang/LIBDAR) | MATLAB | 激光诱导气泡动力学、声辐射与能量分配 |
| [HenannResearchGroup/SphericalBubbleDynamics](https://github.com/HenannResearchGroup/SphericalBubbleDynamics) | MATLAB | 球形气泡动力学建模 |
| [comp-physics/PyQBMMlib](https://github.com/comp-physics/PyQBMMlib) | Python | 气泡群矩方法（QBMM），另见 Mathematica 版 [QBMMlib](https://github.com/comp-physics/QBMMlib) |
| [hanfengzhai/BubbleNet](https://github.com/hanfengzhai/BubbleNet) | Python | 物理信息深度学习反演气泡动力学 |

## 建议课堂演示

1. 用 `RP_Bubble` 对比不同初始半径、驱动压力幅值下的气泡振荡与溃灭时间。
2. 用 APECSS 复现 Rayleigh 溃灭算例，比较 RP / Keller–Miksis / Gilmore 模型在强可压缩性下的差异，并输出声脉冲。
3. 用 `PyCav` 演示多分散气泡群的统计矩演化，衔接 CFD 中的群体平衡模型。

## 待补充

- [ ] 中文注释的 RP / Keller–Miksis 教学脚本
