---
title: "Syn4D: A Multiview Synthetic 4D Dataset"
authors: "Zeren Jiang, Yushi Lan, Yihang Luo, Yufan Deng, Zihang Lai, Edgar Sucar, Christian Rupprecht, Iro Laina, Diane Larlus, Chuanxia Zheng, Andrea Vedaldi"
venue: "ECCV 2026（作者项目页确认）；arXiv:2605.05207"
year: 2026
reading_date: 2026-12-08
status: skimmed
tags:
  - multiview-geometry
  - synthetic-data
  - dynamic-tracking
  - camera-pose
  - human-pose
---

# Syn4D: A Multiview Synthetic 4D Dataset

## 基本信息

- **作者：** Zeren Jiang, Yushi Lan, Yihang Luo, Yufan Deng, Zihang Lai, Edgar Sucar, Christian Rupprecht, Iro Laina, Diane Larlus, Chuanxia Zheng, Andrea Vedaldi
- **会议/期刊：** ECCV 2026（作者项目页确认）；arXiv:2605.05207
- **年份：** 2026
- **发表/提交日期：** 2026-05-06（arXiv v1）；正式出版 DOI 暂无核验
- **阅读日期：** 2026-12-08
- **阅读状态：** `skimmed`
- **标签：** `multiview-geometry`、`synthetic-data`、`dynamic-tracking`、`camera-pose`、`human-pose`
- **论文：** https://arxiv.org/html/2605.05207v1
- **代码：** https://github.com/jzr99/Syn4D
- **数据集：** https://huggingface.co/datasets/Syn4D/Syn4D
- **项目主页：** https://jzr99.github.io/Syn4D/
- **价值类型：** Dataset / Baseline / Method Module / Related Work
- **阅读优先级：** 极高

## 一句话总结

提供同步多相机、动态表面轨迹与 SMPL-X 标注的合成数据，用于训练和评估相机、场景与人体重建。

## 研究问题与动机

动态场景缺少完整跨时间、跨视角几何标注；传统静态数据及稀疏轨迹不足以监督非刚性物体运动。作者希望以统一的数据格式支持多个 4D 任务。

## 核心方法

UE5 组合 30 个环境、Objaverse 动态资产与 BEDLAM2 人体，每个场景包含一人及 1–3 个其他动态物体。相机包含 static/tracking/dolly/orbit，八种同步相机轨迹，HFOV 39.6°–90°，可加 Perlin 抖动。动态点图采用三角面索引、重心坐标与时变顶点：同一表面点在任意时间的位置可由三个顶点的加权和恢复，再变换至目标相机坐标。相比显式保存全部动态点图，理论存储复杂度由 O(HWT³C²) 降至 O(HWTC+VT)。

## 数据集与评价指标

原文报告约 4.7K clips、1.4M 帧，1,674 个动态物体资产及 585 个 BEDLAM2 人体资产（不是受试者）。4RC 输入单目视频，输出 camera pose、dense geometry、3D tracks；稠密跟踪在 Soviet 与 Warehouse 各 50 条、每条 24 帧上评估 APD/EPE；相机在 Sintel、TUM-dynamics、ScanNet 评估 ATE/RPE。人体 MA-HMR 使用 SMPL-X refit 到 SMPL；在 Hi4D、CHI3D、3DPW 评价 MPJPE/PA-MPJPE/PVE，额外训练 6 epochs 并设置等训练轮数对照。

## 主要结果

Tables 3–6：4RC 在 Soviet APD 58.35→74.46、EPE 3.8458→1.8934；Sintel ATE 0.144→0.076（沿用表格数值，不推断单位），TUM-dynamics ATE 0.010→0.012，说明相机指标并非全部改善。Hi4D 的 MA-HMR+Cont 与 +Syn4D MPJPE 分别 58.7、57.7 mm；3DPW 分别 63.0、62.5 mm。新视角合成 280 对未见视频上，FVD 631→452，但 ATE 0.064→0.070（Table 2）。

## 优点

跨任务数据监督较完整；相同 4RC 架构的训练对照、MA-HMR 等轮数对照有助于区分训练数据和模型改动。项目、数据与代码入口均已核验，未实际下载运行。

## 局限

推断：合成到真实雪场有明显域差异，透视视角范围不是原生 ERP 或双鱼眼；单人场景及过滤快速形变的资产策略限制高速运动覆盖。人体实验过滤重遮挡帧，且未报告联合人体世界轨迹与相机绝对公制尺度的同步改善。

## 个人评价

推断：值得优先用于验证数据生成和几何监督，而非直接视作完成 camera-human mutual refinement 的模型。特别需要区分独立模型的训练收益与真正双向反馈收益。

## 与我的研究关联

推断：可将两台独立移动相机子集与 8-view teacher 配对，训练稠密表面对应或相机误差修正；Unity 滑雪数据可保存三角面与重心坐标，输出跨时间和跨相机人体表面对应。实验需在真实标定/动捕数据上独立报告 ATE/RPE、scale error、W-MPJPE；同中心虚拟 crop 不能当独立基线。

## 后续阅读

优先读 Sec. 3.1–3.3、4.2–4.3、Tables 3–6 与 Appendix 6。相关已收录工作：Jojo4D（使用 Syn4D 做评测）、Human4K、EmbodMocap。复现前检查数据许可、相机坐标与数据实际规模。

