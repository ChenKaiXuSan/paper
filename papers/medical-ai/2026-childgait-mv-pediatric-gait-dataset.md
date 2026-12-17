---
title: "A Multi-View Video Dataset for Pediatric Gait Assessment"
authors: "Meihuan Huang, Boyi Li, Long Xu, Yifan Shen, Turong Chen, Xue Bai, Zhenkun Gu, Jianguo Cao, Meizhen Huang, Richard Huan Xu, Xu Cao"
venue: "Scientific Data"
year: 2026
reading_date: 2026-12-18
status: skimmed
tags:
  - medical-ai
  - clinical-gait
  - pediatric-gait
  - dataset
  - multi-view
---

# A Multi-View Video Dataset for Pediatric Gait Assessment

## 基本信息

- **作者：** Meihuan Huang, Boyi Li, Long Xu, Yifan Shen, Turong Chen, Xue Bai, Zhenkun Gu, Jianguo Cao, Meizhen Huang, Richard Huan Xu, Xu Cao
- **会议/期刊：** Scientific Data (2026), Data Descriptor
- **发表日期：** 2026-12-09（accepted 2026-11-19）
- **阅读日期：** 2026-12-18
- **阅读状态：** `skimmed`
- **标签：** `medical-ai`, `clinical-gait`, `pediatric-gait`, `dataset`, `multi-view`
- **论文：** https://doi.org/10.1038/s41597-026-08907-4
- **代码：** https://github.com/facebookresearch/sam3；https://github.com/facebookresearch/sapiens（数据构建所用上游工具；非本文专属代码仓库）
- **数据集：** https://huggingface.co/datasets/PediaMedAI/ChildGait-MV
- **项目主页：** https://www.nature.com/articles/s41597-026-08907-4

## 一句话总结

ChildGait-MV 提供 145 名儿童、1,728 段多视角临床步态记录及丰富的 EVGS/诊断标签，并发布匿名化 2D pose、mask、bounding box 和临床元数据，为儿科病理步态的 markerless AI 建立可复用数据基础。

## 研究问题与动机

儿科神经、肌肉骨骼和骨科疾病会造成多样化步态异常，但传统 3D gait lab 成本高，已有视频数据常缺少细粒度病理标签，已有三维轨迹资源又未必包含可用于视觉算法开发的视频衍生标注。本文不是提出分类网络，而是构建同时包含多视角观察、人体姿态表示与临床评估信息的公开数据资源。

## 核心方法

数据于 2021 年 6 月至 2026 年 5 月在四家机构采集。每名受试者在室内步行道按舒适速度往返行走，采用正面/后面冠状视角和侧面矢状视角采集，目标至少覆盖两个步态周期。视频统一为 1920×1080、60 fps。原始 RGB 经不可逆匿名化后不公开；公开内容包括由 SAM 3 生成并经人工检查的 segmentation masks / bounding boxes、由 Sapiens-2B 预测并由人工审核修订的 COCO-WholeBody 133 点 2D pose 序列，以及临床元数据。标注采用模型辅助、人审困难样本、再微调的迭代流程。

## 数据集与评价指标

- **规模：** 145 名儿童，1,728 段 gait recordings，约 532,956 video frames；来自深圳儿童医院、思奇儿童康复中心、湘雅博爱康复医院、深圳大鹏新区妇幼保健院四家机构。
- **视角：** sagittal 与 coronal views；普通 RGB cameras 或 smartphones；每个方向至少覆盖两个 gait cycles。
- **标签：** 诊断、CP gait pattern、GMFCS level，以及每侧 17 项 Edinburgh Visual Gait Score（EVGS）；同时提供年龄、性别等人口学信息。
- **公开模态：** 2D 133-keypoint sequences、keypoint confidence、segmentation masks、bounding boxes、clinical metadata；不公开原始 RGB。
- **标注质量：** 110 名受试者由第二位儿科医生独立复评；平均 item-level ICC 为 0.93，平均 item-level accuracy 为 93.8%。

## 主要结果

论文主要贡献是数据与标注质量验证，而非提出新的预测模型。采集共得到 532,956 帧；迭代 12 轮模型预测—人工审查—修订后，最终约 95% 抽样 clips 可直接接受。临床标签复核的平均 ICC 为 0.93、平均准确率为 93.8%。作者未将这些数字解释为 2D keypoint 的独立定位准确率；目前也没有独立人工 GT 可用于完整评估 pose error。

## 优点

- 四家机构、多病种儿科队列，临床标签比仅有正常/异常二分类更丰富。
- EVGS 每侧 17 项，便于从粗粒度分类推进到具体步态异常维度。
- 发布 pose、confidence、mask、bbox 和临床信息，兼顾数据可用性与儿童隐私保护。
- 模型辅助标注结合困难样本人工修订，且提供多中心来源。

## 局限

- 两个视角来自独立相机且没有时间同步，不能直接用于逐帧多视角三角化或同步 3D reconstruction。
- 原始 RGB 不公开；研究者无法在原始图像层面重新训练或审计所有视觉前端。
- 没有独立人工标注的 2D keypoint ground truth，不能仅凭临床标签一致性推断姿态坐标准确。
- 多中心/多设备带来真实变化，但仍需独立外部队列验证；公开数据是匿名化 pose 等衍生内容。
- **推断：** 儿科身体比例、发育阶段和病理动作与成人 ASD 数据分布不同，成人模型直接迁移可能产生系统性偏差。

## 个人评价

该数据集最重要的价值是把临床标签与机器可读姿态序列关联起来，尤其适合研究细粒度 gait abnormality、EVGS 子项预测和跨机构泛化。它不应被误认为同步 multi-view 3D mocap dataset：视角虽多，但缺少时间同步与原始 RGB，因此不能替代具备标定和同步的三维基准。

## 与我的研究关联

对 ASD / DHS / LCS-HipOA 研究，可借鉴其 EVGS 风格的细粒度临床标签组织、四中心采集与患者级评估思路；对脊柱侧弯研究，可考虑把连续临床指标与关节/躯干运动特征联系，而非只做类别预测。对双/多相机实验，它提醒我们必须记录同步误差、视角定义和每个视角覆盖的步态周期；若目标是三角化或 world-coordinate reconstruction，应额外采集硬件同步和相机标定。以上迁移建议属于**推断**。

## 后续阅读

- 重点阅读 Methods 中的采集协议、Sapiens-2B 人工复核流程，以及 Technical Validation 的 ICC/accuracy 计算。
- 下载公开数据，核对 pose JSON、mask、bbox 与 EVGS 元数据之间的索引关系。
- 复现实验建议：subject-disjoint 与 site-disjoint 划分；EVGS 17 项多标签/序数预测；按年龄、诊断、CP subtype 和视角分层。
- **推断：** 将现有 ASD 分类器迁移至 ChildGait-MV 的 2D pose 输入时，先做 skeleton topology / body proportion domain adaptation，再比较 pose-only、pose+clinical metadata 和 temporal periodicity features。
