---
title: "AthletePose3D: A Benchmark Dataset for 3D Human Pose Estimation and Kinematic Validation in Athletic Movements"
authors: "Calvin Yeung, Tomohiro Suzuki, Ryota Tanaka, Zhuoer Yin, Keisuke Fujii"
venue: "CVPR 2025 Workshops (CVSPORTS); arXiv:2503.07499v3"
year: 2025
reading_date: 2026-12-03
status: skimmed
tags:
  - sports-biomechanics
  - dataset
  - kinematic-validation
  - high-speed-motion
  - monocular-3d-pose
---

# AthletePose3D: A Benchmark Dataset for 3D Human Pose Estimation and Kinematic Validation in Athletic Movements

## 基本信息

- **作者：** Calvin Yeung, Tomohiro Suzuki, Ryota Tanaka, Zhuoer Yin, Keisuke Fujii
- **会议/期刊：** CVPR 2025 Workshops (CVSPORTS); arXiv:2503.07499v3
- **年份：** 2025
- **提交/发表日期：** 2025-03-10（v1）；2025-06（会议）；2025-07-11（v3 勘误）
- **阅读日期：** 2026-12-03
- **阅读状态：** `skimmed`
- **标签：** `sports-biomechanics`、`dataset`、`kinematic-validation`、`high-speed-motion`、`monocular-3d-pose`
- **论文：** [CVF](https://openaccess.thecvf.com/content/CVPR2025W/CVSPORTS/html/Yeung_AthletePose3D_A_Benchmark_Dataset_for_3D_Human_Pose_Estimation_and_CVPRW_2025_paper.html)；[arXiv v3 全文](https://arxiv.org/html/2503.07499v3)
- **代码：** https://github.com/calvinyeungck/AthletePose3D
- **数据集：** https://github.com/calvinyeungck/AthletePose3D （官方仓库下载入口及许可）
- **项目主页：** 暂无独立主页
- **论文状态：** 正式发表；数值采用 arXiv v3 修订正文
- **价值类型：** Dataset / Baseline / Related Work
- **阅读优先级：** 高（重要论文补读）

## 一句话总结

AP3D 以高速体育动作评估单目姿态估计及运动学波形，显示体育专用训练可明显降低关节位置误差，但速度估计仍不可靠。

## 研究问题与动机

常见日常动作数据集的速度、加速度及动作类型不能覆盖竞技体育。即使关节坐标误差有所下降，也不意味着关节角度及速度可用于生物力学定量测量，因此作者同时提供数据集、模型基准和运动学验证。

## 核心方法

使用硬件同步 Qualisys Miqus Video 采集多视角图像及 3D reference，wand calibration 误差小于 1 mm；投影生成 2D COCO 标签并转换 Human3.6M 关节格式。比较 HRNet、SwinPose、ViTPose、UniFormer、MogaNet 等 2D 模型，及 81 帧 2D 序列到 3D 的 MotionAGFormer、TCPFormer。运动学分析对速度/关节角波形做 8 Hz 四阶零相位 Butterworth 滤波、Pearson r 与配对 t-test SPM（Sec. 3）。

## 数据集与评价指标

8 名运动员、12 类动作、约 130 万多视角图像帧及 16.5 万姿态；跑步 3 人/4 相机/120 FPS，田径 1 人/8 相机/60 FPS，花滑 4 人/12 相机/60 FPS。按 60/20/20 划分训练/验证/测试，Table 4 为验证集 GT 2D 输入、髋中心对齐的 MPJPE / P-MPJPE；测试集用于运动学验证。2D 评价 PDJ、AP 与 AUC。

## 主要结果

| 3D 模型 / 训练数据 | MPJPE (mm) | P-MPJPE (mm) |
| --- | ---: | ---: |
| MotionAGFormer / H3.6M | 257.26 | 95.67 |
| MotionAGFormer / AP3D | 100.12 | 31.84 |
| TCPFormer / H3.6M | 234.20 | 101.80 |
| TCPFormer / AP3D | 98.77 | 30.67 |
| TCPFormer / H3.6M+AP3D | 98.26 | 29.91 |

数据来自 2025-07-11 修订 v3 Table 4，非初版 214→65 mm。Table 5：3D 上/下肢关节角与参考的 Pearson r 为 0.90/0.82，而速度为 0.28/0.11；所有配对 SPM 比较均存在显著差异（p<0.05）。

## 优点

- 同时覆盖高速跑步、投掷与花滑跳跃，提供相机参数和训练格式。
- 将坐标误差和运动学波形分开评价；作者公开纠正预处理错误，代码、数据与模型更新可追踪。

## 局限

- 仅 8 人，田径只有 1 人；大量多视角帧不等于独立个体，未确认其划分为严格 subject-disjoint。
- Table 4 使用 GT 2D，不能等同实际 RGB→3D 误差；髋中心对齐不验证世界轨迹。
- **推断：**校准误差不是人体 GT 误差；固定实验室/冰场采集不能证明双移动 360 或雪场域泛化。高相关不代表无系统偏差。

## 个人评价

**推断：**数据集价值高于新网络贡献。CVF 与 arXiv 摘要仍可能展示旧结果 214→65 mm；官方仓库 2025-07-11 公布 running 某视角 3D preprocessing erratum，数值应以 v3 正文 Table 4–5 为准，不混用旧数字。

## 与我的研究关联

**推断：**可用相机参数及多视角数据构建稀疏视角和困难角度子集，与 AthleticsPose 的户外田径形成对照。滑雪应分开评价关节坐标、角度波形、速度/加速度、world trajectory；临床步态中同样需用独立参照检验角度和时序指标的测量效度，而非只看相关性。

## 后续阅读

- 精读 Sec. 3.1–3.3、Table 2、4、5；下载 2025-07-11 后修正版本。
- 对照 [AthleticsPose](2025-athleticspose-authentic-sports-motion.md) 与 [MuyBridge](2026-muybridge.md)。
- 在自己的 Unity / OptiTrack 数据中按速度分桶，明确受试者独立划分、独立 GT、波形偏差、滤波与帧率敏感性。
