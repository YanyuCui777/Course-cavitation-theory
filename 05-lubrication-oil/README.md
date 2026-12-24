# 05-lubrication-oil · 润滑与油液系统空化

面向航空油液系统安全、低温设备润滑与液压元件气蚀防护专题。

## 开源求解器

| 仓库 | 语言 | 核心内容 |
|---|---|---|
| [ErikHansenGit/EHL](https://github.com/ErikHansenGit/EHL) | MATLAB | 弹流润滑（EHL）有限体积求解器，Reynolds 方程离散含**质量守恒空化（cavity fraction）**；边界元法计算弹性半空间弹性变形；内置剪切变稀、Roelands 黏度与 Dowson–Higginson 密度关系，并考虑载荷平衡 |
| [haukegravenkamp/GridapReynoldsEquation](https://github.com/haukegravenkamp/GridapReynoldsEquation) | Julia | 含空化的 Reynolds 方程稳定化有限元解（Gridap） |
| [LorenzoVallisa/Finite-Element-analysis-of-the-Reynolds-lubrication-equation-with-cavitation](https://github.com/LorenzoVallisa/Finite-Element-analysis-of-the-Reynolds-lubrication-equation-with-cavitation) | MATLAB | 含空化润滑方程有限元分析，演示罚函数施加变量下界约束 |
| [alfredojaramillo/tribo-reyrayple](https://github.com/alfredojaramillo/tribo-reyrayple) | — | Reynolds–Rayleigh–Plesset 空化模型数值求解器 |

## 关联 CFD 资源

- [AndreiMakhnov/Cavitation-and-gas-release](https://github.com/AndreiMakhnov/Cavitation-and-gas-release)：OpenFOAM 框架下的空化与空气析出耦合模型，适合讨论溶解气释放与低压区气核形成。
- [Tao-of-Sailing/pump-phm-simulator-demo](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo)：柱塞泵入口低压与磨损耦合的课堂演示场景。

## 待补充

- [ ] 油液含气量、溶解气析出与空气分离压的课堂算例
- [ ] 低温工况下油液空化边界条件讨论
