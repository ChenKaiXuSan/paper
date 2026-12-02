---
title: "Trust the Ray, Not the Depth: Ray-Lateral Agreement for Multi-View 3D Human Pose Fusion"
authors: "Farnoosh Koleini, Ahmed Helmy, Pu Wang, Xiwu Cao"
venue: "arXiv:2611.23513"
year: 2026
reading_date: 2026-12-03
status: skimmed
tags:
  - multiview-geometry
  - pose-fusion
  - ray-anisotropy
  - sam-3d-body
  - triangulation
---

# Trust the Ray, Not the Depth: Ray-Lateral Agreement for Multi-View 3D Human Pose Fusion

## 基本信息

- **作者：** Farnoosh Koleini, Ahmed Helmy, Pu Wang, Xiwu Cao
- **会议/期刊：** arXiv:2611.23513
- **年份：** 2026
- **提交/发表日期：** 2026-11-17
- **阅读日期：** 2026-12-03
- **阅读状态：** `skimmed`
- **标签：** `multiview-geometry`、`pose-fusion`、`ray-anisotropy`、`sam-3d-body`、`triangulation`
- **论文：** https://arxiv.org/abs/2611.23513
- **代码：** 暂无
- **数据集：** [CMU Panoptic](https://domedb.perception.cs.cmu.edu/)、[Fit3D](https://fit3d.imar.ro/)
- **项目主页：** 暂无
- **论文状态：** 预印本；暂无正式录用核验
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 极高

## 一句话总结

通过沿视线与垂直视线的不同精度建模，免训练融合单目 mesh / 3D keypoints，主要降低不利相机配置下的极端误差。

## 研究问题与动机

单目 HMR 常受假设 focal length 影响，导致即使正确标定相机，独立 mesh 在世界空间仍不一致。普通平均将深度与横向误差等同；普通三角测量则在射线近共线时病态。RLA 的目标是在保留单目深度先验的同时降低横向不一致的观测权重。

## 核心方法

1. 根据真实与假设焦距比修正每点的 z-depth，保持相对身体的深度偏移，再沿观测射线恢复相机空间点并变换至 world frame（Sec. 3.1）。
2. 对单位射线 d 构造精度矩阵 `P = I - dd^T + λ dd^T`；用 `X = (Σ wP)^(-1) Σ wPx` 解析融合。λ=1 退化为加权平均，λ→0 接近 midpoint triangulation；λ>0 改善近共线时的条件数。
3. 按横向残差 `||(I-dd^T)(x-X)||` 计算逐点逐视角权重，以跨相机中位数归一化后 softmax；两轮重加权，共三次 3×3 求解，不需要训练。见 Sec. 3.2–3.3。

## 数据集与评价指标

CMU Panoptic 主序列 171204_pose1：31 台同步 HD 相机、6 人、2,534 帧有效样本，子集实验 507 帧、17 COCO joints；另一个序列 3 人。Fit3D：4 相机、8 人、17,970 帧、12 limb joints，使用 marker-based mocap 参照。主要前端 SAM 3D Body，另测 HMR 2.0 和 CameraHMR；输入为同步标定图像的独立估计，输出统一坐标的点/mesh。指标为 MPJPE、PA-MPJPE（mm），Table 1 统计相机子集的中位数与最大值；Panoptic 留一受试者选择 λ、α，Fit3D 复用。

## 主要结果

| 方法 | Panoptic 双相机中位 / 最差 MPJPE (mm) | Fit3D 双相机中位 / 最差 MPJPE (mm) |
| --- | --- | --- |
| DLT+IRLS | 30.0 / 284.3 | 57.3 / 95.8 |
| Midpoint | 29.6 / 88.2 | 57.2 / 77.7 |
| RLA held-out | 29.4 / 56.0 | 58.5 / 65.4 |

Table 1：Panoptic 三相机 RLA held-out 中位/最差 25.2/37.8 mm，RANSAC 24.9/61.8 mm；四相机为 22.8/32.3 与 22.9/45.5 mm。Sec. 4.5 消融中三相机横向残差 vs 全残差为 25.2 vs 26.1 mm，五相机为 22.1 vs 23.9 mm。未修正时双视角直接平均的中位 MPJPE 为 1,079 mm，两个 pelvis 平均相差 1.8 m（Sec. 4.2）。

## 优点

- 解析方法可与 learned fusion 独立比较，无需训练数据或前端 uncertainty 输出。
- 枚举不同相机子集并报告最大误差，显式检验几何退化，而不只报告平均精度。

## 局限

- 作者指出需要已标定相机和一致 mesh topology，逐点独立融合，没有时序及人体结构先验；仅两个室内数据集、9+8 人，没有多人场景。
- 中位误差并非总优于 RANSAC；混合方法仍可能继承 RANSAC 的极端误差。
- **推断：**双移动全景相机的 R/t 和 stitch seam 偏差会直接污染 ray，不能照搬针孔 z-depth 修正；预印本尚未经核验正式录用，专用代码暂无。

## 个人评价

**推断：**最重要的贡献是将误差精度定义在每条射线的局部坐标中，而不是全局 x/y/z 分轴，也不是简单学习每个关节一个权重。适合成为 CanonFuse3D 的强解析 baseline。

## 与我的研究关联

**推断：**以已知/估计相机姿态将球面单位射线转换到共享 frame，先比较等权、midpoint、RANSAC、RLA、CanonFuse3D，再尝试预测 λ 与 w 的学习版本；按射线夹角、遮挡、相机姿态噪声分桶，报告 MPJPE、P95、worst-subset 和 camera ATE/RPE。不要把 pose fusion 的改善等同于 camera refinement。

## 后续阅读

- 精读 Sec. 3.1–3.3、Table 1、Sec. 4.5。
- 对照 [BoE](2026-boe-geometry-conditioned-depth-triangulation.md) 的独立深度预测与可微三角测量。
- 在双 360 中复现 spherical ray-lateral baseline；用正则 λ 防止近共线退化，检验全景非中心投影与时变外参的影响。
