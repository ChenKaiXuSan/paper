---
title: "Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video"
authors: "Dror Moran, Uri Patish, Itai Druker, Wojciech Zielonka, Egor Zakharov"
venue: "arXiv:2612.02040"
year: 2026
reading_date: 2026-12-04
status: skimmed
tags:
  - global-human-motion
  - moving-camera
  - human-scene-reconstruction
  - metric-scale
  - temporal-alignment
  - spatialtrackerv2
---

# Recovering Humans in Context: Joint 4D Scene and Human Body Reconstruction from Monocular Video

## 基本信息

- **作者：** Dror Moran, Uri Patish, Itai Druker, Wojciech Zielonka, Egor Zakharov
- **会议/期刊：** arXiv:2612.02040；2026-12-01 首次提交，预印本，未核验正式录用。
- **年份：** 2026
- **阅读日期：** 2026-12-04
- **阅读状态：** `skimmed`
- **标签：** `global-human-motion`、`moving-camera`、`metric-scale`、`temporal-alignment`
- **论文：** https://arxiv.org/abs/2612.02040 ；[全文 v1](https://arxiv.org/html/2612.02040v1)
- **代码：** 暂无
- **数据集：** [EMDB](https://eth-ait.github.io/emdb/)、[RICH](https://rich.is.tue.mpg.de/)（论文使用的既有数据；另使用 BEDLAM、3DPW）
- **项目主页：** 暂无
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 极高（推断）

## 一句话总结

HiC 从冻结的 SpatialTrackerV2 时空 tokens 学习人体恢复分支，再利用人体尺度锚定、滑窗 SE(3) 拼接和深度校正输出一致的世界坐标人体与场景。

## 研究问题与动机

单帧在线 HMR 的时间上下文有限，离线全序列优化开销大；人体和相机/场景深度各自估计容易发生尺度错配、漂移和抖动。HiC 试图在局部固定延迟条件下统一三种输出。

## 核心方法

1. 输入单目 RGB 滑窗；输出逐帧内外参、稠密深度/点云和多人 SMPL-X。SpatialTrackerV2 冻结；新训练人体编码器由 12 个交替的帧内/跨帧注意力块组成，接 Multi-HMR 式检测与人体头，采用 Hungarian matching 关联人物。
2. Scale Alignment：对有效人体像素取 rendered human depth / scene depth 的跨帧中位数，得到每窗口一个尺度，应用于点云及相机平移。
3. Temporal Stitching：在重叠帧用 SVD Procrustes 求 SE(3) 对齐到前一窗口，不再拟合尺度；对平移、深度和内参线性混合，对旋转做 NLERP。
4. Human-Depth Alignment：取有效像素场景深度减人体渲染深度的中位数，沿相机 z 轴修正单个人体平移。训练使用检测、SMPL-X 参数、pelvis-relative 3D 和 2D 重投影损失；无显式时序平滑训练损失。
5. 推理窗 32 帧、重叠 7 帧；训练每次采样 24 帧，2 A100、150 epochs。以上见 §§3、4.5。

## 数据集与评价指标

BEDLAM 合成训练，EMDB-2 与 RICH 世界坐标测试，3DPW/EMDB-1 局部测试。EMDB 官方全库为 10 人、81 段、58 分钟；HiC 实际测试序列数未明确核验，不能把全库数量当测试样本。W-MPJPE 使用每 100 帧段首两帧相似对齐；WA-MPJPE 使用段内全部帧相似对齐；RTE 使用全序列刚性对齐并按 GT 位移归一化。局部指标为 MPJPE、PA-MPJPE、PVE，另报告 jitter（原文单位 10^1 m/s³）及 FPS。

## 主要结果

原文 Tables 1–3：

| 方法 / 设置 | EMDB-2 W-MPJPE (mm) | WA-MPJPE (mm) | RTE (%) |
| --- | ---: | ---: | ---: |
| WHAM | 354.8 | 135.6 | 6.0 |
| Human3R-HR | 267.9 | 112.2 | 2.2 |
| HiC | 215.5 | 87.1 | 2.5 |
| HiC w/o scale alignment | 1122.2 | 472.4 | 13.1 |

RICH W-MPJPE 由 Human3R-HR 的 184.9 降至 162.4 mm；EMDB-2 jitter 由 Human3R 的 232.1 降至 167.6。去除 human-depth alignment 时 jitter 为 217.2，去除 blending 时为 187.2（但 W-MPJPE 214.2 略优于完整模型）。A100 速度 2.92 FPS 对 Human3R 2.85 FPS。局部 EMDB-1 MPJPE 86.2 mm，高于 Human3R-LR 82.9 mm，非全面最优。

## 优点

- 用稠密跟踪特征提供时空上下文，避免必须处理整段视频。
- 尺度、深度校正与拼接机制均清晰可分离；消融揭示尺度对全局误差、blending 对 jitter 的贡献。

## 局限

- 作者指出 518 输入分辨率限制局部精度；遮挡、高速运动、噪声深度或重叠不足会破坏对齐。
- 推断：2.92 FPS 及 32 帧缓存不是通常意义的实时 30 FPS；未报告独立 camera ATE/RPE 定量消融，不能把人体指标改善视为完整相机 SE(3) 双向优化的证据。分段相似对齐也不能证明绝对尺度完全正确。
- 单目设置；未验证双移动 ERP 相机，代码和独立项目入口未核验。

## 个人评价

推断：最值得复现的是窗口级尺度与重叠区对齐，而非整套新人体 encoder。与 COHERE4D 的共享尺度不同，HiC 使用局部窗口尺度；与 ScaleCurve 的逐增量时变尺度也不同。应比较两者在漂移和尺度跳变下的表现。

## 与我的研究关联

推断：双360°滑雪可保留各物理相机的独立轨迹，以同步人体表面及跨相机静态点作为共同约束，对比固定尺度、逐窗口尺度和时变增量尺度；ERP 应使用球面射线/径向距离而非直接套用 z-depth。将窗口边界误差、camera ATE/RPE、全序列刚性对齐人体误差及运动学速度误差独立报告。ClinicalGated 可借鉴冻结时空特征与轻量任务头，但需患者独立验证。

## 后续阅读

- §§3.1–3.2、Tables 1–3、§4.5。
- 对照 [COHERE4D](2026-cohere4d-dense-surface-metric-alignment.md)、[ScaleCurve](2026-scalecurve-temporal-metric-calibration.md)、[Human3R](2026-human3r.md)。
- 推断：做 window size/overlap、人体遮挡和相机扰动消融；评价固定延迟、误差累积和独立公制尺度。
