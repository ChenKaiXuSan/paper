---
title: "Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes"
authors: "Johannes Weidenfeller, Frano Rajič, Dante Boeri, Sergey Prokudin, Siyu Tang"
venue: "arXiv:2611.37946"
year: 2026
reading_date: 2026-12-05
status: skimmed
tags:
  - multiview-geometry
  - bundle-adjustment
  - moving-camera
  - camera-calibration
  - dynamic-reconstruction
  - dense-matching
---

# Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes

## 基本信息

- **作者：** Johannes Weidenfeller, Frano Rajič, Dante Boeri, Sergey Prokudin, Siyu Tang
- **会议/期刊：** arXiv:2611.37946（v1，预印本，首次提交 2026-11-27；正式录用暂无核验）
- **年份：** 2026
- **阅读日期：** 2026-12-05
- **阅读状态：** `skimmed`
- **标签：** `multiview-geometry`, `bundle-adjustment`, `moving-camera`, `camera-calibration`, `dynamic-reconstruction`, `dense-matching`
- **论文：** [arXiv](https://arxiv.org/abs/2611.37946) / [全文](https://arxiv.org/html/2611.37946v1)
- **代码：** [官方仓库](https://github.com/ethz-vlg/jojo4d)（已建仓，当前 README 明示代码待发布）
- **数据集：** [Hi4D 官方数据申请页](https://hi4d.ait.ethz.ch/)（既有评测数据之一；统一 benchmark 独立下载入口暂无核验）
- **项目主页：** [ETH Zürich Jojo4D](https://ethz-vlg.github.io/jojo4d/)
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 极高（紧密相关，近期预印本）

## 一句话总结

同步视角中的运动点也能约束相机外参；将同一时刻跨相机匹配与跨时刻静态匹配共同用于 BA，可提高未知内外参多移动相机的重建精度。

## 研究问题与动机

多台自由移动、未标定相机可共同观测动态场景，但前馈点图不保证几何一致性，常规静态 SfM 又会丢弃运动点。本文希望联合估计相机内外参和时变几何，而非要求所有相机刚性固定。输入为至少两路同步视频，输出相机参数和逐时刻稠密点云；不是专用人体骨架恢复模型。

## 核心方法

1. 用 ARROW 初始化各视频轨迹，拼接并跨相机全局对齐。
2. RoMa v2 双向稠密匹配：同一时刻所有相机对、相邻帧、跨关键帧远距离匹配；按匹配置信度和往返误差筛选。
3. Single-instant tracks 可来自运动人体或静态背景，同一时刻共享三维点；multi-instant tracks 则依赖静态点维系时间坐标系。两类共同进入鲁棒 BA。
4. 联合优化逐帧移动相机 R/t、每台相机固定 pinhole 内参及稀疏点，用 Cauchy 损失抑制不一致观测；共享内参软先验，分两轮求解和过滤。
5. 固定优化后相机，结合匹配置信度、视差与极线误差对深度投票并三角化锚点；以锚点校正 ARROW 点图并填补缺失区域。

## 数据集与评价指标

Table 1：七个数据集共 373 个评测片段（包含不同相机子集，并非 373 名受试者），每段最多 150 帧，2–10 台相机。Hi4D 渲染 144、Perpetua 42、Syn4D 125、CHARGE 24、MultiCamRobolab 18、MV-Kubric 10、DexYCB 10。比较 VGGT、VGGT-Ω、Pi3X、π⁴、OmniX、ARROW-FF、MegaSaM 等及 Sun et al. 多视角优化方法。

RPE-R 和 RPE-t 分别为相对旋转与平移方向角误差（度）；ATE_n 是一次联合 Sim(3) 对齐并按相机范围归一化的轨迹误差（%）；f 为焦距相对误差（%），FoV 为角误差（度）。点云 F1 采用单次相似对齐后 2/5 cm 距离阈值，结合准确率与完整率。各设置取中位数，再按数据集平均。

## 主要结果

| 指标 | 最佳相应 baseline | Jojo4D |
| --- | ---: | ---: |
| RPE-R (°) | 0.66 | 0.36 |
| RPE-t (°) | 1.20 | 0.54 |
| 焦距误差 (%) | 0.96 | 0.63 |
| F1 @ 2 cm (%) | 65.9 | 80.9 |
| F1 @ 5 cm (%) | 84.7 | 91.5 |

Table 4 的 48 场景消融：仅 single-instant tracks 的 RPE-R/RPE-t 为 3.13°/6.83°，仅 multi-instant tracks 为 0.568°/2.53°，完整方法为 0.120°/0.174°。完整方法 ATE_n 为 0.060%。Table 5 保留三角化锚点并局部补全使 F1@2 cm 达 76.0%，只用对齐的 ARROW 点云为 65.6%。两种 track 是互补而非可替代的。

## 优点

- 不要求运动物体跨时间静止，同步多视角仍可利用它们约束相对相机。
- 分别报告相机姿态、内参、点云指标，并通过 track 类型消融验证几何模块。
- 统一协议覆盖不同相机数量、静态/移动混合和多种场景。

## 局限

- 原文 Sections 4.5 / Appendix I：需要同步视频，不估计时间偏差；离线计算，固定 pinhole 内参，强旋转/模糊、缺少共视和背景匹配时会失败，局部点云补全无显式时序一致性。
- ARROW 训练包含 Syn4D；该数据集比较不属于严格训练数据匹配。MultiCamRobolab 的参考相机精度限制差异辨别。
- **推断：**相似对齐指标不能证明绝对公制尺度；没有人体关节、骨长或人体姿态误差的专门验证。官方实现尚未发布。

## 个人评价

**推断：**这是比直接连接几何模型和 HMR 更有约束力的几何基线：动态人体同一时刻可作为 BA 的观测，但其轨迹跨时刻不能被当成静态背景。需区分通用动态点参与 BA 与显式人体结构参与 BA 的贡献。不要把本文称为已实现人体骨架—相机双向修正。

## 与我的研究关联

**推断：**双 360° 雪杖相机可用同一时刻跨相机人体射线/表面对应、跨时刻静态雪场背景对应，分别构造两个因子集合。改为球面投影误差，保留每台物理相机中心约束；同中心虚拟 crop 不能提供真实平移基线。增加 SAM 3D Body 骨长/关节/装备尺度与可见性权重，比较 geometry-only BA、+dynamic tracks、+human structural constraints。用独立 GT 报告 ATE/RPE、尺度漂移和 W-MPJPE，检查高速、低纹理、不同步下的退化。

## 后续阅读

- Sections 3.2–3.5、Tables 2–5、Appendix A.5/I。
- 对比 [Dense Dynamic Scene Reconstruction and Camera Pose Estimation from Multi-View Videos](2026-dense-dynamic-scene-multicamera-camera-pose.md) 与 [RLA](2026-rla-ray-lateral-agreement.md)。
- **推断：**先用同步实验室序列测试仅静态、仅同刻动态、两类联合、再加人体结构；之后检验球面投影和时差扰动。
