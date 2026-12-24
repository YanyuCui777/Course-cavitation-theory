# 04-erosion-and-monitoring · 空蚀损伤、监测与教学演示

> 资源现状：GitHub 上专门的空蚀（cavitation erosion）开源算例与数据极少（`cavitation erosion` 仅 3 条、`ASTM G32` 仅 1 条），现有项目以实验数据集与工程诊断为主，尚无成熟的通用空蚀损伤预测求解器。

## 空蚀与材料损伤

- [Abhishek1033ubuntu/dynamic-seal-cavitation-study](https://github.com/Abhishek1033ubuntu/dynamic-seal-cavitation-study)：旋转轴唇形密封空蚀与流固协同抑制，含 **ASTM G32** 蒙特卡洛验证、2D FDTD 波传播、粘弹性流体优化
- [DolBich/cavitation-erosion-cnn](https://github.com/DolBich/cavitation-erosion-cnn)：从零实现的 CNN，估计超声空蚀造成的铝箔侵蚀（含数据集与分析脚本）
- [Shah-shp/liquid-zinc-cavitation-erosion](https://github.com/Shah-shp/liquid-zinc-cavitation-erosion)：定向凝固 Fe-B-Si 合金在流动液态锌中的空蚀研究数据

## 空化监测与 PHM

- [Tao-of-Sailing/pump-phm-simulator-demo](https://github.com/Tao-of-Sailing/pump-phm-simulator-demo)（6★，Apache-2.0）：**中文界面**、纯静态 WebGL2 交互式 3D 轴向柱塞泵教学模拟器，含「入口低压与磨损耦合（`cavitation`）」场景，覆盖压力波形、振动、HI/RUL 等合成教学信号；[在线中文入口](https://tao-of-sailing.github.io/pump-phm-simulator-demo/zh.html)。注意：所有信号为合成教学仿真，非实测标定数据
- [JonathanTSilva/research-pump-cavitation](https://github.com/JonathanTSilva/research-pump-cavitation)（11★，MATLAB）：基于电流分析与机器学习的液压泵空化故障诊断
- [JulioGalindo/HydroCavitationAI](https://github.com/JulioGalindo/HydroCavitationAI)（3★，Python）：Francis / Pelton / Kaplan 水轮机空化实时检测（SSA-VMD-MSCNN）
- [OWL60/marine-pump-cavitation-ml](https://github.com/OWL60/marine-pump-cavitation-ml)（3★，Python）：船用离心泵早期空化风险预测（物理信息可解释 ML）

## 建议自建实验模块

结合 ASTM G32 超声振动空蚀试验，建立本课程的**空蚀数据与分析代码库**：
- 材料失重—时间曲线、侵蚀率与潜伏期识别
- 表面形貌（坑径/坑深分布）图像后处理
- 空蚀风险指标与 CFD 近壁压力脉冲/微射流速度的关联分析

## 待补充

- [ ] 空蚀试验方案与数据模板
- [ ] 表面形貌与失重曲线后处理脚本
