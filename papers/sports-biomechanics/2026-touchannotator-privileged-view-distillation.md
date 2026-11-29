---
title: "TouchAnnotator: Multi-Source Tactile Supervision with Privileged-View Distillation"
authors: "Ao Li, Zhihao Yuan, Chubin Zhang, Kunrui Huang, Sheng Xu, Zengjue Chen, Junjie Wang, Jiawei Li, Yansong Tang"
venue: "arXiv:2611.09129"
year: 2026
reading_date: 2026-11-30
status: skimmed
tags:
  - tactile
  - egocentric
  - multi-view
  - privileged-information
  - distillation
  - contact
---

# TouchAnnotator: Multi-Source Tactile Supervision with Privileged-View Distillation

## 基本信息

- **作者：** Ao Li, Zhihao Yuan, Chubin Zhang, Kunrui Huang, Sheng Xu, Zengjue Chen, Junjie Wang, Jiawei Li, Yansong Tang
- **会议/期刊：** arXiv:2611.09129（预印本，正式发表暂无核验）
- **年份：** 2026
- **首次提交：** 2026-11-06
- **阅读日期：** 2026-11-30
- **阅读状态：** `skimmed`
- **标签：** tactile prediction、ego video、multi-view distillation
- **论文：** https://arxiv.org/abs/2611.09129
- **代码：** https://github.com/RammusLeo/TouchAnnotator （项目推理实现与权重入口；不代表完整训练复现）
- **数据集：** https://github.com/Jianyi2004/TouchAnything （EgoTouch 来源项目；自采手套测试集独立下载入口暂无）
- **项目主页：** 暂无独立主页
- **价值类型：** Method Module / Related Work
- **阅读优先级：** 高

## 一句话总结

训练时利用额外腕部视角和异构接触监督蒸馏，部署时只凭 ego 视频及估计手姿预测双手的相对压力和接触分布。

## 研究问题与动机

普通 ego RGB 视频难以直接观察被物体遮挡的手部接触，真实触觉数据也昂贵。不同传感器测量语义不一致，直接合并标签会引入错误监督。

## 核心方法

- 将手套测得的压力、几何接触以及机器人指尖形变映射至 canonical hand field，通过 source-aware masks 仅监督有效目标。
- 有腕部额外视角时，EMA teacher（m=0.996）接收清晰 ego 与 wrist clips，student 仅接收 ego；单视角数据不使用该蒸馏项。
- 通过 query feature cosine、pressure smooth-L1、contact Jensen–Shannon divergence 进行特征和输出蒸馏，按任务可用性与教师置信度门控。
- 压缩读取此前两个 clips 的记忆；发布版以 WiLoR 手姿和 RGB 预测每只手的 21×21 相对压力与接触概率图。

## 数据集与评价指标

- Table 1 的配置训练语料包括 EgoTouch、HumanTouch、HOI4D、TACO、OakInk2、T-Rex，合计 27,005 segments、约 3500 万同步时刻、195.3 小时；并非全部拥有压力真值。
- EgoTouch 同一 checkpoint 的单/多视角诊断使用 76 episodes。FPHA 用于零样本几何接触迁移。
- 新采集保留 897 条序列、30 个任务；Table 4 比较的是旧缓存中 21 个任务的 860 episodes，并非所有保留序列的简单子集。
- 指标：Contact IoU、Volumetric IoU、relative-pressure MAE、frame-level temporal Acc/F1；归一化压力无绝对力单位。

## 主要结果

| 自采 860 episodes（Table 4） | TouchAnything | TouchAnnotator |
| --- | ---: | ---: |
| Temporal Acc (%) | 63.29 | 68.67 |
| Temporal F1 (%) | 76.87 | 81.08 |
| Contact IoU (×100) | 6.89 | 10.73 |
| Volumetric IoU (×100) | 9.10 | 14.12 |
| MAE | 0.083013 | 0.087488 |

EgoTouch 的同一 student 在 76 episodes 上输入额外视角时，Contact IoU 0.4779→0.5038，Volumetric IoU 0.3821→0.4061，但 MAE 0.0638→0.0652。作者指出不同 EgoTouch baseline 的 split 等价性尚未核实，不主张 SOTA 差距。

## 优点

- 训练和部署可用信息明确区分；异构传感器缺失标签有独立 mask。
- 同时报告 overlap 与绝对误差，避免将单一指标的改善误判为全面进步。

## 局限

- 相对压力无法转换成 N 或 kPa；几何接触伪标签不是测得压力。
- 860 episodes 的缓存比较不覆盖全部 897 retained sequences；参与者、物体、session 独立性未从缓存建立（Appendix D）。
- 依赖 ego 手姿，容易受遮挡、模糊影响；当前 clip 内双向处理，不是逐帧在线反馈。整体 MAE 反而升高。

## 个人评价

推断：最可迁移的是 privileged-view teacher 与 source-aware supervision，而非直接采用手部触觉模型来预测脚底力。EMA teacher 的伪目标仍需要独立传感器或 mocap 检查。

## 与我的研究关联

推断：可在实验室 12 相机+OptiTrack 环境训练多视角教师，学生仅接收双360或单视角；以真实 GT、teacher latent、关节可见性 mask 分别监督。雪杖握持/足底压力若有同步传感器，可增加 contact/relative pressure 辅助任务；没有测力数据时只报告接触 proxy，不宣称恢复真实 GRF。严格区分双视角部署与多视角训练，测试缺视角、强遮挡和 unseen participant。

## 后续阅读

- Sections 3.4–3.5、4.2–4.4、Appendices C–E，关注教师有效性门控、指标归一化与评测 cohort。
- 对比 TouchSight 及 SLiM，测试 privileged teacher 与普通 EMA self-distillation、masking 的独立贡献。
- 官方推理代码可用于探索握持接触，但需要独立标定与传感器验证。
