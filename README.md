# 空化理论及应用 · 课程资料库

面向研究生课程「空化理论及应用」的教学资料、开源算例与空蚀损伤研究索引，兼顾**航空油液系统安全**、**低温设备气蚀防护**及**空化监测与 PHM**等工程应用方向。

## 目录结构

| 目录 | 内容 |
|---|---|
| `01-lectures/` | 理论讲义骨架、课件与推导笔记 |
| `02-cfd-cases/` | OpenFOAM 空化 CFD 算例与上机环境说明 |
| `03-bubble-dynamics/` | Rayleigh–Plesset / Keller–Miksis / Gilmore 气泡动力学代码 |
| `04-erosion-and-monitoring/` | 空蚀损伤、ASTM G32 与空化监测/教学演示 |
| `05-lubrication-oil/` | 弹流润滑与油液系统空化（质量守恒空化模型） |
| `06-references/` | 核心文献、DOI 与引用格式 |

> 资源现状说明：GitHub 上空化 CFD 与气泡动力学开源资源丰富，但**专门的空蚀损伤（cavitation erosion）开源算例稀缺**（`cavitation erosion` 仅 3 个结果、`ASTM G32` 仅 1 个），且未检索到系统性的空化课程讲义仓库。本库按「理论—CFD—空蚀—油液系统」链条组织，空蚀实验部分建议结合 ASTM G32 超声振动试验自建数据与后处理代码。

## 开源资源索引

星标数为 2026-12 检索值，仅供参考。

### 一、空化 CFD 算例（OpenFOAM 系）

