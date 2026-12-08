---
title: "Kinematics-Enhanced Global Human Motion Capture with a Moving Monocular Camera and Sparse Inertial Sensors"
authors: "Xueyuan Yang, Jieya Xue, Chao Yao, Xiaojuan Ban"
venue: "arXiv:2612.08160"
year: 2026
reading_date: 2026-12-09
status: skimmed
tags:
  - world-hmr
  - visual-inertial-fusion
  - camera-egomotion
  - kinematics
  - imu
---

# Kinematics-Enhanced Global Human Motion Capture with a Moving Monocular Camera and Sparse Inertial Sensors

## 基本信息

- **作者：** Xueyuan Yang, Jieya Xue, Chao Yao, Xiaojuan Ban
- **会议/期刊：** arXiv:2612.08160（预印本，正式发表暂无核验）
- **年份：** 2026
- **发表/提交日期：** 2026-12-02
- **阅读日期：** 2026-12-09
- **阅读状态：** `skimmed`
- **标签：** `world-hmr`、`visual-inertial-fusion`、`camera-egomotion`、`kinematics`、`imu`
- **论文：** https://arxiv.org/abs/2612.08160
- **代码：** 暂无
- **数据集：** https://cvssp.org/data/totalcapture/；https://virtualhumans.mpi-inf.mpg.de/3DPW/；https://eth-ait.github.io/emdb/
- **项目主页：** 暂无
- **价值类型：** Method Module / Baseline / Related Work
- **阅读优先级：** 高（姿态融合与相机角速度消融）

## 一句话总结

利用骨骼拓扑融合单目视觉及六个 IMU，并借助相机角速度分离自运动，恢复世界坐标人体轨迹。

## 研究问题与动机

单目视觉受深度歧义与遮挡影响；稀疏 IMU 单独使用又存在姿态歧义与位移漂移。文章探索移动相机条件下的联合人体局部姿态与全局轨迹估计。

## 核心方法

将传感器方向变换到相机坐标，依据安装位置将 IMU 与对应关节的 2D 观测结合。骨架图包括解剖连接和可学习全局连接，经过时序建模后用置信度感知残差引入稠密图像特征，预测 SMPL 姿态、体型与足部接触；递归轨迹分支额外输入相机角速度，结合接触约束更新人体根部速度及世界朝向。相机旋转为给定输入，不是本文预测输出。

## 数据集与评价指标

Sec. 4.2：TotalCapture 全库 5 人、约 190 万多视角帧，使用 Camera 1 和真实 IMU 测试；3DPW 全库 60 序列，使用官方测试集与从参考 SMPL 合成的六 IMU；EMDB 全库 10 人、81 序列、58 分钟，全部未用于训练，按 EMDB1/2 评价，IMU 同样由参考姿态模拟。数据规模不等于实际测试样本数。两种方法（本文、WHAM）使用数据集 GT 相机旋转。指标为 MPJPE、PA-MPJPE、PVE、W/WA-MPJPE（100 帧分段对齐）、RTE（整段刚体对齐后按轨迹长度归一化）。

## 主要结果

Tables 1–4：3DPW MPJPE 相较 RobustCap 55.00→48.32 mm，TotalCapture 52.00→44.48 mm。EMDB2 相较 WHAM W-MPJPE 385.07→359.76 mm、RTE 4.63%→3.94%；去除相机角速度后 W-MPJPE 457.20 mm、RTE 10.90%，局部 MPJPE 保持 43.17 mm。图融合改为拼接后 TotalCapture MPJPE 56.93 mm。Table 6 完整 pipeline 20.46 FPS（给定逐帧相机旋转）。

## 优点

真实 IMU 与视觉的互补性在 TotalCapture 局部姿态实验得到检验；图结构与图像特征分别有消融，明确区分相机角速度对全局和局部预测的作用。

## 局限

作者指出仅单人，前端限制速度。推断：使用 GT 相机旋转与从参考姿态模拟的 IMU 使 EMDB/3DPW 结果更接近理想传感器条件，而非真实自由移动视觉惯性部署；足部接触约束不能直接照搬至滑雪的持续滑动，亦未证明 human→camera SE(3) 修正。暂无专用代码或项目主页核验。

## 个人评价

推断：最可信的参考价值是条件化相机角速度的消融和传感器—关节图融合，而不是把其全局轨迹结果作为纯 RGB 未知相机的同等基线。

## 与我的研究关联

推断：在双 360° + SAM 3D Body 中，分开注入相机角速度与人体 IMU；若仅视觉部署，可使用多相机与 mocap/IMU 作为训练或独立验证参照。比较无角速度、估计角速度、GT 角速度，分别报告相机 ATE/RPE、人体 W-MPJPE 与 RTE；对雪板滑动改用合适的接触几何。

## 后续阅读

优先读 Sec. 3 的图融合与轨迹分支、Sec. 4.2、4.5、Tables 2–4。对比已收录 WHAM、BodySLAM++、GRIP。先核实实际 IMU 噪声、同步和相机旋转误差敏感性。

来源说明：独立 HTML 入口不可访问，使用 arXiv 官方 abs 入口提供的正文与实验表格核验；数据链接为既有 benchmark 官方页。未运行复现。
