---
title: "A Pose-only Geometric Constraint for Multi-Camera Pose Adjustment"
authors: "Shunkun Liang, Banglei Guan, Bin Li, Qifeng Yu, Yang Shang"
venue: "arXiv (related IEEE TPAMI DOI)"
year: 2026
reading_date: 2026-12-07
status: skimmed
tags:
  - multiview-geometry
  - camera-pose
  - bundle-adjustment
  - generalized-camera
  - uncertainty
---

# A Pose-only Geometric Constraint for Multi-Camera Pose Adjustment

## 基本信息

- **作者：** Shunkun Liang, Banglei Guan, Bin Li, Qifeng Yu, Yang Shang
- **会议/期刊：** arXiv；官方 arXiv 元数据关联 IEEE TPAMI DOI，出版方入口未能直接打开，卷期及正式日期暂不确认。
- **年份：** 2026
- **提交日期：** 2026-04-26（v1）
- **阅读日期：** 2026-12-07
- **阅读状态：** `skimmed`
- **标签：** `multiview-geometry`、`camera-pose`、`bundle-adjustment`、`generalized-camera`、`uncertainty`
- **论文：** https://arxiv.org/abs/2604.23704
- **全文：** https://arxiv.org/html/2604.23704v1
- **DOI：** 10.48550/arXiv.2604.23704；arXiv 列出关联 DOI 10.1109/TPAMI.2026.3681272。
- **代码：** 暂无
- **数据集：** https://www.eth3d.net/ ；https://www.cvlibs.net/datasets/kitti/eval_odometry.php
- **项目主页：** 暂无
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 高（重要论文补读）

## 一句话总结

利用两条基准观测射线隐式表达场景点，使非线性优化只包含相机系统位姿，并根据三角测量不确定性选择基准观测。

## 研究问题与动机

传统多相机 bundle adjustment 同时调整大量三维点和相机位姿，观测规模增大时线性化与内存成本显著上升。本文关注已标定多相机系统的位姿优化，而不是人体姿态预测。

## 核心方法

- Generalized camera model：各相机像素映射为共同 rig 坐标下的射线原点 v 与单位方向 f；支持不同投影模型的统一表达（Section III-A）。
- 用同一场景点的两条 base observations 与相应系统位姿隐式表达该点，再构造其他观测的 pose-only residual；MCPA 与 MCPALR 采用不同残差设计，提供解析 Jacobian。
- Section IV-C：先选方向观测平均方差最小的一条射线，再选使三维不确定性椭球最接近球形的另一条；roundness = sqrt(最小特征值/最大特征值)，兼顾噪声与几何条件。
- Section IV-D：位姿优化后使用考虑射线协方差的统计三角测量恢复三维点。

## 数据集与评价指标

- 合成轨迹；真实 ETH3D 10 个场景，每时刻 4 个相机；KITTI 00–10 共 11 条双目序列、超过 46,000 张图像。
- 基线 MultiCol、BACS、COLMAP RigBA（ETH3D）。评价平均旋转误差（度）、平移误差（百分比）、重投影误差（px）、运行时间、内存。
- 主要实验以扰动 GT 位姿初始化；KITTI 07、09 另采用真实特征匹配、相对位姿累积初始化。ETH3D 的相机间尺度来自相对尺度设定，不是独立公制尺度真值。

## 主要结果

- 合成 200 位姿、10,000 点：相对 MultiCol，作者报告内存减少约 19 倍、速度约 2.5 倍（Section V-A）。
- ETH3D Terrains：MultiCol 56.85 s，MCPA 9.51 s；十场景平均加速约 2.29 倍（Table II）。
- KITTI Seq.08：MultiCol 654.01 s，MCPA 171.14 s；11 序列平均约 2.09 倍（Table IV）。
- 实际初始化 KITTI 07：MCPA 旋转 0.947°、平移 11.307%，BACS 1.373°、14.245%；09 为 0.681°、8.296%，BACS 1.385°、10.944%（Table VI）。
- 不同方法的最小重投影误差不一定对应最低相机位姿误差（Table III）。

## 优点

以固定相机内外参及射线几何消除显式点变量；提供观测质量选择、真实初始化测试与运行成本比较，适合研究几何优化效率。

## 局限

- 作者明确假设 rig 已完整标定，尚未将内外参纳入优化。
- 主要实验采用固定 rig 与静态场景点假设；没有独立移动双相机、360° 实拍人体或骨架重建评价。
- **推断：**若将跨时刻运动人体错误当作静态场景点，残差不再成立；同中心裁剪也不能提供独立三角测量基线。专用代码暂无核验。

## 个人评价

**推断：**价值在于降低 camera-only BA 复杂度，而不是证明 human-to-camera refinement。可先比较相同初始位姿和对应点下标准 BA、Schur BA、pose-only 以及不同基准射线选择；同时报告耗时、峰值内存及实际相机误差。

## 与我的研究关联

**推断：**对双 360° 滑雪，每台物理相机内部可以共享刚性几何；左右手之间的相对位姿却随时间变化，不能直接套用固定 rig。可先对静态场景分支应用 pose-only 优化，再测试同刻人体关节观测或人体结构约束；结合 Jojo4D 设计动静态轨迹分离。对实验室多机位 3D 参考点，可比较射线夹角选视角与协方差选视角，并用独立人工关键点或动捕验证。

## 后续阅读

- Sections III、IV-C/D、V-B；Tables II、IV、VI。
- 对照 Jojo4D、LoP3R、RLA；检查少共视、同中心、近共线、外参误差及时间偏移时的退化。
- 事实来源为上述 arXiv 官方全文及数据集官网；出版方 DOI 入口暂不可访问，未采用聚合站出版日期。
