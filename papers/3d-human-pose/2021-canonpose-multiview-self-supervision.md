---
title: "CanonPose: Self-Supervised Monocular 3D Human Pose Estimation in the Wild"
authors: "Bastian Wandt, Marco Rudolph, Petrissa Zell, Helge Rhodin, Bodo Rosenhahn"
venue: "CVPR 2021"
year: 2021
reading_date: 2026-12-14
status: skimmed
tags:
  - 3d-human-pose
  - multiview
  - self-supervised
  - camera-rotation
  - skiing
---

# CanonPose: Self-Supervised Monocular 3D Human Pose Estimation in the Wild

## 基本信息

- **作者：** Bastian Wandt, Marco Rudolph, Petrissa Zell, Helge Rhodin, Bodo Rosenhahn
- **会议/期刊：** CVPR 2021，正式会议论文
- **年份：** 2021（arXiv 首次提交 2020-11-30；会议 2021 年 6 月，具体出版日未核验）
- **阅读日期：** 2026-12-14
- **阅读状态：** `skimmed`
- **标签：** self-supervised, multiview, camera-rotation, skiing
- **论文：** https://arxiv.org/abs/2011.14679
- **正式会议论文：** https://openaccess.thecvf.com/content/CVPR2021/papers/Wandt_CanonPose_Self-Supervised_Monocular_3D_Human_Pose_Estimation_in_the_Wild_CVPR_2021_paper.pdf （CVF 官方索引正文可读，直接 PDF 访问失败）
- **代码：** https://github.com/bastianwandt/CanonPose
- **数据集：** https://www.epfl.ch/labs/cvlab/data/ski-poseptz-dataset/ （申请制）；https://vision.imar.ro/human3.6m/description.php
- **项目主页：** 暂无
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 高（经典补读）

## 一句话总结

用同步但未标定的多视角二维骨架自监督学习单目三维姿态，将人体的 canonical pose 与相机方向拆开并交叉重投影。

## 研究问题与动机

户外高速体育难以获得完整三维标签，且相机可能转动和变焦。训练阶段利用同时刻多视角的互补观测，推理阶段只需要单张图像的二维关节。原方法不要求目标多视角训练数据具有相机标定或三维标签。

## 核心方法

- AlphaPose 提供二维关节与置信度；共享权重的 lifting network 输出 canonical 3D pose 和 axis-angle camera rotation。
- 将视角 A 的姿态与视角 B 的旋转组合，通过归一化二维重投影学习一致性；置信度同时用于输入和损失。直接使跨视角姿态相等容易产生退化解。
- 固定相机可额外跨样本混合相对旋转（+C）；对 PTZ 滑雪不使用此约束。模型不显式恢复完整相机平移或内参。
- 为适配 benchmark 骨架定义，作者另以 subject 1 的二维标注训练 morphing network，该受试者排除在自监督实验之外；不应将整个系统描述成完全不使用任何外部标注。

## 数据集与评价指标

- Human3.6M：官方全库 11 名演员、约 360 万三维姿态、4 台相机；论文按协议每 64 帧评价，实际全部训练帧数未核验。
- MPI-INF-3DHP：使用标准协议；实际训练/测试样本量未核验。
- SkiPose PTZ：官方约 2 万张图像、22 个关节、逐帧 PTZ 标定和人工三角测量参考；论文实际子集数量未可靠核验，不把全库规模当作实验样本数。
- MPJPE / PMPJPE（mm，评价前有尺度调整，后者额外刚体对齐），PCK@150mm、CPS。各数据集分别训练，不是跨域零样本测试。

## 主要结果

| 设置 | MPJPE (mm) | PMPJPE (mm) |
| --- | ---: | ---: |
| Human3.6M EpipolarPose | 76.6 | 67.5 |
| Human3.6M CanonPose | 81.9 | 53.0 |
| Human3.6M CanonPose + C | 74.3 | 53.0 |
| Human3.6M 两相机训练 | 82.7 | 61.2 |
| Human3.6M 无置信度 | 95.6 | 65.0 |
| SkiPose CanonPose | 128.1 | 89.6 |

SkiPose PCK 67.1%；Rhodin et al. 的 MPJPE 约 85 mm 为作者从图中估读，且使用稀疏监督和已知相机，非公平同设定对比。3DHP CanonPose + C 的 MPJPE 104.0 mm、PCK 77.0%。来源：原论文 Tables 1–4。

## 优点

- 在真实高山滑雪 PTZ 场景验证无标定训练，而不仅在室内固定 rig 上验证。
- 两相机训练及置信度消融对少视角设置有参考价值；公开训练代码。

## 局限

- 需要同步训练视角和可靠二维检测；评价使用尺度调整，不能证明公制世界轨迹恢复。
- **推断：** canonical 坐标有规范自由度；姿态相对方向不等于完整相机 SE(3)。PTZ 与自由移动双 360 相机不等价。
- CVF PDF 直接读取及截图失败，采用官方 arXiv 正文、CVF 官方索引正文和作者代码替代核验。未实际运行代码。

## 个人评价

**推断：**这是研究无标定多视角自监督的历史基线，不是当前最强的世界 HMR。尤其应比较交叉重投影与直接姿态一致性，并避免将尺度对齐后的改善解释为世界尺度恢复。

## 与我的研究关联

**推断：**可在双 360 同步观测上冻结 SAM 3D Body，训练轻量 canonical pose/rotation refinement；使用球面射线重投影替代原二维归一化投影。以独立相机标定、三维参考和相机轨迹评估是否产生真正的双向改进；临床侧视数据可作后续单目迁移验证而非原论文已验证应用。

## 后续阅读

- 精读 Sections 3.1–3.3、4.4–4.6 和 Tables 3–4。
- 比较 confidence weighting、cross-view mixing、直接 pose equality，以及 GT camera oracle；保持 subject-disjoint。
- 继续阅读 RLA、BoE 和 calibration-free multi-view algebraic priors，区分训练期多视角监督与推理期多视角融合。
