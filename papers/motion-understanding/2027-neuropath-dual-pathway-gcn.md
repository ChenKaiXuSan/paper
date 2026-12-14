---
title: "NeuroPath: Brain-Inspired Dual-Pathway Graph Convolutional Networks for Skeleton-Based Action Recognition"
authors: "Kanglei Zhou, Ruizhi Cai, Hubert P. H. Shum, Frederick W. B. Li, Xiaohui Liang"
venue: "Pattern Recognition"
year: 2027
reading_date: 2026-12-15
status: skimmed
tags:
  - skeleton-action-recognition
  - graph-neural-network
  - temporal-modeling
  - modality-fusion
  - clinical-gait
---

# NeuroPath: Brain-Inspired Dual-Pathway Graph Convolutional Networks for Skeleton-Based Action Recognition

## 基本信息

- **作者：** Kanglei Zhou, Ruizhi Cai, Hubert P. H. Shum, Frederick W. B. Li, Xiaohui Liang
- **会议/期刊：** Pattern Recognition, 183, 114723（作者官方页面的 2027 卷期；2026-08-18 arXiv 首次提交，2026-09-06 在线发表据大学作者存档；出版社 DOI 跳转未成功）
- **年份：** 2027（正式卷期年份；2026 已在线）
- **阅读日期：** 2026-12-15
- **阅读状态：** `skimmed`
- **标签：** skeleton-action-recognition, graph-neural-network, temporal-modeling, modality-fusion, clinical-gait
- **论文：** https://arxiv.org/abs/2608.17487；https://arxiv.org/pdf/2608.17487；DOI 10.1016/j.patcog.2026.114723（作者页确认）
- **代码：** https://github.com/ZhouKanglei/NeuroPath
- **数据集：** https://rose1.ntu.edu.sg/dataset/actionRecognition/；https://github.com/yysijie/st-gcn/blob/master/OLD_README.md（Kinetics-skeleton）
- **项目主页：** https://www.hubertshum.com/pbl_pr2027actionrecognition.htm（作者研究页）
- **价值类型：** Baseline / Method Module / Related Work
- **阅读优先级：** 高

## 一句话总结

通过空间结构和时间动态的分工及多层交互，在单骨架输入流内部改善运动表示，而非只依赖多流分类分数集成。

## 研究问题与动机

传统 ST-GCN 常分别处理关节、骨向量及其时间差分，再融合分类分数。作者观察到运动流单独较弱但能补充空间结构流，因此将结构与动态的互补性嵌入单流内部。

## 核心方法

- Modality transformation 将输入转换为侧重空间或时间的两路表征。
- Spatial-temporal group graph convolution 以时间窗口聚合关节信息，结合自适应结构聚合及空间时间注意力。
- 多层 dynamic fusion 在双路径之间传递互补信息。
- 单流模型端到端训练；2s/4s 是独立模型的分数集成，并非一次单模型推理。

## 数据集与评价指标

Kinetics Skeleton 400：260,232 条序列（240,436/19,796），18 个 2D joints + confidence，Top-1/Top-5。NTU60：论文使用 56,578 条、40 人；NTU120：113,945 条、106 人，25 个 3D joints，报告 X-Sub、X-View 或 X-Setup accuracy。官方原始库分别为 56,880/114,480，不能混作实际实验样本。NTU 输入采样 64 帧，SGD 70 epochs。来源：Section 5.1、官方数据页。

## 主要结果

| Joint-only 方法（Table 1） | NTU60 X-Sub | NTU60 X-View | NTU120 X-Sub | NTU120 X-Setup |
| --- | ---: | ---: | ---: | ---: |
| ST-GCN | 81.5 | 88.3 | 70.7 | 73.2 |
| CTR-GCN | 89.0 | 94.8 | 83.6 | 84.5 |
| HetGCN | 90.5 | 95.3 | 84.3 | 85.7 |
| NeuroPath | 90.8 | 95.8 | 85.2 | 87.4 |

均为百分比。Joint-only 模型 2.8M 参数、4.17 GFLOPs；Kinetics Top-1/Top-5 37.0/59.8%。4s 集成为 40.0/62.9%，NTU60 93.0/97.2%，NTU120 89.9/91.5%，并非所有列最佳。预训练 MotionBERT 的 NTU60 93.0/97.2% 优于单流 NeuroPath，但训练数据不同。
NTU60 X-Sub 消融：无 group 88.7%，非重叠 90.2%，重叠 90.8%；去动态融合 90.4%，去模态转换 89.7%（Tables 2、6）。AGCN 加 Group 与 attention mask 从 87.4% 到 89.7%（Table 4）。

## 优点

- 单流具备较低计算量；模块可接入 AGCN，并给出可核验消融。
- 区分单流内部互补和外部多流集成；报告有/无预训练 MotionBERT。

## 局限

- **推断：**通用动作分类不能证明可识别细微病理步态；Kinect 关节拓扑与 SAM 3D Body 不同。时间差分可能放大估计噪声。
- 四流集成的计算量不能引用单流 4.17 GFLOPs；未全面超过所有先进方法。作者未直接比较不同输入范式的 PoseConv3D。
- 作者页确认 DOI/卷期，正式出版社全文未直接获取；本笔记的实验数据基于 arXiv PDF。

## 个人评价

**推断：**双路径是值得测试的轻量结构，而非证明生物神经机制。对小临床数据应优先做参数量匹配的单流对照及患者级验证。

## 与我的研究关联

**推断：**临床侧视骨架可分为骨盆相对结构/关节角与速度/相位动态两路，通过轻量 gating 交换；比较 ST-GCN、joint-only NeuroPath、RGB+pose FiLM，并评估噪声、不同关节拓扑及患者级 Macro-F1。滑雪周期可测试重叠窗口是否保留转弯过渡，但不能直接沿用 64 帧设置而不校验实际时间尺度。

## 后续阅读

- Section 4 的 modality transformation、group graph block、dynamic fusion。
- Section 5.1–5.3，Tables 1–6：核对数据、单流/多流及模块消融。
- 作者代码 README 的数据预处理与配置；与仓库 MotionBERT、PoseC3D、CRAFT 笔记比较。未实际复现。
