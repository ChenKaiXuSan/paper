---
title: "DiMoP: Diffusion-Driven Motion Representation Learning With Frame-Level Pseudo-Classification for Skeleton-Based Action Recognition"
authors: "Shanaka Ramesh Gunasekara, Wanqing Li, Nikalal Kaldera, Philip Ogunbona, Jack Yang"
venue: "IEEE Transactions on Biometrics, Behavior, and Identity Science (Early Access)"
year: 2026
reading_date: 2026-12-04
status: skimmed
tags:
  - motion-understanding
  - skeleton
  - diffusion
  - self-supervised-learning
  - subtle-motion
  - action-recognition
---

# DiMoP: Diffusion-Driven Motion Representation Learning With Frame-Level Pseudo-Classification for Skeleton-Based Action Recognition

## 基本信息

- **作者：** Shanaka Ramesh Gunasekara, Wanqing Li, Nikalal Kaldera, Philip Ogunbona, Jack Yang
- **会议/期刊：** IEEE Transactions on Biometrics, Behavior, and Identity Science（Early Access）；2026-09-22 在线发表，2026-09-28 arXiv v1；近期重要论文补读。
- **年份：** 2026
- **阅读日期：** 2026-12-04
- **阅读状态：** `skimmed`
- **标签：** `skeleton`、`diffusion`、`self-supervised-learning`、`subtle-motion`
- **论文：** [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11701557/)；[DOI 10.1109/TBIOM.2026.3735717](https://doi.org/10.1109/TBIOM.2026.3735717)；[arXiv PDF](https://arxiv.org/pdf/2609.35444)
- **代码：** 暂无（论文声称提供 DiMoP 代码，但具体官方入口未核验）
- **数据集：** [NTU RGB+D 60/120](https://rose1.ntu.edu.sg/dataset/actionRecognition/)、[PKU-MMD](https://struct002.github.io/PKUMMD/)
- **项目主页：** 暂无
- **价值类型：** Method Module / Baseline / Related Work
- **阅读优先级：** 高（推断）

## 一句话总结

DiMoP 用可见关节条件化的扩散去噪与帧级伪分类联合预训练骨架编码器，以提高细微动作表征的区分能力。

## 研究问题与动机

确定性的 masked reconstruction 可能偏重高幅度动作，导致细小关节运动被忽略。作者希望通过多个噪声水平学习不同强度的运动，同时避免仅生成而缺乏判别性的特征。

## 核心方法

输入 T×V×C 骨架，经关节 embedding 与随机 mask。Encoder 编码可见 patches，masked patches 经 Gaussian diffusion；decoder 通过 token-level cross-attention 利用可见关节条件预测原始运动。Mapping layer 与 pseudo-classifier 对帧级伪值序列建立一致性，使用去噪、局部时间平滑及全序列伪标签共识损失（Eq. 8）；伪类别并不是真实动作语义标签。下游用冻结 encoder/mapping 的线性 probe，亦测试 supervised fine-tuning、transfer 和少标签学习。原文 §§III–IV。

## 数据集与评价指标

NTU RGB+D 60 为 40 人、56,880 样本、60 类；NTU120 为 106 人、114,480 样本、120 类，采用 cross-subject / cross-view / cross-setup。PKU-MMD 官方 Phase 1 为 66 人、1,076 长视频、21,545 action instances；Phase 2 为 13 人、1,009 短视频、41 类。原文 §IV-A 对 PKU 两阶段实例数的描述与官方统计口径不一致，记录官方数据，具体清洗后训练数未确认。指标为分类 accuracy (%)，不同协议不得混用。

## 主要结果

原文 Table I 的冻结线性评价：

| 方法 | NTU60 X-sub | X-view | NTU120 X-sub | X-set | PKU I |
| --- | ---: | ---: | ---: | ---: | ---: |
| MAMP | 84.9 | 89.1 | 78.6 | 79.1 | 92.2 |
| MacDiff | 86.4 | 91.0 | 79.4 | 80.2 | 92.8 |
| DiMoP | 86.8 | 91.9 | 80.7 | 81.8 | 93.2 |

Table II 全量微调 NTU60 X-sub/X-view 为 93.2/97.7，NTU120 X-set 91.1 低于 BlockGCN 91.5。Table VI mask 90% 得 86.48%，95% 降至 81.23%。Table IV 1% 标签 X-sub 70.1%，但 X-view 71.2% 低于原报告 MacDiff 77.3%；在作者重评相同配置的 MacDiff 70.9% 基础上提升 0.3 pp。Table III NTU120→PKU II 为 73.9%，低于 S-JEPA 74.2%。

## 优点

- 明确区分生成式去噪和判别式预训练，实验覆盖冻结、微调、低标签及迁移。
- 以多噪声等级学习运动，提供 mask ratio 消融和微小运动类别的分析。

## 局限

- 作者说明随机 mask 并非结构性遮挡模型，真实缺失关节应单独处理置信度。
- 推断：帧级一致性可能压制动作切换与疾病相关的相位差异；Eq. 4 基于 hard argmax 的离散变化指标，需查清梯度实现，不应默认可微。
- Kinect 25-joint 骨架基准不等于单目 RGB 估计的病理步态或高速滑雪；没有临床外部验证。代码入口未核验。
- PKU 数据规模口径与正文存在不一致，具体实验样本数需后续检查。

## 个人评价

推断：最有价值的是对低幅度动作的监督设计，而不是直接将 diffusion 当作坐标纠错器。对患者的真实异常应保留原始输入并做疾病相关幅度分组，避免去噪擦除病理。

## 与我的研究关联

推断：ASD 视频可用 SAM 3D Body 骨架预训练，比较 masked XYZ、masked velocity、conditional diffusion 与伪分类；以 patient-disjoint 划分、Macro-F1、AUROC 及头部/骨盆小幅运动分组验证。在 CanonFuse3D 中引入基于可见性和可靠性的噪声/遮挡，不把两个视角共享的估计偏差当 GT。驾驶员头部细微扫描也可验证表示的敏感性。

## 后续阅读

- §§III–IV、Fig. 1、Tables I–VI、Appendix subtle/strong motion analysis。
- 对照 [SLiM](2026-slim-compact-token-skeleton-representation.md)、[MotionBERT](2023-motionbert-human-motion-representations.md)、[GenGait](../medical-ai/2026-gengait-normative-twin-anomaly-detection.md)。
- 推断：比较噪声等级、关节置信度 mask、相位感知 vs 全序列一致性，检查 hard argmax 梯度与真实病理信号保留。
