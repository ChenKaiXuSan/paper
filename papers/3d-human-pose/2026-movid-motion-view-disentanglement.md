---
title: "MoViD: View-Invariant 3D Human Pose Estimation via Motion-View Disentanglement"
authors: "Yejia Liu, Hengle Jiang, Haoxian Liu, Runxi Huang, Xiaomin Ouyang"
venue: "ACM/IEEE SenSys 2026"
year: 2026
reading_date: 2026-11-30
status: skimmed
tags:
  - 3d-human-pose
  - moving-camera
  - view-invariance
  - contrastive-learning
  - gait
  - fisheye
---

# MoViD: View-Invariant 3D Human Pose Estimation via Motion-View Disentanglement

## 基本信息

- **作者：** Yejia Liu, Hengle Jiang, Haoxian Liu, Runxi Huang, Xiaomin Ouyang
- **会议/期刊：** ACM/IEEE SenSys 2026（5月11–14日；作者 camera-ready 与代码仓库确认，出版社 DOI 入口本次 403）
- **年份：** 2026
- **首次预印本日期：** 2026-03-29；重要论文补读
- **阅读日期：** 2026-11-30
- **阅读状态：** `skimmed`
- **标签：** 3D HPE、moving camera、view disentanglement、gait
- **论文：** https://arxiv.org/html/2604.03299v1 （DOI: 10.1145/3774906.3802786）
- **代码：** https://github.com/HKUST-MINSys-Lab/MoViD
- **数据集：** https://eth-ait.github.io/emdb/ （公开基准之一；自采 UAV / gait 数据独立下载入口暂无核验）
- **项目主页：** 暂无
- **价值类型：** Method Module / Baseline / Related Work
- **阅读优先级：** 高

## 一句话总结

将视角相关成分从运动 latent 中显式投影移除，再借助人体局部姿态锚点对齐跨视角特征，提升变化视角下的单目姿态恢复。

## 研究问题与动机

普通单目 3D HPE 易受训练相机角度与测试视角差异影响，尤其是俯视、鱼眼和连续移动相机。论文关注局部人体姿态的跨视角稳定性与推理效率，而不是完整相机轨迹估计。

## 核心方法

- ViTPose 提供二维关键点；RNN 运动编码器与四层 MLP 视角编码器构建 latent。
- 视角分支生成多组基向量；顺序正交投影从运动表示减去沿视角基的分量，并用 orthogonality loss 约束残余相关性（Section 5.2.1）。
- 利用 SMPL pose embedding 作为跨视角正样本锚点，通过对比学习稳定局部运动表示（Section 5.2.2）。离散 camera ID 用于事后评估，不作为视角分支的训练标签。
- 逐帧推理根据视角决定是否启用 flip refinement（Section 5.3）。

## 数据集与评价指标

- 训练：Human3.6M、MPI-INF-3DHP、InstaVariety、AMASS（Table 1）。
- 测试：HuMMan、RICH、EMDB、3DPW、EgoHumans，以及两个自采集合。
- 自采 UAV：10 名受试者、四种相机轨迹、约 36 万帧，30 FPS；使用地面 RealSense D435 提供 17 关节参考。
- 自采 gait：20 名参与者、四台同步 D435，涵盖步行、上下楼、TUG、弯腰、下蹲。
- 评价：MPJPE、PA-MPJPE、PVE、ACCEL，以及下游任务指标。训练使用 16 帧 clip、224×224 输入。

## 主要结果

| 测试 / 指标 | 对比方法 | MoViD |
| --- | ---: | ---: |
| HuMMan MPJPE (mm) | WHAM 99.7 | 80.1 |
| EMDB MPJPE (mm) | WHAM 77.7 | 71.0 |
| HuMMan PA-MPJPE (mm) | WHAM 61.1 | 49.2 |
| EgoHumans 鱼眼 PA-MPJPE (mm) | WHAM 85 | 69 |
| 自采步行右侧 PA-MPJPE (mm) | WHAM 108.5 | 92.3 |

来源：原文 Tables 2、7、8。UAV 实验报告相对 WHAM 的 PA-MPJPE 降幅约 11–16%（Section 6.6.1）。作者报告 NVIDIA 边缘设备约 15 FPS。

## 优点

- 以未见视角、鱼眼、低光和动态 UAV 进行针对性测试，而非仅在固定相机布局上比较。
- 分离视角子空间与局部运动表示，提供了可独立复用的结构先验。

## 局限

- 作者指出近俯视仍受严重自遮挡限制，快速视角变化还需更强运动先验。
- 推断：PA-MPJPE 改善不能证明 world root、camera SE(3) 或公制尺度更准确；自采 RealSense 参考也不等于独立光学 mocap。
- 步态表格的 cadence 数值与正文的平均改善描述需进一步核对，故不直接采用该平均百分比。

## 个人评价

推断：相比直接对每视角特征做一致性损失，显式分解 view-dependent / motion-dependent latent 值得优先测试；不能把 SMPL 的全部参数都视作视角不变，全局根旋转须单独处理。

## 与我的研究关联

推断：CanonFuse3D 可在 pelvis-centered pose encoder 后拆分局部姿态与相机相关 latent，只对局部运动做跨视角对比；将相机几何分支保留给 world reconstruction。比较普通 fusion、正交投影、SMPL/GT 骨架锚点和两者联合；报告 MPJPE、W-MPJPE 与 camera ATE/RPE，按视角、遮挡、速度分桶。临床步态可检验不同侧视角下病理特征是否被保留，避免抹去真实不对称。

## 后续阅读

- Sections 5.2、6.5–6.7、Tables 2、7、8；官方代码的训练及 dataset preparation 文档。
- 对比仓库中 Canonical/多视角几何方法与 BoE，验证互补性。
- 核验自采数据可用性、姿态根旋转约定及视角 latent 对真实相机旋转的可辨识性。