| 仓库 | ★ | 核心内容与适配点 |
|---|---|---|
| [Irvise/openfoam_cavitation](https://github.com/Irvise/openfoam_cavitation) | 9 | **最推荐的教学算例**：TUM 课程项目，`cavitatingFoam` 模拟空泡溃灭，含「无限液体中气泡」`baseCase_openspace` 与「**近壁面气泡溃灭**」`wallCase`，附 `report/`、`papers/`、`postProcessing/`；需 OpenFOAM.com **v2012** + swak4Foam + CoolProp |
| [sergeylesnik/acousticCavitationOpenFOAM](https://github.com/sergeylesnik/acousticCavitationOpenFOAM) | 21 | 声空化求解器集合（`acousticCavitationCloudFoam`、`coupledHelmholtzMUMPSFoam`）：Helmholtz 频域声场 + 离散气泡云 + URANS，含 `run/` 算例；foam-extend 5.0 + MUMPS，配套 [cavitationBubbleModeling](https://github.com/sergeylesnik/cavitationBubbleModeling) |
| [pm456/compressibleCavitatingInterFoam](https://github.com/pm456/compressibleCavitatingInterFoam) | 7 | 可压缩两相流耦合空化质量传递源项 |
| [AndreiMakhnov/Cavitation-and-gas-release](https://github.com/AndreiMakhnov/Cavitation-and-gas-release) | 3 | **空化与气体析出耦合**，贴合油液系统释气/气蚀问题 |
| [aqeelahmed168/cavitationCoupledAtomization](https://github.com/aqeelahmed168/cavitationCoupledAtomization) | 5 | 空化与喷雾雾化耦合，可衔接燃油喷嘴与燃烧方向 |
| [suryakaundinya/multiphaseChangeEulerFoam](https://github.com/suryakaundinya/multiphaseChangeEulerFoam) | 0 | 柴油喷嘴气卷吸与空化，Euler–Euler 相变求解器 |
| [Syphonicc/cavistab-inducer-cfd](https://github.com/Syphonicc/cavistab-inducer-cfd) | 0 | 诱导轮空化顺应性 K 与流量增益，含 Clark-Y 翼型验证与**失败尝试的负面结果记录** |
| [KoldskaalEng/CPBMFoam](https://github.com/KoldskaalEng/CPBMFoam) | 0 | 群体平衡（PBM）空化求解器，2026-12 新库 |

### 二、气泡动力学与理论教学

| 仓库 | ★ | 核心内容 |
|---|---|---|
| [polycfd/apecss](https://github.com/polycfd/apecss) | 28 | **理论课首选**：RP / Keller–Miksis / Gilmore 三模型、声发射、多气泡声学相互作用、冲击波形成与衰减、非牛顿与粘弹性介质；附 JOSS 论文、PDF 文档、`examples/` 与 `reference-data/`，`run_all.sh` 一键复现 |
| [comp-physics/PyCav](https://github.com/comp-physics/PyCav) | 8 | Jupyter 教学代码：多分散气泡群空化、统计矩积分、蒙特卡洛验证 |
| [stromatolith/RP_Bubble](https://github.com/stromatolith/RP_Bubble) | 12 | 极简 Python Rayleigh–Plesset 脚本，适合课堂即时演示 |
| [fslab-heu/unified-bubble-theory](https://github.com/fslab-heu/unified-bubble-theory) | 17 | 统一气泡理论，覆盖不同工况下的气泡动力学 |
| [X-X-Liang/LIBDAR](https://github.com/X-X-Liang/LIBDAR) | 11 | MATLAB：激光诱导气泡动力学、声辐射与能量分配 |
| [HenannResearchGroup/SphericalBubbleDynamics](https://github.com/HenannResearchGroup/SphericalBubbleDynamics) | 11 | MATLAB 球形气泡动力学建模 |
| [comp-physics/PyQBMMlib](https://github.com/comp-physics/PyQBMMlib) | 11 | 气泡群矩方法（QBMM）Python 扩展；另有 Mathematica 版 [QBMMlib](https://github.com/comp-physics/QBMMlib) |
| [hanfengzhai/BubbleNet](https://github.com/hanfengzhai/BubbleNet) | 18 | 物理信息神经网络反演气泡动力学，前沿拓展阅读 |

### 三、润滑与油液系统空化

- [ErikHansenGit/EHL](https://github.com/ErikHansenGit/EHL)（62★，MATLAB）：弹流润滑 Reynolds 方程有限体积求解，含**质量守恒空化（cavity fraction）**、弹性变形、剪切变稀与 Roelands/Dowson–Higginson 关系
- [haukegravenkamp/GridapReynoldsEquation](https://github.com/haukegravenkamp/GridapReynoldsEquation)（7★，Julia）：含空化的 Reynolds 方程有限元解
- [LorenzoVallisa/Finite-Element-analysis-of-the-Reynolds-lubrication-equation-with-cavitation](https://github.com/LorenzoVallisa/Finite-Element-analysis-of-the-Reynolds-lubrication-equation-with-cavitation)（7★，MATLAB）：罚函数施加下界约束的含空化润滑方程有限元
- [alfredojaramillo/tribo-reyrayple](https://github.com/alfredojaramillo/tribo-reyrayple)：Reynolds–Rayleigh–Plesset 空化模型求解器

### 四、空蚀损伤、监测与教学演示

- [Abhishek1033ubuntu/dynamic-seal-cavitation-study](https://github.com/Abhishek1033ubuntu/dynamic-seal-cavitation-study)：旋转轴唇形密封空蚀，含 **ASTM G32** 蒙特卡洛验证与 2D FDTD 波传播
- [DolBich/cavitation-erosion-cnn](https://github.com/DolBich/cavitation-erosion-cnn)：超声空蚀铝箔损伤的 CNN 估计（含数据）
- [Shah-shp/liquid-zinc-cavitation-erosion](https://github.com/Shah-shp/liquid-zinc-cavitation-erosion)：定向凝固 Fe-B-Si 合金在流动液态锌中的空蚀数据
- [Tao-of-Sailing/pump-phm-simulator-demo](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo)（6★）：**中文界面**、免安装 WebGL 3D 轴向柱塞泵教学模拟器，含「入口低压与磨损耦合/空化」场景，可直接课堂演示（[在线入口](https://tao-of-sailing.github.io/pump-phm-simulator-demo/zh.html)）
- [JonathanTSilva/research-pump-cavitation](https://github.com/JonathanTSilva/research-pump-cavitation)（11★）：电流特征 + 机器学习诊断液压泵空化
- [JulioGalindo/HydroCavitationAI](https://github.com/JulioGalindo/HydroCavitationAI)（3★）：水轮机空化实时检测工具包

## 建议的课程主线

1. **理论推演**：由 Rayleigh–Plesset 方程出发，经 Keller–Miksis / Gilmore 模型到声辐射与冲击波，配合 APECSS 的 `examples/` 与文献参考数据复现。
2. **溃灭与空蚀机理**：用 Irvise 的 `baseCase_openspace` 与 `wallCase` 对比，展示自由场溃灭与近壁面溃灭的微射流差异，建立「空化 → 近壁溃灭 → 材料空蚀」因果链。
3. **工程系统专题**：润滑与油液系统空化（EHL / 气体析出耦合）+ 空化监测与 PHM（教学模拟器 + 振动/电流诊断）。
4. **空蚀实验与防护**：结合 ASTM G32 超声振动空蚀试验，建立材料失重、表面形貌与防护涂层评价的自有数据集。

## 使用与贡献

- 外部开源算例仅保留链接与说明，使用时遵循各自仓库许可证并按其要求引用原始论文。
- 本库自编讲义、实验指导书与课件如无另行标注，仅供课程教学使用。
