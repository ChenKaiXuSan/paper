---
title: "Body of Evidence: Triangulating 3D Human Pose with Geometry-Conditioned Depth"
authors: "Erik Brorsson, Kilian Freitag, Josef Bengtson, Kristofer Bengtsson, Lars Hammarstrand, Knut Åkesson, Fredrik Kahl"
venue: "arXiv:2611.21044"
year: 2026
reading_date: 2026-11-29
status: skimmed
tags:
  - multiview-pose
  - triangulation
  - depth
  - occlusion
  - reliability
---

# Body of Evidence: Triangulating 3D Human Pose with Geometry-Conditioned Depth

## 基本信息

- **作者：** Erik Brorsson, Kilian Freitag, Josef Bengtson, Kristofer Bengtsson, Lars Hammarstrand, Knut Åkesson, Fredrik Kahl
- **会议/期刊：** arXiv 预印本（正式发表暂无核验）
- **年份：** 2026
- **首次提交：** 2026-11-16
- **阅读日期：** 2026-11-29
- **阅读状态：** `skimmed`
- **标签：** multi-view pose, depth-aware triangulation, sparse views
- **论文：** https://arxiv.org/abs/2611.21044
- **代码：** 暂无
- **数据集：** https://github.com/CMU-Perceptual-Computing-Lab/panoptic-toolbox （CMU Panoptic 官方下载工具；原站本次访问失败）
- **项目主页：** 暂无
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 高

## 一句话总结

BoE 利用人体整体结构预测各相机中的关节深度，并将深度与二维观测共同放入可微三角测量，尤其改善稀疏视角下的三维姿态恢复。

## 研究问题与动机

普通二维三角测量需要足够的有效多视角观测；若关节仅在一台相机中可见，只能确定一条射线，无法独立确定深度。BoE 在几何框架中引入学习式深度约束，同时利用已恢复人体结构逐层更新深度。其目标不是估计相机参数，而是利用已知标定改善人体重建。

## 核心方法

- ResNet-50 提取图像特征；四层 decoder 以初始人体三维 queries 投影至各视角，更新二维关节与置信度。
- Geometry-conditioned depth：把其他关节在相机坐标中的参考深度编码为特征；Target-Depth Masking (TDM) 去掉目标关节自身的参考深度，保留图像特征，防止复制当前深度；Pose-context modeling 使用关节间自注意力。两套 MLP 分别预测绝对相机深度和 sigmoid gate。
- Learnable depth-aware triangulation (LDAT)：已知投影矩阵 P=K[R|t]，二维观测形成 DLT 方程，另加深度约束 [r3^T, t3-z] X_h=0；分别使用二维置信度和深度 gate 加权，堆叠方程后 SVD 求齐次三维点。更新三维人体再反馈至下一层。
- DropView 随机保留相机，训练时联合监督姿态分类、3D、2D 和绝对深度。权重通过重建任务学习，不是直接监督的误差概率。

## 数据集与评价指标

- 训练仅使用 CMU Panoptic 标准五相机 CMU0 train/test split；不微调测试 3–7 台相机及 CMU1–4 新布局。独立受试者/实际训练帧总数在本次核验的实验段未明确列出，不将相机数量当作样本量。
- 跨场景测试 Campus、Shelf；官方 Panoptic 工具提供同步视频、标定与三维标注。
- AP25 是 25 mm 阈值的 AP，mAP 对 25/50/75/100/125/150 mm 阈值求均值；MPJPE 单位 mm；Campus/Shelf 用 PCP。
- 主模型三次独立训练取均值，消融为单次训练；训练 40 epochs，4 epoch warmup。来源：Section 4.1、Supplement 6。

## 主要结果

| 方法 | CMU0 五相机 AP25 | MPJPE (mm) | 三相机 AP25 |
| --- | ---: | ---: | ---: |
| MVGFormer | 92.3 | 16.0 | 44.6 |
| MV-SSM | 93.5 | 15.7 | 55.4 |
| BoE | 93.7 ± 0.4 | 15.4 ± 0.2 | 66.0 ± 1.8 |

- 新相机布局平均 AP25 为 82.0，对比 MV-SSM 78.6；CMU3 移除深度分支使 AP25 下降 18.3 点。
- CMU3 中仅一台相机可见的关节，TDM 将平均深度误差从 62.0 降至 38.3 mm（Table 5 / Supplement Table 7）。
- Campus PCP 26.6，低于 MV-SSM 67.3；Shelf PCP 87.7，对比 88.0。不能把跨布局优势等同于跨场景优势。
- 来源：原文 Tables 1–5、Supplement Tables 6–7。

## 优点

- 二维与深度约束的权重分开建模，稀疏观测时仍可求解。
- 对目标深度的 masking 与 DropView 有明确消融证据。
- 比较不同相机数量与未见布局，并报告跨场景弱点。

## 局限

- 作者明确指出无法恢复所有相机均不可见的关节，Campus 跨场景迁移较弱。
- **推断：**依赖可信的相机标定及绝对深度监督，不能直接声称 calibration-free 或 camera-human mutual refinement；双移动相机、球面投影、雪地和高速运动均待验证。
- 专用代码/权重本次未核验，预印本尚无正式发表确认。

## 个人评价

**推断：**对 CanonFuse3D 最有价值的是将 depth uncertainty 与 2D observation uncertainty 分离，而非单纯增加视角权重。应将单相机可见、双相机可见、全部不可见分桶，避免平均 MPJPE 掩盖退化情况。

## 与我的研究关联

**推断：**双 360 系统先用已标定/估计的相机几何作为固定输入，分别预测每个关节的球面射线与公制距离，再通过加权几何求解；不要把 pinhole z-depth 当作 spherical radial range。可先在 Unity/OptiTrack 数据对比 DLT、depth-aware solver、TDM、DropView，再注入外参/尺度误差，测试是否需要相机反向修正。相机误差须独立评价。

## 后续阅读

- Sections 3.3–3.4、Tables 2/4/5、Supplement 7–8。
- MVGFormer、MV-SSM 与 Generalizable human pose triangulation。
- 复现小型 LDAT，再测试单视角有效关节及全部不可见时的失败率。
- 官方原文：https://arxiv.org/abs/2611.21044 ；数据下载工具：https://github.com/CMU-Perceptual-Computing-Lab/panoptic-toolbox
