---
title: "One-Stage Absolute Human Mesh Recovery"
authors: "Xinyao Liao, Wanjuan Su, Chen Zhang, Ximeng Li, Wenbing Tao"
venue: "IEEE Transactions on Visualization and Computer Graphics, 32(7)"
year: 2026
reading_date: 2026-12-17
status: skimmed
tags:
  - global-human-motion
  - world-coordinate
  - human-mesh-recovery
  - scene-understanding
---

# One-Stage Absolute Human Mesh Recovery

## 基本信息

- **作者：** Xinyao Liao, Wanjuan Su, Chen Zhang, Ximeng Li, Wenbing Tao
- **会议/期刊：** IEEE Transactions on Visualization and Computer Graphics, 32(7), pp. 5198–5209
- **年份：** 2026
- **阅读日期：** 2026-12-17
- **阅读状态：** `skimmed`
- **标签：** `global-human-motion`, `world-coordinate`, `human-mesh-recovery`, `scene-understanding`
- **论文：** https://doi.org/10.1109/TVCG.2026.3664111
- **代码：** 暂无已核验的官方代码仓库
- **数据集：** 论文摘要称使用三种数据集；可访问的官方摘要未列出名称及样本量，待全文核验
- **项目主页：** https://hongsong-wang.github.io/TVCG2026/

## 一句话总结

通过并行估计人体根位置与人体网格，并用场景—图像信息聚合模块连接两条分支，在单阶段端到端框架中提升绝对/世界坐标人体网格恢复的精度与推理效率。

## 研究问题与动机

传统 HMR 主要优化相机坐标系下的姿态与形状，绝对人体网格恢复还必须解决人体在场景中的根位置定位，以及场景几何与人体局部外观之间的信息耦合。若根位置和人体网格分阶段估计，误差可能逐级传递；若采用复杂优化，推理成本也会增加。本文尝试将 root position estimation 与 human mesh regression 放入一个统一的单阶段模型，并通过场景信息建立两条分支间的联系。

## 核心方法

模型由两个并行分支组成：一支估计人体根位置，另一支回归人体网格；核心的 scene-image information aggregation module 聚合场景与图像信息，以促进两分支的信息交换和端到端训练。作者将其定位为 one-stage absolute HMR，而非先检测/估计人体再独立执行全局坐标变换的多阶段流程。可访问的官方摘要没有披露模块内部算子、损失函数及坐标参数化细节，需以正式论文全文为准。

## 数据集与评价指标

- **数据集：** 官方摘要明确为三种不同数据集，但没有在摘要页给出名称、样本数或划分方式；目前不补写未经核验的名称。
- **指标：** Global MPJPE（GMPJPE）与 MPJPE；论文摘要另报告推理时间比较。
- **评价重点：** 世界坐标/绝对根位置误差、人体关节误差与推理效率。具体坐标对齐协议和硬件条件仍待全文核对。

## 主要结果

官方摘要报告，相比此前 SOTA，GMPJPE 下降 72.3 mm（27.32%），MPJPE 下降 25.6 mm（27.26%）；作者同时称模型具有最低推理时间。由于可访问摘要未列出各数据集的绝对误差、baseline 名称及运行硬件，以上降幅不应被解读为跨数据集统一的绝对性能值。

## 优点

- 将全局根位置和人体网格恢复置于一个单阶段架构中，目标与 world-coordinate HMR 的核心误差来源直接对应。
- 以场景—图像信息聚合连接两个并行分支，提供了一个可与“先局部人体、再全局定位”管线对照的设计。
- 报告了 GMPJPE 与 MPJPE 两类指标，而非仅以局部姿态精度代表绝对恢复质量。

## 局限

- **已知信息边界：** 官方公开摘要未列出三种数据集名称、样本量、划分协议、详细 baseline、硬件与具体推理速度；这些内容必须在全文中复核。
- **推断：** 若训练/测试场景分布相近，场景分支可能学习数据集特定布局；需要跨场景、跨相机和未见环境验证。
- **推断：** “absolute”结果仍需检查尺度、相机姿态误差与人体根位置误差是否分别报告，避免 GMPJPE 的改善掩盖误差来源。

## 个人评价

该论文值得作为轻量级单阶段 absolute HMR 对照，特别适合检查场景特征是否能改善 root translation。它与显式 camera-human mutual refinement 不完全等价：从摘要看，重点是 scene-image 与人体两分支聚合，并未证实相机参数也在网络中联合优化。复现时应把相机轨迹误差、根平移误差、局部姿态误差分开报告。

## 与我的研究关联

对 moving-camera world HMR，可将其双分支思路作为 scene-conditioned root estimation baseline，与现有 camera trajectory / human mesh 联合优化路线比较。对滑雪与双 360° 相机研究，可把 scene-image aggregation 改成多视角共享场景 token，并测试它是否改善尺度和根位置；但这是**推断性迁移建议**，需先验证该方法对动态相机、广角畸变和稀疏视角的适用性。对临床步态，可将世界坐标根轨迹与局部关节运动分离评价，检查场景先验是否引入采集环境偏差。

## 后续阅读

- 优先阅读全文的方法与实验章节，核实三种数据集、split、baseline、GMPJPE 对齐定义和推理硬件。
- 复现双分支消融：去除 scene-image aggregation、共享/独立 backbone、仅 root branch、仅 mesh branch。
- 增加跨场景与相机运动强度分层实验，分别报告 root translation、global joint error、PA-MPJPE 与 FPS。
