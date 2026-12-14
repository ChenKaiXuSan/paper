---
title: "A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration, 3D Human Pose Reconstruction, and Markerless Gait Analysis"
authors: "Sergio Mejia-Romero, Joseph Paul Nemargut"
venue: "arXiv"
year: 2026
reading_date: 2026-12-15
status: skimmed
tags:
  - multi-view
  - camera-calibration
  - synchronization
  - triangulation
  - clinical-gait
  - measurement-validity
---

# A Reproducible Multi-Camera Framework for Synchronized Video Acquisition, Calibration, 3D Human Pose Reconstruction, and Markerless Gait Analysis

## 基本信息

- **作者：** Sergio Mejia-Romero, Joseph Paul Nemargut
- **会议/期刊：** arXiv:2612.15574（预印本，正式发表暂无核验）
- **年份：** 2026；官方摘要元数据日期为 2026-09-22，与编号月份不一致，首次提交日期以当前官方元数据为暂定依据，不自行改成 12 月。
- **阅读日期：** 2026-12-15
- **阅读状态：** `skimmed`
- **标签：** multi-view, camera-calibration, synchronization, triangulation, clinical-gait, measurement-validity
- **论文：** https://arxiv.org/abs/2612.15574；全文 https://arxiv.org/pdf/2612.15574
- **代码：** 暂无（Section 15 说明研究材料可合理申请）
- **数据集：** 暂无（含可识别影像，未公开）
- **项目主页：** 暂无
- **价值类型：** Method Module / Related Work
- **阅读优先级：** 高（参考数据采集与误差审计；非先进 HMR baseline）

## 一句话总结

将同步采集、标定、三角测量与步态分析组织为可追踪的测量链，尤其明确区分标定拟合误差与独立三维精度。

## 研究问题与动机

多机位无标记动捕的误差可能来自曝光时间、标定、2D 关键点和三角测量等多个环节。仅报告最终骨架无法识别误差来源。本文的目标是实现可重新处理的模块化采集和分析系统，而非提出新的姿态网络。

## 核心方法

1. AI Scene CAMM Capture 通过 OpenCV/PySide6 保存两路视频、时间戳和 session metadata，Ubuntu/FastAPI 后端处理数据。
2. ChArUco（7×5 格，30 mm square，22 mm marker）估计内参/畸变；配对标定及走廊已知三维点的 PnP-RANSAC 建立公制坐标。
3. 独立检测 COCO-17 关键点，保留置信度和时间戳；仅在两视角有效时三角测量，再以重投影残差和异常点筛选审计结果。MMPose-compatible；UniTransPose 是开发期间候选，不能据此断言全部结果来自该检测器。
4. 分别保存原始和滤波后的轨迹；基于骨盆/踝关节得到步速与候选步态事件。

## 数据集与评价指标

两台 Arducam IMX477、1280×720、30 FPS；23 张标定图、784 对匹配帧；平地走廊和下楼开发试验。未明确独立受试者总数，不是公开大样本 benchmark。指标包括内参 RMS、软件时间戳差、外参拟合重投影、物理尺度诊断及步态变量。没有算法 baseline 对照或独立关节 MPJPE。

## 主要结果

| 指标 | 结果 |
| --- | --- |
| 23-view 内参 RMS（Table 4） | 0.1327 / 0.1641 px |
| 时间戳差均值 / 最大值（Table 5） | 14.63 / 26.80 ms |
| 超过 33.33 ms 的匹配帧 | 0/784 |
| 平地外参拟合重投影（Table 6） | 1.862 / 2.924 px |
| 楼梯实测总落差 / 重建骨盆落差 | 1.98 / 1.434 m（差 27.56%） |
| 局部候选台阶高度 | 0.171 ± 0.012 m，较 0.18 m 的差约 8.6 mm |
| 平地走廊重建 | 17.50 s，骨盆推进 11.20 m，均速 0.663 m/s |

来源：官方 PDF Sections 9.1–9.4、Tables 4–6、12；局部台阶和全局骨盆指标不是同一解剖测量，不能把二者直接等同为精度。

## 优点

- 保留中间结果与原始轨迹，便于定位误差及重新处理。
- 作者明确指出软件时间戳不是曝光同步真值，标定点拟合不是独立 3D RMSE。

## 局限

- 仅固定双相机室内开发试验，不能外推至移动双 360；未使用硬件曝光同步验证或独立全体积 3D 参考点。
- 缺乏动捕/测力台等步态事件验证、算法对比、重复测量以及公开实现；不能据此证明临床精度。
- 尚无联合多相机全局 BA、参数协方差或空间不确定性传播（Section 13）。

## 个人评价

**推断：**最有价值的是逐级质控而非数值领先。亚像素内参残差与明显的全局落差差异可以并存；局部物理尺寸一致不保证人体全局运动正确。不能把该研究作为 GT 精度的证据。

## 与我的研究关联

**推断：**10–12 台相机的三维参考数据应保存 per-camera timestamps、每关节置信度、参与视角、重投影残差与独立动捕对照；用独立留出标定物、OptiTrack 和动态 LED 验证空间/曝光同步。双 360 高速运动需独立评估时间偏差及世界尺度；固定 rig 标定不能直接代替移动相机轨迹估计。临床步态需保留 raw/filtered 对照以防平滑掩盖真实异常。

## 后续阅读

- Sections 4–7：标定、COCO-17、三角测量与可追踪输出。
- Sections 9.1–9.4、13–15：误差证据、限制、数据和代码声明。
- 对照仓库中的 MCPA、RLA、Spatiotemporal Multi-Camera Calibration using Freely Moving People；增加独立空间与时间 GT、相机数量消融。
