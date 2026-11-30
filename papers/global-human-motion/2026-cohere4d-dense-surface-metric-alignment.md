---
title: "COHERE4D: Training-Free Dense Surface Alignment for Coherent Metric 4D Human-Scene Reconstruction"
authors: "Zhumei Wang, Shaofei Wang, Xiang An, Mingtao Pei, Siyuan Huang"
venue: "arXiv:2611.32482"
year: 2026
reading_date: 2026-12-01
status: skimmed
tags:
  - world-hmr
  - camera-scale
  - human-scene
  - dense-correspondence
  - training-free
  - moving-camera
---

# COHERE4D: Training-Free Dense Surface Alignment for Coherent Metric 4D Human-Scene Reconstruction

## 基本信息

- **作者：** Zhumei Wang, Shaofei Wang, Xiang An, Mingtao Pei, Siyuan Huang
- **会议/期刊：** arXiv（2026-11-24 v1；正式发表状态暂无核验）
- **年份：** 2026
- **阅读日期：** 2026-12-01
- **阅读状态：** `skimmed`
- **标签：** world-hmr, camera-scale, human-scene, dense-correspondence, training-free, moving-camera
- **论文：** https://arxiv.org/abs/2611.32482
- **代码：** 暂无（作者项目页标注 Coming Soon）
- **数据集：** [EMDB](https://eth-ait.github.io/emdb/)；其他实验数据见原文
- **项目主页：** https://wangzhumei.github.io/cohere4D/
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 极高

## 一句话总结

利用人体 mesh 与场景深度模型在同一像素处的可见表面对应关系，无需重新训练即可估计公制尺度，并在必要时修正人体平移。

## 研究问题与动机

单目人体模型和场景模型分别存在全局定位、绝对尺度问题。接触点校准要求可靠地面和接触，学习式对齐又可能受成对训练数据及分布偏移限制。作者以两种基础模型共同观测的人体表面作为几何桥梁。

## 核心方法

- 冻结人体与场景 backbone，组合 Multi-HMR 2 / SAM 3D Body（3DB）与 DA3 / Pi3X / VGGT-Ω。重叠片段采用 Sim(3) 拼接。
- 使用预测内参、z-buffer 和重心插值构建可见 mesh 表面点，与同像素深度反投影点形成对应；不是简单 3D 最近邻。
- 对应点满足 s p_i ≈ m_i + γ_t，s 为序列共享尺度，γ_t 为逐帧人体平移。通过 RANSAC、Huber 加权和第一片段跨帧内点共识估计 s。
- 将 s 作用于场景深度与相机平移，再以固定 s 和鲁棒中位数估计人体平移；不更新人体局部姿态、形状或整体朝向。可靠内点不足时保留原人体平移。

## 数据集与评价指标

- 3DPW / EMDB-1：HS-CF5 / HS-CF10 衡量可见人体表面和预测场景的内部几何一致性。
- BEDLAM2 / Bonn：P-Err、AbsRel、δ<1.25、ATE、RPE-t；位置误差单位 cm，以首帧刚体对齐，不使用 GT 尺度修正。
- BEHAVE（Sub05, camera 2）、RICH、EMDB-2：G-MPJPE（仅首帧对齐全序列）、W-MPJPE / WA-MPJPE（100 帧分段对齐）、RTE。EMDB 全库 10 人、81 序列、58 分钟（官方数据页）；本文各实验精确样本数未明确核验，不把全库规模视为测试规模。
- 原文：https://arxiv.org/html/2611.32482v1 ，Sections 3–4、Appendix B。

## 主要结果

| 设置 | 指标 | baseline | COHERE4D |
| --- | --- | ---: | ---: |
| Bonn，Pi3X + Multi-HMR 2 | P-Err (cm) | 30.48 | 13.08 |
| Bonn，Pi3X + 3DB | ATE (cm) | 8.70 | 5.65 |
| BEDLAM2，Pi3X + Multi-HMR 2 | ATE (cm) | 17.41 | 10.85 |
| EMDB-2，HAC vs 3DB + VGGT-Ω（仅尺度） | G-MPJPE | 2594.9 | 1203.9 |
| EMDB-2，同上 | W-MPJPE | 197.3 | 152.9 |

Tables 3–4。Table 5 中 EMDB-2 的 3DB+Pi3X G-MPJPE 从 raw 5359.4 降至仅尺度 2303.4，加入人体平移修正反而为 2308.8。作者报告稳定阶段对齐开销约 4 ms/frame（RTX 4090），整体 6–14 FPS，非所有组合均 14 FPS。

## 优点

- 同像素密集几何约束不要求脚部静止或平地接触。
- 不用真值尺度对齐的相机评估直接检验公制尺度；区分全序列漂移与短时分段误差。
- 不同冻结 backbone、尺度和人体平移消融具有可解释性。

## 局限

- 原文 Appendix B.15：大视角变化、远距离人体会恶化前景几何；多人身份关联错误、jitter 与 foot sliding 未被显式解决。
- **推断：**第一片段估计共享尺度不能直接纠正所有后续局部尺度漂移；相机旋转及人体关节姿态未被联合修正，不能称为 full SE(3) camera-human mutual refinement。
- **推断：**滑雪服、雪杖、缝合全景畸变可能破坏 mesh 与场景深度的表面对应。HS-CF 内部一致性并不保证独立真实几何精度。

## 个人评价

**推断：**与 ScaleCurve 的时变接触尺度和 HAC 的接触约束互补，尤其适合不可靠地面接触的运动。应先复现无训练的 scale-only baseline，再研究何时信任人体平移或 scene depth，而不是默认两个方向都能提高精度。

## 与我的研究关联

**推断：**双360°滑雪可使用 SAM 3D Body + panorama geometry，基于各自射线生成相机局部稠密对应，并以独立已知装备长度和 OptiTrack GT 验证尺度。比较 contact-only、dense-surface-only、hybrid、time-varying scale 与 full SE(3) correction，分别报告 camera ATE/RPE、W-MPJPE、G-MPJPE、失败率。注意 ERP radial range 与 pinhole Z-depth 的转换；不能直接假设虚拟透视相机与真实双相机共享投影中心。

## 后续阅读

- Sections 3.2–3.3、Appendices A.1–A.2、B.6–B.10、B.15。
- [ScaleCurve](2026-scalecurve-temporal-metric-calibration.md)、[HAC](2025-humans-as-checkerboards.md)。
- **推断：**在独立 GT 下进行可见面积、尺度漂移、前景污染与相机角度分层消融；用首帧 SE(3) 对齐而非 Sim(3) GT 对齐检验尺度。
