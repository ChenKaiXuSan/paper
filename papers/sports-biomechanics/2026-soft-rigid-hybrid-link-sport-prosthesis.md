---
title: "Dynamics Computation of Soft-Rigid Hybrid-Link System and Its Application to Motion Analysis of an Athlete Wearing Sport Prosthesis"
authors: "Sunghee Kim, Yuta Shimane, Taiki Ishigaki, Ko Yamamoto"
venue: "Advanced Robotics"
year: 2026
reading_date: 2026-12-07
status: skimmed
tags:
  - sports-biomechanics
  - prosthesis
  - inverse-dynamics
  - ground-reaction-force
  - emg
  - equipment
---

# Dynamics Computation of Soft-Rigid Hybrid-Link System and Its Application to Motion Analysis of an Athlete Wearing Sport Prosthesis

## 基本信息

- **作者：** Sunghee Kim, Yuta Shimane, Taiki Ishigaki, Ko Yamamoto
- **会议/期刊：** Advanced Robotics, 40(4), 197–211
- **年份：** 2026
- **正式在线发表：** 2026-01-12；arXiv 提交 2026-05-13。
- **阅读日期：** 2026-12-07
- **阅读状态：** `skimmed`
- **标签：** `sports-biomechanics`、`prosthesis`、`inverse-dynamics`、`ground-reaction-force`、`emg`、`equipment`
- **论文：** https://arxiv.org/abs/2605.13192
- **全文：** https://arxiv.org/html/2605.13192v1
- **正式出版：** https://www.tandfonline.com/doi/full/10.1080/01691864.2025.2611426
- **DOI：** 10.1080/01691864.2025.2611426
- **代码：** 暂无
- **数据集：** 暂无
- **项目主页：** 暂无
- **价值类型：** Method Module / Related Work
- **阅读优先级：** 中高（重要论文补读）

## 一句话总结

在统一刚柔耦合动力学模型中显式表示人体骨骼与可变形运动假肢，通过动捕逆运动学和逆动力学估计地面反力及肌肉张力。

## 研究问题与动机

传统刚体骨骼模型不适合直接表达运动假肢的弹性形变和人—装备之间的力传递。本文将软机器人建模方法引入残障运动员运动分析，关注动力学而非视觉姿态估计。

## 核心方法

- 使用 50 个刚性链接、130 DOF 的人体模型与 6 段 piecewise constant strain (PCS) 弹性假肢；实验中每段只优化角应变三自由度，忽略线性应变。
- 通过光学标记位置拟合逆运动学；用 quadratic programming (QP) 逆动力学估计接触力、关节力矩和柔性部件广义力。
- 根据个体 MRI 观察构建截肢相关肌肉模型；对肌肉张力做优化，另以 EMG 与 Hill-type 肌肉模型生成参考估计。
- 实验中设置左足 6 个、假肢 4 个候选接触点；滚动接触由离散点近似。

## 数据集与评价指标

- 单一受试者，右侧小腿截肢，15 岁男性。跑台步行 2.4 km/h，200 Hz 动捕；51 个标记（人体 30、假肢 21）。
- 另采步行及跑步经过三块测力台的动作，比较各轴 GRF 的 RMSE（N）及按预测与实测峰谷范围均值归一化的 rRMSE。
- 两块未截断肌肉（股二头肌长头、半腱肌）的 EMG 衍生张力用于比较；不是直接肌力真值。未报告不同模型的系统性 baseline 比较。

## 主要结果

- 步行 GRF：第三块测力台 z 轴 RMSE 97.84 N（13%），第一块 z 轴 65.59 N（9%）；作者概括步行约 12% rRMSE（Table 1）。
- 跑步 GRF：第二块测力台 y 轴 33.95 N（29%），第三块 z 轴 222.23 N（15%）；不能将步行约 12% 作为全部跑步表现（Table 2）。
- 两块肌肉的张力估计与 EMG 衍生估计之归一化 RMS 差异约 7.48%–12.26%（Table 3，单支撑阶段）。
- 着地和离地阶段误差较大；肌肉优化有时产生持续零张力（Section 4）。

## 优点

明确建模装备变形及接触；测力台和 EMG 提供不同层次的独立测量参照；论文指出误差集中阶段与模型假设，而非仅报告平均值。

## 局限

- 仅一名受试者；不能推广到所有运动员、病理步态或滑雪。
- 依赖标记动捕、个体解剖与假肢模型；没有 RGB 直接估计、公开数据或代码入口核验。
- 接触点离散化不能精确表达滚动接触；EMG 受传感器位置限制且未直接验证截断肌肉；力矩也没有直接实测真值。
- 作者声明无潜在利益冲突。

## 个人评价

**推断：**适合作为人—装备耦合动力学的设计参考，不适合作为视觉 3D 重建数值 baseline。需要比较刚性装备、弹性装备与接触模型消融，才能验证每个建模因素的独立贡献。

## 与我的研究关联

**推断：**滑雪板弯曲、雪杖受力与人体运动耦合；可借鉴刚柔混合模型，但雪面滑动接触不同于假肢滚动接触。先由双 360° 重建人体与装备，使用已知装备几何校验尺度；再用独立测力、鞋垫压力或 IMU 验证接触/负荷 proxy。不要从较低 MPJPE 或模拟肌力直接推出真实关节负荷。临床步态可分步态相位报告误差，对照 RSP3D 的视觉估计边界。

## 后续阅读

- Sections 2.2–2.4、3.2、4.1–4.2；Tables 1–3；Appendix A。
- 对照 RSP3D、OpenCap、BadmintonGRF；检查运动学、外部力、内部肌力是否分别有独立验证。
- 来源：arXiv 作者原稿与出版社官方条目、卷期目录；DOI 跳转暂不可用，出版社检索条目与原稿信息一致。
