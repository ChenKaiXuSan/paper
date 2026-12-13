---
title: "Markerless pose estimation in badminton: Limited kinematic accuracy but opportunities for consistent pattern detection for in situ performance analysis"
authors: "Julian Q.J. Tan, Chaitanya Dhananjay Jadhav, Smitha Saravanan, Brice Guignard, John Komar"
venue: "PLOS ONE"
year: 2026
reading_date: 2026-12-14
status: skimmed
tags:
  - sports-biomechanics
  - markerless
  - kinematic-validation
  - action-recognition
  - subject-disjoint
---

# Markerless pose estimation in badminton: Limited kinematic accuracy but opportunities for consistent pattern detection for in situ performance analysis

## 基本信息

- **作者：** Julian Q.J. Tan, Chaitanya Dhananjay Jadhav, Smitha Saravanan, Brice Guignard, John Komar
- **会议/期刊：** PLOS ONE 21(12): e0362967，正式开放获取论文
- **年份：** 2026（2026-12-04 发表，2026-11-02 接收）
- **阅读日期：** 2026-12-14
- **阅读状态：** `skimmed`
- **标签：** sports-biomechanics, markerless, kinematic-validation, action-recognition
- **论文：** https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0362967
- **DOI：** 10.1371/journal.pone.0362967
- **代码：** 暂无
- **数据集：** 暂无独立可访问下载入口核验（出版社 Data Availability 明确声明仓储 DOI 为 10.25340/R4/IGKXIC，但本次跳转失败；论文及补充材料可读）
- **项目主页：** 暂无
- **价值类型：** Baseline / Related Work / Dataset（潜在数据资源，未验证下载）
- **阅读优先级：** 高

## 一句话总结

同步光学动捕与单目视频的对照显示，运动学绝对误差较大的视觉骨架仍可支持部分动作识别任务，二者必须独立评价。

## 研究问题与动机

在接近转播视角的单目羽毛球视频中，评估视觉姿态测量是否与标记式参考一致，以及这种姿态是否仍能支撑击球检测、握拍分类和击球类型分类。

## 核心方法

- 同步 Qualisys Track Manager（QTM）和视频；AlphaPose HALPE26（AP）输出二维关键点、MediaPipe BlazePose（BP）输出二维和三维关键点。
- 以关节角、归一化关节间距离构成统一运动特征，Savitzky–Golay 平滑；25 帧、约 0.5 s 的窗口用于分类。
- 比较 CNN1D、RNN、LSTM、Bi-LSTM 和 Random Forest；参考数据亦划分为 2D/3D，以检验深度信息的作用。

## 数据集与评价指标

6 名男性球员，各完成 42 种指定击球组合、每种 5 次，共 1260 次成功击球。最终细粒度分类为 21 类。P1–P5 内部五折按人留一，P6 独立测试；训练重复五个种子。运动学评价 MAE、RMSE、ICC、Bland–Altman 和 nPVI；识别评价 F1。

## 主要结果

- Tables 4–6：角度 MAE 17.00–36.28°，RMSE 24.90–48.02°，ICC 0.02–0.70；最小角度 MAE 为 QTM2D–AP2D，最大为 QTM2D–BP3D（不是统一的真实三维角度误差）。
- Tables 7–9：独立 P6 上 CNN1D 击球检测 QTM2D F1=0.845，QTM3D=0.840；握拍分类 BP2D=0.976、QTM2D=0.949、AP2D=0.931。
- 21 类击球类型分类 CNN1D F1：QTM3D 0.759、BP2D 0.671、AP2D 0.653、BP3D 0.553。BP 的预测深度并未带来识别增益。结果来自原文 Sections 3.1–3.2，不能跨任务直接比较 F1。

## 优点

- 用同一批动作同步采集参考和视觉观测，同时评价测量一致性及下游分类，而非仅用识别结果证明骨架准确。
- 区分真实动捕深度和预测深度，并采用按人独立测试、传统 RF baseline 及多种时序模型。

## 局限

- 仅 6 名男性，单次实验室会话和指定动作，独立测试仅 1 人；非真实比赛自然分布。
- 单目斜视角、遮挡以及解剖标记定义差异影响比较；未验证现代多视角或 SAM 3D Body。
- 作者建议未来增加击球事件精确时间验证和更多参与者。仓储 DOI 本次不可访问，未下载数据或复现。

## 个人评价

**推断：**分类可利用稳定但带偏差的运动模式，因此分类指标与几何精度必须分别解释。二维结果更好不表示真实三维信息无用，而可能反映预测深度噪声。

## 与我的研究关联

**推断：**对滑雪技术分析与临床步态，分别比较 RGB/2D/3D/GT 3D 的同构分类器，独立报告 MPJPE、角度误差、ICC 及 F1；以真实深度作为 oracle 区分三维信息价值与估计误差。不能以 ASD 分类准确率直接支持临床角度测量有效性。受试者级划分及解剖关节定义对齐应贯穿全部实验。

## 后续阅读

- 精读 Sections 2.6–2.8、3.1–3.2、Tables 4–9 和 Discussion 4.1–4.2。
- 与 AthletePose3D、BadmintonGRF 和 OpenCap 的独立几何/动力学验证比较。
- 在双 360 数据上加入 depth-only perturbation、跨视角融合与 GT 3D oracle 实验，并按关节、相位、速度分层评价。
