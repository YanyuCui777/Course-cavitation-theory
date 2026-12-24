# 02-cfd-cases · OpenFOAM 空化 CFD 算例

## 首选教学算例：空泡溃灭与近壁面溃灭

来源：[Irvise/openfoam_cavitation](https://github.com/Irvise/openfoam_cavitation)（TUM《开源工具热流体仿真》课程项目）

| 算例目录 | 物理场景 | 教学观察点 |
|---|---|---|
| `baseCase_openspace` | 「无限」液体中的气泡溃灭（极坐标轴对称） | 气泡半径演化、压力波传播、barotropic 模型参数初始化 |
| `wallCase` | 近壁面气泡溃灭（轴对称楔形域） | 近壁微射流、壁面压力脉冲——**空蚀机理的直接可视化** |

**环境要求（已验证）**：OpenFOAM.com **v2012**、swak4Foam（`funkySetFields`）、CoolProp；作者报告 Foundation 版 6 / 8 无法运行。流体为水/水蒸气近常压，热物理模型为 `barotropicCompressibilityModel`。

## 其他算例登记

| 仓库 | 求解器/模型 | 适配专题 |
|---|---|---|
| [sergeylesnik/acousticCavitationOpenFOAM](https://github.com/sergeylesnik/acousticCavitationOpenFOAM) | `acousticCavitationCloudFoam`、`coupledHelmholtzMUMPSFoam`（foam-extend 5.0 + MUMPS 5.2.1，Ubuntu 20.04） | 声空化、气泡云与声场耦合 |
| [pm456/compressibleCavitatingInterFoam](https://github.com/pm456/compressibleCavitatingInterFoam) | 可压缩两相 + 空化质量传递源项 | 可压缩性与相变耦合 |
| [AndreiMakhnov/Cavitation-and-gas-release](https://github.com/AndreiMakhnov/Cavitation-and-gas-release) | 空化与气体析出耦合 | 油液系统释气与气蚀 |
| [aqeelahmed168/cavitationCoupledAtomization](https://github.com/aqeelahmed168/cavitationCoupledAtomization) | 液/汽空化 + 外部空气射流耦合 | 喷嘴内空化与雾化 |
| [suryakaundinya/multiphaseChangeEulerFoam](https://github.com/suryakaundinya/multiphaseChangeEulerFoam) | Euler–Euler 相变（OpenFOAM v1712） | 柴油喷嘴气卷吸与空化 |
| [Syphonicc/cavistab-inducer-cfd](https://github.com/Syphonicc/cavistab-inducer-cfd) | 诱导轮空化顺应性 K 与流量增益 | Clark-Y 翼型验证、数值失败案例分析 |
| [KoldskaalEng/CPBMFoam](https://github.com/KoldskaalEng/CPBMFoam) | 群体平衡（PBM）空化求解器 | 气泡尺寸分布输运 |

## 复现记录规范

建议每个算例记录：OpenFOAM 分支/版本、依赖库版本、网格与时间步长、状态方程与空化模型参数、初始气核半径，以及与文献/实验的对比曲线。

## 待补充

- [ ] 课程专用低网格量算例（普通机房可运行）
- [ ] 气泡半径、壁面压力峰值、空蚀风险指标的后处理脚本
